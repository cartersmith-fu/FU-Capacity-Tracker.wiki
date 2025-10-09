Option 1 (for testing Scapy now):
You can run the script without sniffing Wi-Fi yet — just list your available interfaces.
Run:
python3
Then in the Python shell:
from scapy.all import *
show_interfaces()
You’ll see something like:
en0 -> Wi-Fi
lo0 -> loopback
That means your Mac’s Wi-Fi card is probably en0.
So to test Scapy with normal traffic (not monitor mode), you can run:
sudo python3 track_building.py en0
…but it’ll only capture packets your Mac is involved in, not the surrounding devices.
Option 2 (real crowd tracking):
You’ll need a setup that supports monitor mode.
Two easy routes:
Use a Raspberry Pi + Wi-Fi adapter that supports monitor mode (common for these projects).
Use a Linux VM or dual boot on your Mac and plug in a USB Wi-Fi adapter that supports monitor mode.
Then, once in Linux:
sudo iwconfig
You’ll see your adapter name (e.g., wlan0).
Enable monitor mode:
sudo airmon-ng start wlan0
That creates wlan0mon.
Then your script will work exactly as written.