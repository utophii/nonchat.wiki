# nonchat Wiki

Welcome to the official nonchat wiki - your comprehensive guide to the most elegant chat solution for Minecraft servers.

## Overview

nonchat is a feature-rich chat management plugin designed for Minecraft servers versions 1.20.4-1.21.4. It combines performance optimization with modern features to provide an enhanced chat experience.

## Why Choose nonchat?

- **Performance Focused**: Built with server performance in mind
- **Modern Architecture**: Supports latest Minecraft versions
- **Simple Configuration**: Easy-to-understand YAML configuration
- **Active Development**: Regular updates and new features
- **Extensive Features**: From chat formatting to auto-broadcasting

## Features

### 🎨 Chat Formatting
- Fully customizable chat format
- HEX color support
- LuckPerms integration for prefixes/suffixes
- Vault support

### 💬 Private Messaging System
- Customizable private message format
- Message spy functionality
- Ignore system

### 🔔 Additional Features
- Chat bubbles above players' heads
- Auto-broadcasting system
- Word filter protection
- Staff chat channel
- Custom death messages

## Installation

1. Download nonchat from [Modrinth](https://modrinth.com/plugin/nonchat)
2. Place the .jar file in your server's `plugins` folder
3. Restart your server
4. Configure the plugin in `plugins/nonchat/config.yml`

## Configuration Guide

### Basic Configuration
```yaml
debug: false
chat-format: "{prefix} §f{sender}§r {suffix}§7: §f{message}"
death-format: "{prefix} §f{player}§r {suffix}§f died"
```
## Commands
### Command | Permission | Description

* /broadcast | nonchat.broadcast | Send server announcements
* /msg | nonchat.msg | Send private messages
* /clear | nonchat.clear | Clear chat history
* /ignore | nonchat.ignore | Ignore players
* /spy | nonchat.spy | Toggle message spy mode
* /sc | nonchat.staffchat | Use staff chat
* /nhelp | nonchat.nhelp | View plugin help
* /nreload | nonchat.reload | Reload configuration

## Support
Need help? Join our [Discord](https://discord.gg/NAWsxe3J3R) or create an issue on our [GitHub repository](https://github.com/nonxedy/nonchat/issues).

## Contributing
We welcome contributions! Visit our [GitHub repository](https://github.com/nonxedy/nonchat) to contribute.