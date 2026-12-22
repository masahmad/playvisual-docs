# Media player Setup (Pi / Ubuntu)

The **PlayVisual media player software** turns a Raspberry Pi or an Ubuntu PC into a **media player**: it starts straight into the
Player, runs unattended, recovers from crashes, and reports its health to PlayVisual.

!!! note "Who installs media players"
    Media players are prepared by **PlayVisual** (or your installer) from a released version of the media player software. This page explains what
    you need, what the media player does, and the settings you can change yourself.

---

## Raspberry Pi (Pi 4 or Pi 5)

### What you need

- **Raspberry Pi 4** (2 GB RAM or more) or **Raspberry Pi 5** (4 GB+ recommended)
- The **official power supply**: Pi 5 = 27 W USB-C (5 V / 5 A). A weaker supply makes the media player report
  **throttling** (under-voltage).
- microSD card, 16 GB or larger
- **micro-HDMI → HDMI** cable, plugged into the port **nearest the power socket** (HDMI 0)
- **Ethernet** (recommended) or Wi-Fi
- On a Pi 5: the active cooler or a case with a fan

### What gets installed

Raspberry Pi OS **Lite** (64-bit) with a minimal display stack: Chromium full-screen (no address bar, no cursor),
a PlayVisual boot splash, and a small **media player service** that registers the screen, keeps it signed in, and reports its
health. The media player:

- starts the Player on boot and **restarts it automatically** if the browser stops
- shows a **claim code** on its first start; approve it in **Screens** (see [Registering a Screen](registering.md))
- reports temperature, CPU, memory, network, the connected display and the **TV's status**

---

## Ubuntu PC / Intel NUC

On an Ubuntu PC, the media player runs in **Docker**: one container per screen, so one PC can drive several screens. The
screen layout (which HDMI output, resolution, position and rotation) is set on the PC itself, in
`/etc/playv/displays.conf`.

---

## TV status (HDMI-CEC)

Most TVs can report over HDMI whether they are **on**, in **standby**, or showing **another input** (HDMI-CEC). The
media player uses this to show **TV in standby** or **TV on another input** on the [Screen Dashboard](../admin-guide/screen-dashboard.md)
and in its Screen events.

Turn it on in the TV's settings. It has a brand name:

| TV | Setting |
|----|---------|
| LG | **SIMPLINK (HDMI-CEC)** |
| Samsung | **Anynet+ (HDMI-CEC)** |
| Sony | **Bravia Sync** / Control for HDMI |
| Philips | **EasyLink** |
| Panasonic | **VIERA Link** |

Computer monitors don't support CEC: the dashboard shows **no CEC (monitor)**. Ubuntu PCs usually have no CEC either.

---

## Wi-Fi and Ethernet

- **Ethernet is preferred.** If a screen has both, it uses the cable and keeps Wi-Fi as a **standby** (shown as
  **Ethernet · Wi-Fi standby**). Nothing needs changing.
- **Setting up Wi-Fi:** a media player with no network opens its own **Wi-Fi setup hotspot** when it starts. Join it from a
  phone and choose the network.
- **Removing Wi-Fi:** use **Forget Wi-Fi…** on the screen's dashboard (only while the screen is on Ethernet).

---

## Settings you can change remotely

From the screen's dashboard → **Remote Controls → Media player** (admins and superadmins):

- **Rotate screen…**: Landscape, Portrait (left or right), or upside down
- **Restart screen** and **Restart media player**
- **Forget Wi-Fi…**
- **Update software…**: installs the newest media player software when **Update available** is shown (media player software 1.2.0 and later)

See [The Screen Dashboard](../admin-guide/screen-dashboard.md#remote-controls). On a Docker media player (media player software 1.3.0 and later) you
can also **add a screen** on a newly connected TV, **disable** a screen, **rotate** it and **restart the media player**; an
update rebuilds the media player, so every screen on it restarts once.

---

## For installers: the configuration file (Pi)

The media player's settings are in `/etc/kiosk/kiosk.conf` (start page, rotation, player address). Prefer the dashboard's
**Rotate screen…**. If you edit the file by hand, restart the display afterwards:

```bash
sudo systemctl restart kiosk.service
```

The media player's management service is `kiosk-server.service`.

---

## Further reading

- [Registering a Screen](registering.md)
- [The Screen Dashboard](../admin-guide/screen-dashboard.md)
- [Troubleshooting](troubleshooting.md)
