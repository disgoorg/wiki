---
title: LavaLyrics
weight: 3
description: Fetch synced or plain lyrics for the current track or any track with the LavaLyrics plugin.
---

[LavaLyrics](https://github.com/topi314/LavaLyrics) is a Lavalink server plugin that gives you a single lyrics API. Other plugins provide the actual lyrics: [LavaSrc](/docs/disgolink/plugins/lavasrc) (Spotify, Deezer, Yandex Music, YouTube/YouTube Music, …). LavaLyrics tries them in the order you configure.

The Go module [`github.com/disgoorg/lavalyrics-plugin`](https://github.com/disgoorg/lavalyrics-plugin) wraps the two lyrics endpoints.

## Install the server plugin

```yaml {filename="application.yml"}
lavalink:
  plugins:
    - dependency: "com.github.topi314.lavalyrics:lavalyrics-plugin:x.y.z"
      repository: "https://maven.lavalink.dev/releases"
      snapshot: false

plugins:
  lavalyrics:
    sources: # the order in which lyrics sources are queried
      - spotify
      - youtube
      - deezer
      - yandexMusic
```

Replace `x.y.z` with the [latest release](https://github.com/topi314/LavaLyrics/releases). Each source must also be enabled in the plugin that provides it. For example, Spotify lyrics need LavaSrc with the Spotify lyrics source configured. See the LavaSrc README.

## Install the Go module

```sh
go get github.com/disgoorg/lavalyrics-plugin
```

The package name is `lavalyrics`. It is not a `disgolink.Plugin`, so there is nothing to register.

## Lyrics of the current track

`GetCurrentTrackLyrics` asks for the lyrics of whatever the player is playing. It needs the node's REST client, the node's session ID and the guild ID:

```go
func current(ctx context.Context, player *disgolink.Player) error {
	lyrics, err := lavalyrics.GetCurrentTrackLyrics(ctx, player.Node.Rest, player.Node.Config.SessionID, player.GuildID, false)
	if err != nil {
		return err
	}
	if lyrics == nil {
		fmt.Println("no lyrics found")
		return nil
	}
	fmt.Printf("lyrics from %s (%s)\n", lyrics.SourceName, lyrics.Provider)

	if len(lyrics.Lines) == 0 {
		// plain text lyrics without timestamps
		fmt.Println(lyrics.Text)
		return nil
	}
	for _, line := range lyrics.Lines {
		fmt.Printf("[%d:%02d] %s\n", line.Timestamp.Minutes(), line.Timestamp.SecondsPart(), line.Line)
	}
	return nil
}
```

The last argument, `skipTrackSource`, skips the track's own source as a lyrics provider. For example, with `true`, a Spotify track won't use Spotify lyrics.

## Lyrics of any track

`GetLyrics` takes an encoded track instead, so you can fetch lyrics before (or without) playing it:

```go
lyrics, err := lavalyrics.GetLyrics(ctx, node.Rest, track.Encoded, true)
if err != nil {
	return err
}
if lyrics != nil {
	fmt.Println(lyrics.Text)
}
```

Both functions return `nil, nil` when no lyrics were found, and a `lavalink.Error` for server errors.

## The Lyrics type

| Field | Description |
|---|---|
| `SourceName` | The source the lyrics came from, e.g. `spotify` |
| `Provider` | The lyrics provider named by the source |
| `Text` | The full lyrics as plain text |
| `Lines` | Synced lines with `Timestamp`, `Duration`, `Line` (empty if the lyrics aren't synced) |
| `Plugin` | Extra plugin data (`lavalink.RawData`) |

## Live lyrics

Synced lines let you highlight the current line using the player's position:

```go
func currentLine(player *disgolink.Player, lyrics *lavalyrics.Lyrics) string {
	pos := player.Position()
	var current string
	for _, line := range lyrics.Lines {
		if line.Timestamp > pos {
			break
		}
		current = line.Line
	}
	return current
}
```

{{< callout type="info" >}}
The LavaLyrics **server** plugin can also push live lyrics over the websocket. You subscribe with `POST /v4/sessions/{sessionId}/players/{guildId}/lyrics/subscribe`, and it then sends `LyricsFoundEvent`, `LyricsNotFoundEvent` and `LyricsLineEvent`. The Go module doesn't wrap these yet. Until it does, call the endpoint with `node.Rest.Do` and handle the events as `*disgolink.UnknownPlayerEvent` (raw JSON in `Data`), or write a small [EventPlugin](/docs/disgolink/plugins#writing-your-own-plugin) for them.
{{< /callout >}}

{{< callout type="info" >}}
The plugin's README shows an older call signature (`GetLyrics(ctx, client.BestNode().Rest(), sessionID, guildID)`). The current functions are the ones shown on this page. In v4, `Rest` is a field.
{{< /callout >}}

## See also

- [LavaSrc](/docs/disgolink/plugins/lavasrc)
- [lavalyrics-plugin on pkg.go.dev](https://pkg.go.dev/github.com/disgoorg/lavalyrics-plugin)
- [Plugins overview](/docs/disgolink/plugins)
