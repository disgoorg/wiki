---
title: Feedback Form
weight: 4
description: Collect feedback with a modal, post it to a staff channel and let staff mark it as resolved with a button.
prev: guide/building-features/role-picker
next: guide/music-bot/lavalink-setup
---

In this guide we'll give members a way to reach your staff team. `/feedback` opens a **modal** (a popup form). When it's submitted, the bot posts the feedback as an embed to a private staff channel, with a **Resolve** button that staff can click once they've taken care of it.

You'll learn how to:

- open a modal with short and paragraph **text inputs**,
- validate the submitted values,
- pass configuration into handlers with a **closure**,
- edit a message from a button click with `UpdateMessage`,
- check the clicking member's permissions.

If you did the [buttons and modal exercise](/guide/disgo-bot/setting-up-your-bot/next-steps), some of this will look familiar — now we'll turn it into a real feature.

{{% steps %}}

### Create a staff channel

Create a text channel only your staff can see, for example `#feedback`, and make sure your bot can **view** it, **send messages** and **embed links** there. Copy the channel ID (right-click the channel → **Copy Channel ID**, with Developer Mode enabled).

Our bot reads it from a new `[feedback]` section in the [config file](/guide/disgo-bot/setting-up-your-bot/project-setup#creating-the-config-file). Add it to both `config.toml` (with the real channel ID) and `config.example.toml` (with a placeholder):

```toml {filename="config.toml", hl_lines=["7-9"]}
[bot]
# Your bot token from the Discord Developer Portal. Keep it secret!
token = "your-bot-token"
# The ID of the server you test your bot in. No quotes: IDs are numbers.
guild_id = 123456789012345678

[feedback]
# The channel where feedback is posted
channel_id = 123456789012345678
```

Then teach `config.go` about the new section. Add a field for it to `Config` and a struct that matches its keys:

```go {filename="config.go", hl_lines=[3, "11-13"]}
type Config struct {
	Bot      BotConfig      `toml:"bot"`
	Feedback FeedbackConfig `toml:"feedback"`
}

type BotConfig struct {
	Token   string       `toml:"token"`
	GuildID snowflake.ID `toml:"guild_id"`
}

type FeedbackConfig struct {
	ChannelID snowflake.ID `toml:"channel_id"`
}
```

Since `LoadConfig` rejects unknown keys, forgetting this step makes the bot stop with a `failed to decode config` error. A *missing* key isn't an error though, it just stays `0`. So in `main.go`, stop early if the channel isn't set, right after loading the config:

```go {filename="main.go", hl_lines=["5-7"]}
	cfg, err := LoadConfig(*configPath)
	if err != nil {
		panic(err)
	}
	if cfg.Feedback.ChannelID == 0 {
		panic("feedback.channel_id is not set in the config file")
	}
```

### Open the modal

Create `commands/feedback.go` with the command and a handler that opens the modal:

```go {filename="commands/feedback.go"}
var feedbackCommand = discord.SlashCommandCreate{
	Name:        "feedback",
	Description: "Send feedback to the server staff",
	Contexts:    []discord.InteractionContextType{discord.InteractionContextTypeGuild},
}

// FeedbackCommandHandler opens the feedback modal.
func FeedbackCommandHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.Modal(discord.NewModalCreate("/feedback/submit", "Send feedback").
		AddLabel("Topic", discord.NewShortTextInput("topic").
			WithPlaceholder("What is your feedback about?").
			WithMinLength(3).
			WithMaxLength(100).
			WithRequired(true),
		).
		AddLabel("Details", discord.NewParagraphTextInput("details").
			WithPlaceholder("Tell us more...").
			WithMinLength(10).
			WithMaxLength(1000).
			WithRequired(true),
		),
	)
}
```

- The modal's custom ID `/feedback/submit` is how we'll route the submission, just like with buttons.
- Every input sits in a **label**, which shows the question above it.
- A **short** text input is a single line, a **paragraph** input is a big multi-line text box.
- `WithMinLength`, `WithMaxLength` and `WithRequired` are enforced by Discord: members can't submit the form until the values fit.

Add `feedbackCommand` to the `Commands` slice in `commands/commands.go`.

{{< callout type="warning" >}}
A modal must be the **first** response to an interaction. You can't defer and open a modal afterwards, and you can't open a modal in response to another modal submission.
{{< /callout >}}

### Handle the submission

When the member clicks *Submit*, we receive a modal submit interaction. Our handler needs to know the staff channel ID — but handler functions have a fixed signature, so how do we pass it in?

With a **closure**: a function that *returns* the handler. The inner function can use `staffChannelID` from the outer function:

```go {filename="commands/feedback.go"}
const (
	colorOpen     = 0xFEE75C // yellow
	colorResolved = 0x57F287 // green
)

// FeedbackSubmitHandler returns the handler for submitted feedback modals.
// It posts the feedback to the staff channel.
func FeedbackSubmitHandler(staffChannelID snowflake.ID) handler.ModalHandler {
	return func(e *handler.ModalEvent) error {
		topic := strings.TrimSpace(e.Data.Text("topic"))
		details := strings.TrimSpace(e.Data.Text("details"))

		// Discord enforces the min length, but "          " is 10 characters too.
		if len(topic) < 3 || len(details) < 10 {
			return e.CreateMessage(discord.NewMessageCreate().
				WithContent("Please write a little more, your feedback looks empty. 🙂").
				WithEphemeral(true),
			)
		}

		user := e.User()
		embed := discord.NewEmbed().
			WithAuthor(user.EffectiveName(), "", user.EffectiveAvatarURL()).
			WithTitle(topic).
			WithDescription(details).
			AddField("From", fmt.Sprintf("%s (`%s`)", user.Mention(), user.ID), false).
			WithColor(colorOpen).
			WithFooterText("Open").
			WithTimestamp(time.Now())

		_, err := e.Client().Rest.CreateMessage(staffChannelID, discord.NewMessageCreate().
			WithEmbeds(embed).
			AddActionRow(discord.NewSuccessButton("Resolve", "/feedback/resolve")),
		)
		if err != nil {
			slog.Error("failed to post feedback", slog.Any("err", err))
			return e.CreateMessage(discord.NewMessageCreate().
				WithContent("Sorry, I couldn't deliver your feedback. Please try again later.").
				WithEphemeral(true),
			)
		}

		return e.CreateMessage(discord.NewMessageCreate().
			WithContent("Thanks! Your feedback was sent to the staff team. 💌").
			WithEphemeral(true),
		)
	}
}
```

Step by step:

1. `e.Data.Text("topic")` reads the value of the text input with the custom ID `topic`.
2. **Never trust input blindly.** Discord checks the length, but a text full of spaces passes that check. We trim whitespace and validate again. If something's wrong, we tell the member with an ephemeral message.
3. We build an embed with the member as the **author**, the topic as title and the details as description. The *From* field contains a mention and the user ID, so staff can find the member later.
4. The message gets a green **Resolve** button with the custom ID `/feedback/resolve`.
5. Finally, the member gets an **ephemeral** confirmation — or an apology if posting failed (for example because the bot can't see the staff channel).

### Resolve the feedback

When staff click **Resolve**, we **edit** the feedback message: the embed turns green, gets a ✅ and a *"Resolved by …"* footer, and the button is disabled.

```go {filename="commands/feedback.go"}
// FeedbackResolveHandler marks a feedback message as resolved.
func FeedbackResolveHandler(data discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	// Only staff should resolve feedback. The member's permissions in this channel are part of the interaction.
	if member := e.Member(); member == nil || !member.Permissions.Has(discord.PermissionManageMessages) {
		return e.CreateMessage(discord.NewMessageCreate().
			WithContent("You need the **Manage Messages** permission to resolve feedback.").
			WithEphemeral(true),
		)
	}

	if len(e.Message.Embeds) == 0 {
		return nil
	}
	embed := e.Message.Embeds[0]
	embed = embed.
		WithTitle("✅ " + embed.Title).
		WithColor(colorResolved).
		WithFooterText("Resolved by " + e.User().EffectiveName())

	// Edit the message the button belongs to: new embed, disabled button.
	return e.UpdateMessage(discord.NewMessageUpdate().
		WithEmbeds(embed).
		WithComponents(discord.NewActionRow(
			discord.NewSuccessButton("Resolved", "/feedback/resolve").WithDisabled(true),
		)),
	)
}
```

- The staff channel is private, but a misconfigured channel happens quickly. `e.Member().Permissions` contains the clicking member's permissions **in this channel**, so we can check for *Manage Messages* without any cache.
- `e.Message` is the message the button is attached to. We take its embed, change it and send it back. Since embeds are plain values, `With…` returns a modified copy.
- `e.UpdateMessage` **is** the interaction response: it edits the message in place instead of sending a new one. Like every response, it must happen within 3 seconds.
- Notice that the button handler doesn't need the staff channel ID or any stored state. Everything it needs is on the message — so old feedback messages can still be resolved after the bot restarts.

### Register the routes

In `main.go`, route the command, the modal and the button. Note that we *call* `FeedbackSubmitHandler` with the channel ID to get the actual handler:

```go {filename="main.go"}
	h := handler.New()
	h.SlashCommand("/ping", commands.PingCommandHandler)
	h.SlashCommand("/feedback", commands.FeedbackCommandHandler)
	h.Modal("/feedback/submit", commands.FeedbackSubmitHandler(cfg.Feedback.ChannelID))
	h.ButtonComponent("/feedback/resolve", commands.FeedbackResolveHandler)
```

### Try it out

Make sure `channel_id` is set in your `config.toml`, run `go run .` and use `/feedback`. Fill in the form, check the staff channel and click **Resolve**. 🎉

{{% /steps %}}

## Full code

{{< filetree/container >}}
  {{< filetree/folder name="awesome-discord-bot" >}}
    {{< filetree/folder name="commands" >}}
      {{< filetree/file name="commands.go" >}}
      {{< filetree/file name="feedback.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/file name=".gitignore" >}}
    {{< filetree/file name="config.example.toml" >}}
    {{< filetree/file name="config.go" >}}
    {{< filetree/file name="config.toml" >}}
    {{< filetree/file name="go.mod" >}}
    {{< filetree/file name="go.sum" >}}
    {{< filetree/file name="main.go" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

If you followed the previous guides, keep their commands, routes, intents and caches as well — all features work side by side.

{{< details title="commands/commands.go" closed="true" >}}

```go {filename="commands/commands.go"}
package commands

import (
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
)

var Commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "ping",
		Description: "Respond with Pong!",
	},
	feedbackCommand,
}

func PingCommandHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Pong!",
	})
}
```

{{< /details >}}

{{< details title="commands/feedback.go" >}}

```go {filename="commands/feedback.go"}
package commands

import (
	"fmt"
	"log/slog"
	"strings"
	"time"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/snowflake/v2"
)

var feedbackCommand = discord.SlashCommandCreate{
	Name:        "feedback",
	Description: "Send feedback to the server staff",
	Contexts:    []discord.InteractionContextType{discord.InteractionContextTypeGuild},
}

const (
	colorOpen     = 0xFEE75C // yellow
	colorResolved = 0x57F287 // green
)

// FeedbackCommandHandler opens the feedback modal.
func FeedbackCommandHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.Modal(discord.NewModalCreate("/feedback/submit", "Send feedback").
		AddLabel("Topic", discord.NewShortTextInput("topic").
			WithPlaceholder("What is your feedback about?").
			WithMinLength(3).
			WithMaxLength(100).
			WithRequired(true),
		).
		AddLabel("Details", discord.NewParagraphTextInput("details").
			WithPlaceholder("Tell us more...").
			WithMinLength(10).
			WithMaxLength(1000).
			WithRequired(true),
		),
	)
}

// FeedbackSubmitHandler returns the handler for submitted feedback modals.
// It posts the feedback to the staff channel.
func FeedbackSubmitHandler(staffChannelID snowflake.ID) handler.ModalHandler {
	return func(e *handler.ModalEvent) error {
		topic := strings.TrimSpace(e.Data.Text("topic"))
		details := strings.TrimSpace(e.Data.Text("details"))

		// Discord enforces the min length, but "          " is 10 characters too.
		if len(topic) < 3 || len(details) < 10 {
			return e.CreateMessage(discord.NewMessageCreate().
				WithContent("Please write a little more, your feedback looks empty. 🙂").
				WithEphemeral(true),
			)
		}

		user := e.User()
		embed := discord.NewEmbed().
			WithAuthor(user.EffectiveName(), "", user.EffectiveAvatarURL()).
			WithTitle(topic).
			WithDescription(details).
			AddField("From", fmt.Sprintf("%s (`%s`)", user.Mention(), user.ID), false).
			WithColor(colorOpen).
			WithFooterText("Open").
			WithTimestamp(time.Now())

		_, err := e.Client().Rest.CreateMessage(staffChannelID, discord.NewMessageCreate().
			WithEmbeds(embed).
			AddActionRow(discord.NewSuccessButton("Resolve", "/feedback/resolve")),
		)
		if err != nil {
			slog.Error("failed to post feedback", slog.Any("err", err))
			return e.CreateMessage(discord.NewMessageCreate().
				WithContent("Sorry, I couldn't deliver your feedback. Please try again later.").
				WithEphemeral(true),
			)
		}

		return e.CreateMessage(discord.NewMessageCreate().
			WithContent("Thanks! Your feedback was sent to the staff team. 💌").
			WithEphemeral(true),
		)
	}
}

// FeedbackResolveHandler marks a feedback message as resolved.
func FeedbackResolveHandler(data discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	// Only staff should resolve feedback. The member's permissions in this channel are part of the interaction.
	if member := e.Member(); member == nil || !member.Permissions.Has(discord.PermissionManageMessages) {
		return e.CreateMessage(discord.NewMessageCreate().
			WithContent("You need the **Manage Messages** permission to resolve feedback.").
			WithEphemeral(true),
		)
	}

	if len(e.Message.Embeds) == 0 {
		return nil
	}
	embed := e.Message.Embeds[0]
	embed = embed.
		WithTitle("✅ " + embed.Title).
		WithColor(colorResolved).
		WithFooterText("Resolved by " + e.User().EffectiveName())

	// Edit the message the button belongs to: new embed, disabled button.
	return e.UpdateMessage(discord.NewMessageUpdate().
		WithEmbeds(embed).
		WithComponents(discord.NewActionRow(
			discord.NewSuccessButton("Resolved", "/feedback/resolve").WithDisabled(true),
		)),
	)
}
```

{{< /details >}}

{{< details title="config.go" closed="true" >}}

```go {filename="config.go"}
package main

import (
	"fmt"
	"os"

	"github.com/disgoorg/snowflake/v2"
	"github.com/pelletier/go-toml/v2"
)

type Config struct {
	Bot      BotConfig      `toml:"bot"`
	Feedback FeedbackConfig `toml:"feedback"`
}

type BotConfig struct {
	Token   string       `toml:"token"`
	GuildID snowflake.ID `toml:"guild_id"`
}

type FeedbackConfig struct {
	ChannelID snowflake.ID `toml:"channel_id"`
}

func LoadConfig(path string) (Config, error) {
	file, err := os.Open(path)
	if err != nil {
		return Config{}, fmt.Errorf("failed to open config: %w", err)
	}
	defer file.Close()

	var cfg Config
	if err = toml.NewDecoder(file).DisallowUnknownFields().Decode(&cfg); err != nil {
		return Config{}, fmt.Errorf("failed to decode config: %w", err)
	}
	return cfg, nil
}
```

{{< /details >}}

{{< details title="main.go" closed="true" >}}

```go {filename="main.go"}
package main

import (
	"context"
	"flag"
	"fmt"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/gateway"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/snowflake/v2"

	"awesome-discord-bot/commands"
)

func main() {
	configPath := flag.String("config", "config.toml", "path to the config file")
	flag.Parse()

	cfg, err := LoadConfig(*configPath)
	if err != nil {
		panic(err)
	}
	if cfg.Feedback.ChannelID == 0 {
		panic("feedback.channel_id is not set in the config file")
	}

	h := handler.New()
	h.SlashCommand("/ping", commands.PingCommandHandler)
	h.SlashCommand("/feedback", commands.FeedbackCommandHandler)
	h.Modal("/feedback/submit", commands.FeedbackSubmitHandler(cfg.Feedback.ChannelID))
	h.ButtonComponent("/feedback/resolve", commands.FeedbackResolveHandler)

	client, err := disgo.New(cfg.Bot.Token,
		bot.WithGatewayConfigOpts(
			gateway.WithIntents(
				gateway.IntentGuilds,
				gateway.IntentGuildMessages,
				gateway.IntentDirectMessages,
			),
		),
		bot.WithEventListenerFunc(func(e *events.Ready) {
			fmt.Println("Bot is connected as", e.User.Username)
		}),
		bot.WithEventListeners(h),
	)
	if err != nil {
		panic(err)
	}

	if err = handler.SyncCommands(client, commands.Commands, []snowflake.ID{cfg.Bot.GuildID}); err != nil {
		panic(err)
	}

	defer func() {
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		client.Close(ctx)
	}()

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err = client.OpenGateway(ctx); err != nil {
		panic(err)
	}

	fmt.Println("Bot is now running. Press CTRL+C to exit.")
	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
	fmt.Println("Shutting down bot...")
}
```

{{< /details >}}

## Ideas to extend it

- Add a **category** select menu to the modal (modals support string select menus inside labels, see [Modals](/docs/disgo/modals#modal-components)).
- **DM the member** when their feedback is resolved. The user ID is in the *From* field — or put it into the button's custom ID, e.g. `/feedback/resolve/{userID}`.
- Add a **Reply** button that opens a modal for staff and sends the answer to the member.
- Add a cooldown so members can't spam the staff channel.
- Create a **thread** for each feedback message with `e.Client().Rest.CreateThreadFromMessage` so staff can discuss it.

## What's next?

You've built four real features — nice work! 🚀 Next, we'll build something completely different: a [music bot with Lavalink](/guide/music-bot/lavalink-setup).

## See also

- [Modals](/docs/disgo/modals) — text inputs, labels and validation
- [Components](/docs/disgo/components) — buttons and updating messages
- [Interactions](/docs/disgo/interactions#updating-the-components-message) — `UpdateMessage` and other responses
- [Handler](/docs/disgo/handler) — routing commands, components and modals
