# Playing a Screen in a Browser

You don't need a media player to run a screen. Any computer, smart TV browser or tablet that can
open a web page can play a screen's playlist from a **browser link** — no username or password to type.

Use it when a client doesn't want to invest in a physical player, for a temporary display, or to try PlayVisual out.
For permanent, unattended screens a [media player](kiosk.md) is still the most reliable choice: it starts by itself after a
power cut and can't be closed by accident.

---

## Create a browser link

1. Go to **Screens** and click the screen (create a new one first if you need to)
2. Find the **Browser link** box and click **Create link**, then confirm
3. The link appears **once** — click **Copy** and keep it somewhere safe

The link looks like `https://…/#/login?screenKey=…`. Open it in the browser on the display: it starts playing the
screen's playlist straight away. Make the browser full screen (usually **F11**).

!!! warning "Treat the link like a key"
    Anyone who has the link can watch that screen's content — nothing else, and they can't change anything. Share it
    only with the people who set up the display. If it gets into the wrong hands, create a new one (see below).

---

## What the browser remembers

The browser keeps the link, so it carries on playing after a reload or a restart of the browser — you don't need the
link again on that browser. Playlist changes, live sheet data and the kill switch reach it just like a media player.

---

## Replace or revoke a link

In the screen's **Browser link** box:

- **Create a new link** — the old link stops working at once, and a new one is shown (once)
- **Revoke** — the link stops working at once

A browser using a link that was replaced or revoked stops within a few seconds and shows *"This screen link no longer
works — ask your administrator for a new one."* Links don't expire otherwise.

---

## One player per screen

A screen is played either by a media player **or** from a browser link — not both. That keeps its online status, monitoring,
remote commands and reports about one player.

- A screen that a media player plays can't have a browser link. To show the same playlist in a browser too, **add another
  screen** (for example "Reception (browser)") with the same playlist, and create its link there. A playlist can play
  on any number of screens.
- If you later link a media player to a screen that has a browser link, the link is revoked and you're told.

The screens list shows what plays each screen — see [the Player letter](../admin-guide/devices.md#what-plays-each-screen).

---

## Who can do this

Admins can create and revoke browser links for their own clients' screens; superadmins for any screen. Moderators
can't.
