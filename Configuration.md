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
chats:
  global: # The name of the chat.
    enabled: true # Enable/disable the chat.
    format: "§7(§6G§7)§r {prefix} §f{sender}§r {suffix}§7: §f{message}" # The chat format.
    radius: -1 # The radius of the chat(In blocks). -1 = global.
    char: '!' # The character that will be used to separate the message.
  local:
    enabled: true
    format: "§7(§6L§7)§r {prefix} §f{sender}§r {suffix}§7: §f{message}"
    radius: 100
    char: ''
  staff:
    enabled: true
    format: "§7(§bSC§7)§r {prefix} §f{sender}§r {suffix}§7: §f{message}"
    radius: -1
    char: '*'
    permission: "nonchat.chat.staff" # Permission to use and see this chat
```

### Death Messages

```yaml
death-format: "{prefix} §f{player}§r {suffix}§f died" # The death format.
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

### Discord Integration

```yaml
discord:
  enabled: true
  staff-channel-id: "YOUR_CHANNEL_ID"
  chat-channel-id: "YOUR_CHANNEL_ID"
  commands:
    enabled: true
    prefix: "!"
    allowed-roles:
      - "Admin"
      - "Moderator"
    command-log-channel: "YOUR_LOG_CHANNEL_ID"
    command-feedback: true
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
# Reload.
reloading: "&#FFAFFBReloading..."
reloaded: "&#84FFB8Plugin reloaded!"
reload-failed: "&#ff0000Failed to reload plugin!"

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

# Staff Chat.
invalid-usage-sc: "&#ffffffUse: &#FFAFFB/sc <message>"

# Spy.
spy-mode-enabled: "&#84FFB8Spy mode enabled"
spy-mode-disabled: "&#ff0000Spy mode disabled"
invalid-usage-spy: "&#ffffffUse: &#FFAFFB/spy"

# Me.
invalid-usage-me: "&#ffffffUse: &#FFAFFB/me <message>"

# Roll.
invalid-usage-roll: "&#ffffffUse: &#FFAFFB/roll <max number>"
invalid-number: "&#ff0000Please enter a valid positive number"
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

### Discord Integration Messages

```yaml
# Discord integration.
discord:
  command:
    success: "✅ Command executed successfully"
    failed: "❌ Command execution failed"
  log: # Embed log
    title: "Command Executed"
    executor: "Executor"
    command: "Command"
    status:
      success: "✅ Success"
      failed: "❌ Failed"
```

## Configuration Tips

- Use `&` for color codes or HEX colors like `&#FF5733`
- Use PlaceholderAPI placeholders in chat formats
- Set chat range to -1 for global chat or a positive number for local chat radius
- Add custom chat channels by adding new sections under `chats`
- The `char` parameter defines the prefix character used to send messages in that channel
- Use permission nodes to restrict access to specific chat channels
