---

# **🌐 Web API Server**

## **Start Web API**
```bash
# Install web dependencies
pip install minecraft-server-utility[web]

# Start server
python -m minecraft_server_utility.web_api
# Server starts at http://localhost:8000
```

## **API Endpoints**

### **1. Server Information**
```http
GET /api/server/{host}/{port}
```
**Example**:
```bash
curl http://localhost:8000/api/server/mc.hypixel.net/25565
```

### **2. Player Lookup**
```http
GET /api/player/{username}
```
**Example**:
```bash
curl http://localhost:8000/api/player/Technoblade
```

### **3. Bedrock Server**
```http
GET /api/bedrock/{host}/{port}
```

### **4. Monitor Multiple Servers**
```http
GET /api/monitor?servers=[{"host":"mc.hypixel.net"},{"host":"us.mineplex.com"}]
```

## **Web Interface**
Visit `http://localhost:8000` for interactive API documentation.

---