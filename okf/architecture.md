---
type: Architecture
description: Structure and data flow of yt-playlist-stats.user.js.
tags: [userscript, youtube, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file, `yt-playlist-stats.user.js`, wrapped in an IIFE. It needs `Ytk` from
`@require yt-core-lib-1.4.0.js`; if `Ytk` is missing it logs an error and stops.

## Flow

1. `mount()` adds a **Stats** button via `Ytk.mountToolbar` when on a playlist surface
   (`/playlist` or `ytd-playlist-panel-renderer`). It retries on YouTube navigation events.
2. `stats()` calls `readRows()`: rows match `yt-lockup-view-model`,
   `ytd-playlist-video-renderer` or `ytd-playlist-panel-video-renderer`.
3. `rowInfo()` takes title, channel and duration from `lockupViewModel` data first, then DOM.
4. `summarize()` uses `Ytk.parseDuration` for totals and counts channels.
5. `Ytk.panel` renders stats with `Ytk.kv`, `Ytk.note`, `Ytk.h`.
6. **Deep scan** calls `Ytk.enumeratePlaylist(listId)` (InnerTube, read-only) and shows
   unique-video totals. Errors are shown in the panel.

## Settings

`GM_registerMenuCommand('Settings…')` opens `Ytk.openSettings` with three fields:
`statsChannelTop`, `statsFinishSpeed`, `statsAutoDeepScan`. Values are stored under the
`settings` key via `Ytk.storeGet`/`Ytk.storeSet`.
