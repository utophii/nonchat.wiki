# Commands & Permissions

This page provides a comprehensive reference for all commands and permissions available in nonchat.

## 📋 Command Structure

### Main Plugin Command
```bash
/nonchat <subcommand> [arguments]
```

### Aliases
- `/nonchat` - Main command

## 🎯 Main Commands

### /nonchat - Plugin Management

#### Help Command
```bash
/nonchat help
```
- **Description:** Shows all available commands
- **Permission:** `nonchat.help`
- **Aliases:** None

#### Reload Command
```bash
/nonchat reload
```
- **Description:** Reloads plugin configuration, including `moderation.yml` (moderation strikes are kept)
- **Permission:** `nonchat.reload`
- **Aliases:** None

## 💬 Private Messaging Commands

### /message - Send Private Message
```bash
/message <player> <message>
/msg <player> <message>
/tell <player> <message>
/w <player> <message>
/m <player> <message>
/whisper <player> <message>
```
- **Description:** Send a private message to another player
- **Permission:** `nonchat.message`
- **Tab-completion:** Online players in the first argument, `@mention` suggestions in the message body
- **Notes:** With `private-chat.world-separation` enabled, only players in the same world group can be messaged
- **Usage Examples:**
  ```bash
  /msg Steve Hello there!
  /message Alex How are you doing?
  ```

### /reply - Reply to Message
```bash
/reply <message>
/r <message>
```
- **Description:** Reply to the last private message received or sent
- **Permission:** `nonchat.reply`
- **Tab-completion:** `@mention` suggestions while typing
- **Usage Examples:**
  ```bash
  /r I'm doing great, thanks!
  /reply See you later!
  ```

### /msgtoggle - Turn Private Messages Off/On
```bash
/msgtoggle [player]
/togglemsg [player]
/pmtoggle [player]
/togglepm [player]
```
- **Description:** Turn your own private messages off or on (toggle).
- **Permission:** `nonchat.msgtoggle` (yourself), `nonchat.msgtoggle.others` (other players)
- **Storage:** Saved by UUID in `plugins/nonchat/msgtoggle.yml` and survives restarts
- **Notes:**
  - Players with private messages off can neither receive nor send private messages, so nobody is left without a way to answer
  - `nonchat.msgtoggle.bypass` lets staff message players who turned private messages off
  - Toggling another player also notifies that player
  - Returns "This command is disabled" when `private-chat.enabled` is `false`
- **Usage Examples:**
  ```bash
  /msgtoggle         # Turn your private messages off/on
  /msgtoggle Steve   # Toggle Steve's private messages (staff)
  ```

## 📢 Broadcast Commands

### /broadcast - Server Announcement
```bash
/broadcast <message>
/bc <message>
```
- **Description:** Send a message to all players on the server
- **Permission:** `nonchat.broadcast`
- **Usage Examples:**
  ```bash
  /broadcast Server restart in 5 minutes!
  /bc Welcome to our new players!
  ```

## 🧹 Chat Management Commands

### /clear - Clear Chat
```bash
/clear
```
- **Description:** Clear the chat history for all players
- **Permission:** `nonchat.clear`
- **Usage Examples:**
  ```bash
  /clear
  ```

## 👥 Player Interaction Commands

### /ignore - Ignore Players
```bash
/ignore <player>
```
- **Description:** Ignore or unignore a player (toggle)
- **Permission:** `nonchat.ignore`
- **Storage:** Ignore lists are saved by UUID in `plugins/nonchat/ignore.yml` and survive restarts (since `1.6.3`)
- **Usage Examples:**
  ```bash
  /ignore Steve      # Start ignoring Steve
  /ignore Steve      # Stop ignoring Steve
  ```

### /spy - Spy Mode
```bash
/spy
```
- **Description:** Toggle spy mode to view private messages
- **Permission:** `nonchat.spy`
- **Notes:** With `private-chat.world-separation` enabled, spies only see conversations in their own world group unless they have `nonchat.spy.all`. The message is inserted into the spy format as plain text, so text that looks like a MiniMessage tag is no longer parsed there
- **Usage Examples:**
  ```bash
  /spy               # Toggle spy mode on/off
  ```

## 🎭 Roleplay Commands

