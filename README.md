# Hitmen Court Availability

Read-only, standalone court availability board for GitHub Pages. No build step, no server, no credentials in the repo.

## Use
Open `index.html` (or the GitHub Pages URL). Pick a day, filter by club:
Gorin Bellevue, Gorin Redmond, Gorin Tukwila, Amy Yee, Eastside TC.
Seed data are representative open windows checked Dec 29, 2026 1:26 AM PT;
exact slots change fast — confirm on the club site.

Booking windows: Amy Yee 1–6 days ahead, no same-day. Eastside TC max
2 days ahead. Tukwila prices per 30 min: weekday early $10.50, morning
$18.50, peak $26.50, late $16. ETC 75-min doubles from $14/person + tax.

## Tennis facilities map

Open `map.html` for an interactive Leaflet/OpenStreetMap map of 279
Seattle and Eastside indoor/outdoor tennis facilities from
`facilities.json`, with filters for indoor/outdoor, lighting, cost
(Free or paid by default, Free, Paid, or Private clubs), city and search. Clicking a dot or list item shows courts, hours, cost,
booking details and Google Maps directions.

## My club logins
Each user may enter their own club username/password. They are stored
**only in that browser tab's `sessionStorage`** — never sent to any
server, cleared when the tab closes, with a Clear button.

Honest limitation: a static page **cannot crawl club sites with your
credentials** — browsers block cross-site requests (CORS) and club
login walls. Instead, use the per-club "Open club site" links, sign in
there, and import availability below.

## Import format
Paste a JSON array; it is saved in your browser's `localStorage` only:

```json
[
  {"date":"2026-12-30","club":"Gorin Tukwila","courts":"Main 1–5",
   "windows":"6–9 AM, 8 PM–12 AM","notes":"peak $26.50/30min"}
]
```

Fields: `date` (YYYY-MM-DD), `club`, `courts`, `windows`, `notes`.
"Reset to seed data" restores the built-in snapshot.

## Publish on GitHub Pages
Repo Settings → Pages → Deploy from branch → `main` / root.
