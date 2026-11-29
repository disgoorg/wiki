---
title: Bot Template
weight: 7
description: Start a new DisGo bot from the official GitHub template, with config, commands, components and Docker already set up.
prev: guide/production/deployment
---

The [bot-template](https://github.com/disgoorg/bot-template) repository is a ready-made starting point for a DisGo bot. It is a GitHub template: you create your own repository from it, rename the module, fill in a config file and you have a running bot with slash commands, autocomplete, a button handler, an event listener, structured logging and a Docker setup.

It uses the same building blocks as this guide: [`disgo.New`](/docs/disgo/client), the [`handler`](/docs/disgo/handler) router and `handler.SyncCommands`. If you followed the guide, the code will look familiar. If you skipped it, the template is a good way to start and come back to the guide when you want to know why something works the way it does.

## What's inside

{{< filetree/container >}}
  {{< filetree/folder name="bot-template" >}}
    {{< filetree/folder name=".github/workflows" state="closed" >}}
      {{< filetree/file name="docker.yml" >}}
      {{< filetree/file name="test.yml" >}}
    {{< /filetree/folder >}}
    {{< filetree/folder name="bottemplate" >}}
      {{< filetree/folder name="commands" >}}
        {{< filetree/file name="commands.go" >}}
        {{< filetree/file name="test.go" >}}
        {{< filetree/file name="version.go" >}}
      {{< /filetree/folder >}}
      {{< filetree/folder name="components" >}}
        {{< filetree/file name="test_component.go" >}}
      {{< /filetree/folder >}}
      {{< filetree/folder name="handlers" >}}
        {{< filetree/file name="handlers.go" >}}
      {{< /filetree/folder >}}
      {{< filetree/file name="bot.go" >}}
      {{< filetree/file name="config.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/file name="config.example.toml" >}}
    {{< filetree/file name="docker-compose.yml" >}}
    {{< filetree/file name="Dockerfile" >}}
    {{< filetree/file name="go.mod" >}}
    {{< filetree/file name="main.go" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

| File | What it does |
|---|---|
| `main.go` | Parses the CLI flags, loads the config, sets up `slog`, builds the [handler](/docs/disgo/handler) router, optionally syncs commands, opens the gateway and waits for Ctrl+C. The version is read from the Go build info. |
| `bottemplate/bot.go` | The `Bot` struct (config, `*bot.Client`, version). `SetupBot` creates the client with the `Guilds`, `GuildMessages` and `MessageContent` intents and the guild cache. `OnReady` sets a "Listening to you" presence. |
| `bottemplate/config.go` | The `Config` struct and `LoadConfig`, which decodes a TOML file. |
| `bottemplate/commands/` | The command definitions (`Commands` slice) and their handlers: `/test` with an autocomplete option and a button, and `/version`, which shows how a handler gets access to the `Bot`. |
| `bottemplate/components/` | The handler for the `/test-button` button, which edits the message with `UpdateMessage`. |
| `bottemplate/handlers/` | A `MessageCreate` [event listener](/docs/disgo/events) to fill in. |
| `Dockerfile`, `docker-compose.yml` | A multi-stage build into a small Alpine image, and a compose file that mounts `config.toml`. |
| `.github/workflows/` | `test.yml` runs the tests and golangci-lint on every push; `docker.yml` builds and pushes a multi-arch image to GitHub Container Registry. |

The template targets DisGo v0.20.0 and Go 1.25.

{{< callout type="warning" >}}
The `MessageContent` intent is privileged. Either enable it for your bot in the [Developer Portal](https://discord.com/developers/applications) (**Bot** → **Privileged Gateway Intents**) or remove it from `SetupBot` if you don't read message content. See [Gateway](/docs/disgo/gateway) for details.
{{< /callout >}}

## Getting started

{{% steps %}}

### Create your repository

Open [disgoorg/bot-template](https://github.com/disgoorg/bot-template), click **Use this template** → **Create a new repository**, and clone your new repository:

```sh
git clone https://github.com/<you>/<your-bot>.git
cd <your-bot>
```

### Rename the module

The module is still called `github.com/disgoorg/bot-template`. Change it to your own path, and update the imports to match:

{{< tabs >}}
  {{< tab name="bash" >}}

```sh
go mod edit -module github.com/<you>/<your-bot>
grep -rl "github.com/disgoorg/bot-template" --include=*.go --include=Dockerfile . \
  | xargs sed -i "s#github.com/disgoorg/bot-template#github.com/<you>/<your-bot>#g"
```

  {{< /tab >}}
  {{< tab name="PowerShell" >}}

```powershell
go mod edit -module github.com/<you>/<your-bot>
Get-ChildItem -Recurse -Include *.go,Dockerfile | ForEach-Object {
  (Get-Content $_) -replace 'github.com/disgoorg/bot-template', 'github.com/<you>/<your-bot>' | Set-Content $_
}
```

  {{< /tab >}}
{{< /tabs >}}

Then run `go build ./...` to check everything still compiles.

### Configure the bot

Copy `config.example.toml` to `config.toml` and fill in your token:

```toml {filename="config.toml"}
[log]
# valid levels are "debug", "info", "warn", "error"
level = "info"
# valid formats are "text" and "json"
format = "text"
# whether to add the log source to the log message
add_source = true

[bot]
# add guild ids the commands should sync to, leave empty to sync globally
dev_guilds = []
# the bot token
token = "..."
```

Put your test server's ID in `dev_guilds` while you develop: guild commands show up immediately, while global commands can take a while.

{{< callout type="error" >}}
`config.toml` contains your token. The template's `.gitignore` already excludes it; keep it that way.
{{< /callout >}}

### Run it

The first time, sync the commands to Discord:

```sh
go run . --sync-commands=true
```

After that, plain `go run .` is enough until you add or change a command.

### Invite the bot

If you haven't yet, invite the bot with the `bot` and `applications.commands` scopes, as described in [Adding your Bot](/guide/getting-started/adding-bot). Then try `/test` and `/version` in your server.

{{% /steps %}}

## CLI flags

| Flag | Default | Description |
|---|---|---|
| `--config` | `config.toml` | Path to the config file |
| `--sync-commands` | `false` | Sync the command definitions to Discord on startup (to `dev_guilds`, or globally if that's empty) |

## Adding a command

{{% steps %}}

### Create the command file

Add a file next to the other commands with the definition and the handler:

```go {filename="bottemplate/commands/ping.go"}
package commands

import (
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
)

var ping = discord.SlashCommandCreate{
	Name:        "ping",
	Description: "Replies with pong",
}

func PingHandler(e *handler.CommandEvent) error {
	return e.CreateMessage(discord.NewMessageCreate().
		WithContent("Pong!").
		WithEphemeral(true),
	)
}
```

If the handler needs the bot's state (the config, the client, a database you add later), write it like `VersionHandler`: a function that takes `*bottemplate.Bot` and returns a `handler.CommandHandler`.

### Add it to the command list

```go {filename="bottemplate/commands/commands.go", hl_lines=[8]}
package commands

import "github.com/disgoorg/disgo/discord"

var Commands = []discord.ApplicationCommandCreate{
	test,
	version,
	ping,
}
```

### Register the route

In `main.go`, register the handler on the router next to the others:

```go {filename="main.go", hl_lines=[4]}
	h := handler.New()
	h.Command("/test", commands.TestHandler)
	h.Autocomplete("/test", commands.TestAutocompleteHandler)
	h.Command("/version", commands.VersionHandler(b))
	h.Command("/ping", commands.PingHandler)
	h.Component("/test-button", components.TestComponent)
```

### Sync and run

```sh
go run . --sync-commands=true
```

{{% /steps %}}

The same pattern works for components and modals: add a handler in `components/` and register it with `h.Component(...)` or `h.Modal(...)`. See [Components](/docs/disgo/components) and [Modals](/docs/disgo/modals).

## Docker

Build and run the image locally:

```sh
docker build -t my-bot .
docker run --rm -v "$PWD/config.toml:/var/lib/config.toml" my-bot
```

Or use the included `docker-compose.yml`. It runs `ghcr.io/disgoorg/bot-template`, so change `image:` to your own image (the `docker.yml` workflow publishes it to `ghcr.io/<you>/<your-bot>` when you push to your repository). The compose file passes `--sync-commands=true`, so commands are synced on every start.

For systemd, environment files and more deployment options, see [Deployment](/guide/production/deployment).

## See also

- [Project Structure](/guide/production/project-structure): how to grow a bot beyond a handful of commands
- [Handler](/docs/disgo/handler): routing, groups and middlewares
- [Application Commands](/docs/disgo/application-commands): options, subcommands and permissions
