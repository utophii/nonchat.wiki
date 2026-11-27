# Plugin Integration

This page describes server-plugin integrations for nonchat **1.6.7**. For Java dependencies, channel hooks, and Bukkit events, see [Developer API](API).

## Dependencies at a glance

The current [`plugin.yml`](https://github.com/utophii/nonchat/blob/439c77e/plugin/src/main/resources/plugin.yml) declares:

| Plugin | Required? | Purpose |
|---|---|---|
| [PlaceholderAPI](https://placeholderapi.com/) | **Yes** (`depend`) | Resolve placeholders in supported formats/templates |
| [LuckPerms](https://luckperms.net/) | No (`softdepend`) | Rank metadata and permission administration |
| [DiscordSRV](https://discordsrv.com/) | No (`softdepend`) | Discord chat integration |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | No (`softdepend`) | Economy-provider integration |
| ChatColor (by BusyBee) | No (`softdepend`) | Player-selected chat colors in channel messages (since `1.6.6`) |

nonchat loads at `POSTWORLD`. Install PlaceholderAPI before starting the server. LuckPerms is no longer a hard dependency; nonchat's command/channel permissions are still checked through Bukkit without it.

## PlaceholderAPI

Install the expansions required by the placeholders you actually use. For example:

```text
/papi ecloud download Player
/papi ecloud download Server
/papi ecloud download Statistic
/papi reload
```

Test a placeholder independently before adding it to a nonchat format:

```text
/papi parse me %player_name%
/papi parse me %player_ping%
```

Example chat format:

```yaml
channels:
  global:
    format: "&7[%player_world%] &f%player_name%&7: &f{message}"
```

Keep `{message}` in the format. `%...%` values are PlaceholderAPI placeholders; `{message}` is a nonchat substitution. Interactive tokens such as `[item]` are a third, separate system; see [Interactive Placeholders](Placeholders).

### Built-in nonchat expansion

nonchat registers its own expansion when enabled:

| Placeholder | Meaning |
|---|---|
| `%nonchat_spy_enabled%` | Whether this player has spy mode enabled |
| `%nonchat_msg_enabled%` | Whether this player has private messages turned on (`/msgtoggle`) |
| `%nonchat_ignored%` | Whether this player is ignoring anyone |
| `%nonchat_bubble_enabled%` | Whether chat bubbles are enabled in configuration |
| `%nonchat_caps_filter_enabled%` | Whether the caps filter is enabled in configuration |
| `%nonchat_current_channel%` | Current channel rendered with the configured language template |

The values are localized/formatted strings, not guaranteed boolean literals or raw channel IDs. Templates are under `placeholders` in `langs/messages_<language>.yml`; the current-channel template supports `{channel}` (display name) and `{id}`. Java integrations needing the channel ID should use `ChannelAPI.getPlayerChannel(player)` and `Channel.getId()`.

## LuckPerms (optional)

Install LuckPerms if you want rank prefixes/suffixes and its permission management tools. Example commands (replace group names with your own):

```text
/lp group default meta setprefix 10 "&7[Player] "
/lp group staff permission set nonchat.spy true
/lp group staff permission set nonchat.wordblocker.notify true
```

Example format:

```yaml
channels:
  global:
    format: "%luckperms_prefix% &f%player_name% %luckperms_suffix%&7: &f{message}"
```

Ensure the LuckPerms PlaceholderAPI expansion is available for `%luckperms_*%` placeholders. If you do not use LuckPerms, remove its placeholders from formats and hover text instead of leaving unresolved tokens.

Channel permissions are configured independently:

```yaml
channels:
  staff:
    enabled: true
    display-name: "Staff"
    format: "&8[Staff] &f%player_name%&7: &f{message}"
    radius: -1
    character: '#'
    send-permission: "nonchat.chat.staff.send"
    receive-permission: "nonchat.chat.staff.receive"
```

```text
/lp group staff permission set nonchat.chat.staff.send true
/lp group staff permission set nonchat.chat.staff.receive true
```

These custom nodes work because they are configured on that channel. There is no automatically created per-channel `.spy` permission; see [Commands & Permissions](Commands) for built-in spy permissions.

## Vault (optional)

To show economy information, install Vault, a compatible economy provider, and the relevant PlaceholderAPI expansion. Vault alone does not provide an economy.

```yaml
channels:
  trade:
    format: "&6[Trade] &f%player_name% &7[$%vault_eco_balance%]: &f{message}"
```

Verify the balance placeholder with `/papi parse me %vault_eco_balance%`. This is a display integration: nonchat does not implement payments, trading, or economy commands just because an economy placeholder appears in a format.

## DiscordSRV (optional)

1. Install and configure DiscordSRV, including the bot and Discord permissions.
2. Link Discord channel IDs using nonchat channel IDs as the DiscordSRV mapping keys.
3. Test each linked channel, including restricted channels.

Example in **DiscordSRV's** `config.yml`:

```yaml
Channels: {"global": "DISCORD_GLOBAL_CHANNEL_ID", "staff": "DISCORD_STAFF_CHANNEL_ID"}
```

Do not put this mapping in nonchat's configuration. Keep bot tokens private.

nonchat's outgoing routing integration resolves the nonchat channel, strips its trigger prefix, and supplies the channel ID to DiscordSRV. It rejects disabled channels, missing send permission, and empty routed messages. Configure DiscordSRV's own formats and inbound delivery separately.

Do not assume every API cancellation or local-recipient restriction automatically governs every Discord bridge path. Test moderation, world/radius scope, and private staff channels end to end before enabling them in production.

## ChatColor (optional)

Since `1.6.6`, nonchat supports BusyBee's **ChatColor** plugin directly. When both are installed, the color or gradient a player picked in ChatColor (or ChatColor's default) is applied to the text of their channel messages, including staff chat.

```yaml
# nonchat config.yml
integrations:
  chatcolor:
    enabled: true
```

- No `%chatcolor_message%` placeholder in your formats and no chat event priority changes are needed
- Only the message text is colored, not the rest of the format (prefix, name)
- ChatColor's own `settings.apply-to-message` option is respected: if it is `false`, nonchat doesn't apply the color either
- `nonchat.color` still controls only formatting that players type by hand. A player without it can still use the color they picked in ChatColor
- Private messages are not colored by ChatColor
- After a change, `/nonchat reload` picks up the new setting. nonchat also reconnects when ChatColor is enabled again

On startup the console shows `ChatColor integration enabled`. If another plugin named `ChatColor` is installed, nonchat prints a warning and uses normal chat colors.

## Geyser / Floodgate

nonchat has no Floodgate dependency, but since `1.6.7` it understands the name prefix that Floodgate gives Bedrock players (for example `.Steve`). Set it in nonchat's `config.yml`:

```yaml
mentions:
  # Same value as "username-prefix" in Floodgate's config.yml ("." by default)
  bedrock-prefix: "."
```

- `@.Steve` mentions the Bedrock player `.Steve`, with the usual coloring, sound and notification
- With `mentions.allow-without-at: true`, typing `.Steve` works too
- Mentions of online Bedrock players are not mistaken for advertising
- Use `""` if Floodgate is set up without a prefix, and run `/nonchat reload` after a change

Before `1.6.7`, names with a prefix could not be mentioned, because the `.` was not treated as part of the name.

## Hover text and click actions

```yaml
hover-text:
  enabled: true
  format:
    - "&f%player_name%"
    - "&7World: %player_world%"
    - "&7Click to send a private message"
  click-command: "/m %player_name% "
```

`click-command` suggests text in the player's input box; it does not execute it. Set it to an empty string to disable the click action. The template is resolved for the player whose name was clicked.

## Troubleshooting

- **Placeholder is literal:** test it with `/papi parse me`, verify the owning plugin/expansion, and inspect its documented spelling.
- **Missing rank prefix:** check LuckPerms metadata and expansion availability; optional dependency does not mean placeholders work without it.
- **Missing balance:** check Vault, the economy provider, and the Vault expansion.
- **Discord routing is wrong:** mapping keys must match nonchat channel IDs, not display names; review DiscordSRV logs and permissions.
- **Discord messages appear twice in game:** fixed in `1.6.6`; update nonchat. DiscordSRV now delivers Discord-to-Minecraft messages alone.
- **Bedrock players can't be mentioned:** check that `mentions.bedrock-prefix` matches Floodgate's `username-prefix`, and run `/nonchat reload`.
- **ChatColor selection is not applied:** check `integrations.chatcolor.enabled`, ChatColor's `settings.apply-to-message`, and the startup log line `ChatColor integration enabled`.
- **Java integration does not trigger:** see [API](API), especially the channel-event limitation and `provided`/`compileOnly` requirement.

## Related documentation

[Installation](Installation) · [Configuration](Configuration) · [Developer API](API) · [Troubleshooting](Troubleshooting)
