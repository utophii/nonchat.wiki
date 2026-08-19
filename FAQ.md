# Custom Death Messages

This page provides comprehensive documentation for the custom death messages system in nonchat. This feature allows you to customize death messages based on the cause of death with multiple message variants and advanced tracking capabilities.

## 🎯 Overview

The death messages system replaces Minecraft's default death messages with customizable, themed messages that can include player information, killer details, coordinates, and more. The system supports multiple message variants per death cause and tracks indirect deaths (when a player causes another's death indirectly).

## 📁 Configuration File

The death messages configuration is located at `plugins/nonchat/deaths.yml` and contains several sections for comprehensive customization.

## ⚙️ Global Settings

### Basic Configuration
```yaml
settings:
  # Enable or disable custom death messages
  enabled: true
  
  # Use fallback message if no custom message is found for a cause
  use-fallback: true
  
  # Show death coordinates in chat when a player dies
  show-coordinates: false
  
  # Enable debug logging for the death message system
  debug: false
```

### Entity Name Customization
```yaml
entity-names:
  # Use the entity's custom name (name tag) if it has one
  use-entity-nametags: true
  
  # Priority order for entity names
  # Options: "nametag" or "custom-type"
  priority: "nametag"
  
  # Custom entity type names (overrides default translation)
  custom-type-names:
    ZOMBIE: "Undead"
    SKELETON: "Bone Warrior"
```

## 🔍 Indirect Death Tracking

The system can track when a player causes another player's death indirectly (e.g., knocking them off a cliff, into lava, etc.).

### Configuration
```yaml
indirect-deaths:
  # Enable or disable indirect death tracking
  enabled: true
  
  # Time window (in seconds) to attribute environmental deaths to a damager
  # Valid range: 5-60 seconds
  tracking-window: 10
  
  # Minimum damage required to trigger tracking (in hearts)
  # Valid range: 0.5-20.0 hearts
  minimum-damage: 1.0
  
  # Track specific damage types
  track-melee: true
  track-projectile: true
  track-explosion: true
  
  # Environmental death causes eligible for indirect attribution
  track-causes:
    - FALL
    - VOID
    - LAVA
    - DROWNING
    - FIRE
    - FIRE_TICK
    - SUFFOCATION
    - CONTACT
```

### How It Works

1. **Damage Tracking**: When a player takes damage from another player, the system tracks this interaction
2. **Time Window**: If the damaged player dies within the tracking window from an eligible cause, the death is attributed to the damager
3. **Message Selection**: The system uses special indirect death message variants based on the damage type

### Example Scenarios

- **Knocked into Lava**: Player A hits Player B, who falls into lava and dies → "Player B was blown into lava by Player A"
- **Pushed off Cliff**: Player A pushes Player B off a cliff → "Player B was knocked off a cliff by Player A"
- **Shot into Void**: Player A shoots Player B into the void → "Player B was shot into the void by Player A"

## 🎨 Available Placeholders

### PlaceholderAPI Placeholders
- `%player_name%` - The player's name
- `%luckperms_prefix%` - Player's LuckPerms prefix
- `%luckperms_suffix%` - Player's LuckPerms suffix
- Any other PlaceholderAPI placeholder

### Death-Specific Placeholders
- `{death_cause}` - The cause of death (e.g., FALL, FIRE)
- `{killer_name}` - Name of the killer (if applicable)
- `{killer_type}` - Type of killer (PLAYER, ZOMBIE, etc.)
- `{world}` - World where death occurred
- `{x}`, `{y}`, `{z}` - Death coordinates

### Configurable Placeholder Values
```yaml
placeholders:
  # Text to show when a value is unknown
  unknown: 'Unknown'
  
  # Text to show when there is no value (e.g., no killer)
  none: 'None'
  
  # Text to show for unknown entities
  unknown-entity: 'Something'
  
  # Text to show for unknown players
  unknown-player: 'Someone'
```

## 🎨 Color Codes

### Legacy Colors
Use `&` followed by color code:
- `&c` - Red
- `&a` - Green
- `&b` - Aqua
- `&e` - Yellow
- `&f` - White
- `&7` - Gray

### HEX Colors
Use `&#RRGGBB` format:
- `&#FF0000` - Red
- `&#00FF00` - Green
- `&#0000FF` - Blue
- `&#FFFF00` - Yellow

## 📋 Death Causes

The system supports all Minecraft death causes. Here are some examples:

### Environmental Deaths
- `FALL` - Fall damage
- `LAVA` - Lava damage
- `DROWNING` - Drowning
- `FIRE` - Fire damage
- `FIRE_TICK` - Burning over time
- `VOID` - Falling into the void
- `SUFFOCATION` - Suffocating in blocks
- `STARVATION` - Starvation
- `FREEZE` - Freezing in powder snow

### Combat Deaths
- `ENTITY_ATTACK` - Direct melee attack
- `ENTITY_SWEEP_ATTACK` - Sweep attack
- `PROJECTILE` - Projectile damage (arrows, etc.)
- `ENTITY_EXPLOSION` - Entity explosion (creeper, etc.)
- `BLOCK_EXPLOSION` - Block explosion (tnt, etc.)
- `SONIC_BOOM` - Warden sonic boom

