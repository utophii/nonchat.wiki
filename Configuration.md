# Configuration

This page provides detailed documentation for all configuration options available in nonchat. The main configuration file is located at `plugins/nonchat/config.yml`.

## 📁 Configuration Files

### Main Configuration
- **File:** `plugins/nonchat/config.yml`
- **Purpose:** Main plugin configuration
- **Auto-reload:** Yes (use `/nonchat reload`)

### Language Files
- **Files:** `plugins/nonchat/langs/messages_en.yml`, `messages_ru.yml`, `messages_es.yml`
- **Purpose:** Localization and message customization
- **Languages:** English (en), Russian (ru), Spanish (es)

### Moderation
- **File:** `plugins/nonchat/moderation.yml`
- **Purpose:** Chat filters and sanction tiers ([Chat Moderation](Moderation))
- **Auto-reload:** Yes (use `/nonchat reload`)

### Strike Storage
- **File:** `plugins/nonchat/strikes.yml`
- **Purpose:** Moderation strikes of each player (since `1.6.7`), stored by UUID
- **Note:** Managed by the plugin - do not edit while the server is running

### Death Messages
- **File:** `plugins/nonchat/deaths.yml`
- **Purpose:** Custom death messages ([DeathMessages](DeathMessages))

### Ignore Storage
- **File:** `plugins/nonchat/ignore.yml`
- **Purpose:** Persistent ignore lists (since `1.6.3`), stored by UUID
- **Note:** Managed by the plugin - do not edit while the server is running

### Private Message Toggle Storage
- **File:** `plugins/nonchat/msgtoggle.yml`
- **Purpose:** Players who turned private messages off with `/msgtoggle` (since `1.6.6`), stored by UUID
- **Note:** Managed by the plugin - do not edit while the server is running

### Config Updates
When the plugin updates, missing options are added to your `config.yml`, `deaths.yml` and `moderation.yml` automatically, and your own values are kept. This includes custom auto-broadcasts. The bundled language files (`messages_en.yml`, `messages_ru.yml`, `messages_es.yml`) are updated the same way, so new messages appear without deleting the file. Before changing a file, the plugin saves a copy in `plugins/nonchat/backups/`. If a file has a YAML error, it is left untouched. Old filter settings from `config.yml` are moved to `moderation.yml`, see [Upgrading from 1.6.6](Moderation#-upgrading-from-166).

## ⚙️ Main Configuration Options

### Basic Settings

```yaml
# Plugin language (en, ru, es)
language: en

# Enable debug mode for troubleshooting
debug: false

# Check for plugin updates on startup
update-checker: true

# Default channel for new players
default-channel: "local"
```

### Optional Integrations

```yaml
integrations:
  chatcolor:
    # Apply the player's BusyBee ChatColor selection to channel message bodies
    enabled: true
```

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `integrations.chatcolor.enabled` | boolean | Apply the player's current ChatColor selection (or ChatColor's default) to channel messages, including staff chat. Only works when ChatColor is installed | `true` |

Added in `1.6.6`. No `%chatcolor_message%` placeholder or chat event priority changes are needed. ChatColor's own `settings.apply-to-message` option is also respected. `nonchat.color` still controls only formatting that players type by hand, not the ChatColor selection. See [Plugin Integration](Integration).

### Message Delivery Settings

```yaml
message-delivery:
  # Notify players when messages aren't delivered
  notify-undelivered: true
```

### Interactive Placeholders

