# Hex dumps and layered compression

**Levels:** 12 → 13 (in progress)

## The idea

A hex dump shows a file's bytes as hexadecimal text. Turning it back into a file and then unpacking it, sometimes through many layers of compression, is basic file analysis. The trick is to identify each layer from its contents, not its name.

## Commands

```sh
mkdir -p /tmp/<my-folder> && cd /tmp/<my-folder>   # work on a copy in your own folder
xxd -r <hexdump-file> > data          # turn a hex dump back into bytes
file data                              # what is it now? gzip, bzip2, tar...
mv data data.gz && gzip -d data.gz     # gzip needs a .gz name to unpack
bzip2 -d <file>                        # unpack bzip2
tar -xf <file>                         # unpack a tar archive
```

Repeat `file`, then the matching unpack command, until the result is plain text.

## Why it works

Each format starts with "magic bytes", a fixed signature. `file` reads them, which is how it knows a gzip file from a bzip2 file whatever the name says. For example, gzip starts with `1f 8b`.

## Defender's takeaway

- Malware is often hidden inside several layers of compression or archives to get past scanners. Analysts peel it the same way.
- Trust magic bytes, not file extensions, when deciding what a file is, and check uploads on the server the same way.

## Still unsure about

- Finishing this level: notes will be updated when it's done.
