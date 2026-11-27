# Chat Channels

Developers: see [Developer API](API) for channel lookup, access checks, message filters/processors, and the channel-event limitation.

The channel system is one of the most powerful features of nonchat, allowing you to create multiple chat channels with different formats, permissions, and behaviors.

## 📡 Channel Overview

### What are Chat Channels?
Chat channels are separate communication streams that players can send and receive messages from. Each channel can have its own:
- Format and styling
- Permission requirements
- Chat radius (distance limitation)
- Trigger character for quick access
- Cooldown and message length limits

### Default Channels
nonchat comes with three pre-configured channels:
- **Global** (`global`) - Server-wide chat
- **Local** (`local`) - Local chat within 100 blocks
- **Staff** (`staff`) - Private staff communication

## 🔧 Channel Configuration

### Basic Channel Structure

```yaml
channels:
  channel_id:
    enabled: true                    # Enable/disable the channel
    display-name: "Channel Name"     # Display name shown to players
    format: "chat format"            # Message format
    radius: -1                       # Chat radius in blocks
    character: '!'                   # Trigger character
    send-permission: ""              # Permission to send messages
    receive-permission: ""           # Permission to receive messages
    cooldown: 0                      # Cooldown between messages
    min-length: 0                    # Minimum message length
    max-length: -1                   # Maximum message length
    switch-message: ""               # Message shown when switching to this channel
```

### Channel Options Explained

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `enabled` | boolean | Whether the channel is active | `true` |
| `display-name` | string | Name shown in channel listings | `"Channel"` |
| `format` | string | Chat message format (must include `{message}`) | `"%player%: {message}"` |
| `radius` | number/string/list/map | Chat range in blocks, world scope, or per-world radii | `-1` |
| `character` | char/string | Channel trigger string (supports multi-character up to 10 chars, no spaces) | `''` |
| `send-permission` | string | Permission required to send messages | `""` |
| `receive-permission` | string | Permission required to receive messages | `""` |
| `cooldown` | number | Seconds between messages | `0` |
| `min-length` | number | Minimum message length | `0` |
| `max-length` | number | Maximum message length | `-1` |
| `switch-message` | string | Message sent to the player when they switch to this channel (`""` = no message) | `""` |

### Radius Values

The `radius` option accepts several forms:

| Value | Meaning |
|-------|---------|
| `-1` | Global - everyone on the server receives the message |
| `100` (any positive number) | Distance in blocks, sender and receiver must share a world |
| `"world"` | World-only chat, everyone in the sender's world |
| `[world, world_nether]` | Multi-world chat - the listed worlds share one channel |
| `world1: 100` map form | Per-world radius (see below) |

You can also set the worlds through a separate `worlds` key instead of putting them in `radius`.

## 🌍 Channel Types

### Global Channels
```yaml
global:
  enabled: true
  display-name: "Global"
  format: "§7(§6G§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
  radius: -1          # -1 means global (no distance limit)
  character: '!'      # Trigger character
  send-permission: ""
  receive-permission: ""
```

**Characteristics:**
- No distance limitations
- All players can see messages by default
- Perfect for server announcements and general chat

### Local Channels
```yaml
local:
  enabled: true
  display-name: "Local"
  format: "§7(§6L§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
  radius: 100         # 100 block radius
  character: ''       # No trigger character (default channel)
  send-permission: ""
  receive-permission: ""
```

**Characteristics:**
- Limited to specific radius in blocks
- Players outside radius cannot see messages
- Great for roleplay and local interactions

### World-Limited Channels
```yaml
world:
  enabled: true
  display-name: "World"
  format: "§7(§2W§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
  radius: "world"     # Limited to current world
  character: '@'
  send-permission: ""
  receive-permission: ""
```

**Characteristics:**
- Limited to players in the same world
- Cross-dimensional but not cross-world
- Useful for multi-world servers

### Multi-World Channels

Since `1.6.4` a single channel can span several worlds, optionally with a different radius in each one.

#### Shared channel for a list of worlds
```yaml
survival:
  enabled: true
  display-name: "Survival"
  format: "§7(§2S§7)§r §f%player_name%§7: §f{message}"
  radius:
    - world
    - world_nether
    - world_the_end
  character: '#'
```
Players in any of the listed worlds share one chat, without a distance limit.

#### Per-world radius
```yaml
local:
  enabled: true
  display-name: "Local"
  format: "§7(§6L§7)§r §f%player_name%§7: §f{message}"
  radius:
    world: 100        # 100 blocks in the overworld
    world_nether: 50  # 50 blocks in the nether
    lobby: -1         # unlimited inside the lobby world
  character: ''
```

**How it works:**
- The radius of the **sender's** world is used
- Players in worlds that are not listed do not receive the message
- A world listed without a numeric value behaves as world-only chat (no distance limit)
- World names are case-insensitive

