# Techfest 2026 landing page (concept)

A concept landing page for Techfest, IIT Bombay (techfest.org). Plain HTML, CSS and JavaScript in one file. No libraries, no images, no 3D assets.

## What I noticed on the current site
The current site opens on a game-style screen with a single line of welcome text and very little readable information. This concept keeps one memorable moment and puts the information first: dates, a countdown, the competitions and how to register.

## Design idea
- Mumbai taxi yellow and black, with a checker strip, so the page feels like it belongs to the host city.
- One memorable element: a dot-matrix countdown in canvas (2D). The dots assemble on load and scatter away from your cursor or finger.
- A competition board with filters. Rows flip in when you filter, which shows what changed.
- Accessible: skip link, visible focus, semantic details/summary, live text countdown, reduced-motion respected.

## Files
- `index.html` (the whole page)

## Run it
Open `index.html` in a browser. To host it, push to GitHub and turn on Settings, Pages, Deploy from branch, main, / (root).

## Content and data
Competition names, prizes and dates come from public listings checked in November 2026. The countdown target is 15 December 2026, 9:00 IST, taken from the earliest finals date listed. Change `TARGET` at the top of the script when the official date is announced.
