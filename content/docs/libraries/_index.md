---
title: Libraries
weight: 3
sidebar:
  open: true
description: An overview of every repository in the disgoorg organization, with status and links.
---

DisGo is more than the Discord API wrapper itself. The [disgoorg](https://github.com/disgoorg) organization hosts a handful of small,
focused modules that DisGo is built on (snowflakes, JSON, optional fields), add-ons that plug into it (pagination, tracing, voice
encryption, audio) and the DisGoLink Lavalink client with its plugins. This page lists all of them, along with what's
still maintained and what replaced the archived ones.

## Active repositories

| Repository | Module path | Purpose | Docs |
|---|---|---|---|
| [disgo](https://github.com/disgoorg/disgo) | `github.com/disgoorg/disgo` | The Discord API wrapper: gateway, REST, interactions, cache, voice, webhooks, OAuth2 | [DisGo](/docs/disgo) |
| [disgolink](https://github.com/disgoorg/disgolink) | `github.com/disgoorg/disgolink/v4` | Lavalink v4 client for music bots | [DisGoLink](/docs/disgolink) |
| [snowflake](https://github.com/disgoorg/snowflake) | `github.com/disgoorg/snowflake/v2` | The `snowflake.ID` type used for every Discord ID | [Snowflake](/docs/libraries/snowflake) |
| [json](https://github.com/disgoorg/json) | `github.com/disgoorg/json/v2` | Swappable JSON functions used by DisGo internally, plus a JSON merge helper | [GitHub](https://github.com/disgoorg/json) |
| [omit](https://github.com/disgoorg/omit) | `github.com/disgoorg/omit` | `Omit[T]` for fields that can be absent, `null` or set (PATCH payloads) | [Omit](/docs/libraries/omit) |
| [godave](https://github.com/disgoorg/godave) | `github.com/disgoorg/godave` | DAVE (voice end-to-end encryption) interface and libdave bindings | [GoDave](/docs/libraries/godave) |
| [paginator](https://github.com/disgoorg/paginator) | `github.com/disgoorg/paginator` | Button-based embed pagination | [Paginator](/docs/libraries/paginator) |
| [oteldisgo](https://github.com/disgoorg/oteldisgo) | `github.com/disgoorg/oteldisgo` | OpenTelemetry tracing and metrics middleware for `disgo/handler` | [OtelDisGo](/docs/libraries/oteldisgo) |
| [audio](https://github.com/disgoorg/audio) | `github.com/disgoorg/audio` | CGO opus/PCM/mp3 processing pipeline (not updated since 2023) | [GitHub](https://github.com/disgoorg/audio) |
| [ffmpeg-audio](https://github.com/disgoorg/ffmpeg-audio) | `github.com/disgoorg/ffmpeg-audio` | Plays anything ffmpeg can read through DisGo voice | [GitHub](https://github.com/disgoorg/ffmpeg-audio) |
| [validate](https://github.com/disgoorg/validate) | `github.com/disgoorg/validate` | Small generics-based value validation library | [GitHub](https://github.com/disgoorg/validate) |
| [lavaqueue-plugin](https://github.com/disgoorg/lavaqueue-plugin) | `github.com/disgoorg/lavaqueue-plugin` | DisGoLink support for the LavaQueue Lavalink plugin | [LavaQueue](/docs/disgolink/plugins/lavaqueue) |
| [lavasrc-plugin](https://github.com/disgoorg/lavasrc-plugin) | `github.com/disgoorg/lavasrc-plugin` | DisGoLink support for LavaSrc (Spotify, Apple Music, Deezer, ...) | [LavaSrc](/docs/disgolink/plugins/lavasrc) |
| [lavasearch-plugin](https://github.com/disgoorg/lavasearch-plugin) | `github.com/disgoorg/lavasearch-plugin` | DisGoLink support for LavaSearch | [LavaSearch](/docs/disgolink/plugins/lavasearch) |
| [lavalyrics-plugin](https://github.com/disgoorg/lavalyrics-plugin) | `github.com/disgoorg/lavalyrics-plugin` | DisGoLink support for LavaLyrics | [LavaLyrics](/docs/disgolink/plugins/lavalyrics) |
| [sponsorblock-plugin](https://github.com/disgoorg/sponsorblock-plugin) | `github.com/disgoorg/sponsorblock-plugin` | DisGoLink support for the SponsorBlock plugin | [SponsorBlock](/docs/disgolink/plugins/sponsorblock) |
| [butler](https://github.com/disgoorg/butler) | – | The help and utility bot running on the [DisGo Discord server](https://discord.gg/9tKpqXjYVC) | [GitHub](https://github.com/disgoorg/butler) |
| [wiki](https://github.com/disgoorg/wiki) | – | The source of this site | [GitHub](https://github.com/disgoorg/wiki) |

## Archived repositories

These are read-only on GitHub. Don't start new projects with them; use the replacement listed instead.

| Repository | Module path | What it was | Use instead |
|---|---|---|---|
| [restclient](https://github.com/disgoorg/restclient) | `github.com/disgoorg/restclient` | REST client used by early DisGo versions | [`disgo/rest`](/docs/disgo/rest) |
| [handler](https://github.com/disgoorg/handler) | `github.com/disgoorg/handler` | Command handler | [`disgo/handler`](/docs/disgo/handler) |
| [log](https://github.com/disgoorg/log) | `github.com/disgoorg/log` | Logger interface used by older disgo versions | The standard library's [`log/slog`](https://pkg.go.dev/log/slog); DisGo takes a `*slog.Logger` |
| [dislog](https://github.com/disgoorg/dislog) | `github.com/disgoorg/dislog` | Logrus hook that sent log entries to a Discord webhook | No direct replacement |

{{< callout type="info" >}}
Some add-ons pin older DisGo versions in their `go.mod`. Each page below says which DisGo version the examples were
compiled against and whether the library works with **DisGo v0.20.0**.
{{< /callout >}}

## Pages in this section

{{< cards >}}
  {{< card link="snowflake" title="Snowflake" subtitle="The snowflake.ID type: parsing, timestamps, JSON." icon="identification" >}}
  {{< card link="omit" title="Omit" subtitle="Absent vs null vs value in update payloads." icon="adjustments" >}}
  {{< card link="godave" title="GoDave" subtitle="DAVE end-to-end encryption for voice." icon="lock-closed" >}}
  {{< card link="paginator" title="Paginator" subtitle="Paginate embeds with buttons." icon="book-open" >}}
  {{< card link="oteldisgo" title="OtelDisGo" subtitle="OpenTelemetry traces and metrics for interactions." icon="chart-bar" >}}
{{< /cards >}}