You can also declare the worlds separately and keep `radius` numeric:
```yaml
trade:
  worlds:
    - world
    - world_nether
  radius: 150
```

### Channel Switch Messages

Every channel can greet the player when they switch to it:

```yaml
staff:
  display-name: "Staff"
  switch-message: "&#FFAFFBYou are now talking in staff chat!"
```

- Shown on `/channel set <id>` and when the channel is entered through the plugin
- Supports HEX colors, legacy codes, MiniMessage, and PlaceholderAPI
- Leave it empty (`""`) to disable the message for that channel

### Permission-Based Channels
```yaml
  staff:
    enabled: true
    display-name: "Staff"
    format: "§7(§bSC§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
    radius: -1
    character: '!staff'  # Supports multi-character triggers (up to 10 characters)
    send-permission: "nonchat.chat.staff"
    receive-permission: "nonchat.chat.staff"
```

**Characteristics:**
- Requires specific permissions to access
- Perfect for staff communication
- Can be combined with other restrictions
- Trigger strings must be unique between channels

## 🎯 Channel Management

### In-Game Commands

#### List Available Channels
```bash
/channel list
/ch list
```
Shows all available channels that you can access:
```
§6Available Channels:
§fglobal - Global §8(Current)
§flocal - Local
§fstaff - Staff (No Permission)
```

#### Set Active Channel
```bash
/channel set <channel_id>
/ch set <channel_id>
```
Examples:
```bash
/channel set global    # Switch to global channel
/ch set local         # Switch to local channel
```

#### View Channel Information
```bash
/channel info <channel_id>
/ch info <channel_id>
```
Shows detailed information about a channel:
```
§6Channel: global
§fIdentifier: §fglobal
§fEnabled: §aYes
§fTrigger Character: §f!
§fRadius: §aGlobal
§fCooldown: §f0 seconds
```

### Admin Channel Management

#### Create New Channel
```bash
/channel create <id> <display-name> [options]
```
Options format: `key:value`

**Supported options:**

| Option | Description | Example |
|--------|-------------|---------|
| `format:` | Chat format (must contain `{message}`) | `format:§6[VIP] %player_name%: {message}` |
| `prefix:` / `char:` | Trigger string (max 10 chars, no spaces) | `prefix:$` |
| `send:` | Permission required to send | `send:nonchat.vip` |
| `receive:` | Permission required to receive | `receive:nonchat.vip` |
| `radius:` | `-1`, a number, `world`, or a comma-separated world list | `radius:150`, `radius:world`, `radius:world,world_nether` |
| `worlds:` / `world:` | Comma-separated worlds the channel is limited to | `worlds:world,lobby` |
| `cooldown:` | Seconds between messages | `cooldown:30` |
| `min:` | Minimum message length | `min:2` |
| `max:` | Maximum message length | `max:256` |
| `enabled:` | (edit only) Enable/disable the channel | `enabled:false` |
| `display:` | (edit only) Change the display name | `display:VIP Chat` |

**Examples:**
```bash
# Create a VIP channel
/channel create vip "VIP Chat" format:§6[VIP] %player_name%: {message} send:nonchat.vip

# Create a trade channel with radius limit
/channel create trade "Trade Chat" radius:150 prefix:$ cooldown:30

# Create a channel shared between two worlds
/channel create survival "Survival" worlds:world,world_nether radius:200
```

Notes:
- Channel IDs accept only lowercase letters, numbers, and hyphens.
- Trigger strings cannot contain spaces, must be unique, and are limited to 10 characters.
- Per-world radii (`radius:` as a map) and `switch-message` can only be set in `config.yml`.

#### Edit Existing Channel
```bash
/channel edit <id> [options]
```
**Examples:**
```bash
# Change global channel format
/channel edit global format:§b[Global] %player_name%: {message}

# Modify local channel radius
/channel edit local radius:200

# Change staff channel permissions
/channel edit staff send:nonchat.staff.admin receive:nonchat.staff

# Disable a channel without deleting it
/channel edit trade enabled:false
```

Since `1.6.7` changes made with `/channel edit` or `/nonchat reload` apply at once to players who are already in the channel, including its format, permissions, radius, cooldown and enabled state. Players whose channel was deleted or removed from `config.yml` are moved to the default channel.

#### Delete Channel
```bash
/channel delete <channel_id>
```
**Example:**
```bash
/channel delete old-channel
```

#### Set Default Channel
```bash
/channel default <channel_id>
```
**Example:**
```bash
/channel default local
```

## 🎨 Channel Formatting

