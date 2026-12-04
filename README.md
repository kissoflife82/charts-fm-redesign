# Charts.fm redesign

An accessible, chart-magazine-style prototype of [Charts.fm](https://charts.b7kp.com), the site that turns Last.fm scrobbles into weekly charts.

One static page (`index.html`) with four views:

- **Weekly chart**: artists, albums and tracks with plain-language columns, movement shown with arrows and words (not colour alone), filters, search, and an expandable row with chart history, chart runs and chart points.
- **Weekly stats**: the week's lead story, key numbers, movers, a 2026 points race, debuts and re-entries, long runners and listening by day.
- **Live**: the current week's chart forming in real time, with a countdown, the race for #1, plays needed to move up, pace projections, a watchlist and a pause button.
- **Records**: most weeks at #1, perfect all-kills and most chart points.

Plus artist pages (select any artist name), "Copy as text" for sharing a chart, and a settings dialog that asks before rebuilding charts.

## Connect Last.fm

The site opens with sample data. To load your own charts:

1. Create a free API key at <https://www.last.fm/api/account/create> (any app name; callback URL can be blank).
2. Open **Settings**, enter your Last.fm username and the API key, choose the week start day, start date and chart length, then **Save**.

The site calls the Last.fm API straight from your browser (`user.getWeeklyArtistChart`, `user.getWeeklyAlbumChart`, `user.getWeeklyTrackChart` for every week, `user.getRecentTracks` for daily listening and the Live page). It builds one week at a time with a progress bar, about three requests a week, and saves the result in your browser, so later visits only fetch new weeks. Your API key is stored only in your browser's local storage and is sent only to Last.fm; it is never committed to this repository.

Weekly stats show scrobbles, different tracks, artists played and new-to-you artists (counted from your start date). The Live page checks for new scrobbles once a minute while it is open.

## Chart points

Each week on the chart earns (chart length + 1) minus the position: on a top 40, #2 = 39 and #40 = 1. A week at #1 earns the chart length plus a 10-point bonus. Points add up over every week on the chart.

## Sample data

Without a Last.fm connection the site shows sample data: week 280 artists, albums, drop-outs and records come from screenshots of a real account; the tracks chart, listening figures, chart histories before week 280 and the Live page are illustrative.

## Deploy

GitHub Pages deploys `main` automatically through `.github/workflows/pages.yml`. In the repository, open **Settings → Pages** and set **Source** to **GitHub Actions**.
