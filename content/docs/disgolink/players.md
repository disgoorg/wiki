---
title: Players
weight: 2
description: Control playback with the Player API, read track info and position, and attach your own data to tracks.
---

Each guild has one `*disgolink.Player`. It lives on one Lavalink node and holds the current track, volume, pause state, filters and voice state. You change it with `player.Update(ctx, opts...)`, which sends a single PATCH request to Lavalink.

## Getting a player

```go
// existing player, or a new one on the best (least loaded) node
player := lavalinkClient.Player(guildID)

// existing player, or a new one on a specific node
player = lavalinkClient.PlayerOnNode(node, guildID)

// existing player or nil, never creates one
if player := lavalinkClient.ExistingPlayer(guildID); player == nil {
	// not playing in this guild
}

// all players
for player := range lavalinkClient.Players() {
	fmt.Println(player.GuildID, player.Node.Config.Name)
}
```

{{< callout type="warning" >}}
`Player` and `PlayerOnNode` **create** a player if none exists. In commands like `/pause` or `/skip`, use `ExistingPlayer` so you don't create empty players. Also note that `Player` uses `BestNode()`, which returns `nil` when no node is connected. `Update` then fails with `disgolink.ErrPlayerNoNode`.
{{< /callout >}}

## Updating a player

`Update` takes any number of options from the `disgolink` package and sends them in one request. After a successful call, `player.Volume`, `player.Paused`, `player.Filters` and `player.Voice` reflect Lavalink's response.

| Option | Effect |
|---|---|
| `WithTrack(track)` | Play a `lavalink.Track` (sends its encoded string **and** its `UserData`) |
| `WithEncodedTrack(encoded)` | Play a track from its base64 `Encoded` string |
| `WithTrackIdentifier(id)` | Let Lavalink resolve a URL or search query and play the result |
| `WithTrackUserData(v)` | Set custom user data for the track |
| `WithNullTrack()` | Stop the current track |
| `WithNoReplace(true)` | Don't replace the current track if one is already playing |
| `WithPosition(d)` | Seek to a position (`lavalink.Duration` in milliseconds) |
| `WithEndTime(d)` | Stop the track at this position |
| `WithPaused(bool)` | Pause or resume |
| `WithVolume(int)` | Player volume in percent, `0`–`1000` (default `100`) |
| `WithFilters(filters)` | Replace all [filters](/docs/disgolink/filters) |
| `WithVoice(voiceState)` | Set voice info manually (normally handled by `OnVoiceStateUpdate`/`OnVoiceServerUpdate`) |

```go
// play (replaces the current track)
err := player.Update(ctx, disgolink.WithTrack(track))

// only start if nothing is playing
err = player.Update(ctx, disgolink.WithTrack(track), disgolink.WithNoReplace(true))

// pause / resume
err = player.Update(ctx, disgolink.WithPaused(true))

// seek to 1:30
err = player.Update(ctx, disgolink.WithPosition(90*lavalink.Second))

// half volume
err = player.Update(ctx, disgolink.WithVolume(50))

// stop
err = player.Update(ctx, disgolink.WithNullTrack())

// combine options: play only the first 30 seconds
err = player.Update(ctx,
	disgolink.WithTrack(track),
	disgolink.WithPosition(0),
	disgolink.WithEndTime(30*lavalink.Second),
)
```

`lavalink.Duration` is an `int64` number of milliseconds. It has the constants `lavalink.Millisecond`, `Second`, `Minute`, `Hour` and `Day`, and helpers like `Minutes()`, `SecondsPart()` and `String()` (e.g. `3m33s`).

{{< callout type="info" >}}
Replacing a track (with `WithTrack` while something plays) or stopping it fires a `TrackEndEvent` with reason `replaced` or `stopped`. If you auto-advance a queue on track end, check `event.Reason.MayStartNext()` so a skip doesn't advance twice. See [Events](/docs/disgolink/events#auto-playing-the-next-track).
{{< /callout >}}

## Player state

| Field / method | Description |
|---|---|
| `GuildID` | The guild this player belongs to |
| `Node` | The `*disgolink.Node` the player lives on |
| `Track` | The current `*lavalink.Track`, `nil` when idle. Set on `TrackStartEvent`, cleared on `TrackEndEvent` |
| `Paused`, `Volume` | Updated after each successful `Update` |
| `Filters` | The active `lavalink.Filters` |
| `Voice` | The `lavalink.VoiceState` (token, endpoint, session ID, channel ID) |
| `State` | Last `lavalink.PlayerState` from Lavalink: `Time`, `Position`, `Connected`, `Ping` |
| `Position()` | Estimated current position. It takes `State.Position` and adds the time since the last player update (unless paused), capped at the track length |

