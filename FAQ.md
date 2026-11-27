# Frequently Asked Questions

Answers for nonchat **1.6.7**. For errors and diagnostic steps, see [Troubleshooting](Troubleshooting).

## Which Minecraft versions and server software should I use?

The current source targets **Minecraft 1.21.6–26.3** and uses Paper APIs. Use Paper or a compatible fork, such as Purpur, and check the selected release's game-version metadata. Older wiki references to 1.16.5 are not requirements for 1.6.7. Plain Bukkit/Spigot and Folia should not be assumed supported.

Use Java 21 for Paper 1.21.x and Java 25 for Paper 26.1+; see [Installation](Installation) and the [Paper requirements](https://docs.papermc.io/paper/getting-started/#requirements).

## Is LuckPerms required?

No. **PlaceholderAPI is required**; LuckPerms, Vault, DiscordSRV, and ChatColor are optional. If you do not install LuckPerms, remove its placeholders from your chat/hover formats. Bukkit permission checks still apply.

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

## Can players turn off private messages?

Yes, since 1.6.6. A player runs `/msgtoggle` to turn their private messages off or on; the choice is saved in `msgtoggle.yml`. While off, they can neither receive nor send private messages. Staff can toggle others with `/msgtoggle <player>` (`nonchat.msgtoggle.others`) and message them anyway with `nonchat.msgtoggle.bypass`. To turn private messages off for the whole server, set `private-chat.enabled: false`. Show the state with `%nonchat_msg_enabled%`.

## Do chat filters also protect private messages?

Yes, since 1.6.6. Banned words, caps, advertising, and spam check `/msg` and `/reply` from players with the same settings and bypass permissions as public chat. Since 1.6.7 they also check `/me`. Messages sent from the console are not filtered. Developers can add their own moderation with `NonchatPrivateMessageEvent`, see [Developer API](API).

## How do I change what clicking a player's name does?

Set `hover-text.click-command`, for example `"/m %player_name% "`. It suggests a command rather than executing it. An empty string disables clicking. Hover text must be enabled and non-empty. See [Configuration](Configuration).

## Where did the filter settings in config.yml go?

Since 1.6.7 they are in `plugins/nonchat/moderation.yml`. On the first start of 1.6.7 the old `banned-words`, `caps-filter`, `anti-ad` and `anti-spam` sections are moved there automatically, and a copy of the old file is saved as `config.yml.pre-moderation.bak`. Some sections were renamed: `caps-filter` is now `caps`, `anti-ad` is `advertising`, `anti-spam` is `spam`. After the upgrade, replace `{player}` with `%player_name%` in `notify-message` and commands, because `{player}` is no longer replaced. See [Upgrading from 1.6.6](Moderation#-upgrading-from-166).

## How do I punish players who keep breaking the rules?

Use sanction tiers in `moderation.yml` (since 1.6.7). Every violation gives a strike, and each tier runs once the player has enough strikes, for example a warning at 1 strike, a kick at 3 and a ban at 5. Strikes of a kind reset after the tier's `expire` passes without a new violation, and they are kept across restarts in `strikes.yml`. See [Chat Moderation](Moderation).

## How do I configure banned-word and advertisement notifications?

Every rule in `moderation.yml` (`banned-words`, `caps`, `advertising`, and each `spam` check) has `message` (player warning), `notify-message` (staff/console text), `console-notify`, and `tiers`. Add `notify-staff` to a tier's `actions` to notify staff with the rule's permission (`nonchat.wordblocker.notify`, `nonchat.caps.notify`, `nonchat.ad.notify`, `nonchat.spam.notify`). Operators always receive notifications.

Set `block: false` to make a rule warn-only: the violation is reported, but the message is sent. See [Chat Moderation](Moderation) for details.

## Why can't players use click or hover tags in chat any more?

Since 1.6.7, `nonchat.color` covers only colors, gradients and text decorations. `<click>`, `<hover>` and `<insert>` in player messages need `nonchat.format.click`, `nonchat.format.hover` and `nonchat.format.insertion` as well (default: op). This stops players from sending messages that run commands when clicked. See [Formatting in Player Messages](Configuration#formatting-in-player-messages).

## Can Bedrock players be mentioned?

Yes. Set `mentions.bedrock-prefix` in `config.yml` (since 1.6.7) to Floodgate's `username-prefix`, `"."` by default. Then `@.Steve` mentions the Bedrock player `.Steve`. See [Plugin Integration](Integration#geyser--floodgate).

## How do I change the "you were mentioned" notification?

Edit `mentions.mention-message` in `config.yml`. It can be a chat message, action bar, title, or boss bar, for example `"actionbar:&#84FFB8%player_name% mentioned you!"`. Set it to `""` to show nothing. Since 1.6.6, the `mentioned` key in the language files is no longer used. See [Configuration](Configuration).

## Is there an API for other plugins?

Yes. The separate `nonchat-api` module exposes channel lookup, message filters/processors, and Bukkit events for private messages and broadcasts. Add it as `provided`/`compileOnly`, declare `depend: [nonchat]`, and register your hooks in `onEnable()`.

The [Developer API](API) page includes Maven/Gradle setup, a complete example, method references, lifecycle rules, and limitations. In particular, `NonchatChannelMessageEvent` exists but is not emitted by the 1.6.7 chat pipeline. Use filters/processors for working channel hooks.

## Where are custom death messages configured?

In `plugins/nonchat/deaths.yml`. See [Custom Death Messages](DeathMessages) for cause-specific variants, tracking, and placeholders.

## How do I report a bug?

Include the nonchat version, server software/version, Java version, a minimal reproduction, relevant configuration, and the console stack trace. Remove bot tokens, private messages, IP addresses, and other sensitive data before sharing logs. Report on [GitHub Issues](https://github.com/utophii/nonchat/issues) or ask in [Discord](https://discord.gg/NAWsxe3J3R).
