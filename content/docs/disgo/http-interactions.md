---
title: HTTP Interactions
weight: 13
description: Receiving slash commands and other interactions over HTTP with the httpserver package instead of the gateway.
---

Instead of receiving interactions over the gateway websocket, Discord can send them as HTTP `POST` requests to a URL you control (the *Interactions Endpoint URL*). DisGo's [`httpserver`](https://pkg.go.dev/github.com/disgoorg/disgo/httpserver) package runs that endpoint: it verifies Discord's Ed25519 signature, answers Discord's `PING` checks, parses the interaction and dispatches the same [interaction events](/docs/disgo/interactions) you'd get from the gateway.

## Gateway or HTTP?

| | Gateway | HTTP |
| --- | --- | --- |
| Receives | All events you have intents for, including interactions | **Only interactions** (commands, components, autocomplete, modals) |
| Connection | Long-lived websocket, needs a constantly running process | Stateless HTTP requests, scales horizontally, works behind load balancers and on serverless-style platforms |
| Needs | Outgoing internet access | A **public HTTPS URL** (reverse proxy, tunnel or TLS) |
| Cache | Filled from events | Stays empty (no events) |
| Presence / online status | Yes | No, the bot shows as offline |

Choose HTTP if your bot only reacts to interactions and you want simple, stateless scaling. Choose the gateway if you need any other events (messages, members, voice, …). You can also run both in one client, but then Discord delivers interactions **only to the HTTP endpoint** once an Interactions Endpoint URL is set.

## Setup

{{% steps %}}

### Get your public key

In the [Developer Portal](https://discord.com/developers/applications), open your app's *General Information* page and copy the **Public Key**.

### Run the HTTP server

Pass the public key and options with `bot.WithHTTPServerConfigOpts`, then call `client.OpenHTTPServer()`:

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
	"github.com/disgoorg/disgo/httpserver"
)

var commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "ping",
		Description: "Replies with pong",
	},
	discord.SlashCommandCreate{
		Name:        "slow",
		Description: "Takes a while",
	},
}

func main() {
	client, err := disgo.New(os.Getenv("DISCORD_TOKEN"),
		bot.WithHTTPServerConfigOpts(os.Getenv("DISCORD_PUBLIC_KEY"),
			httpserver.WithURL("/interactions/callback"), // default
			httpserver.WithAddress(":8080"),              // default is ":80"
		),
		bot.WithEventListenerFunc(onCommand),
	)
	if err != nil {
		panic(err)
	}

	if _, err = client.Rest.SetGlobalCommands(client.ApplicationID, commands); err != nil {
		panic(err)
	}

	// starts listening in the background
	if err = client.OpenHTTPServer(); err != nil {
		panic(err)
	}
	slog.Info("listening for interactions on :8080/interactions/callback")

	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	client.Close(ctx)
}

func onCommand(e *events.ApplicationCommandInteractionCreate) {
	switch e.Data.CommandName() {
	case "ping":
		_ = e.CreateMessage(discord.NewMessageCreate().WithContent("pong"))

	case "slow":
		// acknowledge within 3 seconds...
		if err := e.DeferCreateMessage(false); err != nil {
			return
		}
		// ...then finish the work and edit the response via REST
		go func() {
			time.Sleep(5 * time.Second)
			_, _ = e.Client().Rest.UpdateInteractionResponse(e.ApplicationID(), e.Token(),
				discord.NewMessageUpdate().WithContent("done!"))
		}()
	}
}
```

### Make it reachable over HTTPS

Discord only calls HTTPS URLs. Put the server behind a reverse proxy (Caddy, nginx, Traefik) or a tunnel (e.g. cloudflared, ngrok) for local development. Alternatively, let DisGo terminate TLS itself with `httpserver.WithTLS("cert.pem", "key.pem")`.

### Set the Interactions Endpoint URL

Back on the *General Information* page, enter your public URL, e.g. `https://bot.example.com/interactions/callback`, and save. Discord immediately sends a signed `PING` and an intentionally invalid request to verify your endpoint. DisGo answers both correctly, so the URL saves only while your bot is running.

{{% /steps %}}

## Responding

Your listeners use the normal [interaction methods](/docs/disgo/interactions) (`CreateMessage`, `DeferCreateMessage`, `Modal`, `UpdateMessage`, …). With HTTP, the **initial response is written as the HTTP response body** of Discord's request instead of being sent through a separate REST call. Everything after that (editing the original response, follow-up messages) goes through REST as usual:

```go
_, _ = e.Client().Rest.UpdateInteractionResponse(e.ApplicationID(), e.Token(), discord.NewMessageUpdate().WithContent("done!"))
_, _ = e.Client().Rest.CreateFollowupMessage(e.ApplicationID(), e.Token(), discord.NewMessageCreate().WithContent("follow-up"))
```

{{< callout type="warning" >}}
You must respond within **3 seconds**. After about 3.1 seconds DisGo gives up, answers Discord with a timeout and the respond call returns `discord.ErrInteractionExpired`. For slow work, defer first and edit later. You can only respond once; a second call returns `discord.ErrInteractionAlreadyReplied`.
{{< /callout >}}

The [handler](/docs/disgo/handler) router works with HTTP interactions exactly like with the gateway; just register it with `bot.WithEventListeners(r)`.

## Server options

| Option | Default | Purpose |
| --- | --- | --- |
| `httpserver.WithURL(path)` | `/interactions/callback` | Path the handler is mounted on |
| `httpserver.WithAddress(addr)` | `:80` | Listen address |
| `httpserver.WithTLS(certFile, keyFile)` | none | Serve HTTPS directly |
| `httpserver.WithServeMux(mux)` | new `http.ServeMux` | Mount on your own mux, e.g. to also serve a health check or website |
| `httpserver.WithHTTPServer(srv)` | `&http.Server{ReadHeaderTimeout: 5s}` | Custom `*http.Server` (timeouts, …) |
| `httpserver.WithVerifier(v)` | `crypto/ed25519` | Custom signature verifier (see below) |
| `httpserver.WithLogger(logger)` | client logger | Logger |

If you already run your own HTTP server, you don't have to use `Start()` at all: [`httpserver.HandleInteraction`](https://pkg.go.dev/github.com/disgoorg/disgo/httpserver#HandleInteraction) returns a plain `http.HandlerFunc` you can mount anywhere.

### Custom signature verification

Signatures are checked with the standard library's `crypto/ed25519` by default. You can plug in a faster implementation by implementing [`httpserver.Verifier`](https://pkg.go.dev/github.com/disgoorg/disgo/httpserver#Verifier) (`Verify(publicKey, message, sig []byte) bool` and `SignatureSize() int`) and passing it with `httpserver.WithVerifier`. [`_examples/application_commands/http`](https://github.com/disgoorg/disgo/tree/master/_examples/application_commands/http) shows this with `github.com/oasisprotocol/curve25519-voi`.

{{< callout type="info" >}}
The `httpserver` README in the DisGo repository still mentions a package-level `httpserver.Verify` variable. That no longer exists; use `httpserver.WithVerifier`.
{{< /callout >}}

## See also

- [Interactions](/docs/disgo/interactions): response types, deferring and follow-ups
- [Application commands](/docs/disgo/application-commands): registering commands
- [Handler](/docs/disgo/handler): routing commands and components
- [Discord docs: Receiving interactions](https://discord.com/developers/docs/interactions/overview#preparing-for-interactions)
- [Go reference: httpserver](https://pkg.go.dev/github.com/disgoorg/disgo/httpserver)
