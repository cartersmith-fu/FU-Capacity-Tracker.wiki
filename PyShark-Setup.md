0. /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

1. pip install pyshark 

2. brew install --cask wireshark

```python
import pyshark
cap = pyshark.LiveCapture(interface='eth0'
cap.sniff()
```