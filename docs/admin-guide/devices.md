# Managing Devices

Devices are the display screens that run the PlayVisual player and show your playlists.

---

## How devices connect

1. The PlayVisual **Player app** is installed on the display device (a Raspberry Pi, Ubuntu PC, or Kiosk)
2. On first launch the player generates a unique **device code** and shows it on screen
3. An Admin approves the device in the dashboard and assigns a playlist
4. The player receives the playlist and begins playing

---

## Approving a pending device

1. Go to **Devices** in the top navbar
2. Click the **Pending** tab (or look for the pending count badge)
3. Find the device — it shows the code displayed on screen, plus a timestamp
4. Click **Approve**
5. Set the device **name**, **location** (optional) and **playlist**
6. Click **Save**

The device starts playing immediately.

---

## Viewing and managing active devices

The **Devices** list shows all approved devices:

| Column | Description |
|--------|-------------|
| Name | Friendly name set at approval |
| Location | Optional location label |
| Playlist | Currently assigned playlist |
| Last seen | Timestamp of last successful ping |
| Status | Online / Offline |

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

A small letter beside each screen's icon in the list shows what plays it (hover over it for details):

| Letter | Meaning |
|--------|---------|
| **K** | A **kiosk** (physical player). Hover to see its hardware |
| **B** | A **browser link** — played in a browser, no kiosk |
| **S** | A browser signed in with a username and password (the older way) |
| **R** | Its kiosk was **revoked** — link it again, or use a browser link |
| **?** | **Not set up** yet — nothing plays it |

In the **Provisioning** column, a green **✓** means the screen's kiosk is approved.

---

## Playing a screen in a browser

A screen doesn't need a kiosk: click the screen, and in the **Browser link** box click **Create link**. Open the link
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

1. Find the device in the list
2. Click the edit icon
3. Change the **Playlist** field
4. Click **Save**

Or use **Change playlist** on the screen's dashboard. The screen switches within seconds, and the change appears in
its **Screen events** with your name.

---

## Refreshing, restarting or rebooting a screen

Open the screen's dashboard → **Remote Controls**:

- **Player → Reload** reloads the player page (the quickest fix for most display problems)
- **Kiosk → Restart kiosk** restarts the kiosk's browser (about 20 s blank)
- **Kiosk → Reboot** restarts the whole device (about a minute)

The **Kiosk** buttons are for admins and superadmins. See [The Screen Dashboard](screen-dashboard.md#remote-controls).

---

## Deleting a device

Click the delete icon. The player continues running but will no longer receive updates and will show a "device not found" error on the next check-in.

---

## Further reading

- [The Screen Dashboard](screen-dashboard.md)
- [Kiosk Setup (Pi / Ubuntu)](../player-setup/kiosk.md)
- [Registering a Device](../player-setup/registering.md)
- [Troubleshooting](../player-setup/troubleshooting.md)
