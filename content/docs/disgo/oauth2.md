---
title: OAuth2
weight: 15
description: Logging users in with Discord via the oauth2 package - authorization URLs, sessions, user data and linked roles.
---

OAuth2 lets users log in to *your* website or app with their Discord account and grant you access to data such as their profile, guilds or connections. DisGo's [`oauth2`](https://pkg.go.dev/github.com/disgoorg/disgo/oauth2) package implements the authorization code flow, including state handling, sessions and token refresh.

## Setup

1. In the [Developer Portal](https://discord.com/developers/applications), open your app's *OAuth2* page.
2. Copy the **Client ID** and **Client Secret** (keep the secret private).
3. Add your **redirect URL**, e.g. `http://localhost:8080/callback`. It must match the `RedirectURI` you use in code exactly.

```go
client := oauth2.New(clientID, clientSecret)
```

## The login flow

{{% steps %}}

### Redirect the user to Discord

`GenerateAuthorizationURL` builds the authorize URL with the scopes you request. It also generates a random `state` and remembers it (with the redirect URI) to protect against CSRF.

### Discord redirects back

After the user approves, Discord redirects to your redirect URL with `code` and `state` query parameters.

### Start a session

`StartSession(code, state)` validates the state and exchanges the code for an access token. The returned [`oauth2.Session`](https://pkg.go.dev/github.com/disgoorg/disgo/oauth2#Session) holds the access token, refresh token, granted scopes and expiry.

{{% /steps %}}

A complete example web server:

```go {filename="main.go"}
package main

import (
	"fmt"
	"net/http"
	"os"
	"sync"

	"github.com/disgoorg/snowflake/v2"

	"github.com/disgoorg/disgo/discord"
	"github.com/disgoorg/disgo/oauth2"
)

var (
	clientID     = snowflake.GetEnv("DISCORD_CLIENT_ID")
	clientSecret = os.Getenv("DISCORD_CLIENT_SECRET")
	baseURL      = os.Getenv("BASE_URL") // e.g. http://localhost:8080

	client = oauth2.New(clientID, clientSecret)

	mu       sync.Mutex
	sessions = map[snowflake.ID]oauth2.Session{}
)

func main() {
	http.HandleFunc("/login", handleLogin)
	http.HandleFunc("/callback", handleCallback)
	_ = http.ListenAndServe(":8080", nil)
}

func handleLogin(w http.ResponseWriter, r *http.Request) {
	url := client.GenerateAuthorizationURL(oauth2.AuthorizationURLParams{
		RedirectURI: baseURL + "/callback",
		Scopes: []discord.OAuth2Scope{
			discord.OAuth2ScopeIdentify,
			discord.OAuth2ScopeGuilds,
			discord.OAuth2ScopeConnections,
		},
	})
	http.Redirect(w, r, url, http.StatusSeeOther)
}

func handleCallback(w http.ResponseWriter, r *http.Request) {
	query := r.URL.Query()
	session, _, err := client.StartSession(query.Get("code"), query.Get("state"))
	if err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	user, err := client.GetUser(session)
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}

	mu.Lock()
	sessions[user.ID] = session // store it in your database in a real app
	mu.Unlock()

	guilds, _ := client.GetGuilds(session)
	connections, _ := client.GetConnections(session)

	_, _ = fmt.Fprintf(w, "Hi %s! You are in %d guilds and have %d connections.",
		user.Username, len(guilds), len(connections))
}
```

The second return value of `StartSession` is the incoming webhook created when you request the `discord.OAuth2ScopeWebhookIncoming` scope (otherwise `nil`).

## Fetching user data

Each method checks that the session isn't expired and has the required scope, returning `oauth2.ErrSessionExpired` or a "missing scope" error otherwise:

| Method | Required scope | Returns |
| --- | --- | --- |
| `GetUser(session)` | `OAuth2ScopeIdentify` (+ `OAuth2ScopeEmail` for the email) | `*discord.OAuth2User` |
| `GetGuilds(session)` | `OAuth2ScopeGuilds` | `[]discord.OAuth2Guild` (first 200) |
| `GetMember(session, guildID)` | `OAuth2ScopeGuildsMembersRead` | `*discord.Member` in that guild |
| `GetConnections(session)` | `OAuth2ScopeConnections` | `[]discord.Connection` (Steam, GitHub, …) |
| `GetApplicationRoleConnection(session, appID)` | `OAuth2ScopeRoleConnectionsWrite` | The user's [linked role](#linked-roles) data |

For users in more than 200 guilds, page through them with the underlying REST client: `client.Rest.GetCurrentUserGuildsPage(session.AccessToken, 0, 200, 0, false)`.

## Sessions and refreshing

Access tokens expire (usually after 7 days). `session.Expired()` tells you whether it has; `VerifySession` returns the session unchanged if it's still valid, or refreshes it:

```go
session, err = client.VerifySession(session)
if err != nil {
	// refresh failed (e.g. the user revoked access): send them through login again
}
// persist the possibly refreshed session
```

`RefreshSession(session)` always refreshes. `Session` has JSON tags, so you can store it as JSON in your database.

### State handling

The default state controller keeps states in memory with a TTL. That breaks if you run several instances behind a load balancer, or if the user takes too long. Configure it with `oauth2.WithStateControllerOpts(oauth2.WithMaxTTL(...))`, or implement [`oauth2.StateController`](https://pkg.go.dev/github.com/disgoorg/disgo/oauth2#StateController) (`NewState(redirectURI) string`, `UseState(state) string`) backed by a shared store and pass it with `oauth2.WithStateController`. An unknown or expired state makes `StartSession` return `oauth2.ErrStateNotFound`.

## Bot invite URLs

The same URL builder creates bot invite links. Bot-only scopes don't need a redirect URI:

```go
inviteURL := client.GenerateAuthorizationURL(oauth2.AuthorizationURLParams{
	Scopes:      []discord.OAuth2Scope{discord.OAuth2ScopeBot, discord.OAuth2ScopeApplicationsCommands},
	Permissions: discord.PermissionSendMessages | discord.PermissionViewChannel,
})
```

`AuthorizationURLParams` also has `GuildID`, `DisableGuildSelect` and `IntegrationType` (guild vs. user install).

## Linked roles

[Linked roles](https://discord.com/developers/docs/tutorials/configuring-app-metadata-for-linked-roles) let server admins require metadata from your app (e.g. "level ≥ 10 in our game") to get a role.

1. Register the metadata fields once with the bot's REST client.
2. Set the *Linked Roles Verification URL* in the Developer Portal to a page that starts the OAuth2 flow with `OAuth2ScopeRoleConnectionsWrite`.
3. After login, write the user's values with `UpdateApplicationRoleConnection`.

```go
// 1. once, e.g. at startup
_, err = botClient.Rest.UpdateApplicationRoleConnectionMetadata(botClient.ApplicationID, []discord.ApplicationRoleConnectionMetadata{
	{
		Type:        discord.ApplicationRoleConnectionMetadataTypeIntegerGreaterThanOrEqual,
		Key:         "level",
		Name:        "Level",
		Description: "Minimum level in our game",
	},
})

// 2. login URL for the verification page
url := oauthClient.GenerateAuthorizationURL(oauth2.AuthorizationURLParams{
	RedirectURI: baseURL + "/callback",
	Scopes:      []discord.OAuth2Scope{discord.OAuth2ScopeIdentify, discord.OAuth2ScopeRoleConnectionsWrite},
})

// 3. in the callback, after StartSession
_, err = oauthClient.UpdateApplicationRoleConnection(session, botClient.ApplicationID, discord.ApplicationRoleConnectionUpdate{
	PlatformName:     omit.Ptr("My Game"),
	PlatformUsername: omit.Ptr("PlayerOne"),
	Metadata: &map[string]string{
		"level": strconv.Itoa(42),
	},
})
```

Keep the session to update the values later (e.g. when the player levels up). A full runnable version is [`_examples/verified_roles`](https://github.com/disgoorg/disgo/tree/master/_examples/verified_roles).

## Options

| Option | Purpose |
| --- | --- |
| `oauth2.WithLogger(logger)` | Logger |
| `oauth2.WithRestClientConfigOpts(...)` | Configure the underlying `rest.Client`, e.g. `rest.WithHTTPClient` |
| `oauth2.WithRestClient(c)` / `oauth2.WithOAuth2(o)` | Inject your own REST client / `rest.OAuth2` |
| `oauth2.WithStateController(sc)` / `oauth2.WithStateControllerOpts(...)` | Custom state storage / configure the default one |

## See also

- [`_examples/oauth2`](https://github.com/disgoorg/disgo/tree/master/_examples/oauth2)
- [Discord docs: OAuth2](https://discord.com/developers/docs/topics/oauth2)
- [Go reference: oauth2](https://pkg.go.dev/github.com/disgoorg/disgo/oauth2)
