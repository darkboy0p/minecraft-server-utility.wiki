---

# **🔍 Troubleshooting**

## **Common Issues**

### **1. "Connection refused" or "Timeout" errors**
**Cause**: Server is offline, firewall blocking, or wrong port.
**Solution**:
```python
# Increase timeout
pinger = ServerPinger("server.com", timeout=10)

# Check if port is correct
pinger = ServerPinger("server.com", port=25566)  # Try different port

# Use is_online() for quick check
if pinger.is_online():
    info = pinger.ping()
```

### **2. "Player not found" from Mojang API**
**Cause**: Invalid username, player never joined Minecraft, or API rate limiting.
**Solution**:
```python
# Verify username format
if not username.isalnum() or len(username) > 16:
    print("Invalid username format")

# Check with alternative methods
from minecraft_server_utility import PlayerUtils
utils = PlayerUtils()
uuid = utils.get_player_uuid(username)  # Has built-in error handling
```

### **3. "Invalid response from server"**
**Cause**: Server running modified/old version, or response malformed.
**Solution**:
```python
try:
    info = pinger.ping()
except Exception as e:
    # Get raw socket response for debugging
    print(f"Raw error: {e}")
    # Try with verbose mode if available
```

### **4. Rate limiting from Mojang API**
**Cause**: Too many requests in short time.
**Solution**:
```python
from minecraft_server_utility import MojangAPI
import time

mojang = MojangAPI()

# Add delay between requests
players = ["player1", "player2", "player3"]
for player in players:
    uuid = mojang.get_uuid(player)
    print(f"{player}: {uuid}")
    time.sleep(1)  # Wait 1 second between requests
```

## **Debug Mode**
```python
import logging
from minecraft_server_utility import ServerPinger

# Enable debug logging
logging.basicConfig(level=logging.DEBUG)

# Create pinger with debug
pinger = ServerPinger("mc.hypixel.net", debug=True)
info = pinger.ping()

# Check raw response
print(f"Raw response: {info.get('raw_response')}")
```

---