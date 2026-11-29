---
title: Omit
weight: 3
description: omit.Omit[T] distinguishes "leave unchanged", "set to null" and "set to a value" in DisGo's update payloads.
---

Discord's PATCH endpoints treat a field in three different ways:

| JSON you send | Meaning |
|---|---|
| field **absent** | leave it unchanged |
| `"field": null` | clear / reset it |
| `"field": value` | set it |

A Go pointer only has two states (`nil` or set), so it can't express all three. [`github.com/disgoorg/omit`](https://github.com/disgoorg/omit)
adds a third with `Omit[T]`, and DisGo uses it for every update field that Discord allows to be `null`.

```sh
go get github.com/disgoorg/omit
```

Go reference: [pkg.go.dev/github.com/disgoorg/omit](https://pkg.go.dev/github.com/disgoorg/omit). DisGo v0.20.0 depends on **v1.0.0**. It
relies on the `omitzero` struct tag, so you need **Go 1.24+**.

## The type

```go
type Omit[T any] struct {
	Value T
	OK    bool
}
```

- The zero value (`OK == false`) is "absent". `IsZero()` returns `true`, so a field tagged `json:"x,omitzero"` is left out.
- When `OK` is `true`, `Value` is encoded as-is. With `T = *X` and a `nil` value, that gives you `null`.

Constructors:

| Function | Result | JSON |
|---|---|---|
| `omit.Omit[*T]{}` or `omit.NewZero[*T]()` | absent | *(field omitted)* |
| `omit.NewNilPtr[T]()` | `OK`, `Value = nil` | `null` |
| `omit.NewPtr(v)` | `OK`, `Value = &v` | `v` |
| `omit.New(v)` | `OK`, `Value = v` | `v` (use when you already have a pointer, or for non-pointer `T`) |
| `omit.Ptr(v)` | a plain `*T` | – helper for DisGo's ordinary pointer fields |

Plus `o.Or(def)`, which returns `Value` if set and `def` otherwise, and `String()`, which prints `<omitted>` for absent values.

{{< callout type="info" >}}
`omit.Ptr` is marked deprecated on master because Go 1.26 lets you write `new(v)` with a value. With Go 1.24/1.25 and
omit v1.0.0, `omit.Ptr` is still the way to get a pointer to a literal.
{{< /callout >}}

## How DisGo uses it

Update structs mix two kinds of fields:

- **Plain pointers with `omitempty`** for fields that can be changed but not cleared: `nil` means "leave unchanged".
- **`omit.Omit[*T]` with `omitzero`** for fields that can also be cleared with `null`.

For example, `discord.MemberUpdate`:

```go
type MemberUpdate struct {
	ChannelID                  omit.Omit[*snowflake.ID] `json:"channel_id,omitzero"`
	Nick                       *string                  `json:"nick,omitempty"`
	Roles                      *[]snowflake.ID          `json:"roles,omitempty"`
	Mute                       *bool                    `json:"mute,omitempty"`
	Deaf                       *bool                    `json:"deaf,omitempty"`
	Flags                      *MemberFlags             `json:"flags,omitempty"`
	CommunicationDisabledUntil omit.Omit[*time.Time]    `json:"communication_disabled_until,omitzero"`
}
```

Other `Omit` fields in v0.20.0 include `GuildUpdate` (`Icon`, `Banner`, `Splash`, `VerificationLevel`, ...),
`RoleUpdate` (`Icon`, `Colors`), `UserUpdate` and `CurrentMemberUpdate` (`Avatar`, `Banner`), plus fields on channel,
webhook, soundboard, scheduled event and application command updates. Check the field type in the
[`discord` package reference](https://pkg.go.dev/github.com/disgoorg/disgo/discord) when in doubt.

## Example

```go
import (
	"time"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/rest"
	"github.com/disgoorg/omit"
	"github.com/disgoorg/snowflake/v2"
)

// time a member out for d
func timeout(client rest.Rest, guildID, userID snowflake.ID, d time.Duration) error {
	until := time.Now().Add(d)
	_, err := client.UpdateMember(guildID, userID, discord.MemberUpdate{
		CommunicationDisabledUntil: omit.New(&until),
	})
	return err
}

// remove the timeout again: sends {"communication_disabled_until":null}
func removeTimeout(client rest.Rest, guildID, userID snowflake.ID) error {
	_, err := client.UpdateMember(guildID, userID, discord.MemberUpdate{
		CommunicationDisabledUntil: omit.NewNilPtr[time.Time](),
	})
	return err
}

// rename a role (plain pointer) and remove its icon (Omit set to nil)
func renameRoleAndClearIcon(client rest.Rest, guildID, roleID snowflake.ID) error {
	_, err := client.UpdateRole(guildID, roleID, discord.RoleUpdate{
		Name: omit.Ptr("Moderators"),
		Icon: omit.NewNilPtr[discord.Icon](),
	})
	return err
}

// change the bot's avatar; NewIconRaw already returns a *Icon, so use omit.New
func setAvatar(client rest.Rest, png []byte) error {
	_, err := client.UpdateCurrentUser(discord.UserUpdate{
		Avatar: omit.New(discord.NewIconRaw(discord.IconTypePNG, png)),
	})
	return err
}
```

What gets sent:

| Go value | JSON body |
|---|---|
| `discord.MemberUpdate{}` | `{}` |
| `discord.MemberUpdate{Nick: omit.Ptr("new nick")}` | `{"nick":"new nick"}` |
| `discord.MemberUpdate{CommunicationDisabledUntil: omit.NewNilPtr[time.Time]()}` | `{"communication_disabled_until":null}` |
| `discord.MemberUpdate{ChannelID: omit.NewNilPtr[snowflake.ID]()}` | `{"channel_id":null}` (disconnects the member from voice) |

{{< callout type="warning" >}}
Watch out for `omit.New(nil)`-style mistakes. `omit.New[*T](nil)` and `omit.NewNilPtr[T]()` both mean **clear the field**.
If you want "don't touch", leave the field at its zero value.
{{< /callout >}}

## Using it in your own types

`Omit` works with any JSON encoder that respects `omitzero` or `IsZero()`. It's handy for your own PATCH-style APIs or config overlays:

```go
type ProfileUpdate struct {
	Avatar omit.Omit[*string] `json:"avatar,omitzero"`
	Count  omit.Omit[int]     `json:"count,omitzero"`
}

json.Marshal(ProfileUpdate{})                              // {}
json.Marshal(ProfileUpdate{Avatar: omit.NewNilPtr[string]()}) // {"avatar":null}
json.Marshal(ProfileUpdate{Count: omit.New(0)})            // {"count":0}

var u ProfileUpdate
json.Unmarshal([]byte(`{"avatar":null}`), &u)
// u.Avatar.OK == true, u.Avatar.Value == nil, u.Count.OK == false, u.Count.Or(5) == 5
```

When unmarshalling, a key that's present (even as `null`) sets `OK = true`, and a missing key leaves `OK = false`. This lets
you tell "the client sent null" apart from "the client didn't send it".

## See also

- [REST client](/docs/disgo/rest)
- [disgoorg/json](https://github.com/disgoorg/json): if you swap the encoder, make sure it supports `omitzero`
- [Discord docs: nullable and optional fields](https://discord.com/developers/docs/reference#nullable-and-optional-resource-fields)
