---
title: Queue and Controls
description: Add a per-guild queue, /skip, /queue, /pause and /volume, and a "now playing" message with buttons.
prev: guide/music-bot/playing-music
next: guide/production/project-structure
weight: 3
---

Our bot can play a song, but every `/play` interrupts the current one. Real music bots have a **queue**: new songs wait their turn, and when one song ends, the next one starts by itself. In this chapter we'll add:

- a queue for every server, and automatic playback of the next song,
- `/skip`, `/queue`, `/pause` and `/volume`,
- a "now playing" message with **Pause**, **Skip** and **Stop** buttons,
- and (optionally) leaving the voice channel when the music is over or everyone left.

You can find the complete `music` package at the [end of this page](#full-code).

{{% steps %}}

### The queue

Lavalink plays one track at a time and doesn't know what comes next, so the queue lives in our bot. Create `music/queue.go`:

```go {filename="music/queue.go"}
package music

import (
	"sync"

	"github.com/disgoorg/disgolink/v4/lavalink"
	"github.com/disgoorg/snowflake/v2"
)

// Queue holds the upcoming tracks of one guild.
type Queue struct {
	Tracks    []lavalink.Track
	ChannelID snowflake.ID // where we post "now playing" messages
}

// Queues holds one Queue per guild. Commands and Lavalink events run in
// different goroutines, so every access is protected by a mutex.
type Queues struct {
	mu     sync.Mutex
	queues map[snowflake.ID]*Queue
}

func NewQueues() *Queues {
	return &Queues{queues: make(map[snowflake.ID]*Queue)}
}

// Add appends tracks to the guild's queue and remembers the text channel.
func (q *Queues) Add(guildID snowflake.ID, channelID snowflake.ID, tracks ...lavalink.Track) {
	q.mu.Lock()
	defer q.mu.Unlock()

	queue, ok := q.queues[guildID]
	if !ok {
		queue = &Queue{}
		q.queues[guildID] = queue
	}
	queue.ChannelID = channelID
	queue.Tracks = append(queue.Tracks, tracks...)
}

// Next removes the first track from the queue and returns it.
func (q *Queues) Next(guildID snowflake.ID) (lavalink.Track, bool) {
	q.mu.Lock()
	defer q.mu.Unlock()

	queue, ok := q.queues[guildID]
	if !ok || len(queue.Tracks) == 0 {
		return lavalink.Track{}, false
	}
	next := queue.Tracks[0]
	queue.Tracks = queue.Tracks[1:]
	return next, true
}

// Tracks returns a copy of the upcoming tracks.
func (q *Queues) Tracks(guildID snowflake.ID) []lavalink.Track {
	q.mu.Lock()
	defer q.mu.Unlock()

	queue, ok := q.queues[guildID]
	if !ok {
		return nil
	}
	return append([]lavalink.Track(nil), queue.Tracks...)
}

// ChannelID returns the text channel for "now playing" messages, or 0.
func (q *Queues) ChannelID(guildID snowflake.ID) snowflake.ID {
	q.mu.Lock()
	defer q.mu.Unlock()

	if queue, ok := q.queues[guildID]; ok {
		return queue.ChannelID
	}
	return 0
}

// Clear removes the guild's queue.
func (q *Queues) Clear(guildID snowflake.ID) {
	q.mu.Lock()
	defer q.mu.Unlock()

	delete(q.queues, guildID)
}
```

A `Queue` is just a list of tracks, plus the text channel where `/play` was used. We'll post "now playing" messages there later.

The important part is the **mutex** (`sync.Mutex`). Our command handlers run in their own goroutines (thanks to `middleware.Go`), and Lavalink events arrive in yet another goroutine. Without the mutex, two of them could change the same map at the same time, and Go would crash with `concurrent map writes`. Every method locks the mutex first, and `defer` unlocks it when the method returns.

`Tracks` returns a **copy** of the list, so the caller can read it after the mutex is unlocked without racing with other goroutines.

Now add the queues to our `Music` struct in `music/music.go`:

```go {filename="music/music.go", hl_lines=[4, 10]}
type Music struct {
	Client   *bot.Client
	Lavalink *disgolink.Client
	Queues   *Queues
}

func New(client *bot.Client, r handler.Router) *Music {
	m := &Music{
		Client: client,
		Queues: NewQueues(),
	}
	// ...
```

### Use the queue in /play

In `music/commands.go`, replace the end of `onPlay` (everything after joining the voice channel) with this:

```go {filename="music/commands.go"}
	channelID := e.Channel().ID()
	player := m.Lavalink.PlayerOnNode(node, guildID)

	// Something is playing already: add everything to the queue.
	if player.Track != nil {
		m.Queues.Add(guildID, channelID, tracks...)
		if len(tracks) == 1 {
			return reply(e, fmt.Sprintf("Added **%s** to the queue.", tracks[0].Info.Title))
		}
		return reply(e, fmt.Sprintf("Added %d songs to the queue.", len(tracks)))
	}

	// Nothing is playing: play the first track and queue the rest.
	m.Queues.Add(guildID, channelID, tracks[1:]...)
	if err = player.Update(ctx, disgolink.WithTrack(tracks[0])); err != nil {
		return reply(e, fmt.Sprintf("Couldn't play that: `%s`", err))
	}
	return reply(e, fmt.Sprintf("Playing **%s**.", tracks[0].Info.Title))
}
```

`player.Track` is the track that's playing right now, or `nil` if the player is idle. If something is playing, we queue all tracks. Otherwise, we play the first one and queue the rest, so playlists now work too. Note that we call `Add` even when `tracks[1:]` is empty: it also remembers the channel for our "now playing" messages.

### Play the next song automatically

When a track ends, Lavalink sends a **TrackEnd** event. That's our cue to start the next song. Create `music/player.go` with a listener for it:

```go {filename="music/player.go"}
package music

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"time"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgolink/v4/disgolink"
	"github.com/disgoorg/disgolink/v4/lavalink"
	"github.com/disgoorg/snowflake/v2"
)

// onTrackEnd starts the next track when the current one finished.
func (m *Music) onTrackEnd(event *disgolink.PlayerTrackEndEvent) {
	// Only continue if the track ended by itself (finished or failed to load).
	// When we skip or stop, our own code already decided what happens next.
	if !event.Reason.MayStartNext() {
		return
	}

	next, ok := m.Queues.Next(event.GuildID)
	if !ok {
		// The queue is empty: leave the voice channel (optional).
		go func() {
			if err := m.leave(event.GuildID); err != nil {
				slog.Error("failed to leave voice channel", slog.Any("err", err))
			}
		}()
		return
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err := event.Player.Update(ctx, disgolink.WithTrack(next)); err != nil {
		slog.Error("failed to play next track", slog.Any("err", err))
	}
}
```

(We'll use the other imports in a moment, and write `m.leave` in the last step.)

Why `MayStartNext`? A track doesn't only end when it's finished. It also ends when **we** replace it (with `/skip`) or stop it (with `/stop`). If we started the next song in those cases too, a skip would skip **two** songs, and `/stop` wouldn't stop anything. `event.Reason.MayStartNext()` is only `true` when the track finished on its own or failed to load. The [Events docs](/docs/disgolink/events#track-end-reasons) list all end reasons.

### Pause, skip and stop

We want pause, skip and stop both as slash commands **and** as buttons. To avoid writing everything twice, add the actual logic to `music/player.go` as small functions:

```go {filename="music/player.go"}
var errNothingPlaying = errors.New("nothing is playing")

// togglePause pauses or resumes the player and returns whether it is paused now.
func (m *Music) togglePause(ctx context.Context, guildID snowflake.ID) (bool, error) {
	player := m.Lavalink.ExistingPlayer(guildID)
	if player == nil || player.Track == nil {
		return false, errNothingPlaying
	}
	if err := player.Update(ctx, disgolink.WithPaused(!player.Paused)); err != nil {
		return false, err
	}
	return player.Paused, nil
}

// skip plays the next track in the queue. If the queue is empty, it stops the
// player and returns nil.
func (m *Music) skip(ctx context.Context, guildID snowflake.ID) (*lavalink.Track, error) {
	player := m.Lavalink.ExistingPlayer(guildID)
	if player == nil || player.Track == nil {
		return nil, errNothingPlaying
	}
	next, ok := m.Queues.Next(guildID)
	if !ok {
		return nil, player.Update(ctx, disgolink.WithNullTrack())
	}
	return &next, player.Update(ctx, disgolink.WithTrack(next))
}

// stop clears the queue and stops the player.
func (m *Music) stop(ctx context.Context, guildID snowflake.ID) error {
	player := m.Lavalink.ExistingPlayer(guildID)
	if player == nil || player.Track == nil {
		return errNothingPlaying
	}
	m.Queues.Clear(guildID)
	return player.Update(ctx, disgolink.WithNullTrack())
}
```

- `errNothingPlaying` is a *sentinel error*: a fixed error value the callers can check with `errors.Is`, so they can show a friendly message instead of an error.
- After `player.Update` returns, fields like `player.Paused` already contain Lavalink's answer, so `togglePause` can return the new state.
- Skipping means playing the next track. `WithTrack` replaces the current one, and the TrackEnd event that follows has the reason `replaced`, so `onTrackEnd` stays out of it.

### The new slash commands

Now the commands themselves. In `music/commands.go`, **replace** the old `onStop` and `onLeave` handlers with these, and add `"errors"` and `"strings"` to the imports:

```go {filename="music/commands.go"}
func (m *Music) onSkip(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	next, err := m.skip(ctx, *e.GuildID())
	if errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	if next == nil {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Skipped. The queue is empty now."))
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContentf("Skipped. Up next: **%s**", next.Info.Title))
}

func (m *Music) onQueue(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	guildID := *e.GuildID()

	var sb strings.Builder
	if player := m.Lavalink.ExistingPlayer(guildID); player != nil && player.Track != nil {
		fmt.Fprintf(&sb, "**Now playing:** %s (%s / %s)\n\n", player.Track.Info.Title, player.Position(), player.Track.Info.Length)
	}

	tracks := m.Queues.Tracks(guildID)
	if len(tracks) == 0 {
		sb.WriteString("The queue is empty.")
	}
	for i, track := range tracks {
		if i == 10 {
			fmt.Fprintf(&sb, "...and %d more", len(tracks)-10)
			break
		}
		fmt.Fprintf(&sb, "%d. %s (%s)\n", i+1, track.Info.Title, track.Info.Length)
	}

	return e.CreateMessage(discord.NewMessageCreate().WithEmbeds(
		discord.NewEmbed().
			WithTitle("Queue").
			WithDescription(sb.String()).
			WithColor(0x5865F2),
	))
}

func (m *Music) onPause(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	paused, err := m.togglePause(ctx, *e.GuildID())
	if errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	if paused {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Paused."))
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContent("Resumed."))
}

func (m *Music) onVolume(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	player := m.Lavalink.ExistingPlayer(*e.GuildID())
	if player == nil {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	volume := data.Int("level")
	if err := player.Update(ctx, disgolink.WithVolume(volume)); err != nil {
		return err
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContentf("Volume set to %d%%.", volume))
}

func (m *Music) onStop(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	err := m.stop(ctx, *e.GuildID())
	if errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContent("Stopped the music and cleared the queue."))
}

func (m *Music) onLeave(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	if err := m.leave(*e.GuildID()); err != nil {
		return err
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContent("Bye! 👋"))
}
```

- `/queue` builds a numbered list with a [`strings.Builder`](https://pkg.go.dev/strings#Builder) and shows it in an embed. We stop after 10 songs because an embed description can't be longer than 4096 characters. `player.Position()` estimates how far into the song we are, and `lavalink.Duration` prints nicely as e.g. `1m23s`.
- `/volume` changes the volume of the player with `disgolink.WithVolume`. `100` is normal, and we allow up to `200`. Lavalink allows even more, but it starts to sound bad very quickly.
- `/leave` now uses `m.leave`, which we'll write in the last step.

### A "now playing" message with buttons

Whenever a new song starts, Lavalink sends a **TrackStart** event. Let's post an embed with some buttons in the channel where `/play` was used. Add this to `music/player.go`:

```go {filename="music/player.go"}
// onTrackStart posts a "now playing" message with buttons.
func (m *Music) onTrackStart(event *disgolink.PlayerTrackStartEvent) {
	channelID := m.Queues.ChannelID(event.GuildID)
	if channelID == 0 {
		return
	}

	// Lavalink events are delivered one after another, so don't block here
	// while we talk to Discord.
	go func() {
		_, err := m.Client.Rest.CreateMessage(channelID, discord.NewMessageCreate().
			WithEmbeds(nowPlayingEmbed(event.Track)).
			WithComponents(playerButtons(false)...),
		)
		if err != nil {
			slog.Error("failed to send now playing message", slog.Any("err", err))
		}
	}()
}

func nowPlayingEmbed(track lavalink.Track) discord.Embed {
	title := track.Info.Title
	if track.Info.URI != nil {
		title = fmt.Sprintf("[%s](%s)", track.Info.Title, *track.Info.URI)
	}

	length := track.Info.Length.String()
	if track.Info.IsStream {
		length = "Live"
	}

	embed := discord.NewEmbed().
		WithTitle("Now playing").
		WithDescription(title).
		WithColor(0x5865F2).
		AddField("Artist", track.Info.Author, true).
		AddField("Length", length, true)
	if track.Info.ArtworkURL != nil {
		embed = embed.WithThumbnail(*track.Info.ArtworkURL)
	}
	return embed
}

func playerButtons(paused bool) []discord.LayoutComponent {
	pauseLabel := "Pause"
	if paused {
		pauseLabel = "Resume"
	}
	return []discord.LayoutComponent{
		discord.NewActionRow(
			discord.NewSecondaryButton(pauseLabel, "/music/pause"),
			discord.NewPrimaryButton("Skip", "/music/skip"),
			discord.NewDangerButton("Stop", "/music/stop"),
		),
	}
}
```

- Because this message is posted from an event and not as an answer to an interaction, we send it with the [REST client](/docs/disgo/rest): `m.Client.Rest.CreateMessage`. Your bot needs permission to send messages in that channel.
- DisGoLink calls its listeners one after another. If we waited for Discord inside the listener, every other Lavalink event (like the next TrackEnd) would wait too. So we send the message in a goroutine.
- `URI` and `ArtworkURL` are pointers because not every track has them. Always check for `nil` before you use them.
- The buttons' custom IDs start with `/`, just like in the [buttons exercise](/guide/disgo-bot/setting-up-your-bot/next-steps#exercise-buttons-and-a-modal), so the handler can route them like commands.

Now the button handlers. Add them to `music/commands.go`:

```go {filename="music/commands.go"}
func (m *Music) onPauseButton(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	paused, err := m.togglePause(ctx, *e.GuildID())
	if errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	// Swap the "Pause" button for a "Resume" button (or back).
	return e.UpdateMessage(discord.NewMessageUpdate().WithComponents(playerButtons(paused)...))
}

func (m *Music) onSkipButton(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	if _, err := m.skip(ctx, *e.GuildID()); errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	// This song is over: remove the buttons. The next song gets its own message.
	return e.UpdateMessage(discord.NewMessageUpdate().
		WithContentf("Skipped by %s", e.User().Mention()).
		ClearComponents(),
	)
}

func (m *Music) onStopButton(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	if err := m.stop(ctx, *e.GuildID()); errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	return e.UpdateMessage(discord.NewMessageUpdate().
		WithContentf("Stopped by %s", e.User().Mention()).
		ClearComponents(),
	)
}
```

Clicking **Pause** edits the message with `e.UpdateMessage` and swaps the button for **Resume**. **Skip** and **Stop** remove the buttons with `ClearComponents()`, because that song is over. When the next song starts, `onTrackStart` posts a fresh message with new buttons.

{{< callout type="info" >}}
Anyone who can see the message can click the buttons. If you only want people in the bot's voice channel to control the music, compare their voice state with the bot's (both are in `m.Client.Caches.VoiceState`) before doing anything.
{{< /callout >}}

### Leave when the music is over (optional)

A bot that sits in an empty voice channel forever is a bit sad. Let's make it leave when the queue is finished (we already call `m.leave` in `onTrackEnd`) or when everybody else left the channel. Add these two functions to `music/music.go`, and add `"time"` and `"github.com/disgoorg/snowflake/v2"` to its imports:

```go {filename="music/music.go"}
// leave disconnects the bot from the voice channel in this guild.
func (m *Music) leave(guildID snowflake.ID) error {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	// Leaving sends us a voice state update without a channel,
	// which makes DisGoLink destroy the player.
	return m.Client.UpdateVoiceState(ctx, guildID, nil, false, false)
}

// leaveIfAlone leaves the voice channel when nobody else is in it anymore.
func (m *Music) leaveIfAlone(guildID snowflake.ID) {
	botState, ok := m.Client.Caches.VoiceState(guildID, m.Client.ApplicationID)
	if !ok || botState.ChannelID == nil {
		return // we are not in a voice channel
	}

	for state := range m.Client.Caches.VoiceStates(guildID) {
		if state.UserID != m.Client.ApplicationID && state.ChannelID != nil && *state.ChannelID == *botState.ChannelID {
			return // someone is still listening
		}
	}

	go func() {
		if err := m.leave(guildID); err != nil {
			slog.Error("failed to leave voice channel", slog.Any("err", err))
		}
	}()
}
```

`leaveIfAlone` looks up the bot's own voice channel in the cache, then loops over all voice states of the server. If anybody else is in the same channel, we stay. Other bots count as "somebody" here, to keep things simple.

Now call it from `onVoiceStateUpdate`. Remember that we receive a voice state update whenever anyone joins, leaves or moves, and so far we ignored everyone but ourselves. Now we use those updates to check whether we're alone. We also clear the queue when our bot leaves:

```go {filename="music/music.go", hl_lines=["4-8", "17-19"]}
func (m *Music) onVoiceStateUpdate(e *events.GuildVoiceStateUpdate) {
	guildID := e.VoiceState.GuildID

	// Someone else joined, left or moved: check if we are alone now.
	if e.VoiceState.UserID != m.Client.ApplicationID {
		m.leaveIfAlone(guildID)
		return
	}

	// We left the voice channel and have no player: nothing to clean up.
	if e.VoiceState.ChannelID == nil && m.Lavalink.ExistingPlayer(guildID) == nil {
		return
	}

	// Pass our own voice session on to Lavalink.
	m.Lavalink.OnVoiceStateUpdate(context.TODO(), guildID, e.VoiceState.ChannelID, e.VoiceState.SessionID)
	if e.VoiceState.ChannelID == nil {
		m.Queues.Clear(guildID)
	}
}
```

DisGo updates its cache **before** it calls our listeners, so when someone leaves, the cache already shows them gone. If you'd rather keep the bot in the channel, simply leave out this step and the `m.leave` call in `onTrackEnd`.

### Register everything

Finally, register the two Lavalink listeners and the new routes in `New`, in `music/music.go`:

```go {filename="music/music.go"}
// New creates the DisGoLink client, listens to the voice events DisGoLink
// needs and registers the music commands and buttons on the router.
func New(client *bot.Client, r handler.Router) *Music {
	m := &Music{
		Client: client,
		Queues: NewQueues(),
	}

	// For bots, the user ID is the same as the application ID.
	m.Lavalink = disgolink.New(client.ApplicationID,
		disgolink.WithListenerFunc(m.onTrackStart),
		disgolink.WithListenerFunc(m.onTrackEnd),
	)

	client.AddEventListeners(
		bot.NewListenerFunc(m.onVoiceStateUpdate),
		bot.NewListenerFunc(m.onVoiceServerUpdate),
	)

	r.Group(func(r handler.Router) {
		// Talking to Lavalink takes a moment, so run these handlers in their
		// own goroutine instead of blocking all other Discord events.
		r.Use(middleware.Go)

		r.SlashCommand("/play", m.onPlay)
		r.SlashCommand("/skip", m.onSkip)
		r.SlashCommand("/queue", m.onQueue)
		r.SlashCommand("/pause", m.onPause)
		r.SlashCommand("/volume", m.onVolume)
		r.SlashCommand("/stop", m.onStop)
		r.SlashCommand("/leave", m.onLeave)

		r.ButtonComponent("/music/pause", m.onPauseButton)
		r.ButtonComponent("/music/skip", m.onSkipButton)
		r.ButtonComponent("/music/stop", m.onStopButton)
	})

	return m
}
```

`disgolink.WithListenerFunc` registers a function for one type of Lavalink event. DisGoLink figures out the type from the function's parameter, just like DisGo does with `bot.NewListenerFunc`.

And add the new commands to the `Commands` list in `music/commands.go`. You'll also need `"github.com/disgoorg/omit"` in the imports:

```go {filename="music/commands.go"}
var Commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "play",
		Description: "Play a song or add it to the queue",
		Contexts:    guildOnly,
		Options: []discord.ApplicationCommandOption{
			discord.ApplicationCommandOptionString{
				Name:        "query",
				Description: "A link or something to search for",
				Required:    true,
			},
		},
	},
	discord.SlashCommandCreate{Name: "skip", Description: "Skip the current song", Contexts: guildOnly},
	discord.SlashCommandCreate{Name: "queue", Description: "Show the queue", Contexts: guildOnly},
	discord.SlashCommandCreate{Name: "pause", Description: "Pause or resume the music", Contexts: guildOnly},
	discord.SlashCommandCreate{
		Name:        "volume",
		Description: "Change the volume",
		Contexts:    guildOnly,
		Options: []discord.ApplicationCommandOption{
			discord.ApplicationCommandOptionInt{
				Name:        "level",
				Description: "The volume in percent",
				Required:    true,
				MinValue:    omit.Ptr(0),
				MaxValue:    omit.Ptr(200),
			},
		},
	},
	discord.SlashCommandCreate{Name: "stop", Description: "Stop the music and clear the queue", Contexts: guildOnly},
	discord.SlashCommandCreate{Name: "leave", Description: "Leave the voice channel", Contexts: guildOnly},
}
```

`MinValue` and `MaxValue` let Discord check the volume for us. They're pointers (so "not set" is possible), and `omit.Ptr` is a small helper that returns a pointer to any value. `main.go` doesn't change at all: it already registers `music.Commands` and calls `music.New`.

{{% /steps %}}

## Try it out

Run your bot with `go run .`, join a voice channel and queue a few songs:

1. `/play never gonna give you up` starts playing, and a "now playing" message with buttons appears.
2. `/play` a few more songs. They're added to the queue. Check it with `/queue`.
3. Click **Pause** and **Resume**, try `/volume 50`, and click **Skip**.
4. When the last song ends, the bot leaves the channel. It also leaves if you leave first.

{{< callout type="info" >}}
To try the queue quickly, `/play` a link to a YouTube or SoundCloud **playlist**: the first song plays and the rest are queued.
{{< /callout >}}

## Full code

Here is the complete `music` package. `main.go` is the same as at the [end of the last chapter](/guide/music-bot/playing-music#wire-it-up-in-maingo), and `config.go` and `config.toml` are the same as in [Lavalink Setup](/guide/music-bot/lavalink-setup#adding-the-lavalink-settings-to-your-bot): the queue needs no new settings.

{{< filetree/container >}}
  {{< filetree/folder name="awesome-discord-bot" >}}
    {{< filetree/folder name="commands" state="closed" >}}
      {{< filetree/file name="commands.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/folder name="music" >}}
      {{< filetree/file name="commands.go" >}}
      {{< filetree/file name="music.go" >}}
      {{< filetree/file name="player.go" >}}
      {{< filetree/file name="queue.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/file name="config.example.toml" >}}
    {{< filetree/file name="config.go" >}}
    {{< filetree/file name="config.toml" >}}
    {{< filetree/file name="go.mod" >}}
    {{< filetree/file name="go.sum">}}
    {{< filetree/file name="main.go" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

{{< tabs >}}
{{< tab name="music.go" >}}

```go {filename="music/music.go"}
package music

import (
	"context"
	"log/slog"
	"time"

	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/disgo/handler/middleware"
	"github.com/disgoorg/disgolink/v4/disgolink"
	"github.com/disgoorg/snowflake/v2"
)

// Music holds everything our music feature needs.
type Music struct {
	Client   *bot.Client
	Lavalink *disgolink.Client
	Queues   *Queues
}

// New creates the DisGoLink client, listens to the voice events DisGoLink
// needs and registers the music commands and buttons on the router.
func New(client *bot.Client, r handler.Router) *Music {
	m := &Music{
		Client: client,
		Queues: NewQueues(),
	}

	// For bots, the user ID is the same as the application ID.
	m.Lavalink = disgolink.New(client.ApplicationID,
		disgolink.WithListenerFunc(m.onTrackStart),
		disgolink.WithListenerFunc(m.onTrackEnd),
	)

	client.AddEventListeners(
		bot.NewListenerFunc(m.onVoiceStateUpdate),
		bot.NewListenerFunc(m.onVoiceServerUpdate),
	)

	r.Group(func(r handler.Router) {
		// Talking to Lavalink takes a moment, so run these handlers in their
		// own goroutine instead of blocking all other Discord events.
		r.Use(middleware.Go)

		r.SlashCommand("/play", m.onPlay)
		r.SlashCommand("/skip", m.onSkip)
		r.SlashCommand("/queue", m.onQueue)
		r.SlashCommand("/pause", m.onPause)
		r.SlashCommand("/volume", m.onVolume)
		r.SlashCommand("/stop", m.onStop)
		r.SlashCommand("/leave", m.onLeave)

		r.ButtonComponent("/music/pause", m.onPauseButton)
		r.ButtonComponent("/music/skip", m.onSkipButton)
		r.ButtonComponent("/music/stop", m.onStopButton)
	})

	return m
}

// Connect connects to our Lavalink server. It blocks until the connection is
// ready, and keeps retrying until ctx is done.
func (m *Music) Connect(ctx context.Context, address string, password string) error {
	node, err := m.Lavalink.AddNode(ctx, disgolink.NodeConfig{
		Name:     "main", // any unique name
		Address:  address,
		Password: password,
	})
	if err != nil {
		return err
	}

	version, err := node.Rest.Version(ctx)
	if err != nil {
		return err
	}
	slog.Info("connected to Lavalink", slog.String("version", version))
	return nil
}

// Close disconnects from Lavalink.
func (m *Music) Close() {
	m.Lavalink.Close()
}

func (m *Music) onVoiceStateUpdate(e *events.GuildVoiceStateUpdate) {
	guildID := e.VoiceState.GuildID

	// Someone else joined, left or moved: check if we are alone now.
	if e.VoiceState.UserID != m.Client.ApplicationID {
		m.leaveIfAlone(guildID)
		return
	}

	// We left the voice channel and have no player: nothing to clean up.
	if e.VoiceState.ChannelID == nil && m.Lavalink.ExistingPlayer(guildID) == nil {
		return
	}

	// Pass our own voice session on to Lavalink.
	m.Lavalink.OnVoiceStateUpdate(context.TODO(), guildID, e.VoiceState.ChannelID, e.VoiceState.SessionID)
	if e.VoiceState.ChannelID == nil {
		m.Queues.Clear(guildID)
	}
}

func (m *Music) onVoiceServerUpdate(e *events.VoiceServerUpdate) {
	// A nil endpoint means the voice server went away. Discord sends a new update soon.
	if e.Endpoint == nil {
		return
	}
	m.Lavalink.OnVoiceServerUpdate(context.TODO(), e.GuildID, e.Token, *e.Endpoint)
}

// leave disconnects the bot from the voice channel in this guild.
func (m *Music) leave(guildID snowflake.ID) error {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	// Leaving sends us a voice state update without a channel,
	// which makes DisGoLink destroy the player.
	return m.Client.UpdateVoiceState(ctx, guildID, nil, false, false)
}

// leaveIfAlone leaves the voice channel when nobody else is in it anymore.
func (m *Music) leaveIfAlone(guildID snowflake.ID) {
	botState, ok := m.Client.Caches.VoiceState(guildID, m.Client.ApplicationID)
	if !ok || botState.ChannelID == nil {
		return // we are not in a voice channel
	}

	for state := range m.Client.Caches.VoiceStates(guildID) {
		if state.UserID != m.Client.ApplicationID && state.ChannelID != nil && *state.ChannelID == *botState.ChannelID {
			return // someone is still listening
		}
	}

	go func() {
		if err := m.leave(guildID); err != nil {
			slog.Error("failed to leave voice channel", slog.Any("err", err))
		}
	}()
}
```

{{< /tab >}}
{{< tab name="commands.go" >}}

```go {filename="music/commands.go"}
package music

import (
	"context"
	"errors"
	"fmt"
	"regexp"
	"strings"
	"time"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/disgolink/v4/disgolink"
	"github.com/disgoorg/disgolink/v4/lavalink"
	"github.com/disgoorg/omit"
)

var urlPattern = regexp.MustCompile(`^https?://`)

// guildOnly makes a command available in servers only, never in DMs.
var guildOnly = []discord.InteractionContextType{discord.InteractionContextTypeGuild}

var Commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "play",
		Description: "Play a song or add it to the queue",
		Contexts:    guildOnly,
		Options: []discord.ApplicationCommandOption{
			discord.ApplicationCommandOptionString{
				Name:        "query",
				Description: "A link or something to search for",
				Required:    true,
			},
		},
	},
	discord.SlashCommandCreate{Name: "skip", Description: "Skip the current song", Contexts: guildOnly},
	discord.SlashCommandCreate{Name: "queue", Description: "Show the queue", Contexts: guildOnly},
	discord.SlashCommandCreate{Name: "pause", Description: "Pause or resume the music", Contexts: guildOnly},
	discord.SlashCommandCreate{
		Name:        "volume",
		Description: "Change the volume",
		Contexts:    guildOnly,
		Options: []discord.ApplicationCommandOption{
			discord.ApplicationCommandOptionInt{
				Name:        "level",
				Description: "The volume in percent",
				Required:    true,
				MinValue:    omit.Ptr(0),
				MaxValue:    omit.Ptr(200),
			},
		},
	},
	discord.SlashCommandCreate{Name: "stop", Description: "Stop the music and clear the queue", Contexts: guildOnly},
	discord.SlashCommandCreate{Name: "leave", Description: "Leave the voice channel", Contexts: guildOnly},
}

func (m *Music) onPlay(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	guildID := *e.GuildID()

	// Find the voice channel of the user who ran the command.
	voiceState, ok := m.Client.Caches.VoiceState(guildID, e.User().ID)
	if !ok || voiceState.ChannelID == nil {
		return e.CreateMessage(discord.NewMessageCreate().
			WithContent("Join a voice channel first!").
			WithEphemeral(true),
		)
	}

	// Searching can take longer than 3 seconds, so acknowledge the command first.
	if err := e.DeferCreateMessage(false); err != nil {
		return err
	}

	node := m.Lavalink.BestNode()
	if node == nil {
		return reply(e, "I'm not connected to Lavalink right now.")
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// Search on YouTube unless the user gave us a link.
	query := data.String("query")
	if !urlPattern.MatchString(query) {
		query = lavalink.SearchTypeYouTube.Apply(query) // "ytsearch:<query>"
	}

	result, err := node.Rest.LoadTracks(ctx, query)
	if err != nil {
		return reply(e, fmt.Sprintf("Something went wrong: `%s`", err))
	}

	var tracks []lavalink.Track
	switch data := result.Data.(type) {
	case lavalink.Track: // a link to a single song
		tracks = []lavalink.Track{data}
	case lavalink.Playlist: // a link to a playlist
		tracks = data.Tracks
	case lavalink.Search: // search results, we take the best match
		if len(data) > 0 {
			tracks = data[:1]
		}
	case lavalink.Exception:
		return reply(e, fmt.Sprintf("Couldn't load that: `%s`", data.Message))
	}
	if len(tracks) == 0 {
		return reply(e, "I couldn't find anything for that.")
	}

	// Join the user's voice channel (or move there).
	if err = m.Client.UpdateVoiceState(ctx, guildID, voiceState.ChannelID, false, true); err != nil {
		return reply(e, fmt.Sprintf("Couldn't join your voice channel: `%s`", err))
	}

	channelID := e.Channel().ID()
	player := m.Lavalink.PlayerOnNode(node, guildID)

	// Something is playing already: add everything to the queue.
	if player.Track != nil {
		m.Queues.Add(guildID, channelID, tracks...)
		if len(tracks) == 1 {
			return reply(e, fmt.Sprintf("Added **%s** to the queue.", tracks[0].Info.Title))
		}
		return reply(e, fmt.Sprintf("Added %d songs to the queue.", len(tracks)))
	}

	// Nothing is playing: play the first track and queue the rest.
	m.Queues.Add(guildID, channelID, tracks[1:]...)
	if err = player.Update(ctx, disgolink.WithTrack(tracks[0])); err != nil {
		return reply(e, fmt.Sprintf("Couldn't play that: `%s`", err))
	}
	return reply(e, fmt.Sprintf("Playing **%s**.", tracks[0].Info.Title))
}

func (m *Music) onSkip(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	next, err := m.skip(ctx, *e.GuildID())
	if errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	if next == nil {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Skipped. The queue is empty now."))
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContentf("Skipped. Up next: **%s**", next.Info.Title))
}

func (m *Music) onQueue(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	guildID := *e.GuildID()

	var sb strings.Builder
	if player := m.Lavalink.ExistingPlayer(guildID); player != nil && player.Track != nil {
		fmt.Fprintf(&sb, "**Now playing:** %s (%s / %s)\n\n", player.Track.Info.Title, player.Position(), player.Track.Info.Length)
	}

	tracks := m.Queues.Tracks(guildID)
	if len(tracks) == 0 {
		sb.WriteString("The queue is empty.")
	}
	for i, track := range tracks {
		if i == 10 {
			fmt.Fprintf(&sb, "...and %d more", len(tracks)-10)
			break
		}
		fmt.Fprintf(&sb, "%d. %s (%s)\n", i+1, track.Info.Title, track.Info.Length)
	}

	return e.CreateMessage(discord.NewMessageCreate().WithEmbeds(
		discord.NewEmbed().
			WithTitle("Queue").
			WithDescription(sb.String()).
			WithColor(0x5865F2),
	))
}

func (m *Music) onPause(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	paused, err := m.togglePause(ctx, *e.GuildID())
	if errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	if paused {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Paused."))
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContent("Resumed."))
}

func (m *Music) onVolume(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	player := m.Lavalink.ExistingPlayer(*e.GuildID())
	if player == nil {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	volume := data.Int("level")
	if err := player.Update(ctx, disgolink.WithVolume(volume)); err != nil {
		return err
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContentf("Volume set to %d%%.", volume))
}

func (m *Music) onStop(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	err := m.stop(ctx, *e.GuildID())
	if errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContent("Stopped the music and cleared the queue."))
}

func (m *Music) onLeave(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	if err := m.leave(*e.GuildID()); err != nil {
		return err
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContent("Bye! 👋"))
}

func (m *Music) onPauseButton(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	paused, err := m.togglePause(ctx, *e.GuildID())
	if errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	// Swap the "Pause" button for a "Resume" button (or back).
	return e.UpdateMessage(discord.NewMessageUpdate().WithComponents(playerButtons(paused)...))
}

func (m *Music) onSkipButton(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	if _, err := m.skip(ctx, *e.GuildID()); errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	// This song is over: remove the buttons. The next song gets its own message.
	return e.UpdateMessage(discord.NewMessageUpdate().
		WithContentf("Skipped by %s", e.User().Mention()).
		ClearComponents(),
	)
}

func (m *Music) onStopButton(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	if err := m.stop(ctx, *e.GuildID()); errors.Is(err, errNothingPlaying) {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	} else if err != nil {
		return err
	}
	return e.UpdateMessage(discord.NewMessageUpdate().
		WithContentf("Stopped by %s", e.User().Mention()).
		ClearComponents(),
	)
}

// reply edits our deferred "Bot is thinking..." response.
func reply(e *handler.CommandEvent, content string) error {
	_, err := e.UpdateInteractionResponse(discord.NewMessageUpdate().WithContent(content))
	return err
}
```

{{< /tab >}}
{{< tab name="player.go" >}}

```go {filename="music/player.go"}
package music

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"time"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgolink/v4/disgolink"
	"github.com/disgoorg/disgolink/v4/lavalink"
	"github.com/disgoorg/snowflake/v2"
)

var errNothingPlaying = errors.New("nothing is playing")

// togglePause pauses or resumes the player and returns whether it is paused now.
func (m *Music) togglePause(ctx context.Context, guildID snowflake.ID) (bool, error) {
	player := m.Lavalink.ExistingPlayer(guildID)
	if player == nil || player.Track == nil {
		return false, errNothingPlaying
	}
	if err := player.Update(ctx, disgolink.WithPaused(!player.Paused)); err != nil {
		return false, err
	}
	return player.Paused, nil
}

// skip plays the next track in the queue. If the queue is empty, it stops the
// player and returns nil.
func (m *Music) skip(ctx context.Context, guildID snowflake.ID) (*lavalink.Track, error) {
	player := m.Lavalink.ExistingPlayer(guildID)
	if player == nil || player.Track == nil {
		return nil, errNothingPlaying
	}
	next, ok := m.Queues.Next(guildID)
	if !ok {
		return nil, player.Update(ctx, disgolink.WithNullTrack())
	}
	return &next, player.Update(ctx, disgolink.WithTrack(next))
}

// stop clears the queue and stops the player.
func (m *Music) stop(ctx context.Context, guildID snowflake.ID) error {
	player := m.Lavalink.ExistingPlayer(guildID)
	if player == nil || player.Track == nil {
		return errNothingPlaying
	}
	m.Queues.Clear(guildID)
	return player.Update(ctx, disgolink.WithNullTrack())
}

// onTrackStart posts a "now playing" message with buttons.
func (m *Music) onTrackStart(event *disgolink.PlayerTrackStartEvent) {
	channelID := m.Queues.ChannelID(event.GuildID)
	if channelID == 0 {
		return
	}

	// Lavalink events are delivered one after another, so don't block here
	// while we talk to Discord.
	go func() {
		_, err := m.Client.Rest.CreateMessage(channelID, discord.NewMessageCreate().
			WithEmbeds(nowPlayingEmbed(event.Track)).
			WithComponents(playerButtons(false)...),
		)
		if err != nil {
			slog.Error("failed to send now playing message", slog.Any("err", err))
		}
	}()
}

// onTrackEnd starts the next track when the current one finished.
func (m *Music) onTrackEnd(event *disgolink.PlayerTrackEndEvent) {
	// Only continue if the track ended by itself (finished or failed to load).
	// When we skip or stop, our own code already decided what happens next.
	if !event.Reason.MayStartNext() {
		return
	}

	next, ok := m.Queues.Next(event.GuildID)
	if !ok {
		// The queue is empty: leave the voice channel (optional).
		go func() {
			if err := m.leave(event.GuildID); err != nil {
				slog.Error("failed to leave voice channel", slog.Any("err", err))
			}
		}()
		return
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err := event.Player.Update(ctx, disgolink.WithTrack(next)); err != nil {
		slog.Error("failed to play next track", slog.Any("err", err))
	}
}

func nowPlayingEmbed(track lavalink.Track) discord.Embed {
	title := track.Info.Title
	if track.Info.URI != nil {
		title = fmt.Sprintf("[%s](%s)", track.Info.Title, *track.Info.URI)
	}

	length := track.Info.Length.String()
	if track.Info.IsStream {
		length = "Live"
	}

	embed := discord.NewEmbed().
		WithTitle("Now playing").
		WithDescription(title).
		WithColor(0x5865F2).
		AddField("Artist", track.Info.Author, true).
		AddField("Length", length, true)
	if track.Info.ArtworkURL != nil {
		embed = embed.WithThumbnail(*track.Info.ArtworkURL)
	}
	return embed
}

func playerButtons(paused bool) []discord.LayoutComponent {
	pauseLabel := "Pause"
	if paused {
		pauseLabel = "Resume"
	}
	return []discord.LayoutComponent{
		discord.NewActionRow(
			discord.NewSecondaryButton(pauseLabel, "/music/pause"),
			discord.NewPrimaryButton("Skip", "/music/skip"),
			discord.NewDangerButton("Stop", "/music/stop"),
		),
	}
}
```

{{< /tab >}}
{{< tab name="queue.go" >}}

```go {filename="music/queue.go"}
package music

import (
	"sync"

	"github.com/disgoorg/disgolink/v4/lavalink"
	"github.com/disgoorg/snowflake/v2"
)

// Queue holds the upcoming tracks of one guild.
type Queue struct {
	Tracks    []lavalink.Track
	ChannelID snowflake.ID // where we post "now playing" messages
}

// Queues holds one Queue per guild. Commands and Lavalink events run in
// different goroutines, so every access is protected by a mutex.
type Queues struct {
	mu     sync.Mutex
	queues map[snowflake.ID]*Queue
}

func NewQueues() *Queues {
	return &Queues{queues: make(map[snowflake.ID]*Queue)}
}

// Add appends tracks to the guild's queue and remembers the text channel.
func (q *Queues) Add(guildID snowflake.ID, channelID snowflake.ID, tracks ...lavalink.Track) {
	q.mu.Lock()
	defer q.mu.Unlock()

	queue, ok := q.queues[guildID]
	if !ok {
		queue = &Queue{}
		q.queues[guildID] = queue
	}
	queue.ChannelID = channelID
	queue.Tracks = append(queue.Tracks, tracks...)
}

// Next removes the first track from the queue and returns it.
func (q *Queues) Next(guildID snowflake.ID) (lavalink.Track, bool) {
	q.mu.Lock()
	defer q.mu.Unlock()

	queue, ok := q.queues[guildID]
	if !ok || len(queue.Tracks) == 0 {
		return lavalink.Track{}, false
	}
	next := queue.Tracks[0]
	queue.Tracks = queue.Tracks[1:]
	return next, true
}

// Tracks returns a copy of the upcoming tracks.
func (q *Queues) Tracks(guildID snowflake.ID) []lavalink.Track {
	q.mu.Lock()
	defer q.mu.Unlock()

	queue, ok := q.queues[guildID]
	if !ok {
		return nil
	}
	return append([]lavalink.Track(nil), queue.Tracks...)
}

// ChannelID returns the text channel for "now playing" messages, or 0.
func (q *Queues) ChannelID(guildID snowflake.ID) snowflake.ID {
	q.mu.Lock()
	defer q.mu.Unlock()

	if queue, ok := q.queues[guildID]; ok {
		return queue.ChannelID
	}
	return 0
}

// Clear removes the guild's queue.
func (q *Queues) Clear(guildID snowflake.ID) {
	q.mu.Lock()
	defer q.mu.Unlock()

	delete(q.queues, guildID)
}
```

{{< /tab >}}
{{< /tabs >}}

## Ideas to extend it

Congratulations, you built a music bot! 🎉 Here are some ideas for what to add next:

- **Filters:** a `/bassboost` or `/nightcore` command with Lavalink's audio [filters](/docs/disgolink/filters).
- **Seek:** a `/seek 1:30` command with `disgolink.WithPosition`. See [Players](/docs/disgolink/players).
- **Repeat and shuffle:** repeat the current song or the whole queue. The [Events docs](/docs/disgolink/events#auto-playing-the-next-track) show a queue with repeat modes.
- **Let Lavalink manage the queue:** the [LavaQueue plugin](/docs/disgolink/plugins/lavaqueue) keeps the queue on the Lavalink server, so you don't need `queue.go` or `onTrackEnd` at all.
- **Spotify, Apple Music and Deezer:** the [LavaSrc plugin](/docs/disgolink/plugins/lavasrc) lets your users paste links from these services.
- **Autocomplete:** suggest search results while the user types the `/play` query. See [Application Commands](/docs/disgo/application-commands).

For a bigger example with seek, shuffle, queue modes and bass boost, have a look at the [DisGoLink example bot](https://github.com/disgoorg/disgolink/tree/v4/_examples/disgo).

Our bot has grown quite a bit by now. In the next chapter, we'll look at how to structure a bigger bot project.
