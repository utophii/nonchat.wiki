# Interactive Placeholders

Interactive placeholders are special dynamic elements that players can use in chat messages to display real-time information. These placeholders make chat more engaging and informative by automatically updating content.

## 🎯 What are Interactive Placeholders?

Interactive placeholders are special codes that players can type in chat messages that get replaced with dynamic content. Unlike regular placeholders, these are:
- **Player-initiated** - Players choose when to use them
- **Interactive** - Often include hover text and click actions
- **Real-time** - Show current data (ping, items, etc.)
- **User-friendly** - Simple syntax like `[ping]` or `[item]`

## 📋 PlaceholderAPI Support

nonchat also supports PlaceholderAPI placeholders for use in formats and messages:

### Available Placeholders
nonchat registers its own PlaceholderAPI expansion with the following placeholders:

- `%nonchat_current_channel%` - The player's current chat channel
- `%nonchat_spy_enabled%` - Whether spy mode is enabled for the player
- `%nonchat_msg_enabled%` - Whether the player has private messages turned on
- `%nonchat_ignored%` - Whether the player is ignoring anyone
- `%nonchat_bubble_enabled%` - Whether chat bubbles are enabled
- `%nonchat_caps_filter_enabled%` - Whether the caps filter is enabled (`caps.enabled` in `moderation.yml` since `1.6.7`)

Their output text is customizable in the language files under `placeholders.*`:

```yaml
placeholders:
  msg: # %nonchat_msg_enabled%
    enabled: "&#ffffffPrivate Messages: &#84FFB8Enabled"
    disabled: "&#ffffffPrivate Messages: &#ff0000Disabled"
  ignored: # %nonchat_ignored%
    true: "&#84FFB8You are ignoring players"
    false: "&#ff0000You are not ignoring anyone"
```

Placeholders from other plugins (for example `%player_ping%`) can be used as well.

## 📡 Available Interactive Placeholders

### Built-in Interactive Placeholders

#### [ping] - Connection Latency

Shows the player's current connection ping with color-coded status.

##### Usage
```bash
My ping is [ping]
```

##### Output Examples
- `My ping is 45ms` (Green - Excellent)
- `My ping is 150ms` (Gold - Good)
- `My ping is 350ms` (Red - Poor)

##### Color Coding
| Ping Range | Color | Status |
|------------|-------|--------|
| < 100ms | §a (Green) | Excellent |
| 100-300ms | §e (Gold) | Good |
| > 300ms | §c (Red) | Poor |

##### Features
- Real-time ping measurement
- Automatic color coding based on performance
- Hover text showing exact ping value
- No additional permissions required

##### Configuration
```yaml
interactive-placeholders:
  custom-placeholders:
    ping:
      enabled: true
      placeholder: "ping"
      format: "{ping}ms"
      hover-text:
        - "Current ping: {ping}ms"
        - "Connection quality: {ping_quality}"
```

#### [item] - Held Item Display

Shows information about the item the player is currently holding, with detailed hover text.

##### Usage
```bash
Check out this [item]!
I'm holding [item] in my hand
```

##### Output Examples
- `Check out this Diamond Sword!`
- `I'm holding Cooked Beef in my hand`
- `I'm holding Air in my hand` (when empty-handed)

##### Features
- **Item Name Display** - Shows the actual item name with appropriate coloring
- **Rarity-Based Coloring** - Items are colored based on their rarity/type
- **Detailed Hover Information** - Hover over the item name to see:
  - Item type and material
  - Enchantments and levels
  - Durability (for tools/armor)
  - Custom names and lore
  - Item count
- **Empty Hand Detection** - Shows "Air" when not holding anything
- **Automatic Updates** - Updates when switching items

##### Hover Text Example
```
§6Diamond Sword
§7Type: Material
§7Damage: 7
§7Enchantments:
§9  Sharpness V
§9  Unbreaking III
§7Durability: 1561/1561
```

##### Configuration
```yaml
interactive-placeholders:
  custom-placeholders:
    item:
      enabled: true
      placeholder: "item"
      format: "&f[{item_name}]"
      hover-text:
        - "&#FFAFFBItem ID: &f{item_id}"
        - "&#FFAFFBAmount: &f{item_amount}"
        - "&#FFAFFBLore: &f{item_lore}"
        - "&#FFAFFBEnchantments: &f{item_enchantments}"
        - "&#FFAFFBDurability: &f{item_durability}"
```

### Custom Interactive Placeholders

nonchat supports creating your own custom interactive placeholders with advanced features:

#### Creating Custom Placeholders

You can define custom placeholders in the configuration:

