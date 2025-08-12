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

**Available Placeholders:**
- `%luckperms_prefix%` - Player's prefix
- `%luckperms_suffix%` - Player's suffix
- `%luckperms_meta_<key>%` - Custom metadata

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
- `%nonchat_spy_enabled%` - Shows if spy mode is enabled
- `%nonchat_bubble_enabled%` - Shows if chat bubbles are enabled
- `%nonchat_caps_filter_enabled%` - Shows if caps filter is enabled
- `%nonchat_ignored%` - Shows if player is ignoring someone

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
Discord:
  gameChannel: "minecraft-chat"  # Channel for Minecraft messages
  consoleChannel: "server-console" # Channel for console output
```

**Message Flow:**
- Minecraft → Discord: Chat messages appear in Discord
- Discord → Minecraft: Discord messages appear in Minecraft chat
- Formats are automatically converted between platforms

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

**Available Placeholders:**
- `%vault_eco_balance%` - Player's balance
- `%vault_eco_currency%` - Currency name
- `%vault_group%` - Player's primary group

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
      - nonchat.bubblechat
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
      - nonchat.bubblechat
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

## 🌐 DiscordSRV Integration

### Advanced Configuration

#### Custom Message Formats
```yaml
# In DiscordSRV config.yml
Discord:
  chatChannel: "minecraft-chat"
  consoleChannel: "server-console"
  
  # Message formats
  MINECRAFT_TO_DISCORD:
    enabled: true
    format: "**%username%**: %message%"
  
  DISCORD_TO_MINECRAFT:
    enabled: true
    format: "&9[Discord] &b%username%&f: %message%"
```

#### Channel Linking
```yaml
# Link specific Discord channels to Minecraft channels
channels:
  global:
    discord-channel: "global-chat"
  
  staff:
    discord-channel: "staff-chat"
```

### Webhook Integration
DiscordSRV uses webhooks for better username and avatar display:

```yaml
Discord:
  useWebhooks: true
  webhookAvatarUrl: "https://crafatar.com/avatars/%uuid%"
  webhookUsername: "%username%"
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

## 🔧 Advanced Integration Scenarios

### Multi-Server Setup

#### BungeeCord/Velocity Integration
```yaml
# Each server has its own nonchat config
# Use PlaceholderAPI placeholders for network-wide info
format: "[%bungee_server_id%] %player_name%: {message}"
```

#### Cross-Server Chat
```yaml
channels:
  network:
    enabled: true
    format: "§4[§cNetwork§4] §f%player_name%§f: §f{message}"
    radius: -1
    discord-channel: "network-chat"
```

### Roleplay Server Integration

#### Character Systems
```yaml
# Integration with character plugins
format: "[%character_name%] %player_name%: {message}"
hover-text:
  format:
    - "%character_name% (%character_race% %character_class%)"
    - "Played by: %player_name%"
    - "Health: %character_health%"
    - "Level: %character_level%"
```

#### Economy Integration for RP
```yaml
channels:
  rp-trade:
    format: "§6[§eRP Trade§6] §f%character_name% §7[§a%character_money%§7]: §f{message}"
    character: '$'
```

### Minigame Server Integration

#### Game-Specific Channels
```yaml
channels:
  lobby:
    format: "§a[Lobby] %player_name%: {message}"
    radius: "world"
  
  game:
    format: "§c[Game] %player_name% [%game_score%]: {message}"
    radius: -1
  
  team:
    format: "§b[Team] %player_name%: {message}"
    radius: -1
    send-permission: "nonchat.team"
```

## 🚀 Performance Optimization

### Integration Best Practices

#### Placeholder Caching
```yaml
# Use static placeholders where possible
format: "[%static_prefix%] %player_name%: {message}"
```

#### Selective Integration
```yaml
# Only enable needed integrations
interactive-placeholders:
  enabled: true
  item-enabled: true
  ping-enabled: false  # Disable if not needed
```

#### Permission Optimization
```yaml
# Group permissions efficiently
groups:
  default:
    permissions:
      - nonchat.message
      - nonchat.reply
      # ... other basic permissions
```

## 🔧 Troubleshooting Integration Issues

### Common Problems

#### Placeholders Not Working
**Symptoms:** Placeholders appear as plain text or show errors

**Solutions:**
1. Verify PlaceholderAPI is installed and enabled
2. Check if required expansions are installed:
   ```bash
   /papi list
   ```
3. Test placeholders individually:
   ```bash
   /papi parse %player_name%
   ```
4. Check nonchat configuration for syntax errors

#### DiscordSRV Not Syncing
**Symptoms:** Messages not appearing between Discord and Minecraft

**Solutions:**
1. Verify DiscordSRV is properly configured
2. Check bot permissions in Discord
3. Ensure channel linking is correct
4. Test DiscordSRV commands:
   ```bash
   /discord debug
   ```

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
  <img src="https://raw.githubusercontent.com/nonxedy/nonchat/main/assets/nonchat-logo.png" alt="nonchat Logo" width="100"/>
  
  Maximize nonchat's potential with plugin integrations!
</div>
