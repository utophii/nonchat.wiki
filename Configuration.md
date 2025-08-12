# Configuration

This page provides detailed documentation for all configuration options available in nonchat. The main configuration file is located at `plugins/nonchat/config.yml`.

## 📁 Configuration Files

### Main Configuration
- **File:** `plugins/nonchat/config.yml`
- **Purpose:** Main plugin configuration
- **Auto-reload:** Yes (use `/nonchat reload`)

### Language Files
- **Files:** `plugins/nonchat/langs/messages_en.yml`, `messages_ru.yml`
- **Purpose:** Localization and message customization
- **Languages:** English (en), Russian (ru)

## ⚙️ Main Configuration Options

### Basic Settings

```yaml
# Plugin language (en, ru)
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
  # Enable all interactive placeholders
  enabled: true
  
  # Enable [item] placeholder specifically
  item-enabled: true
  
  # Enable [ping] placeholder specifically
  ping-enabled: true
```

## 📡 Chat Channels Configuration

### Channel Structure

```yaml
channels:
  channel_id:           # Unique channel identifier
    enabled: true       # Enable/disable channel
    display-name: "Channel Name"  # Display name
    format: "chat format"         # Message format
    radius: -1          # Chat radius (-1 = global)
    character: '!'      # Trigger character
    send-permission: "" # Permission to send messages
    receive-permission: "" # Permission to receive messages
    cooldown: 0         # Cooldown in seconds
    min-length: 0       # Minimum message length
    max-length: -1      # Maximum message length (-1 = unlimited)
```

### Channel Options Explained

| Option | Type | Description | Example |
|--------|------|-------------|---------|
| `enabled` | boolean | Whether the channel is active | `true` |
| `display-name` | string | Name shown to players | `"Global Chat"` |
| `format` | string | Chat message format | `"§7[%display%] %player%: {message}"` |
| `radius` | number/string | Chat range in blocks | `-1` (global), `100` (local), `"world"` |
| `character` | char | Channel trigger character | `'!'`, `'@'`, `''` (none) |
| `send-permission` | string | Permission to send messages | `"nonchat.chat.global"` |
| `receive-permission` | string | Permission to receive messages | `"nonchat.chat.global"` |
| `cooldown` | number | Seconds between messages | `5` |
| `min-length` | number | Minimum message length | `1` |
| `max-length` | number | Maximum message length | `256` |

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
  
  staff:
    enabled: true
    display-name: "Staff"
    format: "§7(§bSC§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
    radius: -1
    character: '*'
    send-permission: "nonchat.chat.staff"
    receive-permission: "nonchat.chat.staff"
    cooldown: 0
    min-length: 0
    max-length: -1
```

## 💬 Private Chat Configuration

```yaml
# Format for private messages
private-chat-format: "§f{sender} §7-> §f{target}§7: §7{message}"

# Format for spy mode messages
spy-format: "§f{sender} §7-> §f{target}§7: §7{message}"
```

### Available Placeholders
- `{sender}` - Sender's name
- `{target}` - Target's name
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
```

### Broadcast Placeholders
- `{message}` - The broadcast message content

## 💭 Chat Bubbles Configuration

```yaml
chat-bubbles:
  enabled: true    # Enable chat bubbles
  duration: 5      # Bubble duration in seconds
  height: 2.5      # Height above player in blocks
```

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
```

## ⚰️ Death Messages Configuration

```yaml
death:
  enabled: true
  format: "%luckperms_prefix% §f%player_name%§r %luckperms_suffix%§f died"
  show-coordinates: true
```

## 🚪 Join/Quit Messages Configuration

```yaml
join-messages:
  enabled: true
  format: "§8(§a+§8) %luckperms_prefix% §f%player_name%§r %luckperms_suffix%"

quit-messages:
  enabled: true
  format: "§8(§c-§8) %luckperms_prefix% §f%player_name%§r %luckperms_suffix%"
```

## 🛡️ Content Filtering Configuration

### Word Filter

```yaml
banned-words:
  - "spam"
  - "badword"
  - "anotherbadword"
  - "плохой"
```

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
  punish-command: "ban %player_name% advertising"  # Auto-punishment command
```

### Anti-Advertisement Options

| Option | Type | Description |
|--------|------|-------------|
| `enabled` | boolean | Enable anti-advertisement system |
| `sensitivity` | number | Detection sensitivity (0.0 = strict, 1.0 = lenient) |
| `whitelisted-urls` | array | List of allowed URLs/invite codes |
| `staff-notify` | boolean | Notify staff with `nonchat.ad.notify` permission |
| `punish-command` | string | Command to execute when ad is detected |

## 🎨 Color Codes and Formatting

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

#### Basic Channel Commands

**/channel set <channel>**
- **Description:** Set your active channel
- **Permission:** None (requires channel-specific send permission)
- **Usage:** `/channel set global`
- **Example:** Switches your chat to the global channel

