# L'Atelier des Trois

A single-page planner for a small wedding catering and reception team. It keeps the three things the team needs in one place: the **calendar** of weddings, the **money** coming in and going out, and the **to-do list** of things to prepare.

The interface is in French and the currency is the Tunisian dinar (DT).

## Features

### Calendar
- Monthly calendar (weeks start on Monday) with a dot on every day that has a wedding.
- Click a day to see its weddings; the selected day is remembered between visits.
- Add a wedding with: date, couple's names, venue and number of guests.
- "Prochains mariages" lists the next 6 upcoming weddings.
- Delete a wedding from the selected day's list.

### Money (Argent)
- Three live totals: money received, money spent, and the balance.
- Add a movement: type (income or expense), amount in DT, label (deposit, caterer, flowers...), date, and an optional wedding it belongs to.
- Movements are listed from newest to oldest and can be deleted.

### To prepare (À prévoir)
- Checklist for equipment and tasks, optionally linked to a wedding.
- Tick items off (they are struck through) or delete them.

## Getting started

1. Download the HTML file (`altier.html`; you may want to rename it to `index.html` or `atelier.html`).
2. Open it in a modern browser (Chrome, Edge, Firefox, Safari). No installation, build step or server needed.
3. Add your first wedding with **+ Ajouter un mariage**.

An internet connection is only needed to load the Google Fonts (Fraunces, Work Sans, DM Mono). Without it, the app still works with fallback fonts.

## Data storage

- All data stays in the browser's `localStorage` (keys `atelier_events`, `atelier_budget`, `atelier_needs`, `atelier_selectedDay`). Nothing is sent to a server.
- If the page runs in an environment that provides `window.storage`, that is used instead.
- Data is **per browser and per device**. The three team members will not automatically see each other's entries; if you need real sharing, the app would need a backend or a shared hosted database.
- Clearing browser data or using a private window erases everything. There is currently no export/backup feature, and deletions have no confirmation or undo.

## Tech notes

- Plain HTML, CSS and vanilla JavaScript in one file; no libraries.
- All user text is HTML-escaped before display.
- Respects `prefers-reduced-motion` and adapts to phone screens.

## Ideas for next steps

- JSON backup/export and import.
- Confirmation before deleting.
- Edit existing weddings and movements.
- Per-wedding totals (income vs. expenses).
- Shared storage so the whole team sees the same data.

## License

No license has been specified. Add a `LICENSE` file if you plan to share or sell the project.
