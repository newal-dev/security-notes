# Tricky and hidden file names

**Levels:** 0 → 4

## The idea

A file name can make a file hard to open or easy to miss. Three cases come up: a name that looks like an option (`-`), a name with spaces, and a name starting with a dot, which `ls` hides by default.

## Commands

```sh
cat readme            # read a plain file
cat ./-               # a lone "-" means standard input to many tools; ./ makes it a path
cat "file name here"  # quotes keep a name with spaces together
cat file\ name\ here  # or escape each space
ls -la                # -a shows hidden files (names starting with .), -l shows details
```

## Why it works

The shell splits a command on spaces, and programs treat arguments starting with `-` as options. Prefixing `./` or quoting tells them "this is a file name". Hiding dot-files is only a display convention: the file is there, `ls` just skips it.

## Defender's takeaway

- Attackers drop tools in hidden folders (`/tmp/.x`) or give them odd names to avoid a quick look. Always list with `ls -la` when investigating.
- Scripts that don't quote file names break, or can be tricked, when a name contains spaces or starts with `-`. Quote variables (`"$file"`) and use `--` to end options.
