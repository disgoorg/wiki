---
title: Installing Go & DisGo
prev: guide/getting-started/adding-bot
next: guide/disgo-bot/setting-up-your-bot/project-setup
weight: 3
---

I hope you've installed The Go programming language before following this tutorial (?)

If you have, you can skip to [here](#creating-your-disgo-project)

But if you haven't, I've got your back!

## Installing Go

Follow the installation steps listed [here](https://go.dev/doc/install).

DisGo requires **Go 1.24 or newer**. Check your installed version with:

```sh
go version
```

## Creating your DisGo project

{{% steps %}}

### Go to your project directory

Create a new folder for your bot and open a terminal in it:

```sh
mkdir awesome-discord-bot
cd awesome-discord-bot
```

### Initialize Go module

```sh
go mod init awesome-discord-bot
```

This creates a `go.mod` file, which tracks your module's name and dependencies.

### Install DisGo

```sh
go get github.com/disgoorg/disgo
```

Your `go.mod` file should now look similar to this:

```text {filename="go.mod"}
module awesome-discord-bot

go 1.25.4

require (
	github.com/disgoorg/disgo v0.20.0 // indirect
	github.com/disgoorg/godave v0.3.0 // indirect
	github.com/disgoorg/json/v2 v2.0.0 // indirect
	github.com/disgoorg/omit v1.0.0 // indirect
	github.com/disgoorg/snowflake/v2 v2.0.3 // indirect
	github.com/gorilla/websocket v1.5.3 // indirect
	github.com/klauspost/compress v1.19.0 // indirect
	github.com/sasha-s/go-csync v0.0.0-20240107134140-fcbab37b09ad // indirect
	golang.org/x/crypto v0.48.0 // indirect
	golang.org/x/sys v0.41.0 // indirect
)
```

Your `go` version and the exact dependency versions may differ. The `// indirect` comments just mean that no code imports these packages yet — once we've written our bot, run `go mod tidy` and Go will clean this up for you. A `go.sum` file with checksums of your dependencies was created as well.

{{% /steps %}}
