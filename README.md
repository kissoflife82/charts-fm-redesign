# Charts.fm redesign

An accessible, chart-magazine-style prototype of [Charts.fm](https://charts.b7kp.com), the site that turns Last.fm scrobbles into weekly charts.

One static page (`index.html`) with four views:

- **Weekly chart**: artists, albums and tracks with plain-language columns, movement shown with arrows and words (not colour alone), filters, search, and an expandable row with chart history, chart runs and chart points.
- **Weekly stats**: the week's lead story, key numbers, movers, a 2026 points race, debuts and re-entries, long runners and listening by day.
- **Live**: the current week's chart forming in real time, with a countdown, the race for #1, plays needed to move up, pace projections, a watchlist and a pause button.
- **Records**: most weeks at #1, perfect all-kills and most chart points.

Plus artist pages (select any artist name), "Copy as text" for sharing a chart, and a settings dialog that asks before rebuilding charts.

## Chart points

Each week on the chart earns 41 minus the position (#2 = 39, #40 = 1). A week at #1 earns 40 plus a 10-point bonus. Points add up over every week on the chart.

## Data

Sample data only. Week 280 artists, albums, drop-outs and records come from screenshots of a real account. The tracks chart, listening figures, chart histories before week 280 and the Live page are illustrative.

## Deploy

GitHub Pages deploys `main` automatically through `.github/workflows/pages.yml`. In the repository, open **Settings → Pages** and set **Source** to **GitHub Actions**.
