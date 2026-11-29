---
title: Moderation Commands
linkTitle: Moderation
weight: 2
description: Build /kick, /ban, /timeout and /purge commands with permissions, audit-log reasons and friendly error messages.
prev: guide/building-features/welcome-messages
next: guide/building-features/role-picker
---

Every community bot needs moderation tools. In this guide we'll add four commands to **awesome-discord-bot**:

| Command | What it does | Permission |
| --- | --- | --- |
| `/kick user [reason]` | Removes a member from the server | Kick Members |
| `/ban user [reason] [delete-messages]` | Bans a user and optionally deletes their recent messages | Ban Members |
| `/timeout user duration [reason]` | Mutes a member for a while (or removes a timeout) | Timeout Members |
| `/purge amount` | Bulk deletes the last 1–100 messages in a channel | Manage Messages |

Along the way you'll learn about **user options**, **choices**, `DefaultMemberPermissions`, **audit-log reasons**, the **role hierarchy**, handling Discord's error codes, and **deferring** slow commands.

{{< callout type="warning" >}}
Moderation commands are powerful. Test them on an alt account or a friend who knows what's going on, not on your community's members! 😅
{{< /callout >}}

{{% steps %}}

### Give your bot the permissions

Your bot can only kick, ban, time out or delete messages if *it* has the matching permission. Go to *Server Settings → Roles*, select your bot's role and enable **Kick Members**, **Ban Members**, **Timeout Members** and **Manage Messages**.

There's a second rule, the **role hierarchy**: a bot (or anyone) can only moderate members whose highest role is **below** its own highest role. Drag your bot's role above the roles of the members it should be able to moderate. The server owner can never be moderated.

### Cache guilds and roles

We'll check the role hierarchy ourselves (more on that below), which needs each role's position and the server owner. Let DisGo cache guilds and roles in `main.go`:

```go {filename="main.go"}
	client, err := disgo.New(cfg.Bot.Token,
		// ... intents ...
		bot.WithCacheConfigOpts(
			cache.WithCaches(cache.FlagGuilds, cache.FlagRoles),
		),
		// ...
	)
```

Add `"github.com/disgoorg/disgo/cache"` to your imports if it isn't there yet. Both caches are filled through the `IntentGuilds` intent we already have.

### Define the commands

Create `commands/moderation.go`. Most commands share a `user` and a `reason` option, so we define those once:

```go {filename="commands/moderation.go"}
// Options shared by the moderation commands
var (
	userOption = discord.ApplicationCommandOptionUser{
		Name:        "user",
		Description: "The member to moderate",
		Required:    true,
	}
	reasonOption = discord.ApplicationCommandOptionString{
		Name:        "reason",
		Description: "Why? This shows up in the audit log",
		MaxLength:   omit.Ptr(400),
	}
	guildOnly = []discord.InteractionContextType{discord.InteractionContextTypeGuild}
)

var kickCommand = discord.SlashCommandCreate{
	Name:                     "kick",
	Description:              "Kick a member from the server",
	Options:                  []discord.ApplicationCommandOption{userOption, reasonOption},
	DefaultMemberPermissions: omit.NewPtr(discord.PermissionKickMembers),
	Contexts:                 guildOnly,
}
```

- `ApplicationCommandOptionUser` shows a member picker. Discord sends us the selected **user** and, if they're in the server, their **member** data (roles, nickname, …).
- `MaxLength` keeps the reason short enough for the audit log. `omit.Ptr` just returns a pointer to the value.
- `DefaultMemberPermissions` hides `/kick` from everyone without *Kick Members*.

The other commands use **choices**, so moderators pick from a list instead of typing numbers. The values are in seconds:

```go {filename="commands/moderation.go"}
var banCommand = discord.SlashCommandCreate{
	Name:        "ban",
	Description: "Ban a user from the server",
	Options: []discord.ApplicationCommandOption{
		userOption,
		reasonOption,
		discord.ApplicationCommandOptionInt{
			Name:        "delete-messages",
			Description: "Also delete their recent messages",
			Choices: []discord.ApplicationCommandOptionChoiceInt{
				{Name: "Don't delete any", Value: 0},
				{Name: "Previous hour", Value: 60 * 60},
				{Name: "Previous 24 hours", Value: 24 * 60 * 60},
				{Name: "Previous 7 days", Value: 7 * 24 * 60 * 60},
			},
		},
	},
	DefaultMemberPermissions: omit.NewPtr(discord.PermissionBanMembers),
	Contexts:                 guildOnly,
}
```

