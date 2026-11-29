---
title: Role Picker
weight: 3
description: Let members assign roles to themselves with a select menu or toggle buttons that keep working after restarts.
prev: guide/building-features/moderation
next: guide/building-features/feedback-form
---

Self-assignable roles are a classic: members pick their pronouns, favourite games or which announcements they want to be pinged for, and nobody has to hand out roles manually. In this guide, admins use `/role-menu` to post a message like this:

- a **select menu** where members tick the roles they want (and untick the ones they don't), or
- a row of **buttons** that toggle one role each.

You'll learn how to send [components](/docs/disgo/components), route them with **custom ID variables**, add and remove roles through the REST API, and why stateless custom IDs make your components survive bot restarts.

{{% steps %}}

### Give your bot Manage Roles

To hand out roles, your bot needs the **Manage Roles** permission. And just like with [moderation](/guide/building-features/moderation), the **role hierarchy** applies: a bot can only give or take roles that are **below its own highest role**.

Go to *Server Settings → Roles*, enable **Manage Roles** for your bot's role, and drag the bot's role above all roles it should hand out.

{{< callout type="info" >}}
Bots can never assign *managed* roles (roles that belong to an integration like another bot, or the *Server Booster* role) or `@everyone`. We'll reject those when the menu is created.
{{< /callout >}}

### Define the /role-menu command

Create `commands/roles.go`. The command takes a group name (like `pings` or `colors`), a style and up to five roles:

```go {filename="commands/roles.go"}
var roleMenuRoleOptions = []string{"role1", "role2", "role3", "role4", "role5"}

var roleMenuCommand = discord.SlashCommandCreate{
	Name:        "role-menu",
	Description: "Post a menu members can use to pick their own roles",
	Options: []discord.ApplicationCommandOption{
		discord.ApplicationCommandOptionString{
			Name:        "group",
			Description: "A short name for this menu, e.g. pings or colors",
			Required:    true,
			MaxLength:   omit.Ptr(32),
		},
		discord.ApplicationCommandOptionString{
			Name:        "style",
			Description: "How members pick their roles",
			Required:    true,
			Choices: []discord.ApplicationCommandOptionChoiceString{
				{Name: "Select menu", Value: "select"},
				{Name: "Buttons", Value: "buttons"},
			},
		},
		discord.ApplicationCommandOptionRole{Name: "role1", Description: "A self-assignable role", Required: true},
		discord.ApplicationCommandOptionRole{Name: "role2", Description: "A self-assignable role"},
		discord.ApplicationCommandOptionRole{Name: "role3", Description: "A self-assignable role"},
		discord.ApplicationCommandOptionRole{Name: "role4", Description: "A self-assignable role"},
		discord.ApplicationCommandOptionRole{Name: "role5", Description: "A self-assignable role"},
	},
	DefaultMemberPermissions: omit.NewPtr(discord.PermissionManageRoles),
	Contexts:                 []discord.InteractionContextType{discord.InteractionContextTypeGuild},
}
```

`ApplicationCommandOptionRole` shows a role picker. Only members with *Manage Roles* see the command by default. Add `roleMenuCommand` to the `Commands` slice in `commands/commands.go`.

### Post the menu

The command handler collects the roles, builds the components and posts the menu as a normal message in the channel:

```go {filename="commands/roles.go"}
// ephemeral builds a message only the user who clicked can see.
func ephemeral(format string, a ...any) discord.MessageCreate {
	return discord.NewMessageCreate().WithContentf(format, a...).WithEphemeral(true)
}

// RoleMenuHandler handles /role-menu and posts the role picker message.
func RoleMenuHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	group := data.String("group")
	if strings.Contains(group, "/") {
		return e.CreateMessage(ephemeral("The group name can't contain `/`."))
	}

	var roles []discord.Role
	for _, name := range roleMenuRoleOptions {
		role, ok := data.OptRole(name)
		if !ok {
			continue
		}
		// Integration roles (e.g. other bots) and @everyone can't be given to members.
		if role.Managed || role.ID == *e.GuildID() {
			return e.CreateMessage(ephemeral("%s can't be self-assigned.", role.Mention()))
		}
		if slices.ContainsFunc(roles, func(r discord.Role) bool { return r.ID == role.ID }) {
			continue // skip duplicates
		}
		roles = append(roles, role)
	}

	message := discord.NewMessageCreate().
		WithEmbeds(discord.NewEmbed().
			WithTitlef("Pick your %s roles", group).
			WithDescription("Use the menu below to add or remove roles. You can change your mind at any time!").
			WithColor(0x5865F2),
		)

	if data.String("style") == "buttons" {
		buttons := make([]discord.InteractiveComponent, 0, len(roles))
		for _, role := range roles {
			// The role ID is stored in the custom ID, e.g. "/roles/toggle/123456789"
			buttons = append(buttons, discord.NewSecondaryButton(role.Name, "/roles/toggle/"+role.ID.String()))
		}
		message = message.AddActionRow(buttons...)
	} else {
		options := make([]discord.StringSelectMenuOption, 0, len(roles))
		for _, role := range roles {
			options = append(options, discord.NewStringSelectMenuOption(role.Name, role.ID.String()))
		}
		message = message.AddActionRow(
			discord.NewStringSelectMenu("/roles/select/"+group, "Choose your roles", options...).
				WithMinValues(0). // allow deselecting everything
				WithMaxValues(len(options)),
		)
	}

	if _, err := e.Client().Rest.CreateMessage(e.Channel().ID(), message); err != nil {
		slog.Error("failed to post role menu", slog.Any("err", err))
		return e.CreateMessage(ephemeral("I couldn't post the role menu here. Do I have permission to send messages in this channel?"))
	}
	return e.CreateMessage(ephemeral("Role menu posted! ✅"))
}
```

What's happening:

- The `@everyone` role has the same ID as the server, that's why we compare `role.ID` with the guild ID.
- Components live in **action rows**. One row holds up to 5 buttons *or* one select menu — conveniently, we have at most 5 roles.
- Each select menu **option** has a label (what members see) and a **value** (what our bot receives). We use the role ID as the value.
- `WithMinValues(0)` lets members deselect everything, and `WithMaxValues(len(options))` lets them pick as many roles as there are.
- The **custom IDs** start with `/`, so the [handler](/docs/disgo/handler) can route them. The select menu's custom ID contains the group name, the buttons' custom IDs contain the role ID.
- We post the menu with `Rest.CreateMessage` instead of replying to the interaction. That way it's a normal message without the *"… used /role-menu"* header, and the admin gets a private confirmation.

Since custom IDs are split at `/` for routing, the group name must not contain one. Custom IDs are also limited to 100 characters, which is why the group name is capped at 32.

### Handle the select menu

When a member closes the select menu, Discord sends a component interaction with the selected **values**. Here's the plan: for each role offered by the menu, add it if it was selected and the member doesn't have it yet, and remove it if it wasn't selected but the member has it.

```go {filename="commands/roles.go"}
// RoleSelectHandler handles selections in a role select menu ("/roles/select/{group}").
func RoleSelectHandler(data discord.SelectMenuInteractionData, e *handler.ComponentEvent) error {
	selectData, ok := data.(discord.StringSelectMenuInteractionData)
	if !ok {
		return nil
	}
	group := e.Vars["group"]

	// Every role this menu offers, read from the menu's options on the message itself.
	var menuRoles []snowflake.ID
	for component := range e.Message.AllComponents() {
		menu, ok := component.(discord.StringSelectMenuComponent)
		if !ok || menu.CustomID != selectData.CustomID() {
			continue
		}
		for _, option := range menu.Options {
			if roleID, err := snowflake.Parse(option.Value); err == nil {
				menuRoles = append(menuRoles, roleID)
			}
		}
	}

	guildID := *e.GuildID()
	member := e.Member()
	reason := rest.WithReason("Role picker: " + group)

	var added, removed []string
	for _, roleID := range menuRoles {
		hasRole := slices.Contains(member.RoleIDs, roleID)
		wantsRole := slices.Contains(selectData.Values, roleID.String())

		var err error
		switch {
		case wantsRole && !hasRole:
			err = e.Client().Rest.AddMemberRole(guildID, member.User.ID, roleID, reason)
			added = append(added, discord.RoleMention(roleID))
		case !wantsRole && hasRole:
			err = e.Client().Rest.RemoveMemberRole(guildID, member.User.ID, roleID, reason)
			removed = append(removed, discord.RoleMention(roleID))
		}
		if err != nil {
			return e.CreateMessage(roleErrorMessage(err))
		}
	}

	if len(added) == 0 && len(removed) == 0 {
		return e.CreateMessage(ephemeral("Nothing changed."))
	}
	var summary string
	if len(added) > 0 {
		summary += fmt.Sprintf("Added: %s\n", strings.Join(added, ", "))
	}
	if len(removed) > 0 {
		summary += fmt.Sprintf("Removed: %s\n", strings.Join(removed, ", "))
	}
	return e.CreateMessage(ephemeral("%s", summary))
}
```

Let's break it down:

- The handler is registered for **all** select menu types, so we first make sure it's a *string* select menu.
- `e.Vars["group"]` contains the `{group}` part of the custom ID. We only use it for the audit-log reason here, but it shows how components carry data.
- Which roles belong to this menu? We simply read the options **from the message** the menu is attached to (`e.Message`). No database needed!
- `e.Member()` is the member who used the menu, including their current `RoleIDs`. No *Server Members* intent or member cache needed either.
- `Rest.AddMemberRole` and `Rest.RemoveMemberRole` change one role at a time. `rest.WithReason` shows up in the audit log again.
- The reply is **ephemeral**, so the channel doesn't fill up with *"Added @Gamer"* messages. Ephemeral messages never ping, so mentioning roles there is fine.

Errors are turned into friendly messages, just like in the moderation guide:

```go {filename="commands/roles.go"}
// roleErrorMessage turns common role errors into a helpful message.
func roleErrorMessage(err error) discord.MessageCreate {
	switch {
	case rest.IsJSONErrorCode(err, rest.JSONErrorCodeLackPermissionsToPerformAction, rest.JSONErrorCodeMissingAccess):
		return ephemeral("I'm not allowed to manage that role. Ask an admin to give me **Manage Roles** and move my role above it.")
	case rest.IsJSONErrorCode(err, rest.JSONErrorCodeUnknownRole):
		return ephemeral("That role doesn't exist anymore.")
	default:
		slog.Error("failed to update roles", slog.Any("err", err))
		return ephemeral("Something went wrong, please try again later.")
	}
}
```

If an admin later moves a role above the bot's role, members get the first message instead of a silent failure.

### The button variant

Buttons are even simpler: each button toggles exactly one role, and the role ID is right there in the custom ID.

```go {filename="commands/roles.go"}
// RoleToggleHandler handles clicks on a role button ("/roles/toggle/{roleID}").
func RoleToggleHandler(data discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	roleID, err := snowflake.Parse(e.Vars["roleID"])
	if err != nil {
		return err
	}

	guildID := *e.GuildID()
	member := e.Member()
	reason := rest.WithReason("Role picker")

	if slices.Contains(member.RoleIDs, roleID) {
		if err = e.Client().Rest.RemoveMemberRole(guildID, member.User.ID, roleID, reason); err != nil {
			return e.CreateMessage(roleErrorMessage(err))
		}
		return e.CreateMessage(ephemeral("Removed %s.", discord.RoleMention(roleID)))
	}

	if err = e.Client().Rest.AddMemberRole(guildID, member.User.ID, roleID, reason); err != nil {
		return e.CreateMessage(roleErrorMessage(err))
	}
	return e.CreateMessage(ephemeral("Added %s.", discord.RoleMention(roleID)))
}
```

`snowflake.Parse` turns the string from the custom ID back into an ID.

### Register the routes

In `main.go`, route the command and both component types. The `{group}` and `{roleID}` parts are **path variables**:

```go {filename="main.go"}
	h := handler.New()
	h.SlashCommand("/ping", commands.PingCommandHandler)
	h.SlashCommand("/role-menu", commands.RoleMenuHandler)
	h.SelectMenuComponent("/roles/select/{group}", commands.RoleSelectHandler)
	h.ButtonComponent("/roles/toggle/{roleID}", commands.RoleToggleHandler)
```

A button with the custom ID `/roles/toggle/123456789` matches the second route, and `e.Vars["roleID"]` is `"123456789"`. You don't need any new intents or caches for this feature.

### Try it out

Run `go run .` and use `/role-menu group:pings style:Select menu role1:@Announcements role2:@Events`. Pick some roles, then try the button style too. 🎉

{{% /steps %}}

## Why does it keep working after a restart?

Stop your bot, start it again and click one of the old buttons — it still works! That's because our components are **stateless**: everything the bot needs to know is either in the **custom ID** (`/roles/toggle/123456789`) or on the **message** itself (the select menu options). Nothing is kept in memory, so there is nothing to lose.

Compare that to a bot that remembers "message X belongs to role menu Y" in a map: after a restart the map is empty and all old menus are broken. Whenever you can, put the data you need into the custom ID (up to 100 characters) and keep your component handlers stateless.

{{< callout type="info" >}}
Members only see the select menu's current selection in their own client. Since many members share the same message, the menu can't show each member's roles as pre-selected. That's another reason the reply tells them what changed.
{{< /callout >}}

## Full code

{{< filetree/container >}}
  {{< filetree/folder name="awesome-discord-bot" >}}
    {{< filetree/folder name="commands" >}}
      {{< filetree/file name="commands.go" >}}
      {{< filetree/file name="roles.go" >}}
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

If you followed the previous guides, keep their commands, routes, intents and caches as well — all features work side by side.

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
	roleMenuCommand,
}

func PingCommandHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Pong!",
	})
}
```

{{< /details >}}

{{< details title="commands/roles.go" >}}

```go {filename="commands/roles.go"}
package commands

import (
	"fmt"
	"log/slog"
	"slices"
	"strings"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/disgo/rest"
	"github.com/disgoorg/omit"
	"github.com/disgoorg/snowflake/v2"
)

var roleMenuRoleOptions = []string{"role1", "role2", "role3", "role4", "role5"}

var roleMenuCommand = discord.SlashCommandCreate{
	Name:        "role-menu",
	Description: "Post a menu members can use to pick their own roles",
	Options: []discord.ApplicationCommandOption{
		discord.ApplicationCommandOptionString{
			Name:        "group",
			Description: "A short name for this menu, e.g. pings or colors",
			Required:    true,
			MaxLength:   omit.Ptr(32),
		},
		discord.ApplicationCommandOptionString{
			Name:        "style",
			Description: "How members pick their roles",
			Required:    true,
			Choices: []discord.ApplicationCommandOptionChoiceString{
				{Name: "Select menu", Value: "select"},
				{Name: "Buttons", Value: "buttons"},
			},
		},
		discord.ApplicationCommandOptionRole{Name: "role1", Description: "A self-assignable role", Required: true},
		discord.ApplicationCommandOptionRole{Name: "role2", Description: "A self-assignable role"},
		discord.ApplicationCommandOptionRole{Name: "role3", Description: "A self-assignable role"},
		discord.ApplicationCommandOptionRole{Name: "role4", Description: "A self-assignable role"},
		discord.ApplicationCommandOptionRole{Name: "role5", Description: "A self-assignable role"},
	},
	DefaultMemberPermissions: omit.NewPtr(discord.PermissionManageRoles),
	Contexts:                 []discord.InteractionContextType{discord.InteractionContextTypeGuild},
}

