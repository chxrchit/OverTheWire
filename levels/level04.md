# Level 4 → 5

**Goal:** Find the one human-readable file among ten decoys (`-file00`
through `-file09`) inside `inhere`.

## Approach

All ten files are dash-prefixed, so `cat` alone would hit the same flag
problem as Level 1. Rather than guess, use `file` to inspect the type of
every file in one shot before touching any of them.

## Command(s)

```bash
$ file ./-file*
./-file00: data
./-file01: data
./-file02: OpenPGP Secret Key
./-file03: data
./-file04: data
./-file05: data
./-file06: Non-ISO extended-ASCII text, with NEL line terminators
./-file07: ASCII text
./-file08: data
./-file09: data
$ cat ./-file07
```

## Why it works

`file` inspects each file's actual contents (magic bytes / structure) to
guess its type, rather than trusting the filename or extension. Out of ten
files, only `-file07` comes back as plain `ASCII text` — the rest are
binary junk or near-misses (`-file06` looks text-ish but uses non-standard
line terminators, so it's excluded). `./` in front of the wildcard keeps
`file` and `cat` from tripping on the leading dashes, same fix as Level 1.

## Password

`***redacted, don't commit real passwords***`
