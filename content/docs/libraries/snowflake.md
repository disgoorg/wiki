---
title: Snowflake
weight: 1
description: The snowflake.ID type DisGo uses for every Discord ID, and how to parse, create and serialize it.
---

Every user, guild, channel, message and role on Discord has a [snowflake ID](https://discord.com/developers/docs/reference#snowflakes):
a 64-bit integer with the creation time encoded in it. [`github.com/disgoorg/snowflake/v2`](https://github.com/disgoorg/snowflake)
provides the `snowflake.ID` type that DisGo uses everywhere an ID shows up.

```sh
go get github.com/disgoorg/snowflake/v2
```

Go reference: [pkg.go.dev/github.com/disgoorg/snowflake/v2](https://pkg.go.dev/github.com/disgoorg/snowflake/v2). The current
release is **v2.0.3**, the same version DisGo v0.20.0 depends on.

{{< callout type="warning" >}}
Import the `/v2` path. `github.com/disgoorg/snowflake` (v1) is a different, older type, and the compiler won't let you
mix it with DisGo's IDs.
{{< /callout >}}

## The `ID` type

```go
type ID uint64
```

Because `ID` is just a `uint64`, you can compare IDs with `==`, use them as map keys and convert them with `snowflake.ID(123)`.

| Method | Returns |
|---|---|
| `String()` | The decimal string, e.g. `"175928847299117063"` |
| `Time()` | The `time.Time` the ID was created at (millisecond precision, local time zone) |
| `WorkerID()`, `ProcessID()`, `Sequence()` | The internal fields Discord encodes in the ID |
| `Deconstruct()` | All of the above in a `DeconstructedSnowflake` struct |

{{< callout type="info" >}}
In v2.0.3, `ProcessID()` masks the wrong bits and can return values outside the valid 0–31 range. If you ever need
it, which is rare, compute it yourself: `uint8((id >> 12) & 0x1F)`.
{{< /callout >}}

## Parsing

```go
// returns an error if the string is not a valid uint64
id, err := snowflake.Parse("175928847299117063")

// panics on error – fine for constants and tests
guildID := snowflake.MustParse("817327181659111454")

// reads an environment variable; returns 0 if it is missing or invalid
devGuild := snowflake.GetEnv("DISCORD_GUILD_ID")

// like GetEnv, but tells you whether the variable was set
if id, ok := snowflake.LookupEnv("DISCORD_GUILD_ID"); ok {
	fmt.Println("dev guild:", id)
}
```

Notes:

- `Parse("null")` returns `0` without an error.
- `GetEnv` is marked deprecated on master in favour of `Getenv` (same behaviour), but `Getenv` isn't in a tagged release yet.
  Keep using `GetEnv` with v2.0.3; it's what all the DisGo examples use.
- `GetEnv` and `LookupEnv` silently ignore parse errors. Use `os.Getenv` + `snowflake.Parse` if you want to report a typo in your config.

## Creating IDs from a time

`snowflake.New(t)` builds an ID whose timestamp is `t` and whose other fields are zero. It doesn't identify any real
object, but Discord accepts it in `before`/`after` pagination parameters, so you can say "messages after this time":

```go {filename="main.go"}
package main

import (
	"fmt"
	"os"
	"time"

	"github.com/disgoorg/disgo/rest"
	"github.com/disgoorg/snowflake/v2"
)

var channelID = snowflake.GetEnv("DISCORD_CHANNEL_ID")

func main() {
	client := rest.New(rest.NewClient(os.Getenv("DISCORD_BOT_TOKEN")))

	// every message sent in the last hour (up to 100)
	after := snowflake.New(time.Now().Add(-time.Hour))
	messages, err := client.GetMessages(channelID, 0, 0, after, 100)
	if err != nil {
		panic(err)
	}
	for _, m := range messages {
		fmt.Println(m.ID, m.ID.Time().Format(time.RFC3339), m.Content)
	}
}
```

`id.Time()` works the same way on any real ID. You can use it to get an account's creation date (`user.ID.Time()`) without an API call.

## JSON encoding

Discord sends IDs as **strings** because JavaScript can't represent 64-bit integers exactly. `snowflake.ID` handles this for you:

```go
type Payload struct {
	ID      snowflake.ID  `json:"id"`
	OwnerID snowflake.ID  `json:"owner_id"`
	Parent  *snowflake.ID `json:"parent_id"`
}

data, _ := json.Marshal(Payload{ID: 175928847299117063})
// {"id":"175928847299117063","owner_id":"0","parent_id":null}
```

- **Marshalling** always produces a quoted string. The zero value becomes `"0"`, **not** `null` and not omitted. Use
  `*snowflake.ID` (or `omitempty`) if you need `null` or want the field left out.
- **Unmarshalling** accepts quoted strings. `null` and an unquoted `0` leave the ID at zero.
- An unquoted number like `{"id":175928847299117063}` is an error by default. If you read JSON from a source that doesn't
  quote IDs (your own database, a config file), set `snowflake.AllowUnquoted = true` once at startup. This is a
  package-level switch and affects every `ID` in the program.

## The zero value

`snowflake.ID(0)` means "no ID". DisGo uses it that way in many places. For example, `GetMessages(channelID, 0, 0, after, 100)` above
passes `0` for "no `around`" and "no `before`". Check with `id == 0`. Fields that can genuinely be absent in Discord's
payloads, like `GuildID` on a DM interaction, are `*snowflake.ID` instead, so check for `nil` first.

## Sorting

IDs grow over time, so sorting them numerically sorts objects by creation time:

```go
ids := []snowflake.ID{guildID, id, before}
slices.Sort(ids) // oldest first
```

This is how Discord orders messages, and it's why `before`/`after` pagination works on IDs instead of timestamps.

## Usage in DisGo

You'll use `snowflake.ID` in almost every DisGo call:

```go
var guildID = snowflake.GetEnv("DISCORD_GUILD_ID")

// command registration
handler.SyncCommands(client, commands, []snowflake.ID{guildID})

// event data
func onMessage(e *events.MessageCreate) {
	if e.Message.Author.ID == ownerID { /* ... */ }
}
```

Store IDs in your database as `BIGINT`/`uint64` or as `TEXT`, not as `float64`. JavaScript-style float conversion
silently corrupts the last digits.

## See also

- [Discord docs: Snowflakes](https://discord.com/developers/docs/reference#snowflakes)
- [REST client](/docs/disgo/rest) for the pagination helpers that take IDs