`/timeout` works the same way (with a *Remove timeout* choice of `0`), and `/purge` uses `MinValue` and `MaxValue` so Discord only accepts numbers from 1 to 100. You'll find both in the [full code](#full-code) below.

Add all four to the `Commands` slice in `commands/commands.go`:

```go {filename="commands/commands.go", hl_lines=["6-9"]}
var Commands = []discord.ApplicationCommandCreate{
	discord.SlashCommandCreate{
		Name:        "ping",
		Description: "Respond with Pong!",
	},
	kickCommand,
	banCommand,
	timeoutCommand,
	purgeCommand,
}
```

{{< callout type="info" >}}
`DefaultMemberPermissions` is only a *default*: server admins can change who may use a command in *Server Settings → Integrations*. That's why the handlers below still check the role hierarchy before doing anything destructive.
{{< /callout >}}

### Write some helpers

All our replies should be **ephemeral**, so only the moderator sees them. And every action should leave a **reason in the audit log**, so other moderators know who did what and why. Two small helpers:

```go {filename="commands/moderation.go"}
// reply sends an ephemeral message that only the moderator can see.
func reply(e *handler.CommandEvent, format string, a ...any) error {
	return e.CreateMessage(discord.NewMessageCreate().
		WithContentf(format, a...).
		WithEphemeral(true),
	)
}

// auditReason sets the reason shown in the server's audit log.
func auditReason(e *handler.CommandEvent, reason string) rest.RequestOpt {
	if reason == "" {
		reason = "No reason provided"
	}
	return rest.WithReason(fmt.Sprintf("%s: %s", e.User().Username, reason))
}
```

