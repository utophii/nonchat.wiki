# Installation & Setup

This guide will help you install and configure nonchat on your Minecraft server.

## 📥 Requirements

### Server Requirements
- **Minecraft Version:** 1.16 - 26.1
- **Java Version:** 21
- **Server Software:** Bukkit, Spigot, Paper, Purpur

### Required Dependencies
- **[LuckPerms](https://luckperms.net/)** - For permission management and prefixes/suffixes
- **[PlaceholderAPI](https://placeholderapi.com/)** - For placeholder support

### Optional Dependencies
- **[DiscordSRV](https://discordsrv.com/)** - For Discord integration
- **[Vault](https://www.spigotmc.org/resources/vault.34315/)** - For economy integration

## 🚀 Installation Steps

### Step 1: Download the Plugin
1. Download the latest version (`1.6.0`) of nonchat from [Modrinth](https://modrinth.com/plugin/nonchat)
2. Make sure you have all required dependencies installed

### Step 2: Install Dependencies
Place the following plugins in your `plugins` folder:
- `LuckPerms.jar`
- `PlaceholderAPI.jar`
- `DiscordSRV.jar` (optional)
- `Vault.jar` (optional)
- `nonchat.jar`

### Step 3: Start the Server
1. Start or restart your Minecraft server
2. The plugin will automatically generate configuration files in `plugins/nonchat/`

### Step 4: Basic Configuration
Edit the main configuration file at `plugins/nonchat/config.yml`:

```yaml
# Basic configuration
language: en  # Supported: en, ru, es
debug: false  # Enable debug mode for troubleshooting
update-checker: true  # Check for updates
default-channel: "local"  # Default chat channel

# Enable interactive placeholders
interactive-placeholders:
  enabled: true
```

## ⚙️ Initial Setup

### 1. Configure Chat Channels
Edit the channels section in `config.yml` to customize your chat channels:

```yaml
channels:
  global:
    enabled: true
    display-name: "Global"
    format: "§7(§6G§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
    radius: -1  # -1 = global chat, "world" = same world only
    character: '!'
  
  local:
    enabled: true
    display-name: "Local"
    format: "§7(§6L§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
    radius: 100  # 100 block radius
    character: ''
```

### 2. Set Up Permissions
Add the following permissions to your groups in LuckPerms:

```yaml
# Default player permissions
group:
  default:
    permissions:
      - nonchat.message
      - nonchat.reply
      - nonchat.help
      - nonchat.version
      - nonchat.ignore
      - nonchat.me
      - nonchat.roll
      - nonchat.channel
      - nonchat.chatbubbles

# Staff permissions
group:
  staff:
    permissions:
      - nonchat.spy
      - nonchat.spy.all
      - nonchat.broadcast
      - nonchat.clear
      - nonchat.reload
      - nonchat.antiblockedwords
      - nonchat.color
      - nonchat.bypass.cooldown
      - nonchat.ad.bypass
      - nonchat.ad.notify
      - nonchat.spam.bypass
      - nonchat.spam.notify
      - nonchat.admin.channel.create
      - nonchat.admin.channel.edit
      - nonchat.admin.channel.delete
      - nonchat.admin.channel.default
      
      # Gives access to all permissions - nonchat.*
```

### 3. Configure Language Files
Edit the language files in `plugins/nonchat/langs/`:
- `messages_en.yml` - English messages
- `messages_ru.yml` - Russian messages
- `messages_es.yml` - Spanish messages

## 🔧 Advanced Setup

### DiscordSRV Integration
1. Install DiscordSRV
2. Configure DiscordSRV to work with your Discord server
3. nonchat will automatically integrate chat messages between Minecraft and Discord

### PlaceholderAPI Expansion
The plugin includes a PlaceholderAPI expansion with these placeholders:
- `%nonchat_spy_enabled%` - Shows if spy mode is enabled
- `%nonchat_bubble_enabled%` - Shows if chat bubbles are enabled
- `%nonchat_caps_filter_enabled%` - Shows if caps filter is enabled
- `%nonchat_ignored%` - Shows if player is ignoring someone

## 🧪 Testing the Installation

### Test Basic Chat
1. Join your server
2. Type a message in chat
3. Verify the format matches your configuration

### Test Commands
```bash
/nonchat help        # Show help
/channel list        # List available channels
/msg <player> hello  # Send private message
/me is testing       # Test roleplay command
```

### Test Interactive Placeholders
1. Hold an item and type: `Check out this [item]!`
2. Type: `My ping is [ping]`

### Test Mentions
1. Start typing `@` in chat and confirm online player names appear in autocomplete
2. Send a message with `@PlayerName`
3. Confirm the target receives the configured mention notification and sound

## 🚨 Troubleshooting

### Common Issues

**Plugin doesn't load:**
- Check if you have all required dependencies
- Verify your Minecraft version is supported
- Check server console for error messages

**Chat format not working:**
- Ensure LuckPerms is properly configured
- Check if PlaceholderAPI is installed
- Verify your format includes `{message}` placeholder

**Commands not working:**
- Check if you have the required permissions
- Verify command syntax in plugin.yml
- Check for conflicts with other plugins

**Discord integration not working:**
- Ensure DiscordSRV is properly configured
- Check if DiscordSRV is enabled
- Verify Discord bot permissions

### Getting Help
If you encounter issues:
1. Check the [Troubleshooting](Troubleshooting.md) page
2. Visit our [Discord Community](https://discord.gg/NAWsxe3J3R)
3. Create an issue on [GitHub](https://github.com/utophii/nonchat/issues)

---

## 📝 Next Steps

After completing the installation:
1. Read about [Core Features](Features)
2. Learn about [Configuration](Configuration) options
3. Explore [Chat Channels](Channels) setup
4. Check out [Interactive Placeholders](Placeholders)

<div align="center">
  <img src="https://raw.githubusercontent.com/utophii/nonchat/main/assets/nonchat-logo.png" alt="nonchat Logo" width="100"/>
  
  Ready to enhance your server's chat experience!
</div>
