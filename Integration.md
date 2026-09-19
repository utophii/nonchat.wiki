# Plugin Integration

This page describes server-plugin integrations for nonchat **1.6.5**. For Java dependencies, channel hooks, and Bukkit events, see [Developer API](API).

## Dependencies at a glance

The current [`plugin.yml`](https://github.com/utophii/nonchat/blob/0c377d2/plugin/src/main/resources/plugin.yml) declares:

| Plugin | Required? | Purpose |
|---|---|---|
| [PlaceholderAPI](https://placeholderapi.com/) | **Yes** (`depend`) | Resolve placeholders in supported formats/templates |
| [LuckPerms](https://luckperms.net/) | No (`softdepend`) | Rank metadata and permission administration |
| [DiscordSRV](https://discordsrv.com/) | No (`softdepend`) | Discord chat integration |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | No (`softdepend`) | Economy-provider integration |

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
- **Java integration does not trigger:** see [API](API), especially the channel-event limitation and `provided`/`compileOnly` requirement.

## Related documentation

[Installation](Installation) · [Configuration](Configuration) · [Developer API](API) · [Troubleshooting](Troubleshooting)
