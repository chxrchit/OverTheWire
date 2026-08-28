# Level 0 → 1

**Goal:** Log in via SSH and find the password stored in a file.

## Approach

Level 0 gives you the password directly (it's `bandit0`) — the actual task
is just proving you can SSH in and read a file.

## Command(s)

```bash
$ ssh bandit0@bandit.labs.overthewire.org -p 2220
$ cat readme
```

## Why it works

`ssh user@host -p port` opens a remote shell on OverTheWire's server as
`bandit0`. Once in, `cat` prints the contents of the `readme` file sitting
in the home directory — that's the password for `bandit1`.

## Password

`***redacted, don't commit real passwords***`
