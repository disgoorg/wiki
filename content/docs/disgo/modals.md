---
title: Modals
weight: 10
description: Show popup forms with text inputs, select menus and file uploads, and handle what users submit.
---

Modals are popup forms. You open one as the **response** to a slash command or component interaction, the user fills it in, and Discord sends you a **modal submit** interaction with the values.

## Creating a modal

A modal is a `discord.ModalCreate` with a custom ID, a title (max 45 characters) and up to 5 top-level components. Input components are wrapped in a **label**, which gives them a title and optional description:

```go
func onFeedback(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.Modal(discord.NewModalCreate("/feedback", "Send feedback").
		AddLabel("Subject", discord.NewShortTextInput("subject").
			WithPlaceholder("What is this about?").
			WithMaxLength(100).
			WithRequired(true),
		).
		AddLabel("Your feedback", discord.NewParagraphTextInput("body").
			WithMinLength(10).
			WithMaxLength(1000).
			WithRequired(true),
		).
		AddLabel("Rating (1-5)", discord.NewShortTextInput("rating").
			WithValue("5").
			WithMaxLength(1),
		),
	)
}
```

`AddLabel(label, component)` is a shortcut for `AddComponents(discord.NewLabel(label, component))`. The struct form works just as well and lets you add a description to the label:

```go
discord.ModalCreate{
	CustomID: "/survey",
	Title:    "Quick survey",
	Components: []discord.LayoutComponent{
		discord.NewTextDisplay("Thanks for taking the time! All fields are optional."),
		discord.NewLabel("Who invited you?", discord.NewUserSelectMenu("inviter", "Pick a user").WithRequired(false)).
			WithDescription("Leave empty if nobody did"),
	},
}
```

{{< callout type="warning" >}}
Opening a modal must be your **first** response to an interaction, and modals can't be opened from a modal submit or an autocomplete interaction. Don't defer before calling `Modal` — open it right away, then do slow work after the user submits.
{{< /callout >}}

## Modal components

| Component | Constructor | Read it on submit with |
| --- | --- | --- |
| Text input (single line) | `discord.NewShortTextInput(customID)` | `Text` / `OptText` |
| Text input (multi-line) | `discord.NewParagraphTextInput(customID)` | `Text` / `OptText` |
| String select | `discord.NewStringSelectMenu(customID, placeholder, options...)` | `StringValues` / `OptStringValues` |
| User select | `discord.NewUserSelectMenu(customID, placeholder)` | `Users` / `OptUsers` |
| Role select | `discord.NewRoleSelectMenu(customID, placeholder)` | `Roles` / `OptRoles` |
| Mentionable select | `discord.NewMentionableSelectMenu(customID, placeholder)` | `Mentionables` / `OptMentionables` |
| Channel select | `discord.NewChannelSelectMenu(customID, placeholder)` | `Channels` / `OptChannels` |
| File upload | `discord.NewFileUpload(customID)` | `Attachments` / `OptAttachments` |
| Radio group | `discord.RadioGroupComponent{...}` | `Component(customID)` → `.Value` |
| Checkbox group | `discord.CheckboxGroupComponent{...}` | `Component(customID)` → `.Values` |
| Checkbox | `discord.CheckboxComponent{...}` | `Component(customID)` → `.Value` |
| Static text | `discord.NewTextDisplay(markdown)` | — (not wrapped in a label) |

All inputs except text displays must be wrapped in a label. Text inputs support `WithPlaceholder`, `WithMinLength`/`WithMaxLength` (up to 4000), `WithRequired` and `WithValue` (pre-filled text). Select menus and file uploads support `WithRequired`, `WithMinValues` and `WithMaxValues`; file uploads also have `WithFileTypes(...)`.

Here is a modal mixing several of them (5 top-level components is the maximum):

```go
func onSurvey(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.Modal(discord.ModalCreate{
		CustomID: "/survey",
		Title:    "Quick survey",
		Components: []discord.LayoutComponent{
			discord.NewTextDisplay("Thanks for taking the time! All fields are optional."),
			discord.NewLabel("Favourite languages", discord.NewStringSelectMenu("languages", "Pick some",
				discord.NewStringSelectMenuOption("Go", "go"),
				discord.NewStringSelectMenuOption("Rust", "rust"),
				discord.NewStringSelectMenuOption("Kotlin", "kotlin"),
			).WithMinValues(0).WithMaxValues(3).WithRequired(false)),
			discord.NewLabel("Who invited you?", discord.NewUserSelectMenu("inviter", "Pick a user").WithRequired(false)).
				WithDescription("Leave empty if nobody did"),
			discord.NewLabel("Screenshot", discord.NewFileUpload("screenshot").WithRequired(false)),
			discord.NewLabel("How did you find us?", discord.RadioGroupComponent{
				CustomID: "source",
				Options: []discord.RadioGroupOption{
					discord.NewRadioGroupOption("search", "Search engine"),
					discord.NewRadioGroupOption("friend", "A friend"),
				},
			}),
		},
	})
}
```

{{< callout type="info" >}}
Older DisGo versions put text inputs into action rows inside modals. Discord deprecated that in favour of labels — use `NewLabel`/`AddLabel` for new code.
{{< /callout >}}