// ephemeral builds a message only the user who clicked can see.
func ephemeral(format string, a ...any) discord.MessageCreate {
	return discord.NewMessageCreate().WithContentf(format, a...).WithEphemeral(true)
}

// RoleMenuHandler handles /role-menu and posts the role picker message.
func RoleMenuHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	group := data.String("group")
	if strings.Contains(group, "/") {
		return e.CreateMessage(ephemeral("The group name can't contain `/`."))
	}

	var roles []discord.Role
	for _, name := range roleMenuRoleOptions {
		role, ok := data.OptRole(name)
		if !ok {
			continue
		}
		// Integration roles (e.g. other bots) and @everyone can't be given to members.
		if role.Managed || role.ID == *e.GuildID() {
			return e.CreateMessage(ephemeral("%s can't be self-assigned.", role.Mention()))
		}
		if slices.ContainsFunc(roles, func(r discord.Role) bool { return r.ID == role.ID }) {
			continue // skip duplicates
		}
		roles = append(roles, role)
	}

	message := discord.NewMessageCreate().
		WithEmbeds(discord.NewEmbed().
			WithTitlef("Pick your %s roles", group).
			WithDescription("Use the menu below to add or remove roles. You can change your mind at any time!").
			WithColor(0x5865F2),
		)

	if data.String("style") == "buttons" {
		buttons := make([]discord.InteractiveComponent, 0, len(roles))
		for _, role := range roles {
			// The role ID is stored in the custom ID, e.g. "/roles/toggle/123456789"
			buttons = append(buttons, discord.NewSecondaryButton(role.Name, "/roles/toggle/"+role.ID.String()))
		}
		message = message.AddActionRow(buttons...)
	} else {
		options := make([]discord.StringSelectMenuOption, 0, len(roles))
		for _, role := range roles {
			options = append(options, discord.NewStringSelectMenuOption(role.Name, role.ID.String()))
		}
		message = message.AddActionRow(
			discord.NewStringSelectMenu("/roles/select/"+group, "Choose your roles", options...).
				WithMinValues(0). // allow deselecting everything
				WithMaxValues(len(options)),
		)
	}

	if _, err := e.Client().Rest.CreateMessage(e.Channel().ID(), message); err != nil {
		slog.Error("failed to post role menu", slog.Any("err", err))
		return e.CreateMessage(ephemeral("I couldn't post the role menu here. Do I have permission to send messages in this channel?"))
	}
	return e.CreateMessage(ephemeral("Role menu posted! ✅"))
}