### Special Deaths
- `POISON` - Poison damage
- `MAGIC` - Magic damage
- `WITHER` - Wither effect
- `LIGHTNING` - Lightning strike
- `SUICIDE` - /kill command
- `CUSTOM` - Plugin-defined deaths

## 📝 Message Configuration

### Basic Message Structure
```yaml
messages:
  FALL:
    enabled: true
    variants:
      - "%luckperms_prefix% &f%player_name%&r &7fell from a high place"
      - "&c☠ &f%player_name% &7hit the ground too hard"
      - "&c☠ &f%player_name% &7learned that gravity exists"
```

### Indirect Death Messages
```yaml
FALL:
  enabled: true
  variants:
    - "%luckperms_prefix% &f%player_name%&r &7fell from a high place"
  indirect-variants:
    melee:
      - "&c⚔ &f%player_name% &7was knocked off a cliff by {killer_name}"
      - "&c⚔ {killer_name} &7sent &f%player_name% &7flying to their death"
    projectile:
      - "&c🏹 &f%player_name% &7was shot off a cliff by {killer_name}"
      - "&c🏹 {killer_name}&7's arrow sent &f%player_name% &7falling to their death"
    explosion:
      - "&c💥 &f%player_name% &7was blown off a cliff by {killer_name}"
      - "&c💥 {killer_name}&7's explosion sent &f%player_name% &7flying"
    generic:
      - "&c☠ &f%player_name% &7fell to their death because of {killer_name}"
      - "&c☠ {killer_name} &7caused &f%player_name% &7to fall"
```

### Indirect Variant Types

1. **melee** - For melee attacks that cause indirect deaths
2. **projectile** - For projectile attacks that cause indirect deaths
3. **explosion** - For explosion damage that causes indirect deaths
4. **generic** - For any other damage type that causes indirect deaths

## 🔧 Advanced Configuration Examples

### Themed Death Messages
```yaml
messages:
  # Fantasy theme
  ENTITY_ATTACK:
    variants:
      - "%luckperms_prefix% &f%player_name%&r &7was slain by {killer_name} in combat"
      - "&c⚔ &f%player_name% &7fell to {killer_name}'s blade"
      - "&c⚔ &f%player_name% &7was defeated by {killer_name}"
  
  # Sci-fi theme
  PROJECTILE:
    variants:
      - "%luckperms_prefix% &f%player_name%&r &7was hit by {killer_name}'s projectile"
      - "&c🏹 &f%player_name% &7couldn't dodge {killer_name}'s shot"
      - "&c🏹 &f%player_name% &7was eliminated by {killer_name}"
```

### Server-Specific Messages
```yaml
messages:
  # PvP server messages
  ENTITY_ATTACK:
    variants:
      - "&c⚔ &f%player_name% &7was killed by &c{killer_name}"
      - "&c⚔ &f%player_name% &7fell to &c{killer_name}&7's sword"
      - "&c⚔ &f%player_name% &7was defeated by &c{killer_name}"
  
  # Survival server messages
  STARVATION:
    variants:
      - "&e🍖 &f%player_name% &7starved to death"
      - "&e🍖 &f%player_name% &7forgot to hunt for food"
      - "&e🍖 &f%player_name% &7died of hunger"
```

### Coordinate Tracking
```yaml
settings:
  show-coordinates: true

# This will append coordinates to death messages:
# "PlayerName fell from a high place at coordinates: x:123 y:64 z:456"
```

## 🎯 Best Practices

### Message Variety
- Create multiple variants for each death cause to avoid repetition
- Use different tones (serious, humorous, thematic) for variety
- Consider your server's theme when writing messages

### Performance Considerations
- Keep message variants reasonable in number (3-5 per cause is ideal)
- Use simple placeholders to minimize processing overhead
- Enable debug mode only when troubleshooting

### Testing
- Test death messages in different scenarios
- Verify indirect death tracking works correctly
- Check that all placeholders display properly

## 🐛 Troubleshooting

### Common Issues

#### Messages Not Appearing
1. Check that `settings.enabled: true`
2. Verify the death cause is configured
3. Ensure the message variants are enabled

#### Placeholders Not Working
1. Check PlaceholderAPI is installed and working
2. Verify LuckPerms is installed for prefix/suffix placeholders
3. Test placeholders with `/papi parse %player_name%`

#### Indirect Deaths Not Tracking
1. Check `indirect-deaths.enabled: true`
2. Verify the death cause is in `track-causes`
3. Ensure the damage type is enabled (melee, projectile, explosion)
4. Check that `tracking-window` and `minimum-damage` settings are appropriate

#### Configuration Errors
1. Use a YAML validator to check syntax
2. Ensure proper indentation (spaces, not tabs)
3. Check for missing quotes or colons

### Debug Mode
Enable debug mode to troubleshoot issues:
```yaml
settings:
  debug: true
```

This will log detailed information about death message processing to the console.

## 📚 Related Documentation

- [Configuration](Configuration) - Main configuration options
- [Features](Features) - Overview of all plugin features
- [Installation](Installation) - Setup instructions

---

<div align="center">
  <img src="https://raw.githubusercontent.com/utophii/nonchat/main/assets/nonchat-logo.png" alt="nonchat Logo" width="100"/>
  
  Customize your server's death messages!
</div>