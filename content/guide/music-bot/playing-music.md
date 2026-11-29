---
title: Playing Music
description: Connect your bot to Lavalink, join a voice channel and play a song with /play.
prev: guide/music-bot/lavalink-setup
next: guide/music-bot/queue-and-controls
weight: 2
---

Lavalink is running, so let's make some noise! In this chapter we'll connect our bot to Lavalink and add three commands:

- `/play <query>` joins your voice channel and plays a song, either from a link or by searching YouTube.
- `/stop` stops the music.
- `/leave` makes the bot leave the voice channel.

All music code goes into a new `music` package, so `main.go` stays tidy, just like we did with the [`commands` package](/guide/disgo-bot/setting-up-your-bot/slash-commands#creating-a-commands-directory).

## How it works

Before we write code, it helps to know who talks to whom. Our bot has two jobs:

1. **Join the voice channel.** Joining happens through Discord's gateway, with `client.UpdateVoiceState`. Discord then sends our bot two events with the details of the voice connection: `GuildVoiceStateUpdate` (with a *session ID*) and `VoiceServerUpdate` (with a *token* and an *endpoint*). Our bot doesn't connect to the voice server itself. It **forwards both events to DisGoLink**, and Lavalink uses them to connect to Discord.
2. **Tell Lavalink what to play.** Each server (guild) gets its own **player** in Lavalink. We load a song (a **track**) and tell the player to play it.

{{< callout type="info" >}}
The forwarding part is the one people forget most often. If your bot joins the channel but stays silent, the voice events are usually not reaching DisGoLink.
{{< /callout >}}

{{% steps %}}

### Enable the voice states intent and cache

Open `main.go`. We need two new things when we create the client:

- the `GuildVoiceStates` [intent](/docs/disgo/gateway), so Discord sends us voice events at all, and
- the voice state [cache](/docs/disgo/cache), so we can look up which voice channel a user is in. DisGo caches nothing by default, so we turn it on with `cache.FlagVoiceStates`.

```go {filename="main.go", hl_lines=[7, 10, 11, 12, 13]}
	client, err := disgo.New(cfg.Bot.Token,
		bot.WithGatewayConfigOpts(
			gateway.WithIntents(
				gateway.IntentGuilds,
				gateway.IntentGuildMessages,
				gateway.IntentDirectMessages,
				gateway.IntentGuildVoiceStates,
			),
		),
		// Cache voice states, so we know which voice channel a user is in
		bot.WithCacheConfigOpts(
			cache.WithCaches(cache.FlagVoiceStates),
		),
		// ... the rest stays the same
```

Add `"github.com/disgoorg/disgo/cache"` to your imports. `GuildVoiceStates` is not a privileged intent, so there's nothing to enable in the developer portal.

{{< callout type="info" >}}
If you followed the [Building Features](/guide/building-features/moderation) chapters, your bot already has more intents and a `cache.WithCaches(...)` call. Keep all of them, and just add `gateway.IntentGuildVoiceStates` to your intents and `cache.FlagVoiceStates` to your existing `cache.WithCaches(...)` call.
{{< /callout >}}

### Create the music package

Make a new folder called `music` in your project, and add a file `music.go` to it:

```go {filename="music/music.go"}
package music

import (
	"context"
	"log/slog"

	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/disgo/handler/middleware"
	"github.com/disgoorg/disgolink/v4/disgolink"
)

// Music holds everything our music feature needs.
type Music struct {
	Client   *bot.Client
	Lavalink *disgolink.Client
}

// New creates the DisGoLink client, listens to the voice events DisGoLink
// needs and registers the music commands on the router.
func New(client *bot.Client, r handler.Router) *Music {
	m := &Music{
		Client: client,
	}

	// For bots, the user ID is the same as the application ID.
	m.Lavalink = disgolink.New(client.ApplicationID)

	client.AddEventListeners(
		bot.NewListenerFunc(m.onVoiceStateUpdate),
		bot.NewListenerFunc(m.onVoiceServerUpdate),
	)

	r.Group(func(r handler.Router) {
		// Talking to Lavalink takes a moment, so run these handlers in their
		// own goroutine instead of blocking all other Discord events.
		r.Use(middleware.Go)

		r.SlashCommand("/play", m.onPlay)
		r.SlashCommand("/stop", m.onStop)
		r.SlashCommand("/leave", m.onLeave)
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
```

Let's go through it:

- The `Music` struct keeps the DisGo client and the DisGoLink client together, so every command handler can use both.
- `disgolink.New` creates the DisGoLink client. It needs our bot's **user ID**, and for bots that's the same as the application ID, which DisGo already knows from the token.
- `client.AddEventListeners` adds event listeners to an existing client. We use it for the two voice events, which we'll handle in the next step. `bot.NewListenerFunc` turns a function into a listener, like `bot.WithEventListenerFunc` does when you create the client.
- `r.Group` adds a group of routes to our [handler](/docs/disgo/handler). The [`middleware.Go`](https://pkg.go.dev/github.com/disgoorg/disgo/handler/middleware#Go) middleware runs every handler in this group in its own goroutine. That's important: DisGo handles events one after another, and searching for a song can take a few seconds. Without `middleware.Go`, your bot would ignore every other event (including the voice events we need!) while it waits for Lavalink.
- A Lavalink server is called a **node**. `AddNode` connects to one, and `Rest.Version` asks for its version, just like our `curl` command in the [last chapter](/guide/music-bot/lavalink-setup#checking-that-lavalink-works).

{{< callout type="warning" >}}
`AddNode` **blocks** until it's connected, and if Lavalink isn't reachable, it keeps retrying until the context is cancelled. Always give it a context with a timeout, or your bot hangs forever when Lavalink is down.
{{< /callout >}}

### Forward the voice events

Add these two functions to `music/music.go`:

```go {filename="music/music.go"}
func (m *Music) onVoiceStateUpdate(e *events.GuildVoiceStateUpdate) {
	// Only our own voice state matters to Lavalink.
	if e.VoiceState.UserID != m.Client.ApplicationID {
		return
	}

	// We left the voice channel and have no player: nothing to clean up.
	if e.VoiceState.ChannelID == nil && m.Lavalink.ExistingPlayer(e.VoiceState.GuildID) == nil {
		return
	}

	m.Lavalink.OnVoiceStateUpdate(context.TODO(), e.VoiceState.GuildID, e.VoiceState.ChannelID, e.VoiceState.SessionID)
}

func (m *Music) onVoiceServerUpdate(e *events.VoiceServerUpdate) {
	// A nil endpoint means the voice server went away. Discord sends a new update soon.
	if e.Endpoint == nil {
		return
	}
	m.Lavalink.OnVoiceServerUpdate(context.TODO(), e.GuildID, e.Token, *e.Endpoint)
}
```

With the `GuildVoiceStates` intent, our bot receives a `GuildVoiceStateUpdate` whenever **anyone** joins, leaves or mutes in a voice channel. Lavalink only cares about **our bot's own** voice state, so we skip everybody else's. Forwarding other users' voice states would confuse the player.

When our bot leaves a channel, `ChannelID` is `nil`. DisGoLink then destroys the guild's player for us, so we never have to clean up players by hand.

### Write the commands

Create a second file, `music/commands.go`, for the command definitions and handlers:

```go {filename="music/commands.go"}
package music

import (
	"context"
	"fmt"
	"regexp"
	"time"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/disgolink/v4/disgolink"
	"github.com/disgoorg/disgolink/v4/lavalink"
)

var urlPattern = regexp.MustCompile(`^https?://`)

// guildOnly makes a command available in servers only, never in DMs.
var guildOnly = []discord.InteractionContextType{discord.InteractionContextTypeGuild}

var Commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "play",
		Description: "Play a song",
		Contexts:    guildOnly,
		Options: []discord.ApplicationCommandOption{
			discord.ApplicationCommandOptionString{
				Name:        "query",
				Description: "A link or something to search for",
				Required:    true,
			},
		},
	},
	discord.SlashCommandCreate{Name: "stop", Description: "Stop the music", Contexts: guildOnly},
	discord.SlashCommandCreate{Name: "leave", Description: "Leave the voice channel", Contexts: guildOnly},
}
```

Music only makes sense in a server, so `Contexts: guildOnly` hides our commands in DMs. That's also why we can safely use `*e.GuildID()` in the handlers below: in a DM it would be `nil`. The `query` option is a required string, so Discord makes sure the user types something.

### The /play command

This is the biggest handler, so let's build it in pieces. Add it to `music/commands.go`.

First, we find out where the user is. The voice state cache we enabled in step 1 knows which channel every user is in:

```go {filename="music/commands.go"}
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
```

Next, we **defer** the response. Discord gives us only [3 seconds](/docs/disgo/interactions#deferring) to answer an interaction, and searching can take longer. Deferring shows "*Bot is thinking...*" and gives us 15 minutes to edit the response:

```go {filename="music/commands.go"}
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
```

`BestNode` returns the least busy connected Lavalink node. We only have one, but it's `nil` while Lavalink is unreachable, so we check it. `reply` is a small helper we'll write at the end.

Now we load the song. Lavalink understands links directly. For everything else we add a **search prefix**: `ytsearch:never gonna give you up` searches YouTube. `lavalink.SearchTypeYouTube.Apply` builds that string for us (there's also `SearchTypeSoundCloud` for `scsearch:` and `SearchTypeYouTubeMusic` for `ytmsearch:`):

```go {filename="music/commands.go"}
	// Search on YouTube unless the user gave us a link.
	query := data.String("query")
	if !urlPattern.MatchString(query) {
		query = lavalink.SearchTypeYouTube.Apply(query) // "ytsearch:<query>"
	}

	result, err := node.Rest.LoadTracks(ctx, query)
	if err != nil {
		return reply(e, fmt.Sprintf("Something went wrong: `%s`", err))
	}
```

`LoadTracks` can return five kinds of results, so we check which one we got:

```go {filename="music/commands.go"}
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
```

The fifth result type, `lavalink.Empty`, means nothing was found. It leaves `tracks` empty, so the check at the end covers it. You can read more about the result types in the [DisGoLink getting started docs](/docs/disgolink/getting-started#load-tracks-in-play).

Finally, we join the user's voice channel and play the first track:

```go {filename="music/commands.go"}
	// Join the user's voice channel (or move there).
	if err = m.Client.UpdateVoiceState(ctx, guildID, voiceState.ChannelID, false, true); err != nil {
		return reply(e, fmt.Sprintf("Couldn't join your voice channel: `%s`", err))
	}

	// Get (or create) the player for this guild and play the first track.
	player := m.Lavalink.PlayerOnNode(node, guildID)
	if err = player.Update(ctx, disgolink.WithTrack(tracks[0])); err != nil {
		return reply(e, fmt.Sprintf("Couldn't play that: `%s`", err))
	}
	return reply(e, fmt.Sprintf("Playing **%s**.", tracks[0].Info.Title))
}
```

A few things to note:

- The last two arguments of `UpdateVoiceState` are *self mute* and *self deaf*. Music bots usually deafen themselves (`true`), because they never need to hear anyone.
- We don't have to wait until the voice connection is ready. Lavalink starts playing as soon as the voice events from the previous step arrive.
- `PlayerOnNode` returns the guild's player, and creates one on our node if there is none yet. Every change to a player goes through `player.Update` with options like `disgolink.WithTrack`. The [Players docs](/docs/disgolink/players) list all of them.
- For now, `/play` simply replaces whatever is playing, and from a playlist we only play the first song. We'll fix both with a queue in the [next chapter](/guide/music-bot/queue-and-controls).

### /stop, /leave and the reply helper

Add the remaining handlers to `music/commands.go`:

```go {filename="music/commands.go"}
func (m *Music) onStop(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	player := m.Lavalink.ExistingPlayer(*e.GuildID())
	if player == nil {
		return e.CreateMessage(discord.NewMessageCreate().WithContent("Nothing is playing.").WithEphemeral(true))
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	if err := player.Update(ctx, disgolink.WithNullTrack()); err != nil {
		return err
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContent("Stopped the music."))
}

func (m *Music) onLeave(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// Leaving sends us a voice state update without a channel,
	// which makes DisGoLink destroy the player.
	if err := m.Client.UpdateVoiceState(ctx, *e.GuildID(), nil, false, false); err != nil {
		return err
	}
	return e.CreateMessage(discord.NewMessageCreate().WithContent("Bye! 👋"))
}

// reply edits our deferred "Bot is thinking..." response.
func reply(e *handler.CommandEvent, content string) error {
	_, err := e.UpdateInteractionResponse(discord.NewMessageUpdate().WithContent(content))
	return err
}
```

- `ExistingPlayer` returns `nil` if there is no player. Unlike `PlayerOnNode`, it never creates one, which is what we want in commands that only make sense while music is playing.
- `disgolink.WithNullTrack()` stops the current track. The bot stays in the voice channel.
- To leave, we call `UpdateVoiceState` with a `nil` channel. Discord sends us a voice state update without a channel, our listener forwards it, and DisGoLink cleans up the player.
- `reply` edits the deferred response from `/play` with `UpdateInteractionResponse`. After deferring, you can't use `CreateMessage` anymore, because the interaction already has a response.

### Wire it up in main.go

Back in `main.go`, two more changes:

1. Create the music feature with `music.New(client, h)` right after creating the client, and register `music.Commands` together with our other commands.
2. Connect to Lavalink with the address and password from `cfg.Lavalink` after opening the gateway, and close the connection on exit.

Here's the whole file, starting from the `main.go` of the [Slash Commands](/guide/disgo-bot/setting-up-your-bot/slash-commands) chapter. If you added more commands, components, intents or cache flags in earlier chapters, keep them, and only add the highlighted lines:

```go {filename="main.go", hl_lines=["9", "15", "22", "48", "51-54", "66-67", "70", "88-94"]}
package main

import (
	"context"
	"flag"
	"fmt"
	"os"
	"os/signal"
	"slices"
	"syscall"
	"time"

	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/cache"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/gateway"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/snowflake/v2"

	"awesome-discord-bot/commands"
	"awesome-discord-bot/music"
)

func main() {
	configPath := flag.String("config", "config.toml", "path to the config file")
	flag.Parse()

	cfg, err := LoadConfig(*configPath)
	if err != nil {
		panic(err)
	}

	// Create a new handler and register our command handlers
	h := handler.New()
	h.SlashCommand("/ping", commands.PingCommandHandler)
	// ... your other commands and components

	// Create a new client instance
	client, err := disgo.New(cfg.Bot.Token,
		// Set gateway configuration options
		bot.WithGatewayConfigOpts(
			// Set enabled intents
			gateway.WithIntents(
				gateway.IntentGuilds,
				gateway.IntentGuildMessages,
				gateway.IntentDirectMessages,
				gateway.IntentGuildVoiceStates,
			),
		),
		// Cache voice states, so we know which voice channel a user is in
		bot.WithCacheConfigOpts(
			cache.WithCaches(cache.FlagVoiceStates),
		),
		// Listen to the Ready event in order to know when the bot is connected
		bot.WithEventListenerFunc(func(e *events.Ready) {
			fmt.Println("Bot is connected as", e.User.Username)
		}),
		// Route interactions to our handler
		bot.WithEventListeners(h),
	)
	if err != nil {
		panic(err)
	}

	// Set up the music feature: DisGoLink client, voice events and commands
	m := music.New(client, h)

	// Register our commands in our test guild
	if err = handler.SyncCommands(client, slices.Concat(commands.Commands, music.Commands), []snowflake.ID{cfg.Bot.GuildID}); err != nil {
		panic(err)
	}

	// Ensure we close the client on exit
	defer func() {
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		client.Close(ctx)
	}()

	// Connect to the gateway
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err = client.OpenGateway(ctx); err != nil {
		panic(err)
	}

	// Connect to Lavalink
	lavalinkCtx, lavalinkCancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer lavalinkCancel()
	if err = m.Connect(lavalinkCtx, cfg.Lavalink.Address, cfg.Lavalink.Password); err != nil {
		panic(err)
	}
	defer m.Close()

	// Wait here until CTRL+C or other term signal is received.
	fmt.Println("Bot is now running. Press CTRL+C to exit.")
	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
	fmt.Println("Shutting down bot...")
}
```

- `slices.Concat` (from Go's standard library) joins our two command lists into one, because `SyncCommands` replaces **all** commands in the guild with the list we pass. If you only passed `music.Commands`, `/ping` would disappear.
- `music.New` adds its routes to `h` after the client was created. That's fine, as long as it happens before `OpenGateway`, when the first interactions can arrive.
- `m.Connect` gets the address and password from the `[lavalink]` section we added to `config.toml` in the [last chapter](/guide/music-bot/lavalink-setup#adding-the-lavalink-settings-to-your-bot). It takes them as two strings instead of the whole `LavalinkConfig`, because `LavalinkConfig` lives in package `main`, and Go doesn't let other packages import `main`.
- We connect to Lavalink **after** opening the gateway. Our bot works without Lavalink too, but here we stop with a panic if Lavalink isn't reachable within 10 seconds, so you notice right away.

{{% /steps %}}

Your project now looks like this:

{{< filetree/container >}}
  {{< filetree/folder name="awesome-discord-bot" >}}
    {{< filetree/folder name="commands" >}}
      {{< filetree/file name="commands.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/folder name="music" >}}
      {{< filetree/file name="commands.go" >}}
      {{< filetree/file name="music.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/file name="config.example.toml" >}}
    {{< filetree/file name="config.go" >}}
    {{< filetree/file name="config.toml" >}}
    {{< filetree/file name="go.mod" >}}
    {{< filetree/file name="go.sum">}}
    {{< filetree/file name="main.go" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

## Try it out

Make sure Lavalink is running and your `config.toml` has both the `[bot]` and the `[lavalink]` section, then start your bot:

```sh
go run .
```

You should see a log line with `connected to Lavalink` and the Lavalink version. Now join a voice channel in your test server and run `/play never gonna give you up`. 🎶

{{< callout type="info" >}}
**Nothing plays?** Check these first:

- **Lavalink's logs** (`docker compose logs lavalink`) usually tell you exactly what went wrong.
- **YouTube errors?** Make sure the youtube-source plugin is set up (see [Lavalink Setup](/guide/music-bot/lavalink-setup#running-lavalink)), and try a SoundCloud link to rule out YouTube problems.
- **The bot joins but stays silent?** Check that the `GuildVoiceStates` intent is enabled and that both voice listeners are registered.
- **"Join a voice channel first!" although you are in one?** Check that `cache.FlagVoiceStates` is enabled. Without it, the cache stays empty.
- **Permissions:** without Administrator, your bot needs the **Connect** and **Speak** permissions in the voice channel.
{{< /callout >}}

In the next chapter, we'll add a queue so `/play` stops interrupting the current song, plus `/skip`, `/pause`, `/volume` and a "now playing" message with buttons.

## See also

- [Players](/docs/disgolink/players): every player option, track info and the playback position
- [Handler](/docs/disgo/handler): routes, groups and middlewares
- [Caching](/docs/disgo/cache): what else DisGo can cache for you
