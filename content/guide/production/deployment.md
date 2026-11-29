---
title: Deployment
description: Build a static binary, package it with Docker, run it with docker compose or systemd and shut it down gracefully.
prev: guide/production/project-structure
next: guide/bot-template
weight: 2
---

Your bot is structured and configurable, now it needs a home that isn't your laptop. The good news: Go makes this easy. A Go program compiles to a single binary with no runtime to install, so whether you pick a VPS, a Raspberry Pi or a container platform, the steps are nearly the same. In this chapter we'll build that binary, wrap it in a Docker image, run it with docker compose or systemd, and make sure it shuts down cleanly.

## Building a static binary

```sh
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o bot .
```

- `CGO_ENABLED=0` builds a fully **static** binary that doesn't depend on the C library of the machine it runs on. It runs on any Linux distribution, in Alpine, distroless and even `scratch` images. DisGo is pure Go, so you lose nothing.
- `-trimpath` removes your local file paths from the binary, `-ldflags="-s -w"` strips debug symbols and makes it a few MB smaller.

### Cross-compiling

Go can build for another OS and CPU architecture from any machine. Set `GOOS` and `GOARCH`:

{{< tabs >}}
  {{< tab name="Linux / macOS (bash, zsh)" >}}

  ```sh
  # a typical Linux server
  CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o bot .
  # a Raspberry Pi 4/5 or an ARM cloud server
  CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath -ldflags="-s -w" -o bot .
  ```

  {{< /tab >}}

  {{< tab name="Windows (PowerShell)" >}}

  ```powershell
  # sets the build variables for this PowerShell session only
  $env:CGO_ENABLED = "0"; $env:GOOS = "linux"; $env:GOARCH = "amd64"
  go build -trimpath -ldflags="-s -w" -o bot .
  ```

  {{< /tab >}}
{{< /tabs >}}

Copy the binary and your `config.toml` to your server (e.g. with `scp bot config.toml user@server:`) and it's ready to run: `./bot` reads `config.toml` from the current directory, `./bot --config /path/to/config.toml` from anywhere else. `go tool dist list` shows every supported combination.

### Embedding the version

