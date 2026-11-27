# Installation & Setup

This guide will help you install and configure nonchat on your Minecraft server.

## 📥 Requirements

### Server Requirements
- **Minecraft Version:** 1.21.6–26.3
- **Java Version:** Java 21 for Paper 1.21.x; Java 25 for Paper 26.1+. Follow the [Paper Java requirements](https://docs.papermc.io/paper/getting-started/#requirements).
- **Server Software:** Paper or a compatible Paper fork such as Purpur. The implementation uses Paper APIs; do not treat plain Bukkit/Spigot as supported.

### Required Dependencies
- **[PlaceholderAPI](https://placeholderapi.com/)** - For placeholder support

### Optional Dependencies
- **[LuckPerms](https://luckperms.net/)** - Rank prefixes/suffixes and permission administration; no longer a hard dependency
- **[DiscordSRV](https://discordsrv.com/)** - For Discord integration
- **[Vault](https://www.spigotmc.org/resources/vault.34315/)** - For economy integration
- **ChatColor** (by BusyBee) - Player-selected chat colors in channel messages; see [Plugin Integration](Integration)

## 🚀 Installation Steps

### Step 1: Download the Plugin
1. Download the latest version of nonchat from [Modrinth](https://modrinth.com/plugin/nonchat)
2. Make sure you have all required dependencies installed

### Step 2: Install Dependencies
Place the following plugins in your `plugins` folder:
- `LuckPerms.jar` (optional)
- `PlaceholderAPI.jar`
- `DiscordSRV.jar` (optional)
- `Vault.jar` (optional)
- `nonchat.jar`

### Step 3: Start the Server
1. Start or restart your Minecraft server
2. The plugin will automatically generate its files in `plugins/nonchat/`:
   - `config.yml` - main configuration
   - `moderation.yml` - chat filters and sanction tiers (since `1.6.7`, see [Chat Moderation](Moderation))
   - `deaths.yml` - custom death messages
   - `strikes.yml` - moderation strikes of players, kept across restarts
   - `ignore.yml` - persistent ignore lists (created on first use)
   - `msgtoggle.yml` - players who turned private messages off with `/msgtoggle` (created on first use)
   - `langs/messages_en.yml`, `messages_ru.yml`, `messages_es.yml` - language files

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
    switch-message: ""  # Optional message shown when switching to this channel
  
  local:
    enabled: true
    display-name: "Local"
    format: "§7(§6L§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
    radius: 100  # 100 block radius, or a per-world map (see Channels page)
    character: ''
    switch-message: ""
```

### 2. Set Up Permissions
nonchat checks Bukkit permission nodes. If you use LuckPerms, assign permissions with its commands, for example:

```text
/lp group default permission set nonchat.message true
/lp group default permission set nonchat.channel true
/lp group staff permission set nonchat.spy true
/lp group staff permission set nonchat.reload true
/lp group staff permission set nonchat.wordblocker.notify true
```

Replace `staff` with an existing group. See [Commands & Permissions](Commands) for the full reference. LuckPerms is optional; do not paste conceptual group/permission examples into nonchat's `config.yml`.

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
- `%nonchat_spy_enabled%` - Shows if spy mode is enabled for the player
- `%nonchat_msg_enabled%` - Shows if the player has private messages turned on
- `%nonchat_ignored%` - Shows if the player is ignoring anyone
- `%nonchat_bubble_enabled%` - Shows if chat bubbles are enabled
- `%nonchat_caps_filter_enabled%` - Shows if the caps filter (`caps.enabled` in `moderation.yml`) is enabled
- `%nonchat_current_channel%` - The player's current chat channel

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
/msgtoggle           # Turn your private messages off/on
/me is testing       # Test roleplay command
```

### Test Interactive Placeholders
1. Hold an item and type: `Check out this [item]!`
2. Type: `My ping is [ping]`

### Test Mentions
1. Start typing `@` in chat and confirm online player names appear in autocomplete
2. Do the same inside `/msg <player> @...` and `/reply @...`
3. Send a message with `@PlayerName`
4. Confirm an eligible target within the channel's range receives the configured mention notification (`mentions.mention-message`) and sound

### Optional: Restrict Private Messages by World
```yaml
private-chat:
  world-separation:
    enabled: true
    groups:
      main:
        - world
        - world_nether
        - world_the_end
```
Players can then only message people inside the same world group.

## 🚨 Troubleshooting

### Common Issues

**Plugin doesn't load:**
- Check if you have all required dependencies
- Verify your Minecraft version is supported
- Check server console for error messages

**Chat format not working:**
- If using LuckPerms placeholders, ensure LuckPerms is installed and configured; otherwise remove those placeholders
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
1. Check the [Troubleshooting](Troubleshooting) page
2. Visit our [Discord Community](https://discord.gg/NAWsxe3J3R)
3. Create an issue on [GitHub](https://github.com/utophii/nonchat/issues)

---

## 📝 Next Steps

After completing the installation:
1. Read about [Core Features](Features)
2. Learn about [Configuration](Configuration) options
3. Set up [Chat Moderation](Moderation) rules and sanctions
4. Explore [Chat Channels](Channels) setup
5. Check out [Interactive Placeholders](Placeholders)

<div align="center">
  <img src="https://raw.githubusercontent.com/utophii/nonchat/main/assets/nonchat-logo.png" alt="nonchat Logo" width="100"/>
  
  Ready to enhance your server's chat experience!
</div>
