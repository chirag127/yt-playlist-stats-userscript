---
type: Reference
description: Design decisions visible in the code and AGENTS.md.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- **Read-only.** No playlist write endpoints are called.
- **Core does parsing and API reads.** `Ytk.parseDuration` and `Ytk.enumeratePlaylist`
  are not reimplemented.
- **Two row shapes.** Lockup rows and legacy renderers are both read; lockup durations
  fall back to scanning anchor text for `m:ss` or `h:mm:ss`.
- **Unique videos.** Deep scan deduplicates ids; the panel says so. Duplicate counting
  belongs to yt-playlist-prune.
- **Totals can be a floor.** Rows without a duration are reported, not counted as zero.
- **AI grants stay.** `GM_xmlhttpRequest` and `@connect *` support the shared AI section
  in settings.
- **onSave merge.** Core 1.3.0 `openSettings` dropped unknown keys, so `onSave` merges the
  previous settings back in. The pinned core 1.4.0 keeps them, so the merge is now defensive.
- **One menu entry, no innerHTML.** Enforced by the commands in [commands](commands.md).
