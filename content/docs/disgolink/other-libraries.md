---
title: Other Libraries
weight: 6
description: Use DisGoLink with DiscordGo, Arikawa or any other Discord library.
---

DisGoLink doesn't depend on DisGo. It only needs three things from your Discord library:

1. your bot's **user ID**, for `disgolink.New`,
2. a way to **join and leave voice channels** without the library's own voice connection (Lavalink does the audio),
3. the raw **voice state update** (guild ID, channel ID, session ID) and **voice server update** (guild ID, token, endpoint) events.

DisGoLink uses [`snowflake.ID`](/docs/libraries/snowflake) (a `uint64`) from `github.com/disgoorg/snowflake/v2` for all IDs. With other libraries you convert IDs at the boundary:

| Library | ID type | Convert to `snowflake.ID` |
|---|---|---|
| [DisGo](https://github.com/disgoorg/disgo) | `snowflake.ID` | nothing to do |
| [DiscordGo](https://github.com/bwmarrin/discordgo) | `string` | `snowflake.MustParse(id)` or `snowflake.Parse(id)` |
| [Arikawa](https://github.com/diamondburned/arikawa) | `discord.Snowflake` and typed IDs (`uint64`) | `snowflake.ID(id)` |

## DiscordGo

This is based on the official [DiscordGo example](https://github.com/disgoorg/disgolink/tree/v4/_examples/discordgo).

{{% steps %}}

### Intents and state

Enable the voice states intent and `State.TrackVoice` so DiscordGo caches voice states. You need them to find the user's channel.

```go
session.State.TrackVoice = true
session.Identify.Intents = discordgo.IntentGuilds | discordgo.IntentsGuildVoiceStates
```

### Create the client after the session is open

`session.State.User` is only set after `session.Open()`:

```go
if err = session.Open(); err != nil {
	log.Fatal(err)
}
b.Lavalink = disgolink.New(snowflake.MustParse(session.State.User.ID))
```

### Forward voice events

DiscordGo uses an empty string for "no channel". Convert that to a `nil` pointer:

```go
func (b *Bot) onVoiceStateUpdate(session *discordgo.Session, event *discordgo.VoiceStateUpdate) {
	if event.UserID != session.State.User.ID {
		return
	}

	var channelID *snowflake.ID
	if event.ChannelID != "" {
		id := snowflake.MustParse(event.ChannelID)
		channelID = &id
	}
	b.Lavalink.OnVoiceStateUpdate(context.TODO(), snowflake.MustParse(event.GuildID), channelID, event.SessionID)
}

func (b *Bot) onVoiceServerUpdate(session *discordgo.Session, event *discordgo.VoiceServerUpdate) {
	b.Lavalink.OnVoiceServerUpdate(context.TODO(), snowflake.MustParse(event.GuildID), event.Token, event.Endpoint)
}
```

### Join with ChannelVoiceJoinManual

Don't use `ChannelVoiceJoin`, because it opens DiscordGo's own voice connection, which would fight with Lavalink. `ChannelVoiceJoinManual` only sends the gateway voice state update:

```go
func (b *Bot) play(guildID string, userID string, query string) error {
	voiceState, err := b.Session.State.VoiceState(guildID, userID)
	if err != nil {
		return err // user is not in a voice channel (or not cached)
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	result, err := b.Lavalink.BestNode().Rest.LoadTracks(ctx, lavalink.SearchTypeYouTube.Apply(query))
	if err != nil {
		return err
	}
	search, ok := result.Data.(lavalink.Search)
	if !ok || len(search) == 0 {
		return nil
	}

	if err = b.Session.ChannelVoiceJoinManual(guildID, voiceState.ChannelID, false, true); err != nil {
		return err
	}

	return b.Lavalink.Player(snowflake.MustParse(guildID)).Update(ctx, disgolink.WithTrack(search[0]))
}

func (b *Bot) leave(guildID string) error {
	// an empty channel ID disconnects
	return b.Session.ChannelVoiceJoinManual(guildID, "", false, false)
}
```

{{% /steps %}}

{{< details title="Full DiscordGo main.go" >}}
```go {filename="main.go"}
package main

import (
	"context"
	"log"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/bwmarrin/discordgo"
	"github.com/disgoorg/snowflake/v2"

	"github.com/disgoorg/disgolink/v4/disgolink"
	"github.com/disgoorg/disgolink/v4/lavalink"
)

type Bot struct {
	Session  *discordgo.Session
	Lavalink *disgolink.Client
}

func main() {
	b := &Bot{}

	session, err := discordgo.New("Bot " + os.Getenv("DISCORD_TOKEN"))
	if err != nil {
		log.Fatal(err)
	}
	b.Session = session

	session.State.TrackVoice = true
	session.Identify.Intents = discordgo.IntentGuilds | discordgo.IntentsGuildVoiceStates

	session.AddHandler(b.onVoiceStateUpdate)
	session.AddHandler(b.onVoiceServerUpdate)

	if err = session.Open(); err != nil {
		log.Fatal(err)
	}
	defer session.Close()

	// DiscordGo IDs are strings, disgolink uses snowflake.ID (uint64)
	b.Lavalink = disgolink.New(snowflake.MustParse(session.State.User.ID))

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if _, err = b.Lavalink.AddNode(ctx, disgolink.NodeConfig{
		Name:     "local",
		Address:  "localhost:2333",
		Password: "youshallnotpass",
	}); err != nil {
		log.Fatal(err)
	}

	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
}

func (b *Bot) onVoiceStateUpdate(session *discordgo.Session, event *discordgo.VoiceStateUpdate) {
	if event.UserID != session.State.User.ID {
		return
	}

	// an empty channel ID means the bot left the channel
	var channelID *snowflake.ID
	if event.ChannelID != "" {
		id := snowflake.MustParse(event.ChannelID)
		channelID = &id
	}
	b.Lavalink.OnVoiceStateUpdate(context.TODO(), snowflake.MustParse(event.GuildID), channelID, event.SessionID)
}

func (b *Bot) onVoiceServerUpdate(session *discordgo.Session, event *discordgo.VoiceServerUpdate) {
	b.Lavalink.OnVoiceServerUpdate(context.TODO(), snowflake.MustParse(event.GuildID), event.Token, event.Endpoint)
}

func (b *Bot) play(guildID string, userID string, query string) error {
	voiceState, err := b.Session.State.VoiceState(guildID, userID)
	if err != nil {
		return err // user is not in a voice channel (or not cached)
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	result, err := b.Lavalink.BestNode().Rest.LoadTracks(ctx, lavalink.SearchTypeYouTube.Apply(query))
	if err != nil {
		return err
	}
	search, ok := result.Data.(lavalink.Search)
	if !ok || len(search) == 0 {
		return nil
	}

	// join without DiscordGo's own voice connection: Lavalink handles the audio
	if err = b.Session.ChannelVoiceJoinManual(guildID, voiceState.ChannelID, false, true); err != nil {
		return err
	}

	return b.Lavalink.Player(snowflake.MustParse(guildID)).Update(ctx, disgolink.WithTrack(search[0]))
}

func (b *Bot) leave(guildID string) error {
	// passing an empty channel ID disconnects
	return b.Session.ChannelVoiceJoinManual(guildID, "", false, false)
}
```
{{< /details >}}

Everything else (players, filters, events, plugins) works exactly as described in the rest of these docs. Inside DisGoLink callbacks, convert back with `id.String()`, e.g. `event.GuildID.String()`.

## Arikawa and others

The pattern is the same for any library:

- **User ID:** convert your bot's user ID to `snowflake.ID`. Arikawa IDs are `uint64` underneath, so `snowflake.ID(id)` works.
- **Joining voice:** send a gateway *Update Voice State* (op 4) yourself, without starting the library's voice/UDP handler. In Arikawa that means sending a voice state update command through the gateway instead of using its `voice` package.
- **Events:** subscribe to `VOICE_STATE_UPDATE` (filter on your bot's user ID) and `VOICE_SERVER_UPDATE`, then call `OnVoiceStateUpdate` and `OnVoiceServerUpdate` with converted IDs. Pass a `nil` channel ID when the bot left.

The Arikawa method names above are not compile-checked. Check your library's docs for the exact call that sends op 4 without opening a voice connection.

## See also

- [Getting Started](/docs/disgolink/getting-started) (DisGo)
- [snowflake](/docs/libraries/snowflake)
- [DisGoLink examples](https://github.com/disgoorg/disgolink/tree/v4/_examples)
