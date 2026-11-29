---
title: Slash Commands
prev: guide/disgo-bot/setting-up-your-bot/main-file
next: guide/disgo-bot/setting-up-your-bot/event-handling
weight: 3
---

[Slash commands](https://discord.com/developers/docs/interactions/application-commands) are the go-to way for users to interact with your bot on Discord.

They provide a lot of benefits over traditional message-based commands, such as:
- **Discoverability**: Users can easily find available commands by typing `/` in the chat.
- **Structured Input**: Commands can have predefined options and parameters, reducing user errors.
- **Permissions Handling**: Discord can automatically handle command permissions based on user roles (e.g. some commands are only available to moderators).
- **Autocomplete**: Commands can provide suggestions as users type, making it easier to use complex commands.
- **No privileged intents**: Your bot doesn't need to read every message, so you don't need the *Message Content* intent.

...and more!

## Creating your first Slash Command
Let's create the hello world equivalent of slash commands, aka "The Ping Pong Command".

The user will run the `/ping` command and the bot will respond with `Pong!`.

{{% steps %}}

### Define the Command
```go {filename="main.go"}
var commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "ping",
		Description: "Respond with Pong!",
	},
}
```
A Discord slash command is defined using the `discord.SlashCommandCreate` struct.<br>
It requires a `Name` and a `Description`.<br>
`Name` is what the user will type after the `/` to invoke the command. It must be lowercase and can't contain spaces.

Don't forget to add `"github.com/disgoorg/disgo/discord"` to your imports.

### Create the Command Handler
We defined our command, now we need to create a handler that will be called when a user uses our command.
```go {filename="main.go"}
func pingCommandHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Pong!",
	})
}
```
When a user runs a slash command, Discord sends our bot an *interaction* (DisGo emits it as an `ApplicationCommandInteractionCreate` event). DisGo's [`handler`](/docs/disgo/handler) package takes care of listening for these events and calls the right function for each command.<br>
`data` contains the command's options, and `e.CreateMessage` sends our reply.

{{< callout type="info" >}}
Discord expects a response to every interaction **within 3 seconds**. Learn how to deal with slow commands in [Interactions](/docs/disgo/interactions#deferring).
{{< /callout >}}

### Register the Command
In order to use our command in Discord, we first need to register it with Discord's API.

You can register commands globally (available in all guilds your bot is in) or per-guild (only available in specific guilds).

We're going to take a look at how to register a command in a specific guild first, as it allows for faster testing and iteration. (*Also you don't want to deploy commands globally while you're still testing them!*)
```go {filename="main.go"}
//... inside the main function, before creating the client
h := handler.New()
h.SlashCommand("/ping", pingCommandHandler)

//... when creating the client
	bot.WithEventListeners(h),

//... after creating the client
if err = handler.SyncCommands(client, commands, []snowflake.ID{cfg.Bot.GuildID}); err != nil {
	panic(err)
}
```

This code snippet does a few things:
1. It creates a new handler (a router for interactions) using `handler.New()`.
2. It registers our `pingCommandHandler` function to handle the `/ping` command using `h.SlashCommand`.
3. It adds the handler as an event listener to the bot client using `bot.WithEventListeners(h)`.
4. It synchronizes our defined commands with Discord using `handler.SyncCommands`, specifying the guild ID from our config file where we want to register the command. This needs the client, so it has to come after `disgo.New`.

Don't forget to add `"github.com/disgoorg/disgo/handler"` and `"github.com/disgoorg/snowflake/v2"` to your imports.

{{% /steps %}}

If you've been following along, your updated `main.go` file should now look like this:

```go {filename="main.go", linenos=table, hl_lines=["15", "18-19", "22-27", "29-33", "46-48", "65-66", "72-75"]}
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
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/gateway"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/snowflake/v2"
)

var commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "ping",
		Description: "Respond with Pong!",
	},
}

func pingCommandHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Pong!",
	})
}

func main() {
	// Read the path of our config file from the --config flag
	configPath := flag.String("config", "config.toml", "path to the config file")
	flag.Parse()

	// Load our config file
	cfg, err := LoadConfig(*configPath)
	if err != nil {
		panic(err)
	}

	// Create a new handler and register our command handler
	h := handler.New()
	h.SlashCommand("/ping", pingCommandHandler)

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
		// Route interactions to our handler
		bot.WithEventListeners(h),
	)
	if err != nil {
		panic(err)
	}

	// Register our commands in our test guild
	if err = handler.SyncCommands(client, commands, []snowflake.ID{cfg.Bot.GuildID}); err != nil {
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

Now try to run your bot and use the `/ping` command in your specified guild! You should see your bot respond with `Pong!`. 🏓

{{< callout type="info" emoji="💡">}}
  If you don't see the `/ping` command in your guild, make sure `guild_id` in your `config.toml` is the right server ID and that you invited the bot with the `applications.commands` scope. Then try to refresh Discord (Ctrl + R / ⌘ + R).
{{< /callout >}}

To register your commands **globally** later, pass `nil` instead of the guild IDs: `handler.SyncCommands(client, commands, nil)`. Read more about command options, subcommands, permissions and more in [Application Commands](/docs/disgo/application-commands).

## Creating a Commands Directory
If you've been following this tutorial, our project directory should now look like this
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

All our code is currently in the `main.go` file. While this is fine for small bots, as your bot grows in complexity, it's a good idea to start organizing your code into separate files and directories. This makes it easier to manage and maintain your codebase.

Make a new folder called `📂commands/` in the root of your project directory. This folder will hold all your command-related code.

Make a file in it called `commands.go` that will contain our slash command code. Note that the names start with an uppercase letter now, so they're exported and `main.go` can use them.
```go {filename="commands/commands.go"}
package commands

import (
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
)

var Commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "ping",
		Description: "Respond with Pong!",
	},
}

func PingCommandHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Pong!",
	})
}
```

Then, update your `main.go` file to use the new commands package, and remove the old `commands` variable and `pingCommandHandler` function from it.
```go {filename="main.go", hl_lines=[3, 7, 11]}
import (
	//... other imports
	"awesome-discord-bot/commands"
)

//... inside the main function, before creating the client
h.SlashCommand("/ping", commands.PingCommandHandler)

//... after creating the client
// Register our commands in our test guild
if err = handler.SyncCommands(client, commands.Commands, []snowflake.ID{cfg.Bot.GuildID}); err != nil {
	panic(err)
}
```
The import path is your module name (from `go.mod`) followed by the folder name. Since `main.go` no longer uses the `discord` package directly, remove that import too (or let `goimports` do it for you).

You can choose to add more commands in this file or create separate files for each command as your bot grows.

{{< filetree/container >}}
  {{< filetree/folder name="awesome-discord-bot" >}}
    {{< filetree/folder name="commands" >}}
      {{< filetree/file name="commands.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/file name=".gitignore" >}}
    {{< filetree/file name="config.example.toml" >}}
    {{< filetree/file name="config.go" >}}
    {{< filetree/file name="config.toml" >}}
    {{< filetree/file name="go.mod" >}}
    {{< filetree/file name="go.sum">}}
    {{< filetree/file name="main.go" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}
