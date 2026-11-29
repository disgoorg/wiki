---
title: Cache
weight: 11
description: Enabling caches with flags, filtering with policies, reading from the cache and plugging in a custom cache.
---

The [`cache`](https://pkg.go.dev/github.com/disgoorg/disgo/cache) package keeps Discord entities (guilds, channels, members, roles, …) in memory. It is filled and updated automatically from [gateway events](/docs/disgo/events), so reading from it is instant and doesn't cost API requests.

## Nothing is cached by default

{{< callout type="warning" >}}
**DisGo caches nothing by default** (`cache.FlagsNone`), apart from the bot's own user. Calls like `client.Caches.Guild(id)` return `false` until you enable the matching cache flag.
{{< /callout >}}

Enable caches with `cache.WithCaches` and the flags you need:

```go
client, err := disgo.New(token,
	bot.WithGatewayConfigOpts(gateway.WithIntents(
		gateway.IntentGuilds,
		gateway.IntentGuildMembers,
		gateway.IntentGuildVoiceStates,
	)),
	bot.WithCacheConfigOpts(
		cache.WithCaches(cache.FlagGuilds, cache.FlagChannels, cache.FlagRoles, cache.FlagMembers, cache.FlagVoiceStates),
	),
)
```

## Flags and intents

A cache can only hold what Discord sends you, so each flag only makes sense with the matching intent:

| Flag | Caches | Needed intent(s) |
| --- | --- | --- |
| `FlagGuilds` | Guilds (`discord.CacheGuild`) | `IntentGuilds` |
| `FlagChannels` | Guild channels and threads | `IntentGuilds` |
| `FlagRoles` | Roles | `IntentGuilds` |
| `FlagMembers` | Members | `IntentGuildMembers` for the full picture (without it you only get members from messages, voice states, interactions…) |
| `FlagThreadMembers` | Thread members | `IntentGuilds`, `IntentGuildMembers` |
| `FlagVoiceStates` | Voice states | `IntentGuildVoiceStates` |
| `FlagPresences` | Presences | `IntentGuildPresences` |
| `FlagMessages` | Messages | `IntentGuildMessages`/`IntentDirectMessages` |
| `FlagEmojis`, `FlagStickers`, `FlagGuildSoundboardSounds` | Expressions | `IntentGuildExpressions` |
| `FlagStageInstances` | Stage instances | `IntentGuilds` |
| `FlagGuildScheduledEvents` | Scheduled events | `IntentGuildScheduledEvents` |
| `FlagsAll` | everything | all of the above |

Even with `IntentGuildMembers`, Discord only sends all members of small guilds up front. Use [member chunking](/docs/disgo/gateway#member-chunking) if you need every member of large guilds.

## Reading from the cache

`client.Caches` (a [`cache.Caches`](https://pkg.go.dev/github.com/disgoorg/disgo/cache#Caches)) has getters for every entity. They return a copy plus an `ok` bool:

```go
func onMessage(e *events.GuildMessageCreate) {
	caches := e.Client().Caches

	guild, ok := caches.Guild(e.GuildID)
	if !ok {
		return
	}
	fmt.Println(guild.Name, guild.MemberCount)

	if member, ok := caches.Member(e.GuildID, e.Message.Author.ID); ok {
		fmt.Println(member.EffectiveName())

		// computed from cached roles and channel overwrites
		perms := caches.MemberPermissions(member)
		fmt.Println(perms.Has(discord.PermissionManageMessages))

		if ch, ok := caches.Channel(e.ChannelID); ok {
			fmt.Println(caches.MemberPermissionsInChannel(ch, member).Has(discord.PermissionSendMessages))
		}
	}

	// iterate with range-over-func
	for ch := range caches.ChannelsForGuild(e.GuildID) {
		fmt.Println(ch.Name())
	}

	if vs, ok := caches.VoiceState(e.GuildID, e.Message.Author.ID); ok && vs.ChannelID != nil {
		fmt.Println("user is in voice channel", *vs.ChannelID)
	}
}
```

Some useful methods:

| Method | Returns |
| --- | --- |
| `Guild(id)`, `Guilds()`, `GuildsLen()` | Guilds |
| `Channel(id)`, `ChannelsForGuild(guildID)` | Guild channels |
| `GuildTextChannel(id)`, `GuildVoiceChannel(id)`, `GuildThread(id)`, `GuildMessageChannel(id)`, … | A channel already asserted to a specific type |
| `Member(guildID, userID)`, `Members(guildID)`, `MembersLen(guildID)` | Members |
| `SelfUser()`, `SelfMember(guildID)` | The bot itself |
| `Role(guildID, roleID)`, `Roles(guildID)`, `MemberRoles(member)` | Roles |
| `MemberPermissions(member)`, `MemberPermissionsInChannel(channel, member)` | Computed permissions |
| `VoiceState(guildID, userID)`, `AudioChannelMembers(channel)` | Voice |
| `Presence(guildID, userID)`, `Message(channelID, messageID)`, `Emoji(...)`, `Sticker(...)` | Other entities |

Many events have cache helpers too, e.g. `e.Guild()` and `e.Channel()` on message events.

A typical pattern is "cache first, REST fallback":

```go
member, ok := client.Caches.Member(guildID, userID)
if !ok {
	m, err := client.Rest.GetMember(guildID, userID)
	if err != nil {
		return err
	}
	member = *m
}
```

## Cache policies

Policies decide **which** entities of an enabled cache are stored. A policy is a `func(entity T) bool`; returning `false` skips caching that entity. The default policy for every cache is `cache.PolicyAll`.

```go
bot.WithCacheConfigOpts(
	cache.WithCaches(cache.FlagGuilds, cache.FlagChannels, cache.FlagMembers, cache.FlagVoiceStates),

	// don't cache bots
	cache.WithMemberCachePolicy(func(m discord.Member) bool {
		return !m.User.Bot
	}),

	// don't cache voice channels
	cache.WithChannelCachePolicy(func(ch discord.GuildChannel) bool {
		return ch.Type() != discord.ChannelTypeGuildVoice
	}),
)
```

Built-in policies:

| Policy | Effect |
| --- | --- |
| `cache.PolicyAll[T]` / `cache.PolicyNone[T]` | Cache everything / nothing |
| `cache.PolicyMembersInclude(guildIDs...)` | Only members of these guilds |
| `cache.PolicyMembersPending` | Only members that haven't passed membership screening yet |
| `cache.PolicyMembersInVoice(caches)` | Only members currently in a voice channel (needs the voice state cache) |

Combine policies with `.Or(...)` and `.And(...)`, or `cache.AnyPolicy(...)` and `cache.AllPolicies(...)`:

```go
cache.WithMemberCachePolicy(cache.PolicyMembersInclude(guildID).Or(cache.PolicyMembersPending))
```

There is a `With…CachePolicy` option for every cache: `WithGuildCachePolicy`, `WithChannelCachePolicy`, `WithRoleCachePolicy`, `WithMemberCachePolicy`, `WithThreadMemberCachePolicy`, `WithPresenceCachePolicy`, `WithVoiceStateCachePolicy`, `WithMessageCachePolicy`, `WithEmojiCachePolicy`, `WithStickerCachePolicy`, `WithStageInstanceCachePolicy`, `WithGuildScheduledEventCachePolicy` and `WithGuildSoundboardSoundCachePolicy`.

## Memory considerations

- Only enable the flags you actually read from. Members, presences and messages are by far the largest caches.
- `FlagMessages` keeps **every** message it sees until it's deleted (or its channel/guild goes away). On a busy bot that grows without bound; use a strict policy or a custom cache with eviction if you need it.
- `FlagPresences` together with `IntentGuildPresences` is expensive on large bots.
- Chunking all members of all guilds ([member chunking](/docs/disgo/gateway#member-chunking)) multiplies member cache size.
- Entities from REST calls are **not** put into the cache automatically.

## Custom caches

Each cache can be replaced with your own implementation, e.g. to add expiry, size limits or to store data in Redis. Implement [`cache.Cache[T]`](https://pkg.go.dev/github.com/disgoorg/disgo/cache#Cache) (keyed by ID, used for guilds and channels) or [`cache.GroupedCache[T]`](https://pkg.go.dev/github.com/disgoorg/disgo/cache#GroupedCache) (keyed by group ID + ID, e.g. guild ID + user ID for members) and wrap it with the matching constructor:

```go
bot.WithCacheConfigOpts(
	cache.WithCaches(cache.FlagGuilds, cache.FlagMembers),
	cache.WithMemberCache(cache.NewMemberCache(newMyGroupedCache[discord.Member]())),
)
```

`GroupedCache[T]` requires `Get`, `Put`, `Remove`, `GroupRemove`, `RemoveIf`, `GroupRemoveIf`, `Len`, `GroupLen`, `All` and `GroupAll`. A complete, thread-safe map-based implementation is in [`_examples/custom_cache`](https://github.com/disgoorg/disgo/tree/master/_examples/custom_cache).

Note that cache flags and policies are enforced by DisGo's default `cache.DefaultCache`/`cache.NewGroupedCache` implementations. A custom implementation receives every `Put` and must do its own filtering. You can also replace the whole thing by implementing `cache.Caches` and passing it with `bot.WithCaches`.

## See also

- [Gateway](/docs/disgo/gateway): intents and member chunking
- [Events](/docs/disgo/events): `Old…` fields on update events come from the cache
- [Go reference: cache](https://pkg.go.dev/github.com/disgoorg/disgo/cache)
