# Encoding is not encryption

**Levels:** 10 → 12

## The idea

Base64 and ROT13 change how text looks, but they use no key. Anyone who recognises them can turn them back in one command. That's **encoding**. **Encryption** needs a secret key to reverse.

## Commands

```sh
base64 -d <file>                       # decode base64
echo 'Uryyb' | tr 'A-Za-z' 'N-ZA-Mn-za-m'   # ROT13: shift each letter 13 places (prints "Hello")
```

## Why it works

- **Base64** turns any bytes into 64 safe characters (A–Z, a–z, 0–9, `+`, `/`) so binary data can travel as text. It often ends in `=` padding, which helps you spot it.
- **ROT13** moves each letter 13 places along the alphabet. There are 26 letters, so doing it twice gives the original back.

## Defender's takeaway

- "Encoded" credentials are not protected. Base64 in a config file, cookie or HTTP header (`Authorization: Basic ...`) is plain text to an attacker.
- Real protection needs a key: AES-GCM for data, as in my [Dimts project](https://github.com/newal-dev/dimts), and a slow hash (bcrypt, scrypt) for passwords.
- Attackers also encode malicious input to slip past filters, so decode before you inspect.
