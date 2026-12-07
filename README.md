> Maintained in [chirag127/yt-playlist-stats-userscript](https://github.com/chirag127/yt-playlist-stats-userscript). [Install](https://raw.githubusercontent.com/chirag127/yt-playlist-stats-userscript/main/yt-playlist-stats.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# YT Playlist Stats

How long is this playlist, really? And when would you be done with it?

The **Stats** button on the shared toolbar opens a panel with:

- rows loaded, rows with a readable duration
- total and average duration
- watch time at **1.25×**, **1.5×** and **2×**
- a **finish-by clock time** — at your chosen speed and at 1.5×
- **channel mix** — the most frequent channels with their share of the playlist
- **Deep scan (API)** — reads every video through InnerTube, including rows YouTube has not
  rendered yet

## Where it runs

- `youtube.com/playlist?list=…`
- the playlist panel on a watch page

## Settings

One entry — **Settings…** — opens the shared settings popup.

| Field | Default | Purpose |
|---|---|---|
| Channels in the mix | 6 | how many channels to list (1–20) |
| Finish-by clock uses speed | 1 | `1`, `1.25`, `1.5`, `2` |
| Run the API deep scan when the panel opens | off | convenience for long playlists; slower and needs sign-in |

## Deep scan

Uses `Ytk.enumeratePlaylist` from the core: a same-origin `browse` request with SAPISIDHASH auth
and continuation paging. Two things it does not hide:

- It needs the signed-in account that can read the playlist.
- It **collapses repeated video IDs to one entry**, so the count is the number of *unique*
  videos, not rows. Duplicate rows are `yt-playlist-prune-userscript`'s job.

Rows with no duration (private, deleted, still loading) are counted separately; the total is a
floor, not a ceiling.

## Install

Follow the [install guide](https://github.com/chirag127/userscript-install-guide). The script
`@require`s [yt-core-lib](https://github.com/chirag127/yt-core-lib), which is never installed
on its own.

## Run

Open a playlist page or a watch page with the playlist panel. Click **Stats** on the shared
toolbar. The toolbar mounts again after in-app navigation (`yt-navigate-finish`,
`yt-page-data-updated`).

## Configuration

Userscript menu > `Settings…` opens the shared settings popup. Script keys:

| Key | Default | Meaning |
| --- | --- | --- |
| `statsChannelTop` | 6 | Channels shown in the mix, clamped to 1-20 |
| `statsFinishSpeed` | 1 | Speed used by the finish-by clock (1, 1.25, 1.5, 2) |
| `statsAutoDeepScan` | off | Run the API deep scan when the panel opens |

The script is off when the core feature flag `stats` is disabled.

## Test

There is no automated test suite. Static checks:

```bash
node --check yt-playlist-stats.user.js
grep -c "GM_registerMenuCommand(" yt-playlist-stats.user.js   # 1
grep -c "innerHTML" yt-playlist-stats.user.js                 # 0
```

Then compare the numbers against a real playlist.

## Project layout

- `yt-playlist-stats.user.js` - the whole userscript
- `AGENTS.md` - rules for agents and contributors
- `okf/` - durable knowledge bundle (architecture, commands, decisions)
- `LICENSE` - MIT

## Docs

See [okf/index.md](okf/index.md).
