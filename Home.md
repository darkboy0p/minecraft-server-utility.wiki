## **🎮 Minecraft Server Utility - Complete Documentation**

---

# **📋 Table of Contents**
1. [Introduction & Features](#introduction--features)
2. [Installation](#installation)
3. [Quick Start Guide](#quick-start-guide)
4. [API Reference](#api-reference)
5. [Advanced Usage](#advanced-usage)
6. [Discord Bot Integration](#discord-bot-integration)
7. [CLI Tool Usage](#cli-tool-usage)
8. [Web API Server](#web-api-server)
9. [Error Handling](#error-handling)
10. [Examples & Recipes](#examples--recipes)
11. [Development Guide](#development-guide)
12. [Troubleshooting](#troubleshooting)
13. [FAQs](#faqs)
14. [Changelog](#changelog)
15. [Contributing](#contributing)

---

# **📖 Introduction & Features**

## **What is Minecraft Server Utility?**

**Minecraft Server Utility** is a comprehensive Python library for interacting with Minecraft servers. It provides a simple, consistent API for server monitoring, player lookups, and Mojang API integration.

**PyPI Package**: `https://pypi.org/project/minecraft-server-utility/`

## **✨ Key Features**

### **🎯 Server Monitoring**
- ✅ **Status Checking**: Check if server is online/offline
- ✅ **Player Information**: Get player count and list
- ✅ **Server MOTD**: Retrieve Message of the Day
- ✅ **Version Info**: Get server version and protocol
- ✅ **Latency**: Measure ping time in milliseconds
- ✅ **Multi-Edition**: Support for Java and Bedrock Edition
- ✅ **Cross-Platform**: Works on Windows, macOS, Linux

### **👤 Player Management**
- ✅ **UUID Lookup**: Get player UUID from username
- ✅ **Skin Data**: Retrieve player skin and cape URLs
- ✅ **Name History**: Get player's name change history
- ✅ **Profile Data**: Comprehensive player information
- ✅ **Search**: Find specific players across servers

### **🔧 Technical Features**
- ✅ **Async Support**: Built-in async/await support
- ✅ **Error Handling**: Comprehensive exception system
- ✅ **Type Hints**: Full Python type annotations
- ✅ **Caching**: Intelligent response caching
- ✅ **Logging**: Configurable logging system

---

# **📦 Installation**

## **Basic Installation**
```bash
pip install minecraft-server-utility
```

## **With Optional Features**
```bash
# With Discord bot support
pip install minecraft-server-utility[discord]

# With web API support
pip install minecraft-server-utility[web]

# With CLI tools
pip install minecraft-server-utility[cli]

# Development dependencies
pip install minecraft-server-utility[dev]

# Everything
pip install minecraft-server-utility[all]
```

## **Python Version Compatibility**
| Python Version | Supported | Notes |
|---------------|-----------|-------|
| 3.7+ | ✅ Yes | Full support |
| 3.6 | ⚠️ Limited | Some features may not work |
| 2.7 | ❌ No | Not supported |