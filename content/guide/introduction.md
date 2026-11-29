---
title: Introduction
linkTitle: Introduction
weight: 1
next: guide/getting-started/app-setup
breadcrumbs: false
---

So you want to make a discord bot using go programming language?<br>
**You've come to the right place!**

But before we start making the next million dollar discord bot, we'll need to learn a few things.
Including, but not limited to:

- How to create a [Discord Developer Account & Creating a bot](/guide/getting-started/app-setup)
- How to scaffold a [DisGo project](/guide/disgo-bot/setting-up-your-bot/project-setup)
- How to create [slash commands](/guide/disgo-bot/setting-up-your-bot/slash-commands) and [listen to events](/guide/disgo-bot/setting-up-your-bot/event-handling)
- Dealing with common Discord APIs (e.g. [components](/docs/disgo/components), [modals](/docs/disgo/modals), [interactions](/docs/disgo/interactions))
- Building real features like [welcome messages, moderation and a role picker](/guide/building-features/welcome-messages)
- Adding [music with Lavalink](/guide/music-bot/lavalink-setup) and [deploying your bot](/guide/production/deployment)
- And much much more

## What you'll build

By the end of this guide you'll have a small but complete bot, written in Go with [DisGo](https://github.com/disgoorg/disgo), that:

1. connects to Discord and logs in as your bot,
2. registers a `/ping` slash command and answers with `Pong!`,
3. replies when someone mentions it in a message,
4. shows buttons and opens a modal (a popup form) in the [final exercise](/guide/disgo-bot/setting-up-your-bot/next-steps).

Along the way you'll learn the core concepts every Discord bot is built on: the gateway, intents, events, interactions and the REST API.

When you're done (or if you already know the basics), the [documentation](/docs) covers every part of DisGo in depth. Want to build a **music bot**? The [Music Bot guide](/guide/music-bot/lavalink-setup) adds music to this bot with [DisGoLink](/docs/disgolink/), our [Lavalink](https://lavalink.dev) client.

{{< callout type="info" >}}
**Already know Go and how Discord bots work?** Skip the step-by-step explanations: [DisGo Getting Started](/docs/disgo/getting-started) builds a complete bot in a single file, and [DisGoLink Getting Started](/docs/disgolink/getting-started) does the same for a music bot.
{{< /callout >}}

## Before you start...

Now, some prerequisites. Making a bot is very cool, and could earn you some bragging points. But in order to create a very awesome bot using DisGo, a good grasp of the Go programming language will go a long way. **Technically**, you can create a discord bot with minimal Go knowledge, but you'll likely run into issues and be frustrated when you get stuck on what should have been an easy problem.

If you'd like to learn the Go programming language, here are a few resources that could help you

- [A tour of the Go programming language](https://go.dev/tour/welcome/1)
- [Writing Effective & Idiomatic Go](https://go.dev/doc/effective_go)
- [A collection of examples for common topics & patterns of Go](https://gobyexample.com)
- [The complete Documentations of the Go programming language](https://go.dev/doc/)

These resources will help you immensely on your Go journey, and will also help you make that new million-dollar discord bot idea you have.

If you get stuck at any point, feel free to ask for help on our [Discord server](https://discord.gg/9tKpqXjYVC).
