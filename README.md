# Tech Earnings Calendar · 2026 Q2

A pure static HTML/JS website to browse, categorize, tag, and manage tech stock earnings events.

## Data Source
- Original: `~/Desktop/Calandar Evts-202604-202606.xlsx` (Apr–Jun 2026)
- Parsed: **854 events** across US-market + Other sheets
- Auto-classified: **704 Tech** / 150 Other sectors

## Files
- `index.html` — single-page app
- `data.js` — seed event data (854 events)
- `README.md` — this file

## Features

### Categorize
- **Auto sector**: Tech / Financial / Energy / Healthcare / Auto / Consumer / Real Estate / Other (keyword-based from Name + Ticker)
- **Auto region**: US / CN / HK / TW / JP / KR / EU / CA / AU / Other (parsed from ticker suffix)
- **Event type**: ER (Earnings Release) / EC (Earnings Call)
- **Status**: C (Confirmed) / T (Tentative) / E (Estimated)

### Tag
- Add custom comma-separated tags per event (e.g. `AI, priority, watchlist-Q2`)
- Tag chips auto-appear in sidebar filter panel

### Self-Adjust (Filter & Sort)
- Quick filters: Upcoming / Watched / This Week / Mega Cap
- Sidebar facets: Sector · Region · Event · Status · Tags (counts shown)
- Date range picker
- Full-text search (company/ticker/description/tags)
- Sort by Date / Name / Ticker / Sector (asc/desc)
- Column-header sort in list view

### Manage (CRUD)
- **Add**: `+ Add Event` button opens form
- **Edit**: pencil icon / detail panel
- **Delete**: trash icon / detail panel
- **Watch** (⭐): star icon toggles watchlist flag
- **Reset**: restore original seed data (wipes edits/tags/notes)
- **Export**: download filtered events as CSV

### Views
- **List** — sortable table with badges, tags, inline actions
- **Calendar** — monthly grid with event chips (click to open detail), prev/next/today nav

### Persistence
All changes saved to `localStorage` under key `techEarnings.v1`. No backend required.

## Run
Open `index.html` in a browser:
```
open "/Users/ny/Desktop/Claude Code/Tech-Earnings-Calendar/index.html"
```

## Default View
Loads with **Sector: Tech** filter active. Click the Tech chip to see all sectors, or use sidebar to refine further.

## Deploy (optional)
Same pattern as 1024-collection — push to GitHub, auto-deploy on Vercel. No build step.