[`rest.WithReason`](https://pkg.go.dev/github.com/disgoorg/disgo/rest#WithReason) is a *request option*: you can pass it as the last argument to any REST method. Since the audit log shows the **bot** as the one who kicked someone, we put the moderator's name in front of the reason.

### Check the bot's permissions

Every interaction tells us which permissions the bot has in the current channel. Checking them first lets us give a clear answer instead of a cryptic error:

```go {filename="commands/moderation.go"}
// botHas reports whether the bot has the given permission in this channel.
func botHas(e *handler.CommandEvent, permission discord.Permissions) bool {
	perms := e.AppPermissions()
	return perms != nil && perms.Has(permission)
}
```

### Check the role hierarchy

Here's a sneaky problem: when your bot kicks someone, Discord checks the **bot's** roles, not the moderator's. Without extra checks, a moderator could use the bot to kick someone *above* them — even an admin. So we check the hierarchy ourselves:

```go {filename="commands/moderation.go"}
// highestRole returns the position of the highest of the given roles.
func highestRole(client *bot.Client, guildID snowflake.ID, roleIDs []snowflake.ID) int {
	highest := 0
	for _, roleID := range roleIDs {
		if role, ok := client.Caches.Role(guildID, roleID); ok && role.Position > highest {
			highest = role.Position
		}
	}
	return highest
}

// checkHierarchy returns why the moderator may not act on target,
// or an empty string if they may.
func checkHierarchy(e *handler.CommandEvent, target discord.Member) string {
	moderator := e.Member()
	switch target.User.ID {
	case moderator.User.ID:
		return "You can't use this on yourself."
	case e.Client().ApplicationID:
		return "Nice try, but I'm not going to do that to myself."
	}

	guildID := *e.GuildID()
	guild, ok := e.Client().Caches.Guild(guildID)
	if !ok {
		return "I couldn't check the role hierarchy, please try again in a moment."
	}
	if target.User.ID == guild.OwnerID {
		return "You can't moderate the server owner."
	}
	if moderator.User.ID == guild.OwnerID {
		return "" // the owner may moderate everyone
	}
	if highestRole(e.Client(), guildID, target.RoleIDs) >= highestRole(e.Client(), guildID, moderator.RoleIDs) {
		return "You can't moderate someone whose highest role is equal to or above yours."
	}
	return ""
}
```

`e.Member()` is the moderator who ran the command, and `RoleIDs` are the IDs of their roles. The positions come from the role cache we enabled earlier. `*e.GuildID()` is safe here because our commands only work in servers.

### Handle Discord's errors

Even with our checks, Discord can refuse an action — most often because the **bot's** role is too low. Discord answers with a JSON error code, which we can check with [`rest.IsJSONErrorCode`](https://pkg.go.dev/github.com/disgoorg/disgo/rest#IsJSONErrorCode):

```go {filename="commands/moderation.go"}
// replyError turns common Discord errors into a helpful message.
func replyError(e *handler.CommandEvent, action string, err error) error {
	switch {
	case rest.IsJSONErrorCode(err, rest.JSONErrorCodeLackPermissionsToPerformAction, rest.JSONErrorCodeMissingAccess):
		return reply(e, "I'm not allowed to %s that member. Make sure my highest role is above theirs.", action)
	case rest.IsJSONErrorCode(err, rest.JSONErrorCodeUnknownMember, rest.JSONErrorCodeUnknownUser):
		return reply(e, "I couldn't find that member.")
	default:
		slog.Error("moderation action failed", slog.String("action", action), slog.Any("err", err))
		return reply(e, "Something went wrong while trying to %s that member.", action)
	}
}
```

`JSONErrorCodeLackPermissionsToPerformAction` (code `50013`) is what you get when the bot's role is below the target's, or the target is an administrator you try to time out.

### Kick and ban

With the helpers in place, the handlers are short. Here's `/kick`:

```go {filename="commands/moderation.go"}
func KickHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	if !botHas(e, discord.PermissionKickMembers) {
		return reply(e, "I need the **Kick Members** permission to do that.")
	}
	target, ok := data.OptMember("user")
	if !ok {
		return reply(e, "That user isn't a member of this server.")
	}
	if msg := checkHierarchy(e, target.Member); msg != "" {
		return reply(e, "%s", msg)
	}

	err := e.Client().Rest.RemoveMember(*e.GuildID(), target.User.ID, auditReason(e, data.String("reason")))
	if err != nil {
		return replyError(e, "kick", err)
	}
	return reply(e, "👢 Kicked **%s**.", target.User.Username)
}
```

`data.OptMember("user")` returns the member data for the user option, and `ok` is `false` if the user isn't in the server. `data.String("reason")` returns an empty string when the moderator didn't give a reason. Kicking a member is `Rest.RemoveMember`.

`/ban` is similar, with two differences: you can ban users who **aren't** in the server (handy for known troublemakers), so the hierarchy check only runs if they are a member. And the `delete-messages` choice is converted to a `time.Duration`:

```go {filename="commands/moderation.go"}
	user := data.User("user")
	// You can also ban users who aren't in the server. Only check the hierarchy if they are.
	if target, ok := data.OptMember("user"); ok {
		if msg := checkHierarchy(e, target.Member); msg != "" {
			return reply(e, "%s", msg)
		}
	}

	deleteMessages := time.Duration(data.Int("delete-messages")) * time.Second
	err := e.Client().Rest.AddBan(*e.GuildID(), user.ID, deleteMessages, auditReason(e, data.String("reason")))
```

Discord can delete up to 7 days of messages when banning.

### Timeout

A timeout is just a member update: we set `CommunicationDisabledUntil` to a time in the future. Setting it to `null` removes the timeout again.

```go {filename="commands/moderation.go"}
	duration := time.Duration(data.Int("duration")) * time.Second
	update := discord.MemberUpdate{
		// null removes the timeout
		CommunicationDisabledUntil: omit.NewNilPtr[time.Time](),
	}
	if duration > 0 {
		update.CommunicationDisabledUntil = omit.NewPtr(time.Now().Add(duration))
	}

	_, err := e.Client().Rest.UpdateMember(*e.GuildID(), target.User.ID, update, auditReason(e, data.String("reason")))
```

`omit.Omit` can be "not set", "null" or "a value" — exactly what Discord's API needs to tell *don't touch this field* from *clear this field*. Timeouts can last at most **28 days**, and members with the *Administrator* permission can't be timed out at all.

### Purge with a deferred response

Fetching and deleting 100 messages can take longer than the **3 seconds** Discord gives us to respond. So `/purge` first **defers**: Discord shows *"Bot is thinking…"* and we get up to 15 minutes to finish.

```go {filename="commands/moderation.go"}
func PurgeHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	if !botHas(e, discord.PermissionManageMessages) {
		return reply(e, "I need the **Manage Messages** permission to do that.")
	}

	// Fetching and deleting messages can take a moment, so acknowledge the command first.
	// true = the "Bot is thinking..." message (and our final reply) is ephemeral.
	if err := e.DeferCreateMessage(true); err != nil {
		return err
	}

	var content string
	deleted, skipped, err := purge(e, e.Channel().ID(), data.Int("amount"))
	if err != nil {
		slog.Error("failed to purge messages", slog.Any("err", err))
		content = "Something went wrong while deleting messages."
	} else {
		content = fmt.Sprintf("🧹 Deleted %d message(s).", deleted)
		if skipped > 0 {
			content += fmt.Sprintf(" Skipped %d message(s) older than 14 days.", skipped)
		}
	}

	// After deferring, we edit the "thinking..." message instead of creating a new one.
	_, err = e.UpdateInteractionResponse(discord.NewMessageUpdate().WithContent(content))
	return err
}
```

After deferring you can't use `e.CreateMessage` anymore — the response already exists. Instead we **edit** it with `e.UpdateInteractionResponse`. That's also why we don't return errors early here: the moderator would be stuck looking at *"thinking…"* forever.

The actual work happens in `purge`:

```go {filename="commands/moderation.go"}
// purge deletes up to amount recent messages in a channel.
func purge(e *handler.CommandEvent, channelID snowflake.ID, amount int) (deleted int, skipped int, err error) {
	messages, err := e.Client().Rest.GetMessages(channelID, 0, 0, 0, amount)
	if err != nil {
		return 0, 0, err
	}

	// Discord refuses to bulk delete messages older than 14 days.
	// The extra minute is a small safety margin.
	cutoff := time.Now().Add(-14*24*time.Hour + time.Minute)
	var messageIDs []snowflake.ID
	for _, message := range messages {
		if message.CreatedAt.After(cutoff) {
			messageIDs = append(messageIDs, message.ID)
		}
	}
	skipped = len(messages) - len(messageIDs)

	switch len(messageIDs) {
	case 0:
		// nothing to delete
	case 1:
		// bulk delete needs at least 2 messages
		err = e.Client().Rest.DeleteMessage(channelID, messageIDs[0], auditReason(e, "purge"))
	default:
		err = e.Client().Rest.BulkDeleteMessages(channelID, messageIDs, auditReason(e, "purge"))
	}
	return len(messageIDs), skipped, err
}
```

- `GetMessages(channelID, around, before, after, limit)` fetches the newest messages when `around`, `before` and `after` are `0`. Discord returns at most 100 at once.
- **Bulk delete** removes 2–100 messages in one request, but only if they're **younger than 14 days**. Older messages would make the whole request fail, so we skip them. (You could delete them one by one with `DeleteMessage`, but that's slow and rate limited.)
- Our own *"thinking…"* response is ephemeral, so it isn't a real channel message and won't be deleted.

