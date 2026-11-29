---
title: Interactions
weight: 7
description: Receive and respond to slash commands, components, autocomplete and modals, including deferring, ephemeral replies and follow-ups.
---

Whenever a user runs one of your [commands](/docs/disgo/application-commands), clicks a [button](/docs/disgo/components), picks something in a select menu, types into an autocomplete option or submits a [modal](/docs/disgo/modals), Discord sends your app an **interaction**. This page explains the interaction types, how DisGo delivers them and every way to respond.

## Interaction types

| Type | `discord` struct | Raw event | [Handler](/docs/disgo/handler) event |
| --- | --- | --- | --- |
| Application command (slash, user, message) | `ApplicationCommandInteraction` | `events.ApplicationCommandInteractionCreate` | `*handler.CommandEvent` |
| Component (button, select menu) | `ComponentInteraction` | `events.ComponentInteractionCreate` | `*handler.ComponentEvent` |
| Autocomplete | `AutocompleteInteraction` | `events.AutocompleteInteractionCreate` | `*handler.AutocompleteEvent` |
| Modal submit | `ModalSubmitInteraction` | `events.ModalSubmitInteractionCreate` | `*handler.ModalEvent` |
| Any of the above | `discord.Interaction` | `events.InteractionCreate` | `*handler.InteractionEvent` |

Interactions arrive through the [gateway](/docs/disgo/gateway) by default. Interactions don't need any [intents](/docs/disgo/gateway). You can also receive them over an [HTTP endpoint](/docs/disgo/http-interactions) — the events and response methods are identical.

## The 3-second rule

You **must respond within 3 seconds**, otherwise the user sees *"The application did not respond"* and the interaction token becomes useless. Each interaction can only be responded to **once**; everything after that goes through follow-up messages.

If your work might take longer (database queries, HTTP calls, music search...), **defer** first. Deferring acknowledges the interaction immediately and gives you **15 minutes** to send the real response. After 15 minutes the interaction token expires and you can no longer edit the response or send follow-ups.

## Listening to interactions

With plain event listeners you get one event per interaction type:

```go
client, err := disgo.New(token,
	bot.WithDefaultGateway(),
	bot.WithEventListenerFunc(onCommand),
	bot.WithEventListenerFunc(onComponent),
	bot.WithEventListenerFunc(onAutocomplete),
	bot.WithEventListenerFunc(onModalSubmit),
)
```

```go
func onCommand(e *events.ApplicationCommandInteractionCreate) {
	switch data := e.Data.(type) {
	case discord.SlashCommandInteractionData:
		if data.CommandName() == "ping" {
			_ = e.CreateMessage(discord.MessageCreate{Content: "Pong!"})
		}
	case discord.UserCommandInteractionData:
		_ = e.CreateMessage(discord.MessageCreate{Content: "Hi " + data.TargetUser().Mention()})
	case discord.MessageCommandInteractionData:
		_ = e.CreateMessage(discord.MessageCreate{Content: "That message has " + fmt.Sprint(len(data.TargetMessage().Content)) + " characters"})
	}
}
```

For anything beyond a couple of commands, use the [handler](/docs/disgo/handler) router instead. It routes by command name and custom ID and lets your handlers return errors:

```go
r := handler.New()
r.SlashCommand("/ping", func(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{Content: "Pong!"})
})

client, err := disgo.New(token,
	bot.WithDefaultGateway(),
	bot.WithEventListeners(r),
)
```

The handler events embed the raw events, so every method below works on both.

## Responding

The response methods depend on the interaction type:

| Method | Commands | Components | Autocomplete | Modal submit |
| --- | :---: | :---: | :---: | :---: |
| `CreateMessage` | ✅ | ✅ | | ✅ |
| `DeferCreateMessage` | ✅ | ✅ | | ✅ |
| `UpdateMessage` | | ✅ | | ✅ ¹ |
| `DeferUpdateMessage` | | ✅ | | ✅ ¹ |
| `Modal` | ✅ | ✅ | | |
| `AutocompleteResult` | | | ✅ | |

¹ only when the modal was opened from a component; it edits the component's message.

### Sending a message

```go
_ = e.CreateMessage(discord.MessageCreate{Content: "Pong!"})
```

