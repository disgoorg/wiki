---
title: Event Handling
prev: guide/disgo-bot/setting-up-your-bot/slash-commands
next: guide/disgo-bot/setting-up-your-bot/next-steps
weight: 4
---

So far we've only used commands to interact with our bot, but our bot can do a lot more than just respond to commands!

## What are Events?
Events are actions that happen in Discord, such as a user sending a message, a user joining a guild, a reaction being added to a message, etc.

Actually, we've used 2 of them already!<br>
- When a user uses a Slash Command, it triggers an `ApplicationCommandInteractionCreate` event, which our handler listens for and responds to.<br>
- When we start our bot, it also triggers a `Ready` event, which we can use to perform actions when the bot is fully connected and ready.

Your bot can listen for these events and respond to them accordingly.

{{< callout type="info" >}}
Which events your bot receives depends on its [gateway intents](/docs/disgo/gateway). For example, message events need `gateway.IntentGuildMessages` (and `gateway.IntentDirectMessages` for DMs), which we already enabled in our [main file](/guide/disgo-bot/setting-up-your-bot/main-file).
{{< /callout >}}

## Setting up Event Handlers
To handle events in DisGo, we write a function that takes a pointer to an event struct from the [`events`](https://pkg.go.dev/github.com/disgoorg/disgo/events) package, then register it on our bot using `bot.WithEventListenerFunc` (or `bot.WithEventListeners` for listener types like our handler) when creating the bot client.

Here's an example of replying to a user when they mention our bot:
```go {filename="main.go"}
func onMessageCreate(e *events.MessageCreate) {
	// Ignore messages from bots (including our own)
	if e.Message.Author.Bot {
		return
	}

	// Check if our bot was mentioned in the message
	for _, user := range e.Message.Mentions {
		if user.ID != e.Client().ApplicationID {
			continue
		}

		_, err := e.Client().Rest.CreateMessage(e.ChannelID, discord.MessageCreate{
			Content: "You called? 👀",
		}.WithMessageReferenceByID(e.MessageID))
		if err != nil {
			slog.Error("failed to send message", slog.Any("err", err))
		}
		return
	}
}

//... when creating the client
		bot.WithEventListenerFunc(onMessageCreate),
```
![](/images/disgo-bot/setting-up-your-bot/message-create-example.png)

A few things to note:
- `e.Client()` gives us access to the DisGo client from inside any event. `e.Client().Rest` is the [REST client](/docs/disgo/rest) we use to call Discord's API, and `e.Client().ApplicationID` is our application's ID — which is the same as our bot user's ID.
- `WithMessageReferenceByID` turns our message into a reply to the user's message.
- Add `"log/slog"`, `"github.com/disgoorg/disgo/discord"` and `"github.com/disgoorg/disgo/events"` to your imports if they aren't there yet.

{{< callout type="warning" >}}
If you want to read the **content** of messages that don't mention your bot (for example to build `!prefix` commands), you also need the privileged **Message Content** intent: enable it in the developer portal under *Bot → Privileged Gateway Intents* and add `gateway.IntentMessageContent` to your intents. Without it, `e.Message.Content` is empty for most messages. Slash commands don't need it.
{{< /callout >}}

You can see a list of all available events in the [DisGo Events Package](https://pkg.go.dev/github.com/disgoorg/disgo/events) and learn more about them in the [Events](/docs/disgo/events) documentation.

## Further Reading
That's mostly it for our basic bot setup! Continue with the [next steps](/guide/disgo-bot/setting-up-your-bot/next-steps) to add buttons and a modal to your bot, or explore more advanced topics:

<div class="hx:mt-6 hx:mb-6">
  {{< cards >}}
    {{< card link="/docs/disgo/components" title="Message Components" subtitle="Display interactive buttons, select menus and rich layouts" icon="template" >}}
    {{< card link="/docs/disgo/application-commands" title="Application Commands" subtitle="Create commands with options, subcommands, autocomplete and more" icon="adjustments" >}}
    {{< card link="/docs/disgo/interactions" title="Responding to Interactions" subtitle="Defer, reply ephemerally, send follow-ups and more" icon="at-symbol" >}}
    {{< card link="/docs/disgo/sharding" title="Sharding" subtitle="Scale your bot to thousands of servers with multiple shards" icon="server" >}}
    {{< card link="/docs/disgolink/" title="DisGoLink" subtitle="Play music in voice channels with Lavalink" icon="music-note" >}}
  {{< /cards >}}
</div>
