---
toc: false
description: Build Discord bots in Go, the modular way. Guides and documentation for DisGo and DisGoLink.
---

<div class="home-hero">
  <div class="home-hero-text">
    <h1>Build Discord bots in Go, <span>the modular way</span></h1>
    <p>DisGo is a consistent, customizable Discord API wrapper for Go. Pair it with DisGoLink and Lavalink to build music bots.</p>
    <div class="home-actions">
      <a class="home-btn home-btn-primary" href="guide/introduction">Get Started</a>
      <a class="home-btn home-btn-secondary" href="docs/disgo">Read the Docs</a>
    </div>
  </div>
  <img class="home-mascot" src="images/logo.png" alt="The DisGo gopher mascot" />
</div>

## Installing

{{< tabs >}}
  {{< tab name="DisGo" >}}

```sh
go get github.com/disgoorg/disgo
```

  {{< /tab >}}
  {{< tab name="DisGoLink" >}}

```sh
go get github.com/disgoorg/disgolink/v4
```

  {{< /tab >}}
{{< /tabs >}}

## Why DisGo?

{{< cards cols="3" >}}
  {{< card link="docs/disgo/rest" title="Full API coverage" subtitle="Every REST endpoint, the gateway, webhooks and OAuth2, with rate limits handled for you." icon="globe-alt" >}}
  {{< card link="docs/disgo/interactions" title="Interactions first" subtitle="Slash commands, context menus, autocomplete, modals, buttons, select menus and Components V2." icon="cursor-click" >}}
  {{< card link="docs/disgo/handler" title="Built-in command router" subtitle="Route commands and components by path, with path variables, groups and middlewares." icon="switch-horizontal" >}}
  {{< card link="docs/disgo/sharding" title="Scales with you" subtitle="Sharding and a configurable cache, or receive interactions over HTTP with no gateway at all." icon="server" >}}
  {{< card link="docs/disgo/voice" title="Voice with DAVE" subtitle="Send and receive Opus audio with Discord's end-to-end encryption through GoDave." icon="microphone" >}}
  {{< card link="docs/disgo" title="Modular by design" subtitle="Import only the parts you need: the REST client, the webhook client or the full bot." icon="puzzle" >}}
{{< /cards >}}

## Learn by building

Step-by-step guides that take one bot from an empty folder to production. Prefer to start from a ready-made project? Use the [bot template](guide/bot-template).

{{< cards cols="2" >}}
  {{< card link="guide/introduction" title="Your first bot" subtitle="Create the application, connect to Discord and answer your first slash command." icon="sparkles" >}}
  {{< card link="guide/building-features/welcome-messages" title="Building features" subtitle="Welcome messages, moderation commands, a role picker and a feedback form." icon="cube" >}}
  {{< card link="guide/music-bot/lavalink-setup" title="Music bot" subtitle="Run Lavalink, play tracks with DisGoLink and add a queue with buttons." icon="music-note" >}}
  {{< card link="guide/production/project-structure" title="Going to production" subtitle="Structure your project and deploy it with Docker or systemd." icon="cloud-upload" >}}
{{< /cards >}}

## Making music with DisGoLink

<img class="home-inline-mascot" src="images/disgolink.png" alt="The DisGoLink gopher mascot" />

[DisGoLink](docs/disgolink) is a client for [Lavalink](https://lavalink.dev) v4, the standalone audio server most Discord music bots use. Your bot sends commands and Lavalink streams the audio straight to Discord. Official plugins add persistent queues, Spotify and Apple Music search, lyrics and SponsorBlock.

## The ecosystem

{{< cards cols="3" >}}
  {{< card link="docs/disgolink" title="DisGoLink" subtitle="Lavalink v4 client with plugins for queues, Spotify, lyrics and SponsorBlock." icon="music-note" >}}
  {{< card link="docs/libraries/godave" title="GoDave" subtitle="Go bindings for libdave, Discord's end-to-end voice encryption." icon="lock-closed" >}}
  {{< card link="docs/libraries/snowflake" title="Snowflake" subtitle="The Discord ID type used across every disgoorg library." icon="identification" >}}
  {{< card link="docs/libraries/paginator" title="Paginator" subtitle="Embed pagination with buttons, ready to plug into your bot." icon="book-open" >}}
  {{< card link="docs/libraries/oteldisgo" title="OtelDisGo" subtitle="OpenTelemetry tracing and metrics for handler routes." icon="chart-bar" >}}
  {{< card link="docs/disgolink/plugins" title="DisGoLink plugins" subtitle="Go support for LavaQueue, LavaSrc, LavaSearch, LavaLyrics and SponsorBlock." icon="puzzle" >}}
{{< /cards >}}

## Community

{{< cards cols="3" >}}
  {{< card link="https://discord.gg/9tKpqXjYVC" title="Discord" subtitle="Ask questions, share your bot and talk to the maintainers." icon="chat" >}}
  {{< card link="https://github.com/disgoorg/disgo/tree/master/_examples" title="Examples" subtitle="Runnable examples for nearly every feature." icon="terminal" >}}
  {{< card link="https://pkg.go.dev/github.com/disgoorg/disgo" title="Go Reference" subtitle="The generated API reference on pkg.go.dev." icon="code" >}}
{{< /cards >}}
