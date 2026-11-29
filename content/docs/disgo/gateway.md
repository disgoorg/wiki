---
title: Gateway
weight: 3
description: Configuring the gateway connection - intents, privileged intents, presence, compression, member chunking and resuming.
---

The gateway is the websocket connection over which Discord pushes events (messages, members joining, interactions, …) to your bot. DisGo's [`gateway`](https://pkg.go.dev/github.com/disgoorg/disgo/gateway) package handles connecting, identifying, heartbeating, reconnecting and resuming for you. You configure it with `gateway.ConfigOpt`s passed to `bot.WithGatewayConfigOpts` (or `sharding.WithGatewayConfigOpts` when [sharding](/docs/disgo/sharding)).

```go
client, err := disgo.New(token,
	bot.WithGatewayConfigOpts(
		gateway.WithIntents(gateway.IntentGuilds, gateway.IntentGuildMessages),
		gateway.WithPresenceOpts(gateway.WithListeningActivity("/help")),
	),
)
// ...
err = client.OpenGateway(ctx)
```

## Intents

Intents tell Discord which groups of events you want to receive. **DisGo's default is no intents at all** (`gateway.IntentsNone`), so you must always pass the intents you need, otherwise your bot will connect but receive (almost) nothing.

```go
gateway.WithIntents(
	gateway.IntentGuilds,              // guild, channel, role, thread create/update/delete
	gateway.IntentGuildMessages,       // messages in guilds
	gateway.IntentGuildMessageReactions,
	gateway.IntentDirectMessages,      // messages in DMs
)
```

`WithIntents` accepts several values or a bitwise OR (`gateway.IntentGuilds | gateway.IntentGuildMessages`). Some useful groups are predefined:

| Constant | Contains |
| --- | --- |
| `gateway.IntentsNone` | nothing (the default) |
| `gateway.IntentsGuild` | all guild intents |
| `gateway.IntentsDirectMessage` | all DM intents |
| `gateway.IntentsNonPrivileged` | everything that doesn't need approval |
| `gateway.IntentsPrivileged` | `IntentGuildMembers`, `IntentGuildPresences`, `IntentMessageContent` |
| `gateway.IntentsAll` | everything |

Commonly used intents:

| Intent | You need it for |
| --- | --- |
| `IntentGuilds` | Guild/channel/role/thread events and filling the guild cache. Almost every bot wants this |
| `IntentGuildMembers` *(privileged)* | `GuildMemberJoin`/`Update`/`Leave`, requesting all members |
| `IntentGuildModeration` | Bans, unbans, audit log entries |
| `IntentGuildExpressions` | Emoji, sticker and soundboard updates |
| `IntentGuildVoiceStates` | Voice state events; **required for [voice](/docs/disgo/voice)** |
| `IntentGuildPresences` *(privileged)* | Presence/activity/status updates |
| `IntentGuildMessages` / `IntentDirectMessages` | Message create/update/delete |
| `IntentGuildMessageReactions` / `IntentDirectMessageReactions` | Reactions |
| `IntentGuildMessageTyping` / `IntentDirectMessageTyping` | Typing indicators |
| `IntentMessageContent` *(privileged)* | The `Content`, `Embeds`, `Attachments` and `Components` of messages |
| `IntentGuildScheduledEvents` | Scheduled event updates |
| `IntentAutoModerationConfiguration` / `IntentAutoModerationExecution` | Auto moderation rules and actions |
| `IntentGuildMessagePolls` / `IntentDirectMessagePolls` | Poll votes |

{{< callout type="info" >}}
Interactions (slash commands, buttons, modals) are delivered **regardless of intents**. A bot that only uses [application commands](/docs/disgo/application-commands) can run with `IntentsNone` or just `IntentGuilds`.
{{< /callout >}}

### Privileged intents

