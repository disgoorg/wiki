---
title: Application Commands
weight: 6
description: Define slash commands, context menu commands and autocomplete, and register them with Discord.
---

Application commands are the commands users see in Discord's UI: **slash commands** (`/ping`), **user commands** (right-click a user → Apps) and **message commands** (right-click a message → Apps). You describe them with structs from the [`discord`](https://pkg.go.dev/github.com/disgoorg/disgo/discord) package, register them once through the REST API, and then handle the resulting [interactions](/docs/disgo/interactions).

This page covers defining and registering commands. To learn how to respond to them, see [Interactions](/docs/disgo/interactions) and the [handler](/docs/disgo/handler) router.

## Slash commands

A slash command is a `discord.SlashCommandCreate`. `Name` must be lowercase (1-32 characters, no spaces) and `Description` is required (1-100 characters).

```go
var echo = discord.SlashCommandCreate{
	Name:        "echo",
	Description: "Repeats your message",
	Options: []discord.ApplicationCommandOption{
		discord.ApplicationCommandOptionString{
			Name:        "message",
			Description: "What should I say?",
			Required:    true,
			MaxLength:   omit.Ptr(200),
		},
		discord.ApplicationCommandOptionBool{
			Name:        "ephemeral",
			Description: "Only show the reply to you",
		},
	},
}
```

Optional numeric limits are pointers (`*int`, `*float64`). The `omit.Ptr` helper from [`github.com/disgoorg/omit`](/docs/libraries/omit) (already a dependency of DisGo) turns a value into a pointer.

{{< callout type="info" >}}
Required options must come **before** optional ones, otherwise Discord rejects the command.
{{< /callout >}}

### Option types

