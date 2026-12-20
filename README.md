# Security notes

I build websites, and I'm learning cyber security. This repo is where the two meet: security reviews of projects I've worked on, and notes from my training.

## Reviews

| Review | What was wrong | Result |
|---|---|---|
| [Property platform: sign up as an admin](reviews/property-platform-admin-signup.md) | Anyone could create an admin account by adding one field to the sign-up request | Fixed. The code before and after is public. |
| [EduTrack: student records system](reviews/edutrack.md) | A staff account could read the admin's password hash, and one link could delete every record | Fixed. One issue is still open and is described in the review. |

Each review says what the problem was, what someone could do with it, how it was fixed, how the fix was tested, and what is still open.

## Training

- **Now:** [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) (Linux, SSH, file permissions)
- **Next:** picoCTF, then TryHackMe
- **Later:** an entry-level certification

Notes will be grouped by skill, not by level, and won't include passwords or full solutions, because OverTheWire asks players not to spoil the game.

## Ground rules

- Everything here was tested on projects I worked on, using copies running on my own computer with made-up data.
- No client systems, real user data or working passwords appear in this repo.
- If you find a security problem in one of my projects, please email newalelias71@gmail.com before making it public.
