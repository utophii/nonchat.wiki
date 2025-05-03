# Configuration

nonchat uses two main configuration files:

- `config.yml` - Main plugin settings
- `messages_en.yml` or `messages_ru.yml` - Customizable messages and text (based on selected language)

## Main Configuration (config.yml)

The main configuration file contains all settings for the plugin's functionality. Here's a breakdown of the key sections:

### Basic Settings

```yaml
debug: false # Enable debug mode. Restart the server.
language: en # Supported: en, ru
update-checker: true # Enable/disable the update checker.
```

### Chat Configuration

nonchat allows you to configure multiple chat channels with different formats and behaviors:

```yaml
channels:
  global: # The ID of the channel
    enabled: true # Enable/disable the channel
    display-name: "Global" # Display name for the channel
    format: "§7(§6G§7)§r {prefix} §f{sender}§r {suffix}§7: §f{message}" # The chat format
    radius: -1 # The radius of chat (in blocks). -1 = global
    character: '!' # The character that triggers this channel
    send-permission: "" # Permission to send messages in this channel (empty = everyone)
    receive-permission: "" # Permission to receive messages from this channel (empty = everyone)
    cooldown: 0 # Cooldown between messages in seconds (0 = no cooldown)
    min-length: 0 # Minimum message length (0 = no minimum)
    max-length: -1 # Maximum message length (-1 to disable limit)
  
  local:
    enabled: true
    display-name: "Local"
    format: "§7(§6L§7)§r {prefix} §f{sender}§r {suffix}§7: §f{message}"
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
    format: "§7(§bSC§7)§r {prefix} §f{sender}§r {suffix}§7: §f{message}"
    radius: -1
    character: '*'
    send-permission: "nonchat.chat.staff"
    receive-permission: "nonchat.chat.staff"
    cooldown: 0
    min-length: 0
    max-length: -1
```

### Death configuration

```yaml
death:
  enabled: true # Enable/disable custom death messages
  format: "{prefix} §f{player}§r {suffix}§f died" # The death format.
  show-coordinates: true # Show death coordinates to the player
```

### Private Messaging

```yaml
private-chat-format: "§f{sender} §7-> §f{target}§7: §7{message}" # The private chat format.
spy-format: "§f{sender} §7-> §f{target}§7: §7{message}" # The spy command format.
```

### Broadcast System

```yaml
broadcast:
  # Enable random auto broadcast messages.
  random: true

  # Example auto broadcast message.
  example:
    enabled: true # Will message shown?
    message: "This message will be sent every 60 seconds" # Message
    interval: 60 # Interval in seconds! Message will sent after X seconds.
```

### Chat Bubbles

```yaml
chat-bubbles:
  enabled: true # Enable chat bubbles
  duration: 5 # Duration of the bubble in seconds.
  height: 2.5 # Height of the bubble in blocks.
```

### Roleplay Commands

```yaml
roleplay-commands: # List of roleplay commands.
  me: # /me command.
    enabled: true # Enable/disable the command.
    format: "&7*{player}: {message}" # The format of the command.
  roll:
    enabled: true
    format: "&7*{player} rolled a {number}"
```

### Hover Text

```yaml
hover-text:
  enabled: true # Enable/disable the hover text.
  format:
    - "&#FFAFFB⭐ {player}" # Player name
    - "&#FFAFFB► Rank: &#FFFFFF{prefix}" # Prefix in luckperms
    - "&#FFAFFB► Balance: &#FFFFFF${balance}" # Balance in vault
    - "&#FFAFFB► Level: &#FFFFFF{level}" # Level in minecraft
    - "&#FFAFFB► Playtime: &#FFFFFF%statistic_time_played%" # Playtime in PlaceholderAPI
    - "&#FFAFFB► Location: &#FFFFFF%player_world%" # Location in PlaceholderAPI
    - "&#FFAFFB► Ping: &#FFFFFF%player_ping%ms" # Ping in PlaceholderAPI
```

### Word Filter

```yaml
banned-words: # List of banned words.
  - "spam"
  - "badword"
  - "anotherbadword"
  - "плохой"
```

### Caps Filter

```yaml
caps-filter:
  enabled: true # Enable/disable the caps filter.
  max-caps-percentage: 70 # Maximum percentage of capital letters allowed in a message.
  min-length: 4 # Minimum message length to check for caps.
```

## Messages Configuration (messages_en.yml or messages_ru.yml)

