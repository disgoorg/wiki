---
title: Voice
weight: 16
description: Joining voice channels, sending and receiving Opus audio, and enabling DAVE end-to-end encryption with godave.
---

The [`voice`](https://pkg.go.dev/github.com/disgoorg/disgo/voice) package connects your bot to voice channels and lets it send and receive [Opus](https://opus-codec.org/) audio. It handles the voice gateway, UDP transport, transport encryption and hooks into [DAVE](https://discord.com/developers/docs/topics/voice-connections#endtoend-encryption-dave-protocol), Discord's end-to-end encryption for voice.

{{< callout type="info" >}}
**Building a music bot?** You probably don't want to deal with raw Opus frames. Use [DisGoLink](/docs/disgolink) with a [Lavalink](https://lavalink.dev) server instead: it handles YouTube/Spotify/SoundCloud sources, decoding, queueing and filters for you.
{{< /callout >}}

## Requirements

- The `gateway.IntentGuildVoiceStates` intent. Without it DisGo never receives the voice state/server updates needed to connect, and `Open` times out.
- The *Connect* (and *Speak*) permission in the channel.
- Audio encoded as **Opus, 48 kHz, stereo, 20 ms frames**. DisGo does not encode audio for you; see [Sending audio](#sending-audio).
- A DAVE implementation for end-to-end encryption, see [below](#dave-end-to-end-encryption).

## Joining and leaving

The bot client creates a voice manager automatically: `client.VoiceManager`. Create a connection for a guild and open it with a channel ID:

```go
func join(client *bot.Client, guildID, channelID snowflake.ID) (voice.Conn, error) {
	conn := client.VoiceManager.CreateConn(guildID)

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// selfMute=false, selfDeaf=false
	if err := conn.Open(ctx, channelID, false, false); err != nil {
		return nil, err
	}
	return conn, nil
}
```

`Open` sends a voice state update over the main gateway, waits for Discord's voice server info, connects to the voice gateway and sets up UDP. Don't call it inline from an event listener: it waits for gateway events that can only be processed once your listener returns. Start it in a goroutine, like the examples do with `go play(e.Client())`.

To leave, close the connection. This also tells Discord the bot left the channel:

```go
if conn := client.VoiceManager.GetConn(guildID); conn != nil {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	conn.Close(ctx)
}
```

There is one connection per guild. `Close` also removes the connection from the manager, so call `CreateConn` again before rejoining; the most reliable way to switch channels is to close and open a fresh connection. `conn.ChannelID()` returns the current channel, and `client.VoiceManager.Conns()` iterates over all connections.

## Sending audio

The simplest way is to give the connection an [`OpusFrameProvider`](https://pkg.go.dev/github.com/disgoorg/disgo/voice#OpusFrameProvider). DisGo then calls `ProvideOpusFrame()` every 20 ms, sends the frame, and manages the speaking flag and trailing silence for you:

```go
type OpusFrameProvider interface {
	ProvideOpusFrame() ([]byte, error) // return io.EOF when done
	Close()
}
```

```go
conn.SetOpusFrameProvider(myProvider)
```

`voice.NewOpusReader(r)` is a ready-made provider that reads length-prefixed frames (4-byte little-endian length, then the frame) from an `io.Reader`.

To produce Opus frames from MP3, WAV or other sources you need an encoder. Options:

- [ffmpeg-audio](https://github.com/disgoorg/ffmpeg-audio), which plays anything ffmpeg can read.
- A Go Opus binding, as in [`_examples/voice/mp3`](https://github.com/disgoorg/disgo/tree/master/_examples/voice/mp3), which decodes MP3 to PCM and encodes it with `opus.NewEncoder(48000, 2, ...)` inside a custom `OpusFrameProvider`.
- Pre-encoded files, like the DCA file used in [`_examples/voice/godave`](https://github.com/disgoorg/disgo/tree/master/_examples/voice/godave).

### Writing frames manually

You can also bypass the provider and write frames yourself. Then you're responsible for timing (one frame every 20 ms) and the speaking flag:

```go
if err := conn.SetSpeaking(ctx, voice.SpeakingFlagMicrophone); err != nil {
	return err
}
ticker := time.NewTicker(20 * time.Millisecond)
defer ticker.Stop()
for frame := range frames {
	<-ticker.C
	if _, err := conn.UDP().Write(frame); err != nil {
		return err
	}
}
// send some silence so clients don't interpolate the last frame
_, _ = conn.UDP().Write(voice.SilenceAudioFrame)
```

## Receiving audio

Set an [`OpusFrameReceiver`](https://pkg.go.dev/github.com/disgoorg/disgo/voice#OpusFrameReceiver) to get every incoming frame together with the speaking user's ID:

```go
type logReceiver struct{}

func (logReceiver) ReceiveOpusFrame(userID snowflake.ID, packet *voice.Packet) error {
	slog.Debug("opus frame", slog.String("user_id", userID.String()), slog.Int("bytes", len(packet.Opus)))
	return nil
}
func (logReceiver) CleanupUser(userID snowflake.ID) {}
func (logReceiver) Close()                          {}

// conn.SetOpusFrameReceiver(logReceiver{})
```

`voice.NewOpusWriter(w, filter)` writes received frames (length-prefixed, same format as `NewOpusReader`) to an `io.Writer`, optionally filtered by user.

For full control, read packets directly with `conn.UDP().ReadPacket()` and map their SSRC to a user with `conn.UserIDBySSRC(packet.SSRC)`. [`_examples/voice/echo`](https://github.com/disgoorg/disgo/tree/master/_examples/voice/echo) echoes a user's audio back this way. Don't combine manual reads with an `OpusFrameReceiver`.

## DAVE end-to-end encryption

DAVE is Discord's end-to-end encryption protocol for voice. Discord has been rolling it out as **mandatory** for voice channels, so a bot without a DAVE implementation may not be able to join or be heard in encrypted calls. Stage channels are not end-to-end encrypted.

DisGo itself only contains the DAVE *integration*: by default it uses `godave.NewNoopSession`, which does no end-to-end encryption. You plug in a real implementation via a session factory (`godave.SessionCreateFunc`):

```go
client, err := disgo.New(token,
	bot.WithGatewayConfigOpts(gateway.WithIntents(gateway.IntentGuilds, gateway.IntentGuildVoiceStates)),
	bot.WithVoiceManagerConfigOpts(
		voice.WithDaveSessionCreateFunc(golibdave.NewSession),
	),
)
```

### godave / golibdave

[godave](/docs/libraries/godave) ([GitHub](https://github.com/disgoorg/godave)) defines the generic DAVE interfaces (`github.com/disgoorg/godave`, already a dependency of DisGo) and provides `golibdave`, a cgo binding to Discord's official C++ [libdave](https://github.com/discord/libdave):

```sh
go get github.com/disgoorg/godave/golibdave
```

Because it uses cgo and links libdave dynamically (via `pkg-config dave`), you need:

1. A C/C++ toolchain and `CGO_ENABLED=1`.
2. **libdave installed** on the build and runtime machine. godave ships install scripts (`libdave_install.sh` for Linux/macOS/WSL, `libdave_install.ps1` for Windows) that download pre-built binaries or build from source. See the [godave README](https://github.com/disgoorg/godave#libdave-installation) for the exact version and steps; you may need to reinstall libdave when upgrading godave.

libdave logs through its own global logger (errors only by default); `voice.WithDaveSessionLogger(logger)` sets the logger for the sessions DisGo creates.

Encrypted media only flows once the DAVE session is established. When writing frames manually, wait until `conn.DAVE().Ready()` returns true, as the [godave example](https://github.com/disgoorg/disgo/tree/master/_examples/voice/godave) does.

### Pure Go alternative

If you can't use cgo, [`github.com/thomas-vilte/dave-go`](https://github.com/thomas-vilte/dave-go) is an **experimental** pure-Go DAVE implementation that plugs into the same option (see [`_examples/voice/mp3`](https://github.com/disgoorg/disgo/tree/master/_examples/voice/mp3)). It is a third-party project, so evaluate it before relying on it.

## A complete example

This bot joins a channel on startup and plays a file of length-prefixed Opus frames:

```go {filename="main.go"}
package main

import (
	"context"
	"log/slog"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/disgoorg/godave/golibdave"
	"github.com/disgoorg/snowflake/v2"

	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/gateway"
	"github.com/disgoorg/disgo/voice"
)

var (
	token     = os.Getenv("DISCORD_TOKEN")
	guildID   = snowflake.GetEnv("DISCORD_GUILD_ID")
	channelID = snowflake.GetEnv("DISCORD_CHANNEL_ID")
)

func main() {
	client, err := disgo.New(token,
		bot.WithGatewayConfigOpts(gateway.WithIntents(gateway.IntentGuilds, gateway.IntentGuildVoiceStates)),
		bot.WithVoiceManagerConfigOpts(
			voice.WithDaveSessionCreateFunc(golibdave.NewSession),
		),
		bot.WithEventListenerFunc(func(e *events.Ready) {
			go play(e.Client()) // don't block the event listener
		}),
	)
	if err != nil {
		panic(err)
	}
	defer func() {
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		client.Close(ctx) // also closes voice connections
	}()

	if err = client.OpenGateway(context.TODO()); err != nil {
		panic(err)
	}

	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
}

func play(client *bot.Client) {
	conn := client.VoiceManager.CreateConn(guildID)

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err := conn.Open(ctx, channelID, false, false); err != nil {
		slog.Error("failed to join voice channel", slog.Any("err", err))
		return
	}

	f, err := os.Open("audio.opus.bin") // length-prefixed opus frames
	if err != nil {
		slog.Error("failed to open audio", slog.Any("err", err))
		return
	}
	conn.SetOpusFrameProvider(voice.NewOpusReader(f))
}
```

## Using the voice package standalone

Without `bot.Client`, create a manager with `voice.NewManager(stateUpdateFunc, botUserID, ...)`, forward the gateway's voice state and voice server update events to `manager.HandleVoiceStateUpdate`/`HandleVoiceServerUpdate`, and send voice state updates from `stateUpdateFunc`. The bot client does all of this for you.

## See also

- [DisGoLink](/docs/disgolink): Lavalink client for music bots
- [godave](/docs/libraries/godave): DAVE bindings
- [`_examples/voice`](https://github.com/disgoorg/disgo/tree/master/_examples/voice)
- [Discord docs: Voice connections](https://discord.com/developers/docs/topics/voice-connections)
- [Go reference: voice](https://pkg.go.dev/github.com/disgoorg/disgo/voice)
