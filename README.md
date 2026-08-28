# bandit-writeups

Solutions and notes from [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) —
working through Linux/CLI fundamentals one level at a time.

Not a hacking log — a "how does this actually work" log. Each writeup covers
the command(s) used and *why*, not just the answer.

## Progress

| Level | Status | Concept |
|-------|--------|---------|
| 0 → 1 | ✅ | SSH basics |
| 1 → 2 | ✅ | Filenames with dashes |
| 2 → 3 | ✅ | Filenames with spaces |
| 3 → 4 | ✅ | Hidden files |
| 4 → 5 | ✅ | `file` command, non-ASCII text |
| 5 → 6 | 🔜 | `find` with size/permission filters |
| 6 → 7 | ⬜ | `find` across the whole filesystem |
| 7 → 8 | ⬜ | `grep` |
| 8 → 9 | ⬜ | `sort`, `uniq` |
| 9 → 10 | ⬜ | `strings`, `grep` on binaries |

*(extend as you go — 34 levels total)*

## Setup

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

Each level's password unlocks SSH login as the next level's user.

## Structure

```
levels/
  levelXX.md   — one writeup per level
```

See [`levels/TEMPLATE.md`](levels/TEMPLATE.md) for the format.

## Why

Building up real systems/security fundamentals — Linux fluency now, web
exploitation (Natas) and networking later. This repo is the trail of
breadcrumbs.
