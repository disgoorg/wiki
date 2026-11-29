---
title: DisGoLink
weight: 2
description: A Lavalink v4 client for Go, used to build music bots with DisGo or any other Discord library.
sidebar:
  open: true
---

[DisGoLink](https://github.com/disgoorg/disgolink) is a [Lavalink](https://lavalink.dev) client written in Go. It supports Lavalink **v4** and its plugin system. It works with any Discord library, but it fits [DisGo](/docs/disgo) best because both use the same [snowflake](/docs/libraries/snowflake) ID type.

## What is Lavalink?

Sending audio to Discord means downloading the audio, decoding it, encoding it as Opus and streaming it over a voice UDP connection. Doing that for many guilds uses a lot of CPU and bandwidth. [Lavalink](https://github.com/lavalink-devs/Lavalink) is a standalone Java server that does all of this for you. Your bot tells it *what* to play, and Lavalink does the rest.

Your bot still controls the voice connection through Discord's gateway. Lavalink only needs the voice credentials Discord sends to your bot:

```text
           (1) /play command
 Discord ─────────────────────────► your bot
    ▲  │                             │   ▲
    │  │ (3) VOICE_STATE_UPDATE      │   │ (5) events: TrackStart,
    │  │     VOICE_SERVER_UPDATE     │   │     TrackEnd, PlayerUpdate…
    │  └─────────────────────────────┤   │
    │                       (2) join │   │
    │       voice channel (gateway)  ▼   │
    │                            disgolink ──(4) REST: load tracks,
    │                                │          update player, voice info
    │                                ▼
    │    (6) Opus audio over UDP   Lavalink node
    └────────────────────────────────┘
```

1. A user runs a command.
2. Your bot joins a voice channel through the gateway (`client.UpdateVoiceState` in DisGo).
3. Discord sends your bot `VOICE_STATE_UPDATE` (session ID) and `VOICE_SERVER_UPDATE` (token and endpoint). You pass both to DisGoLink.
4. DisGoLink sends this voice info to Lavalink over REST, loads tracks, and tells the player what to play.
5. Lavalink pushes events (track started or ended, player position, stats) to DisGoLink over a websocket.
6. Lavalink connects to Discord's voice server and streams the audio.

## Requirements

- Go 1.25 or newer (DisGoLink v4's `go.mod` requires `go 1.25.0`).
- A running **Lavalink v4** server. DisGoLink v4 does not work with Lavalink v3.
- A Discord bot with the `GUILDS` and `GUILD_VOICE_STATES` intents. You also need a voice state cache so you can find a user's voice channel.

## Running a Lavalink server

DisGoLink needs a Lavalink v4 server to talk to. The official Lavalink documentation explains how to set one up:

- [Getting started](https://lavalink.dev/getting-started/index.html): download and run `Lavalink.jar` with Java 17+
- [Docker](https://lavalink.dev/getting-started/docker.html): run the official `ghcr.io/lavalink-devs/lavalink:4` image
- [systemd](https://lavalink.dev/getting-started/systemd.html): keep Lavalink running as a service on Linux
- [Configuration](https://lavalink.dev/configuration/index.html): `application.yml`, environment variables, sources and the password
- [Plugins](https://lavalink.dev/plugins.html): the server plugins you can install

The server's address (`localhost:2333` by default) and the `lavalink.server.password` from `application.yml` are the values you pass to `AddNode`.

{{< callout type="warning" >}}
**YouTube needs a plugin.** YouTube support was removed from Lavaplayer, the audio library inside Lavalink, and now lives in the [youtube-source](https://github.com/lavalink-devs/youtube-source) plugin. Without it, `ytsearch:` queries and YouTube links fail, but SoundCloud (`scsearch:`) still works. Its README shows how to add it to `application.yml`.
{{< /callout >}}

## Installation

```sh
go get github.com/disgoorg/disgolink/v4
```

DisGoLink has two packages:

| Package | Purpose |
|---|---|
| [`disgolink`](https://pkg.go.dev/github.com/disgoorg/disgolink/v4/disgolink) | The client: nodes, players, events, plugins, REST client |
| [`lavalink`](https://pkg.go.dev/github.com/disgoorg/disgolink/v4/lavalink) | Lavalink protocol types: tracks, load results, filters, messages, stats |

## Explore

{{< cards >}}
  {{< card link="getting-started" title="Getting Started" subtitle="Build a complete music bot with DisGo and DisGoLink." icon="play" >}}
  {{< card link="players" title="Players" subtitle="Play, pause, seek, volume, track info and user data." icon="music-note" >}}
  {{< card link="filters" title="Filters" subtitle="Equalizer, timescale (nightcore), karaoke, rotation and more." icon="adjustments" >}}
  {{< card link="events" title="Events" subtitle="Track start/end, exceptions, stats and auto-playing queues." icon="lightning-bolt" >}}
  {{< card link="nodes" title="Nodes" subtitle="Multiple nodes, load balancing, session resuming and the REST API." icon="server" >}}
  {{< card link="other-libraries" title="Other Libraries" subtitle="Using DisGoLink with DiscordGo, Arikawa and others." icon="switch-horizontal" >}}
  {{< card link="plugins" title="Plugins" subtitle="LavaSrc, LavaSearch, LavaLyrics, LavaQueue, SponsorBlock and writing your own." icon="puzzle" >}}
{{< /cards >}}

## See also

- [DisGoLink on GitHub](https://github.com/disgoorg/disgolink) and its [examples](https://github.com/disgoorg/disgolink/tree/v4/_examples)
- [Lavalink documentation](https://lavalink.dev)
- [Voice with DisGo](/docs/disgo/voice) if you want to send audio yourself without Lavalink
- Questions? Join the [Discord server](https://discord.gg/9tKpqXjYVC)