`IntentGuildMembers`, `IntentGuildPresences` and `IntentMessageContent` are privileged. You have to switch them on in the [Developer Portal](https://discord.com/developers/applications) under *your app → Bot → Privileged Gateway Intents*. If you request a privileged intent that isn't enabled there, Discord closes the connection with close code `4014` (*Disallowed intents*) and `OpenGateway` fails.

Once your bot is in 100 or more servers, Discord additionally requires you to apply for verification and justify each privileged intent.

Without `IntentMessageContent`, messages still arrive but `Content`, embeds, attachments and components are empty, **except** for DMs, messages that mention your bot, and messages your bot sent itself.

You can check which intents a connection uses at runtime:

```go
if client.Gateway.Intents().Has(gateway.IntentGuildMembers) {
	// ...
}
```

## Presence

The presence is the bot's online status and activity ("Playing …", "Listening to …"). Set the initial presence with `gateway.WithPresenceOpts`; it is sent when the bot identifies:

```go
bot.WithGatewayConfigOpts(
	gateway.WithIntents(gateway.IntentGuilds),
	gateway.WithPresenceOpts(
		gateway.WithListeningActivity("/help"),
		gateway.WithOnlineStatus(discord.OnlineStatusDND),
	),
)
```

Available presence options:

| Option | Shows as |
| --- | --- |
| `WithPlayingActivity(name)` | Playing *name* |
| `WithStreamingActivity(name, url)` | Streaming *name* (Twitch/YouTube URL) |
| `WithListeningActivity(name)` | Listening to *name* |
| `WithWatchingActivity(name)` | Watching *name* |
| `WithCompetingActivity(name)` | Competing in *name* |
| `WithCustomActivity(text)` | A custom status with just *text* |
| `WithOnlineStatus(status)` | `discord.OnlineStatusOnline`, `…Idle`, `…DND`, `…Invisible` |
| `WithAfk(bool)`, `WithSince(*int64)` | AFK flag and since timestamp |

Activity options accept extra `gateway.ActivityOpt`s, for example `gateway.WithActivityState("…")` to set the second line. Bots can only show one activity; each activity option replaces the previous one.

### Updating the presence at runtime

Use `client.SetPresence` after the gateway is open. It starts from the current presence, so options you don't pass keep their value:

```go
err := client.SetPresence(ctx,
	gateway.WithPlayingActivity("with Go"),
	gateway.WithOnlineStatus(discord.OnlineStatusOnline),
)
```

`SetPresence` only works with a single gateway; with a shard manager use `client.SetPresenceForShard(ctx, shardID, ...)` for each shard. Presence updates are rate limited by Discord, so don't update it more often than every few seconds.

## Compression

By default DisGo uses **zstd stream compression** (`gateway.CompressionZstdStream`), which significantly reduces bandwidth. You can change it:

```go
gateway.WithCompression(gateway.CompressionZlibStream)
```

| Value | Meaning |
| --- | --- |
| `gateway.CompressionZstdStream` | zstd over the whole stream (default) |
| `gateway.CompressionZlibStream` | zlib over the whole stream |
| `gateway.CompressionZlibPayload` | zlib per payload |
| `gateway.CompressionNone` | no compression, easiest to debug |

## Ready, guilds and resuming

When the connection is established Discord sends `Ready`, which contains your bot user, the IDs of your guilds (initially unavailable) and the session ID. Then a `GUILD_CREATE` arrives for each guild. DisGo turns these into high-level [events](/docs/disgo/events):

| Event | When |
| --- | --- |
| `events.Ready` | The session is ready. `e.User`, `e.Guilds`, `e.SessionID`, `e.ShardID()` |
| `events.GuildReady` | A guild from the initial `Ready` payload was loaded |
| `events.GuildsReady` | All guilds from `Ready` were loaded |
| `events.GuildJoin` | The bot was added to a new guild |
| `events.GuildAvailable` / `events.GuildUnavailable` | A guild came back from / went into an outage |
| `events.Resumed` | A dropped connection was resumed without losing events |

```go
bot.WithEventListenerFunc(func(e *events.Ready) {
	slog.Info("ready", slog.String("user", e.User.Username), slog.Int("guilds", len(e.Guilds)))
}),
bot.WithEventListenerFunc(func(e *events.Resumed) {
	slog.Info("resumed session")
}),
```

If the connection drops, DisGo reconnects automatically and tries to **resume** the session, so Discord replays the events you missed. If resuming isn't possible it identifies again and you get a fresh `Ready`. Turn this off with `gateway.WithAutoReconnect(false)` and handle closes yourself with `gateway.WithCloseHandler(...)`.

To resume a session across a process restart (for example during a quick redeploy), persist `client.Gateway.SessionID()`, `LastSequenceReceived()` and `ResumeURL()` on shutdown and pass them back with `gateway.WithSessionID`, `gateway.WithSequence` and `gateway.WithResumeURL`. Sessions only stay resumable for a short time.

## Member chunking

Discord does not send the full member list of guilds. To get members over the gateway you request them ("member chunking"). This needs `IntentGuildMembers` (and `IntentGuildPresences` if you want presences).

### Automatically on join

`bot.WithMemberChunkingFilter` decides for which guilds DisGo requests **all** members when they are loaded after `Ready` (right after `events.GuildReady`). Guilds the bot joins later are not chunked automatically. The default is `bot.MemberChunkingFilterNone`.

```go
disgo.New(token,
	bot.WithGatewayConfigOpts(gateway.WithIntents(gateway.IntentGuilds, gateway.IntentGuildMembers)),
	bot.WithCacheConfigOpts(cache.WithCaches(cache.FlagGuilds, cache.FlagMembers)),
	// chunk only one guild; use bot.MemberChunkingFilterAll for every guild
	bot.WithMemberChunkingFilter(bot.MemberChunkingFilterIncludeGuildIDs(guildID)),
)
```

The received members end up in the member cache, so enable `cache.FlagMembers`. Filters can be combined with `.Or(...)`/`.And(...)`. Chunking every member of every guild costs a lot of memory and startup time on big bots; only do it if you need it.

### On demand

`client.MemberChunkingManager` sends a request and waits for all chunks:

```go
members, err := client.MemberChunkingManager.RequestMembersWithQuery(ctx, guildID, "top", 10)
if err != nil {
	return err
}
for _, m := range members {
	fmt.Println(m.User.Username)
}

all, err := client.MemberChunkingManager.RequestAllMembers(ctx, guildID)
```

There are also `RequestMembers(ctx, guildID, userIDs...)`, `RequestMembersWithFilter` and `…Chan` variants that stream members through a channel. For a single member, `client.Rest.GetMember` is usually simpler.

## Other options

| Option | Purpose |
| --- | --- |
| `gateway.WithLargeThreshold(n)` | Member count (50–250, default 50) above which a guild is "large" and Discord stops sending offline members in `GUILD_CREATE` |
| `gateway.WithEnableRawEvents(true)` | Additionally emit `events.Raw` with the raw JSON of every dispatch |
| `gateway.WithURL(url)` | Override the gateway URL (normally fetched from `GET /gateway`) |
| `gateway.WithLogger(...)` | Separate logger for the gateway |
| `gateway.WithDialer(...)` | Custom `*websocket.Dialer`, e.g. for proxies |
| `gateway.WithRateLimiterConfigOpts(...)` | Tune the outgoing command rate limiter |

You can inspect the connection at runtime with `client.Gateway.Latency()` (heartbeat round-trip), `client.Gateway.Status()` and `client.Gateway.ShardID()`.

## See also

- [Events](/docs/disgo/events): handling what the gateway delivers
- [Sharding](/docs/disgo/sharding): running more than one gateway connection
- [Cache](/docs/disgo/cache): what gets stored from gateway events
- [Discord docs: Gateway](https://discord.com/developers/docs/events/gateway) and [intents](https://discord.com/developers/docs/events/gateway#gateway-intents)
- [Go reference: gateway](https://pkg.go.dev/github.com/disgoorg/disgo/gateway)
