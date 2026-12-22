# Troubleshooting

---

## Screen shows "Waiting for registration"

The screen is not yet approved in the dashboard.

1. Note the **claim code** displayed on screen
2. Log into the admin dashboard
3. Go to **Screens → Pending** and approve the screen

---

## A browser shows "This screen link no longer works"

The screen's [browser link](browser-link.md) was revoked, or a new link was created for it (the old one stops at once).

1. Ask an admin for the screen's current link — or, as an admin, open the screen and click **Create a new link**
2. Open the new link in the browser

---

## Screen shows "Screen not found" or blank screen

The screen was deleted from the dashboard, or the claim code has expired.

- If deleted: the screen needs to be re-registered. Restart the Player to generate a new code
- If the code expired: restart the Player to generate a fresh code

---

## Display is not updating

Check these in order:

1. **Is the screen online?** — check the Screens list for "Last seen" time
2. **Is Socket.IO connected?** — look for a green connection indicator on the player
3. **Is the playlist correct?** — confirm the screen is assigned the right playlist in the dashboard
4. **Force refresh** — click the Refresh icon in the Screens list to send a reload command

If the screen is offline, the next update is delivered when it reconnects or on the next poll (every 4 minutes).

**After a PlayVisual update**, screens switch to the new version by themselves within a few minutes — they wait for
the current slide to finish, so nothing is cut off mid-slide. A screen without an internet connection updates once it
is back online. To update a screen straight away, use **Force refresh**.

---

## Player shows incorrect or stale content

1. Click **Refresh** on the screen in the dashboard to force a reload
2. If the issue persists, check the widget configuration in the playlist editor
3. For Google Sheet or live data widgets, check the data source is updating correctly

---

## Black screen or Chromium crash loop

First try the screen's dashboard → **Remote Controls**: **Player → Reload**, then **Media player → Restart media player**, then
**Media player → Restart media player**.

If you have SSH access to a Raspberry Pi media player:

```bash
# The display (Chromium) and the kiosk service
sudo systemctl status kiosk.service kiosk-server.service

# Logs
sudo journalctl -u kiosk.service -u kiosk-server.service -f

# Restart the display
sudo systemctl restart kiosk.service
```

Common causes:

- **Throttling**: the power supply is too weak or the Pi is too hot (the dashboard's **GPU & CPU** box says
  "under-voltage" or "throttled"). Use the official supply and a fan.
- **No display connected**: check the HDMI cable is in the port nearest the power socket
- No network when the media player starts: it shows its Wi-Fi setup hotspot, or a network message

---

## "No display connected"

The media player can't see a screen on any HDMI port. Check the cable at both ends, and that it's in the Pi's port **nearest
the power socket**. Plugging in or unplugging a display is recorded in the screen's **Screen events**.

---

## "TV in standby" or "TV on another input"

The TV itself is off (standby), or someone switched it to another input. Switch it back to the media player's input (e.g.
**HDMI 2**). The **Screen events** show when it happened. If the dashboard says **TV doesn't answer CEC**, turn on
HDMI-CEC in the TV's settings (see [Media player Setup](kiosk.md#tv-status-hdmi-cec)).

---

## "The media player service stopped answering"

The player is running, but the media player's own service isn't answering it. That means no health readings and no media player
buttons. It usually recovers by itself, and the **Screen events** show "answers again". If it doesn't, use
**Restart screen** or **Restart media player**.

---

## The screen was offline: when and for how long?

Open the screen's dashboard → **Notifications → Screen events**. Each gap appears as e.g. **Offline 34 min
(09:40–10:14)**. The **24-hour availability** bar at the top shows the same at a glance.

---

## Display is rotated / wrong resolution

**Rotation:** use the screen's dashboard → **Rotate screen…** (or **Change…** next to Orientation). On an Ubuntu PC running
Docker, rotation is set on the PC in `/etc/playv/displays.conf`.

**Resolution:** set it in the Raspberry Pi configuration or Ubuntu display settings, then reboot.

For forced resolution on Pi, add to `/boot/config.txt`:
```
hdmi_group=2
hdmi_mode=82  # 1920×1080 60Hz
```

---

## Contacting support

If you cannot resolve an issue, provide:

- Screen name and client
- Description of the problem and when it started
- Screenshot or photo of the screen if possible
- The screen's **Screen events** around that time (a screenshot is fine)
- If you have SSH access to a Pi: `sudo journalctl -u kiosk.service -u kiosk-server.service --since "1 hour ago"`
