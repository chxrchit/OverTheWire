# Level 2 → 3

**Goal:** Password is stored in a file named `--spaces in this filename--`
(literal spaces, and it starts with `--`).

## Approach

Two problems stack here: the filename has spaces in it, and it also starts
with `--`, which `cat` tries to parse as an option flag before it even gets
to the filename itself. Quoting alone fixes the spaces but not the leading
`--`.

## Command(s)

```bash
$ ls
--spaces in this filename--
$ cat -- "--spaces in this filename--"
```

## Why it works

Quoting `"--spaces in this filename--"` keeps bash from splitting it into
multiple separate words at each space. The `--` before it tells `cat` to
stop parsing anything after as a flag, so the quoted string is treated
purely as a filename argument. Both fixes are needed together — quoting
alone still gets rejected as an unrecognized option.

## Password

`***redacted, don't commit real passwords***`