## Handling the submit

### With the handler package

Register a `Modal` route for the modal's custom ID. The submitted values are in `e.Data` (a `discord.ModalSubmitInteractionData`), looked up by the **input's** custom ID:

```go
r.SlashCommand("/feedback", onFeedback)
r.Modal("/feedback", onFeedbackSubmit)

func onFeedbackSubmit(e *handler.ModalEvent) error {
	subject := e.Data.Text("subject")
	body := e.Data.Text("body")

	rating, err := strconv.Atoi(e.Data.Text("rating"))
	if err != nil || rating < 1 || rating > 5 {
		return e.CreateMessage(discord.MessageCreate{
			Content: "The rating must be a number from 1 to 5. Please try again.",
			Flags:   discord.MessageFlagEphemeral,
		})
	}

	return e.CreateMessage(discord.MessageCreate{
		Content: fmt.Sprintf("Thanks for your feedback!\n**%s** (%d/5)\n>>> %s", subject, rating, body),
		Flags:   discord.MessageFlagEphemeral,
	})
}
```

Reading the other component types:

```go
func onSurveySubmit(e *handler.ModalEvent) error {
	var sb strings.Builder
	fmt.Fprintf(&sb, "Languages: %s\n", strings.Join(e.Data.StringValues("languages"), ", "))
	for _, user := range e.Data.Users("inviter") {
		fmt.Fprintf(&sb, "Invited by: %s\n", user.Mention())
	}
	for _, file := range e.Data.Attachments("screenshot") {
		fmt.Fprintf(&sb, "Screenshot: %s\n", file.URL)
	}
	if c, ok := e.Data.Component("source"); ok {
		if radio, ok := c.(discord.RadioGroupComponent); ok && radio.Value != nil {
			fmt.Fprintf(&sb, "Found us via: %s\n", *radio.Value)
		}
	}
	return e.CreateMessage(discord.MessageCreate{Content: sb.String(), Flags: discord.MessageFlagEphemeral})
}
```

### With raw events

Listen to `events.ModalSubmitInteractionCreate` and check `e.Data.CustomID`. `e.Data.AllComponents()` iterates over every submitted component, which is handy for generic forms:

```go
func onModalRaw(e *events.ModalSubmitInteractionCreate) {
	if e.Data.CustomID != "raw-modal" {
		return
	}
	var content string
	for component := range e.Data.AllComponents() {
		if input, ok := component.(discord.TextInputComponent); ok {
			content += input.CustomID + ": " + input.Value + "\n"
		}
	}
	_ = e.CreateMessage(discord.MessageCreate{Content: content})
}
```

### Responding

A modal submit is a normal interaction with a 3-second deadline. You can `CreateMessage`, `DeferCreateMessage` and send follow-ups. If the modal was opened from a **component**, you can also `UpdateMessage` / `DeferUpdateMessage` to edit the message that component is on.

## Opening a modal from a button

Buttons are a great way to let users open a form later, e.g. on a ticket or settings panel. Use [path variables](/docs/disgo/handler#path-variables) to pass context through both the button's and the modal's custom ID:

```go
r.SlashCommand("/panel", onPanel)
r.ButtonComponent("/rename/{id}", onRenameButton)
r.Modal("/rename/{id}", onRenameSubmit)

func onPanel(_ discord.SlashCommandInteractionData, e *handler.CommandEvent) error {
	return e.CreateMessage(discord.MessageCreate{
		Content: "Current name: **untitled**",
		Components: []discord.LayoutComponent{
			discord.NewActionRow(discord.NewPrimaryButton("Rename", "/rename/42")),
		},
	})
}

func onRenameButton(_ discord.ButtonInteractionData, e *handler.ComponentEvent) error {
	id := e.Vars["id"]
	return e.Modal(discord.NewModalCreate("/rename/"+id, "Rename item "+id).
		AddLabel("New name", discord.NewShortTextInput("name").WithRequired(true).WithMaxLength(32)),
	)
}

func onRenameSubmit(e *handler.ModalEvent) error {
	// the modal was opened from a button, so we can edit the button's message
	return e.UpdateMessage(discord.MessageUpdate{}.
		WithContent(fmt.Sprintf("Item %s renamed to **%s**", e.Vars["id"], e.Data.Text("name"))),
	)
}
```

The button route and the modal route can share the same pattern because the handler package distinguishes them by interaction type.

## Validation

Discord enforces `Required`, min/max length and min/max values on the client, but everything else is up to you:

- **Re-validate** anything important — never trust input blindly.
- You **can't** re-open the same modal with an error message from a submit. Reply with an ephemeral error instead, optionally with a button that opens the modal again (pre-filled using `WithValue`).
- If the user closes the modal, you get **no** interaction at all, so don't keep state waiting for it.

## See also

- [`_examples/modals`](https://github.com/disgoorg/disgo/tree/master/_examples/modals)
- [Components](/docs/disgo/components)
- [Interactions](/docs/disgo/interactions)
- Discord docs: [Modal](https://discord.com/developers/docs/components/reference#modal)