| Option struct | User enters | Read it with |
| --- | --- | --- |
| `ApplicationCommandOptionString` | text | `data.String` / `data.OptString` |
| `ApplicationCommandOptionInt` | whole number | `data.Int` / `data.OptInt` |
| `ApplicationCommandOptionFloat` | decimal number | `data.Float` / `data.OptFloat` |
| `ApplicationCommandOptionBool` | true/false | `data.Bool` / `data.OptBool` |
| `ApplicationCommandOptionUser` | a user | `data.User` / `data.OptUser`, `data.Member` / `data.OptMember` |
| `ApplicationCommandOptionChannel` | a channel | `data.Channel` / `data.OptChannel` |
| `ApplicationCommandOptionRole` | a role | `data.Role` / `data.OptRole` |
| `ApplicationCommandOptionMentionable` | a user or role | `data.Snowflake` / `data.OptSnowflake`, `data.Mentionable` / `data.OptMentionable` |
| `ApplicationCommandOptionAttachment` | a file upload | `data.Attachment` / `data.OptAttachment` |
| `ApplicationCommandOptionSubCommand` | — | see [subcommands](#subcommands-and-groups) |
| `ApplicationCommandOptionSubCommandGroup` | — | see [subcommands](#subcommands-and-groups) |

Here is a command with every value type and its constraints:

```go
var allOptions = discord.SlashCommandCreate{
	Name:        "options",
	Description: "Shows every option type",
	Options: []discord.ApplicationCommandOption{
		discord.ApplicationCommandOptionString{
			Name:        "text",
			Description: "A string",
			MinLength:   omit.Ptr(2),
			MaxLength:   omit.Ptr(100),
		},
		discord.ApplicationCommandOptionInt{
			Name:        "amount",
			Description: "A whole number between 1 and 10",
			MinValue:    omit.Ptr(1),
			MaxValue:    omit.Ptr(10),
		},
		discord.ApplicationCommandOptionFloat{
			Name:        "ratio",
			Description: "A decimal number",
			MinValue:    omit.Ptr(0.0),
			MaxValue:    omit.Ptr(1.0),
		},
		discord.ApplicationCommandOptionBool{
			Name:        "flag",
			Description: "True or false",
		},
		discord.ApplicationCommandOptionUser{
			Name:        "user",
			Description: "A user (or member, inside a guild)",
		},
		discord.ApplicationCommandOptionChannel{
			Name:         "channel",
			Description:  "A text or voice channel",
			ChannelTypes: []discord.ChannelType{discord.ChannelTypeGuildText, discord.ChannelTypeGuildVoice},
		},
		discord.ApplicationCommandOptionRole{
			Name:        "role",
			Description: "A role",
		},
		discord.ApplicationCommandOptionMentionable{
			Name:        "mentionable",
			Description: "A user or a role",
		},
		discord.ApplicationCommandOptionAttachment{
			Name:        "file",
			Description: "Any file",
		},
	},
}
```

`ChannelTypes` limits which channels show up in the picker.

### Choices

String, int and float options can offer a fixed list of up to 25 choices. The user sees `Name`, your bot receives `Value`:

```go
var pizza = discord.SlashCommandCreate{
	Name:        "pizza",
	Description: "Order a pizza",
	Options: []discord.ApplicationCommandOption{
		discord.ApplicationCommandOptionString{
			Name:        "size",
			Description: "Pick a size",
			Required:    true,
			Choices: []discord.ApplicationCommandOptionChoiceString{
				{Name: "Small", Value: "s"},
				{Name: "Medium", Value: "m"},
				{Name: "Large", Value: "l"},
			},
		},
	},
}
```

Use `ApplicationCommandOptionChoiceInt` and `ApplicationCommandOptionChoiceFloat` for the other types.

## Subcommands and groups

Subcommands group related actions under one command, e.g. `/settings show` and `/settings prefix set`. A command can contain subcommands and subcommand groups (which contain subcommands), but once it has subcommands it can't have other options at the top level.

```go
var settings = discord.SlashCommandCreate{
	Name:        "settings",
	Description: "Manage bot settings",
	Options: []discord.ApplicationCommandOption{
		discord.ApplicationCommandOptionSubCommand{
			Name:        "show",
			Description: "Show the current settings",
		},
		discord.ApplicationCommandOptionSubCommandGroup{
			Name:        "prefix",
			Description: "Manage the prefix",
			Options: []discord.ApplicationCommandOptionSubCommand{
				{
					Name:        "set",
					Description: "Set a new prefix",
					Options: []discord.ApplicationCommandOption{
						discord.ApplicationCommandOptionString{
							Name:        "value",
							Description: "The new prefix",
							Required:    true,
						},
					},
				},
				{
					Name:        "reset",
					Description: "Reset the prefix",
				},
			},
		},
	},
}
```

When the command is used, `SlashCommandInteractionData` tells you which subcommand ran via `SubCommandName` and `SubCommandGroupName` (both `*string`) or, more conveniently, `CommandPath()`, which returns e.g. `/settings/prefix/set`. The [handler](/docs/disgo/handler) package routes on exactly that path:

```go
r := handler.New()
r.Route("/settings", func(r handler.Router) {
	r.SlashCommand("/show", onSettingsShow)
	r.SlashCommand("/prefix/set", onPrefixSet)
	r.SlashCommand("/prefix/reset", onPrefixReset)
})
```

## Autocomplete

Set `Autocomplete: true` on a string, int or float option to suggest values while the user types. Discord then sends **autocomplete interactions** that you answer with up to 25 choices. Autocomplete and `Choices` can't be combined, and the user may still submit a value that isn't in your suggestions, so validate it in the command handler.

```go
var fruit = discord.SlashCommandCreate{
	Name:        "fruit",
	Description: "Pick a fruit",
	Options: []discord.ApplicationCommandOption{
		discord.ApplicationCommandOptionString{
			Name:         "name",
			Description:  "Start typing...",
			Required:     true,
			Autocomplete: true,
		},
	},
}

var fruits = []string{"Apple", "Banana", "Cherry", "Grape", "Mango", "Orange", "Peach", "Pear"}

func onFruitAutocomplete(e *handler.AutocompleteEvent) error {
	input := strings.ToLower(e.Data.String("name"))

	choices := make([]discord.AutocompleteChoice, 0, 25)
	for _, f := range fruits {
		if strings.Contains(strings.ToLower(f), input) {
			choices = append(choices, discord.AutocompleteChoiceString{Name: f, Value: f})
		}
		if len(choices) == 25 { // Discord accepts at most 25 choices
			break
		}
	}
	return e.AutocompleteResult(choices)
}

// register both the command and the autocomplete handler on the same path
r.SlashCommand("/fruit", onFruit)
r.Autocomplete("/fruit", onFruitAutocomplete)
```

If a command has several autocomplete options, `e.Data.Focused()` returns the option the user is currently typing in (`.Name`, `.String()`, `.Int()`, ...). Use `AutocompleteChoiceInt` / `AutocompleteChoiceFloat` for numeric options. Autocomplete interactions have the same [3-second deadline](/docs/disgo/interactions#the-3-second-rule) as everything else and can't be deferred, so keep the lookup fast.

## Context menu commands

User and message commands have no description or options; the "argument" is the user or message that was right-clicked. Their names may contain spaces and capital letters.

```go
var userInfo = discord.UserCommandCreate{
	Name: "User Info",
}

var quote = discord.MessageCommandCreate{
	Name: "Quote",
}

func onUserInfo(data discord.UserCommandInteractionData, e *handler.CommandEvent) error {
	user := data.TargetUser()
	return e.CreateMessage(discord.MessageCreate{
		Content: fmt.Sprintf("%s was created at %s", user.Username, user.CreatedAt()),
		Flags:   discord.MessageFlagEphemeral,
	})
}

func onQuote(data discord.MessageCommandInteractionData, e *handler.CommandEvent) error {
	msg := data.TargetMessage()
	return e.CreateMessage(discord.MessageCreate{
		Content: fmt.Sprintf("> %s\n- %s", msg.Content, msg.Author.Mention()),
	})
}

r.UserCommand("/User Info", onUserInfo)
r.MessageCommand("/Quote", onQuote)
```

`UserCommandInteractionData` also has `TargetMember()` (inside guilds) and `TargetID()`.

## Permissions, contexts and install types

All command structs (`SlashCommandCreate`, `UserCommandCreate`, `MessageCommandCreate`) share these fields:

### Default member permissions

`DefaultMemberPermissions` hides the command from members who lack the given permissions. Server admins can override this later in *Server Settings → Integrations*, so treat it as a sensible default, not as security. Re-check permissions in your handler for anything destructive.

```go
var purge = discord.SlashCommandCreate{
	Name:                     "purge",
	Description:              "Delete messages",
	DefaultMemberPermissions: omit.NewPtr(discord.PermissionManageMessages),
	Contexts:                 []discord.InteractionContextType{discord.InteractionContextTypeGuild},
}
```

The field is an `omit.Omit[*discord.Permissions]` because Discord distinguishes "not set" (everyone can use it) from `0` (only admins): use `omit.NewPtr(discord.PermissionsNone)` for admin-only commands.

### Contexts and integration types

Apps can be installed to a **guild** (the classic bot) or to a **user** (the command then follows the user everywhere, even into servers your bot isn't in and into DMs). `IntegrationTypes` says which installs offer the command, `Contexts` says where it can be used:

```go
var roll = discord.SlashCommandCreate{
	Name:        "roll",
	Description: "Roll a dice, anywhere",
	IntegrationTypes: []discord.ApplicationIntegrationType{
		discord.ApplicationIntegrationTypeGuildInstall,
		discord.ApplicationIntegrationTypeUserInstall,
	},
	Contexts: []discord.InteractionContextType{
		discord.InteractionContextTypeGuild,          // servers
		discord.InteractionContextTypeBotDM,          // DMs with your bot
		discord.InteractionContextTypePrivateChannel, // other DMs and group DMs (user installs only)
	},
}
```

{{< callout type="warning" >}}
User-installed commands can run in servers your bot is **not** a member of. Your bot then has no access to that guild through the REST API or gateway — you can only reply to the interaction itself. Enable *User Install* under *Installation* in the developer portal for these to show up.
{{< /callout >}}

### NSFW

`NSFW: omit.Ptr(true)` restricts a command to age-restricted channels.

## Localization

Names and descriptions of commands, options and choices can be translated. Discord shows the variant matching the user's client language and falls back to `Name`/`Description`.

```go
var hello = discord.SlashCommandCreate{
	Name: "hello",
	NameLocalizations: map[discord.Locale]string{
		discord.LocaleGerman: "hallo",
		discord.LocaleFrench: "bonjour",
	},
	Description: "Say hello",
	DescriptionLocalizations: map[discord.Locale]string{
		discord.LocaleGerman: "Sag hallo",
		discord.LocaleFrench: "Dis bonjour",
	},
}
```

Your handler still receives the **default** names (`hello`), so routing isn't affected. The user's language is available as `e.Locale()` on the interaction. See [`_examples/application_commands/localization`](https://github.com/disgoorg/disgo/tree/master/_examples/application_commands/localization) for a full example.

## Registering commands

Commands have to be uploaded to Discord before they show up. There are two scopes:

- **Guild commands** are only available in one guild and update instantly. Use them while developing.
- **Global commands** are available everywhere the app is installed (including DMs and user installs). Changes can take a moment to show up in clients.

The easiest way is `handler.SyncCommands`. It **overwrites** the full command list: commands not in the slice are deleted.

```go
commands := []discord.ApplicationCommandCreate{echo, allOptions, pizza, settings, fruit, userInfo, quote, purge, roll, hello}

// guild commands: pass the guild IDs
if err := handler.SyncCommands(client, commands, []snowflake.ID{guildID}); err != nil {
	slog.Error("failed to sync commands", slog.Any("err", err))
}

// global commands: pass nil (or an empty slice)
if err := handler.SyncCommands(client, commands, nil); err != nil {
	slog.Error("failed to sync commands", slog.Any("err", err))
}
```

`SyncCommands` is a thin wrapper around the [REST client](/docs/disgo/rest). You can call the bulk-overwrite endpoints directly, or use `CreateGlobalCommand`, `UpdateGuildCommand`, `DeleteGlobalCommand`, `GetGuildCommands` and friends for single commands:

```go
// bulk overwrite
if _, err := client.Rest.SetGuildCommands(client.ApplicationID, guildID, commands); err != nil {
	slog.Error("failed to set guild commands", slog.Any("err", err))
}
if _, err := client.Rest.SetGlobalCommands(client.ApplicationID, commands); err != nil {
	slog.Error("failed to set global commands", slog.Any("err", err))
}

// remove all guild commands again
if _, err := client.Rest.SetGuildCommands(client.ApplicationID, guildID, []discord.ApplicationCommandCreate{}); err != nil {
	slog.Error("failed to clear guild commands", slog.Any("err", err))
}
```

{{< callout type="info" >}}
Registering the same commands both globally and in a guild shows them **twice** in that guild. When you switch from guild to global commands, clear the guild commands as shown above. Command creation is rate limited — sync on startup (or from a separate deploy step), not in a loop.
{{< /callout >}}

## Reading options

Every getter comes in two flavours: `data.String("name")` returns the zero value if the option wasn't provided, `data.OptString("name")` additionally returns whether it was present — use the `Opt` variant for optional options.

```go
func onOptions(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	var sb strings.Builder
	if text, ok := data.OptString("text"); ok {
		fmt.Fprintf(&sb, "text: %s\n", text)
	}
	if amount, ok := data.OptInt("amount"); ok {
		fmt.Fprintf(&sb, "amount: %d\n", amount)
	}
	if user, ok := data.OptUser("user"); ok {
		fmt.Fprintf(&sb, "user: %s\n", user.Mention())
	}
	if member, ok := data.OptMember("user"); ok { // only inside guilds
		fmt.Fprintf(&sb, "member permissions: %s\n", member.Permissions)
	}
	if channel, ok := data.OptChannel("channel"); ok {
		fmt.Fprintf(&sb, "channel: %s (type %d)\n", channel.Name, channel.Type)
	}
	if file, ok := data.OptAttachment("file"); ok {
		fmt.Fprintf(&sb, "file: %s (%d bytes)\n", file.Filename, file.Size)
	}
	if sb.Len() == 0 {
		sb.WriteString("no options given")
	}
	return e.CreateMessage(discord.MessageCreate{Content: sb.String()})
}
```

Without the handler package you get the same data from the raw event:

```go
func onCommand(e *events.ApplicationCommandInteractionCreate) {
	data, ok := e.Data.(discord.SlashCommandInteractionData)
	if !ok || data.CommandName() != "pizza" {
		return
	}
	if err := e.CreateMessage(discord.MessageCreate{
		Content: "One " + data.String("size") + " pizza coming up!",
	}); err != nil {
		e.Client().Logger.Error("failed to respond", slog.Any("err", err))
	}
}
```

`e.SlashCommandInteractionData()` is a shortcut for the type assertion, but it panics if the interaction is a user or message command.

## Full example

{{< details title="main.go" >}}
```go {filename="main.go"}
package main

import (
	"context"
	"log/slog"
	"os"
	"os/signal"
	"syscall"

	"github.com/disgoorg/omit"
	"github.com/disgoorg/snowflake/v2"

	"github.com/disgoorg/disgo"
	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
)

var (
	token   = os.Getenv("DISCORD_BOT_TOKEN")
	guildID = snowflake.GetEnv("DISCORD_GUILD_ID")

	commands = []discord.ApplicationCommandCreate{
		discord.SlashCommandCreate{
			Name:        "echo",
			Description: "Repeats your message",
			Options: []discord.ApplicationCommandOption{
				discord.ApplicationCommandOptionString{
					Name:        "message",
					Description: "What should I say?",
					Required:    true,
					MaxLength:   omit.Ptr(200),
				},
				discord.ApplicationCommandOptionBool{
					Name:        "ephemeral",
					Description: "Only show the reply to you",
				},
			},
		},
		discord.UserCommandCreate{
			Name: "User Info",
		},
	}
)

func main() {
	r := handler.New()
	r.SlashCommand("/echo", onEcho)
	r.UserCommand("/User Info", onUserInfo)

	client, err := disgo.New(token,
		bot.WithDefaultGateway(),
		bot.WithEventListeners(r),
	)
	if err != nil {
		slog.Error("error while building client", slog.Any("err", err))
		return
	}
	defer client.Close(context.TODO())

	if err = handler.SyncCommands(client, commands, []snowflake.ID{guildID}); err != nil {
		slog.Error("error while syncing commands", slog.Any("err", err))
		return
	}

	if err = client.OpenGateway(context.TODO()); err != nil {
		slog.Error("error while connecting to gateway", slog.Any("err", err))
		return
	}

	slog.Info("bot is running, press CTRL-C to exit")
	s := make(chan os.Signal, 1)
	signal.Notify(s, syscall.SIGINT, syscall.SIGTERM)
	<-s
}

func onEcho(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: data.String("message"),
	}.WithEphemeral(data.Bool("ephemeral")))
}

func onUserInfo(data discord.UserCommandInteractionData, e *handler.CommandEvent) error {
	user := data.TargetUser()
	return e.CreateMessage(discord.MessageCreate{
		Content: user.Username + " was created at " + user.CreatedAt().String(),
		Flags:   discord.MessageFlagEphemeral,
	})
}
```
{{< /details >}}

## See also

- [Interactions](/docs/disgo/interactions) — responding, deferring, follow-ups
- [Handler](/docs/disgo/handler) — routing commands, components and modals
- [HTTP interactions](/docs/disgo/http-interactions) — receive commands via webhook instead of the gateway
- [`_examples/application_commands`](https://github.com/disgoorg/disgo/tree/master/_examples/application_commands)
- Discord docs: [Application Commands](https://discord.com/developers/docs/interactions/application-commands)
