---
type: Playbook
description: Local static checks for the userscript with healthy output.
tags: [checks, commands]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

No package.json and no test suite. Run from the repo root. Verified 2026-12-07.

| Command | Healthy output |
| --- | --- |
| `node --check yt-playlist-stats.user.js` | no output, exit 0 |
| `grep -c "GM_registerMenuCommand(" yt-playlist-stats.user.js` | `1` |
| `grep -c "innerHTML" yt-playlist-stats.user.js` | `0` |

These check syntax and rules only. Live behavior needs a real playlist in a userscript manager.
