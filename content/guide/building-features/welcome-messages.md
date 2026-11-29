---
title: Welcome Messages
weight: 1
description: Greet new members with an embed in a channel of your choice and say goodbye when they leave.
prev: guide/disgo-bot/setting-up-your-bot/next-steps
next: guide/building-features/moderation
---

Time to build our first real feature! We'll teach **awesome-discord-bot** to greet everyone who joins your server with a nice embed showing their avatar and the member count, and to say goodbye when someone leaves. Admins pick the channel with a `/set-welcome-channel` command.

You'll learn how to:

- enable a **privileged intent** (Server Members),
- listen to the `GuildMemberJoin` and `GuildMemberLeave` events,
- build **embeds**,
- create a command with a **channel option** that only Discord admins can see,
- safely share state between event listeners and commands.

This guide builds on the bot from [Setting up your bot](/guide/disgo-bot/setting-up-your-bot/project-setup), so you should already have a `main.go` and a `commands/` package.

{{% steps %}}

### Enable the Server Members intent

Discord doesn't send member join and leave events to every bot. They require the **Server Members** intent, which is *privileged*: you have to switch it on in the developer portal before your bot may use it.

Open the [developer portal](https://discord.com/developers/applications), select your application, go to **Bot**, scroll to *Privileged Gateway Intents* and enable **Server Members Intent**. Don't forget to save.

Then add `gateway.IntentGuildMembers` to the intents in your `main.go`:

```go {filename="main.go", hl_lines=[6]}
		bot.WithGatewayConfigOpts(
			gateway.WithIntents(
				gateway.IntentGuilds,
				gateway.IntentGuildMessages,
				gateway.IntentDirectMessages,
				gateway.IntentGuildMembers,
			),
		),
```

{{< callout type="warning" >}}
If you request a privileged intent in code but didn't enable it in the portal, Discord closes the connection and `client.OpenGateway` fails with a *disallowed intents* error. Once your bot is in 100 or more servers, you also need Discord's approval to keep using privileged intents.
{{< /callout >}}

### Cache guilds for the member count

We want to show *"You are member #123"*. DisGo caches nothing by default, so let's tell it to cache guilds. A cached guild knows its name and member count, and DisGo keeps the count up to date when members join or leave.

```go {filename="main.go", hl_lines=["3-5"]}
	client, err := disgo.New(cfg.Bot.Token,
		// ... intents ...
		bot.WithCacheConfigOpts(
			cache.WithCaches(cache.FlagGuilds),
		),
		// ...
	)
```

Add `"github.com/disgoorg/disgo/cache"` to your imports. Guild data arrives through the `IntentGuilds` intent, which we already have. Learn more in [Caching](/docs/disgo/cache).

### Store the welcome channel

Each server should be able to choose its own welcome channel, so we need a place to remember *guild ID → channel ID*. We'll use a map.

There's one catch: DisGo handles events and interactions on different goroutines, so our command handler might write to the map while an event listener reads from it. Go maps aren't safe for that, so we protect the map with a [`sync.RWMutex`](https://pkg.go.dev/sync#RWMutex).

Create a new file `commands/welcome.go`:

```go {filename="commands/welcome.go"}
package commands

import (
	"sync"

	"github.com/disgoorg/snowflake/v2"
)

// Welcome greets new members and says goodbye to members who leave.
type Welcome struct {
	mu       sync.RWMutex
	channels map[snowflake.ID]snowflake.ID // guild ID -> welcome channel ID
}

func NewWelcome() *Welcome {
	return &Welcome{
		channels: make(map[snowflake.ID]snowflake.ID),
	}
}

func (w *Welcome) setChannel(guildID snowflake.ID, channelID snowflake.ID) {
	w.mu.Lock()
	defer w.mu.Unlock()
	w.channels[guildID] = channelID
}

func (w *Welcome) channel(guildID snowflake.ID) (snowflake.ID, bool) {
	w.mu.RLock()
	defer w.mu.RUnlock()
	channelID, ok := w.channels[guildID]
	return channelID, ok
}
```

`Lock` is for writing, `RLock` for reading — many readers can hold the lock at the same time, but a writer has it to itself.

{{< callout type="info" >}}
This map lives in memory, so the settings are **gone when the bot restarts**. That's fine for learning, but a real bot should store them in a database (for example SQLite or PostgreSQL) and load them on startup. Because all access goes through `setChannel` and `channel`, you'd only need to change these two methods.
{{< /callout >}}

### Create the /set-welcome-channel command

Now the command admins use to choose the channel. Add this to `commands/welcome.go`:

```go {filename="commands/welcome.go"}
var setWelcomeChannelCommand = discord.SlashCommandCreate{
	Name:        "set-welcome-channel",
	Description: "Set the channel where new members are greeted",
	Options: []discord.ApplicationCommandOption{
		discord.ApplicationCommandOptionChannel{
			Name:         "channel",
			Description:  "The channel to send welcome messages to",
			Required:     true,
			ChannelTypes: []discord.ChannelType{discord.ChannelTypeGuildText},
		},
	},
	// Only members with "Manage Server" see this command by default
	DefaultMemberPermissions: omit.NewPtr(discord.PermissionManageGuild),
	// This command makes no sense in DMs
	Contexts: []discord.InteractionContextType{discord.InteractionContextTypeGuild},
}
```

A few new things here:

- `ApplicationCommandOptionChannel` lets the user pick a channel. `ChannelTypes` restricts the picker to **text channels**, so nobody can choose a voice channel or category.
- `DefaultMemberPermissions` hides the command from everyone without the *Manage Server* permission. It's wrapped in `omit.NewPtr` because Discord treats "not set" and `0` differently. Run `go get github.com/disgoorg/omit` if your editor can't find the package.
- `Contexts` makes the command available in servers only.

Next, register the command by adding it to the `Commands` slice in `commands/commands.go`:

```go {filename="commands/commands.go", hl_lines=[6]}
var Commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "ping",
		Description: "Respond with Pong!",
	},
	setWelcomeChannelCommand,
}
```

The handler is a **method** on our `Welcome` type, so it can reach the map:

```go {filename="commands/welcome.go"}
// SetChannelHandler handles the /set-welcome-channel command.
func (w *Welcome) SetChannelHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	guildID := e.GuildID()
	if guildID == nil {
		return e.CreateMessage(discord.NewMessageCreate().
			WithContent("This command only works in servers.").
			WithEphemeral(true),
		)
	}

	channel := data.Channel("channel")
	w.setChannel(*guildID, channel.ID)

	return e.CreateMessage(discord.NewMessageCreate().
		WithContentf("Done! I'll greet new members in %s.", discord.ChannelMention(channel.ID)).
		WithEphemeral(true),
	)
}
```

`data.Channel("channel")` returns the channel the admin picked. We reply with an **ephemeral** message (only the admin sees it), so we don't clutter the chat.

### Greet new members

Now the fun part. When someone joins, DisGo emits an [`events.GuildMemberJoin`](https://pkg.go.dev/github.com/disgoorg/disgo/events#GuildMemberJoin) event with the new `Member`:

```go {filename="commands/welcome.go"}
// memberCount returns the cached name and member count of a guild.
func memberCount(e *events.GenericEvent, guildID snowflake.ID) (string, int) {
	guild, ok := e.Client().Caches.Guild(guildID)
	if !ok {
		return "the server", 0
	}
	return guild.Name, guild.MemberCount
}

// OnMemberJoin is called whenever someone joins a server the bot is in.
func (w *Welcome) OnMemberJoin(e *events.GuildMemberJoin) {
	channelID, ok := w.channel(e.GuildID)
	if !ok {
		return // no welcome channel configured for this server
	}

	guildName, count := memberCount(e.GenericEvent, e.GuildID)

	embed := discord.NewEmbed().
		WithTitlef("Welcome to %s!", guildName).
		WithDescriptionf("Hey %s, we're glad you're here! 👋", e.Member.Mention()).
		WithThumbnail(e.Member.EffectiveAvatarURL(discord.WithSize(256))).
		WithColor(0x57F287).
		WithFooterText(fmt.Sprintf("You are member #%d", count)).
		WithTimestamp(time.Now())

	_, err := e.Client().Rest.CreateMessage(channelID, discord.NewMessageCreate().
		WithContent(e.Member.Mention()). // mentions in embeds don't ping, so ping in the content
		WithEmbeds(embed),
	)
	if err != nil {
		slog.Error("failed to send welcome message", slog.Any("err", err))
	}
}
```

Let's go through it:

- If the server has no welcome channel, we simply do nothing.
- `discord.NewEmbed()` starts an empty [embed](/docs/disgo/rest#embeds) and each `With…` method returns an updated copy. `WithThumbnail` shows the member's avatar in the top right corner.
- `EffectiveAvatarURL` returns the member's server avatar, their user avatar, or Discord's default avatar — so it always returns a usable URL. `discord.WithSize(256)` asks Discord's CDN for a 256×256 image.
- Event listeners can't "reply" like interactions can, so we send a normal message with `e.Client().Rest.CreateMessage`.
- Mentions inside embeds are displayed but never notify anyone. That's why we also put the mention into the message content.

### Say goodbye

Leaving members trigger [`events.GuildMemberLeave`](https://pkg.go.dev/github.com/disgoorg/disgo/events#GuildMemberLeave). It has a `User` instead of a `Member`, because the person isn't a member anymore:

```go {filename="commands/welcome.go"}
// OnMemberLeave is called whenever someone leaves (or is kicked/banned from) a server.
func (w *Welcome) OnMemberLeave(e *events.GuildMemberLeave) {
	channelID, ok := w.channel(e.GuildID)
	if !ok {
		return
	}

	_, count := memberCount(e.GenericEvent, e.GuildID)

	embed := discord.NewEmbed().
		WithDescriptionf("**%s** has left the server. We're now %d members.", e.User.EffectiveName(), count).
		WithThumbnail(e.User.EffectiveAvatarURL(discord.WithSize(256))).
		WithColor(0xED4245)

	_, err := e.Client().Rest.CreateMessage(channelID, discord.NewMessageCreate().WithEmbeds(embed))
	if err != nil {
		slog.Error("failed to send goodbye message", slog.Any("err", err))
	}
}
```

We use the name instead of a mention here: mentioning someone who already left isn't very useful. Note that kicks and bans also trigger this event.

### Wire it all up

Finally, create a `Welcome` in `main.go`, route the command to its method and register both event listeners:

```go {filename="main.go"}
	welcome := commands.NewWelcome()

	h := handler.New()
	h.SlashCommand("/ping", commands.PingCommandHandler)
	h.SlashCommand("/set-welcome-channel", welcome.SetChannelHandler)

	client, err := disgo.New(cfg.Bot.Token,
		// ... intents and cache ...
		bot.WithEventListeners(h),
		bot.WithEventListenerFunc(welcome.OnMemberJoin),
		bot.WithEventListenerFunc(welcome.OnMemberLeave),
	)
```

Because both the command handler and the listeners use the **same** `welcome` value, they share the same map.

### Try it out

Run your bot with `go run .`, use `/set-welcome-channel` and pick a channel. Then invite an alt account (or ask a friend) to join and leave your server. 🎉

If nothing happens, check that the Server Members intent is enabled in the portal *and* in your code, and that your bot can send messages and embed links in the chosen channel — the error is logged in your terminal otherwise.

{{% /steps %}}

## Full code

Here's everything in one place. If you did the [buttons exercise](/guide/disgo-bot/setting-up-your-bot/next-steps), keep your extra ping routes as well.

{{< filetree/container >}}
  {{< filetree/folder name="awesome-discord-bot" >}}
    {{< filetree/folder name="commands" >}}
      {{< filetree/file name="commands.go" >}}
      {{< filetree/file name="welcome.go" >}}
    {{< /filetree/folder >}}
    {{< filetree/file name=".gitignore" >}}
    {{< filetree/file name="config.example.toml" >}}
    {{< filetree/file name="config.go" >}}
    {{< filetree/file name="config.toml" >}}
    {{< filetree/file name="go.mod" >}}
    {{< filetree/file name="go.sum" >}}
    {{< filetree/file name="main.go" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

{{< details title="commands/commands.go" closed="true" >}}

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
	setWelcomeChannelCommand,
}

func PingCommandHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Pong!",
	})
}
```

{{< /details >}}

{{< details title="commands/welcome.go" >}}

```go {filename="commands/welcome.go"}
package commands

import (
	"fmt"
	"log/slog"
	"sync"
	"time"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/omit"
	"github.com/disgoorg/snowflake/v2"
)

var setWelcomeChannelCommand = discord.SlashCommandCreate{
	Name:        "set-welcome-channel",
	Description: "Set the channel where new members are greeted",
	Options: []discord.ApplicationCommandOption{
		discord.ApplicationCommandOptionChannel{
			Name:         "channel",
			Description:  "The channel to send welcome messages to",
			Required:     true,
			ChannelTypes: []discord.ChannelType{discord.ChannelTypeGuildText},
		},
	},
	// Only members with "Manage Server" see this command by default
	DefaultMemberPermissions: omit.NewPtr(discord.PermissionManageGuild),
	// This command makes no sense in DMs
	Contexts: []discord.InteractionContextType{discord.InteractionContextTypeGuild},
}

// Welcome greets new members and says goodbye to members who leave.
type Welcome struct {
	mu       sync.RWMutex
	channels map[snowflake.ID]snowflake.ID // guild ID -> welcome channel ID
}

func NewWelcome() *Welcome {
	return &Welcome{
		channels: make(map[snowflake.ID]snowflake.ID),
	}
}

func (w *Welcome) setChannel(guildID snowflake.ID, channelID snowflake.ID) {
	w.mu.Lock()
	defer w.mu.Unlock()
	w.channels[guildID] = channelID
}

func (w *Welcome) channel(guildID snowflake.ID) (snowflake.ID, bool) {
	w.mu.RLock()
	defer w.mu.RUnlock()
	channelID, ok := w.channels[guildID]
	return channelID, ok
}

// SetChannelHandler handles the /set-welcome-channel command.
func (w *Welcome) SetChannelHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	guildID := e.GuildID()
	if guildID == nil {
		return e.CreateMessage(discord.NewMessageCreate().
			WithContent("This command only works in servers.").
			WithEphemeral(true),
		)
	}

	channel := data.Channel("channel")
	w.setChannel(*guildID, channel.ID)

	return e.CreateMessage(discord.NewMessageCreate().
		WithContentf("Done! I'll greet new members in %s.", discord.ChannelMention(channel.ID)).
		WithEphemeral(true),
	)
}

// memberCount returns the cached name and member count of a guild.
func memberCount(e *events.GenericEvent, guildID snowflake.ID) (string, int) {
	guild, ok := e.Client().Caches.Guild(guildID)
	if !ok {
		return "the server", 0
	}
	return guild.Name, guild.MemberCount
}

// OnMemberJoin is called whenever someone joins a server the bot is in.
func (w *Welcome) OnMemberJoin(e *events.GuildMemberJoin) {
	channelID, ok := w.channel(e.GuildID)
	if !ok {
		return // no welcome channel configured for this server
	}

	guildName, count := memberCount(e.GenericEvent, e.GuildID)

	embed := discord.NewEmbed().
		WithTitlef("Welcome to %s!", guildName).
		WithDescriptionf("Hey %s, we're glad you're here! 👋", e.Member.Mention()).
		WithThumbnail(e.Member.EffectiveAvatarURL(discord.WithSize(256))).
		WithColor(0x57F287).
		WithFooterText(fmt.Sprintf("You are member #%d", count)).
		WithTimestamp(time.Now())

	_, err := e.Client().Rest.CreateMessage(channelID, discord.NewMessageCreate().
		WithContent(e.Member.Mention()). // mentions in embeds don't ping, so ping in the content
		WithEmbeds(embed),
	)
	if err != nil {
		slog.Error("failed to send welcome message", slog.Any("err", err))
	}
}

// OnMemberLeave is called whenever someone leaves (or is kicked/banned from) a server.
func (w *Welcome) OnMemberLeave(e *events.GuildMemberLeave) {
	channelID, ok := w.channel(e.GuildID)
	if !ok {
		return
	}

	_, count := memberCount(e.GenericEvent, e.GuildID)

	embed := discord.NewEmbed().
		WithDescriptionf("**%s** has left the server. We're now %d members.", e.User.EffectiveName(), count).
		WithThumbnail(e.User.EffectiveAvatarURL(discord.WithSize(256))).
		WithColor(0xED4245)

	_, err := e.Client().Rest.CreateMessage(channelID, discord.NewMessageCreate().WithEmbeds(embed))
	if err != nil {
		slog.Error("failed to send goodbye message", slog.Any("err", err))
	}
}
```

{{< /details >}}

{{< details title="config.go" closed="true" >}}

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

{{< /details >}}

{{< details title="main.go" closed="true" >}}

```go {filename="main.go"}
package main

import (
	"context"
	"flag"
	"fmt"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/cache"
	"github.com/disgoorg/disgo/events"
	"github.com/disgoorg/disgo/gateway"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/snowflake/v2"

	"awesome-discord-bot/commands"
)

func main() {
	configPath := flag.String("config", "config.toml", "path to the config file")
	flag.Parse()

	cfg, err := LoadConfig(*configPath)
	if err != nil {
		panic(err)
	}

	welcome := commands.NewWelcome()

	h := handler.New()
	h.SlashCommand("/ping", commands.PingCommandHandler)
	h.SlashCommand("/set-welcome-channel", welcome.SetChannelHandler)

	client, err := disgo.New(cfg.Bot.Token,
		bot.WithGatewayConfigOpts(
			gateway.WithIntents(
				gateway.IntentGuilds,
				gateway.IntentGuildMessages,
				gateway.IntentDirectMessages,
				gateway.IntentGuildMembers, // privileged: also enable it in the developer portal!
			),
		),
		// Cache guilds, so we know their name and member count
		bot.WithCacheConfigOpts(
			cache.WithCaches(cache.FlagGuilds),
		),
		bot.WithEventListenerFunc(func(e *events.Ready) {
			fmt.Println("Bot is connected as", e.User.Username)
		}),
		bot.WithEventListeners(h),
		bot.WithEventListenerFunc(welcome.OnMemberJoin),
		bot.WithEventListenerFunc(welcome.OnMemberLeave),
	)
	if err != nil {
		panic(err)
	}

	if err = handler.SyncCommands(client, commands.Commands, []snowflake.ID{cfg.Bot.GuildID}); err != nil {
		panic(err)
	}

	defer func() {
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		client.Close(ctx)
	}()

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err = client.OpenGateway(ctx); err != nil {
		panic(err)
	}

	fmt.Println("Bot is now running. Press CTRL+C to exit.")
	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
	fmt.Println("Shutting down bot...")
}
```

{{< /details >}}

## Ideas to extend it

- **Persist the settings** in a database so they survive restarts.
- Add a `/set-welcome-message` command with a template like `Welcome {user} to {server}!`.
- Give new members a role automatically with `e.Client().Rest.AddMemberRole` (your bot needs *Manage Roles*).
- Send the new member a DM: open a DM channel with `e.Client().Rest.CreateDMChannel(e.Member.User.ID)` and send a message to it. Many users have DMs from servers disabled, so handle the error.
- Skip bots by checking `e.Member.User.Bot`.

## See also

- [Events](/docs/disgo/events) — all events and how listeners work
- [Gateway](/docs/disgo/gateway#privileged-intents) — intents, including privileged ones
- [Caching](/docs/disgo/cache) — what DisGo can keep in memory
- [Application Commands](/docs/disgo/application-commands) — options, permissions and contexts
