# Logging in with SSH

**Levels:** 0

## The idea

SSH (Secure Shell) gives you a command line on another computer over an encrypted connection. It's how administrators manage servers, and it's one of the first things an attacker tries to get into.

## Commands

```sh
ssh <user>@<host> -p <port>      # log in; -p picks a port other than the default 22
ssh -i <private-key-file> <user>@<host> -p <port>   # log in with a key instead of a password
exit                              # leave the session
```

## Why it works

The client and server agree on an encryption key, the server proves who it is with its host key, and then you prove who you are with a password or a private key. Everything you type after that is encrypted.

## Defender's takeaway

- SSH is a front door: attackers scan the internet for it and guess passwords all day.
- Prefer key-based logins, turn off password logins and direct root logins, and rate-limit or block repeated failures.
- Moving SSH off port 22 cuts noise in the logs, but it is not real protection.
- A private key is as good as a password: protect the file, and never commit it to a repository.
