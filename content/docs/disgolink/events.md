---
title: Events
weight: 4
description: Listen to Lavalink events such as track start/end, exceptions, stats and node readiness, and build an auto-advancing queue.
---

Lavalink pushes events to DisGoLink over each node's websocket. DisGoLink wraps every message in an event type and passes it to your listeners. Player events include the `*disgolink.Player` they belong to, so you can react right away, for example by starting the next song.

## Registering listeners

The easiest way is `disgolink.WithListenerFunc` when you create the client. Its type parameter is inferred from your function, so each function only gets the event type it accepts:

```go
lavalinkClient := disgolink.New(applicationID,
	disgolink.WithListenerFunc(onReady),
	disgolink.WithListenerFunc(onStats),
	disgolink.WithListenerFunc(onPlayerUpdate),
	disgolink.WithListenerFunc(onTrackStart),
	disgolink.WithListenerFunc(onTrackEnd),
	disgolink.WithListenerFunc(onTrackException),
	disgolink.WithListenerFunc(onTrackStuck),
	disgolink.WithListenerFunc(onWebSocketClosed),
	disgolink.WithListenerFunc(onUnknownPlayerEvent),
	disgolink.WithListenerFunc(onUnknownEvent),
)
```

You can also add and remove listeners later. Any type with an `OnEvent(disgolink.Event)` method is a listener, and `disgolink.NewListenerFunc` wraps a typed function:

```go
type allEvents struct{}

func (allEvents) OnEvent(event disgolink.Event) {
	switch e := event.(type) {
	case *disgolink.PlayerTrackStartEvent:
		slog.Info("start", slog.String("title", e.Track.Info.Title))
	case *disgolink.PlayerTrackEndEvent:
		slog.Info("end", slog.String("title", e.Track.Info.Title))
	}
}

l := disgolink.NewListenerFunc(onTrackStart)
lavalinkClient.AddListeners(l, allEvents{})
lavalinkClient.RemoveListeners(l)
```

{{< callout type="warning" >}}
Listeners run **synchronously** in the node's websocket read loop, and under a client-wide lock. A slow listener (for example one that sends a Discord message) delays all following Lavalink messages for that node, and holds up event delivery for every other node too. Don't call `AddListeners` or `RemoveListeners` from inside a listener, because that deadlocks. Move slow work into a goroutine. DisGoLink recovers panics in listeners and logs them.
{{< /callout >}}

Every event implements `disgolink.Event`, which has `Client()` and `Node()` methods. The built-in events are pointers (`*disgolink.PlayerTrackStartEvent`), so use pointer types in your functions or they will never be called.

## Event reference

| Event | When | Useful fields |
|---|---|---|
| `*disgolink.ReadyEvent` | Node websocket session opened or resumed | `SessionID`, `Resumed` |
| `*disgolink.StatsEvent` | About every 60 s per node | `Players`, `PlayingPlayers`, `Uptime`, `Memory`, `CPU`, `FrameStats` |
| `*disgolink.PlayerUpdateEvent` | About every 5 s per player (server setting `playerUpdateInterval`) | `GuildID`, `State` (`Time`, `Position`, `Connected`, `Ping`), `Player` |
| `*disgolink.PlayerTrackStartEvent` | A track started playing | `Track`, `GuildID`, `Player` |
| `*disgolink.PlayerTrackEndEvent` | A track ended | `Track`, `Reason`, `GuildID`, `Player` |
| `*disgolink.PlayerTrackExceptionEvent` | A track threw an error while playing | `Track`, `Exception` (`Message`, `Severity`, `Cause`), `Player` |
| `*disgolink.PlayerTrackStuckEvent` | No audio frames for longer than the threshold | `Track`, `Threshold`, `Player` |
| `*disgolink.PlayerWebSocketClosedEvent` | Discord closed Lavalink's voice websocket | `Code`, `Reason`, `ByRemote`, `Player` |
| `*disgolink.UnknownPlayerEvent` | A player event DisGoLink doesn't know (usually from a server plugin) | `Type()`, `Data` (raw JSON), `Player` |
| `*disgolink.UnknownEvent` | A websocket op DisGoLink doesn't know | `Op()`, `Data` (raw JSON) |

Player events are only emitted for guilds that have a player in the client (`ExistingPlayer` is not `nil`). Events for unknown guilds are ignored.

