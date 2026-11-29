---
title: Webhooks
weight: 14
description: Sending, editing and deleting messages through Discord webhooks with the webhook package.
---

Webhooks let you post messages to a channel without a bot user or gateway connection, just with a webhook URL. They're great for notifications from CI pipelines, monitoring, RSS feeds and similar. DisGo's [`webhook`](https://pkg.go.dev/github.com/disgoorg/disgo/webhook) package is a small client for exactly that.

## Creating a client

Create a webhook in Discord (*Channel settings → Integrations → Webhooks*) and copy its URL. Then:

```go
client, err := webhook.NewWithURL(os.Getenv("WEBHOOK_URL"))
if err != nil {
	panic(err)
}
defer client.Close(context.TODO())
```

If you store ID and token separately:

```go
client := webhook.New(snowflake.GetEnv("WEBHOOK_ID"), os.Getenv("WEBHOOK_TOKEN"))
```

Treat the webhook URL like a password: anyone who has it can post to your channel.

## Sending messages

For plain text or embeds there are shortcuts:

```go
_, err = client.CreateContent("Deployment started")
_, err = client.CreateEmbeds([]discord.Embed{discord.NewEmbed().WithTitle("Hi")})
```

For everything else, build a [`discord.WebhookMessageCreate`](https://pkg.go.dev/github.com/disgoorg/disgo/discord#WebhookMessageCreate). Webhook messages can override the username and avatar per message:

```go
msg, err := client.CreateMessage(discord.NewWebhookMessageCreate().
	WithUsername("Deploy Bot").
	WithAvatarURL("https://example.com/avatar.png").
	WithEmbeds(discord.NewEmbed().
		WithTitle("v1.2.3 deployed").
		WithColor(0x57F287),
	),
	rest.CreateWebhookMessageParams{Wait: true},
)
if err != nil {
	panic(err)
}
fmt.Println("sent message", msg.ID)
```

{{< callout type="warning" >}}
Without `Wait: true`, Discord doesn't return the created message and the returned `*discord.Message` is `nil`. `CreateContent` and `CreateEmbeds` don't wait. Set `Wait: true` whenever you need the message (for example to edit it later) or want to be sure it was actually created.
{{< /callout >}}

### Files

```go
_, err = client.CreateMessage(discord.NewWebhookMessageCreate().
	WithContent("build log attached").
	AddFile("build.log", "", logReader),
	rest.CreateWebhookMessageParams{},
)
```

### Allowed mentions

Like the bot client, the webhook client allows user, role and `@everyone` mentions by default. Change the default with `webhook.WithDefaultAllowedMentions(...)` when creating the client, or per message with `WithAllowedMentions`.

## Editing and deleting

Webhooks can only edit and delete their own messages:

```go
_, err = client.UpdateContent(msg.ID, "Deployment finished")

_, err = client.UpdateMessage(msg.ID, discord.NewWebhookMessageUpdate().
	WithEmbeds(discord.NewEmbed().WithTitle("v1.2.3 rolled back").WithColor(0xED4245)),
	rest.UpdateWebhookMessageParams{},
)

err = client.DeleteMessage(msg.ID)
```

`client.GetMessage(id)` fetches a message, `client.GetWebhook()`, `UpdateWebhook(...)` and `DeleteWebhook()` manage the webhook itself.

## Threads and forums

```go
// post into an existing thread
_, err = client.CreateMessageInThread(discord.NewWebhookMessageCreate().WithContent("in a thread"), threadID)

// in a forum or media channel webhook: create a new post
_, err = client.CreateMessage(discord.NewWebhookMessageCreate().
	WithContent("starts a new forum post").
	WithThreadName("Release notes v1.2.3"),
	rest.CreateWebhookMessageParams{Wait: true},
)
```

`UpdateMessageInThread` and `DeleteMessageInThread` work the same way. `WithAppliedTags(...)` sets forum tags on new posts.

## Rate limits and concurrency

The webhook client has the same rate limiter as the bot's REST client, so you can call it from many goroutines and requests are queued per Discord's limits. `rest.WithDelay(d)` delays a single request. See [`_examples/webhook`](https://github.com/disgoorg/disgo/tree/master/_examples/webhook), which sends 10 messages concurrently.

## Webhooks from a bot

A bot can create and manage webhooks through its REST client (needs the *Manage Webhooks* permission), then hand the ID and token to a webhook client, for example to post with custom names and avatars:

```go
wh, err := client.Rest.CreateWebhook(channelID, discord.WebhookCreate{Name: "Logger"})
if err != nil {
	return err
}

hook := webhook.New(wh.ID(), wh.Token)
_, _ = hook.CreateContent("created by my bot")
```

The REST client also has all webhook endpoints directly (`client.Rest.CreateWebhookMessage(id, token, ...)`, `GetWebhooks(channelID)`, `UpdateWebhookMessage`, …) if you don't want a separate client.

## Options

| Option | Purpose |
| --- | --- |
| `webhook.WithLogger(logger)` | Logger |
| `webhook.WithRestClientConfigOpts(...)` | Configure the underlying `rest.Client` (HTTP client, rate limiter, …) |
| `webhook.WithRestClient(c)` | Use your own `rest.Client`, e.g. share one between many webhook clients |
| `webhook.WithWebhooks(w)` | Use your own `rest.Webhooks` |
| `webhook.WithDefaultAllowedMentions(m)` | Default allowed mentions |

## See also

- [REST](/docs/disgo/rest): embeds, files and allowed mentions work the same way
- [Discord docs: Webhooks](https://discord.com/developers/docs/resources/webhook)
- [Go reference: webhook](https://pkg.go.dev/github.com/disgoorg/disgo/webhook)
