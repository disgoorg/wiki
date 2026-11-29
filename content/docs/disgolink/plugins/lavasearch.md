---
title: LavaSearch
weight: 2
description: Search for tracks, albums, artists, playlists and text suggestions in one request with the LavaSearch plugin.
---

`LoadTracks` returns one kind of result per query: a track, a playlist, or a list of tracks. [LavaSearch](https://github.com/topi314/LavaSearch) adds a `/v4/loadsearch` endpoint that returns **several kinds at once**, which is useful for autocomplete and "did you mean" menus. The search itself is done by sources that support it, mainly [LavaSrc](/docs/disgolink/plugins/lavasrc) (Spotify, Apple Music, Deezer, …).

The Go module [`github.com/disgoorg/lavasearch-plugin`](https://github.com/disgoorg/lavasearch-plugin) provides `LoadSearch` and the result types.

## Install the server plugin

```yaml {filename="application.yml"}
lavalink:
  plugins:
    - dependency: "com.github.topi314.lavasearch:lavasearch-plugin:x.y.z"
      repository: "https://maven.lavalink.dev/releases"
      snapshot: false
```

Replace `x.y.z` with the [latest release](https://github.com/topi314/LavaSearch/releases). You also need a source that implements search, such as LavaSrc.

## Install the Go module

```sh
go get github.com/disgoorg/lavasearch-plugin
```

The package name is `lavasearch`. It is not a `disgolink.Plugin`, so there is nothing to register.

## Searching

`LoadSearch` takes the node's REST client (`node.Rest`), a query with a source prefix, and the result types you want:

| `lavasearch.SearchType` | Result field |
|---|---|
| `SearchTypeTrack` | `Tracks []lavalink.Track` |
| `SearchTypeAlbum` | `Albums []lavalink.Playlist` |
| `SearchTypeArtist` | `Artists []lavalink.Playlist` |
| `SearchTypePlaylist` | `Playlists []lavalink.Playlist` |
| `SearchTypeText` | `Texts []lavasearch.Text` (suggestions, with `Text` and plugin info) |

```go
func search(ctx context.Context, client *disgolink.Client) error {
	node := client.BestNode()
	result, err := lavasearch.LoadSearch(ctx, node.Rest, "spsearch:Daft Punk", []lavasearch.SearchType{
		lavasearch.SearchTypeTrack,
		lavasearch.SearchTypeAlbum,
		lavasearch.SearchTypeArtist,
		lavasearch.SearchTypePlaylist,
	})
	if errors.Is(err, lavasearch.ErrEmptySearchResult) {
		fmt.Println("nothing found")
		return nil
	}
	if err != nil {
		return err
	}

	for _, track := range result.Tracks {
		fmt.Println("track:", track.Info.Title)
	}
	for _, album := range result.Albums {
		fmt.Println("album:", album.Info.Name)
	}
	for _, artist := range result.Artists {
		fmt.Println("artist:", artist.Info.Name)
	}
	for _, playlist := range result.Playlists {
		fmt.Println("playlist:", playlist.Info.Name)
	}
	for _, text := range result.Texts {
		fmt.Println("suggestion:", text.Text)
	}
	return nil
}
```

- An empty result (HTTP 204) returns `lavasearch.ErrEmptySearchResult`.
- Other server errors are returned as `lavalink.Error`.
- Albums, artists and playlists are `lavalink.Playlist` values. Depending on the source, their `Tracks` may be empty or only partly filled. To play one, load its URL with `LoadTracks`. You can read the URL from `PluginInfo` with [`lavasrc.PlaylistInfo`](/docs/disgolink/plugins/lavasrc#reading-lavasrc-info).

{{< callout type="info" >}}
The plugin's own README calls `client.BestNode().Rest()`. In v4, `Rest` is a **field**, so write `node.Rest`, as shown above.
{{< /callout >}}

### Autocomplete example idea

Slash command autocomplete must answer within 3 seconds. Run `LoadSearch` with `SearchTypeTrack` and `SearchTypeText` and a short context timeout, then turn the results into autocomplete choices. For a choice that plays a track, use its URI as the value (Discord limits choice values to 100 characters, and encoded tracks are usually longer). See [Application commands](/docs/disgo/application-commands) for autocomplete in DisGo.

## See also

- [LavaSrc](/docs/disgolink/plugins/lavasrc)
- [lavasearch-plugin on pkg.go.dev](https://pkg.go.dev/github.com/disgoorg/lavasearch-plugin)
- [Plugins overview](/docs/disgolink/plugins)
