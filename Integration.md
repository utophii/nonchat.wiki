# Plugin Integration

nonchat is designed to work seamlessly with other popular Minecraft plugins. This page covers all supported integrations and how to set them up.

## 🔗 Supported Integrations

### Required Dependencies

#### LuckPerms
**Purpose:** Permission management and rank prefixes/suffixes

**Features:**
- Rank-based prefixes and suffixes in chat formats
- Permission-based channel access
- Group-specific chat formatting
- Weight-based priority sorting

**Setup:**
1. Install [LuckPerms](https://luckperms.net/)
2. Configure ranks and groups in LuckPerms
3. Use LuckPerms placeholders in chat formats:
   ```yaml
   format: "%luckperms_prefix% %player_name% %luckperms_suffix%: {message}"
   ```

#### PlaceholderAPI
**Purpose:** Expand placeholder functionality

**Features:**
- Access to thousands of placeholders from other plugins
- Custom placeholder expansion for nonchat
- Enhanced chat formatting options
- Dynamic content in messages

**Setup:**
1. Install [PlaceholderAPI](https://placeholderapi.com/)
2. Install expansion packs as needed
3. Use placeholders in chat formats:
   ```yaml
   format: "[%vault_eco_balance%] %player_name%: {message}"
   ```

**nonchat Expansion Placeholders:**
- `%nonchat_spy_enabled%` - Shows if spy mode is enabled for the player
- `%nonchat_bubble_enabled%` - Shows if chat bubbles are enabled
- `%nonchat_caps_filter_enabled%` - Shows if the caps filter is enabled
- `%nonchat_current_channel%` - The player's current chat channel

### Optional Dependencies

#### DiscordSRV
**Purpose:** Discord-Minecraft chat synchronization

**Features:**
- Two-way chat synchronization
- Discord channel linking
- Format customization for Discord messages
- Avatar and username synchronization

**Setup:**
1. Install [DiscordSRV](https://discordsrv.com/)
2. Configure DiscordSRV with your bot token
3. Set up channel linking in DiscordSRV config
4. nonchat will automatically integrate

**Configuration:**
```yaml
# In DiscordSRV config.yml
BotToken: "token"
Channels: {"global": "id", "staff": "id"}
```

**Message Flow:**
- Minecraft → Discord: chat messages appear in Discord
- Discord → Minecraft: Discord messages appear in Minecraft chat
- Formats are automatically converted between platforms

**Channel Routing:**
nonchat resolves which channel a message belongs to before DiscordSRV processes it:
- Trigger characters (e.g. `!message`) are stripped before the message is forwarded
- The message is forwarded to the DiscordSRV channel whose name matches the nonchat channel ID
- Messages the player is not allowed to send (disabled channel, missing `send-permission`, empty message) are cancelled
- Name your DiscordSRV channels after your nonchat channel IDs (`global`, `local`, `staff`, ...) to link them

#### Vault
**Purpose:** Economy and permission framework

**Features:**
- Economy integration for chat formats
- Permission group integration
- Chat-based economy commands
- Balance display in chat

**Setup:**
1. Install [Vault](https://www.spigotmc.org/resources/vault.34315/)
2. Install an economy plugin (EssentialsX, CMI, etc.)
3. Use Vault placeholders in formats:
   ```yaml
   format: "[%vault_eco_balance%] %player_name%: {message}"
   ```

## ⚙️ Integration Configuration

### Chat Format Integration

#### Combined Format Example
```yaml
channels:
  global:
    format: "§7[§6%luckperms_prefix%§7] §f%player_name% §7[§a$%vault_eco_balance%§7]: §f{message}"
```

**Output:** `[[Admin] Steve [$1000]]: Hello everyone!`

#### Hover Text Integration
```yaml
hover-text:
  format:
    - "&#FFAFFB⭐ %player_name%"
    - "&#FFAFFB► Rank: &#FFFFFF%luckperms_prefix%"
    - "&#FFAFFB► Balance: &#FFFFFF$%vault_eco_balance%"
    - "&#FFAFFB► Playtime: &#FFFFFF%statistic_time_played%"
    - "&#FFAFFB► World: &#FFFFFF%player_world%"
```

### Permission Integration

#### LuckPerms Group Setup
```yaml
groups:
  default:
    permissions:
      - nonchat.message
      - nonchat.reply
      - nonchat.ignore
      - nonchat.me
      - nonchat.roll
      - nonchat.channel
      - nonchat.chatbubbles
    meta:
      prefix: "&7[&fPlayer&7]"
      suffix: ""
  
  vip:
    permissions:
      - nonchat.message
      - nonchat.reply
      - nonchat.ignore
      - nonchat.me
      - nonchat.roll
      - nonchat.channel
      - nonchat.chatbubbles
      - nonchat.color
      - nonchat.chat.vip
    meta:
      prefix: "&6[&eVIP&6]"
      suffix: " &6★"
  
  staff:
    permissions:
      - nonchat.*
      - nonchat.chat.staff
    meta:
      prefix: "&b[&3Staff&b]"
      suffix: " &b♦"
```

#### Channel-Specific Permissions
```yaml
groups:
  vip:
    permissions:
      - nonchat.chat.vip.send
      - nonchat.chat.vip.receive
  
  staff:
    permissions:
      - nonchat.chat.staff.send
      - nonchat.chat.staff.receive
      - nonchat.chat.staff.spy
```

## 💰 Economy Integration

### Vault Economy Setup

#### EssentialsX Integration
```yaml
# In EssentialsX config.yml
economy:
  enabled: true
  
# In nonchat config.yml
channels:
  trade:
    format: "§6[§eTrade§6] §f%player_name% §7[§a$%vault_eco_balance%§7]: §f{message}"
```

#### Economy Commands in Chat
Players can use economy commands directly in chat if configured:

```bash
# Example chat messages with economy
I have $%vault_eco_balance% for trading!
Selling diamonds for $100 each!
```

### Balance Display in Hover Text
```yaml
hover-text:
  format:
    - "&#FFAFFB⭐ %player_name%"
    - "&#FFAFFB► Rank: &#FFFFFF%luckperms_prefix%"
    - "&#FFAFFB► Balance: &#FFFFFF$%vault_eco_balance%"
    - "&#FFAFFB► Currency: &#FFFFFF%vault_eco_currency%"
```

## 📊 PlaceholderAPI Integration

### Expansion Management

#### Installing Expansions
```bash
/papi ecloud download Player
/papi ecloud download Server
/papi reload
```

#### Using Expansions in Chat Formats
```yaml
channels:
  global:
    format: "§7[%player_world%] %player_name% [%player_ping%ms]: {message}"
  
  roleplay:
    format: "§d*%player_displayname% §f%player_health%❤ §fsays: §d{message}"
```

### Popular PlaceholderAPI Expansions

#### Player Information
```yaml
format: "[%player_x% %player_y% %player_z%] %player_name%: {message}"
```

#### Server Information
```yaml
format: "[%server_online%/%server_max_players%] %player_name%: {message}"
```

#### Time and Weather
```yaml
format: "[%server_time% %server_weather%] %player_name%: {message}"
```

## 🔧 Troubleshooting Integration Issues

### Common Problems

#### LuckPerms Prefixes Not Showing
**Symptoms:** Chat formats show `%luckperms_prefix%` as plain text

**Solutions:**
1. Verify LuckPerms is running
2. Check player group assignments:
   ```bash
   /lp user <player> group show
   ```
3. Verify prefix metadata is set:
   ```bash
   /lp group <group> meta setprefix "[Prefix]"
   ```
4. Check for permission conflicts

#### Economy Placeholders Not Working
**Symptoms:** `%vault_eco_balance%` shows as plain text or errors

**Solutions:**
1. Verify Vault is installed
2. Check if economy plugin is enabled
3. Test Vault integration:
   ```bash
   /vault info
   ```
4. Verify player has economy account

### Debug Mode
Enable debug mode for troubleshooting:

```yaml
debug: true
```

This provides detailed logs about:
- Placeholder processing
- Integration status
- Permission checking
- Message formatting

## 📚 Related Documentation

- [Installation](Installation) - Setup instructions
- [Configuration](Configuration) - Configuration options
- [Features](Features) - Feature descriptions
- [Commands & Permissions](Commands) - Command reference

---

<div align="center">
  <img src="https://raw.githubusercontent.com/utophii/nonchat/main/assets/nonchat-logo.png" alt="nonchat Logo" width="100"/>
  
  Maximize nonchat's potential with plugin integrations!
</div>
