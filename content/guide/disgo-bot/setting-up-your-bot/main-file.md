---
title: Main File
prev: guide/disgo-bot/setting-up-your-bot/project-setup
next: guide/disgo-bot/setting-up-your-bot/slash-commands
weight: 2
---

So far, our project looks like this

{{< filetree/container >}}
  {{< filetree/folder name="awesome-discord-bot" >}}
    {{< filetree/file name=".gitignore" >}}
    {{< filetree/file name="config.example.toml" >}}
    {{< filetree/file name="config.toml" >}}
    {{< filetree/file name="go.mod" >}}
    {{< filetree/file name="go.sum">}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

Not so much going on huh? Let's write some code.

## config.go

First, our bot needs to read the [config file we created earlier](/guide/disgo-bot/setting-up-your-bot/project-setup#creating-the-config-file). Add a new file called `config.go`:

```go {filename="config.go"}
package main

import (
	"fmt"
	"os"

	"github.com/disgoorg/snowflake/v2"
	"github.com/pelletier/go-toml/v2"
)

type Config struct {
	Bot BotConfig `toml:"bot"`
}

type BotConfig struct {
	Token   string       `toml:"token"`
	GuildID snowflake.ID `toml:"guild_id"`
}

func LoadConfig(path string) (Config, error) {
	file, err := os.Open(path)
	if err != nil {
		return Config{}, fmt.Errorf("failed to open config: %w", err)
	}
	defer file.Close()

	var cfg Config
	if err = toml.NewDecoder(file).DisallowUnknownFields().Decode(&cfg); err != nil {
		return Config{}, fmt.Errorf("failed to decode config: %w", err)
	}
	return cfg, nil
}
```

The structs mirror the file: the `Bot` field holds the `[bot]` table, and the `toml:"..."` tags tell go-toml which key goes into which field. `GuildID` is a [`snowflake.ID`](/docs/libraries/snowflake), DisGo's type for Discord IDs (that's why IDs are written without quotes). We don't need the guild ID yet, but we'll use it in the [next chapter](/guide/disgo-bot/setting-up-your-bot/slash-commands).

`LoadConfig` opens the file and decodes it into a `Config`. `DisallowUnknownFields` turns unknown keys (usually typos) into an error.

## main.go

Next, add a new file called `main.go`, this is our main entrypoint for our bot.

Here's a code snippet you can use to get started:

```go {filename="main.go", linenos=table}
package main

import (
	"context"
	"flag"
	"fmt"
	"os"
	"os/signal"
	"syscall"
	"time"

	// Import DisGo packages
	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/gateway"
)

func main() {
	// Read the path of our config file from the --config flag
	configPath := flag.String("config", "config.toml", "path to the config file")
	flag.Parse()

	// Load our config file
	cfg, err := LoadConfig(*configPath)
	if err != nil {
		panic(err)
	}

	// Create a new client instance
	client, err := disgo.New(cfg.Bot.Token,
		// Set gateway configuration options
		bot.WithGatewayConfigOpts(
			// Set enabled intents
			gateway.WithIntents(
				gateway.IntentGuilds,
				gateway.IntentGuildMessages,
				gateway.IntentDirectMessages,
			),
		),
		// Listen to the Ready event in order to know when the bot is connected
		bot.WithEventListenerFunc(func(e *events.Ready) {
			fmt.Println("Bot is connected as", e.User.Username)
		}),
	)
	if err != nil {
		panic(err)
	}

	// Ensure we close the client on exit
	defer func() {
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		client.Close(ctx)
	}()

	// Connect to the gateway
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err = client.OpenGateway(ctx); err != nil {
		panic(err)
	}

	// Wait here until CTRL+C or other term signal is received.
	fmt.Println("Bot is now running. Press CTRL+C to exit.")
	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
	fmt.Println("Shutting down bot...")
}
```

That's a lot of code, but don't worry if you don't understand everything right now.
We'll break it down

First we load our config. The path comes from a `--config` command-line flag and defaults to `config.toml` in the current directory. If the file is missing or invalid, we stop right away.
```go {filename="main.go", linenos=table, linenostart=19, hl_lines=[3, 7]}
func main() {
	// Read the path of our config file from the --config flag
	configPath := flag.String("config", "config.toml", "path to the config file")
	flag.Parse()

	// Load our config file
	cfg, err := LoadConfig(*configPath)
	if err != nil {
		panic(err)
	}
```
The [`flag`](https://pkg.go.dev/flag) package is part of Go's standard library. Thanks to it you can keep several config files around, e.g. `go run . --config config.dev.toml`.

Then we create a new DisGo client using our bot token
```go {filename="main.go", linenos=table, linenostart=30, hl_lines=[2]}
	// Create a new client instance
	client, err := disgo.New(cfg.Bot.Token,
	//...
```
This creates a new DisGo client that will provide all the functionality we need to interact with the Discord API.

Next we set some options for the gateway connection, including which intents we want to enable.
```go {filename="main.go", linenos=table, linenostart=32}
		// Set gateway configuration options
		bot.WithGatewayConfigOpts(
			// Set enabled intents
			gateway.WithIntents(
				gateway.IntentGuilds,
				gateway.IntentGuildMessages,
				gateway.IntentDirectMessages,
			),
		),
		// Listen to the Ready event in order to know when the bot is connected
		bot.WithEventListenerFunc(func(e *events.Ready) {
			fmt.Println("Bot is connected as", e.User.Username)
		}),
```
[Gateway intents](https://discord.com/developers/docs/events/gateway#gateway-intents) tell Discord which events our bot wants to receive. Here we specify that we want to receive events related to guilds (servers), guild messages, and direct messages.

We've also set up an event listener for the `Ready` event, which is triggered when the bot successfully connects to Discord.

After creating the client, we set up a deferred function to ensure that the client is properly closed when the application exits:
```go {filename="main.go", linenos=table, linenostart=50}
	// Ensure we close the client on exit
	defer func() {
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		client.Close(ctx)
	}()
```

We then try to connect to the gateway
```go {filename="main.go", linenos=table, linenostart=57, hl_lines=[4]}
	// Connect to the gateway
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err = client.OpenGateway(ctx); err != nil {
		panic(err)
	}
```

Finally, the bot keeps running until you press `CTRL+C` (or the process receives a termination signal), and the deferred `client.Close` shuts everything down cleanly.

And if everything works correctly, our bot is now ready to run and connect to Discord!

## Running your application

If you've been following along, your project structure should now look like this

{{< filetree/container >}}
  {{< filetree/folder name="awesome-discord-bot" >}}
    {{< filetree/file name=".gitignore" >}}
    {{< filetree/file name="config.example.toml" >}}
    {{< filetree/file name="config.go" >}}
    {{< filetree/file name="config.toml" >}}
    {{< filetree/file name="go.mod" >}}
    {{< filetree/file name="go.sum">}}
    {{< filetree/file name="main.go" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

Head to the terminal and run the following command inside your project directory to run your bot. `go run .` builds all `.go` files in the folder, so `main.go` and `config.go` together:

```sh
go run .
```

If your config file lives somewhere else, pass its path with the flag:

```sh
go run . --config path/to/config.toml
```

If everything is set up correctly, you should see something like this, including the username you've set for your bot:
```text
Bot is now running. Press CTRL+C to exit.
Bot is connected as YourBotName
```

{{< callout type="info" >}}
If you see `failed to open config`, run the command from your project folder (or pass `--config`). `failed to decode config` means the file has a typo, an unknown key or a quoted ID. If you see an authentication error, double-check that you copied the whole token into `config.toml`.
{{< /callout >}}

Congratulations! You've successfully set up the main file for your DisGo bot and connected it to Discord.

{{< callout type="error" emoji="⚠️" >}}
  **Remember**, never share your bot token with anyone or expose it in public repositories, and keep `config.toml` out of Git. Keep it secure!
{{< /callout >}}

Now we have a bot, but it doesn't do much yet. In the next section, we'll start adding some functionality to our bot!
