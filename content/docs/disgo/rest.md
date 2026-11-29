---
title: REST
weight: 5
description: Calling the Discord HTTP API - messages, embeds, files, mentions, reactions, fetching data, pagination, errors and rate limits.
---

The [`rest`](https://pkg.go.dev/github.com/disgoorg/disgo/rest) package covers every Discord HTTP endpoint. On a bot client it's available as `client.Rest` (or `e.Client().Rest` inside listeners). Rate limits are handled automatically.

## How it's organized

[`rest.Rest`](https://pkg.go.dev/github.com/disgoorg/disgo/rest#Rest) is one interface that embeds a sub-interface per API area: `Channels`, `Guilds`, `Members`, `Users`, `Threads`, `Interactions`, `Applications`, `Webhooks`, `Emojis`, `Stickers`, `Invites`, `AutoModeration`, `GuildScheduledEvents`, `StageInstances`, `SoundboardSounds`, `SKUs`, `OAuth2`, `Voice`, `Gateway` and `GuildTemplates`. All methods are promoted, so you call them directly:

```go
msg, err := client.Rest.CreateMessage(channelID, discord.NewMessageCreate().WithContent("hi"))
guild, err := client.Rest.GetGuild(guildID, true)
member, err := client.Rest.GetMember(guildID, userID)
```

Every method accepts optional [request options](#request-options) as its last arguments. The sub-interfaces also exist as standalone constructors (`rest.NewChannels(restClient, ...)` etc.) if you only need one area.

## Sending messages

Messages are built with [`discord.MessageCreate`](https://pkg.go.dev/github.com/disgoorg/disgo/discord#MessageCreate). You can fill the struct directly or use the chainable `With…`/`Add…` methods. Both produce the same value; pick whatever reads better.

{{< tabs >}}
{{< tab name="With… helpers" >}}
```go
_, err := client.Rest.CreateMessage(channelID, discord.NewMessageCreate().
	WithContent("Hello, World!").
	WithSuppressNotifications(true),
)
```
{{< /tab >}}
{{< tab name="Struct literal" >}}
```go
_, err := client.Rest.CreateMessage(channelID, discord.MessageCreate{
	Content: "Hello, World!",
	Flags:   discord.MessageFlagSuppressNotifications,
})
```
{{< /tab >}}
{{< /tabs >}}

{{< callout type="info" >}}
Older DisGo versions and tutorials use `discord.NewMessageCreateBuilder()`, `.SetContent(...)` and `.Build()`. The builders are gone: `discord.NewMessageCreate()` returns a plain `MessageCreate` value and every `With…` method returns a modified copy, so there's no `Build()` step. The same applies to `NewMessageUpdate`, `NewEmbed`, `NewWebhookMessageCreate` and friends.
{{< /callout >}}

`WithContentf` works like `fmt.Sprintf`. To DM a user, create the DM channel first:

```go
dm, err := client.Rest.CreateDMChannel(userID)
if err != nil {
	return err
}
_, err = client.Rest.CreateMessage(dm.ID(), discord.NewMessageCreate().WithContent("psst"))
```

### Embeds

```go
embed := discord.NewEmbed().
	WithTitle("Server stats").
	WithDescription("Some numbers").
	WithColor(0x5865F2).
	AddField("Members", "1234", true).
	AddField("Channels", "42", true).
	WithFooter("Updated", "").
	WithTimestamp(time.Now())

_, err := client.Rest.CreateMessage(channelID, discord.NewMessageCreate().
	WithContent("Here are the stats:").
	WithEmbeds(embed),
)
```

There are helpers for every embed field: `WithAuthor`, `WithURL`, `WithImage`, `WithThumbnail`, `WithFields`, `RemoveField`, … For modern layouts with sections, galleries and containers, see [Components V2](/docs/disgo/components).

### Files and attachments

Attach files from any `io.Reader`:

```go
f, err := os.Open("report.txt")
if err != nil {
	return err
}
defer f.Close()

_, err = client.Rest.CreateMessage(channelID, discord.NewMessageCreate().
	WithContent("Here is your report").
	AddFile("report.txt", "the weekly report", f), // name, description (alt text), reader
)
```

Reference an uploaded image from an embed with `attachment://<filename>`:

```go
_, err = client.Rest.CreateMessage(channelID, discord.NewMessageCreate().
	AddFiles(discord.NewFile("chart.png", "", pngReader)).
	WithEmbeds(discord.NewEmbed().WithImage("attachment://chart.png")),
)
```

Pass `discord.FileFlagSpoiler` as the last argument of `AddFile`/`NewFile` to mark a file as spoiler.

### Replies

```go
_, err = client.Rest.CreateMessage(channelID, discord.NewMessageCreate().
	WithContent("This is a reply").
	WithMessageReferenceByID(messageID),
)
```

`WithMessageReference(&discord.MessageReference{...})` gives full control (e.g. `FailIfNotExists`, or forwarding with `Type: discord.MessageReferenceTypeForward`).

### Allowed mentions

Allowed mentions control which mentions in a message actually ping. **DisGo's default allows user, role and `@everyone` mentions and pings replied users**, matching Discord's behavior. If your bot echoes user input, restrict this, or a user can make your bot ping `@everyone`.

Per message:

```go
_, err = client.Rest.CreateMessage(channelID, discord.NewMessageCreate().
	WithContentf("Hey %s, welcome!", discord.UserMention(userID)).
	WithAllowedMentions(&discord.AllowedMentions{
		Users: []snowflake.ID{userID}, // only ping this user
	}),
)
```

Or change the default for the whole client:

```go
disgo.New(token,
	bot.WithRestConfigOpts(
		rest.WithDefaultAllowedMentions(discord.AllowedMentions{
			Parse:       []discord.AllowedMentionType{discord.AllowedMentionTypeUsers},
			RepliedUser: true,
		}),
	),
)
```

The default applies to messages, interaction responses and webhook messages sent through the client whenever you don't set `AllowedMentions` yourself. See [`_examples/default_allowed_mentions`](https://github.com/disgoorg/disgo/tree/master/_examples/default_allowed_mentions).

## Editing and deleting messages

```go
// edit with the helpers
_, err = client.Rest.UpdateMessage(channelID, messageID, discord.NewMessageUpdate().
	WithContent("Hello again, World!"),
)

// or with the struct: fields are pointers, nil means "don't change"
_, err = client.Rest.UpdateMessage(channelID, messageID, discord.MessageUpdate{
	Content: omit.Ptr("edited"),
	Embeds:  &[]discord.Embed{}, // empty slice removes all embeds
})

err = client.Rest.DeleteMessage(channelID, messageID, rest.WithReason("cleanup"))
err = client.Rest.BulkDeleteMessages(channelID, messageIDs) // 2-100 messages, max. 14 days old
```

`omit.Ptr` comes from [`github.com/disgoorg/omit`](/docs/libraries/omit).

## Reactions

Emojis are passed as strings: a unicode emoji, or `name:id` for custom emojis.

```go
err = client.Rest.AddReaction(channelID, messageID, "👍")
err = client.Rest.AddReaction(channelID, messageID, "custom_emoji:123456789012345678")
err = client.Rest.RemoveOwnReaction(channelID, messageID, "👍")
err = client.Rest.RemoveUserReaction(channelID, messageID, "👍", userID)
err = client.Rest.RemoveAllReactions(channelID, messageID)
```

## Fetching guilds, channels and members

```go
guild, err := client.Rest.GetGuild(guildID, true) // true = include approximate counts
fmt.Println(guild.Name, guild.ApproximateMemberCount)

channel, err := client.Rest.GetChannel(channelID) // discord.Channel interface
fmt.Println(channel.Name(), channel.Type())

channels, err := client.Rest.GetGuildChannels(guildID)

member, err := client.Rest.GetMember(guildID, userID)
fmt.Println(member.EffectiveName())

user, err := client.Rest.GetUser(userID)

err = client.Rest.AddMemberRole(guildID, userID, roleID, rest.WithReason("verified"))
```

`GetChannel` returns the `discord.Channel` interface; use a type switch or assertion (`channel.(discord.GuildTextChannel)`) for type-specific fields.

Every REST call is a network round-trip that counts against rate limits. If you have the gateway running, check the [cache](/docs/disgo/cache) first (`client.Caches.Guild(id)`, `client.Caches.Member(guildID, userID)`) and fall back to REST.

## Pagination

Endpoints that return lists in pages have `…Page` helpers that fetch page after page for you: `GetMessagesPage`, `GetBansPage`, `GetAuditLogPage`, `GetThreadMembersPage`, `GetGuildScheduledEventUsersPage`, `GetPollAnswerVotesPage`, `GetChannelPinsPage`, `GetCurrentUserGuildsPage` and `GetSKUSubscriptionsPage`.

```go
// walk backwards through a channel's history, starting before messageID, 50 per page
page := client.Rest.GetMessagesPage(channelID, messageID, 50)
for page.Previous() {
	for _, m := range page.Items {
		fmt.Println(m.ID, m.Content)
	}
}
if page.Err != nil && !errors.Is(page.Err, rest.ErrNoMorePages) {
	slog.Error("failed to page messages", slog.Any("err", page.Err))
}
```

`Previous()` fetches items **before** the current position (older), `Next()` fetches items **after** it (newer). Both return `false` when there are no more items (`page.Err == rest.ErrNoMorePages`) or a request failed (`page.Err` is the error). See [`_examples/pagination`](https://github.com/disgoorg/disgo/tree/master/_examples/pagination).

For paginated message components (buttons to flip pages) see the [paginator](/docs/libraries/paginator) library.

## Errors

When Discord answers with an error, REST methods return a [`*rest.Error`](https://pkg.go.dev/github.com/disgoorg/disgo/rest#Error) containing the JSON error code, the message and the raw request/response.

Check for specific [JSON error codes](https://discord.com/developers/docs/topics/opcodes-and-status-codes#json-json-error-codes) with `rest.IsJSONErrorCode`:

```go
_, err := client.Rest.GetMessage(channelID, messageID)
if rest.IsJSONErrorCode(err, rest.JSONErrorCodeUnknownMessage) {
	// the message was deleted
}
if rest.IsJSONErrorCode(err, rest.JSONErrorCodeMissingAccess, rest.JSONErrorCodeLackPermissionsToPerformAction) {
	// the bot can't see the channel or lacks permissions
}
```

Or inspect the error yourself:

```go
var restErr *rest.Error
if errors.As(err, &restErr) {
	fmt.Println(restErr.Code, restErr.Message, restErr.Response.StatusCode)
}
```

For validation errors (code `50035`, *Invalid Form Body*), `err.Error()` includes the path of each invalid field, which tells you exactly what's wrong with your payload.

## Rate limits

The default REST client has a rate limiter that tracks Discord's per-route buckets and the global limit. Requests wait until their bucket is free, and `429` responses are retried automatically (up to 10 times by default). You normally don't have to think about it, but be aware that **a REST call can block** while waiting for a bucket; pass a context with `rest.WithCtx` to bound that.

Tune it via the REST client config:

```go
disgo.New(token,
	bot.WithRestClientConfigOpts(
		rest.WithHTTPClient(&http.Client{Timeout: 20 * time.Second}),
		rest.WithRateLimiterConfigOpts(rest.WithMaxRetries(5)),
	),
)
```

You can also inject your own `rest.RateLimiter` with `rest.WithRateLimiter` (e.g. one shared across processes), or point the client at a REST proxy with `rest.WithURL` (see [`_examples/proxy`](https://github.com/disgoorg/disgo/tree/master/_examples/proxy)).

## Request options

The trailing `...rest.RequestOpt` arguments modify a single request:

| Option | Effect |
| --- | --- |
| `rest.WithCtx(ctx)` | Use this context for cancellation/timeouts (default: `context.TODO()`) |
| `rest.WithReason(reason)` | Sets `X-Audit-Log-Reason`, shown in the guild's audit log |
| `rest.WithDelay(d)` | Wait before sending the request |
| `rest.WithHeader(key, value)` | Add a custom header |
| `rest.WithQueryParam(key, value)` | Add a query parameter |
| `rest.WithDiscordLocale(locale)` | Sets `X-Discord-Locale` |
| `rest.WithToken(type, token)` | Override the `Authorization` header (e.g. bearer tokens) |
| `rest.WithCheck(func() bool)` | Abort the request right before sending if the check returns `false` |

```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

err = client.Rest.AddBan(guildID, userID, 24*time.Hour,
	rest.WithReason("spam"),
	rest.WithCtx(ctx),
)
```

## See also

- [Interactions](/docs/disgo/interactions): responding to commands uses dedicated methods, not `CreateMessage`
- [Webhooks](/docs/disgo/webhooks)
- [Cache](/docs/disgo/cache)
- [Discord API reference](https://discord.com/developers/docs/reference)
- [Go reference: rest](https://pkg.go.dev/github.com/disgoorg/disgo/rest)