### Register the handlers

Finally, route the commands in `main.go`:

```go {filename="main.go"}
	h := handler.New()
	h.SlashCommand("/ping", commands.PingCommandHandler)
	h.SlashCommand("/kick", commands.KickHandler)
	h.SlashCommand("/ban", commands.BanHandler)
	h.SlashCommand("/timeout", commands.TimeoutHandler)
	h.SlashCommand("/purge", commands.PurgeHandler)
```

### Try it out

Run `go run .` and try the commands. Then open *Server Settings → Audit Log*: you'll see each action together with the moderator's name and reason. Try kicking someone above the bot's role, too, to see the error handling in action.

{{% /steps %}}

## Full code

{{< filetree/container >}}
  {{< filetree/folder name="awesome-discord-bot" >}}
    {{< filetree/folder name="commands" >}}
      {{< filetree/file name="commands.go" >}}
      {{< filetree/file name="moderation.go" >}}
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

If you also followed the [welcome messages](/guide/building-features/welcome-messages) guide, keep its command, routes, intent and listeners — the features work fine side by side.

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
	kickCommand,
	banCommand,
	timeoutCommand,
	purgeCommand,
}

func PingCommandHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Pong!",
	})
}
```

{{< /details >}}

{{< details title="commands/moderation.go" >}}

```go {filename="commands/moderation.go"}
package commands

