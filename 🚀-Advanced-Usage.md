---

# **🚀 Advanced Usage**

## **1. Async/Await Support**
```python
import asyncio
from minecraft_server_utility import AsyncServerPinger, AsyncMojangAPI

async def check_multiple_servers():
    servers = ["mc.hypixel.net", "us.mineplex.com"]
    
    async with AsyncServerPinger() as pinger:
        tasks = [pinger.ping(host, 25565) for host in servers]
        results = await asyncio.gather(*tasks, return_exceptions=True)
    
    for host, result in zip(servers, results):
        if isinstance(result, Exception):
            print(f"{host}: Error - {result}")
        else:
            print(f"{host}: {result['players']['online']} players")

# Run async function
asyncio.run(check_multiple_servers())
```

## **2. Caching Responses**
```python
from minecraft_server_utility import ServerPinger
import time

pinger = ServerPinger("mc.hypixel.net", cache_time=60)  # Cache for 60 seconds

# First call - makes network request
start = time.time()
info1 = pinger.ping()
print(f"First call: {time.time() - start:.2f}s")

# Second call within cache time - uses cache
start = time.time()
info2 = pinger.ping()
print(f"Second call: {time.time() - start:.2f}s")  # Much faster!
```

## **3. Custom Timeouts and Retries**
```python
from minecraft_server_utility import ServerPinger

# Custom timeout
pinger = ServerPinger("slow.server", timeout=10)

# With retries
class ResilientPinger(ServerPinger):
    def ping_with_retry(self, max_retries=3):
        for attempt in range(max_retries):
            try:
                return self.ping()
            except ServerOfflineException:
                if attempt == max_retries - 1:
                    raise
                print(f"Retry {attempt + 1}/{max_retries}...")
                time.sleep(1)

pinger = ResilientPinger("unstable.server")
info = pinger.ping_with_retry()
```

## **4. Bulk Operations**
```python
from minecraft_server_utility import MojangAPI
from concurrent.futures import ThreadPoolExecutor

def bulk_uuid_lookup(usernames):
    mojang = MojangAPI()
    
    with ThreadPoolExecutor(max_workers=10) as executor:
        results = list(executor.map(mojang.get_uuid, usernames))
    
    return dict(zip(usernames, results))

# Lookup multiple players
players = ["Technoblade", "Dream", "TommyInnit", "Philza"]
uuids = bulk_uuid_lookup(players)
print(uuids)
```

## **5. Server Monitoring Script**
```python
import time
from datetime import datetime
from minecraft_server_utility import ServerPinger

class ServerMonitor:
    def __init__(self, servers):
        self.servers = servers
        self.history = {}
    
    def monitor(self, interval=60):
        """Monitor servers at regular intervals"""
        print(f"Monitoring {len(self.servers)} servers...")
        
        while True:
            for server_name, server_info in self.servers.items():
                host = server_info['host']
                port = server_info.get('port', 25565)
                
                pinger = ServerPinger(host, port, timeout=5)
                
                try:
                    info = pinger.ping()
                    
                    # Store in history
                    if server_name not in self.history:
                        self.history[server_name] = []
                    
                    self.history[server_name].append({
                        'timestamp': datetime.now(),
                        'online': info['online'],
                        'players': info['players']['online'],
                        'latency': info['latency']
                    })
                    
                    # Keep only last 100 records
                    if len(self.history[server_name]) > 100:
                        self.history[server_name].pop(0)
                    
                    print(f"[{datetime.now().strftime('%H:%M:%S')}] {server_name}: "
                          f"{'🟢' if info['online'] else '🔴'} "
                          f"{info['players']['online']} players "
                          f"({info['latency']}ms)")
                    
                except Exception as e:
                    print(f"[{datetime.now().strftime('%H:%M:%S')}] {server_name}: ❌ {e}")
            
            print("-" * 50)
            time.sleep(interval)

# Usage
monitor = ServerMonitor({
    "Hypixel": {"host": "mc.hypixel.net", "port": 25565},
    "Mineplex": {"host": "us.mineplex.com", "port": 25565},
    "Local": {"host": "localhost", "port": 25565}
})

# Run for 5 minutes
import threading
thread = threading.Thread(target=monitor.monitor, args=(10,))
thread.start()
time.sleep(300)  # Monitor for 5 minutes
```

---