`discord.MessageCreate` supports everything a normal message does: embeds, files, components, allowed mentions, polls... There is also a builder style:

```go
_ = e.CreateMessage(discord.NewMessageCreate().
	WithContent("hi").
	WithEphemeral(true),
)
```

### Ephemeral responses

Ephemeral messages are only visible to the user who triggered the interaction and can be dismissed. Set the `discord.MessageFlagEphemeral` flag:

```go
_ = e.CreateMessage(discord.MessageCreate{
	Content: "Only you can see this",
	Flags:   discord.MessageFlagEphemeral,
})
```

Combine several flags with `Add`, e.g. `discord.MessageFlagIsComponentsV2.Add(discord.MessageFlagEphemeral)`. A response can only be made ephemeral when it's created — you can't change it later.

### Deferring

Defer when you need more than 3 seconds. `DeferCreateMessage(ephemeral)` shows *"Bot is thinking..."*; you then edit that placeholder with `UpdateInteractionResponse`:

```go
func slowCommand(e *events.ApplicationCommandInteractionCreate) {
	// 1. acknowledge within 3 seconds: shows "Bot is thinking..."
	if err := e.DeferCreateMessage(false); err != nil {
		e.Client().Logger.Error("failed to defer", slog.Any("err", err))
		return
	}

	// 2. do the slow work (you now have 15 minutes)
	time.Sleep(5 * time.Second)

	// 3. edit the original "thinking" response
	_, err := e.Client().Rest.UpdateInteractionResponse(e.ApplicationID(), e.Token(), discord.MessageUpdate{}.
		WithContent("Done after 5 seconds!"),
	)
	if err != nil {
		e.Client().Logger.Error("failed to update response", slog.Any("err", err))
	}
}
```

The handler events have shortcuts for the REST calls, so the same thing with the handler package is:

```go
r.SlashCommand("/slow", func(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	if err := e.DeferCreateMessage(true); err != nil { // true = ephemeral
		return err
	}
	time.Sleep(5 * time.Second)
	_, err := e.UpdateInteractionResponse(discord.MessageUpdate{}.WithContent("Done!"))
	return err
})
```

The ephemeral choice is made when deferring; the final message inherits it.