// roleErrorMessage turns common role errors into a helpful message.
func roleErrorMessage(err error) discord.MessageCreate {
	switch {
	case rest.IsJSONErrorCode(err, rest.JSONErrorCodeLackPermissionsToPerformAction, rest.JSONErrorCodeMissingAccess):
		return ephemeral("I'm not allowed to manage that role. Ask an admin to give me **Manage Roles** and move my role above it.")
	case rest.IsJSONErrorCode(err, rest.JSONErrorCodeUnknownRole):
		return ephemeral("That role doesn't exist anymore.")
	default:
		slog.Error("failed to update roles", slog.Any("err", err))
		return ephemeral("Something went wrong, please try again later.")
	}
}

// RoleSelectHandler handles selections in a role select menu ("/roles/select/{group}").
func RoleSelectHandler(data discord.SelectMenuInteractionData, e *handler.ComponentEvent) error {
	selectData, ok := data.(discord.StringSelectMenuInteractionData)
	if !ok {
		return nil
	}
	group := e.Vars["group"]

	// Every role this menu offers, read from the menu's options on the message itself.
	var menuRoles []snowflake.ID
	for component := range e.Message.AllComponents() {
		menu, ok := component.(discord.StringSelectMenuComponent)
		if !ok || menu.CustomID != selectData.CustomID() {
			continue
		}
		for _, option := range menu.Options {
			if roleID, err := snowflake.Parse(option.Value); err == nil {
				menuRoles = append(menuRoles, roleID)
			}
		}
	}

	guildID := *e.GuildID()
	member := e.Member()
	reason := rest.WithReason("Role picker: " + group)

	var added, removed []string
	for _, roleID := range menuRoles {
		hasRole := slices.Contains(member.RoleIDs, roleID)
		wantsRole := slices.Contains(selectData.Values, roleID.String())

		var err error
		switch {
		case wantsRole && !hasRole:
			err = e.Client().Rest.AddMemberRole(guildID, member.User.ID, roleID, reason)
			added = append(added, discord.RoleMention(roleID))
		case !wantsRole && hasRole:
			err = e.Client().Rest.RemoveMemberRole(guildID, member.User.ID, roleID, reason)
			removed = append(removed, discord.RoleMention(roleID))
		}
		if err != nil {
			return e.CreateMessage(roleErrorMessage(err))
		}
	}

	if len(added) == 0 && len(removed) == 0 {
		return e.CreateMessage(ephemeral("Nothing changed."))
	}
	var summary string
	if len(added) > 0 {
		summary += fmt.Sprintf("Added: %s\n", strings.Join(added, ", "))
	}
	if len(removed) > 0 {
		summary += fmt.Sprintf("Removed: %s\n", strings.Join(removed, ", "))
	}
	return e.CreateMessage(ephemeral("%s", summary))
}

