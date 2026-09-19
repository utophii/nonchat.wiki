# Frequently Asked Questions

Answers for nonchat **1.6.5**. For errors and diagnostic steps, see [Troubleshooting](Troubleshooting).

## Which Minecraft versions and server software should I use?

The current source targets **Minecraft 1.21.6–26.3** and uses Paper APIs. Use Paper or a compatible fork, such as Purpur, and check the selected release's game-version metadata. Older wiki references to 1.16.5 are not requirements for 1.6.5. Plain Bukkit/Spigot and Folia should not be assumed supported.

Use Java 21 for Paper 1.21.x and Java 25 for Paper 26.1+; see [Installation](Installation) and the [Paper requirements](https://docs.papermc.io/paper/getting-started/#requirements).

## Is LuckPerms required?

No. In 1.6.5, **PlaceholderAPI is required**; LuckPerms, Vault, and DiscordSRV are optional. If you do not install LuckPerms, remove its placeholders from your chat/hover formats. Bukkit permission checks still apply.

## How do I reload configuration?

Back up and edit the files under `plugins/nonchat/`, then run `/nonchat reload` with `nonchat.reload`. Do not use a server-wide `/reload` as an installation/update procedure; restart when replacing JARs or changing dependencies.

The plugin supports `en`, `ru`, and `es` language files in `plugins/nonchat/langs/`. Select the language with `language` in `config.yml`.

## Why do placeholders appear as plain text?

There are different placeholder systems:

- `%player_name%`, `%luckperms_prefix%`, and similar tokens require the appropriate PlaceholderAPI plugin/expansion.
- `{message}` is a nonchat chat-format substitution.
- `[item]`, `[ping]`, and custom interactive placeholders must be enabled/configured in nonchat.

Use `/papi parse me %player_name%` to test PlaceholderAPI. Check each interactive placeholder's `permission` setting. See [Integration](Integration) and [Placeholders](Placeholders).

## How do I switch channels?

Use `/channel list`, then `/channel set <id>` (or `/ch set <id>`). A configured trigger such as `!` routes a message to its channel. Access still depends on the channel's enabled state and send permission. See [Channels](Channels).

## Why is nobody receiving my local message or mention?

Check channel radius, configured worlds, receive permissions, and ignore lists. A `nonchat.spy.all` viewer is a special case. Mention eligibility also respects channel range; mentioning a player does not make a local message global. The undelivered-message warning is controlled by `message-delivery.notify-undelivered`.

## Can I restrict private messages by world?

Yes. Configure `private-chat.world-separation` and its world groups. `/reply` rechecks the current world scope at delivery time. See [Configuration](Configuration).

## Do channel filters also protect private messages?

**Do not rely on that in the current 1.6.5 source.** The normal private-message delivery method does not call its built-in filter helper. For custom moderation, developers can inspect/cancel `NonchatPrivateMessageEvent`. Test `/msg` and `/reply` separately; see [Developer API](API).

## How do I change what clicking a player's name does?

Set `hover-text.click-command`, for example `"/m %player_name% "`. It suggests a command rather than executing it. An empty string disables clicking. Hover text must be enabled and non-empty. See [Configuration](Configuration).

## How do I configure banned-word and advertisement notifications?

- Banned words: `banned-words.message`, `console-notify`, and `actions`; staff notification permission is `nonchat.wordblocker.notify`, and the language template is `banned-words-detected`.
- Advertisement detection: `anti-ad.staff-notify` and `anti-ad.notify-message`; staff permission is `nonchat.ad.notify`.

In 1.6.5, removing `block` from banned-word actions does not make detection warn-only. See [Configuration](Configuration) for details.

## Is there an API for other plugins?

Yes. The separate `nonchat-api` module exposes channel lookup, message filters/processors, and Bukkit events for private messages and broadcasts. Add it as `provided`/`compileOnly`, declare `depend: [nonchat]`, and register your hooks in `onEnable()`.

The [Developer API](API) page includes Maven/Gradle setup, a complete example, method references, lifecycle rules, and limitations. In particular, `NonchatChannelMessageEvent` exists but is not emitted by the current 1.6.5 chat pipeline; use filters/processors for working channel hooks.

## Where are custom death messages configured?

In `plugins/nonchat/deaths.yml`. See [Custom Death Messages](DeathMessages) for cause-specific variants, tracking, and placeholders.

## How do I report a bug?

Include the nonchat version, server software/version, Java version, a minimal reproduction, relevant configuration, and the console stack trace. Remove bot tokens, private messages, IP addresses, and other sensitive data before sharing logs. Report on [GitHub Issues](https://github.com/utophii/nonchat/issues) or ask in [Discord](https://discord.gg/NAWsxe3J3R).
