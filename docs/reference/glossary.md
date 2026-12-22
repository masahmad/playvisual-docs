# Glossary

---

**Admin**
A user role with full control over a single client's playlists, screens, users and media. Cannot manage other clients.

**AI Studio**
The section of Media Studio for generating images and videos using AI providers.

**Claim code**
The short code a new screen shows on its display until it is linked to a client in **Screens**.

**Client**
An isolated organisation within PlayVisual. Each client has its own users, screens, playlists and media library.

**Client key**
A short unique identifier for a client (e.g. `acme-corp`). Used internally to scope data. Set once at client creation and cannot be changed.

**componentConfig**
The JSON object stored on a widget that holds its content settings (text, numbers, data, toggles).

**componentCustomStyle**
The JSON object stored on a widget that holds its position, dimensions and CSS overrides as set in Design View.

**componentType**
The internal string identifier for a widget type (e.g. `digitalclock`, `barchart`, `cinemacarousel`). Lowercase, no hyphens.

**Credit**
The unit of consumption for AI generation. Each generation costs a number of credits depending on provider, quality and media type.

**Design View**
The drag-and-resize canvas editor for positioning and sizing widgets within a template.

**Display**
The physical TV, monitor or LED panel a screen plays on. The dashboard shows it by its model name (e.g. "LG TV SSCR2").

**Form View**
The primary configuration panel for a widget — a schema-driven form with conditional field visibility.

**Global Library**
A pool of media assets shared across all clients, managed by Superadmins.

**GSheet / Google Sheet**
A client's Google spreadsheet used as a widget's data source: each widget reads one tab, and screens update when the
sheet is edited. See [Google Sheets](../admin-guide/gsheet.md).

**Media player**
The physical box that runs one or more screens: a Raspberry Pi or a small PC, connected to the display(s).

**Media player software**
The PlayVisual software installed on a media player (also called playv-kiosk): it starts the screens, manages the displays and updates itself — "Update software…" on a screen's dashboard.

**Moderator**
A user role that can edit existing playlist content but cannot manage users, screens or client settings.

**Player**
The PlayVisual web app that plays a screen's playlist — on a media player, or in a browser (screen link).

**Playlist**
An ordered sequence of templates (slides) that a screen plays on loop.

**Preset**
A button in Form View that applies a pre-configured combination of settings in one click.

**Screen**
What plays a playlist on a display. Usually one screen per display; a media player can run several screens. A screen can also play in a browser (screen link).

**Socket.IO**
The real-time communication protocol used to push playlist updates from the API to connected players.

**Superadmin (SA)**
A platform-level administrator with access to all clients, AI provider configuration, credit allocation and the SA Dashboard.

**Template**
A single slide within a playlist, containing one or more widgets. Has a configured display duration.

**Widget**
An individual content block within a template (e.g. a clock, chart, image, ticker).

**Widget catalogue**
The full list of available widget types and their configuration schemas. See [Widget Catalogue](widget-catalogue.md).