The messages file contains all text displayed by the plugin. You can choose between English (en) and Russian (ru) languages by setting the `language` option in config.yml.

### System Messages

```yaml
# System messages.
no-permission: "&#ff0000You do not have permission!"
player-only: "&#ff0000Only players can use this command!"
blocked-words: "&#ff0000You are not allowed to use this word!"
mentioned: "&#ffffffYou were mentioned in chat by &#84FFB8{player}!"
player-not-found: "&#ff0000Player not found."
command-disabled: "&#ff0000This command is disabled."
caps-filter: "&#ff0000Too many capital letters! Maximum allowed: {percentage}%"
```

### Command Messages

```yaml
# Server information
server-info: "&#FFAFFBServer Information:&#ffffff"
java-version: "&#FFAFFBJava Version:&#ffffff "
port: "&#FFAFFBPort:&#ffffff "
version: "&#FFAFFBVersion:&#ffffff "
os-name: "&#FFAFFBOS Name:&#ffffff "
os-version: "&#FFAFFBOS Version:&#ffffff "
cpu-cores: "&#FFAFFBCPU Cores:&#ffffff "
cpu-family: "&#FFAFFBCPU Family:&#ffffff "
number-of-plugins: "&#FFAFFBNumber of Plugins:&#ffffff "
number-of-worlds: "&#FFAFFBNumber of Worlds:&#ffffff "

# Reload.
reloading: "&#FFAFFBReloading..."
reloaded: "&#84FFB8Plugin reloaded!"
reload-failed: "&#ff0000Failed to reload plugin!"

# Nhelp
help: "&#FFAFFBnonchat | commands:"
nreload: "&#FFAFFB/nreload&#ffffff - reload plugin"
help-command: "&#FFAFFB/nhelp&#ffffff - commands list"
server-command: "&#FFAFFB/server&#ffffff - server information"
message-command: "&#FFAFFB/m <player> <message>&#ffffff - sent a message to a player"
broadcast-command: "&#FFAFFB/bc <message>&#ffffff - sent a message to all server"
ignore-command: "&#FFAFFB/ignore <player>&#ffffff - ignore a player"
spy-command: "&#FFAFFB/spy&#ffffff - enable/disable spy mode"
me-command: "&#FFAFFB/me <message>&#ffffff - sent a message from your character"
roll-command: "&#FFAFFB/roll <maximum number>&#ffffff - roll a dice"
channel-command: "&#FFAFFB/channel help&#ffffff - show channel commands"

# Clear Chat.
clear-chat: "&#FFAFFBChat clearing..."
chat-cleared: "&#84FFB8Chat cleared!"

# Broadcast.
broadcast: "&#FFAFFBBroadcast: &#ffffff{message}"

# Message.
invalid-usage-message: "&#ffffffUse: &#FFAFFB/m <player> <message>"

# Ignore.
ignored-player: "&#84FFB8You started ignored the player {player}."
unignored-player: "&#ff0000You no longer ignore the player {player}."
ignored-by-target: "&#FFAFFBThis player ignores you and you cant send him a message."
invalid-usage-ignore: "&#ffffffUse: &#FFAFFB/ignore <player>"
cannot-ignore-self: "&#ff0000You cant ignore yourself."

# Spy.
spy-mode-enabled: "&#84FFB8Spy mode enabled"
spy-mode-disabled: "&#ff0000Spy mode disabled"
invalid-usage-spy: "&#ffffffUse: &#FFAFFB/spy"

# Me.
invalid-usage-me: "&#ffffffUse: &#FFAFFB/me <message>"

# Roll.
invalid-usage-roll: "&#ffffffUse: &#FFAFFB/roll <max number>"
invalid-number: "&#ff0000Please enter a valid positive number"

# Channel Command
channel-help-header: "&#FFAFFBChannel Commands:"
channel-help-set: "&#FFAFFB/channel set <channel>&#ffffff - set your active channel"
channel-help-list: "&#FFAFFB/channel list&#ffffff - list available channels"
channel-help-info: "&#FFAFFB/channel info <channel>&#ffffff - show channel information"
channel-set-usage: "&#ffffffUse: &#FFAFFB/channel set <channel>"
channel-info-usage: "&#ffffffUse: &#FFAFFB/channel info <channel>"
channel-set: "&#84FFB8Active channel set to {channel}"
channel-set-failed: "&#ff0000Failed to set active channel to {channel}"
channel-not-found: "&#ff0000Channel {channel} not found"
channel-disabled: "&#ff0000Channel {channel} is disabled"
channel-list-header: "&#FFAFFBAvailable Channels:"
channel-list-entry: "&#FFAFFB{id}&#ffffff - {display} {current}"
channel-list-no-permission: "&#ff5555{id} - {display} (No Permission)"
channel-current: "&#84FFB8(Current)"
channel-info-header: "&#FFAFFBChannel: {channel}"
channel-info-id: "&#FFAFFBIdentifier:&#ffffff {id}"
channel-info-enabled: "&#FFAFFBEnabled:&#ffffff {enabled}"
channel-info-character: "&#FFAFFBTrigger Character:&#ffffff {character}"
channel-info-radius: "&#FFAFFBRadius:&#ffffff {radius}"
channel-info-yes: "&#84FFB8Yes"
channel-info-no: "&#ff0000No"
channel-info-global: "&#84FFB8Global"
channel-info-none: "&#ff5555None"
no-channels: "&#ff0000No channels available"
message-too-short: "&#ff0000Message is too short. Minimum length: {min}"
message-too-long: "&#ff0000Message is too long. Maximum length: {max}"
channel-cooldown: "&#ff0000You must wait {seconds} seconds before sending another message in {channel}"

# Channel management commands
channel-help-create: "&#FFAFFB/channel create <id> <display-name> [options]&#ffffff - create a new channel"
channel-help-edit: "&#FFAFFB/channel edit <id> [options]&#ffffff - edit a channel"
channel-help-delete: "&#FFAFFB/channel delete <id>&#ffffff - delete a channel"
channel-help-default: "&#FFAFFB/channel default <id>&#ffffff - set the default channel"

channel-create-usage: "&#ffffffUse: &#FFAFFB/channel create <id> <display-name> [options]"
channel-edit-usage: "&#ffffffUse: &#FFAFFB/channel edit <id> [options]"
channel-delete-usage: "&#ffffffUse: &#FFAFFB/channel delete <id>"
channel-default-usage: "&#ffffffUse: &#FFAFFB/channel default <id>"

channel-invalid-id: "&#ff0000Channel ID can only contain lowercase letters, numbers, and hyphens"
channel-already-exists: "&#ff0000Channel {channel} already exists"
channel-create-failed: "&#ff0000Failed to create channel {channel}"
channel-created: "&#84FFB8Channel {channel} created"
channel-updated: "&#84FFB8Channel {channel} updated"
channel-update-failed: "&#ff0000Failed to update channel {channel}"
channel-deleted: "&#84FFB8Channel {channel} deleted"
channel-delete-failed: "&#ff0000Failed to delete channel {channel}. Channel may be the default channel."
channel-default-set: "&#84FFB8Default channel set to {channel}"
channel-default-failed: "&#ff0000Failed to set default channel to {channel}"
```

