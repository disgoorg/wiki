---
title: Next Steps
prev: guide/disgo-bot/setting-up-your-bot/event-handling
next: guide/building-features/welcome-messages
weight: 5
---

You now have a bot that connects to Discord, answers a slash command and reacts to events. In this last chapter we'll make `/ping` interactive with **buttons** and a **modal**, talk about running your bot 24/7, and point you to where to go from here.

## Exercise: buttons and a modal

We'll extend our ping command so the reply has two buttons:

- **Ping again** edits the message and counts how often it was clicked.
- **Give feedback** opens a modal (a popup form) and thanks the user for their feedback.

{{% steps %}}

### Update the commands package

Replace your `commands/commands.go` with the following:

```go {filename="commands/commands.go"}
package commands

import (
	"fmt"
	"strconv"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
)

var Commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "ping",
		Description: "Respond with Pong!",
	},
}

// pingComponents builds the buttons below our "Pong!" message.
// The count is stored inside the custom ID, so we don't need a database.
func pingComponents(count int) []discord.LayoutComponent {
	return []discord.LayoutComponent{
		discord.NewActionRow(
			discord.NewPrimaryButton("Ping again", fmt.Sprintf("/ping/again/%d", count)),
			discord.NewSecondaryButton("Give feedback", "/ping/feedback"),
		),
	}
}

func PingCommandHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content:    "Pong!",
		Components: pingComponents(1),
	})
}

func PingAgainHandler(data discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	count, err := strconv.Atoi(e.Vars["count"])
	if err != nil {
		return err
	}
	count++

	// Edit the message the button belongs to
	return e.UpdateMessage(discord.MessageUpdate{}.
		WithContent(fmt.Sprintf("Pong! (%d times)", count)).
		WithComponents(pingComponents(count)...),
	)
}

func FeedbackButtonHandler(data discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	// Open a modal (a popup form) for the user
	return e.Modal(discord.NewModalCreate("/ping/feedback-modal", "How is the bot?").
		AddLabel("Your feedback", discord.NewParagraphTextInput("feedback").
			WithPlaceholder("Tell us what you think...").
			WithMaxLength(500).
			WithRequired(true),
		),
	)
}

func FeedbackModalHandler(e *handler.ModalEvent) error {
	feedback := e.Data.Text("feedback")
	return e.CreateMessage(discord.MessageCreate{
		Content: "Thanks for your feedback! You wrote:\n>>> " + feedback,
		Flags:   discord.MessageFlagEphemeral,
	})
}
```

What's new:

- Every button has a **custom ID**. When a button is clicked, Discord sends us a component interaction with that ID, and the handler routes it like a command path. That's why our custom IDs start with `/`.
- `/ping/again/{count}` contains a **path variable**. The handler puts the value into `e.Vars["count"]`, so the button itself remembers the counter — even if the bot restarts.
- `e.UpdateMessage` edits the message the button is attached to instead of sending a new one.
- `e.Modal` opens a modal. Its text input has the custom ID `feedback`, which we use to read the value with `e.Data.Text("feedback")` when the modal is submitted.

### Register the new routes

In `main.go`, register the button and modal handlers next to the slash command:

```go {filename="main.go", hl_lines=[3, 4, 5]}
	h := handler.New()
	h.SlashCommand("/ping", commands.PingCommandHandler)
	h.ButtonComponent("/ping/again/{count}", commands.PingAgainHandler)
	h.ButtonComponent("/ping/feedback", commands.FeedbackButtonHandler)
	h.Modal("/ping/feedback-modal", commands.FeedbackModalHandler)
```

Buttons and modals don't need to be registered with Discord like commands do, so there's nothing to change in `SyncCommands`.

### Try it out

Run your bot with `go run .`, use `/ping` and click the buttons. 🎉

{{% /steps %}}

Want more? Try adding a select menu, disabling the buttons after a few clicks with `.WithDisabled(true)`, or answering with an ephemeral message using `discord.MessageFlagEphemeral`. Everything you need is in [Components](/docs/disgo/components), [Modals](/docs/disgo/modals) and [Interactions](/docs/disgo/interactions).