```yaml
interactive-placeholders:
  # Enable/disable all interactive placeholders
  enabled: true

  # ==================================================
  # CUSTOM INTERACTIVE PLACEHOLDERS
  # Define your own interactive placeholders here.
  # Each placeholder can have custom activation name, format, hover text, and permissions.
  #
  # Activation: Use [placeholder] in chat to activate (e.g., [loc] activates location placeholder)
  # Available Variables in format and hover-text:
  #   Basic: {player}, {world}, {x}, {y}, {z}, {server_name}, {online_players}, {max_players}
  #   Item (for item placeholder): {item_name}, {item_id}, {item_amount}, {item_lore}, {item_enchantments}, {item_durability}
  #   Ping (for ping placeholder): {ping}, {ping_quality}
  # Click Action Types: command, suggest_command, open_url, none
  # ==================================================
  custom-placeholders:
    # Built-in item placeholder - shows held item with customizable format and hover info
    item:
      enabled: true
      placeholder: "item"  # Activated by [item] in chat
      display-name: "Held Item"
      description: "Shows the item currently held in main hand with customizable format and hover information"
      permission: ""
      format: "&f[{item_name}]"
      hover-text:
        - "&#FFAFFBItem ID: &f{item_id}"
        - "&#FFAFFBAmount: &f{item_amount}"
        - "&#FFAFFBLore: &f{item_lore}"
        - "&#FFAFFBEnchantments: &f{item_enchantments}"
        - "&#FFAFFBDurability: &f{item_durability}"
      click-action:
        type: "none"

    # Built-in ping placeholder - shows connection latency with color coding
    ping:
      enabled: true
      placeholder: "ping"  # Activated by [ping] in chat
      display-name: "Player Ping"
      description: "Shows current ping in milliseconds with color-coded status"
      permission: ""
      format: "{ping}ms"
      hover-text:
        - "Current ping: {ping}ms"
        - "Connection quality: {ping_quality}"
      click-action:
        type: "none"
```

### Mention Sounds and Colors

```yaml
# Mention sounds and colors
mention-sounds:
  # Enable/disable sound when player is mentioned
  enabled: true
  # Sound to play when player is mentioned. Leave empty to disable
  sound: "entity.experience_orb.pickup"
  # Volume of the mention sound (0.0 to 1.0)
  volume: 1.0
  # Pitch of the mention sound (0.5 to 2.0)
  pitch: 1.0

mention-colors:
  # Enable/disable mention coloring for the sender
  enabled: true
  # Color to apply to @mentions in the sender's message
  color: "&#FFAFFB"
```

### Mentions

