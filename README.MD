# ARP Spoofing & MITM Lab (Bettercap)

A hands-on lab demonstrating ARP cache poisoning and a Man-in-the-Middle attack using Bettercap on Kali Linux, run entirely on my own devices as part of my cybersecurity learning.

## Disclaimer

This project is for educational purposes only, performed in an isolated lab on my own devices. Do not use any of this against networks or devices you don't own or don't have explicit permission to test.

## Tools

- Kali Linux
- Bettercap
- ARP protocol
- Linux IP forwarding

## What I did

1. Poisoned the ARP cache so the target device's traffic routed through my machine.
2. Enabled IPv4 forwarding so that traffic kept reaching its real destination instead of dropping.
3. Used Bettercap's `net.sniff` module to inspect the intercepted traffic live.

## What sniffing picked up

- DNS queries for every site the target visited (Google, Discord, YouTube)
- Spotify Connect, discovered over mDNS
- The target device's name on the network
- HTTPS SNI, which leaks the site name even though HTTPS keeps the actual content encrypted
- A plaintext HTTP Basic Auth login to httpbin.org — Bettercap decoded the Base64 automatically and showed the username and password together

## Problem I ran into

The target lost network connectivity partway through. The cause: IPv4 forwarding was disabled, so my machine was receiving the redirected packets but not passing them on.

**Fix (as root):**
```bash
echo 1 > /proc/sys/net/ipv4/ip_forward