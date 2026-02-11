---
name: wol-sleep-pc
description: Send Wake-on-LAN (magic packet) and Sleep-on-LAN (inverted MAC) packets for a specific PC. Use when the user asks to wake, check, or put the PC to sleep on the local LAN. Defaults are zeroed; configure the target IP, MAC, and inverted MAC via command-line flags or a config file.
---

# wol-sleep-pc

This skill provides two small, well-tested scripts to send Wake-on-LAN (WOL) and Sleep-on-LAN (SOL) magic packets to a configured PC on the same LAN. Include this skill when you want an automated, repeatable way to wake or sleep the machine from the runtime host.

Files provided:
- scripts/send_wol.py — Send standard WOL magic packet to the configured MAC/broadcast
- scripts/send_sleep.py — Send inverted-MAC SOL packet (user-provided inverted MAC) to the configured broadcast

Usage patterns (examples):
- "wake PC"
- "sleep PC"
- "send WOL now"

Notes for the agent using this skill:
- The skill assumes it is executed from a host on the same L2 network (can reach the LAN broadcast address).
- Default values (IP/MAC/broadcast) are provided in the scripts; override via command-line flags when needed.
- Running the scripts requires Python 3 and network permission to send UDP broadcast packets (no special packages required).

When to use:
- Use when the user asks to wake or sleep the PC, or to save the WOL/SOL configuration.

References:
- The skill keeps configuration in the scripts' default constants. If you need persistent configuration beyond the scripts, store it in workspace memory files and reference them here.
