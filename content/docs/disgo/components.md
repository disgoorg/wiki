---
title: Components
weight: 9
description: Add buttons and select menus to messages, handle clicks, and build rich layouts with Components V2.
---

Message components are interactive or layout elements attached to messages: **buttons**, **select menus** and — with **Components V2** — containers, sections, text blocks, images and more. All component types live in the [`discord`](https://pkg.go.dev/github.com/disgoorg/disgo/discord) package and have `New...` constructors plus `With...` builder methods.

Clicking a button or choosing in a select menu creates a [component interaction](/docs/disgo/interactions), which you must answer within 3 seconds like any other interaction.

## Action rows

Classic (V1) components are placed in **action rows**. A message can have up to 5 rows; a row holds up to 5 buttons **or** a single select menu.

```go
_ = e.CreateMessage(discord.MessageCreate{
	Content: "Do you like DisGo?",
	Components: []discord.LayoutComponent{
		discord.NewActionRow(
			discord.NewSuccessButton("Yes", "/vote/yes"),
			discord.NewDangerButton("No", "/vote/no"),
		),
	},
})
```

`discord.MessageCreate` also has the shortcut `AddActionRow(...)`:

```go
discord.NewMessageCreate().
	WithContent("Do you like DisGo?").
	AddActionRow(discord.NewSuccessButton("Yes", "/vote/yes"))
```

## Buttons

| Constructor | Style | Needs |
| --- | --- | --- |
| `discord.NewPrimaryButton(label, customID)` | blurple | custom ID |
| `discord.NewSecondaryButton(label, customID)` | grey | custom ID |
| `discord.NewSuccessButton(label, customID)` | green | custom ID |
| `discord.NewDangerButton(label, customID)` | red | custom ID |
| `discord.NewLinkButton(label, url)` | grey with link icon | URL, **no** interaction is sent |
| `discord.NewPremiumButton(skuID)` | SKU purchase button | [SKU](https://discord.com/developers/docs/monetization/overview) ID, **no** interaction is sent |
| `discord.NewButton(style, label, customID, url, skuID)` | any | — |

Useful builder methods: `WithEmoji(discord.ComponentEmoji{Name: "👋"})` (or `ID` for custom emojis), `WithDisabled(bool)` / `AsDisabled()` / `AsEnabled()`, `WithLabel`, `WithStyle`, `WithCustomID`.

```go
func voteButtons(disabled bool) discord.ActionRowComponent {
	return discord.NewActionRow(
		discord.NewSuccessButton("Yes", "/vote/yes").WithDisabled(disabled),
		discord.NewDangerButton("No", "/vote/no").WithDisabled(disabled),
		discord.NewSecondaryButton("", "/close").WithEmoji(discord.ComponentEmoji{Name: "✖️"}),
	)
}

func onButtons(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Do you like DisGo?",
		Components: []discord.LayoutComponent{
			voteButtons(false),
			discord.NewActionRow(
				discord.NewLinkButton("Docs", "https://pkg.go.dev/github.com/disgoorg/disgo"),
			),
		},
	})
}
```

### Custom IDs

The custom ID is how you recognise a component when it's used. It can be up to 100 characters and must be unique within a message. If you use the [handler](/docs/disgo/handler) router, start custom IDs with `/` and use path variables to carry data, e.g. `/vote/{choice}` or `/page/{number}`. Components keep working after your bot restarts as long as the custom ID still routes to a handler.

## Handling clicks

### With the handler package

```go
r.ButtonComponent("/vote/{choice}", onVote)
r.ButtonComponent("/close", onClose)

func onVote(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	choice := e.Vars["choice"]
	// edit the message the buttons belong to and disable them
	return e.UpdateMessage(discord.MessageUpdate{}.
		WithContent(fmt.Sprintf("%s voted **%s**", e.User().Mention(), choice)).
		WithComponents(voteButtons(true)),
	)
}

func onClose(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	if err := e.DeferUpdateMessage(); err != nil {
		return err
	}
	return e.Client().Rest.DeleteMessage(e.Channel().ID(), e.Message.ID)
}
```

### With raw events

```go
func onComponentRaw(e *events.ComponentInteractionCreate) {
	switch data := e.Data.(type) {
	case discord.ButtonInteractionData:
		if data.CustomID() == "raw-button" {
			_ = e.CreateMessage(discord.MessageCreate{Content: "clicked"})
		}
	case discord.StringSelectMenuInteractionData:
		if data.CustomID() == "raw-menu" {
			_ = e.UpdateMessage(discord.MessageUpdate{}.WithContent("picked " + strings.Join(data.Values, ", ")))
		}
	}
}
```

`e.ButtonInteractionData()`, `e.StringSelectMenuInteractionData()` etc. are shortcuts for the type assertion, but they panic when the component is of a different type — use a type switch when one listener handles several component types.

### Ways to respond

- `UpdateMessage` — edit the message the component is on (counters, pagination, disabling buttons).
- `DeferUpdateMessage` — acknowledge silently; edit later with `UpdateInteractionResponse` or do nothing.
- `CreateMessage` / `DeferCreateMessage` — send a new message (often ephemeral).
- `Modal` — open a [modal](/docs/disgo/modals).

`e.Message` contains the message the component is attached to.

{{< callout type="info" >}}
Anyone who can see a message can click its components. To restrict a button to the user who ran the command, put their ID into the custom ID (`/confirm/{userID}`) and compare it with `e.User().ID` in the handler.
{{< /callout >}}

## Select menus

| Constructor | User picks | Read values with |
| --- | --- | --- |
| `discord.NewStringSelectMenu(customID, placeholder, options...)` | your options | `StringSelectMenuInteractionData.Values` (`[]string`) |
| `discord.NewUserSelectMenu(customID, placeholder)` | users | `UserSelectMenuInteractionData.Users()` / `.Members()` |
| `discord.NewRoleSelectMenu(customID, placeholder)` | roles | `RoleSelectMenuInteractionData.Roles()` |
| `discord.NewMentionableSelectMenu(customID, placeholder)` | users and roles | `MentionableSelectMenuInteractionData.Users()` / `.Roles()` |
| `discord.NewChannelSelectMenu(customID, placeholder)` | channels | `ChannelSelectMenuInteractionData.Channels()` |

All of them support `WithMinValues`, `WithMaxValues` (up to 25), `WithDisabled` and `WithPlaceholder`; the channel menu also has `WithChannelTypes(...)`. String options have `WithDescription`, `WithEmoji` and `WithDefault(true)` for pre-selection; the auto-populated menus accept pre-selected values via `SetDefaultValues(ids...)` / `AddDefaultValue(id)` (the mentionable menu takes `discord.NewSelectMenuDefaultUser(id)` / `NewSelectMenuDefaultRole(id)` values). The ID-based menus also expose the selected IDs as `.Values` (`[]snowflake.ID`).

```go
func onMenus(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Components: []discord.LayoutComponent{
			discord.NewActionRow(
				discord.NewStringSelectMenu("/menu/color", "Pick your favourite colors",
					discord.NewStringSelectMenuOption("Red", "red").WithEmoji(discord.ComponentEmoji{Name: "🟥"}),
					discord.NewStringSelectMenuOption("Green", "green").WithDescription("The best one"),
					discord.NewStringSelectMenuOption("Blue", "blue").WithDefault(true),
				).WithMinValues(1).WithMaxValues(2),
			),
			discord.NewActionRow(
				discord.NewUserSelectMenu("/menu/users", "Pick up to 3 users").WithMaxValues(3),
			),
			discord.NewActionRow(
				discord.NewChannelSelectMenu("/menu/channel", "Pick a text channel").
					WithChannelTypes(discord.ChannelTypeGuildText),
			),
		},
	})
}
```

Handle them with `SelectMenuComponent`. The handler receives the generic `discord.SelectMenuInteractionData`; assert it to the concrete type or use the event's typed helpers:

```go
r.SelectMenuComponent("/menu/color", onColor)
r.SelectMenuComponent("/menu/users", onUsers)
r.SelectMenuComponent("/menu/channel", onChannel)

func onColor(data discord.SelectMenuInteractionData, e *handler.ComponentEvent) error {
	values := data.(discord.StringSelectMenuInteractionData).Values
	return e.CreateMessage(discord.MessageCreate{
		Content: "You picked: " + strings.Join(values, ", "),
		Flags:   discord.MessageFlagEphemeral,
	})
}

func onUsers(_ discord.SelectMenuInteractionData, e *handler.ComponentEvent) error {
	data := e.UserSelectMenuInteractionData()
	names := make([]string, 0, len(data.Values))
	for _, user := range data.Users() {
		names = append(names, user.Username)
	}
	return e.CreateMessage(discord.MessageCreate{
		Content: "Users: " + strings.Join(names, ", "),
		Flags:   discord.MessageFlagEphemeral,
	})
}

func onChannel(_ discord.SelectMenuInteractionData, e *handler.ComponentEvent) error {
	data := e.ChannelSelectMenuInteractionData()
	return e.CreateMessage(discord.MessageCreate{
		Content: "Channel: " + discord.ChannelMention(data.Values[0]),
		Flags:   discord.MessageFlagEphemeral,
	})
}
```

## Updating and removing components

Components are part of the message, so you change them by editing the message — with `UpdateMessage` from a component interaction, `UpdateInteractionResponse` for your own interaction response, or `client.Rest.UpdateMessage` for any message your bot sent.

- **Replace** them: `discord.MessageUpdate{}.WithComponents(...)` — rebuild the rows (e.g. with `.WithDisabled(true)`), as in `onVote` above.
- **Remove** them: `discord.MessageUpdate{}.ClearComponents()`.

A common pattern is to disable buttons after a timeout so users know they stopped working.

## Components V2

Components V2 replace `content` and `embeds` with a flexible layout made purely from components. Set the `discord.MessageFlagIsComponentsV2` flag (or `WithIsComponentsV2(true)`) and put the components directly into `Components`:

| Constructor | Description |
| --- | --- |
| `discord.NewTextDisplay(markdown)` / `NewTextDisplayf(format, args...)` | A block of markdown text. |
| `discord.NewSection(textDisplays...)` | 1-3 text displays with an accessory on the right: `.WithAccessory(thumbnailOrButton)`. |
| `discord.NewThumbnail(url)` | Small image, only usable as a section accessory. |
| `discord.NewMediaGallery(items...)` | Grid of 1-10 images/videos (`discord.MediaGalleryItem`). |
| `discord.NewFileComponent(url)` | Displays an uploaded file (`attachment://name`). |
| `discord.NewSmallSeparator()` / `NewLargeSeparator()` / `NewSeparator(size)` | Vertical spacing with an optional divider line (`.WithDivider(false)` to hide it). |
| `discord.NewContainer(components...)` | Groups components in a box, like an embed: `.WithAccentColor(0x5865F2)`, `.WithSpoiler(true)`. |
| `discord.NewActionRow(...)` | Buttons and select menus, as before. |

Images can be any URL or `attachment://<filename>` referencing a file uploaded with the same message.

```go
func onCard(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	logo := []byte("...png bytes...")
	return e.CreateMessage(discord.MessageCreate{
		Flags: discord.MessageFlagIsComponentsV2,
		Components: []discord.LayoutComponent{
			discord.NewContainer(
				discord.NewSection(
					discord.NewTextDisplay("## DisGo"),
					discord.NewTextDisplay("A modular Discord API wrapper written in Go."),
				).WithAccessory(discord.NewThumbnail("attachment://logo.png")),
				discord.NewSmallSeparator(),
				discord.NewTextDisplayf("Version: `%s`", disgo.Version),
				discord.NewMediaGallery(
					discord.MediaGalleryItem{Media: discord.UnfurledMediaItem{URL: "https://example.com/a.png"}},
					discord.MediaGalleryItem{Media: discord.UnfurledMediaItem{URL: "https://example.com/b.png"}, Description: "Second image"},
				),
				discord.NewFileComponent("attachment://notes.txt"),
				discord.NewLargeSeparator(),
				discord.NewSection(
					discord.NewTextDisplay("Like it? Give it a star!"),
				).WithAccessory(discord.NewLinkButton("GitHub", "https://github.com/disgoorg/disgo")),
				discord.NewActionRow(
					discord.NewPrimaryButton("Vote yes", "/vote/yes"),
				),
			).WithAccentColor(0x5865F2),
			discord.NewTextDisplay("-# Text outside the container"),
		},
		Files: []*discord.File{
			discord.NewFile("logo.png", "", bytes.NewReader(logo)),
			discord.NewFile("notes.txt", "", strings.NewReader("hello")),
		},
	})
}
```

{{< callout type="warning" >}}
- A message with `MessageFlagIsComponentsV2` **can't** use `Content`, `Embeds`, polls or stickers — put text into `TextDisplay` components.
- Once a message is sent as V2, the flag can't be removed again.
- A V2 message may contain up to 40 components in total (nested ones count too).
- Files are only shown if a component references them (`Thumbnail`, `MediaGallery`, `File`).
{{< /callout >}}

To combine V2 with ephemeral responses, add both flags: `discord.MessageFlagIsComponentsV2.Add(discord.MessageFlagEphemeral)`. A full music-player style example lives in [`_examples/components/v2`](https://github.com/disgoorg/disgo/tree/master/_examples/components/v2).

### Updating parts of a V2 layout

Every component has an optional numeric `ID` (`.WithID(n)`; Discord assigns one if you don't). `MessageCreate`/`MessageUpdate` have `UpdateComponent(id, component)` and `RemoveComponent(id)`, and containers, sections and action rows have the same methods for their children — handy to swap a single block of a large layout without rebuilding everything.

## See also

- [Interactions](/docs/disgo/interactions) — all the ways to respond
- [Modals](/docs/disgo/modals) — forms with text inputs and select menus
- [Handler](/docs/disgo/handler) — routing custom IDs
- [`_examples/components`](https://github.com/disgoorg/disgo/tree/master/_examples/components)
- [paginator](/docs/libraries/paginator) — ready-made button pagination
- Discord docs: [Component reference](https://discord.com/developers/docs/components/reference)
