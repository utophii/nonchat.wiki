# Frequently Asked Questions (FAQ)

This page answers common questions about nonchat plugin usage, configuration, and troubleshooting.

## 🚀 General Questions

### What is nonchat?
nonchat is a comprehensive chat management plugin for Minecraft servers (versions 1.16-26.1). It offers features like custom chat formats, multiple channels, interactive placeholders, content filtering, and more.

### What server types are supported?
nonchat supports:
- **Bukkit**
- **Spigot**
- **Paper**
- **Purpur**
- **Folia** (testing compatibility, automatically detected)

### What are the requirements?
**Required:**
- Java 21 or higher
- LuckPerms (for permissions and prefixes)
- PlaceholderAPI (for placeholder support)

**Optional:**
- DiscordSRV (for Discord integration)
- Vault (for economy integration)

## ⚙️ Installation & Setup

### How do I install nonchat?
1. Download the latest version from [Modrinth](https://modrinth.com/plugin/nonchat)
2. Place the `.jar` file in your server's `plugins` folder
3. Install required dependencies (LuckPerms, PlaceholderAPI)
4. Start/restart your server
5. Configure the plugin in `plugins/nonchat/config.yml`

### The plugin won't load, what should I do?
Check these common issues:
1. **Missing dependencies** - Ensure LuckPerms and PlaceholderAPI are installed
2. **Wrong Minecraft version** - Verify your server version is supported (1.16-26.1)
3. **Java version** - Make sure you're using Java 21+
4. **Console errors** - Check server console for specific error messages

### How do I update nonchat?
1. Stop your server
2. Replace the old `nonchat.jar` with the new version
3. Start your server
4. Check console for any configuration migration messages

## 🎨 Chat Formatting

### How do I customize chat formats?
Edit the `format` option in your channel configuration:

```yaml
channels:
  global:
    format: "§7(§6G§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
```

**Important:** Always include `{message}` in your format, or messages won't appear!

### What placeholders can I use?
nonchat supports these placeholders:
- `{message}` - The message content (required)
- `%player_name%` - Player's username
- `%luckperms_prefix%` - LuckPerms prefix
- `%luckperms_suffix%` - LuckPerms suffix
- `%vault_eco_balance%` - Player's balance (Vault required)
- Any PlaceholderAPI placeholder

### How do I use colors in chat formats?
You can use:
- **HEX colors**: `&#FF0000` for red
- **Minimessage**: `<red></red>` for red
- **Legacy colors**: `§c` for red
- **Format codes**: `§l` for bold, `§o` for italic

Example: `§l§cBold Red Text §r§aNormal Green Text`

## 📡 Chat Channels

### How do I create a new channel?
Use the in-game command:
```bash
/channel create <id> <display-name> [options]
```

Example: `/channel create vip "VIP Chat" format:§6[VIP] %player_name%: {message}`

### How do channel permissions work?
Each channel has two permission types:
- `send-permission` - Required to send messages
- `receive-permission` - Required to see messages

Example: Players with `nonchat.vip` can send and receive VIP messages.

### What do the radius options mean?
- `-1` - Global (no distance limit)
- `100` - 100 block radius
- `"world"` - Same world only

### How do trigger characters work?
Trigger characters allow quick channel access:
- `!Hello` - Sends to channel with `character: '!'`
- `@Help` - Sends to channel with `character: '@'`
- No character = Default channel

## 💡 Interactive Placeholders

### How do I use [ping] and [item]?
Simply type them in chat:
- `My ping is [ping]` → Shows your connection latency
- `Check out this [item]!` → Shows your held item

### Why aren't interactive placeholders working?
Check these settings:
```yaml
interactive-placeholders:
  enabled: true
  custom-placeholders:
    item:
      enabled: true
    ping:
      enabled: true
```

Also ensure the feature is enabled in your config and reload with `/nonchat reload`.

### Is there autocomplete for mentions?
Yes. In `1.6.0`, nonchat adds chat autocomplete for `@mentions` and suggests visible online players while you type.

### Can I create custom interactive placeholders?
Yes! You can create custom interactive placeholders in your configuration:

```yaml
interactive-placeholders:
  custom-placeholders:
    location:
      enabled: true
      placeholder: "loc"
      format: "&#FFAFFB[📍]"
      hover-text:
        - "Current location: {world}, {x}, {y}, {z}"
      click-action:
        type: "command"
        value: "/tp {player} {x} {y} {z}"
```

### What variables can I use in custom placeholders?
Available variables include:
- `{player}` - Player's username
- `{world}` - Current world
- `{x}`, `{y}`, `{z}` - Coordinates
- `{item_name}` - Held item name
- `{ping}` - Ping value
- `{server_name}` - Server name
- `{online_players}` - Player count

## 🛡️ Content Filtering

### How do I add blocked words?
Edit the `banned-words` section in config.yml:
```yaml
banned-words:
  - "spam"
  - "badword"
  - "anotherbadword"
```

### How does the anti-advertisement system work?
The anti-ad system automatically detects:
- IP addresses
- Domain names
- Discord invite links
- Server advertisements

You can whitelist allowed URLs:
```yaml
anti-ad:
  whitelisted-urls:
    - "discord.gg/NAWsxe3J3R"
    - "yourserver.com"
```

### How do I adjust the caps filter?
```yaml
caps-filter:
  enabled: true
  max-caps-percentage: 70  # Max 70% capital letters
  min-length: 4            # Check messages 4+ characters
```

### How does the anti-spam system work?
nonchat includes an intelligent anti-spam system with three detection methods:

```yaml
anti-spam:
  enabled: true
  
  # Repetitive message detection
  repetitive:
    enabled: true
    threshold: 3    # Max identical messages
    time-window: 10 # Within 10 seconds
  
  # Similar message detection
  similar:
    enabled: true
    threshold: 0.85 # Similarity threshold
    time-window: 30 # Within 30 seconds
  
  # Flood detection
  flood:
    enabled: true
    max-messages: 5 # Max messages
    time-window: 5  # Within 5 seconds
```

### What actions can the anti-spam system take?
The anti-spam system can:
- `block` - Block the message from being sent
- `notify-staff` - Notify staff members
- Custom commands like `mute %player_name% 60`

## 🔔 Private Messaging

### How do I send private messages?
Use these commands:
- `/msg <player> <message>` - Send a message
- `/r <message>` - Reply to the last message
- `/ignore <player>` - Ignore/unignore a player

### How does spy mode work?
Staff with `nonchat.spy` permission can use `/spy` to toggle spy mode, which shows all private messages.

### Why can't I send private messages?
Check these:
- You have `nonchat.message` permission
- The target player is online
- You're not ignored by the target player
- The target isn't ignoring you

## 📢 Broadcasting

### How do I set up auto-broadcasts?
Configure in your config.yml:
```yaml
broadcast:
  random: true
  example:
    enabled: true
    message: "Welcome to our server!"
    interval: 300  # 5 minutes
    display-in-console: true
```

### Can I have multiple broadcast messages?
Yes, create multiple entries under the broadcast section:
```yaml
broadcast:
  welcome:
    enabled: true
    message: "Welcome new players!"
    interval: 600
  
  rules:
    enabled: true
    message: "Please read our rules at /rules"
    interval: 900
```

## 💭 Chat Bubbles

### How do I enable chat bubbles?
```yaml
chat-bubbles:
  enabled: true
  duration: 5      # Show for 5 seconds
  height: 2.5      # 2.5 blocks above player
  background-color: "#00000000"  # Supports #RRGGBB and #RRGGBBAA
```

Transparent bubble backgrounds are supported with ARGB colors. For transparent backgrounds, Only for 1.19.4+ and newer.

### Do chat bubbles require client mods?
No, chat bubbles work with vanilla Minecraft clients. However, ProtocolLib may be required for advanced features.

## 🎭 Roleplay Commands

### How do I use /me and /roll?
- `/me waves hello` → `*PlayerName waves hello`
- `/roll 20` → `*PlayerName rolled a 15` (random 1-20)

### Can I customize the roleplay formats?
Yes, in your config.yml:
```yaml
roleplay-commands:
  me:
    enabled: true
    format: "&7*%player_name%: {message}"
  roll:
    enabled: true
    format: "&7*%player_name% rolled a {number}"
```

## 🔗 Discord Integration

### How do I set up DiscordSRV integration?
1. Install DiscordSRV
2. Configure your Discord bot in DiscordSRV config
3. Set up channel linking
4. nonchat will automatically integrate

### Why aren't Discord messages showing in Minecraft?
Check:
- DiscordSRV is properly configured
- Bot has correct permissions in Discord
- Channel linking is set up correctly
- No errors in console

## 🔐 Permissions

### What are the basic permissions?
Key permissions include:
- `nonchat.message` - Send private messages
- `nonchat.reply` - Reply to messages
- `nonchat.broadcast` - Send broadcasts
- `nonchat.spy` - Use spy mode
- `nonchat.ignore` - Ignore players
- `nonchat.me` - Use /me command
- `nonchat.roll` - Use /roll command
- `nonchat.channel` - Use channel commands

### How do I set up staff permissions?
```yaml
groups:
  staff:
    permissions:
      - nonchat.*
      - nonchat.chat.staff
```

## 🐛 Troubleshooting

### Chat messages aren't showing
1. Check if the channel is enabled
2. Verify you have receive permissions
3. Ensure you're within the channel radius
4. Check for message length restrictions
5. Look for console errors

### Commands aren't working
1. Verify you have the required permissions
2. Check command syntax
3. Look for conflicts with other plugins
4. Check console for errors

### Placeholders aren't working
1. Ensure PlaceholderAPI is installed
2. Check placeholder syntax
3. Verify required expansions are installed
4. Test with `/papi parse <placeholder>`

### Performance issues
1. Check server resources
2. Reduce message logging
3. Disable unused features
4. Consider server optimization

### Configuration not reloading
1. Use `/nonchat reload` command
2. Check file permissions
3. Verify YAML syntax
4. Look for console errors

## 📚 Language & Localization

### How do I change the plugin language?
Edit the main config:
```yaml
language: en  # Supported: en, ru
```

### Can I add custom languages?
Currently, only English (`en`), Russian (`ru`), and Spanish (`es`) are supported. You can edit the existing language files in `plugins/nonchat/langs/`.

### How do I customize messages?
Edit the appropriate language file:
- `messages_en.yml` for English
- `messages_ru.yml` for Russian

## 🔧 Advanced Configuration

### How do I back up my configuration?
Copy these files:
- `plugins/nonchat/config.yml`
- `plugins/nonchat/langs/messages_en.yml`
- `plugins/nonchat/langs/messages_ru.yml`

### Can I use nonchat with other chat plugins?
It's not recommended as it may cause conflicts. Disable other chat management plugins before using nonchat.

### How do I migrate from another chat plugin?
1. Back up your old configuration
2. Install nonchat
3. Recreate channels and formats in nonchat
4. Test thoroughly before going live

## 📞 Getting Help

### Where can I get support?
- **Discord**: [Join our Discord server](https://discord.gg/NAWsxe3J3R)
- **GitHub Issues**: [Report bugs or request features](https://github.com/utophii/nonchat/issues)
- **Wiki**: Check other documentation pages

### How do I report a bug?
1. Check if it's already reported
2. Provide:
   - Plugin version
   - Server version
   - Error messages
   - Steps to reproduce
   - Configuration files (if relevant)

### How do I request a feature?
1. Check if it's already requested
2. Create a GitHub issue with:
   - Feature description
   - Use case