```yaml
interactive-placeholders:
  custom-placeholders:
    # Example: Location placeholder
    location:
      enabled: true
      placeholder: "loc"  # Activated by [loc] in chat
      display-name: "Player Location"
      description: "Shows the player's current location"
      permission: ""  # Empty for everyone, or specific permission
      format: "&#FFAFFB[📍]"
      hover-text:
        - "Current location: {world}, {x}, {y}, {z}"
        - "Click to teleport!"
      click-action:
        type: "command"
        value: "/tp {player} {x} {y} {z}"
    
    # Example: Server information
    server:
      enabled: true
      placeholder: "server"
      display-name: "Server Info"
      description: "Shows server information"
      permission: ""
      format: "&#FFAFFB[🏠]"
      hover-text:
        - "Server: {server_name}"
        - "Online: {online_players}/{max_players}"
        - "Version: {server_version}"
      click-action:
        type: "none"
```

#### Available Variables

Custom placeholders support these variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `{player}` | Player's username | `Steve` |
| `{world}` | Current world name | `world` |
| `{x}`, `{y}`, `{z}` | Player coordinates | `123`, `64`, `456` |
| `{server_name}` | Server name | `MyServer` |
| `{online_players}` | Current player count | `25` |
| `{max_players}` | Maximum players | `100` |
| `{item_name}` | Held item name | `Diamond Sword` |
| `{item_id}` | Item's internal ID | `diamond_sword` |
| `{item_amount}` | Item stack size | `1` |
| `{item_lore}` | Item lore | `Legendary sword` |
| `{item_enchantments}` | Item enchantments | `Sharpness V` |
| `{item_durability}` | Item durability | `1561/1561` |
| `{ping}` | Player ping | `45` |
| `{ping_quality}` | Ping quality | `Excellent` |

#### Click Actions

Custom placeholders can have click actions:

| Action Type | Description | Example |
|-------------|-------------|---------|
| `command` | Execute a command | `/tp {player} {x} {y} {z}` |
| `suggest_command` | Suggest command in chat | `/msg {player} ` |
| `open_url` | Open URL | `https://example.com` |
| `none` | No action | - |

#### Permission Control

You can restrict custom placeholders to specific permissions:

```yaml
inventory:
  enabled: true
  placeholder: "inv"
  permission: "nonchat.placeholders.inventory"
  # ... other settings
```

## ⚙️ Configuration

### Main Configuration
```yaml
interactive-placeholders:
  enabled: true
  custom-placeholders:
    item:
      enabled: true
    ping:
      enabled: true
```

### Permission Requirements
Access depends on each placeholder's `permission` setting. Null/empty means no permission is required; a configured node must be granted. A disabled, unknown, or unauthorized placeholder remains literal text.

### Java-backed placeholders

See [Developer API](API) for `InteractivePlaceholder`, core-manager registration, bare activation keys, and reload cleanup. The standalone API defines the interface but does not expose a placeholder registration facade.

## 🎮 Usage Examples

### Practical Examples

#### PvP Scenarios
```bash
[ping] and ready to fight!  # Shows ping status before PvP
Holding [item] for battle! # Shows weapon information
```

#### Trading
```bash
Selling [item] for cheap!
Looking to buy [item], DM me
```

#### Roleplay
```bash
My [item] glows in the moonlight
With [ping] this slow, I can barely move
```

#### General Chat
```bash
Sorry for the delay, my [ping] is terrible
Just crafted this awesome [item]!
```

### Advanced Usage

#### Multiple Placeholders
```bash
With [ping] and holding [item], I'm unstoppable!
```

#### Combined with Regular Text
```bash
Hey everyone! My [ping] is pretty good today. Check out my new [item]!
```

## 🔧 Technical Details

### How It Works

#### [ping] Placeholder
1. **Detection** - Plugin detects `[ping]` in chat messages
2. **Measurement** - Gets player's current ping from server
3. **Color Coding** - Applies color based on ping value
4. **Replacement** - Replaces `[ping]` with formatted ping text
5. **Hover Text** - Adds hover text showing exact ping value

#### [item] Placeholder
1. **Detection** - Plugin detects `[item]` in chat messages
2. **Item Analysis** - Examines the item in player's main hand
3. **Information Gathering** - Collects item data, enchantments, durability
4. **Formatting** - Creates formatted item name with appropriate coloring
5. **Hover Text** - Generates detailed hover information
6. **Replacement** - Replaces `[item]` with formatted item information

### Performance Considerations

