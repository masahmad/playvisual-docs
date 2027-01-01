# Google Sheets

Many widgets (tables, tickers, carousels, charts, clocks and more) can take their content from a **Google Sheet**
instead of typing it into the widget. Edit the sheet, and the screens playing it update.

---

## How it works

- Each client gets **its own Google spreadsheet**, set up by PlayVisual and shared with the client's **admins and
  moderators** so they can edit it. A client can have up to three spreadsheets.
- To edit a spreadsheet, a person needs a **Google account for their email address**. It doesn't have to be Gmail:
  a work email can be made a Google account ([how](https://support.google.com/accounts/answer/27441)).
- A spreadsheet has **tabs**. Each widget reads one tab, so one spreadsheet can feed many widgets: a stock list on
  one tab, a menu on another, opening times on a third.
- When someone edits a tab, the screens showing it **update within a few seconds** (once live updates are switched
  on, see below).

---

## Getting a spreadsheet for a client

1. Open the client (**Clients** → the client).
2. Click **Request SA to setup GSheet**. Your Superadmin is notified.
3. The Superadmin creates the spreadsheet. It's shared with the client's admins and moderators, and each admin gets
   an email with a link to it. The message on screen says who can edit it, and who has **no Google account yet**.
4. **Switch on live updates once:** open the spreadsheet, wait for the **PlayVisual** menu to appear in the menu
   bar, and click **PlayVisual → Enable Live Updates**. Google asks for permission the first time; allow it.
5. Optional check: **PlayVisual → Test Live Updates** shows whether PlayVisual received the update.

Superadmins provision from the client page (**Auto-Provision GSheet**) or from the dashboard list **Clients Pending
GSheet Setup**.

---

## Using a sheet in a widget

1. In the playlist editor, select the widget and open its settings (Form View).
2. Switch **Google Sheet** to **Enabled**.
3. Choose a tab in **Select Sheet**. Tabs made for this widget type are listed first (**For this widget**).
4. PlayVisual checks the tab's first row against the columns the widget expects:
    - a green tick: the columns match;
    - a warning: some optional columns are missing;
    - a red cross: a required column is missing, so the widget can't show the data correctly.
5. Save the playlist.

**Don't have a suitable tab yet?** Click **Create Sample Sheet**: PlayVisual adds a new tab to the client's
spreadsheet with the right column headings and example rows for this widget, and selects it. Replace the examples
with your own content. **Open sheet** takes you straight to the tab in Google Sheets.

Tabs added to the spreadsheet in Google Sheets appear in PlayVisual after the Superadmin clicks **Sync New Tabs** on
the client page.

---

## Managing sheets

The **gSheets** tab in the playlist editor (and the **Google Sheets** page) lists each client's spreadsheets and tabs:

- **Usage:** how many widgets use each tab, and which playlists they are in. Unused tabs are marked **Unused**.
- **Live updates** for each spreadsheet (hover for what to do):
    - **⚡ Live · 5 min ago** — live updates work;
    - **⚠ Old script** — the spreadsheet still has an older PlayVisual script: ask your Superadmin to update it;
    - **Live updates: off** — not switched on yet: open the spreadsheet → **PlayVisual → Enable Live Updates**.
- **Remove** an unused tab from PlayVisual's list (the tab itself stays in Google Sheets).
- **Share with people:** shows who can edit the spreadsheet. Admins and moderators of the client get access
  automatically once their email address is verified, and lose it when they're removed from the client. Each person
  shows one of:
    - **Can edit**;
    - **No Google account yet** — they need a Google account for that email address. PlayVisual checks again every
      day; click **Check again** once they've made one. Until then, their admin updates the sheet for them;
    - **Email not verified** — they get access once it's verified;
    - **Removed by an admin** — click **Share again** to give access back.

---

## How quickly changes appear

| Change | Reaches the screens |
|---|---|
| You edit a cell, with live updates switched on | within a few seconds |
| Live updates not switched on for that spreadsheet | within about 15 minutes |
| A value that changes **by itself** through a formula (for example `GOOGLEFINANCE` prices, `IMPORTRANGE`, `IMPORTDATA`, `NOW()`) | within about 2–4 minutes: PlayVisual spots these tabs itself and re-reads them every 2 minutes (marked **↻ every 2 min** in the gSheets tab) |

Screens keep playing while this happens; the new content appears without a page reload.

---

## Troubleshooting

| Problem | What to check |
|---|---|
| The widget is empty | A tab is selected in **Select Sheet**; the tab's first row has the column names the widget expects (see the check in step 4); the tab isn't empty |
| Google is briefly unreachable | Screens keep showing the last data they had (for up to a day) and pick up the sheet again as soon as Google answers. If a spreadsheet is **unshared** or a tab **deleted**, its widgets do go empty — that's deliberate |
| Edits take minutes to appear | The spreadsheet's **Live updates** status in the gSheets tab; then **PlayVisual → Test Live Updates** in the spreadsheet. If the **PlayVisual** menu is missing, reload the spreadsheet |
| Prices or other formula values are slow to change | Up to a few minutes is expected (see the table above). A tab marked **↻ every 2 min** is being refreshed; a new tab is checked within a day |
| A new tab isn't in **Select Sheet** | Ask your Superadmin to click **Sync New Tabs** on the client page |
| Someone can't open the spreadsheet | Check their status under **Share with people**. **No Google account yet**: they need a Google account for the email address PlayVisual has for them (it doesn't have to be Gmail), then **Check again** |
