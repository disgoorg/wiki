---
title: Events
weight: 4
description: Listening to Discord events with listener funcs, channels and the ListenerAdapter, plus waiting for events and collectors.
---

DisGo turns raw gateway (and HTTP) payloads into typed events from the [`events`](https://pkg.go.dev/github.com/disgoorg/disgo/events) package, updates the [cache](/docs/disgo/cache) and dispatches the events to your listeners. Every event embeds `*events.GenericEvent`, so you can always call `e.Client()`, `e.SequenceNumber()` and `e.ShardID()`.

{{< callout type="info" >}}
You only receive gateway events for which you enabled the matching [intent](/docs/disgo/gateway#intents). If a listener never fires, check your intents first.
{{< /callout >}}

## Listener functions

The easiest way is a typed function. DisGo uses generics to only call it for the event type in its signature:

```go
client, err := disgo.New(token,
	bot.WithGatewayConfigOpts(gateway.WithIntents(gateway.IntentGuildMessages, gateway.IntentMessageContent)),
	bot.WithEventListenerFunc(onMessageCreate),
)

func onMessageCreate(e *events.MessageCreate) {
	if e.Message.Author.Bot {
		return
	}
	// ...
}
```

`bot.WithEventListenerFunc(f)` is shorthand for `bot.WithEventListeners(bot.NewListenerFunc(f))`. You can also add and remove listeners at runtime:

```go
listener := bot.NewListenerFunc(func(e *events.GuildReady) {
	slog.Info("guild ready", slog.String("guild_id", e.GuildID.String()))
})
client.AddEventListeners(listener)
// later
client.RemoveEventListeners(listener)
```

A listener typed as `func(e bot.Event)` receives **every** event.

## Listener channels

`bot.WithEventListenerChan` delivers events into a channel you consume yourself:

```go
messages := make(chan *events.MessageCreate)
go func() {
	for e := range messages {
		slog.Info("message", slog.String("content", e.Message.Content))
	}
}()

client, err := disgo.New(token,
	bot.WithDefaultGateway(),
	bot.WithEventListenerChan(messages),
)
```

The send is blocking: if nobody reads the channel, event dispatch stalls.

## ListenerAdapter

[`events.ListenerAdapter`](https://pkg.go.dev/github.com/disgoorg/disgo/events#ListenerAdapter) is a struct with one `On…` field per event. Set the ones you care about:

```go
bot.WithEventListeners(&events.ListenerAdapter{
	OnGuildMessageCreate: func(e *events.GuildMessageCreate) {
		slog.Info("guild message", slog.String("guild_id", e.GuildID.String()))
	},
	OnDMMessageCreate: func(e *events.DMMessageCreate) {
		slog.Info("dm message", slog.String("channel_id", e.ChannelID.String()))
	},
})
```

## Custom listeners

Anything that implements [`bot.EventListener`](https://pkg.go.dev/github.com/disgoorg/disgo/bot#EventListener) (`OnEvent(bot.Event)`) can be registered. That's useful for grouping related handlers in a struct that holds dependencies (database, config):

```go
type memberLogger struct {
	logChannel snowflake.ID
}

func (l *memberLogger) OnEvent(event bot.Event) {
	switch e := event.(type) {
	case *events.GuildMemberJoin:
		_, _ = e.Client().Rest.CreateMessage(l.logChannel, discord.NewMessageCreate().
			WithContentf("%s joined", e.Member.Mention()))
	case *events.GuildMemberLeave:
		_, _ = e.Client().Rest.CreateMessage(l.logChannel, discord.NewMessageCreate().
			WithContentf("%s left", e.User.Username))
	}
}

// bot.WithEventListeners(&memberLogger{logChannel: id})
```

For slash commands and components, use the [handler](/docs/disgo/handler) package instead of hand-written switches: its router is itself an `EventListener`.

## Generic and specific events

Many actions produce **several** events, from generic to specific. A message sent in a guild dispatches both `events.MessageCreate` (all messages) and `events.GuildMessageCreate` (guild only); in a DM you get `MessageCreate` and `DMMessageCreate`. Listen to the one that fits; listening to both means handling the message twice.

Types named `Generic…` (`GenericGuild`, `GenericGuildMember`, `GenericMessage`, `GenericGuildChannel`, …) hold the fields shared by a family of events and are **embedded** in the concrete events. They are never dispatched on their own, so `bot.NewListenerFunc(func(e *events.GenericGuild) {...})` will never fire. Listen to concrete events and use the shared fields:

```go
func onGuildMessage(e *events.GuildMessageCreate) {
	// fields from the embedded *GenericGuildMessage
	_ = e.GuildID
	_ = e.ChannelID
	_ = e.Message

	// helpers that read from the cache
	if guild, ok := e.Guild(); ok {
		slog.Info("message in", slog.String("guild", guild.Name))
	}
}
```

Update and delete events often carry the previous state from the cache, e.g. `GuildMessageUpdate.OldMessage`, `GuildUpdate.OldGuild` or `GuildMemberUpdate.OldMember`. These are only filled if the corresponding [cache flag](/docs/disgo/cache) is enabled.

## Event list

A selection of the most used events, grouped by area. See the [`ListenerAdapter`](https://pkg.go.dev/github.com/disgoorg/disgo/events#ListenerAdapter) for the complete list.

| Area | Events | Intent |
| --- | --- | --- |
| Connection | `Ready`, `Resumed`, `HeartbeatAck`, `Raw` | none |
| Guilds | `GuildReady`, `GuildsReady`, `GuildJoin`, `GuildLeave`, `GuildUpdate`, `GuildAvailable`, `GuildUnavailable` | `IntentGuilds` |
| Moderation | `GuildBan`, `GuildUnban`, `GuildAuditLogEntryCreate` | `IntentGuildModeration` |
| Channels & threads | `GuildChannelCreate`/`Update`/`Delete`, `GuildChannelPinsUpdate`, `ThreadCreate`/`Update`/`Delete`, `ThreadMemberAdd`/`Remove` | `IntentGuilds` |
| Roles | `RoleCreate`, `RoleUpdate`, `RoleDelete` | `IntentGuilds` |
| Members | `GuildMemberJoin`, `GuildMemberUpdate`, `GuildMemberLeave` | `IntentGuildMembers` |
| Messages | `MessageCreate`/`Update`/`Delete`, `GuildMessageCreate`/`Update`/`Delete`, `DMMessageCreate`/`Update`/`Delete` | `IntentGuildMessages`, `IntentDirectMessages` |
| Reactions | `MessageReactionAdd`/`Remove`/`RemoveAll`/`RemoveEmoji`, plus `Guild…` and `DM…` variants | `IntentGuildMessageReactions`, `IntentDirectMessageReactions` |
| Polls | `MessagePollVoteAdd`/`Remove`, plus `Guild…` and `DM…` variants | `IntentGuildMessagePolls`, `IntentDirectMessagePolls` |
| Typing | `UserTypingStart`, `GuildMemberTypingStart`, `DMUserTypingStart` | `…Typing` intents |
| Voice | `GuildVoiceJoin`, `GuildVoiceMove`, `GuildVoiceLeave`, `GuildVoiceStateUpdate`, `VoiceServerUpdate` | `IntentGuildVoiceStates` |
| Presence | `PresenceUpdate`, `UserStatusUpdate`, `UserActivityStart`/`Update`/`Stop` | `IntentGuildPresences` |
| Interactions | `InteractionCreate`, `ApplicationCommandInteractionCreate`, `ComponentInteractionCreate`, `AutocompleteInteractionCreate`, `ModalSubmitInteractionCreate` | none |
| Expressions | `EmojiCreate`/`Update`/`Delete`, `StickerCreate`/`Update`/`Delete`, `GuildSoundboardSound…` | `IntentGuildExpressions` |
| Scheduled events | `GuildScheduledEventCreate`/`Update`/`Delete`, `GuildScheduledEventUserAdd`/`Remove` | `IntentGuildScheduledEvents` |
| Auto moderation | `AutoModerationRuleCreate`/`Update`/`Delete`, `AutoModerationActionExecution` | `IntentAutoModeration…` |
| Monetization | `EntitlementCreate`/`Update`/`Delete`, `SubscriptionCreate`/`Update`/`Delete` | none |
| Other | `InviteCreate`/`Delete`, `WebhooksUpdate`, `IntegrationCreate`/`Update`/`Delete`, `StageInstanceCreate`/`Update`/`Delete`, `SelfUpdate`, `UserUpdate` | various |

Interaction events are covered in [Interactions](/docs/disgo/interactions).

## Synchronous vs. async dispatch

By default, events are dispatched **synchronously and in order**: DisGo calls every listener for an event one after another, and the next gateway event is processed only after all listeners returned. That preserves event order and keeps the cache consistent, but a slow listener (a long REST call, a database query, `time.Sleep`) delays every other event.

You have two options:

- Start a goroutine for slow work inside your listener (`go doSlowThing(e)`).
- Enable async dispatch, which runs each listener call in its own goroutine:

```go
bot.WithEventManagerConfigOpts(bot.WithAsyncEventsEnabled())
```

With async dispatch, ordering between events is no longer guaranteed. In both modes, panics in listeners are recovered and logged, so one bad handler doesn't crash your bot.

## Waiting for an event

[`bot.WaitForEvent`](https://pkg.go.dev/github.com/disgoorg/disgo/bot#WaitForEvent) blocks until an event matching a filter arrives or the context is done. It takes a filter func, an action func and a cancel func (called on timeout):

```go
func quiz(e *events.MessageCreate) {
	client := e.Client()
	_, _ = client.Rest.CreateMessage(e.ChannelID, discord.NewMessageCreate().
		WithContent("What is 2 + 2? You have 15 seconds."))

	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
	defer cancel()

	bot.WaitForEvent(client, ctx,
		// filter: only the same user in the same channel
		func(e2 *events.MessageCreate) bool {
			return e2.ChannelID == e.ChannelID && e2.Message.Author.ID == e.Message.Author.ID
		},
		// action: called with the first matching event
		func(e2 *events.MessageCreate) {
			reply := "Wrong!"
			if e2.Message.Content == "4" {
				reply = "Correct!"
			}
			_, _ = client.Rest.CreateMessage(e2.ChannelID, discord.NewMessageCreate().WithContent(reply))
		},
		// cancel: called when ctx is done first
		func() {
			_, _ = client.Rest.CreateMessage(e.ChannelID, discord.NewMessageCreate().WithContent("Time's up!"))
		},
	)
}

func onMessageCreate(e *events.MessageCreate) {
	if !e.Message.Author.Bot && e.Message.Content == "!quiz" {
		go quiz(e) // must not block the listener, see below
	}
}
```

{{< callout type="warning" >}}
**Always call `WaitForEvent` and `NewEventCollector` from a new goroutine** when you're inside a listener. They register a temporary listener, and with the default synchronous dispatch the event manager is busy running your listener, so waiting inline deadlocks your bot.
{{< /callout >}}

## Event collectors

[`bot.NewEventCollector`](https://pkg.go.dev/github.com/disgoorg/disgo/bot#NewEventCollector) returns a channel of all matching events and a stop function. Use it to collect several events, like the [`_examples/message_collector`](https://github.com/disgoorg/disgo/tree/master/_examples/message_collector) example:

```go
func collect(e *events.MessageCreate) {
	client := e.Client()
	ch, stop := bot.NewEventCollector(client, func(e2 *events.MessageCreate) bool {
		return e2.ChannelID == e.ChannelID && e2.Message.Author.ID == e.Message.Author.ID
	})
	defer stop() // always stop the collector, it removes the listener and closes ch

	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	var answers []string
	for len(answers) < 3 {
		select {
		case <-ctx.Done():
			return
		case e2 := <-ch:
			answers = append(answers, e2.Message.Content)
		}
	}
	_, _ = client.Rest.CreateMessage(e.ChannelID, discord.NewMessageCreate().
		WithContentf("You said: %v", answers))
}
```

The collector channel is unbuffered: keep reading from it until you call `stop()`, otherwise event dispatch blocks.

For buttons, prefer stateless component handlers with custom IDs via the [handler](/docs/disgo/handler); collectors don't survive restarts.

## See also

- [Gateway](/docs/disgo/gateway): intents and connection events
- [Interactions](/docs/disgo/interactions): responding to interaction events
- [Event handling guide](/guide/disgo-bot/setting-up-your-bot/event-handling)
- [`_examples/listening_events`](https://github.com/disgoorg/disgo/tree/master/_examples/listening_events)
- [Go reference: events](https://pkg.go.dev/github.com/disgoorg/disgo/events)
