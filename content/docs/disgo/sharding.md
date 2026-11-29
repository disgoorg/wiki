---
title: Sharding
weight: 12
description: Splitting your bot's guilds across multiple gateway connections with the sharding package.
---

A single gateway connection can only serve a limited number of guilds. **Discord requires sharding once your bot is in 2,500 guilds**, and refuses to identify unsharded connections beyond that. Sharding splits your guilds across multiple gateway connections ("shards"); each guild is always handled by shard `(guild_id >> 22) % shard_count`.

DisGo's [`sharding`](https://pkg.go.dev/github.com/disgoorg/disgo/sharding) package runs and supervises these connections for you. You don't need it for small bots, but switching later is easy, since the rest of your code stays the same.

## Using the shard manager

Use `bot.WithShardManagerConfigOpts` **instead of** `bot.WithGatewayConfigOpts`, move your gateway options into `sharding.WithGatewayConfigOpts`, and call `client.OpenShardManager` instead of `client.OpenGateway`:

```go {filename="main.go"}
package main

import (
	"context"
	"log/slog"
	"os"
	"os/signal"
	"syscall"

	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/gateway"
	"github.com/disgoorg/disgo/sharding"
)

func main() {
	client, err := disgo.New(os.Getenv("DISCORD_TOKEN"),
		bot.WithShardManagerConfigOpts(
			// applied to every shard
			sharding.WithGatewayConfigOpts(
				gateway.WithIntents(gateway.IntentGuilds, gateway.IntentGuildMessages),
				gateway.WithPresenceOpts(gateway.WithWatchingActivity("all shards")),
			),
			sharding.WithAutoScaling(true),
		),
		bot.WithEventListenerFunc(func(e *events.Ready) {
			slog.Info("shard ready", slog.Int("shard_id", e.ShardID()), slog.Int("guilds", len(e.Guilds)))
		}),
	)
	if err != nil {
		panic(err)
	}
	defer client.Close(context.TODO())

	if err = client.OpenShardManager(context.TODO()); err != nil {
		panic(err)
	}

	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
}
```

## Shard count and IDs

When the shard manager is created, DisGo calls `GET /gateway/bot` and by default uses **Discord's recommended shard count** and manages **all** shards (`0` to `count-1`). It also respects the `max_concurrency` limit Discord returns, so shards identify as fast as allowed but no faster.

To pick the numbers yourself, for example to split shards across several processes or servers:

```go
bot.WithShardManagerConfigOpts(
	sharding.WithShardCount(8),        // total shards across all processes
	sharding.WithShardIDs(0, 1, 2, 3), // shards this process runs
	sharding.WithGatewayConfigOpts(gateway.WithIntents(gateway.IntentGuilds)),
)
```

Another process would then run `sharding.WithShardIDs(4, 5, 6, 7)` with the same shard count.

{{< callout type="warning" >}}
Every process must use the same total shard count, and every shard ID must run exactly once. Otherwise guilds are either handled twice or not at all.
{{< /callout >}}

## Auto-scaling

With `sharding.WithAutoScaling(true)`, when Discord closes a shard because it has too many guilds (close code `4011`, *Sharding required*), DisGo re-shards automatically: it splits that shard into `sharding.WithShardSplitCount(n)` new shards (default 2) and opens them. This keeps a growing single-process bot online without a restart.

## Events per shard

All shards feed into the same event manager, so your listeners work unchanged. Use `e.ShardID()` (available on every event) to tell where an event came from. `events.Ready` fires **once per shard**, so don't run one-time startup code there without a guard (e.g. `sync.Once`).

Working with shards directly:

```go
// every running shard
for shard := range client.ShardManager.Shards() {
	slog.Info("shard",
		slog.Int("id", shard.ShardID()),
		slog.Int("count", shard.ShardCount()),
		slog.Duration("latency", shard.Latency()),
	)
}

// the shard responsible for a guild (also works without sharding)
shard, err := client.Shard(guildID)

// pure calculation
shardID := sharding.ShardIDByGuild(guildID, shardCount)
```

`client.SetPresence` only works with a single gateway. With sharding, update each shard:

```go
for shard := range client.ShardManager.Shards() {
	_ = client.SetPresenceForShard(ctx, shard.ShardID(), gateway.WithPlayingActivity("on many shards"))
}
```

The shard manager can also open, close and resume single shards at runtime (`OpenShard`, `CloseShard`, `ResumeShard`). To resume sessions after a restart, collect each shard's `SessionID()`, `LastSequenceReceived()` and `ResumeURL()` on shutdown and pass them back with `sharding.WithShardIDsWithStates(map[int]sharding.ShardState{...})`.

## Other options

| Option | Purpose |
| --- | --- |
| `sharding.WithLogger(...)` | Logger for the shard manager |
| `sharding.WithCloseHandler(...)` | Called when a shard closes and can't reconnect on its own |
| `sharding.WithIdentifyRateLimiter(...)` | Custom identify rate limiter, e.g. one shared across processes via Redis |
| `sharding.WithGatewayCreateFunc(...)` | Custom gateway implementation per shard |
| `bot.WithDefaultShardManager()` | Shard manager with defaults (and no intents) |

## See also

- [Gateway](/docs/disgo/gateway): options passed to every shard
- [`_examples/sharding`](https://github.com/disgoorg/disgo/tree/master/_examples/sharding)
- [Discord docs: Sharding](https://discord.com/developers/docs/events/gateway#sharding)
- [Go reference: sharding](https://pkg.go.dev/github.com/disgoorg/disgo/sharding)
