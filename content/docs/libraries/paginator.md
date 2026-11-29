---
title: Paginator
weight: 5
description: Button-based embed pagination for DisGo, for both interaction responses and normal messages.
---

[`github.com/disgoorg/paginator`](https://github.com/disgoorg/paginator) turns a long list into an embed with ⏮ ◀ 🗑 ▶ ⏩
buttons. It works as an interaction response or as a normal message, keeps track of the current page in memory, and
cleans up paginators after a timeout.

```sh
go get github.com/disgoorg/paginator
```

Go reference: [pkg.go.dev/github.com/disgoorg/paginator](https://pkg.go.dev/github.com/disgoorg/paginator)

{{< callout type="info" >}}
**Compatibility:** paginator has no tagged releases. Use the latest commit (`go get github.com/disgoorg/paginator@latest`,
currently `v0.0.0-20260627081829-3ae29e1a9141`). Its `go.mod` asks for DisGo v0.19.6, but it **compiles fine with DisGo v0.20.0**,
and the example below was built against v0.20.0. Older paginator commits, such as the July 2024 one, use `discord.EmbedBuilder` and don't compile with current DisGo.
If you see that error, run `go get github.com/disgoorg/paginator@latest`. The upstream README still shows the old `EmbedBuilder`
API; the current `PageFunc` signature is `func(page int, embed discord.Embed) discord.Embed`.
{{< /callout >}}

## How it works

1. You create one `*paginator.Manager` with `paginator.New(...)` and register it as an **event listener** on your client.
   It listens for `ComponentInteractionCreate` events whose custom ID starts with its prefix (`paginator` by default).
2. To show a paginator, you pass a `paginator.Pages` to `Create` (interaction) or `CreateMessage` (channel message).
   The manager stores it under its `ID` and renders page 0.
3. When someone clicks a button, the manager updates the page, calls your `PageFunc` again and edits the message.

The custom IDs look like `paginator:<ID>:next` and don't start with `/`, so the [`disgo/handler`](/docs/disgo/handler)
router ignores them. You can register both side by side.

## `Pages`

```go
type Pages struct {
	ID         string                                           // unique key, e.g. the interaction or message ID
	PageFunc   func(page int, embed discord.Embed) discord.Embed // builds the embed for a 0-based page
	Pages      int                                              // total number of pages
	Creator    snowflake.ID                                     // optional: only this user may click (0 = everyone)
	ExpireMode ExpireMode                                       // ExpireModeAfterCreation (default) or ExpireModeAfterLastUsage
}
```

The `embed` passed to `PageFunc` already has the footer (`Page: 2/6`) and the configured color set. Add your title,
description, fields and so on, then return it.

## Example

```go {filename="main.go"}
package main

import (
	"context"
	"log/slog"
	"os"
	"os/signal"
	"strings"
	"syscall"
	"time"

	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/gateway"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/paginator"
	"github.com/disgoorg/snowflake/v2"
)

var (
	token   = os.Getenv("DISCORD_BOT_TOKEN")
	guildID = snowflake.GetEnv("DISCORD_GUILD_ID")

	commands = []discord.ApplicationCommandCreate{
		discord.SlashCommandCreate{Name: "fruits", Description: "Lists a lot of fruit"},
	}

	fruits = []string{
		"Apple", "Apricot", "Banana", "Blackberry", "Blueberry", "Cherry", "Coconut", "Cranberry",
		"Date", "Dragonfruit", "Fig", "Grape", "Guava", "Kiwi", "Lemon", "Lime", "Lychee", "Mango",
		"Melon", "Nectarine", "Orange", "Papaya", "Peach", "Pear", "Pineapple", "Plum", "Raspberry",
	}
)

const perPage = 5

func main() {
	manager := paginator.New(
		paginator.WithTimeout(10*time.Minute),
		paginator.WithEmbedColor(0x5865f2),
	)

	r := handler.New()
	r.Command("/fruits", fruitsHandler(manager))

	client, err := disgo.New(token,
		bot.WithGatewayConfigOpts(gateway.WithIntents(
			gateway.IntentGuilds, gateway.IntentGuildMessages, gateway.IntentMessageContent,
		)),
		bot.WithEventListeners(r, manager), // the manager must receive component interactions
		bot.WithEventListenerFunc(onMessage(manager)),
	)
	if err != nil {
		slog.Error("error while building disgo", slog.Any("err", err))
		return
	}
	defer client.Close(context.TODO())

	if err = handler.SyncCommands(client, commands, []snowflake.ID{guildID}); err != nil {
		slog.Error("error while syncing commands", slog.Any("err", err))
	}

	if err = client.OpenGateway(context.TODO()); err != nil {
		slog.Error("error while connecting to gateway", slog.Any("err", err))
		return
	}

	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
}

func fruitPages(id string, creator snowflake.ID) paginator.Pages {
	return paginator.Pages{
		ID: id,
		PageFunc: func(page int, embed discord.Embed) discord.Embed {
			start := page * perPage
			end := min(start+perPage, len(fruits))
			return embed.
				WithTitle("Fruits").
				WithDescription(strings.Join(fruits[start:end], "\n"))
		},
		Pages:      (len(fruits) + perPage - 1) / perPage,
		Creator:    creator,
		ExpireMode: paginator.ExpireModeAfterLastUsage,
	}
}

// /fruits slash command: respond to the interaction with a paginator
func fruitsHandler(manager *paginator.Manager) handler.CommandHandler {
	return func(e *handler.CommandEvent) error {
		return manager.Create(e.Respond, fruitPages(e.ID().String(), e.User().ID), false)
	}
}

// "!fruits" text message: send a paginator as a normal message
func onMessage(manager *paginator.Manager) func(e *events.MessageCreate) {
	return func(e *events.MessageCreate) {
		if e.Message.Author.Bot || e.Message.Content != "!fruits" {
			return
		}
		_, err := manager.CreateMessage(*e.Client(), e.ChannelID, fruitPages(e.MessageID.String(), e.Message.Author.ID), false)
		if err != nil {
			slog.Error("failed to send paginator", slog.Any("err", err))
		}
	}
}
```

Notes:

- `Create(responder, pages, ephemeral)` takes any `events.InteractionResponderFunc`, so `e.Respond` from a command,
  component or modal event works. Pass `true` to make the paginator ephemeral.
- `CreateMessage(client, channelID, pages, ephemeral)` takes `bot.Client` **by value**. In DisGo v0.20.0, `e.Client()`
  returns `*bot.Client`, hence the `*e.Client()`. The `ephemeral` flag has no effect for normal messages, so pass `false`.
- `Update(responder, pages)` and `UpdateMessage(client, channelID, messageID, pages)` replace an existing message with a
  paginator, for example from a button click.
- The text-command part needs the privileged **Message Content** intent; the slash-command part doesn't.

## Configuration

`paginator.New` takes functional options. Defaults are shown in brackets.

| Option | Effect |
|---|---|
| `WithTimeout(d)` | How long a paginator lives (`5m`). Measured from creation or from the last click, depending on `ExpireMode`. |
| `WithCleanupInterval(d)` | How often expired paginators are removed (`30s`) |
| `WithEmbedColor(c)` | Color set on every page embed (`0x4c50c1`) |
| `WithNoPermissionMessage(s)` | Ephemeral reply when someone other than `Creator` clicks |
| `WithCustomIDPrefix(s)` | Custom ID prefix (`paginator`). Don't start it with `/`, or `disgo/handler` will try to route the clicks. |
| `WithButtonsConfig(cfg)` | Which buttons to show and what they look like |

### Custom buttons

Each button in `ButtonsConfig` is a `*ComponentOptions`. Set one to `nil` to hide that button:

```go
manager := paginator.New(paginator.WithButtonsConfig(paginator.ButtonsConfig{
	Back: &paginator.ComponentOptions{
		Emoji: discord.ComponentEmoji{Name: "⬅️"},
		Label: "Back",
		Style: discord.ButtonStyleSecondary,
	},
	Next: &paginator.ComponentOptions{
		Emoji: discord.ComponentEmoji{Name: "➡️"},
		Label: "Next",
		Style: discord.ButtonStyleSecondary,
	},
	// First, Stop and Last are nil, so those buttons are not shown
}))
```

`WithButtonsConfig` replaces the whole default set, so list every button you want to keep. "Back"/"First" are
disabled on the first page and "Next"/"Last" on the last page.

## Expiry and restarts

- When a paginator expires (or someone presses 🗑), it's removed from memory. Its buttons stay on the message until
  someone clicks one. The manager then removes them.
- State is **in memory only**. After a restart, every old paginator behaves like an expired one.
- `ExpireModeAfterCreation` (the zero value) expires a paginator `WithTimeout` after it was created, no matter how often it's used.
  `ExpireModeAfterLastUsage` resets the timer on every click.

## See also

- [Components](/docs/disgo/components): build your own button interactions
- [Handler](/docs/disgo/handler)
- [`_example/main.go`](https://github.com/disgoorg/paginator/blob/master/_example/main.go) in the paginator repository
