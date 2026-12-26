# Managing Screens

A **screen** is what plays one of your playlists on a display (a TV, monitor or LED panel). Most screens run on a
**media player** (a Raspberry Pi or a small PC); a screen can also play in a browser.

---

## How screens connect

1. A **media player** (a Raspberry Pi or a small PC) is connected to the display
2. On first launch the player generates a unique **claim code** and shows it on screen
3. An Admin approves the screen in the dashboard and assigns a playlist
4. The player receives the playlist and begins playing

---

## Approving a pending screen

1. Go to **Screens** (the TV icon) in the top navbar
2. Click the **Pending** tab (or look for the pending count badge)
3. Find the screen — it shows the code displayed on screen, plus a timestamp
4. Click **Approve**
5. Set the screen **name**, **location** (optional) and **playlist**
6. Click **Save**

The screen starts playing immediately.

---

## Viewing and managing active screens

The **Screens** list shows all approved screens:

| Column | Description |
|--------|-------------|
| Name | Friendly name set at approval |
| Location | Optional location label |
| Playlist | Currently assigned playlist |
| Last seen | Timestamp of last successful ping |
| Status | Online / Offline |

Next to the filters, **Updated 21:04 ⟳** shows when the list was last loaded. Lists update by themselves when
something changes, but if a list ever looks out of date, click **⟳** to load it again. The **Playlists**, **Users**
and **Clients** lists have the same button.

---

## A screen's dashboard

Click a screen's **Dashboard** button to see everything about it: online state, live metrics, hardware and display
(including whether the TV is on), network, what's playing, remote controls (restart, reboot, rotate, …) and its
history of events. See [The Screen Dashboard](screen-dashboard.md).

---

## Health cards on your home page

Keep an eye on your most important screens from the home page: click the **health card** icon next to a screen in the
list (**Show a health card on my home page**). Click it again to remove it. You can pin up to **6** screens
(superadmins 12). See [Dashboard Overview](../getting-started/dashboard.md#health-cards).

---

## What plays each screen

A small picture beside each screen's name in the list shows what plays it (hover over it for details):

| Picture | Meaning |
|---------|---------|
| A **raspberry** with **4** or **5** | Played by a **Raspberry Pi 4 / 5** media player. Hover to see its details |
| A low, wide **dark box** | Played by a **mini PC** media player (it can run several screens) |
| A blue **globe** | Played in a browser — from a **browser link**, or a browser signed in with a username and password (the older way) |
| The hardware **greyed with a red line** | Its media player was **revoked** — link it again, or use a browser link |
| A **dashed outline with ?** | **Not set up** yet — nothing plays it |

The same picture, larger and with its name (e.g. *Raspberry Pi 5 · software 1.2.4*), is at the top of each
[screen's dashboard](screen-dashboard.md).

A revoked media player shows its picture faded with a red line; a screen nothing plays yet shows a dashed **?**.

Each row's buttons: **▶** preview its playlist, **☰** go to its playlist, the bars open its
[dashboard](screen-dashboard.md), and the bin deletes the screen. Deleting a screen also removes it from every admin's
home page.

The edit form has the screen's **name**, **location**, **client**, **playlist** and **check-in interval** (chosen from a
list — how often it checks for changes if its live connection drops). Each client's preview screen is made automatically
with the client, and every screen records what it plays — see [Proof of play](screen-dashboard.md#proof-of-play). **Keep recent screenshots (7 days)** makes a media player keep a picture of each template as it plays — see
[Recent screenshots](screen-dashboard.md#recent-screenshots). The **owner** (the screen's sign-in account) appears only for screens played in a browser with a sign-in.

When you edit a screen, the panels on the right (**Health card**, **Monitoring**, **Browser link**, **Kill switch**,
**Hardware / provisioning**) start folded, each with its state in the header — click a header to open it.

---

## Playing a screen in a browser

A screen doesn't need a media player: click the screen, and in the **Browser link** box click **Create link**. Open the link
in any browser and it plays the screen. See [Playing a Screen in a Browser](../player-setup/browser-link.md).

---

## Screens that are off on purpose: Monitoring

Some screens are meant to be offline: a spare, a test screen, or a shop closed for refurbishment. Tell PlayVisual,
so they aren't reported as having stopped:

1. Click the screen in the list
2. In the **Monitoring** box, choose:
    - **Monitored** (the normal setting): PlayVisual expects it to be online
    - **Paused until a date**: for example while a site is closed. It goes back to Monitored by itself after that day
    - **Not monitored**: spares and test screens
3. Give a short reason (required for Paused and Not monitored) and click **Save**

The list shows **Not monitored** or **Paused until …** next to the screen's name. This changes nothing on the screen
itself: it keeps showing its playlist whenever it is on. Admins can change it; moderators can't.

!!! note
    The **Active** tick box that used to be on this page did nothing and has been removed.

---

## Reassigning a playlist

1. Find the screen in the list
2. Click the edit icon
3. Change the **Playlist** field
4. Click **Save**

Or use **Change playlist** on the screen's dashboard. The screen switches within seconds, and the change appears in
its **Screen events** with your name.

---

## Refreshing, restarting or rebooting a screen

Open the screen's dashboard → **Remote Controls**:

- **Player → Reload** reloads the player page (the quickest fix for most display problems)
- **Media player → Restart screen** restarts this screen's player (about 20 s blank)
- **Media player → Restart media player** restarts the whole media player — every screen on it (about a minute)

The **Media player** buttons are for admins and superadmins. See [The Screen Dashboard](screen-dashboard.md#remote-controls).

---

## Deleting a screen

Click the delete icon. The player continues running but will no longer receive updates and will show a "screen not found" error on the next check-in.

---

## Further reading

- [The Screen Dashboard](screen-dashboard.md)
- [Media player Setup (Pi / Ubuntu)](../player-setup/kiosk.md)
- [Registering a Screen](../player-setup/registering.md)
- [Troubleshooting](../player-setup/troubleshooting.md)
