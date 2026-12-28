# Security notes

I build websites, and I'm learning cyber security. This repo is where the two meet: security reviews of projects I've worked on, and notes from my training.

## Reviews

| Review | What was wrong | Result |
|---|---|---|
| [Property platform: sign up as an admin](reviews/property-platform-admin-signup.md) | Anyone could create an admin account by adding one field to the sign-up request | Fixed. The code before and after is public. |
| [EduTrack: student records system](reviews/edutrack.md) | A staff account could read the admin's password hash, and one link could delete every record | Fixed, including a bypass I later found in my own rate-limit fix. |

Each review says what the problem was, what someone could do with it, how it was fixed, how the fix was tested, and what is still open.

## Training

- **Now:** [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) (Linux, SSH, file permissions)
- **Next:** picoCTF, then TryHackMe
- **Later:** an entry-level certification

Notes are grouped by skill, not by level, and don't include passwords or full solutions, because OverTheWire asks players not to spoil the game.

### Bandit notes (level 12 of 34)

| Note | Levels | The idea in one line |
|---|---|---|
| [Logging in with SSH](bandit/01-ssh.md) | 0 | How admins (and attackers) reach a remote server |
| [Tricky and hidden file names](bandit/02-file-names.md) | 0 → 4 | A name like `-`, one with spaces, or one starting with `.` can hide a file |
| [Finding files](bandit/03-finding-files.md) | 4 → 7 | Search by what a file is, not what it's called |
| [Searching text](bandit/04-searching-text.md) | 7 → 10 | `grep`, `sort`, `uniq` and `strings` find the one line that matters |
| [Encoding is not encryption](bandit/05-encoding.md) | 10 → 12 | Base64 and ROT13 hide nothing: anyone can reverse them |
| [Hex dumps and layered compression](bandit/06-hexdump-compression.md) | 12 → 13 | Identify each layer by its contents, then peel it (in progress) |

Each note covers the idea, the commands, why it works, and what a defender should take from it. New notes follow [TEMPLATE.md](TEMPLATE.md).

## Ground rules

- Everything here was tested on projects I worked on, using copies running on my own computer with made-up data.
- No client systems, real user data or working passwords appear in this repo.
- If you find a security problem in one of my projects, please email newalelias71@gmail.com before making it public.
