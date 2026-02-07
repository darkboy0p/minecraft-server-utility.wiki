# **🔧 Development Guide**

## **Project Structure**
```
minecraft-server-utility/
├── minecraft_server_utility/
│   ├── __init__.py              # Package exports
│   ├── server_pinger.py         # Java Edition pinger
│   ├── bedrock_pinger.py        # Bedrock Edition pinger
│   ├── mojang_api.py            # Mojang API wrapper
│   ├── player_utils.py          # Player utilities
│   ├── exceptions.py            # Custom exceptions
│   ├── async_client.py          # Async versions
│   └── web_api.py              # Web API server
├── tests/                       # Test suite
├── examples/                    # Example scripts
├── docs/                        # Documentation
├── setup.py                     # Package setup
├── requirements.txt             # Dependencies
└── README.md                    # Readme file
```

## **Running Tests**
```bash
# Install test dependencies
pip install pytest pytest-cov pytest-asyncio

# Run tests
pytest tests/ -v

# Run with coverage
pytest tests/ --cov=minecraft_server_utility

# Run specific test file
pytest tests/test_server_pinger.py
```

## **Test Examples**
```python
# tests/test_server_pinger.py
import unittest
from unittest.mock import patch, MagicMock
from minecraft_server_utility import ServerPinger, ServerOfflineException

class TestServerPinger(unittest.TestCase):
    def test_initialization(self):
        pinger = ServerPinger("test.com", 25565, 10)
        self.assertEqual(pinger.host, "test.com")
        self.assertEqual(pinger.port, 25565)
        self.assertEqual(pinger.timeout, 10)
    
    @patch('socket.socket')
    def test_offline_server(self, mock_socket):
        mock_socket.return_value.connect.side_effect = ConnectionRefusedError
        pinger = ServerPinger("offline.server", timeout=1)
        self.assertFalse(pinger.is_online())
    
    def test_invalid_port(self):
        with self.assertRaises(ValueError):
            ServerPinger("test.com", port=0)
    
    def test_invalid_timeout(self):
        with self.assertRaises(ValueError):
            ServerPinger("test.com", timeout=0)

if __name__ == '__main__':
    unittest.main()
```

## **Building the Package**
```bash
# Install build tools
pip install build twine

# Build package
python -m build

# Check package
twine check dist/*

# Upload to TestPyPI
twine upload --repository testpypi dist/*

# Upload to PyPI
twine upload dist/*
```

---