```yaml
mentions:
  # Master switch for the whole mention system
  enabled: true
  # If true, typing an online player's name mentions them even without '@'
  allow-without-at: false
  # Name prefix that Floodgate/Geyser adds to Bedrock players ("" = none)
  bedrock-prefix: "."
  # Notification shown to the mentioned player, written as "<type>:<text>"
  mention-message: "message:&#ffffffYou were mentioned in chat by &#84FFB8%player_name%!"
```

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `mentions.enabled` | boolean | Master switch. When `false`, mentions don't color names, play sounds, show notifications or offer `@name` tab-completions | `true` |
| `mentions.allow-without-at` | boolean | Treat a bare online player name (e.g. `Steve`) as a mention, in addition to `@Steve` | `false` |
| `mentions.bedrock-prefix` | string | Prefix of Bedrock player names (Floodgate's `username-prefix`). Lets `@.Steve` and `.Steve` work as mentions. `""` if you use no prefix | `"."` |
| `mentions.mention-message` | string | What the mentioned player sees; see below | chat message |

> Enabling `allow-without-at` on servers with short or common player names may cause unintended mentions.

`bedrock-prefix` was added in `1.6.7`. Set it to the same value as `username-prefix` in Floodgate's `config.yml`. See [Plugin Integration](Integration#geyser--floodgate).

#### Mention Notification

Added in `1.6.6`. Before that, the text came from the `mentioned` key in the language file. That key is no longer used, so if you changed it, copy your text into `mentions.mention-message`.

The value is written as `<type>:<text>`:

| Type | Where it appears |
|------|------------------|
| `message:<text>` | A regular chat message |
| `actionbar:<text>` | Text above the hotbar |
| `title:<text>` | A title on screen (`titlebar:` works too) |
| `bossbar:<text>` | A boss bar at the top of the screen |

Set it to `""` or `"none"` to show nothing. A value without one of these types is ignored, and a warning is printed in the console. The sound from `mention-sounds` is separate and still plays when the notification is empty.

Extra options go after the text, separated by `|`:

```yaml
mentions:
  # Title with a subtitle
  mention-message: "title:&#84FFB8You were mentioned!|subtitle:&#ffffffby %player_name%|fadein:10|stay:70|fadeout:20"

  # Boss bar for 5 seconds
  # mention-message: "bossbar:&#84FFB8%player_name% mentioned you|color:pink|overlay:progress|progress:1.0|duration:5"

  # Action bar
  # mention-message: "actionbar:&#84FFB8%player_name% mentioned you!"
```

| Type | Options |
|------|---------|
| `title` | `subtitle`, `fadein`, `stay`, `fadeout` (all in ticks) |
| `bossbar` | `color` (`pink`, `blue`, `red`, `green`, `yellow`, `purple`, `white`), `overlay` (`progress`, `notched_6`, `notched_10`, `notched_12`, `notched_20`), `progress` (`0.0`-`1.0`), `duration` (seconds) |

PlaceholderAPI placeholders are resolved for the player **who sent** the mention, so `%player_name%` is the sender's name. A new boss bar replaces the one still on screen instead of stacking.

> In `1.6.6` and `1.6.7`, `{player}` is **not** replaced in `mention-message`, even though the comments in the default `config.yml` use it. Use `%player_name%` instead.

## 📡 Chat Channels Configuration

### Channel Structure

```yaml
channels:
  channel_id:           # Unique channel identifier
    enabled: true       # Enable/disable channel
    display-name: "Channel Name"  # Display name
    format: "chat format"         # Message format
    radius: -1          # Chat radius (-1 = global)
    character: '!'      # Trigger string/word (max 10 chars, no spaces)
    send-permission: "" # Permission to send messages
    receive-permission: "" # Permission to receive messages
    cooldown: 0         # Cooldown in seconds
    min-length: 0       # Minimum message length
    max-length: -1      # Maximum message length (-1 = unlimited)
    switch-message: ""  # Message shown when switching to this channel
```

### Channel Options Explained

| Option | Type | Description | Example |
|--------|------|-------------|---------|
| `enabled` | boolean | Whether the channel is active | `true` |
| `display-name` | string | Name shown to players | `"Global Chat"` |
| `format` | string | Chat message format | `"§7[%display%] %player%: {message}"` |
| `radius` | number/string/list/map | Chat range in blocks, world scope, or per-world radii | `-1` (global), `100` (local), `world`, `[world, lobby]` |
| `character` | char/string | Channel trigger string | `'!'`, `'@'`, `'!staff'`, `''` (none) |
| `send-permission` | string | Permission to send messages | `"nonchat.chat.global"` |
| `receive-permission` | string | Permission to receive messages | `"nonchat.chat.global"` |
| `cooldown` | number | Seconds between messages | `5` |
| `min-length` | number | Minimum message length | `1` |
| `max-length` | number | Maximum message length | `256` |
| `switch-message` | string | Message sent when the player switches to this channel | `"&aYou joined staff chat"` |

### Multi-World Channels

`radius` also accepts a list of worlds or a per-world map:

```yaml
channels:
  local:
    # Different radius per world
    radius:
      world: 100
      world_nether: 50
      lobby: -1

  survival:
    # One shared chat for several worlds, no distance limit
    radius:
      - world
      - world_nether
      - world_the_end
```

The radius of the sender's world is used; players in unlisted worlds do not receive the message.
See [Chat Channels](Channels) for details.

### Default Channels

```yaml
channels:
  global:
    enabled: true
    display-name: "Global"
    format: "§7(§6G§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
    radius: -1
    character: '!'
    send-permission: ""
    receive-permission: ""
    cooldown: 0
    min-length: 0
    max-length: -1
    switch-message: ""
  
  local:
    enabled: true
    display-name: "Local"
    format: "§7(§6L§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
    radius: 100
    character: ''
    send-permission: ""
    receive-permission: ""
    cooldown: 0
    min-length: 0
    max-length: -1
    switch-message: ""
  
  staff:
    enabled: true
    display-name: "Staff"
    format: "§7(§bSC§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
    radius: -1
    character: '!staff'
    send-permission: "nonchat.chat.staff"
    receive-permission: "nonchat.chat.staff"
    cooldown: 0
    min-length: 0
    max-length: -1
    switch-message: ""
```

## 👋 Join & Quit Messages Configuration
```yaml
join-messages:
  # Enable/disable custom join messages.
  enabled: true
  # The format for the join message.
  format: "§8(§a+§8) %luckperms_prefix% §f%player_name%§r %luckperms_suffix%"
  # The format for the first join message (shown only once per player).
  first-join-format: "§8(§a+§8) §f%player_name%§r §7joined for the first time!"
  # Enable/disable sound when player joins.
  sound-enabled: true
  # Sound to play when player joins (Minecraft sound names).
  sound: "entity.experience_orb.pickup"
  # Volume of the join sound (0.0 to 1.0).
  sound-volume: 1.0
  # Pitch of the join sound (0.5 to 2.0).
  sound-pitch: 1.0

quit-messages:
  # Enable/disable custom quit messages.
  enabled: true
  # The format for the quit message.
  format: "§8(§c-§8) %luckperms_prefix% §f%player_name%§r %luckperms_suffix%"
  # Enable/disable sound when player quits.
  sound-enabled: true
  # Sound to play when player quits (Minecraft sound names).
  sound: "entity.villager.no"
  # Volume of the quit sound (0.0 to 1.0).
  sound-volume: 1.0
  # Pitch of the quit sound (0.5 to 2.0).
  sound-pitch: 1.0
```

## 💬 Private Chat Configuration

```yaml
private-chat:
  # Enable/disable private messages (/msg, /reply, /msgtoggle)
  enabled: true
  sender:
    # Format for the message seen by the sender
    format: "§8[§fYou §8-> §f{receiver}§8] §f{message}"
    hover:
      # Enable/disable hover text on the sender's message
      enabled: true
      # Text to display on hover
      text:
        - "§7Sent to §f{receiver}"
        - "§8Click to reply"
  receiver:
    # Format for the message seen by the receiver
    format: "§8[§f{sender} §f-> §fYou§8] §f{message}"
    hover:
      # Enable/disable hover text on the receiver's message
      enabled: true
      # Text to display on hover
      text:
        - "§7From §f{sender}"
        - "§8Click to reply"
  
  click-actions:
    # Enable/disable click-to-reply functionality on private messages
    enabled: true
    # Command suggested when the receiver clicks the message
    receiver-reply-command: "/msg {sender} "
    # Command suggested when the sender clicks their own message
    sender-reply-command: "/msg {receiver} "

  # Sound to play when a private message is received. Leave empty to disable
  sound: ""
  # Volume of the private message sound (0.0 to 1.0)
  sound-volume: 1.0
  # Pitch of the private message sound (0.5 to 2.0)
  sound-pitch: 1.0

  # Optionally restrict private messages and their player tab-completions by world
  world-separation:
    enabled: false
    # Worlds in the same group can message one another. Worlds not listed in a
    # group are isolated to their exact world. World names are case-insensitive
    groups:
      main:
        - world
        - world_nether
        - world_the_end
      # Example: a player in world1 can only message another player in world1
      # world1:
      #   - world1

# Format for spy mode messages
spy-format: "§f{sender} §7-> §f{target}§7: §7{message}"
```

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `private-chat.enabled` | boolean | Turns private messages off for the whole server. `/msg`, `/reply` and `/msgtoggle` then answer "This command is disabled" | `true` |
| `click-actions.receiver-reply-command` | string | Suggested when the receiver clicks the message. `{sender}` and `{receiver}` are replaced | `"/msg {sender} "` |
| `click-actions.sender-reply-command` | string | Suggested when the sender clicks their own message, so they reply to the right person | `"/msg {receiver} "` |
| `sound` | string | Sound the receiver hears. Empty disables it | `""` |
| `sound-volume` / `sound-pitch` | number | Volume (`0.0`-`1.0`) and pitch (`0.5`-`2.0`) | `1.0` / `1.0` |

> `1.6.6` replaced the old `click-actions.reply-command` with `receiver-reply-command` and `sender-reply-command`. Before, clicking your own sent message suggested a reply to yourself. The old value is not carried over, so if you changed it, copy it into `receiver-reply-command`.

### Private Message World Separation

Added in `1.6.4`. When `private-chat.world-separation.enabled` is `true`:

| Behaviour | Description |
|-----------|-------------|
| `/msg`, `/tell`, `/w` | Only players inside the sender's world group can be messaged |
| Tab-completion | Player suggestions and `@mention` suggestions are filtered by the same rule |
| `/reply` | Follows the same restriction |
| `/spy` | Spies only see conversations inside their own world group, unless they have `nonchat.spy.all` |
| Blocked targets | Reported as "player not found", so players from other scopes are not exposed |

Rules:
- Worlds listed in the same group can talk to each other
- A world that is not listed in any group can only talk to itself
- World names are case-insensitive
- Console senders are never restricted

### Available Placeholders
- `{sender}` - Sender's name
- `{receiver}` - Receiver's name (for sender format)
- `{target}` - Target's name (for spy format)
- `{message}` - Message content

## 📢 Broadcast Configuration

```yaml
broadcast:
  # Format for broadcast messages
  format: "\n§#FFAFFBBroadcast: §f{message}\n"
  
  # Enable random auto-broadcast messages
  random: true

  # Sound to play when a broadcast is received. Leave empty to disable
  sound: ""
  sound-volume: 1.0   # 0.0 to 1.0
  sound-pitch: 1.0    # 0.5 to 2.0
  
  # Example auto-broadcast configuration
  example:
    enabled: true                    # Enable this broadcast
    message: "Welcome to our server!" # Message content
    interval: 60                    # Interval in seconds
    display-in-console: true        # Whether this auto-broadcast should also be logged to console
```

### Broadcast Placeholders
- `{message}` - The broadcast message content
- PlaceholderAPI placeholders are resolved per player for auto-broadcasts

The broadcast sound (added in `1.6.6`) plays for manual `/broadcast` messages and for auto-broadcasts.

## 💭 Chat Bubbles Configuration

```yaml
chat-bubbles:
  enabled: true          # Enable chat bubbles
  duration: 5            # Duration in seconds
  height: 2.5            # Height above player in blocks
  background-color: "#00000000"  # Supports #RRGGBB and #RRGGBBAA
  scale: 1.0             # Overall scale of the chat bubble
  scale-x: 1.0           # Individual axis scale multipliers
  scale-y: 1.0
  scale-z: 1.0
```

Transparent chat bubble backgrounds use ARGB colors and work only on 1.19.4+ and newer.

## 🎭 Roleplay Commands Configuration

```yaml
roleplay-commands:
  me:
    enabled: true
    format: "&7*%player_name%: {message}"
  
  roll:
    enabled: true
    format: "&7*%player_name% rolled a {number}"
```

### Roleplay Placeholders
- `%player_name%` - Player's username
- `{message}` - Message content (for /me)
- `{number}` - Rolled number (for /roll)

Since `1.6.7`, `/me` messages go through [chat moderation](Moderation), are hidden from players who ignore the sender, and follow the same [formatting permissions](#formatting-in-player-messages) as chat. Before, any player could use colors and MiniMessage tags in `/me`.

## 💡 Hover Text Configuration

```yaml
hover-text:
  enabled: true
  format:
    - "&#FFAFFB⭐ %player_name%"
    - "&#FFAFFB► Rank: &#FFFFFF%luckperms_prefix%"
    - "&#FFAFFB► Balance: &#FFFFFF$%vault_eco_balance%"
    - "&#FFAFFB► Level: &#FFFFFF%player_level%"
    - "&#FFAFFB► Playtime: &#FFFFFF%statistic_time_played%"
    - "&#FFAFFB► Location: &#FFFFFF%player_world%"
    - "&#FFAFFB► Ping: &#FFFFFF%player_ping%ms"
    - "§7"
    - "§8Click to send a private message"
  click-command: "/m %player_name% "
```

`hover-text.click-command` is a suggested command, not an automatically executed command. PlaceholderAPI resolves the template for the player whose name was clicked. Keep the trailing space when preparing a private message; set `click-command: ""` to disable clicking. The hover feature must be enabled and have non-empty hover text.

## 🛡️ Chat Moderation

Since `1.6.7` the chat filters (banned words, caps, advertising, spam) are configured in `plugins/nonchat/moderation.yml`, not in `config.yml`. Every rule can escalate through sanction tiers, for example warn, then kick, then ban. Old `banned-words`, `caps-filter`, `anti-ad` and `anti-spam` sections are moved there automatically on the first start of `1.6.7`.

See [Chat Moderation](Moderation) for all options, tiers, strikes and the upgrade notes.

## 🎨 Color Codes and Formatting

### Minimessage Colors
```yaml
# Minimessage color format
format: "<red>This is red text</red>"
format: "<color:#FFAFFB>This is custom pink<color:#FFAFFB>"
```

### HEX Colors
```yaml
# HEX color format
format: "&#FF0000This is red text"
format: "&#FFAFFBThis is custom pink"
```

### Legacy Colors
```yaml
# Legacy Minecraft color codes
format: "§cRed text §aGreen text §9Blue text"
format: "§lBold §oItalic §nUnderlined §mStrikethrough §kObfuscated"
```

### Color Code Reference

| Code | Color | Code | Format |
|------|-------|------|--------|
| §0 | Black | §l | Bold |
| §1 | Dark Blue | §o | Italic |
| §2 | Dark Green | §n | Underline |
| §3 | Dark Aqua | §m | Strikethrough |
| §4 | Dark Red | §k | Obfuscated |
| §5 | Dark Purple | §r | Reset |
| §6 | Gold | | |
| §7 | Gray | | |
| §8 | Dark Gray | | |
| §9 | Blue | | |
| §a | Green | | |
| §b | Aqua | | |
| §c | Red | | |
| §d | Light Purple | | |
| §e | Yellow | | |
| §f | White | | |

### Formatting in Player Messages

The formats above are written by you, so every color and MiniMessage tag works in them. Text typed **by players** is limited:

| Permission | What the player can use in chat, `/msg`, `/reply` and `/me` |
|------------|-------------------------------------------------------------|
| none | No formatting. Codes and tags are removed |
| `nonchat.color` | Colors, HEX, gradients, rainbow, transitions, bold/italic/underline/strikethrough/obfuscated, reset |
| `nonchat.color` + `nonchat.format.click` | Also `<click:...>` |
| `nonchat.color` + `nonchat.format.hover` | Also `<hover:...>` |
| `nonchat.color` + `nonchat.format.insertion` | Also `<insert:...>` |

The `nonchat.format.*` permissions were added in `1.6.7` (default: op) and only work together with `nonchat.color`. Other MiniMessage tags, such as `<font>`, `<key>` or `<lang>`, are never parsed in player messages. Before `1.6.7`, `nonchat.color` allowed every tag, including click events that run commands.

Links that players type are still made clickable by the plugin itself. Since `1.6.7` text that only looks like a link but has no valid host is shown as plain text instead.

## 🔧 Advanced Configuration

### Channel Management Commands

You can create and manage channels using in-game commands:
[Channels configuration](Channels)
[Death messages configuration](DeathMessages)
[Moderation configuration](Moderation)
