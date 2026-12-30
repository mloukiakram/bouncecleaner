# bouncecleaner (Domain Cleaner)

A single-file browser tool for cleaning bounced domains out of a server/domain inventory. Everything runs client-side in `index.html` — no backend and no build step.

## What it does

- Maintains a list of servers (label, hostname/IP and category) and the domains assigned to each one, persisted in the browser.
- Paste or upload a list of bounced domains and remove the matching domains from the inventory in bulk.
- Search and sort the inventory, and see server/domain counts at a glance.
- Import and export the inventory as JSON, and export the current server/domain list for use elsewhere.
- Keeps a history of cleaning runs, with undo/redo for edits.
- Light/dark theme toggle.

## Run

Open `index.html` in a browser, or use the GitHub Pages deployment for this repository. Data is stored locally in your browser (localStorage), so export a JSON backup before switching machines.

## Notes

Internal operations utility for day-to-day bounce/domain hygiene work.
