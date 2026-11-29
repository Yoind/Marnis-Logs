# BDO Loot Tracker

Tracks your Black Desert Online grind sessions: loot, silver, kills and Agris usage, with a live loot window.

## Install

1. **Download** the latest installer from the [Releases](https://github.com/Yoind/BDO-loot-tracker/releases) page and run it.
2. Pick how the app reads game packets, then start the app.

Python and scapy are bundled with the app, so there is nothing else to install.

## Packet capture

The app reads the game's network packets to see your loot. Pick one method in **Settings - Tracking - Packet Capture**.

### Without Npcap (recommended)

Nothing else to install.

1. Set **Method** to **Windows raw sockets (no Npcap)**.
2. Run the app **as administrator**. If it isn't, it will ask to restart as admin and will keep starting that way.
3. If you use a VPN or several network adapters, pick yours under **Adapter**. Automatic works for most people.

### With Npcap

1. Install [Npcap](https://npcap.com/#download).
2. Set **Method** to **Npcap**.

## Character detection

Turn on **Detect the character I'm playing** in **Settings - Tracking** to see your character's name, class and stance (Awakening or Succession) in the live loot window title bar. It's detected when you log in, swap characters or switch stance.

## Tips

- Setup the keybinds.
- Start tracking before your first kill.
- Changes to the capture method apply the next time tracking starts.
- If loot isn't being counted, check the capture method and, with raw sockets, that the app is running as administrator.