### Placeholders

```yaml
# Placeholders.
placeholders:
  # Spy command placeholders.
  spy: # %nonchat_spy_enabled%
    enabled: "&#ffffffSpy Mode: &#84FFB8Enabled"
    disabled: "&#ffffffSpy Mode: &#ff0000Disabled"
  # Chat Bubbles placeholders.
  bubble: # %nonchat_bubble_enabled%
    enabled: "&#ffffffChat Bubbles: &#84FFB8Enabled"
    disabled: "&#ffffffChat Bubbles: &#ff0000Disabled"
  # Caps Filter placeholders.
  caps-filter: # %nonchat_caps_filter_enabled%
    enabled: "&#ffffffCaps Filter: &#84FFB8Enabled"
    disabled: "&#ffffffCaps Filter: &#ff0000Disabled"
  # Ignore command placeholders.
  ignored: # %nonchat_ignored%
    true: "&#84FFB8You are ignoring players"
    false: "&#ff0000You are not ignoring anyone"
```

## Configuration Tips

- Use `&`/`§` for color codes or HEX colors like `&#FF5733`/[MiniMessage](https://docs.advntr.dev/minimessage/format.html#color)
- Use PlaceholderAPI placeholders in chat formats
- Set chat range to -1 for global chat or a positive number for local chat radius
- Add custom chat channels by adding new sections under `channels`
- The `char` parameter defines the prefix character used to send messages in that channel
- Use permission nodes to restrict access to specific chat channels