### /me - Roleplay Action
```bash
/me <message>
```
- **Description:** Send a first-person roleplay message
- **Permission:** `nonchat.me`
- **Notes:** The message goes through [chat moderation](Moderation), is hidden from players who ignore the sender, and supports formatting only with `nonchat.color` (see [formatting permissions](Configuration#formatting-in-player-messages))
- **Usage Examples:**
  ```bash
  /me waves hello
  /me pulls out a sword
  ```

### /roll - Dice Roll
```bash
/roll <max number>
```
- **Description:** Roll a dice with specified maximum number
- **Permission:** `nonchat.roll`
- **Usage Examples:**
  ```bash
  /roll 20           # Roll a 20-sided die
  /roll 6            # Roll a 6-sided die
  ```

## 📡 Channel Commands

### /channel - Channel Management
```bash
/channel <subcommand> [arguments]
/ch <subcommand> [arguments]
```

#### Channel Help
```bash
/channel help
```
- **Description:** Show channel command help
- **Permission:** `nonchat.channel`

#### Channel List
```bash
/channel list
```
- **Description:** List all available channels
- **Permission:** `nonchat.channel`

#### Channel Set
```bash
/channel set <channel>
```
- **Description:** Set your active channel
- **Permission:** `nonchat.channel`
- **Usage Examples:**
  ```bash
  /channel set global
  /ch set local
  ```

#### Channel Info
```bash
/channel info <channel>
```
- **Description:** Show information about a specific channel
- **Permission:** `nonchat.channel`
- **Usage Examples:**
  ```bash
  /channel info global
  /ch info staff
  ```

### Channel Management Commands (Admin)

#### Channel Create
```bash
/channel create <id> <display-name> [options]
```
- **Description:** Create a new channel
- **Permission:** `nonchat.admin.channel.create`
- **Options:** `format:` `prefix:`/`char:` `send:` `receive:` `radius:` `worlds:` `cooldown:` `min:` `max:` (see [Chat Channels](Channels))
- **Usage Examples:**
  ```bash
  /channel create vip "VIP Chat" format:§6[VIP] %player_name%: {message} send:nonchat.vip
  /channel create trade "Trade Chat" radius:50 prefix:$
  /channel create survival "Survival" worlds:world,world_nether radius:200
  ```

#### Channel Edit
```bash
/channel edit <id> [options]
```
- **Description:** Edit an existing channel
- **Permission:** `nonchat.admin.channel.edit`
- **Options:** same as `create`, plus `display:` and `enabled:`
- **Usage Examples:**
  ```bash
  /channel edit global format:§b[Global] %player_name%: {message}
  /channel edit local radius:200
  /channel edit trade enabled:false
  ```

#### Channel Delete
```bash
/channel delete <id>
```
- **Description:** Delete a channel
- **Permission:** `nonchat.admin.channel.delete`
- **Usage Examples:**
  ```bash
  /channel delete old-channel
  ```

#### Channel Default
```bash
/channel default <id>
```
- **Description:** Set the default channel for new players
- **Permission:** `nonchat.admin.channel.default`
- **Usage Examples:**
  ```bash
  /channel default local
  ```

## 🔐 Permission System

### Permission Hierarchy

#### Wildcard Permission
```yaml
nonchat.*:
  description: Give access to all nonchat commands
  default: op
  children:
    - nonchat.message
    - nonchat.reply
    - nonchat.msgtoggle
    - nonchat.msgtoggle.others
    - nonchat.msgtoggle.bypass
    - nonchat.broadcast
    - nonchat.server
    - nonchat.reload
    - nonchat.help
    - nonchat.clear
    - nonchat.ignore
    - nonchat.sc
    - nonchat.spy
    - nonchat.spy.all
    - nonchat.antiblockedwords
    - nonchat.chatbubbles
    - nonchat.me
    - nonchat.roll
    - nonchat.channel
    - nonchat.bypass.cooldown
    - nonchat.admin.channel.create
    - nonchat.admin.channel.edit
    - nonchat.admin.channel.delete
    - nonchat.admin.channel.default
    - nonchat.color
    - nonchat.ad.bypass
    - nonchat.ad.notify
    - nonchat.wordblocker.notify
    - nonchat.caps.notify
```

### Basic Permissions

#### Chat Permissions
```yaml
nonchat.message:
  description: Allows /message command
  default: true

nonchat.reply:
  description: Allows /reply command
  default: true

nonchat.msgtoggle:
  description: Allows turning your own private messages off and on with /msgtoggle
  default: true

nonchat.msgtoggle.others:
  description: Allows /msgtoggle <player> for other players
  default: op

nonchat.msgtoggle.bypass:
  description: Send private messages to players who turned them off
  default: op

nonchat.broadcast:
  description: Allows /broadcast command
  default: op

nonchat.help:
  description: Allows /nonchat help command
  default: true

nonchat.clear:
  description: Allows /clear command
  default: op

nonchat.ignore:
  description: Allows /ignore command
  default: true

nonchat.spy:
  description: Allows /spy command
  default: op

nonchat.spy.all:
  description: Receive all messages from all channels regardless of settings
  default: op
```

#### Roleplay Permissions
```yaml
nonchat.me:
  description: Allows to use /me command
  default: true

nonchat.roll:
  description: Allows to use /roll command
  default: true
```

#### Channel Permissions
```yaml
nonchat.channel:
  description: Allows access to /channel commands
  default: true

nonchat.admin.channel.create:
  description: Allows creating new channels
  default: op

nonchat.admin.channel.edit:
  description: Allows editing existing channels
  default: op

nonchat.admin.channel.delete:
  description: Allows deleting channels
  default: op

nonchat.admin.channel.default:
  description: Allows setting the default channel
  default: op
```

### Special Permissions

#### Bypass Permissions
```yaml
nonchat.bypass.cooldown:
  description: Bypass chat channel cooldowns
  default: op

nonchat.antiblockedwords:
  description: Allows to send blocked words
  default: op

nonchat.ad.bypass:
  description: Bypass anti-advertisement filters
  default: op

nonchat.spam.bypass:
  description: Bypass anti-spam detection
  default: op
```

The chat pipeline also checks `nonchat.caps.bypass`. This node is not declared in the `plugin.yml` permission defaults or the `nonchat.*` children; grant it explicitly if needed.

The listed group examples below are conceptual permission assignments, not a LuckPerms configuration file to paste. Use your permission manager's commands/editor.

#### Feature Permissions
```yaml
nonchat.chatbubbles:
  description: Allows to use bubble chat
  default: true

nonchat.color:
  description: Allows using colors and text formatting in chat
  default: op

nonchat.format.click:
  description: Allows MiniMessage click events in chat, requires nonchat.color
  default: op

nonchat.format.hover:
  description: Allows MiniMessage hover events in chat, requires nonchat.color
  default: op

nonchat.format.insertion:
  description: Allows MiniMessage text insertion in chat, requires nonchat.color
  default: op
```

The `nonchat.format.*` nodes were added in `1.6.7`. Without them, `nonchat.color` allows only colors, gradients and text decorations, not `<click>`, `<hover>` or `<insert>`. They are not part of `nonchat.*`, but operators have them by default. See [Formatting in Player Messages](Configuration#formatting-in-player-messages).

#### Notification Permissions
```yaml
nonchat.wordblocker.notify:
  description: Receive banned-word detection notifications
  default: op

nonchat.ad.notify:
  description: Notify players about advertisements
  default: op

nonchat.spam.notify:
  description: Notify players about spam detection
  default: op

nonchat.caps.notify:
  description: Notify players about excessive capitalization
  default: op
```

Operators receive filter notifications even without these nodes. See [Chat Moderation](Moderation) for `notify-staff` and `console-notify`.

### Channel-Specific Permissions

#### Send/Receive Permissions
```yaml
# Example for staff channel
nonchat.chat.staff:
  description: Access to staff chat channel
  default: op

# Example for VIP channel
nonchat.chat.vip:
  description: Access to VIP chat channel
  default: false
```

## 🎯 Permission Examples

### Default Player Group
```yaml
groups:
  default:
    permissions:
      - nonchat.message
      - nonchat.reply
      - nonchat.msgtoggle
      - nonchat.help
      - nonchat.ignore
      - nonchat.me
      - nonchat.roll
      - nonchat.channel
      - nonchat.chatbubbles
```

### VIP Player Group
```yaml
groups:
  vip:
    permissions:
      - nonchat.message
      - nonchat.reply
      - nonchat.msgtoggle
      - nonchat.help
      - nonchat.ignore
      - nonchat.me
      - nonchat.roll
      - nonchat.channel
      - nonchat.chatbubbles
      - nonchat.color
      - nonchat.chat.vip
      - nonchat.bypass.cooldown
```

### Staff Group
```yaml
groups:
  staff:
    permissions:
      - nonchat.*
      - nonchat.chat.staff
```

### Admin Group
```yaml
groups:
  admin:
    permissions:
      - nonchat.*
      - nonchat.admin.channel.*
```

## ⚡ Command Usage Tips

### Channel Switching
- Use trigger characters to quickly send messages to specific channels
- Example: `!Hello world` sends to global channel (if configured with `!`)

### Private Messaging
- Use `/r` for quick replies
- Use `/ignore` to block unwanted messages
- Use `/msgtoggle` to stop all private messages for a while
- Staff can use `/spy` to monitor private conversations

### Roleplaying
- `/me` is perfect for roleplay servers
- `/roll` adds randomness to roleplay scenarios

### Channel Management
- Create channels for different purposes (help, trade, VIP, etc.)
- Set appropriate permissions for each channel
- Use radius-limited channels for local roleplay

---

## 📚 Related Documentation

- [Configuration](Configuration) - Configuration options
- [Chat Channels](Channels) - Channel system details
- [Features](Features) - Feature descriptions

<div align="center">
  <img src="https://raw.githubusercontent.com/utophii/nonchat/main/assets/nonchat-logo.png" alt="nonchat Logo" width="100"/>
  
  Master nonchat commands and permissions!
</div>
