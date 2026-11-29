---
title: Client
weight: 2
description: Creating and configuring the bot.Client, logging with slog, graceful shutdown and REST-only usage.
---

The [`bot.Client`](https://pkg.go.dev/github.com/disgoorg/disgo/bot#Client) is the heart of a DisGo bot. It bundles the REST client, the gateway (or shard manager), the HTTP interaction server, the cache, the voice manager and the event manager into one struct, configured through functional options.

## Creating a client

Create a client with [`disgo.New`](https://pkg.go.dev/github.com/disgoorg/disgo#New). It takes your bot token and any number of `bot.ConfigOpt`s:

```go
client, err := disgo.New(os.Getenv("DISCORD_TOKEN"),
	bot.WithGatewayConfigOpts(
		gateway.WithIntents(gateway.IntentGuilds, gateway.IntentGuildMessages),
	),
	bot.WithEventListenerFunc(func(e *events.Ready) {
		slog.Info("logged in", slog.String("user", e.User.Username))
	}),
)
if err != nil {
	panic(err)
}
```

`disgo.New` parses the application ID out of the token (no network request), then builds every component from the options you passed. It returns an error if the token is empty or malformed.

{{< callout type="info" >}}
There is no `bot.New`. `disgo.New` is a thin wrapper around [`bot.BuildClient`](https://pkg.go.dev/github.com/disgoorg/disgo/bot#BuildClient), which additionally takes the gateway event handlers and library identification. You only need `bot.BuildClient` if you want to replace DisGo's built-in gateway event handlers.
{{< /callout >}}

### What gets created

Not every component is always created. This keeps a REST-only client lightweight:

| Component | Field | Created when |
| --- | --- | --- |
| REST | `client.Rest` | always |
| Cache | `client.Caches` | always (but caches nothing by default, see [Cache](/docs/disgo/cache)) |
| Event manager | `client.EventManager` | always |
| Voice manager | `client.VoiceManager` | always |
| Member chunking | `client.MemberChunkingManager` | always |
| Gateway | `client.Gateway` | you pass `bot.WithGatewayConfigOpts(...)`, `bot.WithDefaultGateway()` or `bot.WithGateway(...)` |
| Shard manager | `client.ShardManager` | you pass `bot.WithShardManagerConfigOpts(...)`, `bot.WithDefaultShardManager()` or `bot.WithShardManager(...)` |
| HTTP server | `client.HTTPServer` | you pass `bot.WithHTTPServerConfigOpts(publicKey, ...)` or `bot.WithHTTPServer(...)` |

Creating the gateway or shard manager makes one REST call (`GET /gateway` or `GET /gateway/bot`) to look up the gateway URL and the recommended shard count.

{{< callout type="warning" >}}
If you pass neither a gateway nor a shard manager option, the client has **no gateway** and `client.OpenGateway` returns `discord.ErrNoGateway`. Use `bot.WithDefaultGateway()` if you don't need to configure anything (note that this connects with no intents).
{{< /callout >}}

## Configuration options

All options live in the [`bot`](https://pkg.go.dev/github.com/disgoorg/disgo/bot#ConfigOpt) package. Most components come in two flavours: `With<X>ConfigOpts(...)` configures the default implementation, `With<X>(...)` injects your own implementation.

| Option | Purpose |
| --- | --- |
| `WithLogger(*slog.Logger)` | Logger for the client and all its components |
| `WithGatewayConfigOpts(...gateway.ConfigOpt)` | Create a gateway and configure it (intents, presence, compression, …). See [Gateway](/docs/disgo/gateway) |
| `WithDefaultGateway()` | Create a gateway with default settings |
| `WithGateway(gateway.Gateway)` | Use your own gateway |
| `WithShardManagerConfigOpts(...sharding.ConfigOpt)` | Create a shard manager. See [Sharding](/docs/disgo/sharding) |
| `WithDefaultShardManager()` / `WithShardManager(...)` | Default / custom shard manager |
| `WithHTTPServerConfigOpts(publicKey, ...httpserver.ConfigOpt)` | Create the HTTP interaction server. See [HTTP interactions](/docs/disgo/http-interactions) |
| `WithHTTPServer(httpserver.Server)` | Use your own HTTP server |
| `WithCacheConfigOpts(...cache.ConfigOpt)` | Configure cache flags and policies. See [Cache](/docs/disgo/cache) |
| `WithCaches(cache.Caches)` | Use your own cache implementation |
| `WithRestClientConfigOpts(...rest.ClientConfigOpt)` | Low-level HTTP client options: `*http.Client`, rate limiter, base URL, user agent |
| `WithRestClient(rest.Client)` | Use your own low-level REST client |
| `WithRestConfigOpts(...rest.ConfigOpt)` | High-level REST options, e.g. `rest.WithDefaultAllowedMentions` |
| `WithRest(rest.Rest)` | Use your own `rest.Rest` |
| `WithEventListeners(...bot.EventListener)` | Register listeners. See [Events](/docs/disgo/events) |
| `WithEventListenerFunc(func(e E))` | Register a single typed listener function |
| `WithEventListenerChan(chan<- E)` | Deliver events of type `E` to a channel |
| `WithEventManagerConfigOpts(...bot.EventManagerConfigOpt)` | Event manager options, e.g. `bot.WithAsyncEventsEnabled()` |
| `WithEventManager(bot.EventManager)` | Use your own event manager |
| `WithMemberChunkingFilter(bot.MemberChunkingFilter)` | Which guilds to request all members for on join. See [Gateway](/docs/disgo/gateway#member-chunking) |
| `WithMemberChunkingManager(...)` | Use your own member chunking manager |
| `WithVoiceManagerConfigOpts(...voice.ManagerConfigOpt)` | Voice options, e.g. the DAVE session factory. See [Voice](/docs/disgo/voice) |
| `WithVoiceManager(voice.Manager)` | Use your own voice manager |

A more complete setup:

```go
client, err := disgo.New(os.Getenv("DISCORD_TOKEN"),
	bot.WithLogger(logger),
	bot.WithGatewayConfigOpts(
		gateway.WithIntents(gateway.IntentGuilds, gateway.IntentGuildMessages),
	),
	bot.WithCacheConfigOpts(
		cache.WithCaches(cache.FlagGuilds, cache.FlagChannels, cache.FlagRoles),
	),
	bot.WithRestConfigOpts(
		rest.WithDefaultAllowedMentions(discord.AllowedMentions{RepliedUser: true}),
	),
	bot.WithEventManagerConfigOpts(
		bot.WithAsyncEventsEnabled(),
	),
	bot.WithEventListenerFunc(func(e *events.Ready) {
		e.Client().Logger.Info("logged in", slog.String("user", e.User.Username))
	}),
)
```

## Using the client

`bot.Client` is a struct with **exported fields**, not getter methods. Older tutorials call `client.Rest()` or `client.Caches()`; in v0.20.0 these are `client.Rest` and `client.Caches`.

| Field / method | Description |
| --- | --- |
| `client.Token` | The bot token |
| `client.ApplicationID` | Your application ID (parsed from the token) |
| `client.ID()` | The bot user's ID, from the cached self user (0 before `Ready`) |
| `client.Logger` | The `*slog.Logger` passed via `WithLogger` |
| `client.Rest` | The [REST](/docs/disgo/rest) client (`rest.Rest`) |
| `client.Caches` | The [cache](/docs/disgo/cache) (`cache.Caches`) |
| `client.Gateway` / `client.ShardManager` | The gateway connection(s), `nil` if not configured |
| `client.HTTPServer` | The HTTP interaction server, `nil` if not configured |
| `client.VoiceManager` | The [voice](/docs/disgo/voice) manager |
| `client.EventManager` | The event manager |
| `client.MemberChunkingManager` | Requests guild members over the gateway |
| `OpenGateway(ctx)` | Connect the gateway. Blocks until Discord confirms the session (or `ctx` is done) |
| `OpenShardManager(ctx)` | Connect all shards |
| `OpenHTTPServer()` | Start the HTTP interaction server (non-blocking) |
| `HasGateway()` / `HasShardManager()` / `HasHTTPServer()` | Check what is configured |
| `Shard(guildID)` | The gateway responsible for a guild (works with and without sharding) |
| `AddEventListeners(...)` / `RemoveEventListeners(...)` | Add or remove listeners at runtime |
| `SetPresence(ctx, ...)` / `SetPresenceForShard(ctx, shardID, ...)` | Update the bot's [presence](/docs/disgo/gateway#presence) |
| `UpdateVoiceState(ctx, guildID, channelID, mute, deaf)` | Send a raw voice state update (prefer the voice manager) |
| `RequestMembers(...)` / `RequestMembersWithQuery(...)` | Send raw member requests (prefer `MemberChunkingManager`) |
| `Close(ctx)` | Close voice connections, gateway, shards, HTTP server and REST |

Inside event listeners you get the client from the event with `e.Client()`, so you rarely need a global variable.

## Logging

DisGo logs through [`log/slog`](https://pkg.go.dev/log/slog). By default it uses `slog.Default()`. Pass your own logger with `bot.WithLogger`; it is handed down to the REST client, rate limiters, gateway, shard manager, HTTP server and voice manager. Each component adds a `name` attribute (e.g. `name=gateway`, plus `shard_id` and `shard_count`) so you can tell log lines apart.

```go
logger := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
	Level: slog.LevelInfo, // use slog.LevelDebug to see gateway payloads and REST requests
}))
slog.SetDefault(logger)

client, err := disgo.New(token, bot.WithLogger(logger) /* ... */)
```

Debug level is very verbose (it logs every gateway message and REST request/response) but invaluable when something doesn't work.

## Graceful shutdown

Always call `client.Close` when your program exits. It closes voice connections, the gateway (with a normal close code, so Discord marks the bot offline right away instead of waiting for a timeout), the REST client, the shard manager and the HTTP server. Give it a context with a timeout so shutdown can't hang forever.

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
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/gateway"
)

func main() {
	logger := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}))

	client, err := disgo.New(os.Getenv("DISCORD_TOKEN"),
		bot.WithLogger(logger),
		bot.WithGatewayConfigOpts(
			gateway.WithIntents(gateway.IntentGuilds, gateway.IntentGuildMessages),
		),
		bot.WithEventListenerFunc(func(e *events.Ready) {
			e.Client().Logger.Info("logged in", slog.String("user", e.User.Username))
		}),
	)
	if err != nil {
		logger.Error("failed to build client", slog.Any("err", err))
		os.Exit(1)
	}

	// ctx is cancelled on CTRL-C or SIGTERM (e.g. docker stop)
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	if err = client.OpenGateway(ctx); err != nil {
		logger.Error("failed to open gateway", slog.Any("err", err))
		os.Exit(1)
	}
	logger.Info("bot is running", slog.String("disgo_version", disgo.Version))

	<-ctx.Done()
	logger.Info("shutting down")

	closeCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	client.Close(closeCtx)
}
```

`disgo.Version` contains the DisGo version from your module's build info, which is handy to log on startup.

## Using REST without a gateway

Many programs only need to call the API: cron jobs, CLIs, web dashboards, command registration scripts. Just don't pass any gateway options:

```go
client, err := disgo.New(os.Getenv("DISCORD_TOKEN"))
if err != nil {
	panic(err)
}
defer client.Close(context.TODO())

channelID := snowflake.GetEnv("DISCORD_CHANNEL_ID")
_, err = client.Rest.CreateMessage(channelID, discord.NewMessageCreate().WithContent("Hello from a cron job!"))
```

If you don't need the `bot.Client` at all, use the [`rest`](https://pkg.go.dev/github.com/disgoorg/disgo/rest) package directly:

```go
r := rest.New(rest.NewClient(os.Getenv("DISCORD_TOKEN")))
defer r.Close(context.TODO())

self, err := r.GetCurrentUser("") // empty bearer token = use the bot token
if err != nil {
	panic(err)
}
slog.Info("I am", slog.String("username", self.Username))
```

Without a gateway there are no events and the cache stays empty, because the cache is filled from gateway events.

## See also

- [Gateway](/docs/disgo/gateway): intents, presence and compression
- [Events](/docs/disgo/events): listening to what happens on Discord
- [REST](/docs/disgo/rest): calling the Discord API
- [Main file guide](/guide/disgo-bot/setting-up-your-bot/main-file): a step-by-step walkthrough
- [`_examples/ping_pong`](https://github.com/disgoorg/disgo/tree/master/_examples/ping_pong)
