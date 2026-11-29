---
title: Plugins
weight: 7
description: Extend DisGoLink for Lavalink server plugins, use the official Go plugins or write your own.
---

Lavalink v4 can be extended with **server plugins** (Java). They add audio sources, REST endpoints, websocket events and filters. A server plugin usually works without any client changes: new sources just work with `LoadTracks`. To use its custom endpoints and events from Go, you need a matching **DisGoLink plugin**, which decodes them into typed Go values.

## Official plugins

| Go module | Server plugin | What you get |
|---|---|---|
| [LavaSrc](/docs/disgolink/plugins/lavasrc) `github.com/disgoorg/lavasrc-plugin` | [topi314/LavaSrc](https://github.com/topi314/LavaSrc) | Spotify, Apple Music, Deezer, Yandex and more. Typed album/artist info |
| [LavaSearch](/docs/disgolink/plugins/lavasearch) `github.com/disgoorg/lavasearch-plugin` | [topi314/LavaSearch](https://github.com/topi314/LavaSearch) | Search for tracks, albums, artists, playlists and text suggestions in one request |
| [LavaLyrics](/docs/disgolink/plugins/lavalyrics) `github.com/disgoorg/lavalyrics-plugin` | [topi314/LavaLyrics](https://github.com/topi314/LavaLyrics) | Synced and plain lyrics for tracks |
| [LavaQueue](/docs/disgolink/plugins/lavaqueue) `github.com/disgoorg/lavaqueue-plugin` | [topi314/LavaQueue](https://github.com/topi314/LavaQueue) | A server-side queue with repeat modes and history |
| [SponsorBlock](/docs/disgolink/plugins/sponsorblock) `github.com/disgoorg/sponsorblock-plugin` | [topi314/Sponsorblock-Plugin](https://github.com/topi314/Sponsorblock-Plugin) | Skips YouTube sponsor segments, with chapter events |

Every server plugin must be installed in Lavalink's `application.yml` under `lavalink.plugins`. Lavalink downloads it on startup:

```yaml {filename="application.yml"}
lavalink:
  plugins:
    - dependency: "com.github.topi314.lavasrc:lavasrc-plugin:x.y.z"
      repository: "https://maven.lavalink.dev/releases"
      snapshot: false
```

Replace `x.y.z` with the plugin's latest release. Each plugin page shows its coordinates. You can check which plugins a node loaded with `node.Rest.Info(ctx)` (`info.Plugins`).

Not every Go module is a `disgolink.Plugin`. LavaSrc, LavaSearch and LavaLyrics only provide types and REST helpers, so there is nothing to register. LavaQueue and SponsorBlock emit events and must be registered:

```go
lavalinkClient := disgolink.New(applicationID,
	disgolink.WithPlugins(lavaqueue.New(), sponsorblock.New()),
)
// or later
lavalinkClient.AddPlugins(myPlugin)
```

## The plugin interfaces

All interfaces live in the [`disgolink`](https://pkg.go.dev/github.com/disgoorg/disgolink/v4/disgolink) package. A plugin must implement `Plugin`. The others are optional, and DisGoLink detects them with type assertions.

```go
type Plugin interface {
	Name() string
	Version() string
}

// receives every websocket message with a matching op (e.g. "stats", "event", or a custom op)
type OpPlugin interface {
	Op() lavalink.Op
	OnOpInvocation(node *Node, data json.RawMessage)
}

// receives player events with a matching "type" that DisGoLink doesn't know itself
type EventPlugin interface {
	Event() lavalink.EventType
	OnEventInvocation(player *Player, data json.RawMessage)
}

// implement these to handle several ops/events with one plugin
type OpPlugins interface{ OpPlugins() []OpPlugin }
type EventPlugins interface{ EventPlugins() []EventPlugin }

// lifecycle hooks
type PluginEventHandler interface {
	OnNodeOpen(node *Node)       // after a node sent its ready message
	OnNodeClose(node *Node)      // when a node is closed
	OnNewPlayer(player *Player)  // when a player is created
	OnDestroyPlayer(player *Player)
}
```

Some details from the source:

- `OpPlugin`s receive the **raw** message for every op, including the built-in ones, **before** DisGoLink processes it.
- `EventPlugin`s are only called for event types DisGoLink doesn't know (an `UnknownEvent`). This only happens when the guild has a player in the client. DisGoLink still emits `*disgolink.UnknownPlayerEvent` for these events as well.
- `json` is `github.com/disgoorg/json/v2`. Its `RawMessage` is the same type as `encoding/json`'s.

## Writing your own plugin

Say a hypothetical server plugin sends `{"op":"event","type":"VolumeWarningEvent","guildId":"…","volume":180}` and offers `PUT /v4/sessions/{sessionId}/players/{guildId}/volume-limit`. A DisGoLink plugin for it decodes the event, emits it to your listeners, and wraps the endpoint:

```go {filename="volumewarning.go"}
package volumewarning

import (
	"context"
	"fmt"
	"log/slog"
	"net/http"

	"github.com/disgoorg/json/v2"
	"github.com/disgoorg/snowflake/v2"

	"github.com/disgoorg/disgolink/v4/disgolink"
	"github.com/disgoorg/disgolink/v4/lavalink"
)

// EventTypeVolumeWarning is the "type" field of the plugin's websocket event.
const EventTypeVolumeWarning lavalink.EventType = "VolumeWarningEvent"

// VolumeWarningEvent is emitted to your disgolink listeners.
type VolumeWarningEvent struct {
	GuildID snowflake.ID      `json:"guildId"`
	Volume  int               `json:"volume"`
	Player  *disgolink.Player `json:"-"`
}

// Client and Node implement disgolink.Event so the event can be emitted with Client.EmitEvent.
func (e *VolumeWarningEvent) Client() *disgolink.Client { return e.Player.Client }
func (e *VolumeWarningEvent) Node() *disgolink.Node     { return e.Player.Node }

var (
	_ disgolink.Plugin             = (*Plugin)(nil)
	_ disgolink.EventPlugin        = (*Plugin)(nil)
	_ disgolink.PluginEventHandler = (*Plugin)(nil)
)

func New(logger *slog.Logger) *Plugin {
	return &Plugin{logger: logger}
}

type Plugin struct {
	logger *slog.Logger
}

func (p *Plugin) Name() string    { return "volume-warning" }
func (p *Plugin) Version() string { return "1.0.0" }

// Event tells disgolink which unknown player event this plugin handles.
func (p *Plugin) Event() lavalink.EventType { return EventTypeVolumeWarning }

// OnEventInvocation receives the raw JSON of the websocket message.
func (p *Plugin) OnEventInvocation(player *disgolink.Player, data json.RawMessage) {
	var e VolumeWarningEvent
	if err := json.Unmarshal(data, &e); err != nil {
		p.logger.Error("failed to unmarshal VolumeWarningEvent", slog.Any("err", err))
		return
	}
	e.Player = player
	player.Client.EmitEvent(&e)
}

// PluginEventHandler hooks: node and player lifecycle.
func (p *Plugin) OnNodeOpen(node *disgolink.Node) {
	p.logger.Info("node ready", slog.String("node", node.Config.Name))
}
func (p *Plugin) OnNodeClose(node *disgolink.Node)         {}
func (p *Plugin) OnNewPlayer(player *disgolink.Player)     {}
func (p *Plugin) OnDestroyPlayer(player *disgolink.Player) {}

// SetLimit calls a custom REST route of the server plugin.
// RestClient.Do fills in the node's host, scheme and Authorization header.
func SetLimit(ctx context.Context, node *disgolink.Node, guildID snowflake.ID, limit int) error {
	rq, err := http.NewRequestWithContext(ctx, http.MethodPut,
		fmt.Sprintf("/v4/sessions/%s/players/%s/volume-limit?limit=%d", node.Config.SessionID, guildID, limit), nil)
	if err != nil {
		return err
	}
	rs, err := node.Rest.Do(rq)
	if err != nil {
		return err
	}
	defer rs.Body.Close()

	if rs.StatusCode >= 400 {
		var llErr lavalink.Error
		if err = json.NewDecoder(rs.Body).Decode(&llErr); err != nil {
			return err
		}
		return llErr
	}
	return nil
}
```

Register it and listen to its event like any other:

```go
lavalinkClient := disgolink.New(applicationID,
	disgolink.WithPlugins(volumewarning.New(slog.Default())),
	disgolink.WithListenerFunc(func(e *volumewarning.VolumeWarningEvent) {
		slog.Warn("volume too high", slog.String("guild_id", e.GuildID.String()), slog.Int("volume", e.Volume))
	}),
)
```

Tips:

- `RestClient.Do` only takes a **path**. It sets the scheme, host and `Authorization` header from the node config. It doesn't check status codes, so decode `lavalink.Error` yourself (as above).
- Your event type must implement `disgolink.Event` (`Client()` and `Node()`). Whether you emit a pointer or a value decides the parameter type of your users' listener functions. `*MyEvent` and `MyEvent` don't match each other. Pointers are the convention, but LavaQueue emits values.
- An `OpPlugin` is the right tool for a server plugin that adds a whole new websocket op instead of an event:

```go
type statsLogger struct{}

func (statsLogger) Name() string    { return "stats-logger" }
func (statsLogger) Version() string { return "1.0.0" }
func (statsLogger) Op() lavalink.Op { return lavalink.OpStats }
func (statsLogger) OnOpInvocation(node *disgolink.Node, data json.RawMessage) {
	slog.Debug("raw stats", slog.String("node", node.Config.Name), slog.String("data", string(data)))
}
```

{{< cards >}}
  {{< card link="lavasrc" title="LavaSrc" subtitle="Spotify, Apple Music, Deezer and more." icon="music-note" >}}
  {{< card link="lavasearch" title="LavaSearch" subtitle="Search albums, artists, playlists and tracks at once." icon="search" >}}
  {{< card link="lavalyrics" title="LavaLyrics" subtitle="Synced lyrics for the current track." icon="document-text" >}}
  {{< card link="lavaqueue" title="LavaQueue" subtitle="A queue managed by Lavalink." icon="collection" >}}
  {{< card link="sponsorblock" title="SponsorBlock" subtitle="Skip sponsor segments in YouTube videos." icon="fast-forward" >}}
{{< /cards >}}

## See also

- [Lavalink plugin list](https://lavalink.dev/plugins.html)
- [Events](/docs/disgolink/events)
