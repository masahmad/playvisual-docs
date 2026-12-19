# Dashboard Overview

After logging in you land on the **Home** page. It provides a quick summary of activity and shortcuts to common tasks.

---

## Navigation bar

The top navbar is always visible. It contains:

| Element | Description |
|---------|-------------|
| PlayVisual logo | Returns to Home |
| **Users** icon | Jump to User Administration |
| **Devices** icon | Jump to Device Administration |
| **Pending** icon | Devices awaiting approval |
| **Playlists** icon | Jump to Playlist Administration |
| **Media Studio** icon | Jump to Media Studio (library + AI) |
| Language selector | Switch the interface language |
| Settings gear | App settings |
| Home icon | Return to Home dashboard |
| Role badge | Shows your role (Superadmin / Admin / Mod) |
| **LogOut** | End your session |

Superadmins also see a **Clients** icon. Moderators see a reduced set.

---

## Home dashboard panels

The dashboard is role-dependent.

### Superadmin home

- Quick-link cards to all admin areas
- Link to the **SA Dashboard** (AI provider health, credit allocations, storage usage)

### Admin home

- Quick-link cards to Devices, Users, Playlists, Media Studio
- Any pending notifications (e.g. Google Sheets setup requests)
- **Health cards** for the screens you've pinned (below)

---

## Health cards

A health card is a live summary of one screen, on your home page. Pin up to **6** screens (superadmins 12) with the
**health card** icon next to a screen in **Devices**; remove one with **×** on its card.

Each card shows:

- **Online**, **Stale** (late checking in) or **Offline**, and when the screen was last heard from
- the client, what's playing, and a 24-hour availability bar
- **Temperature** and **CPU** with small graphs, plus memory, FPS and latency
- the network: IP address with Wi-Fi signal, or **Ethernet**
- warnings in amber or red (too hot, busy, weak signal, throttling, errors)

When a screen goes offline, its card turns grey and keeps its last known values. Use the filters (**All**, **Online**,
**Offline**, **Warnings**) to find a screen quickly, and click a card to open its
[Screen Dashboard](../admin-guide/screen-dashboard.md).

---

## Theme & appearance

You can change the colour theme of the admin interface under **Settings → Appearance**. Available themes include Light, Sky Blue, Grey, Dark Grey, Dark, Midnight, Ocean and Sunset. Your choice is saved in the browser and persists across sessions.

---

## Next steps

- [Manage playlists and templates](../admin-guide/playlists.md)
- [Upload and organise media](../media-library/index.md)
- [Register a new device](../player-setup/registering.md)
