# Core Features

For plugin developers, [Developer API](API) documents channel hooks, private-message events, and broadcast events.

nonchat offers a comprehensive set of features to enhance your server's chat experience. This page covers all the major features and their capabilities.

## 🎨 Custom Chat Formats

### Overview
nonchat provides fully customizable chat formats with support for:
- LuckPerms-style HEX (`&x&R&G&B&R&G&B`)
- HEX colors (`&#FF0000` or `§x§F§F§0§0§0§0`)
- [Minimessage colors](https://docs.advntr.dev/minimessage/format.html) (`<gradient:#FF0000>`)
- Legacy Minecraft color codes (`§c`)
- PlaceholderAPI placeholders
- Custom formatting per channel
- BusyBee ChatColor selections applied to message text (since `1.6.6`, see [Plugin Integration](Integration))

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

Chat filters (banned words, caps, ads, spam) also check private messages. For custom PM moderation, see [Developer API](API).

### Features
- One-on-one private conversations
- Last-conversation tracking for `/reply` (not a stored conversation history)
- Reply targets updated for both players, so `/reply` always follows the active conversation
- Spy mode for staff monitoring
- Persistent ignore system for blocking unwanted messages
- `/msgtoggle` to turn private messages off and on
- Optional sound when a private message arrives
- Can be turned off for the whole server with `private-chat.enabled: false`
- Optional world separation for private messages
- `@mention` autocomplete inside `/msg` and `/reply`
- Hover text on messages with click-to-reply
- Enhanced message formatting for sender and receiver

### Commands
```bash
/msg <player> <message>    # Send private message
/r <message>              # Reply to last message
/ignore <player>          # Ignore/unignore a player
/msgtoggle [player]       # Turn private messages off/on
/spy                      # Toggle spy mode (staff only)
```

### Configuration
```yaml
private-chat:
  enabled: true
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
    receiver-reply-command: "/msg {sender} "
    sender-reply-command: "/msg {receiver} "

  sound: ""          # e.g. "entity.experience_orb.pickup"; empty = no sound
  sound-volume: 1.0
  sound-pitch: 1.0

  # Restrict private messages to world groups
  world-separation:
    enabled: false
    groups:
      main:
        - world
        - world_nether
        - world_the_end
```

### World Separation
When enabled, players can only message people inside their own world group.
Tab-completion, `@mention` suggestions, and spy output follow the same rule
(`nonchat.spy.all` bypasses it for spies). Targets outside the group are reported
as "player not found" so their presence is not exposed.

### Turning Private Messages Off
`/msgtoggle` turns a player's private messages off or on. While they are off, the
player can neither receive nor start private messages. Staff can toggle other
players with `/msgtoggle <player>` and still message players who turned them off
with `nonchat.msgtoggle.bypass`. The setting is saved by UUID in
`plugins/nonchat/msgtoggle.yml` and survives restarts.

### Persistent Ignore Lists
Ignore lists are stored by UUID in `plugins/nonchat/ignore.yml` and survive server
restarts and player renames.

### Permissions
- `nonchat.message` - Send private messages
- `nonchat.reply` - Reply to messages
- `nonchat.msgtoggle` - Turn your own private messages off/on
- `nonchat.msgtoggle.others` - Toggle private messages for other players
- `nonchat.msgtoggle.bypass` - Message players who turned private messages off
- `nonchat.ignore` - Ignore players
- `nonchat.spy` - Use spy mode
- `nonchat.spy.all` - See all private messages regardless of world separation

## 🔔 Player Pings & Mentions

### Overview
Players can mention each other in chat using `@username`. The mentioned player receives:
- A notification as a chat message, action bar, title or boss bar (configurable, or turned off)
- Sound notification (configurable sound, volume, and pitch)
- Optional coloring of @mentions in the sender's message
- Autocomplete suggestions for visible online players while typing (chat, `/msg`, and `/reply`)

Only players within the channel's range who can receive the channel are notified.
The whole system can be turned off with `mentions.enabled: false`.

### Mentions Without `@`
Set `mentions.allow-without-at: true` to also trigger a mention when a player's
bare name is typed in chat:

```yaml
mentions:
  allow-without-at: false
```

### Configuration
```yaml
mentions:
  enabled: true
  allow-without-at: false
  # message:, actionbar:, title: or bossbar: - or "" to show nothing
  mention-message: "message:&#ffffffYou were mentioned in chat by &#84FFB8%player_name%!"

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

Examples of other notification types:

```yaml
mention-message: "actionbar:&#84FFB8%player_name% mentioned you!"
mention-message: "title:&#84FFB8You were mentioned!|subtitle:&#ffffffby %player_name%|stay:70"
mention-message: "bossbar:&#84FFB8%player_name% mentioned you|color:pink|duration:5"
```

All options are listed in [Configuration](Configuration).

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
  duration: 5           # Duration in seconds
  height: 2.5           # Height above player in blocks
  background-color: "#00000000"  # Supports #RRGGBB and #RRGGBBAA
```

Transparent backgrounds are available through the configured alpha channel on supported server versions.

### Requirements
- PlaceholderAPI (required plugin dependency)
- A supported Paper-compatible server; see [Installation](Installation)
- LuckPerms is optional and not a chat-bubble requirement

## 📢 Auto Broadcasting

### Features
- Scheduled automatic announcements
- Random message selection
- Customizable broadcast format
- Per-message interval settings
- PlaceholderAPI placeholders parsed per player
- Per-message console logging control

### Configuration
```yaml
broadcast:
  format: "\n§#FFAFFBBroadcast: §f{message}\n"
  random: true
  sound: ""          # Optional sound for every broadcast
  
  example:
    enabled: true
    message: "This message will be sent every 60 seconds"
    interval: 60
    display-in-console: true
```

### Commands
```bash
/broadcast <message>  # Send manual broadcast
/bc <message>         # Alias for broadcast
```

## 🛡️ Content Filtering

All filters check public chat and private messages (`/msg`, `/reply`). Every filter works the same way:

```yaml
<filter>:
  enabled: true
  message: "..."          # Warning for the player ("" = none, "@language" = language file)
  notify-message: "..."   # Text for staff/console ("" = none)
  console-notify: true    # Also log to console
  actions:
    - block               # Stop the message (remove for warn-only mode)
    - notify-staff        # Notify staff with the filter's notify permission
    - "mute %player_name% 10m"  # Any console command
```

The chat message itself is never put into commands, so players can't inject
commands through chat. See [Configuration](Configuration) for all options.

### Word Filter
Blocks inappropriate words and phrases:

```yaml
banned-words:
  enabled: true
  words:
    - "spam"
    - "badword"
  whole-words: false   # true: "ass" no longer matches "class"
  exceptions:          # Always allowed, even if they contain a banned word
    - "class"
  patterns:
    - '.*\btest\b.*'
```

### Caps Filter
Prevents excessive capitalization. Player mentions are not counted:

```yaml
caps-filter:
  enabled: true
  max-caps-percentage: 70  # Max % of capital letters
  min-length: 4            # Minimum message length to check
```

### Anti-Advertisement System
Detects links, server addresses and advertising phrases:

```yaml
anti-ad:
  enabled: true
  sensitivity: 0.7        # 0.0-0.24: links only, 0.25+: domains/IPs, 0.5+: ad phrases
  whitelisted-urls:
    - "example.com"            # The domain and all its subdomains
    - "discord.gg/NAWsxe3J3R"  # Only this exact link
  update-tld-list: true   # Keep the list of domain endings up to date
  actions:
    - block
    - notify-staff
    - "ban %player_name% advertising"
```

Version numbers like `1.21.6` are not mistaken for server addresses. The list of
domain endings (`.com`, `.net`, ...) is refreshed in the background, and the
built-in copy is used offline.

### Anti-Spam System
Three detectors, each with its own settings and actions:

```yaml
anti-spam:
  enabled: true
  
  # Exact duplicate messages
  repetitive:
    enabled: true
    threshold: 3          # Max identical messages
    time-window: 10       # Time window in seconds
    actions:
      - block
      - notify-staff
  
  # Similar messages, ignoring mentions and formatting
  similar:
    enabled: true
    threshold: 0.85       # Similarity threshold
    time-window: 30
    actions:
      - block
      - notify-staff
  
  # Too many messages in a short time
  flood:
    enabled: true
    max-messages: 5       # Max messages per time window
    time-window: 5
    actions:
      - block
      - notify-staff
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
    character: '!staff'
    send-permission: "nonchat.chat.staff"
    receive-permission: "nonchat.chat.staff"
    switch-message: ""
```

**Usage:** `!staff This is a staff message`

## 🌍 Multi-World Channels

### Features
- One channel can span several worlds
- Optional per-world radius
- Worlds can be declared through `radius` (list/map) or a separate `worlds` key
- World names are case-insensitive

```yaml
channels:
  local:
    radius:
      world: 100        # 100 blocks in the overworld
      world_nether: 50  # 50 blocks in the nether
      lobby: -1         # whole world in the lobby
```

See [Chat Channels](Channels) for all radius forms.

## 🔁 Channel Switch Messages

Show a custom message when a player switches to a channel:

```yaml
channels:
  staff:
    switch-message: "&#FFAFFBYou are now talking in staff chat!"
```

Leave it empty to disable. Supports colors and PlaceholderAPI.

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
- Automatic detection of empty hands

**Example:** `Check out this [item]!` → `Check out this Diamond Sword!`

### Configuration
```yaml
interactive-placeholders:
  enabled: true
  custom-placeholders:
    item:
      enabled: true
    ping:
      enabled: true
```

## 🔗 DiscordSRV Integration

### Features
- Seamless chat synchronization between Minecraft and Discord
- Configurable message formatting
- Support for Discord to Minecraft and Minecraft to Discord
- Channel linking functionality
- Discord messages appear in game only once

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
| **Multi-World Channels** | Per-world radii and shared cross-world channels | ✅ |
| **Interactive Elements** | Dynamic placeholders and hover text | ✅ |
| **Content Moderation** | Advanced filtering and anti-advertisement | ✅ |
| **Roleplay Support** | /me and /roll commands for RP servers | ✅ |
| **Staff Tools** | Spy mode, staff chat, and moderation features | ✅ |
| **Persistent Ignore Lists** | Ignore data stored by UUID in `ignore.yml` | ✅ |
| **Private Message Toggle** | `/msgtoggle`, saved in `msgtoggle.yml` | ✅ |
| **Custom Mention Notifications** | Chat, action bar, title or boss bar | ✅ |
| **ChatColor Support** | BusyBee ChatColor selections in channel messages | ✅ |
| **Discord Integration** | Seamless chat synchronization | ✅ |
| **Performance Optimized** | Built with efficiency in mind | ✅ |

---

## 📚 Related Documentation

- [Configuration](Configuration) - Detailed configuration options
- [Commands & Permissions](Commands) - Complete command reference
- [Chat Channels](Channels) - Channel system documentation
- [Interactive Placeholders](Placeholders) - Placeholder system details

<div align="center">
  <img src="https://raw.githubusercontent.com/utophii/nonchat/main/assets/nonchat-logo.png" alt="nonchat Logo" width="100"/>
  
  Explore all features to enhance your server's chat experience!
</div>
