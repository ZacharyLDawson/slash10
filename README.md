# /10 (slash10)

<p align="center">
  <img src="logo.svg" alt="/10 — slash10" width="402" />
</p>

Rate your favourite albums, compare rankings and create shareable videos and images — directly in your browser.

**[Open stable website](https://slash10app.github.io/)** · [Experimental preview](https://slash10-experimental.pages.dev/)

## Features

- **Album search:** Apple Music / iTunes and Deezer, artist discographies, popularity-based results, duplicate filtering, pagination, manual entry and custom cover art.
- **Track ratings:** 0–10 or 0–5 scales, 0.1 or 0.5 increments, sliders, direct score entry, live averages and colour-coded rankings. Purple is reserved for perfect scores.
- **Record room:** Explore your saved rankings in a 3D listening room, inspect and rearrange album sleeves across four walls, and play track previews on the turntable. Supports mouse and touch controls.
- **Interactive vinyl:** Spinning record with detailed grooves, draggable tonearm and track previews.
- **Audio editing:** Loop a preview or upload audio, adjust the waveform, playback position, clip boundaries and independent fades.
- **Ranking exports:** Animated videos targeting 60 fps (MP4 / WebM) and PNG photos, from 720p to 4K, with 16:9, 4:3, 9:16 TikTok and 1:1 formats. Long tracklists split into two columns. Choose from nine styles including Bubbles and Typography First with coloured scores, adjust cover blur, and toggle black track backgrounds and spinning vinyl.
- **Album comparisons:** Side-by-side album and track scores, a zoomable and pannable collection explorer with desktop and mobile controls, statistics, sorting and customisable PNG exports with optional statistics.
- **Taste Map** — Explore your saved albums by genre, artist, rating or year, focus on one artist, discover unrated releases and export your map.
- **Discography rankings:** Rank an artist's albums from your collection, discover unrated releases with session caching, switch between /10 and /5, and export custom discography photos.
- **Sharing:** Preview, download or create share links for exports, with social embeds, estimated file sizes and adaptive video compression.
- **My rankings:** Google or email sign-in, cloud synchronisation, favourites, search, sorting, highest-rated albums and tracks, and rating distributions.
- **Social profiles:** Unique account-linked usernames, private or public profiles, exact username lookup, shareable profile links, opt-in album sharing, approved follows, new-ranking following activity, mutual music taste comparison, blocking and reporting.
- **Personalisation:** Dark (default), light and system themes, rating and export defaults, optional automatic saving, animated save notifications, reduced motion and unfinished ranking recovery.
- **Interface:** Responsive terminal-style design, animated contextual navigation, odometer scores, smooth collection sorting and custom deletion confirmations (Shift + click to bypass).

## Usage

1. Search for an album or enter it manually.
2. Rate the tracks and optionally customise the soundtrack.
3. Choose your export settings, then generate, preview, download or share your ranking.
4. Sign in to sync your collection, compare albums and explore artist discographies.
5. Open Record Room from My Rankings to browse, arrange and listen to your collection.
6. Choose a username to set up your account profile, then select which albums to share and manage privacy and follow requests.

## Technology

Single-page HTML, CSS and JavaScript with Canvas, Web Audio, WebCodecs and MediaRecorder; Supabase authentication and database; Cloudflare Workers and KV for sharing; hosted on GitHub Pages. No frontend build step required.

[Privacy Policy](https://slash10app.github.io/privacy.html)