```go
func onReady(event *disgolink.ReadyEvent) {
	slog.Info("node ready",
		slog.String("node", event.Node().Config.Name),
		slog.String("session_id", event.SessionID),
		slog.Bool("resumed", event.Resumed),
	)
}

func onTrackException(event *disgolink.PlayerTrackExceptionEvent) {
	slog.Error("track exception",
		slog.String("title", event.Track.Info.Title),
		slog.String("message", event.Exception.Message),
		slog.String("severity", string(event.Exception.Severity)),
	)
}

func onWebSocketClosed(event *disgolink.PlayerWebSocketClosedEvent) {
	slog.Warn("voice websocket closed",
		slog.Int("code", event.Code),
		slog.String("reason", event.Reason),
		slog.Bool("by_remote", event.ByRemote),
	)
}
```

`WebSocketClosedEvent` is about the **voice** connection between Lavalink and Discord, not the connection between DisGoLink and Lavalink. Code `4014` means the bot was disconnected or moved by someone, and `4006` means the voice session is no longer valid. DisGoLink resets `player.Voice` when it receives this event.

## Track end reasons

`PlayerTrackEndEvent.Reason` is a `lavalink.TrackEndReason`:

| Reason | Meaning | `MayStartNext()` |
|---|---|---|
| `finished` | The track played to the end | `true` |
| `loadFailed` | The track failed to start | `true` |
| `stopped` | The player was stopped (`WithNullTrack`) | `false` |
| `replaced` | A new track was started while this one was playing | `false` |
| `cleanup` | The player was destroyed or cleaned up | `false` |

`MayStartNext()` tells you whether the track ended "by itself". If it returns `false`, your own code caused the end, and the code that called `Update` already decided what plays next.

## Auto-playing the next track

A queue with repeat modes, advanced from `TrackEndEvent`:

```go
type QueueMode int

const (
	QueueModeNormal QueueMode = iota
	QueueModeRepeatTrack
	QueueModeRepeatQueue
)

type Queue struct {
	Mode   QueueMode
	Tracks []lavalink.Track
}

type Queues struct {
	mu     sync.Mutex
	queues map[snowflake.ID]*Queue
}

// Next returns the track to play after finished ended.
func (q *Queues) Next(guildID snowflake.ID, finished lavalink.Track) (lavalink.Track, bool) {
	q.mu.Lock()
	defer q.mu.Unlock()

	queue, ok := q.queues[guildID]
	if !ok {
		return lavalink.Track{}, false
	}
	switch queue.Mode {
	case QueueModeRepeatTrack:
		return finished, true
	case QueueModeRepeatQueue:
		queue.Tracks = append(queue.Tracks, finished)
	}
	if len(queue.Tracks) == 0 {
		return lavalink.Track{}, false
	}
	next := queue.Tracks[0]
	queue.Tracks = queue.Tracks[1:]
	return next, true
}

func (b *Bot) onTrackEnd(event *disgolink.PlayerTrackEndEvent) {
	// finished or loadFailed -> start the next track
	// stopped, replaced or cleanup -> someone else is in control, do nothing
	if !event.Reason.MayStartNext() {
		return
	}

	next, ok := b.Queues.Next(event.GuildID, event.Track)
	if !ok {
		return
	}

	if err := event.Player.Update(context.Background(), disgolink.WithTrack(next)); err != nil {
		slog.Error("failed to play next track", slog.Any("err", err))
	}
}
```

The `Track` in the end event is the full track, including its `UserData`, so "repeat track" can play it again directly.

You can handle stuck tracks the same way, by skipping them:

```go
func (b *Bot) onTrackStuck(event *disgolink.PlayerTrackStuckEvent) {
	next, ok := b.Queues.Next(event.GuildID, event.Track)
	if !ok {
		_ = event.Player.Update(context.Background(), disgolink.WithNullTrack())
		return
	}
	_ = event.Player.Update(context.Background(), disgolink.WithTrack(next))
}
```

{{< callout type="info" >}}
If you'd rather not maintain a queue in your bot, the [LavaQueue plugin](/docs/disgolink/plugins/lavaqueue) keeps the queue on the Lavalink server and advances it there.
{{< /callout >}}

## Plugin events

Server plugins send extra event types. Without a matching DisGoLink plugin, they arrive as `*disgolink.UnknownPlayerEvent` with the raw JSON in `Data`. With a plugin registered via `disgolink.WithPlugins`, the plugin decodes them into typed events, for example `*sponsorblock.SegmentSkippedEvent`, which you listen to in the same way. See [Plugins](/docs/disgolink/plugins).

## See also

- [Players](/docs/disgolink/players)
- [Nodes](/docs/disgolink/nodes): `ReadyEvent` and session resuming
- [Lavalink websocket reference](https://lavalink.dev/api/websocket.html)