import (
	"fmt"
	"log/slog"
	"time"

	"github.com/disgoorg/disgo/bot"
	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/handler"
	"github.com/disgoorg/disgo/rest"
	"github.com/disgoorg/omit"
	"github.com/disgoorg/snowflake/v2"
)

// Options shared by the moderation commands
var (
	userOption = discord.ApplicationCommandOptionUser{
		Name:        "user",
		Description: "The member to moderate",
		Required:    true,
	}
	reasonOption = discord.ApplicationCommandOptionString{
		Name:        "reason",
		Description: "Why? This shows up in the audit log",
		MaxLength:   omit.Ptr(400),
	}
	guildOnly = []discord.InteractionContextType{discord.InteractionContextTypeGuild}
)

var kickCommand = discord.SlashCommandCreate{
	Name:                     "kick",
	Description:              "Kick a member from the server",
	Options:                  []discord.ApplicationCommandOption{userOption, reasonOption},
	DefaultMemberPermissions: omit.NewPtr(discord.PermissionKickMembers),
	Contexts:                 guildOnly,
}

var banCommand = discord.SlashCommandCreate{
	Name:        "ban",
	Description: "Ban a user from the server",
	Options: []discord.ApplicationCommandOption{
		userOption,
		reasonOption,
		discord.ApplicationCommandOptionInt{
			Name:        "delete-messages",
			Description: "Also delete their recent messages",
			Choices: []discord.ApplicationCommandOptionChoiceInt{
				{Name: "Don't delete any", Value: 0},
				{Name: "Previous hour", Value: 60 * 60},
				{Name: "Previous 24 hours", Value: 24 * 60 * 60},
				{Name: "Previous 7 days", Value: 7 * 24 * 60 * 60},
			},
		},
	},
	DefaultMemberPermissions: omit.NewPtr(discord.PermissionBanMembers),
	Contexts:                 guildOnly,
}

var timeoutCommand = discord.SlashCommandCreate{
	Name:        "timeout",
	Description: "Time out a member so they can't chat for a while",
	Options: []discord.ApplicationCommandOption{
		userOption,
		discord.ApplicationCommandOptionInt{
			Name:        "duration",
			Description: "How long the timeout lasts",
			Required:    true,
			Choices: []discord.ApplicationCommandOptionChoiceInt{
				{Name: "60 seconds", Value: 60},
				{Name: "5 minutes", Value: 5 * 60},
				{Name: "10 minutes", Value: 10 * 60},
				{Name: "1 hour", Value: 60 * 60},
				{Name: "1 day", Value: 24 * 60 * 60},
				{Name: "1 week", Value: 7 * 24 * 60 * 60},
				{Name: "Remove timeout", Value: 0},
			},
		},
		reasonOption,
	},
	DefaultMemberPermissions: omit.NewPtr(discord.PermissionModerateMembers),
	Contexts:                 guildOnly,
}

var purgeCommand = discord.SlashCommandCreate{
	Name:        "purge",
	Description: "Bulk delete recent messages in this channel",
	Options: []discord.ApplicationCommandOption{
		discord.ApplicationCommandOptionInt{
			Name:        "amount",
			Description: "How many messages to delete (1-100)",
			Required:    true,
			MinValue:    omit.Ptr(1),
			MaxValue:    omit.Ptr(100),
		},
	},
	DefaultMemberPermissions: omit.NewPtr(discord.PermissionManageMessages),
	Contexts:                 guildOnly,
}

// reply sends an ephemeral message that only the moderator can see.
func reply(e *handler.CommandEvent, format string, a ...any) error {
	return e.CreateMessage(discord.NewMessageCreate().
		WithContentf(format, a...).
		WithEphemeral(true),
	)
}

// auditReason sets the reason shown in the server's audit log.
func auditReason(e *handler.CommandEvent, reason string) rest.RequestOpt {
	if reason == "" {
		reason = "No reason provided"
	}
	return rest.WithReason(fmt.Sprintf("%s: %s", e.User().Username, reason))
}

// botHas reports whether the bot has the given permission in this channel.
func botHas(e *handler.CommandEvent, permission discord.Permissions) bool {
	perms := e.AppPermissions()
	return perms != nil && perms.Has(permission)
}

