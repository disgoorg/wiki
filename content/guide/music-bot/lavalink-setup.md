---
title: Setting up Lavalink
linkTitle: Lavalink Setup
description: Run a Lavalink server next to your bot and get your project ready for music.
prev: guide/building-features/feedback-form
next: guide/music-bot/playing-music
weight: 1
---

Let's teach `awesome-discord-bot` to play music! Over the next three chapters you'll add `/play`, a queue, and a "now playing" message with buttons. Before we write any Go code, we need one more program running next to our bot: **Lavalink**.

{{< callout type="info" >}}
This guide adds music step by step to the bot you built in [Setting up your bot](/guide/disgo-bot/setting-up-your-bot/project-setup). If you'd rather see the whole thing at once, [DisGoLink Getting Started](/docs/disgolink/getting-started) builds a similar music bot in a single file.
{{< /callout >}}

## What is Lavalink?

Playing music in a voice channel is surprisingly hard work. Your bot would have to find the song, download it, decode it, re-encode it as [Opus](https://opus-codec.org/) and stream it to Discord's voice servers, 50 packets per second, for every server it plays in at the same time.

[Lavalink](https://lavalink.dev) is a standalone server that does all of that for you. Your bot only tells it *what* to play, and Lavalink takes care of the audio:

- It **searches and loads** songs from YouTube, SoundCloud, Bandcamp, Twitch, plain HTTP links and more.
- It **streams the audio** straight to Discord. The audio never passes through your bot, so your bot stays small and fast.
- It runs **separately** from your bot, so the heavy audio work doesn't slow your bot down. Bigger bots simply run several Lavalink servers.

That's why almost every music bot uses Lavalink, no matter what language it's written in. To talk to Lavalink from Go, we use [DisGoLink](/docs/disgolink/), the Lavalink client made by the DisGo team.

Here is how the pieces fit together:

1. A user runs `/play` in Discord.
2. Our bot asks Lavalink to search for the song.
3. Our bot joins the user's voice channel. Discord sends our bot the voice connection details, and we pass them on to Lavalink.
4. Our bot tells Lavalink which song to play, and Lavalink streams it to Discord.

{{< callout type="info" >}}
Lavalink is written in Java, but you don't need to know any Java. You only run it, and with Docker you don't even have to install Java.
{{< /callout >}}

## Running Lavalink

Setting up Lavalink is covered by the official Lavalink documentation, so follow it there:

- [Getting started](https://lavalink.dev/getting-started/index.html): download `Lavalink.jar` and run it with Java 17+
- [Docker](https://lavalink.dev/getting-started/docker.html): run the official `ghcr.io/lavalink-devs/lavalink:4` image, the easiest option on your own computer
- [Configuration](https://lavalink.dev/configuration/index.html): everything you can put in `application.yml`

For this guide you need three things from that setup:

- **Lavalink v4**, the version DisGoLink v4 talks to. We assume it runs on your computer on the default port, `localhost:2333`.
- **The password** you set as `lavalink.server.password` in `application.yml`. Our bot sends it to connect. The examples use `youshallnotpass`, which is fine on your own computer, but pick a real password as soon as Lavalink runs anywhere else.
- **The [youtube-source](https://github.com/lavalink-devs/youtube-source) plugin**, if you want to play YouTube. YouTube support was removed from Lavalink's core, and its README shows the lines to add to `application.yml`. Without it, YouTube searches and links fail, but SoundCloud (`scsearch:`) still works.

{{< callout type="warning" >}}
YouTube changes its site often, and when it does, YouTube playback breaks until the plugin is updated. If YouTube songs stop working one day, update the plugin version first. SoundCloud is a good way to check whether the rest of your setup works.
{{< /callout >}}

## Checking that Lavalink works

Let's ask Lavalink for its version. Every request needs the password in the `Authorization` header:

{{< tabs >}}
  {{< tab name="Linux / macOS" >}}

  ```sh
  curl -H "Authorization: youshallnotpass" http://localhost:2333/version
  ```

  {{< /tab >}}

  {{< tab name="Windows" >}}

  ```powershell
  curl.exe -H "Authorization: youshallnotpass" http://localhost:2333/version
  ```

  {{< /tab >}}
{{< /tabs >}}

If it works, Lavalink answers with its version number, starting with `4.`. If you get `401 Unauthorized`, the password doesn't match the one in `application.yml`. If the connection is refused, Lavalink isn't running yet: check its logs.

## Adding the Lavalink settings to your bot

Our bot needs to know where Lavalink is and what the password is. Just like the bot token, these go into our config file. Add a new `[lavalink]` section to `config.toml`:

```toml {filename="config.toml", hl_lines=["7-11"]}
[bot]
# Your bot token from the Discord Developer Portal. Keep it secret!
token = "your-bot-token"
# The ID of the server you test your bot in. No quotes: IDs are numbers.
guild_id = 123456789012345678

[lavalink]
# Host and port of your Lavalink server, without http://
address = "localhost:2333"
# The password from Lavalink's application.yml
password = "youshallnotpass"
```

| Key | Value |
| --- | --- |
| `address` | Host and port of your Lavalink server, **without** `http://`. Locally that's `localhost:2333`. |
| `password` | The `password` from your `application.yml`. |

Add the same section to `config.example.toml` too, so everyone who clones your project knows it exists. The default password isn't a secret, so you can copy the section as it is.

If you added other sections in earlier chapters, like `[feedback]`, keep them. The order of the sections doesn't matter.

Now teach `config.go` about the new section. Add a `Lavalink` field to `Config` (keep fields you added in earlier chapters, like `Feedback`) and a new `LavalinkConfig` struct:

```go {filename="config.go", hl_lines=[3, 11, 12, 13, 14]}
type Config struct {
	Bot      BotConfig      `toml:"bot"`
	Lavalink LavalinkConfig `toml:"lavalink"`
}

type BotConfig struct {
	Token   string       `toml:"token"`
	GuildID snowflake.ID `toml:"guild_id"`
}

type LavalinkConfig struct {
	Address  string `toml:"address"`
	Password string `toml:"password"`
}
```

`LoadConfig` stays the same. Because it decodes with `DisallowUnknownFields`, forgetting this step makes your bot stop at startup with an error about fields that are missing in the target struct, instead of silently ignoring your `[lavalink]` section.

## Installing DisGoLink

Finally, add DisGoLink to your project. Run this in your `awesome-discord-bot` folder:

```sh
go get github.com/disgoorg/disgolink/v4
```

DisGoLink comes with two packages that we'll use a lot:

- [`disgolink`](https://pkg.go.dev/github.com/disgoorg/disgolink/v4/disgolink) is the client. It connects to Lavalink and controls the players.
- [`lavalink`](https://pkg.go.dev/github.com/disgoorg/disgolink/v4/lavalink) contains Lavalink's data types, like tracks and search results.

That's all the setup. In the next chapter, our bot joins a voice channel and plays its first song.

## See also

- [DisGoLink overview](/docs/disgolink/) with more about Lavalink and its requirements
- [Nodes](/docs/disgolink/nodes) for running more than one Lavalink server
- The [Lavalink documentation](https://lavalink.dev) for all configuration options
