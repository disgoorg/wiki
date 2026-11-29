---
title: Filters
weight: 3
description: Apply audio filters like equalizer, timescale (nightcore), karaoke, tremolo, rotation and plugin filters.
---

Lavalink can change the audio while it plays: equalizer, speed and pitch, karaoke, 8D rotation and more. In DisGoLink all filters live in one `lavalink.Filters` struct, which you send with `disgolink.WithFilters`.

## How filters are applied

`WithFilters` **replaces** all filters on the player. A `nil` field means "filter off". To change one filter and keep the others, start from `player.Filters`:

```go
filters := player.Filters // copy of the currently active filters
filters.Timescale = &lavalink.Timescale{
	Speed: 1.0,
	Pitch: 1.2,
	Rate:  1.0,
}
err := player.Update(ctx, disgolink.WithFilters(filters))
```

To reset everything, send an empty struct:

```go
err := player.Update(ctx, disgolink.WithFilters(lavalink.Filters{}))
```

You may not hear a filter change right away, because audio that is already buffered plays first. Heavy filters like timescale also cost more CPU on the Lavalink server.

## Available filters

| Field | Type | What it does |
|---|---|---|
| `Volume` | `*lavalink.Volume` (float) | Volume multiplier, `0.0`–`5.0`, where `1.0` is 100%. Values above `1.0` can clip |
| `Equalizer` | `*lavalink.Equalizer` | 15 bands, gain `-0.25` (muted) to `1.0` (doubled) |
| `Karaoke` | `*lavalink.Karaoke` | Removes vocals in a frequency band |
| `Timescale` | `*lavalink.Timescale` | `Speed`, `Pitch` and `Rate` multipliers (`1.0` = normal) |
| `Tremolo` | `*lavalink.Tremolo` | Volume wobble: `Frequency` (> 0), `Depth` (0 < x ≤ 1) |
| `Vibrato` | `*lavalink.Vibrato` | Pitch wobble: `Frequency` (0 < x ≤ 14), `Depth` (0 < x ≤ 1) |
| `Rotation` | `*lavalink.Rotation` | Pans audio around the listener ("8D audio"), `RotationHz` |
| `Distortion` | `*lavalink.Distortion` | Sin/cos/tan distortion |
| `ChannelMix` | `*lavalink.ChannelMix` | Mixes left and right channels (`0.0`–`1.0` each) |
| `LowPass` | `*lavalink.LowPass` | Suppresses high frequencies, `Smoothing` > 1 enables it |
| `PluginFilters` | `map[string]lavalink.RawData` | Filters provided by server plugins |

The player's `WithVolume` (0–1000, an integer) and the `Volume` filter (a float multiplier) are different settings. Use `WithVolume` for a normal volume command.

### Volume

```go
filters := player.Filters
v := lavalink.Volume(0.8) // 80%
filters.Volume = &v
err := player.Update(ctx, disgolink.WithFilters(filters))
```

### Equalizer

`lavalink.Equalizer` is a `[15]float32`. The index is the band, from 25 Hz (band 0) to 16 kHz (band 14). A bass boost from the official example:

```go
var bassBoost = &lavalink.Equalizer{
	0: 0.2, 1: 0.15, 2: 0.1, 3: 0.05, 4: 0.0,
	5: -0.05, 6: -0.1, 7: -0.1, 8: -0.1, 9: -0.1,
	10: -0.1, 11: -0.1, 12: -0.1, 13: -0.1, 14: -0.1,
}

func setBassBoost(ctx context.Context, player *disgolink.Player, enabled bool) error {
	filters := player.Filters
	if enabled {
		filters.Equalizer = bassBoost
	} else {
		filters.Equalizer = nil
	}
	return player.Update(ctx, disgolink.WithFilters(filters))
}
```

To change single bands and keep the rest:

```go
filters := player.Filters
eq := lavalink.Equalizer{}
if filters.Equalizer != nil {
	eq = *filters.Equalizer
}
eq[0] = 0.25 // 25 Hz
eq[1] = 0.25 // 40 Hz
filters.Equalizer = &eq
err := player.Update(ctx, disgolink.WithFilters(filters))
```

### Timescale: nightcore and vaporwave

```go
// nightcore: faster and higher
nightcore := lavalink.Filters{
	Timescale: &lavalink.Timescale{Speed: 1.25, Pitch: 1.25, Rate: 1.0},
}

// vaporwave: slower and lower
vaporwave := lavalink.Filters{
	Timescale: &lavalink.Timescale{Speed: 0.85, Pitch: 0.8, Rate: 1.0},
}
```

`Speed` changes playback speed only, `Pitch` changes pitch only, and `Rate` changes both. Speed also affects how fast `Position` moves, so position displays will drift while a timescale is active.

### Karaoke

```go
filters.Karaoke = &lavalink.Karaoke{
	Level:       1.0,
	MonoLevel:   1.0,
	FilterBand:  220.0, // Hz
	FilterWidth: 100.0,
}
```

### Tremolo and vibrato

```go
filters.Tremolo = &lavalink.Tremolo{Frequency: 2.0, Depth: 0.5}
filters.Vibrato = &lavalink.Vibrato{Frequency: 2.0, Depth: 0.5}
```

### Rotation (8D)

```go
filters.Rotation = &lavalink.Rotation{RotationHz: 1}
```

`RotationHz` is an `int` in DisGoLink, so you can only use whole rotations per second. Lavalink itself accepts fractions such as `0.2`.

### Distortion

```go
filters.Distortion = &lavalink.Distortion{
	SinOffset: 0, SinScale: 1,
	CosOffset: 0, CosScale: 1,
	TanOffset: 0, TanScale: 1,
	Offset: 0, Scale: 1,
}
```

### Channel mix

```go
// mono: each output channel gets 50% of both inputs
filters.ChannelMix = &lavalink.ChannelMix{
	LeftToLeft: 0.5, LeftToRight: 0.5,
	RightToLeft: 0.5, RightToRight: 0.5,
}
```

### Low pass

```go
filters.LowPass = &lavalink.LowPass{Smoothing: 20.0}
```

## Plugin filters

Server plugins can add their own filters. You send them under `pluginFilters`, keyed by the plugin's filter name, with whatever JSON the plugin expects. `lavalink.RawData` is raw JSON, so marshal your config into it:

```go
type echoFilter struct {
	Delay float64 `json:"delay"`
	Decay float64 `json:"decay"`
}

raw, err := json.Marshal(echoFilter{Delay: 1.0, Decay: 0.5}) // github.com/disgoorg/json/v2
if err != nil {
	return err
}
filters := player.Filters
if filters.PluginFilters == nil {
	filters.PluginFilters = map[string]lavalink.RawData{}
}
filters.PluginFilters["echo"] = raw
err = player.Update(ctx, disgolink.WithFilters(filters))
```

The `echo` filter here is only an example. Check your plugin's documentation for its filter name and fields.

## Which filters does my server support?

Lavalink can disable filters in `application.yml` (`lavalink.server.filters`). `Info` lists the enabled ones, including plugin filters:

```go
info, err := node.Rest.Info(ctx)
if err != nil {
	return err
}
fmt.Println(info.Filters) // [volume equalizer karaoke timescale ...]
```

`lavalink.DefaultFilters` contains the names of the built-in filters.

## See also

- [Players](/docs/disgolink/players)
- [Lavalink filter reference](https://lavalink.dev/api/rest.html#filters)
- [pkg.go.dev: lavalink.Filters](https://pkg.go.dev/github.com/disgoorg/disgolink/v4/lavalink#Filters)