// highestRole returns the position of the highest of the given roles.
func highestRole(client *bot.Client, guildID snowflake.ID, roleIDs []snowflake.ID) int {
	highest := 0
	for _, roleID := range roleIDs {
		if role, ok := client.Caches.Role(guildID, roleID); ok && role.Position > highest {
			highest = role.Position
		}
	}
	return highest
}

// checkHierarchy returns why the moderator may not act on target,
// or an empty string if they may.
func checkHierarchy(e *handler.CommandEvent, target discord.Member) string {
	moderator := e.Member()
	switch target.User.ID {
	case moderator.User.ID:
		return "You can't use this on yourself."
	case e.Client().ApplicationID:
		return "Nice try, but I'm not going to do that to myself."
	}

	guildID := *e.GuildID()
	guild, ok := e.Client().Caches.Guild(guildID)
	if !ok {
		return "I couldn't check the role hierarchy, please try again in a moment."
	}
	if target.User.ID == guild.OwnerID {
		return "You can't moderate the server owner."
	}
	if moderator.User.ID == guild.OwnerID {
		return "" // the owner may moderate everyone
	}
	if highestRole(e.Client(), guildID, target.RoleIDs) >= highestRole(e.Client(), guildID, moderator.RoleIDs) {
		return "You can't moderate someone whose highest role is equal to or above yours."
	}
	return ""
}

// replyError turns common Discord errors into a helpful message.
func replyError(e *handler.CommandEvent, action string, err error) error {
	switch {
	case rest.IsJSONErrorCode(err, rest.JSONErrorCodeLackPermissionsToPerformAction, rest.JSONErrorCodeMissingAccess):
		return reply(e, "I'm not allowed to %s that member. Make sure my highest role is above theirs.", action)
	case rest.IsJSONErrorCode(err, rest.JSONErrorCodeUnknownMember, rest.JSONErrorCodeUnknownUser):
		return reply(e, "I couldn't find that member.")
	default:
		slog.Error("moderation action failed", slog.String("action", action), slog.Any("err", err))
		return reply(e, "Something went wrong while trying to %s that member.", action)
	}
}

func KickHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	if !botHas(e, discord.PermissionKickMembers) {
		return reply(e, "I need the **Kick Members** permission to do that.")
	}
	target, ok := data.OptMember("user")
	if !ok {
		return reply(e, "That user isn't a member of this server.")
	}
	if msg := checkHierarchy(e, target.Member); msg != "" {
		return reply(e, "%s", msg)
	}

	err := e.Client().Rest.RemoveMember(*e.GuildID(), target.User.ID, auditReason(e, data.String("reason")))
	if err != nil {
		return replyError(e, "kick", err)
	}
	return reply(e, "👢 Kicked **%s**.", target.User.Username)
}

func BanHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	if !botHas(e, discord.PermissionBanMembers) {
		return reply(e, "I need the **Ban Members** permission to do that.")
	}
	user := data.User("user")
	// You can also ban users who aren't in the server. Only check the hierarchy if they are.
	if target, ok := data.OptMember("user"); ok {
		if msg := checkHierarchy(e, target.Member); msg != "" {
			return reply(e, "%s", msg)
		}
	}

	deleteMessages := time.Duration(data.Int("delete-messages")) * time.Second
	err := e.Client().Rest.AddBan(*e.GuildID(), user.ID, deleteMessages, auditReason(e, data.String("reason")))
	if err != nil {
		return replyError(e, "ban", err)
	}
	return reply(e, "🔨 Banned **%s**.", user.Username)
}

func TimeoutHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	if !botHas(e, discord.PermissionModerateMembers) {
		return reply(e, "I need the **Timeout Members** permission to do that.")
	}
	target, ok := data.OptMember("user")
	if !ok {
		return reply(e, "That user isn't a member of this server.")
	}
	if msg := checkHierarchy(e, target.Member); msg != "" {
		return reply(e, "%s", msg)
	}

	duration := time.Duration(data.Int("duration")) * time.Second
	update := discord.MemberUpdate{
		// null removes the timeout
		CommunicationDisabledUntil: omit.NewNilPtr[time.Time](),
	}
	if duration > 0 {
		update.CommunicationDisabledUntil = omit.NewPtr(time.Now().Add(duration))
	}

	_, err := e.Client().Rest.UpdateMember(*e.GuildID(), target.User.ID, update, auditReason(e, data.String("reason")))
	if err != nil {
		return replyError(e, "time out", err)
	}
	if duration == 0 {
		return reply(e, "🔊 Removed the timeout of **%s**.", target.User.Username)
	}
	return reply(e, "🔇 Timed out **%s** for %s.", target.User.Username, duration)
}

