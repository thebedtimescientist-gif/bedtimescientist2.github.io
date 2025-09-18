# Bedtime Scientist — Clean Start
A small static site that updates itself from your podcast RSS.

## What you edit
- Text in the HTML pages if you want copy tweaks
- Episodes are auto-updated: `episodes-data/episodes.json`

## Setup
1) Repo Settings → Secrets and variables → Actions → Variables → add `FEED_URL` with your RSS (e.g. `https://feeds.buzzsprout.com/XXXXX.rss`)
2) Actions → run "Update episodes from RSS" once
3) Enable hosting (GitHub Pages or Cloudflare Pages)

## Files
index.html, episodes.html, episode.html, about.html,
assets/site.css, js/site.js,
scripts/update-from-rss.js, .github/workflows/update-rss.yml,
assets/logo.svg, assets/favicon.svg
