---
title: Getting Started
weight: 1
description: Build a complete music bot with DisGo and DisGoLink, with a queue, slash commands and auto-play.
---

This page builds a small but complete music bot with DisGo and DisGoLink. It has `/play`, `/pause`, `/skip`, `/stop` and `/disconnect`, plus an in-memory queue that plays the next song automatically. You can find the full file at the [end of the page](#full-code).

It moves faster than the [Music Bot guide](/guide/music-bot/lavalink-setup), which builds a similar bot step by step over three chapters and explains each part along the way.

Before you start, you need:

- a Lavalink v4 server running on `localhost:2333` (see [Running a Lavalink server](/docs/disgolink#running-a-lavalink-server)),
- a bot token (see [Adding your bot](/guide/getting-started/adding-bot)),
- a basic DisGo bot with slash commands. If you don't have one yet, start with [DisGo Getting Started](/docs/disgo/getting-started) or the [Guide](/guide/introduction).

{{% steps %}}

### Create the project

```sh
mkdir music-bot && cd music-bot
go mod init music-bot
go get github.com/disgoorg/disgo github.com/disgoorg/disgolink/v4
```

### Create the DisGo client

DisGoLink needs your bot's voice state updates, so enable the `GuildVoiceStates` intent. The voice state cache lets us look up which channel the user is in. We also register the two voice event listeners, which we write in the next step.

```go
client, err := disgo.New(os.Getenv("DISCORD_TOKEN"),
	bot.WithGatewayConfigOpts(
		gateway.WithIntents(gateway.IntentGuilds, gateway.IntentGuildVoiceStates),
	),
	bot.WithCacheConfigOpts(
		cache.WithCaches(cache.FlagVoiceStates),
	),
	bot.WithEventListeners(r), // the handler.Mux with our slash commands
	bot.WithEventListenerFunc(b.onVoiceStateUpdate),
	bot.WithEventListenerFunc(b.onVoiceServerUpdate),
)
```

### Create the DisGoLink client

`disgolink.New` takes your bot's **user ID**. For bots this is the same as the application ID, which DisGo reads from the token, so `client.ApplicationID` works before the gateway is open. Register event listeners here too. We use `onTrackEnd` to play the next song in the queue.

```go
b.Lavalink = disgolink.New(client.ApplicationID,
	disgolink.WithListenerFunc(b.onTrackEnd),
)
```

### Forward voice events

Lavalink needs your bot's voice session ID, plus the voice server token and endpoint. Discord sends these to your bot, so you pass them on to DisGoLink. Only forward **your bot's own** voice state updates. Other users' voice states would mess up the player.

```go
func (b *Bot) onVoiceStateUpdate(event *events.GuildVoiceStateUpdate) {
	if event.VoiceState.UserID != b.Client.ApplicationID {
		return
	}
	b.Lavalink.OnVoiceStateUpdate(context.TODO(), event.VoiceState.GuildID, event.VoiceState.ChannelID, event.VoiceState.SessionID)
}

func (b *Bot) onVoiceServerUpdate(event *events.VoiceServerUpdate) {
	if event.Endpoint == nil {
		return
	}
	b.Lavalink.OnVoiceServerUpdate(context.TODO(), event.GuildID, event.Token, *event.Endpoint)
}
```

When the bot leaves a channel, `ChannelID` is `nil` and DisGoLink destroys the player for you.

### Connect to Lavalink

`AddNode` opens the websocket and **blocks** until the node is connected. If the connection fails, it keeps retrying with backoff until the context ends, so always give it a timeout.

```go
node, err := b.Lavalink.AddNode(ctx, disgolink.NodeConfig{
	Name:     "local",           // unique name for this node
	Address:  "localhost:2333",  // host:port, no scheme
	Password: "youshallnotpass", // lavalink.server.password from application.yml
	Secure:   false,             // true for https/wss
})
```

### Load tracks in `/play`

`Rest.LoadTracks` takes a URL or a search query with a prefix such as `ytsearch:` or `scsearch:`. `lavalink.SearchType` builds the prefix for you. The result's `Data` is one of five types:

| `Data` type | Meaning |
|---|---|
| `lavalink.Track` | A single track (e.g. a direct link) |
| `lavalink.Playlist` | A playlist with `Info.Name` and `Tracks` |
| `lavalink.Search` | A `[]lavalink.Track` of search results |
| `lavalink.Empty` | Nothing matched |
| `lavalink.Exception` | Loading failed (`Message`, `Severity`, `Cause`) |

```go
query := data.String("query")
if !urlPattern.MatchString(query) {
	query = lavalink.SearchTypeYouTube.Apply(query) // "ytsearch:<query>"
}

// loading can take longer than Discord's 3 second interaction deadline
if err := e.DeferCreateMessage(false); err != nil {
	return err
}

result, err := node.Rest.LoadTracks(ctx, query)
if err != nil {
	return reply(e, fmt.Sprintf("Error while loading tracks: `%s`", err))
}

var tracks []lavalink.Track
switch data := result.Data.(type) {
case lavalink.Track:
	tracks = []lavalink.Track{data}
case lavalink.Playlist:
	tracks = data.Tracks
case lavalink.Search:
	tracks = data[:1] // only take the best search match
case lavalink.Empty:
	return reply(e, "Nothing found for your query")
case lavalink.Exception:
	return reply(e, fmt.Sprintf("Error while loading tracks: `%s`", data.Message))
}
```

{{< details title="Prefer callbacks? Use LoadTracksHandler" >}}
`Rest.LoadTracksHandler` does the type switch for you and calls one of five functions:

```go
node.Rest.LoadTracksHandler(ctx, query, disgolink.NewTrackLoadingResultHandler(
	func(track lavalink.Track) { /* single track */ },
	func(playlist lavalink.Playlist) { /* playlist */ },
	func(tracks []lavalink.Track) { /* search result */ },
	func() { /* nothing found */ },
	func(err error) { /* load failed or lavalink.Exception */ },
))
```
{{< /details >}}

### Join the voice channel and play

Join the user's channel with `client.UpdateVoiceState`. Then get the player and send it a track. You don't have to wait for the voice connection: Lavalink starts playing as soon as the voice info arrives. If something is already playing, we add the tracks to the queue instead.

```go
if err = b.Client.UpdateVoiceState(ctx, *e.GuildID(), voiceState.ChannelID, false, true); err != nil {
	return reply(e, fmt.Sprintf("Error while joining voice channel: `%s`", err))
}

player := b.Lavalink.PlayerOnNode(node, *e.GuildID())
if player.Track != nil {
	b.Queue.Add(*e.GuildID(), tracks...)
	return reply(e, fmt.Sprintf("Added %d track(s) to the queue", len(tracks)))
}

b.Queue.Add(*e.GuildID(), tracks[1:]...)
if err = player.Update(ctx, disgolink.WithTrack(tracks[0])); err != nil {
	return reply(e, fmt.Sprintf("Error while playing: `%s`", err))
}
```

`Client.Player(guildID)` returns the existing player or creates one on the best node. Here we use `PlayerOnNode` so the player lives on the same node that loaded the tracks.

### Pause, skip, stop and disconnect

All player changes go through `player.Update` with options from the `disgolink` package:

```go
player.Update(ctx, disgolink.WithPaused(!player.Paused)) // toggle pause
player.Update(ctx, disgolink.WithTrack(next))            // skip to the next track
player.Update(ctx, disgolink.WithNullTrack())            // stop
```

To disconnect, leave the channel with `b.Client.UpdateVoiceState(ctx, guildID, nil, false, false)`. The resulting voice state update has a `nil` channel, which destroys the player.

### Auto-play the next song

When a track ends, Lavalink sends a `TrackEndEvent`. Only start the next song if the track ended on its own. `Reason.MayStartNext()` is `true` for `finished` and `loadFailed`. It is `false` for `replaced` (we just skipped), `stopped` (we just stopped) and `cleanup`.

```go
func (b *Bot) onTrackEnd(event *disgolink.PlayerTrackEndEvent) {
	if !event.Reason.MayStartNext() {
		return
	}
	next, ok := b.Queue.Next(event.GuildID)
	if !ok {
		return
	}
	if err := event.Player.Update(context.TODO(), disgolink.WithTrack(next)); err != nil {
		slog.Error("failed to play next track", slog.Any("err", err))
	}
}
```

### Run it

```sh
DISCORD_TOKEN=your-token go run .
```

Join a voice channel and run `/play never gonna give you up`.

{{% /steps %}}

{{< callout type="info" >}}
**Nothing plays?** Check the Lavalink logs first. Common causes: a missing YouTube plugin (try `scsearch:` to rule it out), a wrong password, or forwarding voice state updates from every user instead of only your bot's. Lavalink also needs to reach Discord's voice servers over UDP.
{{< /callout >}}

## Full code

```go {filename="main.go"}
package main

import (
	"context"
	"fmt"
	"log/slog"
	"os"
	"os/signal"
	"regexp"
	"sync"
	"syscall"
	"time"

	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/cache"
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/gateway"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/disgo/handler/middleware"
	"github.com/disgoorg/omit"
	"github.com/disgoorg/snowflake/v2"

	"github.com/disgoorg/disgolink/v4/disgolink"
	"github.com/disgoorg/disgolink/v4/lavalink"
)

var urlPattern = regexp.MustCompile(`^https?://`)

var commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "play",
		Description: "Plays a song or adds it to the queue",
		Options: []discord.ApplicationCommandOption{
			discord.ApplicationCommandOptionString{
				Name:        "query",
				Description: "A link or search query",
				Required:    true,
			},
			discord.ApplicationCommandOptionString{
				Name:        "source",
				Description: "Where to search (default: YouTube)",
				Choices: []discord.ApplicationCommandOptionChoiceString{
					{Name: "YouTube", Value: string(lavalink.SearchTypeYouTube)},
					{Name: "YouTube Music", Value: string(lavalink.SearchTypeYouTubeMusic)},
					{Name: "SoundCloud", Value: string(lavalink.SearchTypeSoundCloud)},
				},
			},
		},
	},
	discord.SlashCommandCreate{Name: "pause", Description: "Pauses or resumes the player"},
	discord.SlashCommandCreate{Name: "skip", Description: "Skips the current song"},
	discord.SlashCommandCreate{Name: "stop", Description: "Stops playback and clears the queue"},
	discord.SlashCommandCreate{Name: "disconnect", Description: "Leaves the voice channel"},
}

// Queue is a minimal, goroutine-safe per-guild track queue.
type Queue struct {
	mu     sync.Mutex
	tracks map[snowflake.ID][]lavalink.Track
}

func (q *Queue) Add(guildID snowflake.ID, tracks ...lavalink.Track) {
	q.mu.Lock()
	defer q.mu.Unlock()
	q.tracks[guildID] = append(q.tracks[guildID], tracks...)
}

func (q *Queue) Next(guildID snowflake.ID) (lavalink.Track, bool) {
	q.mu.Lock()
	defer q.mu.Unlock()
	tracks := q.tracks[guildID]
	if len(tracks) == 0 {
		return lavalink.Track{}, false
	}
	q.tracks[guildID] = tracks[1:]
	return tracks[0], true
}

func (q *Queue) Clear(guildID snowflake.ID) {
	q.mu.Lock()
	defer q.mu.Unlock()
	delete(q.tracks, guildID)
}

type Bot struct {
	Client   *bot.Client
	Lavalink *disgolink.Client
	Queue    *Queue
}

func main() {
	b := &Bot{Queue: &Queue{tracks: map[snowflake.ID][]lavalink.Track{}}}

	r := handler.New()
	r.Use(middleware.Go) // run handlers in their own goroutine so loading tracks never blocks the gateway
	r.SlashCommand("/play", b.onPlay)
	r.SlashCommand("/pause", b.onPause)
	r.SlashCommand("/skip", b.onSkip)
	r.SlashCommand("/stop", b.onStop)
	r.SlashCommand("/disconnect", b.onDisconnect)

	client, err := disgo.New(os.Getenv("DISCORD_TOKEN"),
		bot.WithGatewayConfigOpts(
			gateway.WithIntents(gateway.IntentGuilds, gateway.IntentGuildVoiceStates),
		),
		bot.WithCacheConfigOpts(
			cache.WithCaches(cache.FlagVoiceStates),
		),
		bot.WithEventListeners(r),
		bot.WithEventListenerFunc(b.onVoiceStateUpdate),
		bot.WithEventListenerFunc(b.onVoiceServerUpdate),
	)
	if err != nil {
		slog.Error("error while building disgo client", slog.Any("err", err))
		return
	}
	b.Client = client

	b.Lavalink = disgolink.New(client.ApplicationID,
		disgolink.WithListenerFunc(b.onTrackEnd),
	)

	if err = handler.SyncCommands(client, commands, nil); err != nil {
		slog.Error("error while syncing commands", slog.Any("err", err))
		return
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err = client.OpenGateway(ctx); err != nil {
		slog.Error("error while opening gateway", slog.Any("err", err))
		return
	}
	defer client.Close(context.Background())

	node, err := b.Lavalink.AddNode(ctx, disgolink.NodeConfig{
		Name:     "local",
		Address:  "localhost:2333",
		Password: "youshallnotpass",
		Secure:   false,
	})
	if err != nil {
		slog.Error("error while adding lavalink node", slog.Any("err", err))
		return
	}
	defer b.Lavalink.Close()

	version, _ := node.Rest.Version(ctx)
	slog.Info("bot is running, press CTRL-C to exit", slog.String("lavalink_version", version))

	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
}

func (b *Bot) onVoiceStateUpdate(event *events.GuildVoiceStateUpdate) {
	// only forward our own voice state updates
	if event.VoiceState.UserID != b.Client.ApplicationID {
		return
	}
	b.Lavalink.OnVoiceStateUpdate(context.TODO(), event.VoiceState.GuildID, event.VoiceState.ChannelID, event.VoiceState.SessionID)
	if event.VoiceState.ChannelID == nil {
		b.Queue.Clear(event.VoiceState.GuildID)
	}
}

func (b *Bot) onVoiceServerUpdate(event *events.VoiceServerUpdate) {
	// a nil endpoint means the voice server went away; Discord sends a new update shortly after
	if event.Endpoint == nil {
		return
	}
	b.Lavalink.OnVoiceServerUpdate(context.TODO(), event.GuildID, event.Token, *event.Endpoint)
}

func (b *Bot) onPlay(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	voiceState, ok := b.Client.Caches.VoiceState(*e.GuildID(), e.User().ID)
	if !ok || voiceState.ChannelID == nil {
		return e.CreateMessage(discord.MessageCreate{
			Content: "You need to be in a voice channel to use this command",
			Flags:   discord.MessageFlagEphemeral,
		})
	}

	query := data.String("query")
	if source, ok := data.OptString("source"); ok {
		query = lavalink.SearchType(source).Apply(query)
	} else if !urlPattern.MatchString(query) {
		query = lavalink.SearchTypeYouTube.Apply(query)
	}

	// loading tracks can take a while, so acknowledge the interaction first (3 second deadline)
	if err := e.DeferCreateMessage(false); err != nil {
		return err
	}

	node := b.Lavalink.BestNode()
	if node == nil {
		return reply(e, "No Lavalink node is available")
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	result, err := node.Rest.LoadTracks(ctx, query)
	if err != nil {
		return reply(e, fmt.Sprintf("Error while loading tracks: `%s`", err))
	}

	var tracks []lavalink.Track
	switch data := result.Data.(type) {
	case lavalink.Track:
		tracks = []lavalink.Track{data}
	case lavalink.Playlist:
		tracks = data.Tracks
	case lavalink.Search:
		tracks = data[:1] // only take the best search match
	case lavalink.Empty:
		return reply(e, "Nothing found for your query")
	case lavalink.Exception:
		return reply(e, fmt.Sprintf("Error while loading tracks: `%s`", data.Message))
	}
	if len(tracks) == 0 {
		return reply(e, "Nothing found for your query")
	}

	// join the user's voice channel (or move there if we are somewhere else)
	if err = b.Client.UpdateVoiceState(ctx, *e.GuildID(), voiceState.ChannelID, false, true); err != nil {
		return reply(e, fmt.Sprintf("Error while joining voice channel: `%s`", err))
	}

	player := b.Lavalink.PlayerOnNode(node, *e.GuildID())
	if player.Track != nil {
		b.Queue.Add(*e.GuildID(), tracks...)
		return reply(e, fmt.Sprintf("Added %d track(s) to the queue", len(tracks)))
	}

	b.Queue.Add(*e.GuildID(), tracks[1:]...)
	if err = player.Update(ctx, disgolink.WithTrack(tracks[0])); err != nil {
		return reply(e, fmt.Sprintf("Error while playing: `%s`", err))
	}
	return reply(e, fmt.Sprintf("Now playing: **%s** by %s", tracks[0].Info.Title, tracks[0].Info.Author))
}

func (b *Bot) onPause(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	player := b.Lavalink.ExistingPlayer(*e.GuildID())
	if player == nil {
		return e.CreateMessage(discord.MessageCreate{Content: "Nothing is playing"})
	}
	if err := player.Update(context.TODO(), disgolink.WithPaused(!player.Paused)); err != nil {
		return err
	}
	if player.Paused {
		return e.CreateMessage(discord.MessageCreate{Content: "Paused"})
	}
	return e.CreateMessage(discord.MessageCreate{Content: "Resumed"})
}

func (b *Bot) onSkip(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	player := b.Lavalink.ExistingPlayer(*e.GuildID())
	if player == nil {
		return e.CreateMessage(discord.MessageCreate{Content: "Nothing is playing"})
	}
	next, ok := b.Queue.Next(*e.GuildID())
	if !ok {
		// nothing left in the queue: just stop the current track
		if err := player.Update(context.TODO(), disgolink.WithNullTrack()); err != nil {
			return err
		}
		return e.CreateMessage(discord.MessageCreate{Content: "Queue is empty, stopped playback"})
	}
	if err := player.Update(context.TODO(), disgolink.WithTrack(next)); err != nil {
		return err
	}
	return e.CreateMessage(discord.MessageCreate{Content: fmt.Sprintf("Skipped, now playing: **%s**", next.Info.Title)})
}

func (b *Bot) onStop(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	player := b.Lavalink.ExistingPlayer(*e.GuildID())
	if player == nil {
		return e.CreateMessage(discord.MessageCreate{Content: "Nothing is playing"})
	}
	b.Queue.Clear(*e.GuildID())
	if err := player.Update(context.TODO(), disgolink.WithNullTrack()); err != nil {
		return err
	}
	return e.CreateMessage(discord.MessageCreate{Content: "Stopped playback and cleared the queue"})
}

func (b *Bot) onDisconnect(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	// Leaving the channel triggers a voice state update with a nil channel,
	// which makes disgolink destroy the player for us.
	if err := b.Client.UpdateVoiceState(context.TODO(), *e.GuildID(), nil, false, false); err != nil {
		return err
	}
	return e.CreateMessage(discord.MessageCreate{Content: "Disconnected"})
}

func (b *Bot) onTrackEnd(event *disgolink.PlayerTrackEndEvent) {
	// Only advance when the track finished on its own (or failed to load),
	// not when it was replaced by /skip or stopped by /stop.
	if !event.Reason.MayStartNext() {
		return
	}
	next, ok := b.Queue.Next(event.GuildID)
	if !ok {
		return
	}
	if err := event.Player.Update(context.TODO(), disgolink.WithTrack(next)); err != nil {
		slog.Error("failed to play next track", slog.Any("err", err))
	}
}

func reply(e *handler.CommandEvent, content string) error {
	_, err := e.UpdateInteractionResponse(discord.MessageUpdate{Content: omit.Ptr(content)})
	return err
}
```

## Next steps

- [Players](/docs/disgolink/players): seek, volume, track info and attaching user data to tracks
- [Events](/docs/disgolink/events): every event and repeat modes for your queue
- [Filters](/docs/disgolink/filters): bass boost, nightcore and friends
- [LavaQueue](/docs/disgolink/plugins/lavaqueue): let Lavalink manage the queue for you
- [LavaSrc](/docs/disgolink/plugins/lavasrc): play from Spotify, Apple Music and Deezer
- The official [DisGo example bot](https://github.com/disgoorg/disgolink/tree/v4/_examples/disgo) has more commands (seek, volume, shuffle, queue types, bass boost)