func PurgeHandler(data discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	if !botHas(e, discord.PermissionManageMessages) {
		return reply(e, "I need the **Manage Messages** permission to do that.")
	}

	// Fetching and deleting messages can take a moment, so acknowledge the command first.
	// true = the "Bot is thinking..." message (and our final reply) is ephemeral.
	if err := e.DeferCreateMessage(true); err != nil {
		return err
	}

	var content string
	deleted, skipped, err := purge(e, e.Channel().ID(), data.Int("amount"))
	if err != nil {
		slog.Error("failed to purge messages", slog.Any("err", err))
		content = "Something went wrong while deleting messages."
	} else {
		content = fmt.Sprintf("🧹 Deleted %d message(s).", deleted)
		if skipped > 0 {
			content += fmt.Sprintf(" Skipped %d message(s) older than 14 days.", skipped)
		}
	}

	// After deferring, we edit the "thinking..." message instead of creating a new one.
	_, err = e.UpdateInteractionResponse(discord.NewMessageUpdate().WithContent(content))
	return err
}

// purge deletes up to amount recent messages in a channel.
func purge(e *handler.CommandEvent, channelID snowflake.ID, amount int) (deleted int, skipped int, err error) {
	messages, err := e.Client().Rest.GetMessages(channelID, 0, 0, 0, amount)
	if err != nil {
		return 0, 0, err
	}

	// Discord refuses to bulk delete messages older than 14 days.
	// The extra minute is a small safety margin.
	cutoff := time.Now().Add(-14*24*time.Hour + time.Minute)
	var messageIDs []snowflake.ID
	for _, message := range messages {
		if message.CreatedAt.After(cutoff) {
			messageIDs = append(messageIDs, message.ID)
		}
	}
	skipped = len(messages) - len(messageIDs)

	switch len(messageIDs) {
	case 0:
		// nothing to delete
	case 1:
		// bulk delete needs at least 2 messages
		err = e.Client().Rest.DeleteMessage(channelID, messageIDs[0], auditReason(e, "purge"))
	default:
		err = e.Client().Rest.BulkDeleteMessages(channelID, messageIDs, auditReason(e, "purge"))
	}
	return len(messageIDs), skipped, err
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

	h := handler.New()
	h.SlashCommand("/ping", commands.PingCommandHandler)
	h.SlashCommand("/kick", commands.KickHandler)
	h.SlashCommand("/ban", commands.BanHandler)
	h.SlashCommand("/timeout", commands.TimeoutHandler)
	h.SlashCommand("/purge", commands.PurgeHandler)

	client, err := disgo.New(cfg.Bot.Token,
		bot.WithGatewayConfigOpts(
			gateway.WithIntents(
				gateway.IntentGuilds,
				gateway.IntentGuildMessages,
				gateway.IntentDirectMessages,
			),
		),
		// Cache guilds (for the owner ID) and roles (for their positions)
		bot.WithCacheConfigOpts(
			cache.WithCaches(cache.FlagGuilds, cache.FlagRoles),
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

- **DM the user** before kicking or banning them, so they know why. Send it *before* the kick — afterwards you may no longer share a server, and Discord won't let you DM them.
- Add `/unban` with `e.Client().Rest.DeleteBan`.
- Post every action to a **mod-log channel** with an embed (moderator, target, reason, duration).
- Add a **warnings** system that stores warnings in a database and times out members automatically after three.
- Let `/purge` filter by user, e.g. `/purge amount:50 user:@spammer`.
- Add a **user context menu** command ("Apps → Timeout 10 min") with `h.UserCommand`.

## See also

- [Application Commands](/docs/disgo/application-commands) — options, choices and default permissions
- [Interactions](/docs/disgo/interactions#deferring) — deferring and editing responses
- [REST](/docs/disgo/rest#errors) — error codes and request options like `rest.WithReason`
- [Caching](/docs/disgo/cache) — guild and role caches
