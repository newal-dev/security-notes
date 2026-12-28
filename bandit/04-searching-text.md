# Searching text

**Levels:** 7 → 10

## The idea

Most security work is reading large amounts of text, such as logs, and finding the few lines that matter. A handful of tools, chained with pipes (`|`), do most of it.

## Commands

```sh
grep <word> <file>              # lines containing a word
sort <file> | uniq -u           # lines that appear exactly once (uniq only compares neighbours, so sort first)
sort <file> | uniq -c | sort -n # count each line, rarest first
strings <file> | grep <pattern> # pull readable text out of binary data, then filter it
```

## Why it works

Each tool does one job and passes its output to the next through the pipe. `uniq` only spots repeats that sit next to each other, which is why `sort` comes first. `strings` scans binary data for runs of printable characters.

## Defender's takeaway

- Finding the line that appears once, or the request that's unusual, is how anomalies are spotted in logs.
- `uniq -c | sort -n` is a quick way to find the rarest or most frequent IP addresses, users or errors.
- Passwords and keys left inside compiled programs can be read with `strings`. Never hard-code secrets.
