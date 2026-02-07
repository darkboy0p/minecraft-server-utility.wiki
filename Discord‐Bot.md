# **🤖 Discord Bot Integration**

## **Complete Discord Bot Example**

### **`discord_bot.py`**
```python
import discord
from discord.ext import commands
from discord import app_commands
from minecraft_server_utility import ServerPinger, MojangAPI
import os
from dotenv import load_dotenv

load_dotenv()

intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix="!", intents=intents)

@bot.event
async def on_ready():
    print(f'✅ Logged in as {bot.user.name}')
    try:
        synced = await bot.tree.sync()
        print(f'✅ Synced {len(synced)} commands')
    except Exception as e:
        print(f'❌ Error: {e}')

@bot.tree.command(name="mc_ping", description="Ping a Minecraft server")
@app_commands.describe(
    host="Server hostname or IP",
    port="Server port (default: 25565)"
)
async def mc_ping(interaction: discord.Interaction, host: str, port: int = 25565):
    """Ping a Minecraft server"""
    await interaction.response.defer()
    
    try:
        pinger = ServerPinger(host, port, timeout=5)
        info = pinger.ping()
        
        embed = discord.Embed(
            title=f"🎮 {host}:{port}",
            color=discord.Color.green() if info['online'] else discord.Color.red()
        )
        
        if info['online']:
            embed.add_field(name="Status", value="🟢 ONLINE", inline=True)
            embed.add_field(name="Players", 
                          value=f"{info['players']['online']}/{info['players']['max']}", 
                          inline=True)
            embed.add_field(name="Version", value=info['version'], inline=True)
            embed.add_field(name="Latency", value=f"{info['latency']}ms", inline=True)
            embed.add_field(name="MOTD", value=info['motd'][:100], inline=False)
        else:
            embed.add_field(name="Status", value="🔴 OFFLINE", inline=False)
        
        await interaction.followup.send(embed=embed)
        
    except Exception as e:
        await interaction.followup.send(f"❌ Error: {str(e)}")

@bot.tree.command(name="mc_player", description="Lookup Minecraft player")
@app_commands.describe(username="Minecraft username")
async def mc_player(interaction: discord.Interaction, username: str):
    """Lookup Minecraft player"""
    await interaction.response.defer()
    
    try:
        mojang = MojangAPI()
        uuid = mojang.get_uuid(username)
        
        if not uuid:
            await interaction.followup.send(f"❌ Player '{username}' not found")
            return
        
        profile = mojang.get_profile(uuid)
        skin_url = mojang.get_skin_url(uuid)
        
        embed = discord.Embed(
            title=f"👤 {username}",
            color=discord.Color.blue()
        )
        
        embed.add_field(name="UUID", value=uuid, inline=False)
        
        if profile:
            embed.add_field(name="Current Name", value=profile.get('name', 'Unknown'), inline=True)
        
        if skin_url:
            embed.add_field(name="Skin", value=f"[Download]({skin_url})", inline=True)
            embed.set_thumbnail(url=skin_url)
        
        await interaction.followup.send(embed=embed)
        
    except Exception as e:
        await interaction.followup.send(f"❌ Error: {str(e)}")

# Run bot
bot.run(os.getenv("DISCORD_BOT_TOKEN"))
```

### **Bot Commands**
| Command | Description | Example |
|---------|-------------|---------|
| `/mc_ping <host> [port]` | Ping Minecraft server | `/mc_ping mc.hypixel.net` |
| `/mc_player <username>` | Lookup player | `/mc_player Technoblade` |
| `/mc_servers` | List popular servers | `/mc_servers` |
| `/mc_monitor <host>` | Monitor server | `/mc_monitor mc.hypixel.net` |