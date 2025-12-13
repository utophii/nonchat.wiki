# Core Features

nonchat offers a comprehensive set of features to enhance your server's chat experience. This page covers all the major features and their capabilities.

## 🎨 Custom Chat Formats

### Overview
nonchat provides fully customizable chat formats with support for:
- HEX colors (`&#FF0000` or `§x§F§F§0§0§0§0`)
- [Minimessage colors](https://docs.advntr.dev/minimessage/format.html) (`<gradient:#FF0000>`)
- Legacy Minecraft color codes (`§c`)
- PlaceholderAPI placeholders
- Custom formatting per channel

### Format Structure
```yaml
format: "§7(§6G§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
```

**Required Components:**
- `{message}` - The actual message content (MUST be included)

**Available Placeholders:**
- `%player_name%` - Player's username
- `%luckperms_prefix%` - LuckPerms prefix
- `%luckperms_suffix%` - LuckPerms suffix
- `%vault_eco_balance%` - Player's balance (Vault required)
- Any PlaceholderAPI placeholder

## 💬 Private Messaging System

### Features
- One-on-one private conversations
- Message history with reply functionality
- Spy mode for staff monitoring
- Ignore system for blocking unwanted messages
- Cross-server messaging support
- Hover text on messages with click-to-reply
- Enhanced message formatting for sender and receiver

### Commands
```bash
/msg <player> <message>    # Send private message
/r <message>              # Reply to last message
/ignore <player>          # Ignore/unignore a player
/spy                      # Toggle spy mode (staff only)
```

### Configuration
```yaml
private-chat:
  sender:
    format: "§8[§fYou §8-> §f{receiver}§8] §f{message}"
    hover:
      enabled: true
      text:
        - "§7Sent to §f{receiver}"
        - "§8Click to reply"
  receiver:
    format: "§8[§f{sender} §f-> §fYou§8] §f{message}"
    hover:
      enabled: true
      text:
        - "§7From §f{sender}"
        - "§8Click to reply"
  
  click-actions:
    enabled: true
    reply-command: "/msg {sender} "
```

### Permissions
- `nonchat.message` - Send private messages
- `nonchat.reply` - Reply to messages
- `nonchat.ignore` - Ignore players
- `nonchat.spy` - Use spy mode

## 🔔 Player Pings & Mentions

### Overview
Players can mention each other in chat using `@username`. The mentioned player receives:
- Visual notification with highlight and custom colors
- Sound notification (configurable sound, volume, and pitch)
- Hover text showing who mentioned them
- Optional coloring of @mentions in the sender's message

### Configuration
```yaml
# Mention notifications are handled through language files
mentioned: "&#ffffffYou were mentioned in chat by &#84FFB8{player}!"

# Mention sounds and colors
mention-sounds:
  enabled: true
  sound: "entity.experience_orb.pickup"
  volume: 1.0
  pitch: 1.0

mention-colors:
  enabled: true
  color: "&#FFAFFB"
```

## 💭 Chat Bubbles

### Features
- Visual chat bubbles above players' heads
- Configurable duration and height
- Automatic positioning based on player location
- Support for formatted text and colors

### Configuration
```yaml
chat-bubbles:
  enabled: true
  duration: 5      # Duration in seconds
  height: 2.5      # Height above player in blocks
```

### Requirements
- ProtocolLib (for advanced features)
- Client-side mod support for enhanced visuals

## 📢 Auto Broadcasting

### Features
- Scheduled automatic announcements
- Random message selection
- Customizable broadcast format
- Per-message interval settings

### Configuration
```yaml
broadcast:
  format: "\n§#FFAFFBBroadcast: §f{message}\n"
  random: true
  
  example:
    enabled: true
    message: "This message will be sent every 60 seconds"
    interval: 60
```

### Commands
```bash
/broadcast <message>  # Send manual broadcast
/bc <message>         # Alias for broadcast
```

## 🛡️ Content Filtering

### Word Filter
Blocks inappropriate words and phrases:

```yaml
banned-words:
  - "spam"
  - "badword"
  - "anotherbadword"
```

### Caps Filter
Prevents excessive capitalization:

```yaml
caps-filter:
  enabled: true
  max-caps-percentage: 70  # Max % of capital letters
  min-length: 4            # Minimum message length to check
```

### Anti-Advertisement System
Advanced detection of server advertisements:

```yaml
anti-ad:
  enabled: true
  sensitivity: 0.7        # Detection sensitivity (0.0-1.0)
  whitelisted-urls:       # Allowed URLs
    - "discord.gg/NAWsxe3J3R"
  staff-notify: true      # Notify staff about ads
  punish-command: "ban %player_name% advertising"  # Auto-punishment
```

### Anti-Spam System
Intelligent spam detection with contextual analysis:

```yaml
anti-spam:
  enabled: true
  
  # Repetitive message detection
  repetitive:
    enabled: true
    threshold: 3          # Max identical messages
    time-window: 10       # Time window in seconds
    message: "&cPlease do not send the same message repeatedly!"
    actions:
      - block
      - notify-staff
  
  # Similar message detection
  similar:
    enabled: true
    threshold: 0.85       # Similarity threshold
    time-window: 30       # Time window in seconds
    message: "&cPlease do not send similar messages repeatedly!"
    actions:
      - block
      - notify-staff
  
  # Flood detection
  flood:
    enabled: true
    max-messages: 5       # Max messages per time window
    time-window: 5        # Time window in seconds
    message: "&cYou are sending messages too quickly! Please slow down."
    actions:
      - block
      - notify-staff
```

## ⚰️ Custom Death Messages

### Features
- Customizable death message formats
- Death coordinates display
- World-specific formatting
- Integration with PlaceholderAPI

### Configuration
```yaml
death:
  enabled: true
  format: "%luckperms_prefix% §f%player_name%§r %luckperms_suffix%§f died"
  show-coordinates: true  # Show death coordinates to player
```

### Coordinates Format
```
You died in Overworld at coordinates: x: 123 y: 64 z: -456
```

## 🎭 Roleplay Commands

### /me Command
Express character actions in first person:

```yaml
roleplay-commands:
  me:
    enabled: true
    format: "&7*%player_name%: {message}"
```

**Usage:** `/me waves hello` → `*PlayerName: waves hello`

### /roll Command
Roll dice for roleplay scenarios:

```yaml
roll:
  enabled: true
  format: "&7*%player_name% rolled a {number}"
```

**Usage:** `/roll 20` → `*PlayerName rolled a 15`

## 🔒 Staff Chat

### Features
- Private communication channel for staff members
- Separate from regular chat channels
- Configurable format and permissions
- Cross-staff communication

### Configuration
```yaml
channels:
  staff:
    enabled: true
    display-name: "Staff"
    format: "§7(§bSC§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
    radius: -1
    character: '*'
    send-permission: "nonchat.chat.staff"
    receive-permission: "nonchat.chat.staff"
```

**Usage:** `*This is a staff message`

## 💡 Interactive Placeholders

### Overview
Dynamic placeholders that show interactive content in chat messages:

#### [ping] Placeholder
Displays current connection latency with color coding:
- **Green** (< 100ms) - Excellent connection
- **Gold** (100-300ms) - Good connection
- **Red** (> 300ms) - Poor connection

**Example:** `My ping is [ping]` → `My ping is 45ms`

#### [item] Placeholder
Shows the currently held item with detailed information:
- Item name with rarity-based coloring
- Hover text with enchantments and properties
- Automatic detection of empty hands- [Developer API](API.md)

**Example:** `Check out this [item]!` → `Check out this Diamond Sword!`

### Configuration
```yaml
interactive-placeholders:
  enabled: true      # Enable all interactive placeholders
  item-enabled: true # Enable [item] specifically
  ping-enabled: true # Enable [ping] specifically
```

## 🔗 DiscordSRV Integration

### Features
- Seamless chat synchronization between Minecraft and Discord
- Configurable message formatting
- Support for Discord to Minecraft and Minecraft to Discord
- Channel linking functionality

### Setup
1. Install DiscordSRV
2. Configure DiscordSRV channels
3. nonchat automatically integrates chat messages

## 📊 Additional Features

### Join/Quit Messages
Customizable player join and quit messages:

```yaml
join-messages:
  enabled: true
  format: "§8(§a+§8) %luckperms_prefix% §f%player_name%§r %luckperms_suffix%"

quit-messages:
  enabled: true
  format: "§8(§c-§8) %luckperms_prefix% §f%player_name%§r %luckperms_suffix%"
```

### Hover Text
Interactive hover text when hovering over player names:

```yaml
hover-text:
  enabled: true
  format:
    - "&#FFAFFB⭐ %player_name%"
    - "&#FFAFFB► Rank: &#FFFFFF%luckperms_prefix%"
    - "&#FFAFFB► Balance: &#FFFFFF$%vault_eco_balance%"
    - "&#FFAFFB► Ping: &#FFFFFF%player_ping%ms"
    - "§8Click to send a private message"
```

### Message Delivery Notifications
Notify players when their messages aren't delivered:

```yaml
message-delivery:
  notify-undelivered: true
```

## 🎯 Feature Highlights

| Feature | Description | Status |
|---------|-------------|--------|
| **Multi-Channel System** | Support for multiple chat channels with different formats | ✅ |
| **Interactive Elements** | Dynamic placeholders and hover text | ✅ |
| **Content Moderation** | Advanced filtering and anti-advertisement | ✅ |
| **Roleplay Support** | /me and /roll commands for RP servers | ✅ |
| **Staff Tools** | Spy mode, staff chat, and moderation features | ✅ |
| **Discord Integration** | Seamless chat synchronization | ✅ |
| **Performance Optimized** | Built with efficiency in mind | ✅ |
| **Folia Support** | Full support for Folia servers | ✅ |

---

## 📚 Related Documentation

- [Configuration](Configuration) - Detailed configuration options
- [Commands & Permissions](Commands) - Complete command reference
- [Chat Channels](Channels) - Channel system documentation
- [Interactive Placeholders](Placeholders) - Placeholder system details

<div align="center">
  <img src="https://raw.githubusercontent.com/nonxedy/nonchat/main/assets/nonchat-logo.png" alt="nonchat Logo" width="100"/>
  
  Explore all features to enhance your server's chat experience!
</div>