{{< callout type="warning" >}}
Event listeners run on the gateway's event goroutine by default. A handler that sleeps or blocks delays **all** following events. Run slow work in a goroutine (`go func() { ... }()`), use the handler package's [`middleware.Go`](/docs/disgo/handler#middlewares), or enable async event handling with `bot.WithEventManagerConfigOpts(bot.WithAsyncEventsEnabled())`.
{{< /callout >}}

### Updating the component's message

For component interactions you can edit the message the button or select menu is attached to instead of sending a new one. That's how you build counters, pagination or "disable after click":

```go
func onComponent(e *events.ComponentInteractionCreate) {
	switch e.Data.CustomID() {
	case "count":
		// edit the message the button is attached to
		_ = e.UpdateMessage(discord.MessageUpdate{}.WithContent("Clicked by " + e.User().Username))
	case "silent":
		// acknowledge without changing anything (yet), then edit later
		_ = e.DeferUpdateMessage()
		_, _ = e.Client().Rest.UpdateInteractionResponse(e.ApplicationID(), e.Token(), discord.MessageUpdate{}.WithContent("updated later"))
	case "reply":
		_ = e.CreateMessage(discord.MessageCreate{Content: "A brand new message", Flags: discord.MessageFlagEphemeral})
	}
}
```

`DeferUpdateMessage` shows no loading state at all. `e.Message` holds the message the component belongs to.

### Opening a modal

Commands and components can answer with a [modal](/docs/disgo/modals) (a popup form). Opening a modal **is** the response, so you can't defer first — open it right away:

```go
_ = e.Modal(discord.NewModalCreate("feedback", "Feedback").
	AddLabel("Your feedback", discord.NewParagraphTextInput("text")))
```

The submitted modal arrives as a new `ModalSubmitInteractionCreate` interaction, which you respond to like any other.

### Autocomplete results

Autocomplete interactions can only be answered with up to 25 choices — see [Autocomplete](/docs/disgo/application-commands#autocomplete):

```go
func onAutocomplete(e *events.AutocompleteInteractionCreate) {
	_ = e.AutocompleteResult([]discord.AutocompleteChoice{
		discord.AutocompleteChoiceString{Name: "Option A", Value: "a"},
		discord.AutocompleteChoiceString{Name: "Option B", Value: "b"},
	})
}
```

## Follow-ups and editing the response

After the initial response, use the interaction token for everything else (valid for 15 minutes):

| Action | REST method (`client.Rest`) | Handler event shortcut |
| --- | --- | --- |
| Get the original response | `GetInteractionResponse` | `e.GetInteractionResponse()` |
| Edit the original response | `UpdateInteractionResponse` | `e.UpdateInteractionResponse(update)` |
| Delete the original response | `DeleteInteractionResponse` | `e.DeleteInteractionResponse()` |
| Send another message | `CreateFollowupMessage` | `e.CreateFollowupMessage(create)` |
| Edit a follow-up | `UpdateFollowupMessage` | `e.UpdateFollowupMessage(id, update)` |
| Delete a follow-up | `DeleteFollowupMessage` | `e.DeleteFollowupMessage(id)` |
| Get a follow-up | `GetFollowupMessage` | `e.GetFollowupMessage(id)` |

With the raw events you pass the application ID and token yourself:

```go
_ = e.CreateMessage(discord.MessageCreate{Content: "First!"})

r := e.Client().Rest
msg, err := r.CreateFollowupMessage(e.ApplicationID(), e.Token(), discord.MessageCreate{
	Content: "Second, as a follow-up",
})
if err != nil {
	return
}
_, _ = r.UpdateFollowupMessage(e.ApplicationID(), e.Token(), msg.ID, discord.MessageUpdate{}.WithContent("Second (edited)"))
_ = r.DeleteFollowupMessage(e.ApplicationID(), e.Token(), msg.ID)
```

With the handler package it's shorter:

```go
r.SlashCommand("/followup", func(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	if err := e.CreateMessage(discord.MessageCreate{Content: "First!"}); err != nil {
		return err
	}
	msg, err := e.CreateFollowupMessage(discord.MessageCreate{Content: "Second!"})
	if err != nil {
		return err
	}
	if _, err = e.UpdateFollowupMessage(msg.ID, discord.MessageUpdate{}.WithContent("Second (edited)")); err != nil {
		return err
	}
	return e.DeleteFollowupMessage(msg.ID)
})
```

Follow-ups can be ephemeral too (set the flag on the `MessageCreate`).

{{< callout type="info" >}}
Interaction responses and follow-ups work even where your bot can't normally post (for example user-installed commands in foreign servers, or channels where it lacks *Send Messages*). Prefer them over `client.Rest.CreateMessage` when replying to a user.
{{< /callout >}}

## Interaction context

Every interaction carries information about who used it and where. These methods exist on all interaction types:

```go
func info(e *events.ApplicationCommandInteractionCreate) {
	user := e.User() // always set, also in DMs
	content := fmt.Sprintf("Hi %s! Locale: %s, context: %d\n", user.Username, e.Locale(), e.Context())

	if guildID := e.GuildID(); guildID != nil {
		member := e.Member() // only set inside guilds
		content += fmt.Sprintf("Guild: %s, you joined at %s\n", guildID, member.JoinedAt)
		if member.Permissions.Has(discord.PermissionManageGuild) {
			content += "You can manage this server.\n"
		}
	} else {
		content += "We are in a DM or group DM.\n"
	}

	if appPerms := e.AppPermissions(); appPerms != nil && !appPerms.Has(discord.PermissionSendMessages) {
		content += "I can't send normal messages here, but I can still answer interactions.\n"
	}

	if _, ok := e.AuthorizingIntegrationOwners()[discord.ApplicationIntegrationTypeUserInstall]; ok {
		content += "This command was run through a user install.\n"
	}

	content += "Channel: " + e.Channel().ID().String()

	if guild, ok := e.Guild(); ok {
		content += "\nGuild name (from cache): " + guild.Name
	}

	_ = e.CreateMessage(discord.MessageCreate{Content: content, Flags: discord.MessageFlagEphemeral})
}
```

| Method | Description |
| --- | --- |
| `User()` | The user who triggered the interaction (in guilds this is the member's user). |
| `Member()` | `*discord.ResolvedMember` incl. computed `Permissions` in the channel; `nil` outside guilds. |
| `GuildID()` / `PartialGuild()` | The guild ID / a partial guild object; `nil` in DMs. |
| `Guild()` | The full guild from the [cache](/docs/disgo/cache) (event method; only works if guilds are cached — the default cache flags cache nothing). |
| `Channel()` | The channel the interaction happened in, incl. the bot's `Permissions` there. |
| `AppPermissions()` | Permissions your app has in this channel. |
| `Context()` | `InteractionContextTypeGuild`, `...BotDM` or `...PrivateChannel`. |
| `AuthorizingIntegrationOwners()` | Which install (guild/user) made this interaction possible. |
| `Locale()` / `GuildLocale()` | The user's client language / the guild's preferred language. |
| `Entitlements()` | The user's [monetization](https://discord.com/developers/docs/monetization/overview) entitlements. |

## Low-level responses

All helpers end up calling `e.Respond(responseType, data)`. You rarely need it, but it's there:

```go
_ = e.Respond(discord.InteractionResponseTypeCreateMessage, discord.MessageCreate{Content: "raw"})
```

`Acknowledge()` exists for [HTTP interactions](/docs/disgo/http-interactions) only: it answers the webhook with `202 Accepted` so you can send the real response yourself via `client.Rest.CreateInteractionResponse` (or `CreateInteractionResponseWithCallback` to get the created message back).

## Full example

{{< details title="main.go" >}}
```go {filename="main.go"}
package main

import (
	"context"
	"fmt"
	"log/slog"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/disgoorg/snowflake/v2"

	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/disgo/handler/middleware"
)

var (
	token   = os.Getenv("DISCORD_BOT_TOKEN")
	guildID = snowflake.GetEnv("DISCORD_GUILD_ID")

	commands = []discord.ApplicationCommandCreate{
		discord.SlashCommandCreate{Name: "slow", Description: "Takes a while"},
		discord.SlashCommandCreate{Name: "counter", Description: "A button counter"},
	}
)

func main() {
	r := handler.New()
	r.Use(middleware.Go) // run every handler in its own goroutine
	r.SlashCommand("/slow", onSlow)
	r.SlashCommand("/counter", onCounter)
	r.ButtonComponent("/counter/increment", onIncrement)

	client, err := disgo.New(token,
		bot.WithDefaultGateway(),
		bot.WithEventListeners(r),
	)
	if err != nil {
		slog.Error("error while building client", slog.Any("err", err))
		return
	}
	defer client.Close(context.TODO())

	if err = handler.SyncCommands(client, commands, []snowflake.ID{guildID}); err != nil {
		slog.Error("error while syncing commands", slog.Any("err", err))
		return
	}

	if err = client.OpenGateway(context.TODO()); err != nil {
		slog.Error("error while connecting to gateway", slog.Any("err", err))
		return
	}

	slog.Info("bot is running, press CTRL-C to exit")
	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
}

func onSlow(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	if err := e.DeferCreateMessage(true); err != nil {
		return err
	}
	time.Sleep(5 * time.Second)
	if _, err := e.UpdateInteractionResponse(discord.MessageUpdate{}.WithContent("Done!")); err != nil {
		return err
	}
	_, err := e.CreateFollowupMessage(discord.MessageCreate{
		Content: "This is a follow-up only you can see",
		Flags:   discord.MessageFlagEphemeral,
	})
	return err
}

func onCounter(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Clicks: 0",
		Components: []discord.LayoutComponent{
			discord.NewActionRow(discord.NewPrimaryButton("+1", "/counter/increment")),
		},
	})
}

func onIncrement(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	var clicks int
	_, _ = fmt.Sscanf(e.Message.Content, "Clicks: %d", &clicks)
	return e.UpdateMessage(discord.MessageUpdate{}.WithContentf("Clicks: %d", clicks+1))
}
```
{{< /details >}}

## See also

- [Application commands](/docs/disgo/application-commands)
- [Handler](/docs/disgo/handler)
- [Components](/docs/disgo/components) and [Modals](/docs/disgo/modals)
- [HTTP interactions](/docs/disgo/http-interactions)
- Discord docs: [Receiving and Responding](https://discord.com/developers/docs/interactions/receiving-and-responding)
