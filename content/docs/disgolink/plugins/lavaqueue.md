---
title: LavaQueue
weight: 4
description: Let the Lavalink server manage your queue with the LavaQueue plugin, including repeat modes and history.
---

[LavaQueue](https://github.com/topi314/LavaQueue) is a Lavalink server plugin that adds a queue to every player. Lavalink then advances to the next track by itself, supports repeat modes, and keeps a history. Your bot doesn't need a `TrackEndEvent` handler or its own queue storage, and because the queue lives on the server next to the player, it is still there after a [resumed session](/docs/disgolink/nodes#session-resuming).

The Go module [`github.com/disgoorg/lavaqueue-plugin`](https://github.com/disgoorg/lavaqueue-plugin) wraps the plugin's REST endpoints and its `QueueEndEvent`.

## Install the server plugin

```yaml {filename="application.yml"}
lavalink:
  plugins:
    - dependency: "com.github.topi314.lavaqueue:lavaqueue-plugin:x.y.z"
      repository: "https://maven.lavalink.dev/releases"
      snapshot: false
```

The LavaQueue README has no documentation yet. The group `com.github.topi314.lavaqueue` comes from its build file. Check the [tags](https://github.com/topi314/LavaQueue/tags) for the current version and confirm the artifact name there.

## Install the Go module

```sh
go get github.com/disgoorg/lavaqueue-plugin
```

The package name is `lavaqueue`.

## Register the plugin

`lavaqueue.New()` (or `lavaqueue.NewWithLogger(logger)`) returns a `disgolink.Plugin` that decodes `QueueEndEvent`:

```go
lavalinkClient := disgolink.New(applicationID,
	disgolink.WithPlugins(lavaqueue.New()),
	disgolink.WithListenerFunc(onQueueEnd),
)

// QueueEndEvent is emitted as a value, not a pointer
func onQueueEnd(event lavaqueue.QueueEndEvent) {
	slog.Info("queue finished", slog.String("guild_id", event.GuildID().String()))
}
```

{{< callout type="warning" >}}
Unlike most DisGoLink events, `QueueEndEvent` is emitted as a **value**. A listener `func(e *lavaqueue.QueueEndEvent)` would never be called. Also note that `GuildID` is a **method** here, not a field.
{{< /callout >}}

## Adding tracks

Load tracks as usual, then hand them to the queue. If the player is idle, LavaQueue starts the first track immediately and returns it. Otherwise it returns `nil` and the tracks are appended.

```go
func enqueue(ctx context.Context, client *disgolink.Client, guildID snowflake.ID, tracks []lavalink.Track) error {
	player := client.Player(guildID)

	queueTracks := make([]lavaqueue.QueueTrack, len(tracks))
	for i, track := range tracks {
		queueTracks[i] = lavaqueue.QueueTrack{
			Encoded:  track.Encoded,
			UserData: track.UserData,
		}
	}

	started, err := lavaqueue.AddQueueTracks(ctx, player.Node, guildID, queueTracks)
	if err != nil {
		return err
	}
	if started != nil {
		fmt.Println("now playing", started.Info.Title)
	} else {
		fmt.Println("added to queue")
	}
	return nil
}
```

Join the voice channel with `UpdateVoiceState` first, just like in [Getting Started](/docs/disgolink/getting-started). The plugin's [example bot](https://github.com/disgoorg/lavaqueue-plugin/tree/master/_example) shows a complete `/play`, `/next` and `/clear` implementation.

## Queue functions

All functions take the player's `*disgolink.Node` and the guild ID:

| Function | Endpoint | Description |
|---|---|---|
| `GetQueue(ctx, node, guildID)` | `GET …/players/{guild}/queue` | `*Queue` with `Type` and `Tracks` |
| `UpdateQueue(ctx, node, guildID, QueueUpdate)` | `PATCH …/queue` | Change the repeat mode and/or replace all tracks |
| `AddQueueTracks(ctx, node, guildID, tracks)` | `POST …/queue/tracks` | Append tracks, returns the started track or `nil` |
| `RemoveQueueTrack(ctx, node, guildID, index)` | `DELETE …/queue/tracks/{index}` | Remove one track by index |
| `QueueNextTrack(ctx, node, guildID, count)` | `POST …/queue/next?count=` | Skip `count` tracks and play the next one |
| `QueuePreviousTrack(ctx, node, guildID, count)` | `POST …/queue/previous?count=` | Go back `count` tracks in the history |
| `ShuffleQueue(ctx, node, guildID)` | `POST …/queue/shuffle` | Shuffle |
| `ClearQueue(ctx, node, guildID)` | `DELETE …/queue` | Remove all queued tracks |
| `GetHistory(ctx, node, guildID)` | `GET …/players/{guild}/history` | Previously played tracks |
| `ClearHistory(ctx, node, guildID)` | `DELETE …/history` | Clear the history |

```go
queue, err := lavaqueue.GetQueue(ctx, node, guildID)
fmt.Println(queue.Type, len(queue.Tracks))

// skip one track
next, err := lavaqueue.QueueNextTrack(ctx, node, guildID, 1)

// repeat the whole queue
mode := lavaqueue.QueueTypeRepeatQueue
_, err = lavaqueue.UpdateQueue(ctx, node, guildID, lavaqueue.QueueUpdate{Type: &mode})

// replace all queued tracks
newTracks := []lavaqueue.QueueTrack{}
_, err = lavaqueue.UpdateQueue(ctx, node, guildID, lavaqueue.QueueUpdate{Tracks: &newTracks})

err = lavaqueue.ShuffleQueue(ctx, node, guildID)
err = lavaqueue.ClearQueue(ctx, node, guildID)

history, err := lavaqueue.GetHistory(ctx, node, guildID)
```

Queue types are `lavaqueue.QueueTypeNormal`, `QueueTypeRepeatTrack` and `QueueTypeRepeatQueue`.

Errors from Lavalink come back as `lavalink.Error`, for example when the player doesn't exist yet.

## See also

- [Events](/docs/disgolink/events#auto-playing-the-next-track) for doing the same thing client-side
- [lavaqueue-plugin on pkg.go.dev](https://pkg.go.dev/github.com/disgoorg/lavaqueue-plugin)
- [Plugins overview](/docs/disgolink/plugins)