Lavalink sends a player update about every 5 seconds (configurable on the server). `Position()` fills the gap in between, so it is the right choice for "now playing" displays:

```go
func nowPlaying(player *disgolink.Player) string {
	track := player.Track
	if track == nil {
		return "Nothing is playing"
	}
	uri := ""
	if track.Info.URI != nil {
		uri = *track.Info.URI
	}
	return fmt.Sprintf("%s - %s (%s / %s) %s",
		track.Info.Author, track.Info.Title,
		player.Position(), track.Info.Length, uri,
	)
}
```

## Tracks

A `lavalink.Track` has four fields:

| Field | Description |
|---|---|
| `Encoded` | Base64 string that fully identifies the track. Send it back to Lavalink to play it |
| `Info` | `lavalink.TrackInfo`: `Identifier`, `Title`, `Author`, `Length`, `IsStream`, `URI`, `SourceName`, `Position`, `ArtworkURL`, `ISRC` |
| `PluginInfo` | Extra data from server plugins, e.g. [LavaSrc](/docs/disgolink/plugins/lavasrc) album info |
| `UserData` | Your own JSON data, sent back to you in events |

`URI`, `ArtworkURL` and `ISRC` are pointers and may be `nil`. Check them before you dereference them.

### Storing and replaying encoded tracks

`Encoded` is all you need to play a track again later. You can store it in a database, then play it with `WithEncodedTrack` or decode it back into a full `Track` with `node.Rest.DecodeTrack`. `lavalink.Track` also implements `sql.Scanner` and `driver.Valuer` (as JSON), so you can store whole tracks in a database column.

```go
err := player.Update(ctx, disgolink.WithEncodedTrack(encoded))

// or let Lavalink resolve a link or search and play the first result
err = player.Update(ctx, disgolink.WithTrackIdentifier("https://www.youtube.com/watch?v=dQw4w9WgXcQ"))
```

### User data

You can attach any JSON-serializable value to a track, for example who requested it. Lavalink stores it with the track and sends it back in every track event. That way you don't need a separate map from tracks to requesters.

```go
type TrackMeta struct {
	RequesterID snowflake.ID `json:"requester_id"`
	ChannelID   snowflake.ID `json:"channel_id"`
}

// attach
track, err := track.WithUserData(TrackMeta{RequesterID: userID, ChannelID: channelID})
if err != nil {
	return err
}
err = player.Update(ctx, disgolink.WithTrack(track)) // WithTrack also sends UserData

// read it back in an event
func onTrackStart(event *disgolink.PlayerTrackStartEvent) {
	var meta TrackMeta
	if err := event.Track.UserData.Unmarshal(&meta); err != nil {
		return
	}
	fmt.Printf("%s requested %s\n", meta.RequesterID, event.Track.Info.Title)
}
```

`Track.WithUserData` returns a **copy** of the track, so remember to use the return value.

## Destroying and moving players

```go
// destroy the player on Lavalink and remove it from the client
err := player.Destroy(ctx)

// move the player to another node (keeps track, position, volume, filters)
err = player.Move(ctx, otherNode)
```

Usually you don't call `Destroy` yourself: leave the voice channel instead (`UpdateVoiceState` with a `nil` channel). The voice state update you forward then destroys the player. Destroying a player does **not** disconnect your bot from Discord's voice channel.

{{< callout type="warning" >}}
`Move` first destroys the player on the old node, so the old node must still be reachable. In the current v4 code, `Destroy` also removes the player from the client's player map. After a `Move`, `ExistingPlayer` returns `nil` and events for that guild are dropped until a player is created again. Check this before you build failover on `Move`.
{{< /callout >}}

## Reading players from Lavalink

The REST client can also fetch the server's view of players for the node's session:

```go
players, err := node.Rest.Players(ctx)     // []lavalink.Player
p, err := node.Rest.Player(ctx, guildID)   // *lavalink.Player
```

This is useful after [resuming a session](/docs/disgolink/nodes#session-resuming).

## See also

- [Filters](/docs/disgolink/filters)
- [Events](/docs/disgolink/events)
- [pkg.go.dev: disgolink.Player](https://pkg.go.dev/github.com/disgoorg/disgolink/v4/disgolink#Player)