#### Server Impact
- **Lightweight** - Minimal performance impact
- **On-demand** - Only processes when placeholders are used
- **Cached** - Some data is cached to reduce server load

#### Client Impact
- **Minimal** - Only sends formatted text to clients
- **No Mods Required** - Works with vanilla Minecraft clients
- **Hover Text** - Uses standard Minecraft hover text system

### Compatibility

#### Minecraft Versions
- **Supported by current source:** Minecraft 1.21.6–26.3; see [Installation](Installation) for release and Java requirements
- **Client Requirements:** Vanilla client (no mods needed)
- **Server Requirements:** Paper or a compatible fork (for example Purpur). Folia support is not declared.

#### Plugin Compatibility
- **PlaceholderAPI:** Works alongside regular placeholders
- **LuckPerms:** Compatible with prefix/suffix systems
- **Other Chat Plugins:** May conflict with other chat management plugins

## 🎨 Customization

### Colors and Formatting

#### [ping] Colors
The ping colors are hardcoded for consistency:
- Green: `§a` (excellent connection)
- Gold: `§e` (good connection)  
- Red: `§c` (poor connection)

#### [item] Colors
Item colors are based on item rarity and type:
- Common: `§f` (white)
- Uncommon: `§a` (green)
- Rare: `§b` (blue)
- Epic: `§d` (pink)
- Legendary: `§6` (gold)
- Air/Empty: `§7` (gray)

### Language Customization
You can customize messages in the language files:

```yaml
# In messages_en.yml or messages_ru.yml
placeholders:
  ping:
    # These are used internally by the plugin
    enabled: "&#ffffffPing: §a{value}ms"
    disabled: "&#ffffffPing: §c{value}ms"
```

## 🚀 Future Placeholders

### Planned Features
Based on the development roadmap, these interactive placeholders are planned:

#### [coords] - Player Coordinates
```bash
I'm at [coords] if anyone wants to meet up
```
- Shows player's current coordinates (X, Y, Z)
- Includes world name
- Color-coded by dimension

#### [health] - Player Health
```bash
I'm at [health] and need healing!
```
- Shows current health and hunger levels
- Color-coded by health percentage
- Includes absorption effects

#### [time] - Game Time
```bash
It's currently [time] in the game world
```
- Shows in-game time and weather
- Includes day/night cycle information
- Shows real-world time optionally

#### [world] - Current World
```bash
Currently exploring [world]
```
- Shows current world/dimension name
- Includes world type information
- Shows player count in world

### Community Suggestions
We're open to suggestions for new interactive placeholders! Suggest ideas on our [Discord](https://discord.gg/NAWsxe3J3R) or [GitHub Issues](https://github.com/utophii/nonchat/issues).

## 🔧 Troubleshooting

### Common Issues

#### Placeholder Not Working
**Problem:** `[ping]` or `[item]` appears as plain text in chat

**Solutions:**
1. Check if interactive placeholders are enabled in config:
   ```yaml
   interactive-placeholders:
     enabled: true
     custom-placeholders:
       item:
         enabled: true
       ping:
         enabled: true
   ```
2. Reload the plugin: `/nonchat reload`
3. Check console for errors

#### [item] Shows "Air" When Holding Item
**Problem:** Placeholder shows "Air" even when holding an item

**Solutions:**
1. Make sure you're holding the item in your main hand
2. Check if the item is valid (not corrupted)
3. Try switching to a different slot and back
4. Test with different items

#### [ping] Shows Incorrect Values
**Problem:** Ping values seem incorrect or don't update

**Solutions:**
1. Ping is measured server-side, may differ from client-side F3
2. Values update in real-time, give it a moment
3. Check if server is experiencing network issues
4. Test with `/ping` command if available

#### Performance Issues
**Problem:** Server lag when many players use placeholders

**Solutions:**
1. This is rare, but you can disable specific placeholders:
   ```yaml
   interactive-placeholders:
     enabled: true
     custom-placeholders:
       item:
         enabled: false
       ping:
         enabled: true
   ```
2. Consider limiting usage during peak times
3. Check overall server performance

### Debug Mode
Enable debug mode to troubleshoot placeholder issues:

```yaml
debug: true
```

This will show detailed information about placeholder processing in the console.

## 📚 Related Documentation

- [Features](Features) - Overview of all plugin features
- [Configuration](Configuration) - Configuration options
- [Installation](Installation) - Setup instructions

---

<div align="center">
  <img src="https://raw.githubusercontent.com/utophii/nonchat/main/assets/nonchat-logo.png" alt="nonchat Logo" width="100"/>
  
  Make your chat more interactive with dynamic placeholders!
</div>
