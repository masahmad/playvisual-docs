# The Screen Dashboard

Every screen has its own dashboard: whether it's online, what it's playing, how its hardware is doing, and buttons to
fix common problems remotely.

**To open it:** in **Devices**, click the screen's **Dashboard** button, or click the screen's **health card** on your
home page. **Back** returns you to where you came from (**Back to Home** or **Back to Screens**). The **‹ ›** arrows at
the top right step through your other online screens, client by client.

!!! note
    Some sections need a recent **kiosk** version. On an older kiosk, or a screen played in a browser, they are
    hidden or say what they need.

---

## The top of the page

- **State**: **Online**, **Stale** (it's late checking in) or **Offline**, with when it was last heard from.
- **Pills**: short warnings and facts at a glance. For example:
    - **Monitored**, **Paused until …** or **Not monitored** (see [Managing Devices](devices.md#screens-that-are-off-on-purpose-monitoring));
    - **Blanked** if the screen has been switched to black or the logo;
    - **No display connected**, if nothing is plugged into the kiosk;
    - **TV in standby** or **TV on another input**, if the TV is off or showing something else.
- **24-hour availability**: one bar per hour, coloured by how often the screen checked in, with the times underneath.
  The current hour is split into quarters.

---

## Live metrics

Six tiles, updated live while the page is open: **Temperature**, **CPU**, **Memory**, **FPS** (how smoothly it's
drawing), **Latency** (how quickly it reaches PlayVisual) and **Wi-Fi signal**. Each has a small graph of the last
hour. Click **ⓘ** for what the numbers mean and why a new graph can take a minute to fill.

If the screen is on an **Ethernet** cable, the Wi-Fi tile says **standby**. Wi-Fi may still be connected, but only as a
backup.

---

## System Health

- **Hardware**: the kiosk's model, operating system, processor, memory and disk. For a screen on a kiosk PC that runs
  several screens, **Kiosk PC** shows that PC and its other screens (a green dot = online); click one to open its dashboard.
  Updating the kiosk on such a kiosk PC updates all of its screens.
- **GPU & CPU**: graphics and processor details. A Raspberry Pi's **Throttled** code is explained in words, e.g.
  "under-voltage". That usually means the power supply is too weak.
- **Kiosk software**: the kiosk's version (with **Update available** when a newer one is released), the **API** server
  it is connected to, and the browser that plays your content (Chromium, or Chrome on Docker PCs). If the kiosk and
  its player are connected to different servers, the API is shown in red with a warning: kiosk updates and linking
  a screen won't work until your installer fixes the kiosk's settings.
- **Display**: each screen plugged into the kiosk, by name (e.g. "LG TV"), its resolution, and its **orientation**.
  It also shows the TV's own status, if the TV supports HDMI-CEC:

    | Shows | Means |
    |-------|-------|
    | **TV on · showing PlayVisual (HDMI 2)** | All good: the TV is on and showing your content |
    | **TV on · HDMI 1** | The TV is on, but showing a different input: someone changed it |
    | **TV in standby** | The TV is switched off (standby) |
    | **no CEC (monitor)** | A computer monitor; these don't report their status |
    | **TV doesn't answer CEC** | Turn on HDMI-CEC in the TV's settings (see [Kiosk Setup](../player-setup/kiosk.md#tv-status-hdmi-cec)) |

    A display's **history** (plugged in, unplugged, swapped) is kept for 90 days.

Click **ⓘ** on **GPU & CPU** or **Display** for an explanation of every value.

---

## Network

Shows how the screen is connected: **Wi-Fi** (network name, signal, signal history) or **Ethernet**. If both are
connected, the screen uses the cable, and the card says **Ethernet · Wi-Fi standby**.

---

## Player

The **Playlist** card shows what's playing, with **Change playlist**. The other Player cards are folded to a one-line
summary; click one to see the details. **Browser & Screen** shows the browser and the screen size the player reports.

---

## Remote Controls

Buttons that act on the screen straight away, without anyone being on site:

- **Playback**: previous / next template, and the slide timer.
- **Player**: **Sync** (ask for a fresh status), **Poll now** (fetch the playlist now), **Screenshot**, **Reload** (reload the player page).
- **Diagnostics**: **Debug** shows a technical panel on the screen itself; **Emit** sends an update to this page on
  every template change.
- **Reset & sign out**: clear the player's stored data, clear its automatic sign-in, or sign it out. Each one asks first.
- **Kiosk** (kiosks only; **admins and superadmins**):

| Button | What it does | The screen |
|--------|--------------|------------|
| **Rotate…** | Landscape, Portrait (left or right) or upside down. Also from **Change…** next to Orientation | blank for about 20 s |
| **Restart kiosk** | Restarts the kiosk's browser | blank for about 20 s |
| **Reboot** | Restarts the whole device | dark for about a minute, then back by itself |
| **Forget Wi-Fi…** | Removes the saved Wi-Fi networks. **Only while the screen is on Ethernet**, so it can't take a screen offline | keeps playing on the cable |
| **Update kiosk…** | Installs the newest kiosk software over the internet. Available when the dashboard shows **Update available** next to the kiosk version | keeps playing |

Each button asks before it acts, and the kiosk's answer appears as a notification (e.g. "Restart: Kiosk service
restarting").

**Screens on a kiosk PC that runs several screens (Docker, some Ubuntu PCs)** — once the kiosk PC has kiosk 1.3.0:

| Button | What it does |
|--------|--------------|
| **Add screen…** | Starts another screen on a TV or monitor that is connected to the kiosk PC but not used yet. The new screen shows a claim code — link it in **Devices** |
| **Disable this screen…** | Switches this screen off (its TV or monitor goes to standby). It keeps its pairing and playlist, so **Add screen** on the same connection brings it back — a disabled screen's dashboard links to another screen of the kiosk PC to do that from. The kiosk PC's only screen can't be disabled |
| **Rotate…** | Rotates this screen (it restarts, about 20 s) |
| **Restart kiosk PC** | Restarts the whole kiosk PC — **every screen on it** goes dark for about a minute |
| **Update kiosk…** | Updates the kiosk PC — every screen on it restarts once |

The result appears under the buttons (for example *screen2 added on HDMI-1*). Before 1.3.0 only **Restart kiosk** and
**Update kiosk…** are available on these screens.

!!! info "Updating a kiosk"
    When a new kiosk version is released, **System Health** shows **Update available** next to the kiosk version.
    **Update kiosk…** shows what is new and asks before it starts. Progress appears under the Kiosk buttons
    (for example *Downloading…*, then *Updated 1.2.0 → 1.2.1*), and the result is added to **Screen events**. The
    screen keeps playing while the kiosk updates. If the new version doesn't start properly, the kiosk goes back to
    the previous one by itself within about 2 minutes, and Screen events shows *update failed — rolled back*.
    Kiosks installed before version 1.2.0 need one update by your installer before this button works.

    If **Update kiosk…** ends with *No answer from the kiosk*, the screen is still showing an older page of the
    player: use **Player → Reload** on its dashboard, then try again. (This happens once, on screens that kept
    running through a PlayVisual update.)

!!! warning "Forget Wi-Fi"
    After forgetting Wi-Fi, the screen only has its cable. If the cable is unplugged later, the kiosk opens its **Wi-Fi
    setup hotspot** the next time it starts, so that someone on site can connect it again.

---

## Notifications and Screen events

**Notifications** lists the messages the screen has sent while the page is open. Filter them with **All**,
**Template changes** or **Errors**.

**Screen events** is the screen's history, kept for **90 days**, newest first:

| Icon | Event |
|------|-------|
| ⚙ | A kiosk action: who asked, and the answer (**✓ done**, **✕ refused**, **waiting…**, or **no answer**) |
| 📺 | The TV went to standby, was switched on, changed input, or came back to PlayVisual |
| 🖥 | A display was plugged in, unplugged or swapped |
| ⏻ | The screen was offline, e.g. "Offline 34 min (09:40–10:14)" |
| ⚠ / ✓ | A kiosk problem started or was fixed (e.g. the kiosk service stopped answering, throttling) |
| ⬆ | The kiosk was updated (e.g. 1.1.9 → 1.1.10) |
| ⬛ | The screen was blanked or restored, by whom and why |
| ▶ | A different playlist was assigned, and by whom |

Screen events update by themselves while the page is open. Moderators can see them, but can't use the kiosk buttons.

---

## Further reading

- [Managing Devices](devices.md)
- [Kiosk Setup](../player-setup/kiosk.md)
- [Troubleshooting](../player-setup/troubleshooting.md)
