---
title: Nodes
weight: 5
description: Connect to multiple Lavalink nodes, pick the best one, resume sessions and use the Lavalink REST API.
---

A **node** is one connection to one Lavalink server. It is a websocket for events plus a REST client for everything else. Small bots need only one node. Bigger bots run several, to spread the load and to keep playing if a server goes down.

## Client options

```go
lavalinkClient := disgolink.New(applicationID,
	disgolink.WithLogger(slog.Default()),                                // *slog.Logger used by the client, nodes and players
	disgolink.WithHTTPClient(&http.Client{Timeout: 15 * time.Second}),  // HTTP client for REST calls (default timeout 10s)
	disgolink.WithListenerFunc(onTrackEnd),                             // see Events
	disgolink.WithPlugins(sponsorblock.New()),                          // see Plugins
)
```

## Adding nodes

```go
node, err := lavalinkClient.AddNode(ctx, disgolink.NodeConfig{
	Name:      "eu-1",
	Address:   "lavalink-eu.example.com:443",
	Password:  "youshallnotpass",
	Secure:    true,
	SessionID: "",
})
```

| Field | Description |
|---|---|
| `Name` | Unique name. Adding a second node with the same name returns `disgolink.ErrNodeAlreadyExists` |
| `Address` | `host:port` without a scheme |
| `Password` | `lavalink.server.password` from the server's `application.yml` |
| `Secure` | Use `https`/`wss` instead of `http`/`ws` (e.g. behind a TLS reverse proxy) |
| `SessionID` | A previous session ID to [resume](#session-resuming). Leave empty for a fresh session |

`AddNode` connects right away and **blocks** until the websocket is open. If the connection fails, it retries with exponential backoff (1s, 2s, 4s, … up to 60s) **until the context is done**. A context without a deadline therefore blocks forever if the server is down. To connect several nodes without one dead node blocking the others, give each its own timeout:

```go
configs := []disgolink.NodeConfig{
	{Name: "eu-1", Address: "lavalink-eu.example.com:443", Password: "youshallnotpass", Secure: true},
	{Name: "us-1", Address: "lavalink-us.example.com:443", Password: "youshallnotpass", Secure: true},
}
for _, cfg := range configs {
	ctx, cancel := context.WithTimeout(ctx, 10*time.Second)
	_, err := lavalinkClient.AddNode(ctx, cfg)
	cancel()
	if errors.Is(err, disgolink.ErrNodeAlreadyExists) {
		continue
	}
	if err != nil {
		slog.Error("failed to add node", slog.String("node", cfg.Name), slog.Any("err", err))
	}
}
```

A node that fails during `AddNode` stays registered in the client (with status `DISCONNECTED`). Call `RemoveNode(name)` before you add it again.

Once connected, a node reconnects by itself (with the same backoff) if the websocket drops. Each node sends `Authorization`, `User-Id` and `Client-Name` (`disgolink/<version>`) headers. `Session-Id` is added when resuming.

## Choosing a node

```go
// connected node with the lowest CPU load, or nil if none is connected
best := lavalinkClient.BestNode()

// node by name (nil if unknown)
eu := lavalinkClient.Node("eu-1")
if eu != nil && eu.Status() == disgolink.StatusConnected {
	player := lavalinkClient.PlayerOnNode(eu, guildID)
	_ = player
}

// iterate all nodes
for node := range lavalinkClient.Nodes() {
	fmt.Println(node.Config.Name, node.Status(), node.Config.SessionID)
}
```

`BestNode` compares `Stats.CPU.SystemLoad / Stats.CPU.Cores` and only considers nodes with status `StatusConnected` (the others are `StatusConnecting` and `StatusDisconnected`). Stats arrive about every 60 seconds, so right after startup all nodes look the same. `Client.Player(guildID)` uses `BestNode` for new players. Use `PlayerOnNode` for your own strategy, for example picking a node by region.

A player stays on its node. Its tracks must be loaded and played on the same node, so load tracks with `player.Node.Rest` when the player already exists.

## Node stats

`node.Stats()` returns the last `lavalink.Stats` the node sent over the websocket:

```go
s := node.Stats()
fmt.Printf("players=%d playing=%d uptime=%s cpu=%.2f mem=%dMB\n",
	s.Players, s.PlayingPlayers, s.Uptime, s.CPU.LavalinkLoad, s.Memory.Used/1024/1024)
if s.FrameStats != nil {
	fmt.Println("frames sent", s.FrameStats.Sent, "nulled", s.FrameStats.Nulled, "deficit", s.FrameStats.Deficit)
}
```

`FrameStats` is `nil` when no player is active. You also get each update as a `*disgolink.StatsEvent` (see [Events](/docs/disgolink/events)), or fetch fresh stats over REST with `node.Rest.Stats(ctx)`.

## REST API

Every node has a `Rest *disgolink.RestClient` field:

| Method | Lavalink endpoint | Returns |
|---|---|---|
| `Version(ctx)` | `GET /version` | Server version string |
| `Info(ctx)` | `GET /v4/info` | `*lavalink.Info`: version, Lavaplayer version, source managers, filters, plugins |
| `Stats(ctx)` | `GET /v4/stats` | `*lavalink.Stats` |
| `LoadTracks(ctx, identifier)` | `GET /v4/loadtracks` | `*lavalink.LoadResult` |
| `LoadTracksHandler(ctx, identifier, handler)` | `GET /v4/loadtracks` | Calls a `TrackLoadingResultHandler` |
| `DecodeTrack(ctx, encoded)` | `GET /v4/decodetrack` | `*lavalink.Track` |
| `DecodeTracks(ctx, encoded)` | `POST /v4/decodetracks` | `[]lavalink.Track` |
| `UpdateSession(ctx, update)` | `PATCH /v4/sessions/{id}` | `*lavalink.Session` |
| `Players(ctx)` / `Player(ctx, guildID)` | `GET /v4/sessions/{id}/players[/{guild}]` | `[]lavalink.Player` / `*lavalink.Player` |
| `UpdatePlayer(ctx, guildID, update)` | `PATCH …/players/{guild}` | Low-level version of `Player.Update` |
| `DestroyPlayer(ctx, guildID)` | `DELETE …/players/{guild}` | Low-level version of `Player.Destroy` |
| `Do(*http.Request)` | any | Sends a raw request with the node's host and password. Used by plugins |

```go
version, err := node.Rest.Version(ctx)

info, err := node.Rest.Info(ctx)
fmt.Println(info.Version.Semver, info.Lavaplayer, info.SourceManagers)
for _, plugin := range info.Plugins {
	fmt.Println(plugin.Name, plugin.Version)
}

result, err := node.Rest.LoadTracks(ctx, "scsearch:lofi")
fmt.Println(result.LoadType) // track, playlist, search, empty or error

track, err := node.Rest.DecodeTrack(ctx, encoded)
tracks, err := node.Rest.DecodeTracks(ctx, []string{encodedA, encodedB})
```

`Info` is a good startup check. For example, you can verify that `info.Plugins` contains the server plugins your bot depends on.

### Errors

When Lavalink answers with an HTTP error, the REST client returns a `lavalink.Error`:

```go
_, err := node.Rest.LoadTracks(ctx, "ytsearch:test")
var llErr lavalink.Error
if errors.As(err, &llErr) {
	fmt.Println(llErr.Status, llErr.Message, llErr.Path)
}
```

A failed track **load** is not an HTTP error. It comes back as a successful result whose `Data` is a `lavalink.Exception`.

## Session resuming

Normally, when your bot's connection to Lavalink drops, Lavalink destroys all players of that session. With **resuming** enabled, Lavalink keeps players playing for `Timeout` seconds and waits for a client to reconnect with the same session ID.

Enable it after the node is connected (for example in your `ReadyEvent` listener or right after `AddNode`):

```go
resuming := true
timeout := 60 // seconds
session, err := node.Rest.UpdateSession(ctx, lavalink.SessionUpdate{
	Resuming: &resuming,
	Timeout:  &timeout,
})
```

DisGoLink stores the current session ID in `node.Config.SessionID` whenever a `ReadyEvent` arrives. Its automatic reconnect sends that ID, so **short network drops resume on their own** once resuming is enabled.

To survive a **bot restart**, save `node.Config.SessionID` (to a file or database) before you exit. Pass it back as `NodeConfig.SessionID` on the next start. DisGoLink doesn't recreate players for you, so rebuild them from the server's state:

```go
node, err := lavalinkClient.AddNode(ctx, disgolink.NodeConfig{
	Name:      "local",
	Address:   "localhost:2333",
	Password:  "youshallnotpass",
	SessionID: storedSessionID,
})
if err != nil {
	return err
}

players, err := node.Rest.Players(ctx)
if err != nil {
	return err
}
for _, p := range players {
	player := lavalinkClient.PlayerOnNode(node, p.GuildID)
	player.Track = p.Track
	player.Paused = p.Paused
	player.Volume = p.Volume
	player.State = p.State
	player.Voice = p.Voice
	player.Filters = p.Filters
}
```

Check `ReadyEvent.Resumed` to see whether the old session was actually resumed. If the timeout has passed, Lavalink starts a new session and the old players are gone. Your Discord gateway session must also stay valid (or be resumed), so that the bot is still in the voice channels.

## Moving players between nodes

```go
err := player.Move(ctx, targetNode)
```

`Move` destroys the player on its current node and recreates it on the target node with the same track, position, volume, pause state, voice state and filters. See the caveat on the [Players page](/docs/disgolink/players#destroying-and-moving-players) before you use it for failover.

## Removing nodes and shutting down

```go
lavalinkClient.RemoveNode("us-1") // close and forget one node
lavalinkClient.Close()            // close all node websockets
```

Closing a node does not destroy its players on the server. Without resuming, Lavalink cleans them up when the websocket closes. With resuming, they keep playing until the timeout runs out.

## See also

- [Events](/docs/disgolink/events)
- [Plugins](/docs/disgolink/plugins): plugins use `Rest.Do` for their own endpoints
- [Lavalink REST reference](https://lavalink.dev/api/rest.html)
- [pkg.go.dev: disgolink.Node](https://pkg.go.dev/github.com/disgoorg/disgolink/v4/disgolink#Node)