### Format Placeholders
Each channel format supports various placeholders:

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{message}` | The message content (REQUIRED) | `Hello world!` |
| `%player_name%` | Player's username | `Steve` |
| `%luckperms_prefix%` | LuckPerms prefix | `[Admin] ` |
| `%luckperms_suffix%` | LuckPerms suffix | ` ♔` |
| `%vault_eco_balance%` | Player's balance | `$1000` |
| `%player_world%` | Current world name | `world` |
| `%player_ping%` | Player's ping | `45ms` |

### Format Examples

#### Simple Format
```yaml
format: "%player_name%: {message}"
```
Output: `Steve: Hello everyone!`

#### Advanced Format
```yaml
format: "§7(§6G§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
```
Output: `(G) [Admin] Steve ♔: Hello everyone!`

#### Roleplay Format
```yaml
format: "§d*%player_name% §fsays: §d{message}"
```
Output: `*Steve says: Hello everyone!`

#### VIP Format
```yaml
format: "§6[§fVIP§6] §e%player_name%§6: §f{message}"
```
Output: `[VIP] Steve: Hello everyone!`

## 🔐 Channel Permissions

### Send/Receive Permissions
You can set different permissions for sending and receiving messages:

```yaml
vip:
  send-permission: "nonchat.vip.send"
  receive-permission: "nonchat.vip.receive"
```

This allows for scenarios where:
- Players can read VIP chat but not speak (read-only)
- Different ranks have different access levels
- Staff can monitor channels without participating

### Permission Examples

#### VIP Channel
```yaml
vip:
  send-permission: "nonchat.vip"
  receive-permission: "nonchat.vip"
```

#### Staff Channel
```yaml
staff:
  send-permission: "nonchat.staff"
  receive-permission: "nonchat.staff"
```

#### Read-Only Announcements
```yaml
announcements:
  send-permission: "nonchat.admin"
  receive-permission: ""
```

## ⚡ Advanced Features

### Channel Cooldowns
Prevent spam by setting cooldowns:

```yaml
trade:
  cooldown: 30  # 30 seconds between messages
```

### Message Length Limits
Control message length:

```yaml
global:
  min-length: 1    # Minimum 1 character
  max-length: 256  # Maximum 256 characters
```

### Trigger Characters
Use trigger characters for quick channel access:

```yaml
help:
  character: '?'  # Messages starting with '?' go to help channel
```

Players can then type: `?How do I use this command?`

### Radius-Based Channels
Create realistic distance-based communication:

```yaml
whisper:
  radius: 10       # Only 10 blocks
  character: '.'   # .message for whispering
```

```yaml
shout:
  radius: 200      # 200 blocks
  character: '!'   # !message for shouting
```

## 🎯 Channel Use Cases

### Roleplay Server
```yaml
channels:
  local:
    radius: 50
    character: ''
    format: "§7%player_name%: {message}"
  
  whisper:
    radius: 10
    character: '.'
    format: "§8*%player_name% whispers: {message}"
  
  shout:
    radius: 200
    character: '!'
    format: "§c%player_name% shouts: {message}"
  
  ooc:
    radius: -1
    character: '(( ))'
    format: "§b[OOC] %player_name%: {message}"
```

### Survival Server
```yaml
channels:
  global:
    radius: -1
    character: '!'
    format: "§7[§fGlobal§7] %player_name%: {message}"
  
  trade:
    radius: -1
    character: '$'
    format: "§6[§eTrade§6] %player_name%: {message}"
  
  help:
    radius: -1
    character: '?'
    format: "§9[§bHelp§9] %player_name%: {message}"
```

### Network/Minigame Server
```yaml
channels:
  lobby:
    radius: "world"
    character: ''
    format: "§a[Lobby] %player_name%: {message}"
  
  game:
    radius: -1
    character: '@'
    format: "§c[Game] %player_name%: {message}"
  
  staff:
    radius: -1
    character: '*'
    send-permission: "nonchat.staff"
    format: "§b[Staff] %player_name%: {message}"
```

## 🔧 Troubleshooting

### Common Issues

**Channel not appearing in list:**
- Check if the channel is enabled (`enabled: true`)
- Verify you have the receive permission
- Use `/channel info <channel>` to check status

**Messages not sending to channel:**
- Check send permissions
- Verify the channel is enabled
- Check if you're within radius limits
- Look for cooldown restrictions

**Players in another world don't receive messages:**
- Numeric radii only work inside the sender's world
- Add the other worlds to `radius` (list or map form) or to the `worlds` key
- Use `radius: -1` for a truly server-wide channel

**Switch message not showing:**
- `switch-message` must be non-empty in `config.yml`
- It is only sent when the player actually changes channel

**Format not displaying correctly:**
- Ensure `{message}` is included in the format
- Check for syntax errors in color codes
- Verify PlaceholderAPI is working

**Trigger character not working:**
- Verify the character is set correctly
- Check for conflicts with other channels
- Ensure the channel is enabled
