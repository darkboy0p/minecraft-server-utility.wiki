# **🚨 Error Handling**

## **Common Exceptions**

### **ServerOfflineException**
```python
from minecraft_server_utility import ServerPinger, ServerOfflineException

try:
    pinger = ServerPinger("offline.server")
    info = pinger.ping()
except ServerOfflineException as e:
    print(f"Server is offline: {e}")
    # Handle offline server (log, retry, notify user)
```

### **MojangAPIException**
```python
from minecraft_server_utility import MojangAPI, MojangAPIException

try:
    mojang = MojangAPI()
    uuid = mojang.get_uuid("InvalidPlayer123")
except MojangAPIException as e:
    print(f"Mojang API error: {e}")
    # Handle API errors (rate limiting, invalid requests)
```

### **InvalidServerException**
```python
from minecraft_server_utility import ServerPinger, InvalidServerException

try:
    pinger = ServerPinger("", 99999)  # Invalid host and port
    info = pinger.ping()
except InvalidServerException as e:
    print(f"Invalid server: {e}")
    # Prompt user for valid server address
```

## **Error Recovery Strategies**

### **1. Retry Logic**
```python
import time
from minecraft_server_utility import ServerPinger, ServerOfflineException

def ping_with_retry(host, port=25565, max_retries=3, delay=1):
    pinger = ServerPinger(host, port)
    
    for attempt in range(max_retries):
        try:
            return pinger.ping()
        except ServerOfflineException:
            if attempt < max_retries - 1:
                print(f"Retry {attempt + 1}/{max_retries}...")
                time.sleep(delay)
            else:
                raise
    
    return None

# Usage
try:
    info = ping_with_retry("unstable.server", max_retries=5, delay=2)
except ServerOfflineException:
    print("Server is permanently offline")
```

### **2. Fallback Servers**
```python
def get_server_info_with_fallback(primary_host, fallback_hosts=None):
    if fallback_hosts is None:
        fallback_hosts = []
    
    all_hosts = [primary_host] + fallback_hosts
    
    for host in all_hosts:
        try:
            pinger = ServerPinger(host)
            return pinger.ping()
        except (ServerOfflineException, InvalidServerException):
            continue
    
    raise ServerOfflineException("All servers are offline")

# Usage
info = get_server_info_with_fallback(
    "primary.server",
    ["fallback1.server", "fallback2.server"]
)
```

### **3. Rate Limiting**
```python
import time
from minecraft_server_utility import MojangAPI

class RateLimitedMojangAPI(MojangAPI):
    def __init__(self, *args, requests_per_minute=60, **kwargs):
        super().__init__(*args, **kwargs)
        self.requests_per_minute = requests_per_minute
        self.request_times = []
    
    def get_uuid(self, username):
        self._wait_if_needed()
        self.request_times.append(time.time())
        return super().get_uuid(username)
    
    def _wait_if_needed(self):
        now = time.time()
        # Remove requests older than 1 minute
        self.request_times = [t for t in self.request_times if now - t < 60]
        
        if len(self.request_times) >= self.requests_per_minute:
            sleep_time = 60 - (now - self.request_times[0])
            if sleep_time > 0:
                time.sleep(sleep_time)

# Usage
mojang = RateLimitedMojangAPI(requests_per_minute=30)
```

---