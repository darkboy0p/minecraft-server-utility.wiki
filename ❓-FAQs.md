---

# **❓ FAQs**

## **Q: How accurate is the latency measurement?**
**A**: The latency is measured from when the connection starts to when the response is fully received. It's accurate to within a few milliseconds but can be affected by network conditions.

## **Q: Does this work with all Minecraft versions?**
**A**: Yes, it works with Minecraft Java Edition 1.7+ and Bedrock Edition. Some very old servers (pre-1.7) might not respond correctly.

## **Q: Is there a rate limit?**
**A**: The library doesn't impose rate limits, but:
- Mojang API has limits (600 requests per 10 minutes per IP)
- Individual servers may block rapid requests
- Use delays between requests for production use

## **Q: Can I use this commercially?**
**A**: Yes, the library is MIT licensed. You can use it in commercial projects. Always respect server rules and Mojang's terms of service.

## **Q: How do I handle offline or unreachable servers?**
**A**: Use try-except blocks:
```python
try:
    info = pinger.ping()
except ServerOfflineException:
    # Server is offline
    pass
except InvalidServerException:
    # Invalid server address
    pass
```

## **Q: Can I get player skins as images?**
**A**: Yes, the skin URL returns a PNG image:
```python
from minecraft_server_utility import MojangAPI
import requests
from PIL import Image
import io

mojang = MojangAPI()
uuid = mojang.get_uuid("Technoblade")
skin_url = mojang.get_skin_url(uuid)

if skin_url:
    response = requests.get(skin_url)
    img = Image.open(io.BytesIO(response.content))
    img.show()  # Display the skin
```

## **Q: How do I contribute to the project?**
**A**:
1. Fork the repository on GitHub
2. Create a feature branch
3. Make your changes
4. Write tests
5. Submit a pull request

---

# **📋 Changelog**

## **Version 1.0.0** (Current)
- Initial release
- Java Edition server pinging
- Bedrock Edition server pinging
- Mojang API integration
- Player utilities
- Async support
- Comprehensive error handling

## **Version 0.9.0** (Beta)
- Beta release
- Basic server pinging
- Player UUID lookup
- MOTD parsing
- Initial documentation

## **Planned Features**
- RCON protocol support
- Server icon downloading
- Advanced caching system
- More server protocols
- Web dashboard improvements

---