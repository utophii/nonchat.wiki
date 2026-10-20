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
- **GitHub Issues**: [Report bugs here](https://github.com/utophii/nonchat/issues)
- **FAQ**: Check the [Frequently Asked Questions](FAQ)

## 🚨 Plugin Won't Load

### Symptoms
- Plugin doesn't appear in `/plugins` list
- Console shows errors during startup
- Chat features don't work

### Common Causes & Solutions

#### Missing Dependencies
**Symptom:** nonchat cannot load because PlaceholderAPI is missing or disabled.

**Solution:**
1. Install [PlaceholderAPI](https://placeholderapi.com/) and confirm it enables successfully.
2. Restart the server.
3. LuckPerms is optional since 1.6.5. If an older JAR requires it, install it or update nonchat after checking compatibility.

#### Wrong Minecraft Version
**Symptom:** the server version is outside the current adapter range, or startup reports missing Paper classes.

**Solution:**
1. Check your server version with `/version`
2. Use a compatible Paper server for Minecraft 1.21.6–26.3 and verify the downloaded release supports your game version
3. Or use a compatible nonchat version

#### Java Version Issues
**Error:** `UnsupportedClassVersionError` or similar Java errors

**Solution:**
1. Check Java version: `java -version`
2. Use Java 21 for Paper 1.21.x, or Java 25 for Paper 26.1+; see [Paper requirements](https://docs.papermc.io/paper/getting-started/#requirements)
3. Update Java if necessary

#### Corrupted Plugin File
**Error:** `Invalid plugin file` or `Could not load plugin`

**Solution:**
1. Re-download nonchat from [Modrinth](https://modrinth.com/plugin/nonchat)
2. Delete the old file and replace with fresh download
3. Restart server

## 🧩 API Integration Issues

- **Channel event never fires:** `NonchatChannelMessageEvent` is declared but not emitted by the chat pipeline. Use registered filters/processors.
- **Hooks appear disconnected:** do not shade/relocate `nonchat-api`; declare `depend: [nonchat]` and register after nonchat enables.
- **Duplicate processing:** retain hook instances, register only once, and unregister them on disable.
- **Java placeholder disappears after reload:** the placeholder registry is rebuilt from configuration; explicitly restore your own registration.
- **Custom PM moderation:** since 1.6.6 the built-in filters check player private messages. Use `NonchatPrivateMessageEvent` for your own checks. If you change the receiver with `setReceiver()`, ignore lists, world separation, and `/msgtoggle` are not checked again for the new receiver.

See [Developer API](API) for examples, event timing, and lifecycle rules.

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
          - nonchat.chatbubbles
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

#### Cross-World Messages Missing
**Symptom:** Players in other worlds never see the channel

**Solution:**
A numeric radius only works inside the sender's world. Use the multi-world form:
```yaml
channels:
  local:
    radius:
      world: 100        # per-world radius
      world_nether: 50
  survival:
    radius:             # shared chat, no distance limit
      - world
      - world_nether
```
Worlds that are not listed do not receive messages. World names are case-insensitive.

#### Unexpected Mention Pings
**Symptom:** Players are pinged without an `@`

**Solution:**
Disable name-only mentions:
```yaml
mentions:
  allow-without-at: false
```

#### Mention Notification Missing or Wrong
**Symptom:** The mentioned player hears the sound but sees nothing, or the console warns about `mentions.mention-message`

**Solution:**
1. Check that `mentions.enabled` is `true`
2. Since 1.6.6, the text is set in `mentions.mention-message` in `config.yml`, not in the `mentioned` language key
3. The value must start with `message:`, `actionbar:`, `title:` or `bossbar:`. An empty value or `none` shows nothing
4. Use `%player_name%` for the sender's name. `{player}` is not replaced in 1.6.6

```yaml
mentions:
  enabled: true
  mention-message: "actionbar:&#84FFB8%player_name% mentioned you!"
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
  enabled: true
  custom-placeholders:
    item:
      enabled: true
    ping:
      enabled: true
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
      - nonchat.msgtoggle # Turn private messages off/on
```

#### "This command is disabled"
**Symptom:** `/msg`, `/reply` and `/msgtoggle` all answer "This command is disabled"

**Solution:** Private messages are turned off for the whole server. Set `private-chat.enabled: true` and run `/nonchat reload`.

#### "has private messages disabled"
**Symptom:** "Player has private messages disabled" or "You have private messages disabled"

**Solution:**
1. The target turned private messages off with `/msgtoggle`. Only staff with `nonchat.msgtoggle.bypass` can message them
2. If the message is about you, you turned your own private messages off. Run `/msgtoggle` again to turn them back on
3. Staff can toggle another player with `/msgtoggle <player>` (`nonchat.msgtoggle.others`)
4. The setting is saved in `plugins/nonchat/msgtoggle.yml`

#### Clicking a Message Replies to the Wrong Player
**Solution:** Since 1.6.6 there are two settings: `private-chat.click-actions.receiver-reply-command` (`"/msg {sender} "`) and `sender-reply-command` (`"/msg {receiver} "`). The old `reply-command` is no longer used.

#### Player Not Found
**Symptom:** "Player is offline" / "player not found" error

**Solution:**
1. Check if player is online: `/list`
2. Verify exact username spelling
3. Player may be in vanish mode
4. Check `private-chat.world-separation` - players outside your world group are
   intentionally reported as not found:
   ```yaml
   private-chat:
     world-separation:
       enabled: false   # disable, or add both worlds to the same group
   ```

#### Message Not Delivered
**Symptom:** Messages sent but not received

**Solution:**
1. Check if the target is ignoring the sender (ignore data is stored in `plugins/nonchat/ignore.yml`)
2. Check if the message was blocked by a chat filter. Filters also check private messages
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
Match words only as whole words, add exceptions, and review the list:
```yaml
banned-words:
  enabled: true
  whole-words: true       # "ass" no longer matches "class"
  exceptions:             # Always allowed
    - "class"
  words:
    - "spam"              # Remove if too broad
    - "badword"
    - "anotherbadword"
    - "плохой"
  patterns:
    - '.*\btest\b.*'      # Using just as example so likely issue with patterns
    - '.*\d{4,}.*'        # Remove them

```

#### Anti-Ad False Positives
**Symptom:** Normal messages being flagged as ads

**Solution:**
Adjust sensitivity and whitelist legitimate URLs:
```yaml
anti-ad:
  enabled: true
  sensitivity: 0.4        # Below 0.5: no ad-phrase checks; below 0.25: only http(s) links
  whitelisted-urls:
    - "discord.gg/NAWsxe3J3R"  # Only this exact link
    - "yourserver.com"         # Also allows play.yourserver.com
    - "legitimate-site.com"
```

Version numbers such as `1.21.6` are no longer flagged as IP addresses.

#### Filters Check Private Messages
**Symptom:** After updating to 1.6.6, `/msg` and `/reply` are blocked by banned words, caps, anti-ad, or anti-spam

**Solution:** This is expected: since 1.6.6, player private messages go through the same filters as public chat. Give trusted players the bypass permissions (`nonchat.antiblockedwords`, `nonchat.caps.bypass`, `nonchat.ad.bypass`, `nonchat.spam.bypass`) or adjust the filter settings.

#### Filter Warns but Doesn't Block (or the other way)
**Symptom:** A violation is reported, but the message still appears

**Solution:** A filter blocks a message only if `block` is in its `actions`. Without it, the filter only warns and notifies:
```yaml
banned-words:
  actions:
    - block          # Remove for warn-only mode
    - notify-staff
```

#### Staff Don't Get Filter Notifications
**Solution:**
1. Add `notify-staff` to the filter's `actions`
2. Make sure `notify-message` is not empty
3. Give staff the notify permission: `nonchat.wordblocker.notify`, `nonchat.caps.notify`, `nonchat.ad.notify`, or `nonchat.spam.notify`
4. Console logging is controlled separately by `console-notify`

#### Caps Filter Too Aggressive
**Symptom:** Normal messages blocked for "too many caps"

**Solution:**
Adjust caps filter settings:
```yaml
caps-filter:
  enabled: true
  max-caps-percentage: 70  # Increase threshold
  min-length: 4            # Only check longer messages
```

#### Anti-Spam Too Strict
**Symptom:** Messages are deleted too often

**Solution:**
Adjust repetitive message detection
```yaml
anti-spam:
  repetitive:
    enabled: true
    threshold: 3           # Increase threshold
    time-window: 10        # Decrease check for repetitive messages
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

#### Settings Changed After an Update
**Symptom:** New options appeared in `config.yml`, or old filter options look different

**Solution:** When nonchat updates, it adds missing options and keeps your values. A copy of the old file is saved in `plugins/nonchat/backups/`. In 1.6.6, old `anti-ad.staff-notify` / `punish-command` settings are converted to `anti-ad.actions`. See [Configuration](Configuration). If you changed the `mentioned` language message or `private-chat.click-actions.reply-command`, move your text to `mentions.mention-message` / `receiver-reply-command` by hand.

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
