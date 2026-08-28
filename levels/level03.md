# Level 3 → 4

**Goal:** Password is in a hidden file inside the `inhere` directory.

## Approach

`cd inhere` and `ls` shows nothing — because the file's name starts with a
dot, and plain `ls` hides dotfiles by default. Needed `-a` to reveal it.

## Command(s)

```bash
$ cd inhere
$ ls -la
...Hiding-From-You
$ cat ...Hiding-From-You
```

## Why it works

`ls -a` shows *all* entries including ones starting with `.` (the Unix
convention for "hidden" files — nothing is actually encrypted or special
about them, `ls` just filters them out by default to reduce clutter).
Once visible, it's a completely ordinary filename (`...Hiding-From-You`,
starting with three literal dots) and `cat` reads it normally — no dash
prefix, so no special flag handling needed this time.

## Password

`***redacted, don't commit real passwords***`