// RoleToggleHandler handles clicks on a role button ("/roles/toggle/{roleID}").
func RoleToggleHandler(data discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	roleID, err := snowflake.Parse(e.Vars["roleID"])
	if err != nil {
		return err
	}

	guildID := *e.GuildID()
	member := e.Member()
	reason := rest.WithReason("Role picker")

	if slices.Contains(member.RoleIDs, roleID) {
		if err = e.Client().Rest.RemoveMemberRole(guildID, member.User.ID, roleID, reason); err != nil {
			return e.CreateMessage(roleErrorMessage(err))
		}
		return e.CreateMessage(ephemeral("Removed %s.", discord.RoleMention(roleID)))
	}

	if err = e.Client().Rest.AddMemberRole(guildID, member.User.ID, roleID, reason); err != nil {
		return e.CreateMessage(roleErrorMessage(err))
	}
	return e.CreateMessage(ephemeral("Added %s.", discord.RoleMention(roleID)))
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

	h := handler.New()
	h.SlashCommand("/ping", commands.PingCommandHandler)
	h.SlashCommand("/role-menu", commands.RoleMenuHandler)
	h.SelectMenuComponent("/roles/select/{group}", commands.RoleSelectHandler)
	h.ButtonComponent("/roles/toggle/{roleID}", commands.RoleToggleHandler)

	client, err := disgo.New(cfg.Bot.Token,
		bot.WithGatewayConfigOpts(
			gateway.WithIntents(
				gateway.IntentGuilds,
				gateway.IntentGuildMessages,
				gateway.IntentDirectMessages,
			),
		),
		bot.WithEventListenerFunc(func(e *events.Ready) {
			fmt.Println("Bot is connected as", e.User.Username)
		}),
		bot.WithEventListeners(h),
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

- Let admins choose the roles with a **role select menu** (`discord.NewRoleSelectMenu`) instead of five command options, so they can pick up to 25 roles at once.
- Add an **emoji** to each option or button with `.WithEmoji(...)`.
- Make a group **exclusive** (e.g. colours) with `WithMaxValues(1)` — and remove the other roles of the group when a member picks one.
- Add a **description** to each select option with `.WithDescription(...)`.
- Require a minimum account age or a "verified" role before members may pick roles.
- Rebuild the menu with [Components V2](/docs/disgo/components#components-v2) for a richer layout.

## See also

- [Components](/docs/disgo/components) — buttons, select menus and custom IDs
- [Handler](/docs/disgo/handler#path-variables) — path variables in routes
- [Interactions](/docs/disgo/interactions) — responding to component interactions
- [REST](/docs/disgo/rest) — `AddMemberRole`, `RemoveMemberRole` and errors