The `main.go` from the [previous chapter](/guide/production/project-structure#wiring-it-up-in-maingo) has a `var version = "dev"`. Override it at build time so your logs tell you exactly what is running:

```sh
go build -ldflags="-s -w -X main.version=$(git describe --tags --always)" -o bot .
```

## Docker

A multi-stage `Dockerfile` compiles the bot in a Go image and copies only the binary into a tiny runtime image:

```dockerfile {filename="Dockerfile"}
# syntax=docker/dockerfile:1
FROM golang:1.25-alpine AS build
WORKDIR /build

# download dependencies first, so this layer is cached until go.mod/go.sum change
COPY go.mod go.sum ./
RUN go mod download

COPY . .
ARG VERSION=dev
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -X main.version=${VERSION}" -o /bot .

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /bot /bot
# the config file is mounted here at runtime, it's never part of the image
ENTRYPOINT ["/bot", "--config", "/app/config.toml"]
```

The final image is only a few MB and contains your binary, CA certificates (needed for the TLS connections to Discord) and timezone data — no shell, no package manager. The `:nonroot` tag runs the bot as an unprivileged user. If you want a shell for debugging, use `alpine` as the runtime image instead. A `scratch` image works too, but then you need to copy `/etc/ssl/certs/ca-certificates.crt` into it yourself.

{{< callout type="info" >}}
The Go version of the build image must be at least the `go` version in your `go.mod`. If `go mod download` complains about a toolchain, bump the image tag (e.g. `golang:1.26-alpine`).
{{< /callout >}}

The `ENTRYPOINT` always passes `--config /app/config.toml`, so the bot expects its config file at that path inside the container. We don't copy it into the image — we mount it when the container starts. Add a `.dockerignore` so your `config.toml` and the Git history never end up in the build context:

```text {filename=".dockerignore"}
.git
config.toml
```

Build the image, then run it with your `config.toml` mounted read-only (`:ro`):

```sh
docker build --build-arg VERSION=$(git describe --tags --always) -t awesome-discord-bot .
docker run --rm -v "$PWD/config.toml:/app/config.toml:ro" awesome-discord-bot
# register the commands once, after they changed
docker run --rm -v "$PWD/config.toml:/app/config.toml:ro" awesome-discord-bot --sync-commands
```

Everything after the image name is appended to the `ENTRYPOINT` as arguments, which is why `--sync-commands` works.

{{< callout type="warning" >}}
Inside the container the bot runs as the `nonroot` user (UID `65532`), so it must be able to read the mounted file. If you protected `config.toml` with `chmod 600` on a Linux server, give it to that user: `sudo chown 65532 config.toml`. Otherwise the bot exits with `failed to open config: ... permission denied`.
{{< /callout >}}

## docker compose

For a bot that should keep running, docker compose is more comfortable than long `docker run` commands. The `volumes:` entry mounts your `config.toml` next to the `docker-compose.yml` into the container, just like `-v` above:

```yaml {filename="docker-compose.yml"}
services:
  bot:
    build: .
    restart: unless-stopped
    volumes:
      - ./config.toml:/app/config.toml:ro
```

For production, switch to JSON logs and drop `guild_id` to register your commands globally (see [guild vs. global commands](/guide/production/project-structure#guild-commands-for-development-global-for-production)):

```toml {filename="config.toml"}
[bot]
token = "your-bot-token"

[log]
level = "info"
format = "json"
```

```sh
docker compose up -d --build                 # build and start in the background
docker compose logs -f bot                   # follow the logs
docker compose run --rm bot --sync-commands  # sync commands (starts a second instance briefly)
```

`restart: unless-stopped` restarts the bot after a crash or a server reboot. `docker compose down` (or `docker stop`) sends `SIGTERM` and waits 10 seconds before killing the container — that's what our [graceful shutdown](#graceful-shutdown) handles.

{{< callout type="warning" >}}
`docker compose run --rm bot --sync-commands` starts a second instance of your bot while the first is still running, so both are briefly online and both receive events. That's fine for syncing commands, but if you prefer, stop the bot first, or add the flag to a one-off `command:` and restart.
{{< /callout >}}

### Adding Lavalink

Building a [music bot](/guide/music-bot/lavalink-setup)? Run Lavalink in the same compose file (or run it on its own as described in the [Lavalink docs](https://lavalink.dev/getting-started/index.html)):

```yaml {filename="docker-compose.yml"}
services:
  bot:
    build: .
    restart: unless-stopped
    volumes:
      - ./config.toml:/app/config.toml:ro
    depends_on:
      - lavalink

  lavalink:
    image: ghcr.io/lavalink-devs/lavalink:4
    restart: unless-stopped
    environment:
      - _JAVA_OPTIONS=-Xmx1G
    volumes:
      - ./application.yml:/opt/Lavalink/application.yml
      - ./plugins/:/opt/Lavalink/plugins/
```

Inside the compose network the bot reaches Lavalink by its service name, `lavalink`, instead of `localhost`. Change the `[lavalink]` section of the bot's `config.toml` accordingly, and keep the password in sync with Lavalink's `application.yml`:

```toml {filename="config.toml"}
[lavalink]
address = "lavalink:2333" # the service name instead of localhost
password = "youshallnotpass"
```

Use the `application.yml` from the [Lavalink setup](/docs/disgolink/#running-a-lavalink-server). There's no `ports:` section on purpose: only the bot needs to reach Lavalink, so it doesn't have to be exposed to the internet. `depends_on` only waits for the container to *start*, not for Lavalink to be ready, so make sure your bot retries connecting to the node.

## systemd

Prefer running the binary directly on a Linux server? systemd starts it on boot, restarts it on crashes and collects its logs.

{{% steps %}}

### Copy the binary and create a user

```sh
sudo useradd --system --no-create-home --shell /usr/sbin/nologin discord-bot
sudo mkdir -p /opt/awesome-discord-bot
sudo cp bot /opt/awesome-discord-bot/bot
```

Running the bot as its own unprivileged user limits the damage if something goes wrong.

### Store the configuration

Put your production `config.toml` (with `format = "json"` in the `[log]` section, if you like) into `/etc/awesome-discord-bot/` and make it readable only by the bot's user:

```sh
sudo mkdir -p /etc/awesome-discord-bot
sudo cp config.toml /etc/awesome-discord-bot/config.toml
sudo chown discord-bot /etc/awesome-discord-bot/config.toml
sudo chmod 600 /etc/awesome-discord-bot/config.toml
```

The bot reads the file itself after systemd switched to the `discord-bot` user, so that user has to own it. Nobody else on the server can read your token.

### Create the unit file

```ini {filename="/etc/systemd/system/awesome-discord-bot.service"}
[Unit]
Description=Awesome Discord Bot
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=discord-bot
WorkingDirectory=/opt/awesome-discord-bot
ExecStart=/opt/awesome-discord-bot/bot --config /etc/awesome-discord-bot/config.toml
Restart=on-failure
RestartSec=5s
# systemd sends SIGTERM and waits this long before it kills the bot
TimeoutStopSec=15s

# a little hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

### Start it

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now awesome-discord-bot
sudo journalctl -u awesome-discord-bot -f   # follow the logs
```

To sync commands after an update, stop the service and run the bot once by hand as the same user with the same config file. Press `CTRL+C` once it logs `bot is running`, then start the service again:

```sh
sudo systemctl stop awesome-discord-bot
sudo systemd-run --pty -p User=discord-bot /opt/awesome-discord-bot/bot --config /etc/awesome-discord-bot/config.toml --sync-commands
sudo systemctl start awesome-discord-bot
```

{{% /steps %}}

`Restart=on-failure` restarts the bot when it exits with an error (like our `os.Exit(1)` on a failed login or a broken config file) or crashes, but not when you stop it with `systemctl stop`.

## Graceful shutdown

Both `docker stop` and `systemctl stop` send `SIGTERM` and give the process a few seconds before killing it. Our `main.go` already handles this:

```go
// ctx is cancelled on CTRL+C or SIGTERM (docker stop, systemctl stop, ...)
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

// ... open the gateway ...

<-ctx.Done()
logger.Info("shutting down")

closeCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
b.Client.Close(closeCtx)
```

`client.Close` closes voice connections and the gateway with a normal close code, so Discord shows your bot offline right away instead of after a timeout, and then shuts down the REST client. The timeout keeps a hanging connection from blocking the shutdown forever — keep it **shorter** than your platform's kill timeout (10 seconds by default for Docker, `TimeoutStopSec` for systemd). Close your own resources (database, Lavalink client) after it. See [Client → Graceful shutdown](/docs/disgo/client#graceful-shutdown) for details.

{{< callout type="info" >}}
`os.Exit` skips deferred functions. That's fine for errors during startup, but don't call it (or `log.Fatal`) after the gateway is open, or the bot won't close cleanly.
{{< /callout >}}

## Keeping your token safe

- **Never bake secrets into an image.** No `COPY config.toml` in your `Dockerfile`: anyone who can pull the image can read every layer. Mount the file at runtime (`-v ...:ro` or `volumes:`) or copy it to the server next to the binary.
- **Keep it out of Git.** `config.toml` belongs in `.gitignore` *and* `.dockerignore`. Commit `config.example.toml` with placeholder values instead, so others know which keys to fill in.
- **Use your platform's secret store** if it has one: Docker secrets and Kubernetes secrets can be mounted as a file, so point `--config` at it.
- **Restrict access.** `chmod 600` the config file, owned by the unprivileged user the bot runs as.
- **Reset a leaked token immediately** in the [developer portal](https://discord.com/developers/applications). Resetting invalidates the old token, so the leak is harmless afterwards.

## Staying online

- **Let the supervisor handle crashes.** `restart: unless-stopped` or `Restart=on-failure` bring the bot back. DisGo reconnects and resumes the gateway session on its own after network hiccups, so you don't need your own reconnect logic.
- **Watch the logs.** With JSON logs you can ship them to Loki, Grafana Cloud, Datadog or similar and alert on `level=ERROR`.
- **Know whether it's alive.** A free uptime monitor can watch an HTTP endpoint. A tiny `net/http` server in your bot that answers `/healthz` with `200` (and maybe reports `client.Gateway.Status()`) gives Docker `HEALTHCHECK`s, Kubernetes probes and monitors something to check. Our `/info` command shows uptime and gateway latency for a quick manual check.
- **Metrics and tracing:** [oteldisgo](/docs/libraries/oteldisgo) is a handler middleware that traces your commands with OpenTelemetry.
- **Plan updates.** A restart takes a few seconds in which interactions fail. Deploy when your bot is quiet, and keep your commands backwards compatible: buttons on old messages still send their old custom IDs (a [`NotFound` handler](/docs/disgo/handler#errors-and-not-found) catches the ones you removed).

## When to shard

A single gateway connection can serve up to **2,500 guilds**. Beyond that Discord requires [sharding](/docs/disgo/sharding): splitting your guilds across several gateway connections. DisGo's shard manager does this for you — switching mostly means using `bot.WithShardManagerConfigOpts` instead of `bot.WithGatewayConfigOpts` and `client.OpenShardManager` instead of `client.OpenGateway`. Start thinking about it when your bot approaches ~2,000 guilds; until then a single connection is simpler.

## HTTP interactions instead of a gateway

If your bot *only* responds to slash commands, buttons and modals — no message events, no voice, no presence — it doesn't need a gateway connection at all. Discord can send interactions to an HTTPS endpoint instead, which works great on serverless platforms and scales horizontally behind a load balancer. See [HTTP Interactions](/docs/disgo/http-interactions) for setup, signature verification and how to expose the endpoint.

## Next steps

- [Bot template](/guide/bot-template#docker): a ready-made Dockerfile, docker-compose file and GitHub Actions workflow.
- [Sharding](/docs/disgo/sharding) and [HTTP Interactions](/docs/disgo/http-interactions): scaling beyond a single gateway connection.
