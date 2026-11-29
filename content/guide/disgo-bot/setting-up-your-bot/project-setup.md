---
title: Project Setup
prev: guide/getting-started/installing-go-disgo
next: guide/disgo-bot/setting-up-your-bot/main-file
weight: 1
---

## Configuration

Remember your [Token?](/guide/getting-started/app-setup/#the-bot-token)
We're going to need it now.

Recall that the token is **very important**, and we need to protect it from being leaked as best as we possibly can. That's why we never write it directly into our code. Instead, our bot reads its settings from a small **config file** written in [TOML](https://toml.io), a simple `key = value` format. It needs two values for now:

| Key | Value |
| --- | --- |
| `token` | Your bot token from the [developer portal](https://discord.com/developers/applications). |
| `guild_id` | The ID of the server you test your bot in. We'll register our commands there, because guild commands show up instantly. |

### Getting your guild ID

{{% steps %}}

### Enable Developer Mode

In Discord, open *User Settings → Advanced* and turn on **Developer Mode**.

### Copy the server ID

Right-click the server you invited your bot to and click **Copy Server ID**.

{{% /steps %}}

## Creating the config file

We'll create two files in the project folder:

- `config.example.toml` lists every setting with a placeholder value. It contains no secrets, so it's committed to Git and tells everyone who clones your project what to fill in.
- `config.toml` is the real file with your token. It **never** gets committed.

Start with the example file:

```toml {filename="config.example.toml"}
[bot]
# Your bot token from the Discord Developer Portal. Keep it secret!
token = "your-bot-token"
# The ID of the server you test your bot in. No quotes: IDs are numbers.
guild_id = 123456789012345678
```

Then copy it to `config.toml` (`cp` works in bash, zsh and PowerShell; use `copy` in cmd):

```sh
cp config.example.toml config.toml
```

Open `config.toml` and replace the placeholders with your bot token and the guild ID you just copied.

`[bot]` starts a *table* (a section) and the lines below it are its keys. In later chapters we'll add more sections to the same file, for example a channel for the [feedback form](/guide/building-features/feedback-form).

{{< callout type="warning" >}}
Write IDs **without quotes**: `guild_id = 123456789012345678`, not `guild_id = "123456789012345678"`. Our bot reads IDs as numbers (`snowflake.ID`), and a quoted ID fails with an error like `cannot decode TOML string into struct field ... of type snowflake.ID`. The token, on the other hand, is text and needs its quotes.
{{< /callout >}}

To read the file, we use the [go-toml](https://github.com/pelletier/go-toml) package (the [bot template](/guide/bot-template) uses it too). Add it to your project:

```sh
go get github.com/pelletier/go-toml/v2
```

We'll write the code that loads the file in the [next chapter](/guide/disgo-bot/setting-up-your-bot/main-file). It rejects keys it doesn't know, so a typo like `tokne = "..."` is reported as an error instead of being silently ignored.

## Keep your secrets out of Git

**Never commit your token.** Create a `.gitignore` file in your project folder (or add to the one you have) so Git ignores `config.toml`:

```text {filename=".gitignore"}
config.toml
```

`config.example.toml` is *not* ignored, so it's committed as intended. Your project now looks like this:

{{< filetree/container >}}
  {{< filetree/folder name="awesome-discord-bot" >}}
    {{< filetree/file name=".gitignore" >}}
    {{< filetree/file name="config.example.toml" >}}
    {{< filetree/file name="config.toml" >}}
    {{< filetree/file name="go.mod" >}}
    {{< filetree/file name="go.sum" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

{{< callout type="warning" >}}
If you ever push your token by accident, [reset it](/guide/getting-started/app-setup/#the-bot-token) in the developer portal immediately. Discord also scans public GitHub repositories and resets tokens it finds there.
{{< /callout >}}
