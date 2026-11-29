---
title: LavaSrc
weight: 1
description: Play Spotify, Apple Music, Deezer and other sources with the LavaSrc plugin and read its extra track and playlist info.
---

[LavaSrc](https://github.com/topi314/LavaSrc) is a Lavalink server plugin that adds sources like Spotify, Apple Music, Deezer, Yandex Music, Tidal, Qobuz and JioSaavn. Services that don't stream audio themselves (like Spotify) are **mirrored**: LavaSrc finds the same song on another source (by ISRC or by search) and plays it from there.

Searching and loading work through the normal `LoadTracks` call, so you don't need a Go plugin to *play* LavaSrc tracks. The Go module [`github.com/disgoorg/lavasrc-plugin`](https://github.com/disgoorg/lavasrc-plugin) gives you typed structs for the extra info LavaSrc puts into `Track.PluginInfo` and `Playlist.PluginInfo`.

## Install the server plugin

```yaml {filename="application.yml"}
lavalink:
  plugins:
    - dependency: "com.github.topi314.lavasrc:lavasrc-plugin:x.y.z"
      repository: "https://maven.lavalink.dev/releases"
      snapshot: false

plugins:
  lavasrc:
    sources:
      spotify: true
      applemusic: true
      deezer: true
    spotify:
      clientId: "your client id"
      clientSecret: "your client secret"
    applemusic:
      countryCode: "US"
      mediaAPIToken: "your apple music api token"
    deezer:
      masterDecryptionKey: "your master decryption key"
      arl: "your deezer arl"
```

Replace `x.y.z` with the [latest release](https://github.com/topi314/LavaSrc/releases). Each source has more options, such as which providers to use for mirroring, playlist limits and other sources. See the [LavaSrc README](https://github.com/topi314/LavaSrc#configuration) for the full configuration.

## Install the Go module

```sh
go get github.com/disgoorg/lavasrc-plugin
```

The package name is `lavasrc`. It has no dependencies and nothing to register.

## Search prefixes

Use these like `ytsearch:`, either in the query string or with `lavalink.SearchType("spsearch").Apply(query)`:

| Prefix | Source |
|---|---|
| `spsearch:` | Spotify |
| `amsearch:` | Apple Music |
| `dzsearch:` | Deezer (`dzisrc:` looks up by ISRC) |
| `ymsearch:` | Yandex Music |
| `vksearch:` | VK Music |
| `tdsearch:` | Tidal |
| `qbsearch:` | Qobuz |
| `jssearch:` | JioSaavn |

Links work too, e.g. `https://open.spotify.com/track/...` or a Spotify playlist URL. Only enabled sources work. LavaSrc also supports ISRC and recommendation queries. See its README for the full list.

## Reading LavaSrc info

LavaSrc adds album, artist and preview info to tracks, and type and author info to playlists. Unmarshal `PluginInfo` into the `lavasrc` structs:

```go
func load(ctx context.Context, node *disgolink.Node) error {
	result, err := node.Rest.LoadTracks(ctx, "spsearch:Never Gonna Give You Up")
	if err != nil {
		return err
	}

	switch data := result.Data.(type) {
	case lavalink.Search:
		for _, track := range data {
			printTrack(track)
		}
	case lavalink.Track:
		printTrack(data)
	case lavalink.Playlist:
		var info lavasrc.PlaylistInfo
		if err = data.PluginInfo.Unmarshal(&info); err != nil {
			return err
		}
		fmt.Printf("%s %s by %s (%d tracks) %s\n", info.Type, data.Info.Name, info.Author, info.TotalTracks, info.URL)
	}
	return nil
}

func printTrack(track lavalink.Track) {
	var info lavasrc.TrackInfo
	if err := track.PluginInfo.Unmarshal(&info); err != nil {
		return
	}
	fmt.Printf("%s - %s (album: %s, preview: %t)\n", track.Info.Author, track.Info.Title, info.AlbumName, info.IsPreview)
}
```

| `lavasrc.TrackInfo` | `lavasrc.PlaylistInfo` |
|---|---|
| `AlbumName`, `AlbumURL` | `Type`: `PlaylistTypeAlbum`, `PlaylistTypePlaylist`, `PlaylistTypeArtist`, `PlaylistTypeRecommendations` |
| `ArtistURL`, `ArtistArtworkURL` | `URL`, `ArtworkURL` |
| `PreviewURL`, `IsPreview` | `Author`, `TotalTracks` |

Tracks from non-LavaSrc sources have an empty `PluginInfo`. `Unmarshal` then fails or leaves the struct empty, so treat missing info as normal.

`IsPreview` marks tracks that are only a preview clip (`PreviewURL`). `TotalTracks` is the size of the playlist as the source reports it, and it can differ from `len(playlist.Tracks)` if LavaSrc's playlist or album load limits apply.

## See also

- [LavaSearch](/docs/disgolink/plugins/lavasearch) for searching albums, artists and playlists from LavaSrc sources
- [LavaLyrics](/docs/disgolink/plugins/lavalyrics) (LavaSrc also provides lyrics sources)
- [lavasrc-plugin on pkg.go.dev](https://pkg.go.dev/github.com/disgoorg/lavasrc-plugin)
