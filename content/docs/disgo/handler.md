---
title: Handler
weight: 8
description: Route commands, autocomplete, components and modals to handler functions with the chi-style handler package.
---

The [`handler`](https://pkg.go.dev/github.com/disgoorg/disgo/handler) package is DisGo's built-in interaction router, inspired by [go-chi/chi](https://github.com/go-chi/chi). Instead of one big `switch` over command names and custom IDs, you register a handler per **path**, add middlewares and split your bot into sub-routers.

{{< callout type="info" >}}
This package replaces the standalone `github.com/disgoorg/handler` module, which is archived. If you still import that one, switch to `github.com/disgoorg/disgo/handler` — the API is very similar.
{{< /callout >}}

## How routing works

Every interaction gets a path:

| Interaction | Path |
| --- | --- |
| Slash command `/ping` | `/ping` |
| Slash command with subcommand `/tag get` | `/tag/get` |
| Subcommand in a group `/settings prefix set` | `/settings/prefix/set` |
| User / message command `User Info` | `/User Info` |
| Autocomplete for `/tag get` | `/tag/get` |
| Button / select menu | its custom ID, e.g. `/ping/again/1` |
| Modal submit | its custom ID |

{{< callout type="warning" >}}
Components and modals are only routed if their custom ID **starts with `/`**. Interactions whose path doesn't start with `/` are ignored by the router, so you can still handle those with a normal event listener.
{{< /callout >}}

## Getting started

Create a router with `handler.New()`, register handlers and add the router as an event listener. The router implements `bot.EventListener`.

```go {filename="main.go"}
package main

import (
	"context"
	"log/slog"
	"os"
	"os/signal"
	"syscall"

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
		discord.SlashCommandCreate{Name: "ping", Description: "Replies with pong"},
	}
)

func main() {
	r := handler.New()
	r.Use(middleware.Logger)
	r.SlashCommand("/ping", onPing)
	r.ButtonComponent("/ping/again/{count}", onPingAgain)

	client, err := disgo.New(token,
		bot.WithDefaultGateway(),
		bot.WithEventListeners(r),
	)
	if err != nil {
		slog.Error("error while building client", slog.Any("err", err))
		return
	}
	defer client.Close(context.TODO())

	// register the commands with Discord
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

func onPing(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Pong!",
		Components: []discord.LayoutComponent{
			discord.NewActionRow(discord.NewPrimaryButton("Again", "/ping/again/1")),
		},
	})
}

func onPingAgain(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	count := e.Vars["count"]
	return e.CreateMessage(discord.MessageCreate{Content: "Pong #" + count})
}
```

`handler.SyncCommands(client, commands, guildIDs)` overwrites your commands in the given guilds, or globally if `guildIDs` is empty. See [Registering commands](/docs/disgo/application-commands#registering-commands).

## Route types

| Method | Handler signature | Matches |
| --- | --- | --- |
| `Command` | `func(e *handler.CommandEvent) error` | any application command |
| `SlashCommand` | `func(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error` | slash commands |
| `UserCommand` | `func(data discord.UserCommandInteractionData, e *handler.CommandEvent) error` | user context menu commands |
| `MessageCommand` | `func(data discord.MessageCommandInteractionData, e *handler.CommandEvent) error` | message context menu commands |
| `EntryPointCommand` | `func(data discord.EntryPointCommandInteractionData, e *handler.CommandEvent) error` | activity entry point commands |
| `Autocomplete` | `func(e *handler.AutocompleteEvent) error` | autocomplete |
| `Component` | `func(e *handler.ComponentEvent) error` | any component |
| `ButtonComponent` | `func(data discord.ButtonInteractionData, e *handler.ComponentEvent) error` | buttons |
| `SelectMenuComponent` | `func(data discord.SelectMenuInteractionData, e *handler.ComponentEvent) error` | all select menu types |
| `Modal` | `func(e *handler.ModalEvent) error` | modal submits |
| `Interaction` | `func(e *handler.InteractionEvent) error` | everything |

The typed variants (`SlashCommand`, `ButtonComponent`, ...) only match that exact type and hand you the already type-asserted data. Every event embeds the corresponding [raw event](/docs/disgo/interactions#interaction-types), so all response methods (`CreateMessage`, `DeferCreateMessage`, `UpdateMessage`, `Modal`, `AutocompleteResult`, ...) are available, plus shortcuts for follow-ups (`CreateFollowupMessage`, `UpdateInteractionResponse`, ...) that don't need the token. Each event also has:

- `Vars map[string]string` — the [path variables](#path-variables).
- `Ctx context.Context` — a context used by default for the event's REST calls. Set a factory with `r.DefaultContext(func() context.Context { ... })`.

```go
r.Component("/any/{id}", func(e *handler.ComponentEvent) error {
	return e.DeferUpdateMessage()
})
r.SelectMenuComponent("/menu", func(data discord.SelectMenuInteractionData, e *handler.ComponentEvent) error {
	values := data.(discord.StringSelectMenuInteractionData).Values
	return e.CreateMessage(discord.MessageCreate{Content: strings.Join(values, ", ")})
})
r.Modal("/modal/{id}", func(e *handler.ModalEvent) error {
	return e.CreateMessage(discord.MessageCreate{Content: e.Vars["id"]})
})
```

## Path variables

A path segment wrapped in curly braces is a variable. Variables must be a whole segment. They're the easiest way to carry state in a custom ID — no database needed:

```go
func onTagDelete(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	name := data.String("name")
	return e.CreateMessage(discord.MessageCreate{
		Content: "Really delete " + name + "?",
		Components: []discord.LayoutComponent{
			discord.NewActionRow(discord.NewDangerButton("Delete", "/tag/confirm-delete/"+name)),
		},
		Flags: discord.MessageFlagEphemeral,
	})
}

func onTagConfirmDelete(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	name := e.Vars["name"]
	if name == "" {
		return errors.New("missing tag name")
	}
	return e.UpdateMessage(discord.MessageUpdate{}.
		WithContent("Deleted " + name).
		ClearComponents(),
	)
}
```

```go
r.ButtonComponent("/tag/confirm-delete/{name}", onTagConfirmDelete)
```

Custom IDs are limited to 100 characters, so store IDs rather than whole objects. Variables also work in [sub-router](#sub-routers) patterns, e.g. `r.Route("/{group}", ...)`.

{{< callout type="warning" >}}
A route also matches **longer** paths that start with it: `"/ping"` registered with `Component` would also match `/ping/again/1`. Routes are checked in registration order and the first match wins, so register specific routes before general ones, and use the typed route methods so commands and components can't collide.
{{< /callout >}}

## Sub-routers

### Route

`Route` creates a sub-router for a path prefix. Perfect for commands with subcommands:

```go
r.Route("/tag", func(r handler.Router) {
	r.SlashCommand("/get", onTagGet) // /tag get
	r.Autocomplete("/get", onTagAutocomplete)
	r.SlashCommand("/delete", onTagDelete) // /tag delete
	r.ButtonComponent("/confirm-delete/{name}", onTagConfirmDelete)
})
```

### Group

`Group` creates a sub-router **without** a prefix — useful to apply middlewares to a set of routes only:

```go
r.Group(func(r handler.Router) {
	r.Use(requirePermissions(discord.PermissionAdministrator))
	r.Command("/admin", onAdmin)
})
```

### Mount

`Mount` attaches an existing router under a prefix. This lets each feature package build and return its own router:

```go
func settingsRouter() handler.Router {
	r := handler.New()
	r.SlashCommand("/show", func(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
		return e.CreateMessage(discord.MessageCreate{Content: "settings"})
	})
	return r
}

r.Mount("/settings", settingsRouter()) // handles /settings show
```

## Middlewares

A middleware wraps the next handler and can run code before/after it or stop the chain. The signature is:

```go
type Middleware func(next handler.Handler) handler.Handler
// where
type Handler func(e *handler.InteractionEvent) error
```

Add middlewares with `r.Use(...)`. They run for every route registered on that router and its sub-routers, in the order they were added. Middlewares run while the route tree is being walked, so in a middleware `e.Vars` only contains variables matched *so far*.

### Built-in middlewares

The [`handler/middleware`](https://pkg.go.dev/github.com/disgoorg/disgo/handler/middleware) package ships with:

| Middleware | What it does |
| --- | --- |
| `middleware.Logger` | Logs every interaction and its vars with the client's logger. |
| `middleware.Print(msg, args...)` | Logs a fixed message (handy for debugging routing). |
| `middleware.Go` | Runs the rest of the chain in a new goroutine and logs returned errors. |
| `middleware.GoErr(errorHandler)` | Like `Go`, with your own error handler. |
| `middleware.Defer(interactionType, updateMessage, ephemeral)` | Automatically defers interactions of the given type. |
| `middleware.GoDefer(...)` / `middleware.GoErrDefer(...)` | `Defer` + `Go` combined. |

```go
r.Use(middleware.Logger)

r.Group(func(r handler.Router) {
	// defer (ephemeral) and run in a goroutine: perfect for slow commands
	r.Use(middleware.GoDefer(discord.InteractionTypeApplicationCommand, false, true))
	r.SlashCommand("/report", onReport)
})

func onReport(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	// already deferred, so edit the "thinking" message
	time.Sleep(5 * time.Second)
	_, err := e.UpdateInteractionResponse(discord.MessageUpdate{}.WithContent("Report ready"))
	return err
}
```

{{< callout type="warning" >}}
With `middleware.Go` the router returns immediately, so errors never reach the router's [error handler](#errors-and-not-found) — they're handled by `Go`'s logger (or your `GoErr` function) instead. When you use `Defer`, remember that the interaction is already acknowledged: respond with `UpdateInteractionResponse` or follow-ups, not `CreateMessage`.
{{< /callout >}}

### Writing your own

A permission check that short-circuits the chain:

```go
func requirePermissions(perms discord.Permissions) handler.Middleware {
	return func(next handler.Handler) handler.Handler {
		return func(e *handler.InteractionEvent) error {
			if member := e.Member(); member == nil || !member.Permissions.Has(perms) {
				return e.CreateMessage(discord.MessageCreate{
					Content: "You are not allowed to do this.",
					Flags:   discord.MessageFlagEphemeral,
				})
			}
			return next(e)
		}
	}
}
```

Other common ideas: cooldowns/rate limits per user, metrics/tracing (see [oteldisgo](/docs/libraries/oteldisgo)), injecting values into `e.Ctx`, recovering from panics.

## Errors and not found

Handlers return an `error`. Set what happens with it via `r.Error`; without it, DisGo logs the error. `r.NotFound` is called when no route matches a path starting with `/` — for example a button on an old message whose route you removed. Both only work on the **root** router.

```go
r.NotFound(func(e *handler.InteractionEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "This interaction is not handled (anymore).",
		Flags:   discord.MessageFlagEphemeral,
	})
})
r.Error(func(e *handler.InteractionEvent, err error) {
	e.Client().Logger.Error("interaction failed", slog.Any("err", err))
	_ = e.CreateMessage(discord.MessageCreate{
		Content: "Something went wrong.",
		Flags:   discord.MessageFlagEphemeral,
	})
})
```

The `CreateMessage` in the error handler fails if the handler already responded before returning the error — that's fine to ignore, or check the error type and use a follow-up instead.

## Project structure tips

As your bot grows, give each feature its own package that exposes its command definitions and handlers:

{{< filetree/container >}}
  {{< filetree/folder name="my-bot" >}}
    {{< filetree/file name="main.go" >}}
    {{< filetree/folder name="commands" >}}
      {{< filetree/file name="commands.go" >}}
      {{< filetree/file name="ping.go" >}}
      {{< filetree/file name="tag.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/folder name="components" >}}
      {{< filetree/file name="buttons.go" >}}
    {{< /filetree/folder >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

- Keep the `[]discord.ApplicationCommandCreate` slice next to the handlers (e.g. `commands.Commands`) so definitions and routes don't drift apart.
- If handlers need shared state (database, config, a [DisGoLink](/docs/disgolink/) client), make them methods on a struct instead of using globals: `r.SlashCommand("/play", b.onPlay)`.
- Use path variables in custom IDs instead of in-memory maps so buttons keep working after a restart.
- Sync commands from a flag or a separate deploy step (`go run . --sync-commands`) instead of on every start to avoid hitting rate limits.

The [bot-template](/guide/bot-template) shows this layout in a complete project.

## See also

- [`_examples/handler`](https://github.com/disgoorg/disgo/tree/master/_examples/handler)
- [Application commands](/docs/disgo/application-commands), [Interactions](/docs/disgo/interactions)
- [Components](/docs/disgo/components), [Modals](/docs/disgo/modals)
- [pkg.go.dev: handler](https://pkg.go.dev/github.com/disgoorg/disgo/handler)
