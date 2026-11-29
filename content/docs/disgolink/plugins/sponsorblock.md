---
title: SponsorBlock
weight: 5
description: Automatically skip sponsor segments in YouTube videos and receive segment and chapter events with the SponsorBlock plugin.
---

[SponsorBlock-Plugin](https://github.com/topi314/Sponsorblock-Plugin) is a Lavalink server plugin that uses the community [SponsorBlock](https://sponsor.ajay.app) database to skip segments like sponsors, self-promotion or non-music parts in YouTube tracks. It also reports YouTube video chapters.

The Go module [`github.com/disgoorg/sponsorblock-plugin`](https://github.com/disgoorg/sponsorblock-plugin) wraps the category endpoints and decodes the plugin's four events.

## Install the server plugin

```yaml {filename="application.yml"}
lavalink:
  plugins:
    - dependency: "com.github.topi314.sponsorblock:sponsorblock-plugin:x.y.z"
      repository: "https://maven.lavalink.dev/releases"
      snapshot: false
```

Replace `x.y.z` with the [latest release](https://github.com/topi314/Sponsorblock-Plugin/releases). The plugin only works with YouTube tracks, so you also need the [YouTube source plugin](/docs/disgolink#running-a-lavalink-server).

## Install the Go module

```sh
go get github.com/disgoorg/sponsorblock-plugin
```

The package name is `sponsorblock`.

## Register the plugin and listen to events

```go
lavalinkClient := disgolink.New(applicationID,
	disgolink.WithPlugins(sponsorblock.New()),
	disgolink.WithListenerFunc(onSegmentsLoaded),
	disgolink.WithListenerFunc(onSegmentSkipped),
	disgolink.WithListenerFunc(onChaptersLoaded),
	disgolink.WithListenerFunc(onChapterStarted),
)

func onSegmentsLoaded(event *sponsorblock.SegmentsLoadedEvent) {
	slog.Info("segments loaded", slog.String("guild_id", event.Player.GuildID.String()), slog.Int("count", len(event.Segments)))
}

func onSegmentSkipped(event *sponsorblock.SegmentSkippedEvent) {
	s := event.Segment
	slog.Info("skipped segment", slog.String("category", string(s.Category)), slog.String("from", s.Start.String()), slog.String("to", s.End.String()))
}

func onChaptersLoaded(event *sponsorblock.ChaptersLoadedEvent) {
	for _, c := range event.Chapters {
		fmt.Println(c.Name, c.Start, c.Duration)
	}
}

func onChapterStarted(event *sponsorblock.ChapterStartedEvent) {
	slog.Info("chapter started", slog.String("name", event.Chapter.Name))
}
```

| Event | Fields |
|---|---|
| `*sponsorblock.SegmentsLoadedEvent` | `Segments []Segment`, `Player` |
| `*sponsorblock.SegmentSkippedEvent` | `Segment` (`Category`, `Start`, `End`), `Player` |
| `*sponsorblock.ChaptersLoadedEvent` | `Chapters []Chapter`, `Player` |
| `*sponsorblock.ChapterStartedEvent` | `Chapter` (`Name`, `Start`, `End`, `Duration`), `Player` |

{{< callout type="warning" >}}
Use `event.Player.GuildID` for the guild. The events' own `GuildID` field has the JSON tag `guild_id`, but the server plugin sends `guildId`, so that field stays `0` with the current module.
{{< /callout >}}

## Choosing categories

Nothing is skipped until you set categories **per player**. The player must exist on the node (it has been created by playing something or by a voice update), because the endpoints live under the player's session.

```go
func configure(ctx context.Context, player *disgolink.Player) error {
	node := player.Node
	err := sponsorblock.SetCategories(ctx, node.Rest, node.Config.SessionID, player.GuildID, []sponsorblock.SegmentCategory{
		sponsorblock.SegmentCategorySponsor,
		sponsorblock.SegmentCategorySelfpromo,
		sponsorblock.SegmentCategoryMusicOfftopic,
	})
	if err != nil {
		return err
	}

	categories, err := sponsorblock.GetCategories(ctx, node.Rest, node.Config.SessionID, player.GuildID)
	if err != nil {
		return err
	}
	fmt.Println(categories)

	// stop skipping anything
	return sponsorblock.DeleteCategories(ctx, node.Rest, node.Config.SessionID, player.GuildID)
}
```

Available categories:

| Constant | Value |
|---|---|
| `SegmentCategorySponsor` | `sponsor` |
| `SegmentCategorySelfpromo` | `selfpromo` |
| `SegmentCategoryInteraction` | `interaction` (e.g. "subscribe!") |
| `SegmentCategoryIntro` | `intro` |
| `SegmentCategoryOutro` | `outro` |
| `SegmentCategoryPreview` | `preview` |
| `SegmentCategoryMusicOfftopic` | `music_offtopic` (non-music parts of music videos) |
| `SegmentCategoryFiller` | `filler` |

`GetCategories` returns `nil, nil` if the player has no categories set (HTTP 404). Errors are returned as `lavalink.Error`.

A good place to call `SetCategories` is right after the first `player.Update` that starts a track, or in a `/sponsorblock` settings command.

## See also

- [Events](/docs/disgolink/events)
- [sponsorblock-plugin on pkg.go.dev](https://pkg.go.dev/github.com/disgoorg/sponsorblock-plugin)
- [Plugins overview](/docs/disgolink/plugins)
