# Finding files

**Levels:** 4 → 7

## The idea

When there are many files, or you don't know where one is, search by what it is: its contents type, size, permissions or owner. `file` tells you what a file contains; `find` searches the whole system by its properties.

## Commands

```sh
file ./*                                   # show what each file contains (text, data, image...)
find . -type f -size <N>c                  # files of exactly N bytes (c = bytes)
find . -type f ! -executable                # files that are NOT executable
find / -user <user> -group <group> 2>/dev/null   # files owned by a user and group, anywhere
```

`2>/dev/null` throws away the "Permission denied" errors, so only real results are left.

## Why it works

A file's name and extension are just labels. `file` reads the first bytes to see what the file really is. `find` reads each file's metadata (size, owner, group, permissions) and filters on it.

## Defender's takeaway

- Malware is often disguised with a harmless name or extension. Check what a file really is, not what it's called.
- Ownership and permissions decide who can read what. A secret file readable by the wrong user or group is a common real-world mistake.
- `find / -perm -4000` (files that run with their owner's rights) is a standard check for privilege escalation on Linux. Know your system's list so a new one stands out.
