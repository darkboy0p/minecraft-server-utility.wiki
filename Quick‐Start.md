# **🚀 Quick Start Guide**

## **Importing the Library**
```python
# Basic imports
from minecraft_server_utility import ServerPinger, MojangAPI

# All available imports
from minecraft_server_utility import (
    ServerPinger,      # Java Edition servers
    BedrockPinger,     # Bedrock Edition servers
    MojangAPI,         # Player data from Mojang
    PlayerUtils,       # Player-related utilities
    MinecraftServerException,
    ServerOfflineException,
    InvalidServerException,
    MojangAPIException,
    BedrockException
)
```

## **Basic Examples**

### **1. Check Server Status**
```python
from minecraft_server_utility import ServerPinger

# Create a server pinger
pinger = ServerPinger("mc.hypixel.net", 25565)

# Get comprehensive server info
info = pinger.ping()

print(f"Online: {info['online']}")
print(f"Players: {info['players']['online']}/{info['players']['max']}")
print(f"Version: {info['version']}")
print(f"MOTD: {info['motd']}")
print(f"Latency: {info['latency']}ms")
```

### **2. Lookup Player Information**
```python
from minecraft_server_utility import MojangAPI

# Create Mojang API client
mojang = MojangAPI()

# Get player UUID
uuid = mojang.get_uuid("Technoblade")
print(f"UUID: {uuid}")

# Get player profile with skin
profile = mojang.get_profile(uuid)
print(f"Username: {profile['name']}")

# Get skin URL
skin_url = mojang.get_skin_url(uuid)
print(f"Skin: {skin_url}")
```

### **3. Ping Bedrock Server**
```python
from minecraft_server_utility import BedrockPinger

# Ping Bedrock Edition server
bedrock = BedrockPinger("play.hyperlandsmc.net", 19132)
info = bedrock.ping()

print(f"Edition: {info['edition']}")
print(f"MOTD: {info['motd']}")
print(f"Players: {info['online_players']}/{info['max_players']}")
```