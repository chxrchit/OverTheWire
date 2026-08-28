# Level 1 → 2

**Goal:** Password is stored in a file literally named `-` in the home directory.

## Approach

`ls` shows the file is just called `-`. Running `cat -` doesn't error, but it
also doesn't print anything — because bash/`cat` reads a bare `-` as "read
from standard input," not as a filename. It just hangs waiting for keyboard
input instead of reading the file.

## Command(s)

```bash
$ ls
-
$ cat ./-
```

## Why it works

Prefixing the filename with `./` gives `cat` an explicit path instead of a
bare `-`, so it's unambiguous — `cat` can no longer mistake it for the
stdin flag and reads the actual file content instead. (`cat -- -` is the
equivalent fix: `--` tells `cat` "stop parsing flags, everything after this
is a filename.")

## Password

`***redacted, don't commit real passwords***`
