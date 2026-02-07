# **🔧 API Reference**

## **1. ServerPinger Class**

### **Constructor**
```python
ServerPinger(host: str, port: int = 25565, timeout: int = 5)
```
**Parameters**:
- `host` (str): Server hostname or IP address
- `port` (int): Server port (default: 25565)
- `timeout` (int): Connection timeout in seconds (default: 5)

### **Methods**

#### **`ping() -> Dict[str, Any]`**
Ping server and return comprehensive information.

**Returns**:
```python
{
    'online': bool,
    'host': str,
    'port': int,
    'version': str,
    'protocol': int,
    'players': {
        'online': int,
        'max': int,
        'list': List[Dict[str, str]]
    },
    'motd': str,
    'favicon': Optional[str],
    'latency': float,
    'raw_response': Dict
}
```

**Example**:
```python
pinger = ServerPinger("mc.hypixel.net")
info = pinger.ping()
print(info['players']['online'])  # Online player count
```

#### **`is_online() -> bool`**
Quick check if server is online.

**Example**:
```python
if pinger.is_online():
    print("Server is online!")
```

#### **`get_player_count() -> int`**
Get online player count.

#### **`get_player_list() -> List[str]`**
Get list of online player names.

#### **`get_motd() -> str`**
Get server MOTD.

#### **`get_version() -> str`**
Get server version.

---

## **2. BedrockPinger Class**

### **Constructor**
```python
BedrockPinger(host: str, port: int = 19132, timeout: int = 5)
```

### **Methods**

#### **`ping() -> Dict[str, Any]`**
Ping Bedrock Edition server.

**Returns**:
```python
{
    'online': bool,
    'host': str,
    'port': int,
    'edition': str,
    'motd': str,
    'version': str,
    'protocol': int,
    'max_players': int,
    'online_players': int,
    'server_id': str,
    'gamemode': str,
    'latency': float
}
```

---

## **3. MojangAPI Class**

### **Constructor**
```python
MojangAPI(timeout: int = 10)
```

### **Methods**

#### **`get_uuid(username: str) -> Optional[str]`**
Get UUID from Minecraft username.

#### **`get_username(uuid: str) -> Optional[str]`**
Get username from UUID.

#### **`get_profile(uuid: str) -> Optional[Dict]`**
Get full player profile including textures.

#### **`get_skin_url(uuid: str) -> Optional[str]`**
Get player skin URL.

#### **`get_cape_url(uuid: str) -> Optional[str]`**
Get player cape URL.

#### **`get_name_history(uuid: str) -> List[Dict]`**
Get player's name history.

#### **`search_player(username: str) -> Dict[str, Any]`**
Comprehensive player search.

---

## **4. PlayerUtils Class**

### **Methods**

#### **`search_player_in_server(server_info: Dict, player_name: str) -> Optional[Dict]`**
Search for specific player in server player list.

#### **`get_player_uuid(username: str) -> Optional[str]`**
Get UUID for a player.

#### **`get_player_skin(identifier: str, is_uuid: bool = False) -> Optional[str]`**
Get player's skin URL.

#### **`format_player_list(players: List[Dict]) -> str`**
Format player list as readable string.

---

## **5. Exceptions**

```python
# Base exception
MinecraftServerException

# Specific exceptions
ServerOfflineException      # Server is offline or unreachable
InvalidServerException     # Invalid server address or port
MojangAPIException         # Mojang API request failed
BedrockException           # Bedrock server error
```

**Usage**:
```python
from minecraft_server_utility import ServerPinger, ServerOfflineException

try:
    pinger = ServerPinger("invalid.server")
    info = pinger.ping()
except ServerOfflineException as e:
    print(f"Server is offline: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
```