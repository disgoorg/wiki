---
title: DisGo
weight: 1
description: Overview of DisGo, a modular Discord API wrapper for Go, and a map of its packages.
sidebar:
  open: true
---

DisGo is a [Discord](https://discord.com) API wrapper written in Go. It aims to be consistent, modular, customizable and higher level than other Discord libraries for Go. You can use the whole thing as a batteries-included bot framework, or pick single packages, for example only the REST client or only the webhook client.

## Features

- Full REST API coverage with built-in rate limit handling
- [Gateway](/docs/disgo/gateway) with zstd/zlib compression, presence and member chunking
- [Sharding](/docs/disgo/sharding), including automatic re-sharding
- [HTTP interactions](/docs/disgo/http-interactions) (outgoing webhooks) as an alternative to the gateway
- [Application commands](/docs/disgo/application-commands), [message components](/docs/disgo/components) (including Components V2) and [modals](/docs/disgo/modals)
- A [command/component router](/docs/disgo/handler) with middlewares
- A configurable [cache](/docs/disgo/cache) with flags and policies
- [Webhooks](/docs/disgo/webhooks) and [OAuth2](/docs/disgo/oauth2), including linked roles
- [Voice](/docs/disgo/voice) send/receive with [DAVE](https://discord.com/developers/docs/topics/voice-connections#endtoend-encryption-dave-protocol) end-to-end encryption support
- Threads, stage instances, scheduled events, auto moderation, polls, soundboard, entitlements and more
- Logging through the standard library's [`log/slog`](https://pkg.go.dev/log/slog)

## Installation

DisGo requires Go 1.24 or newer.

```sh
go get github.com/disgoorg/disgo@v0.20.0
```

## Getting started

New to DisGo? [Getting Started](/docs/disgo/getting-started) builds a small but complete bot in a single file: slash commands with options, a button and a custom status. If you are new to Discord bots in general, the step-by-step [Guide](/guide/introduction) covers the same ground more slowly.

## Packages

DisGo is split into packages that build on each other. The `disgo` root package only contains `disgo.New`, which wires everything together into a `*bot.Client`.

| Package | What it is for | Docs |
| --- | --- | --- |
| [`bot`](https://pkg.go.dev/github.com/disgoorg/disgo/bot) | The high-level `Client` that combines REST, gateway/sharding, HTTP server, cache, voice and the event manager. Also listeners, event collectors and member chunking. | [Client](/docs/disgo/client), [Events](/docs/disgo/events) |
| [`cache`](https://pkg.go.dev/github.com/disgoorg/disgo/cache) | In-memory caches for guilds, channels, members, roles, … with cache flags and policies. | [Cache](/docs/disgo/cache) |
| [`discord`](https://pkg.go.dev/github.com/disgoorg/disgo/discord) | All Discord data structures: messages, embeds, channels, interactions, components, permissions and the `With…` helpers to build payloads. | [REST](/docs/disgo/rest), [Components](/docs/disgo/components) |
| [`events`](https://pkg.go.dev/github.com/disgoorg/disgo/events) | High-level event types (`MessageCreate`, `GuildMemberJoin`, …) and the `ListenerAdapter`. | [Events](/docs/disgo/events) |
| [`gateway`](https://pkg.go.dev/github.com/disgoorg/disgo/gateway) | The websocket connection to Discord: intents, presence, compression, raw gateway events. | [Gateway](/docs/disgo/gateway) |
| [`handler`](https://pkg.go.dev/github.com/disgoorg/disgo/handler) | A router for slash commands, autocomplete, components and modals with path-style IDs and middlewares. | [Handler](/docs/disgo/handler) |
| [`httpserver`](https://pkg.go.dev/github.com/disgoorg/disgo/httpserver) | Receives interactions over HTTP (outgoing webhooks) and verifies their signatures. | [HTTP interactions](/docs/disgo/http-interactions) |
| [`oauth2`](https://pkg.go.dev/github.com/disgoorg/disgo/oauth2) | OAuth2 client: authorization URLs, code exchange, sessions, user data and linked roles. | [OAuth2](/docs/disgo/oauth2) |
| [`rest`](https://pkg.go.dev/github.com/disgoorg/disgo/rest) | The REST client for every Discord HTTP endpoint, rate limiting, errors and pagination. Usable on its own. | [REST](/docs/disgo/rest) |
| [`sharding`](https://pkg.go.dev/github.com/disgoorg/disgo/sharding) | A shard manager that runs multiple gateway connections. | [Sharding](/docs/disgo/sharding) |
| [`voice`](https://pkg.go.dev/github.com/disgoorg/disgo/voice) | Voice connections: voice gateway, UDP, Opus send/receive and DAVE integration. | [Voice](/docs/disgo/voice) |
| [`webhook`](https://pkg.go.dev/github.com/disgoorg/disgo/webhook) | A small client for executing, editing and deleting webhook messages. | [Webhooks](/docs/disgo/webhooks) |

## Topics

{{< cards >}}
  {{< card link="/docs/disgo/getting-started" title="Getting Started" icon="play" subtitle="Build a small but complete bot in one file." >}}
  {{< card link="/docs/disgo/client" title="Client" icon="cube" subtitle="Creating and configuring the bot client, logging and shutdown." >}}
  {{< card link="/docs/disgo/gateway" title="Gateway" icon="lightning-bolt" subtitle="Intents, presence, compression and member chunking." >}}
  {{< card link="/docs/disgo/events" title="Events" icon="bell" subtitle="Listening to events, the ListenerAdapter and event collectors." >}}
  {{< card link="/docs/disgo/rest" title="REST" icon="server" subtitle="Messages, embeds, files, errors, pagination and rate limits." >}}
  {{< card link="/docs/disgo/application-commands" title="Application Commands" icon="terminal" subtitle="Slash, user and message commands." >}}
  {{< card link="/docs/disgo/interactions" title="Interactions" icon="cursor-click" subtitle="Responding to interactions, deferring and follow-ups." >}}
  {{< card link="/docs/disgo/handler" title="Handler" icon="puzzle" subtitle="Routing commands and components with middlewares." >}}
  {{< card link="/docs/disgo/components" title="Components" icon="view-grid" subtitle="Buttons, select menus and Components V2." >}}
  {{< card link="/docs/disgo/modals" title="Modals" icon="chat-alt-2" subtitle="Pop-up forms and handling their submissions." >}}
  {{< card link="/docs/disgo/cache" title="Cache" icon="database" subtitle="Cache flags, policies and custom caches." >}}
  {{< card link="/docs/disgo/sharding" title="Sharding" icon="collection" subtitle="Running many gateway connections." >}}
  {{< card link="/docs/disgo/http-interactions" title="HTTP Interactions" icon="globe-alt" subtitle="Receiving interactions via an HTTP endpoint." >}}
  {{< card link="/docs/disgo/webhooks" title="Webhooks" icon="link" subtitle="Sending messages through webhooks." >}}
  {{< card link="/docs/disgo/oauth2" title="OAuth2" icon="key" subtitle="Logging users in and linked roles." >}}
  {{< card link="/docs/disgo/voice" title="Voice" icon="music-note" subtitle="Joining voice channels, sending and receiving audio, DAVE." >}}
{{< /cards >}}

## Examples and templates

- The official [`_examples`](https://github.com/disgoorg/disgo/tree/master/_examples) folder has small, runnable programs for nearly every feature: ping pong, application commands (gateway and HTTP), components, modals, the handler, sharding, custom caches, OAuth2, linked roles, webhooks, voice and more.
- [bot-template](/guide/bot-template) ([GitHub](https://github.com/disgoorg/bot-template)) is a ready-made project layout with commands, components and configuration you can clone to start a real bot.
- The [Go reference](https://pkg.go.dev/github.com/disgoorg/disgo) documents every exported type and function.

Stuck? Ask on the [DisGo Discord server](https://discord.gg/9tKpqXjYVC).
