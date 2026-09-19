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

### Death Messages
- **File:** `plugins/nonchat/deaths.yml`
- **Purpose:** Custom death messages ([DeathMessages](DeathMessages))

### Ignore Storage
- **File:** `plugins/nonchat/ignore.yml`
- **Purpose:** Persistent ignore lists (since `1.6.3`), stored by UUID
- **Note:** Managed by the plugin - do not edit while the server is running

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
  # Sound to play when player is mentioned (Minecraft sound names)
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
  # If true, typing an online player's name mentions them even without '@'
  allow-without-at: false
```

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `mentions.allow-without-at` | boolean | Treat a bare online player name (e.g. `Steve`) as a mention, in addition to `@Steve` | `false` |

> Enabling `allow-without-at` on servers with short or common player names may cause unintended mentions.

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
    # Command executed when clicking to reply. Use {sender} as a placeholder
    reply-command: "/msg {sender} "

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

## 🛡️ Content Filtering Configuration

> **Limitation:** the normal private-message delivery path does not call the built-in filter helper. Do not assume these channel filters also protect `/msg` and `/reply`. Developers can moderate PMs with [`NonchatPrivateMessageEvent`](API).

### Word Filter

```yaml
banned-words:
  # Enable/disable the word blocking feature
  enabled: true

  # Simple text matching (case-insensitive)
  words:
    - "spam"
    - "badword"
    - "anotherbadword"
    - "плохой"

  # Regex patterns for advanced filtering (case-insensitive)
  patterns:
    - '.*\btest\b.*'      # any message containing the word "test"
    - '.*\d{4,}.*'        # 4 or more consecutive digits

  message: "&#ff0000You are not allowed to use this word!"
  console-notify: true
  actions:
    - block
    - notify-staff
```

| Option | Type | Description |
|--------|------|-------------|
| `enabled` | boolean | Enable the word filter |
| `words` | array | Plain words that are blocked (case-insensitive) |
| `patterns` | array | Regex patterns that block a message when matched |
| `message` | string | Player warning; supports PlaceholderAPI and `%message%`; empty disables the warning |
| `console-notify` | boolean | Include console in `notify-staff` notifications |
| `actions` | array | `block`, `notify-staff`, or console commands with PlaceholderAPI placeholders |

Players with `nonchat.antiblockedwords` bypass this filter. Staff notifications use `nonchat.wordblocker.notify` (operators also receive them) and the language-file key `banned-words-detected`, with `{player}` and `{message}`.

Detected banned word is blocked even if `block` is omitted from `actions`; removing that action does not create a warn-only mode. `words` uses case-insensitive substring matching, not whole-word matching.

### Caps Filter

```yaml
caps-filter:
  enabled: true
  max-caps-percentage: 70  # Maximum percentage of capital letters
  min-length: 4            # Minimum message length to check
```

### Anti-Advertisement System

```yaml
anti-ad:
  enabled: true
  sensitivity: 0.7                  # Detection sensitivity (0.0-1.0)
  whitelisted-urls:                 # Allowed URLs
    - "discord.gg/NAWsxe3J3R"
    - "yourserver.com"
  staff-notify: true                # Notify staff about ads
  notify-message: '&#FFAFFB[nonchat] &f%player_name% posted advertisement: &#ff0000{message}'
  punish-command: "ban %player_name% advertising"  # Auto-punishment command
```

### Anti-Advertisement Options

| Option | Type | Description |
|--------|------|-------------|
| `enabled` | boolean | Enable anti-advertisement system |
| `sensitivity` | number | Detection sensitivity (0.0–1.0; values above 0.5 enable additional checks) |
| `whitelisted-urls` | array | List of allowed URLs/invite codes |
| `staff-notify` | boolean | Notify staff with `nonchat.ad.notify` permission and console |
| `notify-message` | string | Staff/console template; supports PlaceholderAPI and `{message}` for flagged text |
| `punish-command` | string | Command to execute when ad is detected |

### Anti-Spam System

```yaml
anti-spam:
  # Enable/disable the anti-spam filter
  enabled: true
  
  # Enable/disable console notifications when spam is detected
  console-notify: true
  
  # Repetitive message detection
  repetitive:
    # Enable/disable repetitive message detection
    enabled: true
    # Maximum number of identical messages allowed within the time window
    threshold: 3
    # Time window in seconds to check for repetitive messages
    time-window: 10
    # Warning message sent to the player when repetitive spam is detected
    message: "&cPlease do not send the same message repeatedly!"
    # Actions to execute when repetitive spam is detected
    actions:
      - block
      - notify-staff
  
  # Similar message detection
  similar:
    # Enable/disable similar message detection
    enabled: true
    # Similarity threshold (0.0-1.0). Higher values require more similarity
    threshold: 0.85
    # Time window in seconds to check for similar messages
    time-window: 30
    # Warning message sent to the player when similar spam is detected
    message: "&cPlease do not send similar messages repeatedly!"
    # Actions to execute when similar spam is detected
    actions:
      - block
      - notify-staff
  
  # Flood detection
  flood:
    # Enable/disable flood detection
    enabled: true
    # Maximum number of messages allowed within the time window
    max-messages: 5
    # Time window in seconds to check for message flooding
    time-window: 5
    # Warning message sent to the player when flood spam is detected
    message: "&cYou are sending messages too quickly! Please slow down."
    # Actions to execute when flood spam is detected
    actions:
      - block
      - notify-staff
      - "tell %player_name% Slow down!"  # Custom commands
```

### Anti-Spam Options

| Option | Type | Description |
|--------|------|-------------|
| `enabled` | boolean | Enable the anti-spam system |
| `console-notify` | boolean | Log spam notifications to console |
| `repetitive.enabled` | boolean | Detect identical message repetition |
| `repetitive.threshold` | number | Max identical messages allowed |
| `repetitive.time-window` | number | Time window for repetitive checks |
| `similar.enabled` | boolean | Detect similar message variations |
| `similar.threshold` | number | Similarity threshold (0.0-1.0) |
| `flood.enabled` | boolean | Detect rapid message flooding |
| `flood.max-messages` | number | Max messages per time window |
| `actions` | array | Actions: 'block', 'notify-staff', or custom commands |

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

## 🔧 Advanced Configuration

### Channel Management Commands

You can create and manage channels using in-game commands:
[Channels configuration](Channels)
[Death messages configuration](DeathMessages)