**/channel list**
- **Description:** List all available channels
- **Permission:** None
- **Usage:** `/channel list`
- **Example:** Shows all channels you can access, marking your current channel

**/channel info <channel>**
- **Description:** Show detailed information about a channel
- **Permission:** None
- **Usage:** `/channel info global`
- **Example:** Displays channel ID, display name, enabled status, trigger character, and radius

#### Administrative Channel Commands

**/channel create <id> <display-name> [options]**
- **Description:** Create a new chat channel
- **Permission:** `nonchat.admin.channel.create`
- **Usage:** `/channel create <id> <display-name> [format:<format>] [char:<character>] [send:<permission>] [receive:<permission>] [radius:<distance>] [cooldown:<seconds>] [min:<length>] [max:<length>]`

**Options:**
- `format:<format>` - Chat message format (default: "§7({display})§r {prefix} §f{sender}§r {suffix}§7: §f{message}")
- `char:<character>` - Trigger character (e.g., `char:!` for !channel)
- `send:<permission>` - Permission required to send messages
- `receive:<permission>` - Permission required to receive messages
- `radius:<distance>` - Chat radius in blocks (-1 for global)
- `cooldown:<seconds>` - Message cooldown in seconds
- `min:<length>` - Minimum message length
- `max:<length>` - Maximum message length

**Examples:**
```bash
# Create a simple staff channel
/channel create staff "Staff Chat" char:* send:nonchat.chat.staff receive:nonchat.chat.staff

# Create a local trade channel with 50 block radius
/channel create trade "Trade Chat" radius:50 char:$

# Create a global help channel with cooldown
/channel create help "Help Chat" radius:-1 char:? cooldown:10
```

**/channel edit <id> [options]**
- **Description:** Edit an existing channel's properties
- **Permission:** `nonchat.admin.channel.edit`
- **Usage:** `/channel edit <id> [display:<name>] [format:<format>] [char:<character>] [send:<permission>] [receive:<permission>] [radius:<distance>] [enabled:<true/false>] [cooldown:<seconds>] [min:<length>] [max:<length>]`

**Options:**
- `display:<name>` - Change display name
- `format:<format>` - Change chat format
- `char:<character>` - Change trigger character (use `char:` to remove)
- `send:<permission>` - Change send permission
- `receive:<permission>` - Change receive permission
- `radius:<distance>` - Change chat radius
- `enabled:<true/false>` - Enable/disable channel
- `cooldown:<seconds>` - Change cooldown
- `min:<length>` - Change minimum message length
- `max:<length>` - Change maximum message length

**Examples:**
```bash
# Disable a channel
/channel create staff enabled:false

# Change channel display name and format
/channel create trade display:"Market Chat" format:"§6[Market] §f{player}: §e{message}"

# Remove trigger character from a channel
/channel create help char:
```

**/channel delete <id>**
- **Description:** Delete a channel
- **Permission:** `nonchat.admin.channel.delete`
- **Usage:** `/channel delete <id>`
- **Note:** Cannot delete channels that are set as the default channel

**Example:**
```bash
# Delete the old channel
/channel delete old-channel
```

**/channel default <id>**
- **Description:** Set the default channel for new players
- **Permission:** `nonchat.admin.channel.default`
- **Usage:** `/channel default <id>`
- **Note:** The channel must exist and be enabled

**Example:**
```bash
# Set local as the default channel
/channel default local
```

#### Channel ID Rules

When creating channels, the channel ID must follow these rules:
- Only contain lowercase letters (a-z)
- Only contain numbers (0-9)
- Only contain hyphens (-)
- Must be unique
- Examples: `global`, `local`, `staff-chat`, `trade-market`

#### Channel Management Tips

1. **Backup First:** Always make a backup of your config.yml before making major channel changes
2. **Test Channels:** Test new channels with a few players before making them public
3. **Permission Planning:** Plan your permission structure before creating multiple channels
4. **Channel Hierarchy:** Consider creating a channel hierarchy (e.g., local → global → staff)
5. **Trigger Characters:** Use intuitive trigger characters that don't conflict with other plugins

#### Common Channel Setups

**Basic Setup:**
```bash
# Create essential channels
/channel create global "Global Chat" radius:-1 char:!
/channel create local "Local Chat" radius:100
/channel create staff "Staff Chat" char:* send:nonchat.staff receive:nonchat.staff
```

**Roleplay Server:**
```bash
# Roleplay-focused channels
/channel create ooc "Out of Character" char:(( radius:-1
/channel create ic "In Character" radius:50
/channel create roll "Rolls" char:/roll radius:30
```

**Economy Server:**
```bash
# Economy-focused channels
/channel create trade "Trade Chat" char:$ radius:200
/channel create auction "Auction" char:@ radius:-1
/channel create market "Market" char:% radius:150
```
