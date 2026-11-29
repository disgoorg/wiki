---
title: Getting Started
weight: 1
description: Build a small but complete DisGo bot with slash commands, options, a button and a presence, in a single file.
---

This page builds a small but complete bot with DisGo in a single file. It has a `/ping` command, an `/echo` command with options, a button that reacts when clicked, and a custom status. You can find the full file at the [end of the page](#full-code).

It moves faster than the [Guide](/guide/introduction), which explains every step for people new to Discord bots. If something here is unclear, the guide's [Setting up your bot](/guide/disgo-bot/setting-up-your-bot/project-setup) chapters build a similar bot more slowly. Once your bot runs, [DisGoLink Getting Started](/docs/disgolink/getting-started) continues from here and adds music.

Before you start, you need:

- Go 1.24 or newer,
- a bot token and the bot invited to a test server (see [App Setup](/guide/getting-started/app-setup) and [Adding your Bot](/guide/getting-started/adding-bot)),
- the ID of your test server (enable *Developer Mode* in Discord, then right-click the server → **Copy Server ID**).

{{% steps %}}

### Create the project

```sh
mkdir my-bot && cd my-bot
go mod init my-bot
go get github.com/disgoorg/disgo
```

### Define the commands

Slash commands are plain structs from the [`discord`](https://pkg.go.dev/github.com/disgoorg/disgo/discord) package. `/echo` takes a required string option and an optional boolean:

```go
var commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "ping",
		Description: "Replies with pong",
	},
	discord.SlashCommandCreate{
		Name:        "echo",
		Description: "Repeats your message",
		Options: []discord.ApplicationCommandOption{
			discord.ApplicationCommandOptionString{
				Name:        "message",
				Description: "What to say",
				Required:    true,
			},
			discord.ApplicationCommandOptionBool{
				Name:        "ephemeral",
				Description: "Only show the reply to you",
			},
		},
	},
}
```

All option types, subcommands, permissions and context menus are covered in [Application Commands](/docs/disgo/application-commands).

### Write the handlers

The [`handler`](/docs/disgo/handler) package routes interactions by path: `/ping` is the `ping` command, and buttons are routed by their custom ID. Every interaction must be answered within 3 seconds, here with `CreateMessage`:

```go
func onPing(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.NewMessageCreate().WithContent("Pong! 🏓"))
}

func onEcho(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.NewMessageCreate().
		WithContent(data.String("message")).
		WithEphemeral(data.Bool("ephemeral")).
		AddActionRow(discord.NewSecondaryButton("Say it again", "/echo-again")),
	)
}

func onEchoAgain(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	return e.CreateMessage(discord.NewMessageCreate().
		WithContent(e.Message.Content + " (again!)"),
	)
}
```

`data.String` and `data.Bool` read the options. A missing optional option returns its zero value, so `ephemeral` defaults to `false`. The button's custom ID `/echo-again` is what the router matches. See [Interactions](/docs/disgo/interactions) for deferring and follow-ups, and [Components](/docs/disgo/components) for select menus and Components V2.

### Create the client

Register the routes on a router, then pass the router to the client as an event listener. Slash commands work without any privileged intents, so `IntentGuilds` is enough:

```go
r := handler.New()
r.SlashCommand("/ping", onPing)
r.SlashCommand("/echo", onEcho)
r.ButtonComponent("/echo-again", onEchoAgain)

client, err := disgo.New(token,
	bot.WithGatewayConfigOpts(gateway.WithIntents(gateway.IntentGuilds)),
	bot.WithEventListeners(r),
	bot.WithEventListenerFunc(onReady),
)
```

`onReady` runs once the bot is connected and sets a custom status:

```go
func onReady(e *events.Ready) {
	slog.Info("logged in", slog.String("user", e.User.Username))
	go func() {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		if err := e.Client().SetPresence(ctx, gateway.WithCustomActivity("Try /ping")); err != nil {
			slog.Error("failed to set presence", slog.Any("err", err))
		}
	}()
}
```

{{< callout type="info" >}}
Event listeners run one at a time, so keep them short and move anything that waits on the network into a goroutine, as above. More in [Events](/docs/disgo/events).
{{< /callout >}}

### Register the commands

Discord only shows commands it knows about, so send your definitions with `handler.SyncCommands`. Use your test server while you develop, because guild commands appear instantly:

```go
if err = handler.SyncCommands(client, commands, []snowflake.ID{guildID}); err != nil {
	slog.Error("failed to sync commands", slog.Any("err", err))
	os.Exit(1)
}
```

When you're ready to ship, pass `nil` instead of the guild ID list to register the commands globally, in every server your bot is in.

### Connect and wait

Open the gateway connection, then block until Ctrl+C. Closing the client on exit disconnects cleanly:

```go
defer func() {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	client.Close(ctx)
}()

ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
if err = client.OpenGateway(ctx); err != nil {
	slog.Error("failed to open gateway", slog.Any("err", err))
	os.Exit(1)
}

s := make(chan os.Signal, 1)
signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
<-s
```

### Run it

Set the token and server ID as environment variables and start the bot:

{{< tabs >}}
  {{< tab name="bash" >}}

```sh
export DISCORD_BOT_TOKEN="your-token"
export DISCORD_GUILD_ID="your-server-id"
go run .
```

  {{< /tab >}}
  {{< tab name="PowerShell" >}}

```powershell
$env:DISCORD_BOT_TOKEN = "your-token"
$env:DISCORD_GUILD_ID = "your-server-id"
go run .
```

  {{< /tab >}}
{{< /tabs >}}

Type `/ping` or `/echo` in your test server. If the commands don't show up, check that `DISCORD_GUILD_ID` is set and that the bot was invited with the `applications.commands` scope.

{{% /steps %}}

## Full code

```go {filename="main.go"}
package main

import (
	"context"
	"log/slog"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/gateway"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/snowflake/v2"
)

var commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "ping",
		Description: "Replies with pong",
	},
	discord.SlashCommandCreate{
		Name:        "echo",
		Description: "Repeats your message",
		Options: []discord.ApplicationCommandOption{
			discord.ApplicationCommandOptionString{
				Name:        "message",
				Description: "What to say",
				Required:    true,
			},
			discord.ApplicationCommandOptionBool{
				Name:        "ephemeral",
				Description: "Only show the reply to you",
			},
		},
	},
}

func main() {
	token := os.Getenv("DISCORD_BOT_TOKEN")
	guildID := snowflake.GetEnv("DISCORD_GUILD_ID")

	r := handler.New()
	r.SlashCommand("/ping", onPing)
	r.SlashCommand("/echo", onEcho)
	r.ButtonComponent("/echo-again", onEchoAgain)

	client, err := disgo.New(token,
		bot.WithGatewayConfigOpts(gateway.WithIntents(gateway.IntentGuilds)),
		bot.WithEventListeners(r),
		bot.WithEventListenerFunc(onReady),
	)
	if err != nil {
		slog.Error("failed to create client", slog.Any("err", err))
		os.Exit(1)
	}

	defer func() {
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		client.Close(ctx)
	}()

	// Register the commands in one guild while developing: they show up instantly.
	// Pass nil instead to register them globally.
	if err = handler.SyncCommands(client, commands, []snowflake.ID{guildID}); err != nil {
		slog.Error("failed to sync commands", slog.Any("err", err))
		os.Exit(1)
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err = client.OpenGateway(ctx); err != nil {
		slog.Error("failed to open gateway", slog.Any("err", err))
		os.Exit(1)
	}

	slog.Info("bot is running, press Ctrl+C to exit")
	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
}

func onReady(e *events.Ready) {
	slog.Info("logged in", slog.String("user", e.User.Username))
	go func() {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		if err := e.Client().SetPresence(ctx, gateway.WithCustomActivity("Try /ping")); err != nil {
			slog.Error("failed to set presence", slog.Any("err", err))
		}
	}()
}

func onPing(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.NewMessageCreate().WithContent("Pong! 🏓"))
}

func onEcho(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.NewMessageCreate().
		WithContent(data.String("message")).
		WithEphemeral(data.Bool("ephemeral")).
		AddActionRow(discord.NewSecondaryButton("Say it again", "/echo-again")),
	)
}

func onEchoAgain(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	return e.CreateMessage(discord.NewMessageCreate().
		WithContent(e.Message.Content + " (again!)"),
	)
}
```

## Next steps

{{< cards >}}
  {{< card link="/docs/disgo/application-commands" title="Application Commands" subtitle="Options, subcommands, autocomplete, context menus and permissions." icon="terminal" >}}
  {{< card link="/docs/disgo/components" title="Components" subtitle="Select menus, more button styles and Components V2 layouts." icon="view-grid" >}}
  {{< card link="/docs/disgo/modals" title="Modals" subtitle="Pop-up forms and handling what users type into them." icon="chat-alt-2" >}}
  {{< card link="/docs/disgo/events" title="Events" subtitle="React to messages, members joining, reactions and more." icon="bell" >}}
  {{< card link="/guide/building-features/welcome-messages" title="Building Features" subtitle="Step-by-step guides for welcome messages, moderation and more." icon="cube" >}}
  {{< card link="/docs/disgolink/getting-started" title="Add music" subtitle="Play music in voice channels with DisGoLink and Lavalink." icon="music-note" >}}
{{< /cards >}}
