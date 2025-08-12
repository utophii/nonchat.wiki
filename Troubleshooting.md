# Troubleshooting

This page provides comprehensive troubleshooting guidance for common issues with nonchat. If you're experiencing problems, start here to find solutions.

## 🔍 Quick Diagnosis

### Before You Begin
1. **Check console errors** - Most issues show error messages in the server console
2. **Verify plugin version** - Ensure you're using the latest version
3. **Check dependencies** - Confirm all required plugins are installed
4. **Test with default config** - Try resetting to default configuration

### Getting Help
If you can't resolve your issue:
- **Discord**: [Join our support server](https://discord.gg/NAWsxe3J3R)
- **GitHub Issues**: [Report bugs here](https://github.com/nonxedy/nonchat/issues)
- **FAQ**: Check the [Frequently Asked Questions](FAQ)

## 🚨 Plugin Won't Load

### Symptoms
- Plugin doesn't appear in `/plugins` list
- Console shows errors during startup
- Chat features don't work

### Common Causes & Solutions

#### Missing Dependencies
**Error:** `Plugin nonchat requires LuckPerms but it was not found`

**Solution:**
1. Install [LuckPerms](https://luckperms.net/)
2. Install [PlaceholderAPI](https://placeholderapi.com/)
3. Restart server

#### Wrong Minecraft Version
**Error:** `Plugin nonchat is designed for Minecraft 1.16+ but this server is running 1.15.2`

**Solution:**
1. Check your server version with `/version`
2. Upgrade to Minecraft 1.16-1.21.8
3. Or use a compatible nonchat version

#### Java Version Issues
**Error:** `UnsupportedClassVersionError` or similar Java errors

**Solution:**
1. Check Java version: `java -version`
2. Ensure you're using Java 21 or higher
3. Update Java if necessary

#### Corrupted Plugin File
**Error:** `Invalid plugin file` or `Could not load plugin`

**Solution:**
1. Re-download nonchat from [Modrinth](https://modrinth.com/plugin/nonchat)
2. Delete the old file and replace with fresh download
3. Restart server

## 💬 Chat Not Working

### Symptoms
- Chat messages don't appear
- Messages show in console but not to players
- Chat format is incorrect
- Players can't send messages

### Common Causes & Solutions

#### Missing {message} Placeholder
**Symptom:** Messages don't appear in chat

**Solution:**
Check your channel format in `config.yml`:
```yaml
channels:
  global:
    format: "§7(§6G§7)§r %luckperms_prefix% §f%player_name%§r %luckperms_suffix%§7: §f{message}"
    # Make sure {message} is included!
```

#### Permission Issues
**Symptom:** "You don't have permission" errors

**Solution:**
1. Check player permissions with `/lp user <player> info`
2. Ensure basic permissions are set:
   ```yaml
   groups:
     default:
       permissions:
         - nonchat.message
         - nonchat.reply
         - nonchat.help
         - nonchat.ignore
         - nonchat.me
         - nonchat.roll
         - nonchat.channel
   ```

#### Channel Not Enabled
**Symptom:** Messages not appearing in specific channels

**Solution:**
Check channel configuration:
```yaml
channels:
  global:
    enabled: true  # Must be true
    # ... other settings
```

#### Radius Restrictions
**Symptom:** Players can't see each other's messages

**Solution:**
Check channel radius settings:
```yaml
channels:
  local:
    radius: 100  # Players must be within 100 blocks
    # For global chat, use: radius: -1
```

## 📡 Channel Issues

### Symptoms
- `/channel list` shows no channels
- Can't switch channels
- Channel commands not working
- Permission denied errors

### Common Causes & Solutions

#### All Channels Disabled
**Symptom:** No channels appear in `/channel list`

**Solution:**
1. Check if channels are enabled in config:
   ```yaml
   channels:
     global:
       enabled: true
     local:
       enabled: true
   ```
2. Use `/nonchat reload` after making changes

#### Channel Permission Issues
**Symptom:** "You don't have permission" for channel commands

**Solution:**
1. Ensure players have basic channel permission:
   ```yaml
   groups:
     default:
       permissions:
         - nonchat.channel
   ```
2. Check channel-specific permissions:
   ```yaml
   channels:
     staff:
       send-permission: "nonchat.chat.staff"
       receive-permission: "nonchat.chat.staff"
   ```

#### Channel Creation Failed
**Symptom:** "Failed to create channel" error

**Solution:**
1. Check channel ID format (only lowercase letters, numbers, hyphens)
2. Ensure channel doesn't already exist
3. Verify you have admin permission: `nonchat.admin.channel.create`

## 💡 Interactive Placeholders Not Working

### Symptoms
- `[ping]` and `[item]` appear as plain text
- No hover text or interactive features
- Placeholders not being replaced

### Common Causes & Solutions

#### Feature Disabled
**Symptom:** Placeholders show as plain text

**Solution:**
Check configuration in `config.yml`:
```yaml
interactive-placeholders:
  enabled: true      # Master switch
  item-enabled: true # Enable [item]
  ping-enabled: true # Enable [ping]
```

#### Configuration Not Reloaded
**Symptom:** Changes not taking effect

**Solution:**
1. Save configuration changes
2. Run `/nonchat reload`
3. Test placeholders again

#### PlaceholderAPI Issues
**Symptom:** All placeholders not working

**Solution:**
1. Verify PlaceholderAPI is installed: `/plugins`
2. Check PlaceholderAPI status: `/papi info`
3. Test basic placeholder: `/papi parse %player_name%`

## 🔔 Private Messaging Issues

### Symptoms
- `/msg` command not working
- Can't reply to messages
- Spy mode not functioning
- Ignore system not working

### Common Causes & Solutions

#### Permission Issues
**Symptom:** "You don't have permission" for message commands

**Solution:**
Check permissions:
```yaml
groups:
  default:
    permissions:
      - nonchat.message  # Send messages
      - nonchat.reply    # Reply to messages
      - nonchat.ignore   # Ignore players
```

#### Player Not Found
**Symptom:** "Player is offline" error

**Solution:**
1. Check if player is online: `/list`
2. Verify exact username spelling
3. Player may be in vanish mode

#### Message Not Delivered
**Symptom:** Messages sent but not received

**Solution:**
1. Check if target is ignoring sender: `/ignore list`
2. Verify target has `nonchat.message` permission
3. Check if message delivery notifications are enabled:
   ```yaml
   message-delivery:
     notify-undelivered: true
   ```

## 🛡️ Content Filtering Issues

### Symptoms
- Words being blocked incorrectly
- Ads not being detected
- False positives in filtering
- Filter not working at all

### Common Causes & Solutions

#### Word Filter Too Strict
**Symptom:** Legitimate words being blocked

**Solution:**
Review and refine your blocked words list:
```yaml
banned-words:
  - "spam"           # Remove if too broad
  - "badword"        # Add more specific variants
  # Remove overly broad terms
```

#### Anti-Ad False Positives
**Symptom:** Normal messages being flagged as ads

**Solution:**
Adjust sensitivity and whitelist legitimate URLs:
```yaml
anti-ad:
  enabled: true
  sensitivity: 0.5        # Lower = less sensitive
  whitelisted-urls:
    - "discord.gg/NAWsxe3J3R"
    - "yourserver.com"
    - "legitimate-site.com"
```

#### Caps Filter Too Aggressive
**Symptom:** Normal messages blocked for "too many caps"

**Solution:**
Adjust caps filter settings:
```yaml
caps-filter:
  enabled: true
  max-caps-percentage: 80  # Increase threshold
  min-length: 6            # Only check longer messages
```

## 🔗 Discord Integration Issues

### Symptoms
- Messages not syncing between Discord and Minecraft
- Bot not responding
- Formatting issues in synced messages

### Common Causes & Solutions

#### DiscordSRV Not Configured
**Symptom:** No Discord integration at all

**Solution:**
1. Verify DiscordSRV is installed and enabled
2. Check DiscordSRV configuration:
   ```yaml
   # In DiscordSRV config.yml
   enabled: true
   BotToken: "your-bot-token"
   ```
3. Test DiscordSRV: `/discord debug`

#### Channel Linking Issues
**Symptom:** Messages not appearing in specific Discord channels

**Solution:**
1. Check channel linking in DiscordSRV config:
   ```yaml
   Channels:
     global: "minecraft-chat"
   ```
2. Verify bot has permissions in Discord channels
3. Check channel IDs match exactly

#### Format Mismatch
**Symptom:** Messages appear with wrong formatting

**Solution:**
Configure message formats in DiscordSRV:
```yaml
Discord:
  MINECRAFT_TO_DISCORD:
    enabled: true
    format: "**%username%**: %message%"
  
  DISCORD_TO_MINECRAFT:
    enabled: true
    format: "&9[Discord] &b%username%&f: %message%"
```

## 🎨 Formatting and Color Issues

### Symptoms
- Colors not showing in chat
- HEX colors not working
- Format codes appearing as plain text
- Inconsistent formatting

### Common Causes & Solutions

#### Wrong Color Format
**Symptom:** Color codes appearing as plain text

**Solution:**
Use correct color formats:
```yaml
# Minimessage colors
format: "<red>Red text</red>"

# HEX colors (recommended)
format: "&#FF0000Red text"

# Legacy colors
format: "§cRed text"

# Mixed formatting
format: "&#FF0000§lBold Red §r§aGreen"
```

#### Client Compatibility
**Symptom:** Some players see colors, others don't

**Solution:**
1. HEX colors (`&#FF0000`) work on Minecraft 1.16+
2. Minimessage colors (`<color:#FF0000>`) work on Minecraft 1.16+
3. Use legacy colors (`§c`) for older clients
4. Test with different Minecraft versions

#### Placeholder Conflicts
**Symptom:** Placeholders not being replaced

**Solution:**
1. Ensure PlaceholderAPI is installed
2. Check placeholder syntax: `%player_name%` not `{player_name}`
3. Test placeholders: `/papi parse %player_name%`

## ⚡ Performance Issues

### Symptoms
- Server lag when using chat
- High CPU usage
- Memory leaks
- Slow message processing

### Common Causes & Solutions

#### Too Many Chat Events
**Symptom:** Lag spikes when players chat

**Solution:**
1. Reduce chat logging in other plugins
2. Disable unused nonchat features:
   ```yaml
   chat-bubbles:
     enabled: false  # Disable if causing lag
   
   interactive-placeholders:
     enabled: false  # Disable if not needed
   ```
3. Optimize server performance

#### Large Configuration Files
**Symptom:** Slow plugin loading/reloading

**Solution:**
1. Clean up configuration files
2. Remove unused channels and settings
3. Split large configurations into smaller sections

#### Memory Leaks
**Symptom:** Memory usage increases over time

**Solution:**
1. Monitor server memory usage
2. Restart server periodically
3. Report memory leaks if found

## 🔧 Configuration Issues

### Symptoms
- Configuration not saving
- YAML syntax errors
- Settings not taking effect
- Plugin using default values

### Common Causes & Solutions

#### YAML Syntax Errors
**Symptom:** Plugin fails to load or reset to defaults

**Solution:**
1. Use a YAML validator to check syntax
2. Ensure proper indentation (spaces, not tabs)
3. Check for missing quotes, colons, and brackets
4. Example of correct format:
   ```yaml
   channels:
     global:
       enabled: true
       format: "§7%player_name%: §f{message}"
   ```