## Running your bot 24/7

`go run .` is great for development, but a real bot should run on a server.

- **Build a binary** with `go build -o bot .` and run it on any machine — Go binaries don't need Go installed. You can even cross-compile, e.g. `GOOS=linux GOARCH=amd64 go build -o bot .` (bash) to build a Linux binary on Windows or macOS.
- **Ship `config.toml` next to the binary**, not inside it. Copy it to the server separately (it's still not in Git) and point the bot at it with `--config`, e.g. `./bot --config /etc/awesome-discord-bot/config.toml`.
- **Register commands deliberately.** Once your bot is in production, switch to global commands (`handler.SyncCommands(client, commands, nil)`) and only sync when your commands change, e.g. behind a command-line flag — command registration is rate limited.
- **Log errors** instead of `panic`-ing in handlers, so you know what went wrong while nobody was watching. DisGo uses Go's standard [`log/slog`](https://pkg.go.dev/log/slog).

### Docker

A small multi-stage `Dockerfile` for our bot could look like this:

```dockerfile {filename="Dockerfile"}
FROM golang:1.25-alpine AS build
WORKDIR /build
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o bot .

FROM alpine
COPY --from=build /build/bot /bin/bot
ENTRYPOINT ["/bin/bot"]
```

Add a `.dockerignore` so your token never ends up in the image or build cache:

```text {filename=".dockerignore"}
config.toml
```

Then build the image and mount your config file into the container when you run it:

```sh
docker build -t awesome-discord-bot .
docker run -v "$PWD/config.toml:/app/config.toml:ro" awesome-discord-bot --config /app/config.toml
```

Arguments after the image name are passed to the bot, so `--config` tells it where the mounted file is. `:ro` mounts it read-only. (`$PWD` works in bash, zsh and PowerShell; in cmd use `%cd%`.)

For a more complete setup — config file, structured logging, command syncing via flag, Dockerfile and docker-compose — have a look at the [bot template](/guide/bot-template). You can use it as a starting point for your next project.

## Where to go from here

<div class="hx:mt-6 hx:mb-6">
  {{< cards >}}
    {{< card link="/guide/building-features/welcome-messages" title="Building Features" subtitle="Welcome messages, moderation, a role picker and a feedback form" icon="cube" >}}
    {{< card link="/guide/music-bot/lavalink-setup" title="Music Bot Guide" subtitle="Add music to this bot with Lavalink and DisGoLink" icon="music-note" >}}
    {{< card link="/guide/production/project-structure" title="Going to Production" subtitle="Structure, deploy and run your bot 24/7" icon="cloud-upload" >}}
    {{< card link="/docs/disgo/getting-started" title="DisGo Getting Started" subtitle="A similar bot condensed into one file, handy as a reference" icon="play" >}}
    {{< card link="/docs/disgo/" title="DisGo Documentation" subtitle="In-depth docs for every part of DisGo" icon="book-open" >}}
    {{< card link="/docs/disgo/handler" title="Handler" subtitle="Routing, middlewares and project structure" icon="puzzle" >}}
    {{< card link="/docs/disgo/cache" title="Caching" subtitle="Control what DisGo keeps in memory" icon="collection" >}}
    {{< card link="/docs/disgolink/" title="DisGoLink" subtitle="Build a music bot with Lavalink" icon="music-note" >}}
    {{< card link="/docs/libraries/" title="More Libraries" subtitle="Snowflakes, pagination, OpenTelemetry and more" icon="cube" >}}
    {{< card link="https://discord.gg/9tKpqXjYVC" title="Discord Server" subtitle="Ask questions and share what you built" icon="chat" >}}
  {{< /cards >}}
</div>

You can also browse the [DisGo examples](https://github.com/disgoorg/disgo/tree/master/_examples) on GitHub — there's one for almost every feature.

Happy coding! 🚀
