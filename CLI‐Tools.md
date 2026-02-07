# **💻 CLI Tool Usage**

## **Install CLI Tools**
```bash
pip install minecraft-server-utility[cli]
```

## **Available Commands**

### **1. Check Server**
```bash
minecraft-cli check mc.hypixel.net
# or with custom port
minecraft-cli check localhost --port 25566
```

### **2. Player Lookup**
```bash
minecraft-cli player Technoblade
```

### **3. Monitor Servers**
```bash
# Monitor default servers
minecraft-cli monitor

# Monitor custom servers from JSON file
minecraft-cli monitor --file servers.json
```

### **4. Batch Operations**
```bash
# Lookup multiple players
minecraft-cli batch "Technoblade,Dream,TommyInnit"
```

## **CLI Configuration**
Create `~/.minecraft-cli/config.yaml`:
```yaml
servers:
  hypixel:
    host: mc.hypixel.net
    port: 25565
  mineplex:
    host: us.mineplex.com
    port: 25565

default_region: AS/AU
timeout: 10
```

---