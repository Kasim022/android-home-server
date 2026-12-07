# Android Home Server: an old gaming phone as a 24/7 home server

I turned my old **Nubia Red Magic 7** (Snapdragon 8 Gen 1, 16 GB RAM, built-in fan) into a
low-power home server. It streams my media library to family in other houses, hosts a
browser-based retro games site, and blocks ads across my network. There's no cloud
subscription and no ports open to the internet.

![HomeDroid dashboard](screenshots/dashboard.png)

*The HomeDroid dashboard: 5 services running, 4+ days uptime, under 1% CPU load at idle, 27 °C.*

---

<img width="1906" height="913" alt="file manager" src="https://github.com/user-attachments/assets/53fa53d6-878b-46c6-af21-50dcc50b92ac" />

*The file manager browsing the media SSD. Storage locations include the Jellyfin library, web hosting, AI models, phone storage and the USB disk. Titles are hidden.*

---

## Requirements

### Hardware
| Item | Notes |
|---|---|
| Android phone | Android 10 or newer, **64-bit**. More RAM helps (mine has 16 GB). |
| USB-C hub with **PD passthrough** | Charges the phone and connects storage at the same time |
| USB-C PD charger | 20 W or more, so it can power the phone, hub and drive together |
| External SSD | For media. Format as **exFAT**, because FAT32 can't hold files over 4 GB. |
| Home Wi-Fi | Ethernet through a USB-C adapter is more stable if available |

### Software and accounts
| Item | Used for |
|---|---|
| [HomeDroid](https://github.com/sudiptacmd/homedroid) (0.9.8.2-beta or newer) | Runs everything on the phone without root |
| Jellyfin module | Media server |
| Web hosting module (Caddy) | Hosts the retro games site |
| Free [Tailscale](https://tailscale.com) account | Private remote access |
| Jellyfin app on each viewing device | Phones, Android TV / Google TV, LG webOS, browsers |

---

## What it runs

| Service | What it does | Port |
|---|---|---|
| **Jellyfin** | Streams my movie, TV and book library to phones, browsers and TVs | 8096 |
| **Caddy (web hosting)** | Serves the retro games site | 8080 |
| **Tailscale** | Encrypted remote access for me and shared family members | n/a |
| **AdGuard Home** | DNS ad and tracker blocking | 3000 |

## How it fits together

```
 [1 TB USB SSD] --USB hub (PD charging)--> [Red Magic 7 server]
                                                  |
                     +----------------------------+---------------------------+
                     |                            |                           |
              Home Wi-Fi (LAN)              Tailscale network          Shared with family
           192.168.x.x:8096 / :8080        100.x.x.x (my devices)    (only ports 8096 + 8080)
                     |                            |                           |
              Chromecast / LG TV           My phone & laptop        Family phones / TV sticks
```

---

## Setup notes

### Jellyfin
- Libraries point at folders on the SSD (`/storage/<volume-id>/...`) and the phone's internal
  storage (`/storage/emulated/0/...`). One library can have several folders.
- I turned off chapter images, trickplay, and saving artwork/NFO files into media folders.
  That keeps scans fast and means Jellyfin **never writes to the SSD**, which has no backup yet.
- Family accounts are **non-admin**, **can't delete media**, and can have parental rating limits.

### Remote access with Tailscale
- No port forwarding and nothing public. Family get access through **Tailscale machine sharing**,
  so they can only see this one device.
- An access rule limits shared users to Jellyfin and the games site:

```json
"acls": [
  { "action": "accept", "src": ["autogroup:member"], "dst": ["*:*"] },
  { "action": "accept", "src": ["autogroup:shared"], "dst": ["*:8096,8080"] }
]
```

### Battery care
- The phone uses RedMagic's **charge separation** (bypass charging) at 90%, so it runs from the
  charger instead of keeping the battery at 100% all the time.

---

## Retro games site (`/retro`)

A small static site that plays retro games in the browser with
[EmulatorJS](https://emulatorjs.org), served by Caddy on port 8080.

- `index.html`: searchable game library, grouped by system
- `play.html`: loads the emulator for the chosen game, or for a file picked from your device
- `games.example.json`: copy it to `games.json` and list your own games:

```json
{ "name": "Game Title", "file": "roms/game.md", "core": "segaMD" }
```

Works well for NES, SNES, Game Boy / GBA, Mega Drive, PS1 and DS.
**No game files are included.** Only use games you own, or free homebrew.

---

## Problems I solved (and what I learned)

**1. A server update broke Jellyfin playback**
After updating HomeDroid to 0.9.8.1, every film failed with "source error". In Jellyfin's
logs I found `path does not exist` and `Could not find file` for every library. Terminal
checks showed the SSD listed fine in the Android shell but was **empty inside the Alpine Linux
environment** where Jellyfin runs. Restarting and reconnecting the drive didn't help, so I
concluded it was a regression in the update. 0.9.8.2 fixed it. Lesson: read the logs first,
then narrow down which layer is broken.

**2. The server stopped charging**
The dashboard showed "On battery" and the level dropping. The hub had lost its USB-PD power
negotiation. Reconnecting in order (charger to hub, then hub to phone) fixed it. I now check
the battery card regularly.

**3. Charging and storage through one port**
Only the hub's **PD** USB-C port accepts power in; the USB-A ports only give power out.
The SSD goes in the USB 3.0 port and the charger goes in the PD port.

**4. PSP games wouldn't run in the browser**
EmulatorJS's PSP core needs WebAssembly threads (`SharedArrayBuffer`). Browsers only allow
those on **HTTPS** pages with `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy`
headers. A plain-HTTP LAN site can't provide that, so PSP stays on native apps.

**5. Casting limitations**
The Jellyfin iOS app doesn't support Chromecast, and a Chromecast can't reach a Tailscale
address. Fix: cast from Android using the **LAN** address, or install Jellyfin directly on a
Google TV / Fire TV device.

**6. Private network vs public domain**
HomeDroid can publish services on a domain through Cloudflare Tunnel. I chose Tailscale so
the media server stays private, and kept public hosting for things meant to be public.

---

## Security choices
- No router port forwarding; Jellyfin and the dashboard aren't on the public internet.
- Separate passwords for the dashboard, Jellyfin admin and family accounts.
- Least privilege: shared users can only reach two ports, and family accounts can't manage or delete anything.

## To do
- [ ] Back up the media SSD
- [ ] Immich for photo backup
- [ ] AdGuard as Tailscale DNS for ad blocking everywhere
- [ ] Benchmark on-device AI models (llama.cpp) for speed, memory and temperature

## Credits
- [HomeDroid](https://github.com/sudiptacmd/homedroid): Android server platform (GPL-3.0)
- [Jellyfin](https://jellyfin.org): media server
- [Tailscale](https://tailscale.com): private networking
- [EmulatorJS](https://emulatorjs.org): in-browser emulation
- [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome): DNS ad blocking
- The retro site code and this write-up were made with help from **Claude (AI)**. The setup,
  troubleshooting and decisions are my own.
