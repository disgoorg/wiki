---
title: Project Structure
description: Grow your bot beyond a single main.go with packages, config loading, command syncing, logging and panic recovery.
prev: guide/music-bot/queue-and-controls
next: guide/production/deployment
weight: 1
---

Our `awesome-discord-bot` started as a single `main.go` with a small `commands/` package. That's perfect for learning, but once you have a dozen commands, a database and a few event listeners, everything in one place gets hard to follow. In this chapter we'll restructure the bot into a layout that scales, and add the things a bot needs before it runs unattended: configuration, deliberate command syncing, structured logging and panic recovery.

## The layout

Here's where we're heading:

{{< filetree/container >}}
  {{< filetree/folder name="awesome-discord-bot" >}}
    {{< filetree/folder name="commands" >}}
      {{< filetree/file name="commands.go" >}}
      {{< filetree/file name="info.go" >}}
      {{< filetree/file name="ping.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/folder name="components" >}}
      {{< filetree/file name="components.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/folder name="internal" >}}
      {{< filetree/folder name="bot" >}}
        {{< filetree/file name="bot.go" >}}
        {{< filetree/file name="config.go" >}}
        {{< filetree/file name="recover.go" >}}
      {{< /filetree/folder >}}
    {{< /filetree/folder >}}
    {{< filetree/folder name="listeners" >}}
      {{< filetree/file name="listeners.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/file name=".gitignore" >}}
    {{< filetree/file name="config.example.toml" >}}
    {{< filetree/file name="config.toml" >}}
    {{< filetree/file name="go.mod" >}}
    {{< filetree/file name="go.sum" >}}
    {{< filetree/file name="main.go" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

| Package | What goes in it |
| --- | --- |
| `main.go` | Wiring only: parse flags, load config, create the logger, the router and the bot, then run until a signal arrives. |
| `internal/bot` | The `Bot` struct that holds shared state (the DisGo client, config, database) plus config loading and middlewares. `internal/` means no other module can import it. |
| `config.toml` | Your real configuration with the token. Listed in `.gitignore`, never committed. |
| `config.example.toml` | The same keys with placeholder values, committed so others know what to fill in. |
| `commands` | One file per command, each with its definition and handler. `commands.go` collects them into a `Commands` slice and registers their routes. |
| `components` | Handlers for buttons, select menus and modals. |
| `listeners` | Gateway event listeners (ready, guild join, messages, ...). |

{{< callout type="info" >}}
DisGo itself has packages called `bot` and `events`. We call our listener package `listeners` so it doesn't clash with `github.com/disgoorg/disgo/events`. Our `internal/bot` package does share its name with DisGo's `bot` package, so the few files that need both import DisGo's as `disgobot`. If that bothers you, pick another name such as `internal/app` — the [bot template](/guide/bot-template) uses `bottemplate`.
{{< /callout >}}

If your module ships several programs (say, the bot and a separate web dashboard), put each `main` package in `cmd/<name>/main.go` instead of the root `main.go`. For a single bot the root is fine.

## Step by step

{{% steps %}}

### Configuration

Since the [project setup](/guide/disgo-bot/setting-up-your-bot/project-setup) our bot reads its settings from `config.toml` with the `Config` struct and `LoadConfig` in `config.go`. Move that file to `internal/bot/config.go`, change the package to `bot`, and grow it a little: a `[log]` section for the logger, a check for a missing token, and a helper that decides where commands are registered:

```go {filename="internal/bot/config.go"}
package bot

import (
	"fmt"
	"log/slog"
	"os"

	"github.com/disgoorg/snowflake/v2"
	"github.com/pelletier/go-toml/v2"
)

// Config holds everything the bot needs to start.
type Config struct {
	Bot BotConfig `toml:"bot"`
	Log LogConfig `toml:"log"`
	// Feedback FeedbackConfig `toml:"feedback"` and
	// Lavalink LavalinkConfig `toml:"lavalink"` from the earlier chapters go here, too.
}

type BotConfig struct {
	Token string `toml:"token"`
	// GuildID is the server to register commands in while developing.
	// Leave it out (or set it to 0) to register commands globally.
	GuildID snowflake.ID `toml:"guild_id"`
}

type LogConfig struct {
	Level  slog.Level `toml:"level"`  // "debug", "info", "warn" or "error"
	Format string     `toml:"format"` // "text" or "json"
}

// LoadConfig reads the configuration from a TOML file.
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
	if cfg.Bot.Token == "" {
		return Config{}, fmt.Errorf("bot.token is missing in %s", path)
	}
	return cfg, nil
}

// CommandGuildIDs returns where commands are registered:
// the dev guild if one is set, otherwise nil, which means globally.
func (c BotConfig) CommandGuildIDs() []snowflake.ID {
	if c.GuildID == 0 {
		return nil
	}
	return []snowflake.ID{c.GuildID}
}
```

The matching `config.toml` gets a new, optional `[log]` section. `slog.Level` decodes from strings like `"debug"`, and if you leave the section out you get `info` level text logs:

```toml {filename="config.toml"}
[bot]
# Your bot token from the Discord Developer Portal. Keep it secret!
token = "your-bot-token"
# The server to register commands in while developing (no quotes: IDs are numbers).
# Remove this line in production to register commands globally.
guild_id = 123456789012345678

[log]
# "debug", "info", "warn" or "error"
level = "info"
# "text" while developing, "json" in production
format = "text"
```

Notice that `guild_id` is now **optional** — we'll use that to decide between guild and global commands below.

{{< callout type="info" >}}
Did you build the [feedback form](/guide/building-features/feedback-form) or the [music bot](/guide/music-bot/lavalink-setup)? Keep your `Feedback` and `Lavalink` fields in `Config` and the `[feedback]`/`[lavalink]` sections in `config.toml`. Thanks to `DisallowUnknownFields`, the bot refuses to start if a section in the file has no matching field, so you'll notice if you forget one.
{{< /callout >}}

Copy `config.toml` to `config.example.toml`, replace the token with a placeholder and commit that file, so anyone setting up the bot knows which keys exist. The real file stays out of Git:

```text {filename=".gitignore"}
config.toml
```

This is the same file format, library and layout the [bot template](/guide/bot-template) uses. If you'd rather avoid the dependency, `encoding/json` from the standard library works just as well with `json:"..."` tags.

### The Bot struct

Handlers often need more than the event: a database, the config, an API client, a [DisGoLink](/docs/disgolink/) client. Instead of global variables, we put all of that into one `Bot` struct and hand it to whoever needs it:

```go {filename="internal/bot/bot.go"}
package bot

import (
	"database/sql"
	"log/slog"
	"time"

	"github.com/disgoorg/disgo"
	disgobot "github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/gateway"
)

// Bot holds everything your handlers need.
type Bot struct {
	Cfg       Config
	Logger    *slog.Logger
	DB        *sql.DB // or whatever storage you use
	Client    *disgobot.Client
	StartedAt time.Time
}

func New(cfg Config, logger *slog.Logger, db *sql.DB) *Bot {
	return &Bot{
		Cfg:       cfg,
		Logger:    logger,
		DB:        db,
		StartedAt: time.Now(),
	}
}

// Setup creates the DisGo client and registers the given listeners.
func (b *Bot) Setup(listeners ...disgobot.EventListener) error {
	client, err := disgo.New(b.Cfg.Bot.Token,
		disgobot.WithLogger(b.Logger),
		disgobot.WithGatewayConfigOpts(
			gateway.WithIntents(
				gateway.IntentGuilds,
				gateway.IntentGuildMessages,
				gateway.IntentDirectMessages,
			),
		),
		disgobot.WithEventListeners(listeners...),
	)
	if err != nil {
		return err
	}
	b.Client = client
	return nil
}
```

Creating the struct (`New`) and the client (`Setup`) are two steps on purpose: our handlers need the `*Bot` when we register routes, and the router has to exist before we create the client. By the time an interaction arrives, `b.Client` is set.

`database/sql` is only an example — put your storage of choice there, or drop the field until you need it.

### One file per command

Each command gets its own file containing its definition and its handler:

```go {filename="commands/ping.go"}
package commands

import (
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
)

var pingCommand = discord.SlashCommandCreate{
	Name:        "ping",
	Description: "Respond with Pong!",
}

func handlePing(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Pong!",
		Components: []discord.LayoutComponent{
			discord.NewActionRow(
				discord.NewPrimaryButton("Ping again", "/ping/again"),
			),
		},
	})
}
```

A handler that needs shared state takes the `*Bot` and returns the actual handler as a closure (making it a method on `Bot` works too, but then all handlers end up in `internal/bot`):

```go {filename="commands/info.go"}
package commands

import (
	"fmt"
	"time"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"

	"awesome-discord-bot/internal/bot"
)

var infoCommand = discord.SlashCommandCreate{
	Name:        "info",
	Description: "Show some information about the bot",
}

// handleInfo needs the Bot, so it returns a handler that closes over it.
func handleInfo(b *bot.Bot) handler.SlashCommandHandler {
	return func(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
		uptime := time.Since(b.StartedAt).Round(time.Second)
		return e.CreateMessage(discord.MessageCreate{
			Content: fmt.Sprintf("Uptime: %s\nGateway latency: %s", uptime, b.Client.Gateway.Latency()),
			Flags:   discord.MessageFlagEphemeral,
		})
	}
}
```

`commands.go` ties them together. The `Commands` slice is what we send to Discord, and `Register` adds the routes to any [`handler.Router`](https://pkg.go.dev/github.com/disgoorg/disgo/handler#Router). Keeping both side by side means a definition and its route can't drift apart:

```go {filename="commands/commands.go"}
package commands

import (
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"

	"awesome-discord-bot/internal/bot"
)

// Commands is what we register with Discord.
var Commands = []discord.ApplicationCommandCreate{
	pingCommand,
	infoCommand,
}

// Register adds the routes of all commands to the router.
func Register(r handler.Router, b *bot.Bot) {
	r.SlashCommand("/ping", handlePing)
	r.SlashCommand("/info", handleInfo(b))
}
```

Adding a command is now: create a file, add it to `Commands`, add one line to `Register`.

### Components and listeners

Components follow the same pattern. They don't need to be registered with Discord, so there's only a `Register` function:

```go {filename="components/components.go"}
package components

import (
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"

	"awesome-discord-bot/internal/bot"
)

// Register adds the routes of all buttons, select menus and modals to the router.
func Register(r handler.Router, b *bot.Bot) {
	r.ButtonComponent("/ping/again", handlePingAgain)
}

func handlePingAgain(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	return e.UpdateMessage(discord.MessageUpdate{}.WithContent("Pong again!"))
}
```

Gateway event listeners return a slice of `bot.EventListener`s, created with `bot.NewListenerFunc`:

```go {filename="listeners/listeners.go"}
package listeners

import (
	"log/slog"

	disgobot "github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/events"

	"awesome-discord-bot/internal/bot"
)

// All returns every event listener of the bot.
func All(b *bot.Bot) []disgobot.EventListener {
	return []disgobot.EventListener{
		disgobot.NewListenerFunc(onReady(b)),
		disgobot.NewListenerFunc(onGuildJoin(b)),
	}
}

func onReady(b *bot.Bot) func(e *events.Ready) {
	return func(e *events.Ready) {
		b.Logger.Info("bot is ready",
			slog.String("user", e.User.Username),
			slog.Int("guilds", len(e.Guilds)),
		)
	}
}

func onGuildJoin(b *bot.Bot) func(e *events.GuildJoin) {
	return func(e *events.GuildJoin) {
		b.Logger.Info("joined guild", slog.String("name", e.Guild.Name), slog.Any("id", e.Guild.ID))
	}
}
```

### Recovering from panics

A nil pointer in a handler happens to everyone eventually. DisGo already recovers panics in event listeners so your bot doesn't crash, but the user is left with *"The application did not respond"*. A small middleware turns panics into regular errors, which then go to the router's error handler:

```go {filename="internal/bot/recover.go"}
package bot

import (
	"fmt"
	"log/slog"
	"runtime/debug"

	"github.com/disgoorg/disgo/handler"
)

// Recover turns panics in interaction handlers into errors,
// so they reach the router's error handler and the user gets an answer.
func Recover(next handler.Handler) handler.Handler {
	return func(e *handler.InteractionEvent) (err error) {
		defer func() {
			if r := recover(); r != nil {
				e.Client().Logger.Error("panic in interaction handler",
					slog.Any("panic", r),
					slog.String("stack", string(debug.Stack())),
				)
				err = fmt.Errorf("panic: %v", r)
			}
		}()
		return next(e)
	}
}
```

{{< callout type="warning" >}}
DisGo's built-in recovery doesn't cover goroutines you start yourself. If you use [`middleware.Go`](/docs/disgo/handler#built-in-middlewares) (or `GoDefer`), a panic in the handler **crashes the whole process**. Middlewares run in the order they're added, so add `Recover` *after* `Go` to run it inside the goroutine: `r.Use(middleware.Go, bot.Recover)`. The same goes for any `go func() { ... }()` in your own code.
{{< /callout >}}

### Wiring it up in main.go

`main.go` is now short and only connects the pieces:

```go {filename="main.go"}
package main

import (
	"context"
	"flag"
	"log/slog"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/disgo/handler/middleware"

	"awesome-discord-bot/commands"
	"awesome-discord-bot/components"
	"awesome-discord-bot/internal/bot"
	"awesome-discord-bot/listeners"
)

// version is set at build time with -ldflags "-X main.version=..."
var version = "dev"

func main() {
	configPath := flag.String("config", "config.toml", "path to the config file")
	syncCommands := flag.Bool("sync-commands", false, "register the slash commands with Discord on startup")
	flag.Parse()

	cfg, err := bot.LoadConfig(*configPath)
	if err != nil {
		slog.Error("failed to load config", slog.Any("err", err))
		os.Exit(1)
	}

	logger := newLogger(cfg)
	slog.SetDefault(logger)

	b := bot.New(cfg, logger, nil)

	h := handler.New()
	h.Use(middleware.Logger, bot.Recover)
	h.Error(func(e *handler.InteractionEvent, err error) {
		e.Client().Logger.Error("interaction failed", slog.Any("err", err))
		_ = e.CreateMessage(discord.MessageCreate{
			Content: "Something went wrong, please try again later.",
			Flags:   discord.MessageFlagEphemeral,
		})
	})
	commands.Register(h, b)
	components.Register(h, b)

	if err = b.Setup(append(listeners.All(b), h)...); err != nil {
		logger.Error("failed to set up bot", slog.Any("err", err))
		os.Exit(1)
	}

	if *syncCommands {
		guildIDs := cfg.Bot.CommandGuildIDs()
		logger.Info("syncing commands", slog.Any("guild_ids", guildIDs))
		if err = handler.SyncCommands(b.Client, commands.Commands, guildIDs); err != nil {
			logger.Error("failed to sync commands", slog.Any("err", err))
			os.Exit(1)
		}
	}

	// ctx is cancelled on CTRL+C or SIGTERM (docker stop, systemctl stop, ...)
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	if err = b.Client.OpenGateway(ctx); err != nil {
		logger.Error("failed to open gateway", slog.Any("err", err))
		os.Exit(1)
	}
	logger.Info("bot is running", slog.String("version", version))

	<-ctx.Done()
	logger.Info("shutting down")

	closeCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	b.Client.Close(closeCtx)
}

func newLogger(cfg bot.Config) *slog.Logger {
	opts := &slog.HandlerOptions{Level: cfg.Log.Level}
	if cfg.Log.Format == "json" {
		return slog.New(slog.NewJSONHandler(os.Stdout, opts))
	}
	return slog.New(slog.NewTextHandler(os.Stdout, opts))
}
```

Pass `nil` for the database until you have one. The `--config` flag defaults to `config.toml` in the working directory, so `go run .` keeps working, while a server can point it somewhere else (`./bot --config /etc/awesome-discord-bot/config.toml`). The rest of this page explains the decisions in this file.

{{% /steps %}}

## Syncing commands only when you mean it

Until now our bot called `handler.SyncCommands` on every start. That's convenient while developing, but command registration is [rate limited](https://discord.com/developers/docs/interactions/application-commands#registering-a-command) and pointless when nothing changed — and a crash loop would hammer the API. So we only sync when the `--sync-commands` flag is passed:

```sh
go run . --sync-commands                      # after adding or changing a command
go run .                                      # every other time
go run . --config prod.toml --sync-commands   # flags can be combined
```

`handler.SyncCommands` overwrites **all** commands in its scope with your `Commands` slice, so commands you removed from the slice disappear from Discord, too.

## Guild commands for development, global for production

The `guild_id` setting in the `[bot]` section decides where commands go:

| | `guild_id` set | `guild_id` left out |
| --- | --- | --- |
| `SyncCommands` registers | guild commands in your test server | global commands |
| Visible | instantly, only in that server | in every server your bot is in |
| Use for | development | production |

A common setup is a second bot application for development: its token and your test server's ID live in your local `config.toml`, while the production bot's config file has no `guild_id`. That way you can try new commands without your users seeing half-finished features.

{{< callout type="info" >}}
If you switch a bot from guild to global commands, the old guild commands stay registered and show up twice in your test server. Sync an empty list to that guild once (`handler.SyncCommands(client, []discord.ApplicationCommandCreate{}, []snowflake.ID{guildID})`) to remove them.
{{< /callout >}}

## Structured logging

DisGo logs through Go's [`log/slog`](https://pkg.go.dev/log/slog). With `bot.WithLogger` (in `Bot.Setup`) DisGo's gateway, REST client and other components use *your* logger and its level, and `slog.SetDefault` makes plain `slog.Info(...)` calls go through it as well.

- Use **text** logs while developing, **JSON** logs in production (`format = "json"` in the `[log]` section) — log collectors like Loki, Datadog or `journalctl -o json` can then filter by fields.
- Log with attributes instead of formatting strings: `slog.Any("guild_id", id)` is searchable, `fmt.Sprintf("guild %d", id)` isn't.
- `level = "debug"` makes DisGo log every gateway payload and REST request. It's very noisy, but invaluable when something doesn't work.

[`middleware.Logger`](https://pkg.go.dev/github.com/disgoorg/disgo/handler/middleware#Logger) logs every interaction with its path variables. Together with the error handler you get a log line for every interaction and every failure. See [Client → Logging](/docs/disgo/client#logging) and [Handler → Middlewares](/docs/disgo/handler#middlewares) for more.

## Next steps

Your bot is now organized, configurable and robust. Next, let's get it onto a server:

- [Deployment](/guide/production/deployment): build a binary, Docker image or systemd service.
- [Handler](/docs/disgo/handler): sub-routers, groups and more middlewares.
- [Bot template](/guide/bot-template): a ready-made project with this layout.
