# The Screen Dashboard

Every screen has its own dashboard: whether it's online, what it's playing, how its hardware is doing, and buttons to
fix common problems remotely.

**To open it:** in **Screens**, click the screen's **Dashboard** button, or click the screen's **health card** on your
home page. **Back** returns you to where you came from (**Back to Home** or **Back to Screens**). The **‹ ›** arrows at
the top right step through your other online screens, client by client.

!!! note
    Some sections need recent **media player software**. On older media player software, or a screen played in a browser, they are
    hidden or say what they need.

---

## The top of the page

- **State**: **Online**, **Stale** (it's late checking in) or **Offline**, with when it was last heard from.
- **Pills**: short warnings and facts at a glance. For example:
    - **Monitored**, **Paused until …** or **Not monitored** (see [Managing Screens](devices.md#screens-that-are-off-on-purpose-monitoring));
    - **Blanked** if the screen has been switched to black or the logo;
    - **No display connected**, if nothing is plugged into the media player;
    - **TV in standby** or **TV on another input**, if the TV is off or showing something else.
- **24-hour availability**: one bar per hour, coloured by how often the screen checked in, with the times underneath.
  The current hour is split into quarters.

---

## Finding your way

A bar of **sections** under the top of the page — Live, Health, Screen layout, Network, Playlist, Remote controls,
Activity, Proof of play, Details — stays at the top as you scroll: click one to glide to it; the section you're in is
highlighted. Once you've scrolled down, a round **↑** button (bottom right) takes you back to the top.

## Availability · 24 h

The strip shows each of the last 24 hours: **Online** (green), **Degraded** (amber — fewer check-ins than expected)
or **Offline** (red). **Click an hour** for what happened in it (on the home page, clicking an hour of a screen's health card
opens its dashboard with that hour):

- **In one line** — whether the hour was fine, in plain words (e.g. *"Lost connection for 11 min but kept playing —
  viewers wouldn't have noticed"*), then four figures: **Connected** (check-ins received out of expected),
  **Playing** (share of the hour with something on screen), **Offline** (minutes) and **Longest silence** (the longest
  stretch with no check-in; *normal* when it's just the gap between check-ins). Use **‹ ›** to step hour by hour.
- **The hour at a glance** — two bars across the hour, with times at each quarter:
  **Connection** in 5-minute blocks (green = heard from, amber = some check-ins missed, red = not heard from) with
  offline periods marked, and **Playback** showing exactly when it was playing, in display standby or blanked — red
  stripes over playback mean it kept playing while offline. Hover any part for its times.
- **Connection** — check-ins received against those expected, and when the screen was offline. A *check-in* is the
  screen asking PlayVisual for changes, once every check-in interval (e.g. every 2 minutes = about 30 an hour);
  **0 of 30** means it wasn't heard from at all that hour — switched off, no network, or restarting.
- **Did it keep playing?** — what played that hour and for how long. If the screen couldn't reach PlayVisual, it says
  how long it **kept playing anyway** (recorded on the screen and delivered when it reconnected) — so "offline" usually
  means *no news*, not *a blank screen*. If nothing was recorded, the screen may have been switched off.
- **What happened** — display unplugged, TV in standby, playlist changed, blanked, software updated…

---

## Live metrics

Six tiles, updated live while the page is open: **Temperature**, **CPU**, **Memory**, **FPS** (how smoothly it's
drawing), **Latency** (how quickly it reaches PlayVisual) and **Wi-Fi signal**. Each has a small graph of the last
hour. Click **ⓘ** for what the numbers mean and why a new graph can take a minute to fill.

If the screen is on an **Ethernet** cable, the Wi-Fi tile says **standby**. Wi-Fi may still be connected, but only as a
backup.

---

## System Health

- **Hardware**: the media player's model, operating system, processor, memory and disk. For a screen on a media player that runs
  several screens, **Media player** shows that media player and the screens it runs (a green dot = online); click one to open its dashboard.
  **Not running** lists screens linked to that media player that don't run now: disabled, or left over from an earlier layout
  (bring one back with **Add screen**, or delete old ones in **Screens**). Updating the software on such a media player updates all of its screens.
- **GPU & CPU**: graphics and processor details. A Raspberry Pi's **Throttled** code is explained in words, e.g.
  "under-voltage". That usually means the power supply is too weak.
- **Software**: the media player software's version (with **Update available** when a newer one is released — it shows within about a minute, or click **Check for updates** beside the version to look now), the **API** server
  it is connected to, and the browser that plays your content (Chromium, or Chrome on Docker PCs) — with **✔ tested**
  when it is the version that media player software was tested with, or **⚠ not the tested version** (features may
  behave differently; your installer can bring it back in line). **Screenshots** says whether the screen takes its own
  screenshots. If the media player and
  its player are connected to different servers, the API is shown in red with a warning: software updates and linking
  a screen won't work until your installer fixes the media player's settings.
- **Display**: each display connected to the media player, by name (e.g. "LG TV"), its resolution, and its **orientation**.
  It also shows the TV's own status, if the TV supports HDMI-CEC:

    | Shows | Means |
    |-------|-------|
    | **TV on · showing PlayVisual (HDMI 2)** | All good: the TV is on and showing your content |
    | **TV on · HDMI 1** | The TV is on, but showing a different input: someone changed it |
    | **TV in standby** | The TV is switched off (standby) |
    | **no CEC (monitor)** | A computer monitor; these don't report their status |
    | **TV doesn't answer CEC** | Turn on HDMI-CEC in the TV's settings (see [Media player Setup](../player-setup/kiosk.md#tv-status-hdmi-cec)) |

    A display's **history** (plugged in, unplugged, swapped) is kept for 90 days.

Click **ⓘ** on **GPU & CPU** or **Display** for an explanation of every value.

---

## Screen layout

A picture of the screen's **media player**, the **screens** it runs and the **displays** they play on, joined by their
cables. It follows the media player as it changes: a display plugged in or unplugged, a screen added, disabled or
rotated shows within about a minute.

- **Media player** (left): a mini PC or a Raspberry Pi, **Online** or not, with **Restart…** and **Update…** (or
  **Up to date ✓**) — and on a mini PC, **＋ Add screen…**.
- **Screens** (middle): one card per screen with its playlist and whether it is online. The screen whose dashboard you're
  on glows and says **THIS SCREEN**. Click another screen's name to open its dashboard.
- **Displays** (right): each TV or monitor with its name, resolution and orientation (a rotated one is drawn upright).
  The cable between a screen and its display is labelled with the connection, e.g. **HDMI-4**.
- **On / standby**: shown when the display reports it (Raspberry Pis, over HDMI-CEC). Most mini PCs can't see it, so
  they say **on / off not known**.
- **＋ Add screen…** (under the mini PC, and on a display that is connected but has no screen yet) starts a screen on a
  free display. With media player software 1.4.1 or later it asks **which screen**: one of the screens that aren't
  running (it comes back with its playlist) or **a new screen** (it shows a claim code to link in **Screens**). If every
  display already shows a screen, it says so and how to show more (connect another display, split one, or show another
  screen here).
- **••• Actions** on a screen: **Open its dashboard**, **Rotate screen…**, **Restart screen** (this screen) and, on a
  mini PC, **⇄ Show another screen here…** (1.4.1), **Split display…** and **Disable this screen…**. You can act on any
  screen of the same mini PC from here; the dialog says what will happen.
- **Show another screen here** swaps what a display shows in one step: the screen there stops (it keeps its playlist
  and appears under *Not running*) and the one you choose starts in its place. It also works on a media player's only
  screen. If you swap the screen whose dashboard you're on, that dashboard goes offline — open the new screen from **Screens**.
- **Not running** (below the picture): screens linked to this media player that don't run now — **▶ Start…** starts one
  on a free display (1.4.1).
- **ⓘ How this works** (top right) explains these in five lines.
- While an action runs (split, merge, add, disable, rotate, restart) the picture is dimmed with a spinner and says what
  is happening; it takes about a minute and the picture updates by itself.

### Split a display into several screens

On a mini PC media player (media player software 1.4.0 or later) one TV or monitor can show **2, 3 or 4 screens**,
each with its own playlist — for example a menu in one half and offers in the other.

1. **••• Actions → ⊞ Split display…** on the screen whose display you want to split.
2. Pick a layout — **Side by side**, **Top and bottom**, **Three across** or **Four (2 × 2)**. The chosen one has a ✓.
   The screen you split keeps area **1**.
3. **Split display**. The new screens start in about a minute and show **claim codes** — link them in **Screens** and
   give each a playlist.

- A layout that would give the media player more than **4 screens** in total is greyed out, with the reason. (To split
  a TV into four on a media player that also runs a monitor, disable the monitor's screen first.)
- **Four (2 × 2)** uses the display's **4K** mode when it has one, so each quarter is full HD. The other layouts keep
  HD, so content is shown smaller in each part.
- A split display can't be rotated, and its parts can't be disabled one by one: use **⊟ Merge back to one screen…**.
  Merging stops the other screens on that display; they keep their pairing and playlist for the next split.
- Split screens are also handy for trying out several screens on one monitor.

Browser-played screens have no media player, so they have no Screen layout.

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
  **Screenshot** shows what is on the screen right now — taken on the screen itself, videos and embedded pages
  included (media player software 1.5.0 or later). Under the picture it says how it was taken; **⚠ Re-drawn by the
  player** means the screen couldn't take it (an older media player, or a screen playing in an ordinary browser), so
  videos and embedded pages may be missing. **Full size** enlarges it; **Download** saves it as a picture.

## Recent screenshots

Switch on **Keep recent screenshots (7 days)** in the screen's settings (media player software 1.6.0 or later), and
the screen keeps a picture of each template as it plays — at most one an hour per template, and even while it is
offline (they arrive when it reconnects). The dashboard's **Recent screenshots** card shows the latest three; click one
to see it full size. **Browse all** opens every picture of the last 7 days, day by day: pick a day, the pictures are
grouped by hour (newest first), **All templates** narrows them to one template, and in the full-size view ‹ › (or the
arrow keys) step through the day; **Open** shows the picture in a new tab to save it. Clicking an hour on the availability strip shows the pictures taken in that hour. Pictures are
deleted after 7 days, and only your screen's admins can see them.
- **Diagnostics**: **Debug** shows a technical panel on the screen itself; **Emit** sends an update to this page on
  every template change.
- **Reset & sign out**: clear the player's stored data, clear its automatic sign-in, or sign it out. Each one asks first.
- **Media player** (media players only; **admins and superadmins**):

| Button | What it does | The screen |
|--------|--------------|------------|
| **Rotate screen…** | Landscape, Portrait (left or right) or upside down. Also from **Change…** next to Orientation | blank for about 20 s |
| **Restart screen** | Restarts this screen's player (its browser on the media player) | blank for about 20 s |
| **Restart media player** | Restarts the whole media player — every screen on it | dark for about a minute, then back by itself |
| **Forget Wi-Fi…** | Removes the saved Wi-Fi networks. **Only while the screen is on Ethernet**, so it can't take a screen offline | keeps playing on the cable |
| **Update software…** | Installs the newest media player software over the internet. Available when the dashboard shows **Update available** next to the media player version | keeps playing |

Each button asks before it acts, and the media player's answer appears as a notification (e.g. "Restart: Kiosk service
restarting" — wording from the media player software).

**Screens on a media player that runs several screens** (Docker, some Ubuntu PCs) — with media player software 1.3.0 or later:

| Button | What it does |
|--------|--------------|
| **Add screen…** | Starts another screen on a TV or monitor that is connected to the media player but not used yet. The new screen shows a claim code — link it in **Screens** |
| **Disable this screen…** | Switches this screen off (its TV or monitor goes to standby). It keeps its pairing and playlist, so **Add screen** on the same connection brings it back — a disabled screen's dashboard links to another screen of the media player to do that from. The media player's only screen can't be disabled |
| **Rotate screen…** | Rotates this screen (it restarts, about 20 s). Not on a split display |
| **Restart media player** | Restarts the whole media player — **every screen on it** goes dark for about a minute |
| **Update software…** | Updates the media player — every screen on it restarts once |

The result appears under the buttons (for example *screen2 added on HDMI-1*). Before 1.3.0 only **Restart screen** and
**Update software…** are available on these screens.

!!! info "Updating a media player"
    When new media player software is released, **System Health** shows **Update available** next to the software version.
    **Update software…** shows what is new and asks before it starts. Progress appears under the Media player buttons
    (for example *Downloading…*, then *Updated 1.2.0 → 1.2.1*), and the result is added to **Screen events**. The
    screen keeps playing while the media player updates. If the new version doesn't start properly, the media player goes back to
    the previous one by itself within about 2 minutes, and Screen events shows *update failed — rolled back*.
    Media players with software older than 1.2.0 need one update by your installer before this button works.

    If **Update software…** ends with *No answer from the media player*, the screen is still showing an older page of the
    player: use **Player → Reload** on its dashboard, then try again. (This happens once, on screens that kept
    running through a PlayVisual update.)

!!! warning "Forget Wi-Fi"
    After forgetting Wi-Fi, the screen only has its cable. If the cable is unplugged later, the media player opens its **Wi-Fi
    setup hotspot** the next time it starts, so that someone on site can connect it again.

---

## Proof of play

What the screen played and for how long — your proof for customers and advertisers. Every screen records each template
it shows **while it plays, also when it's offline**, and sends the records when it's back online; nothing is lost and
nothing is counted twice.

- **Period:** Today, 7 days, 30 days, This month, or **Dates…** for your own range.
- **Group by:** Day, Week or Month.
- **Totals:** time played and times shown for the period — and, when it happened, time the **display was in standby**
  (reported by the TV over HDMI-CEC; not counted as played) and time the screen was **blanked** (kill switch).
- **Per period:** a bar for the time played, then each playlist and template — times shown, time on screen and its
  share of the period.
- **⇩ CSV** downloads the report as a spreadsheet.

Days follow the screen's own time zone. Records are kept 90 days and the daily totals 2 years.

---

## Notifications and Screen events

**Notifications** lists the messages the screen has sent while the page is open. Filter them with **All**,
**Template changes** or **Errors**.

**Screen events** is the screen's history, kept for **90 days**, newest first:

| Icon | Event |
|------|-------|
| ⚙ | A media player action: who asked, and the answer (**✓ done**, **✕ refused**, **waiting…**, or **no answer**) |
| 📺 | The TV went to standby, was switched on, changed input, or came back to PlayVisual |
| 🖥 | A display was plugged in, unplugged or swapped |
| ⏻ | The screen was offline, e.g. "Offline 34 min (09:40–10:14)" |
| ⚠ / ✓ | A media player problem started or was fixed (e.g. the media player service stopped answering, throttling) |
| ⬆ | The media player software was updated (e.g. 1.1.9 → 1.1.10) |
| ⬛ | The screen was blanked or restored, by whom and why |
| ▶ | A different playlist was assigned, and by whom |
| 📶 | The network changed: switched between cable and Wi-Fi, lost internet access (after 2 minutes without it) or got it back, or the Wi-Fi signal became weak / good again |

Screen events update by themselves while the page is open. Moderators can see them, but can't use the media player buttons.

---

## Further reading

- [Managing Screens](devices.md)
- [Media player Setup](../player-setup/kiosk.md)
- [Troubleshooting](../player-setup/troubleshooting.md)
