# EduTrack: student records system

**Project:** a student records system, first built as a university team project (PHP, MySQL)<br>
**Reviewed:** the first version, compared with the rebuilt version now running as a [live demo](https://edutrack-54hy.onrender.com/login.php)<br>
**Status:** The seven findings are fixed. One weakness in the new version is still open.

## Summary

The first version worked, but any staff account could take it over. The most serious problem was the search box: it let a staff member read the users table, including the administrator's password hash.

The login form itself was **not** open to SQL injection. Its input was escaped, and four common login-bypass attempts all failed. The holes were in pages people reached after signing in.

| # | Finding | Severity | Type |
|---|---|---|---|
| 1 | SQL injection in search and record pages | Critical | [CWE-89](https://cwe.mitre.org/data/definitions/89.html) |
| 2 | Passwords stored as plain MD5 | High | [CWE-916](https://cwe.mitre.org/data/definitions/916.html) |
| 3 | Any staff member could delete records | High | [CWE-862](https://cwe.mitre.org/data/definitions/862.html) |
| 4 | Records could be deleted by following a link | High | [CWE-352](https://cwe.mitre.org/data/definitions/352.html) |
| 5 | Saved text could run as code in other people's browsers | High | [CWE-79](https://cwe.mitre.org/data/definitions/79.html) |
| 6 | Unlimited password guessing | Medium | [CWE-307](https://cwe.mitre.org/data/definitions/307.html) |
| 7 | The session ID stayed the same after sign-in | Medium | [CWE-384](https://cwe.mitre.org/data/definitions/384.html) |

## 1. SQL injection

The search text was pasted straight into the query:

```php
$where = $search ? "WHERE s.name LIKE '%$search%' OR ..." : '';
```

Signed in as staff, a search containing `UNION SELECT` made the student list show usernames, password hashes and roles instead of students.

The record pages had the same problem in a simpler form. This link emptied the whole students table:

```
delete.php?id=0 OR 1=1
```

**Fix:** every query now sends values separately from the SQL, so input can't change what the query does.

```php
$stmt = $pdo->prepare('DELETE FROM students WHERE id = ?');
$stmt->execute([(int) ($_POST['id'] ?? 0)]);
```

## 2. Passwords stored as MD5

MD5 is fast and had no salt here, so common passwords can be looked up in seconds. Together with finding 1, a staff member could read the admin's hash and recover the password.

**Fix:** passwords now use PHP's `password_hash`. Old accounts still work: the first time someone signs in with a correct password, their MD5 hash is replaced.

## 3 and 4. Deleting records

`delete.php` checked that someone was signed in, but not that they were an admin. It also accepted ordinary links, so an admin who opened a page containing the link could delete a record without knowing.

**Fix:** only admins can delete, only through a form, and every form carries a secret token that other sites can't read.

## 5. Stored scripts (XSS)

Names were shown exactly as saved. A student saved with the name `<script>alert(1)</script>` ran that script for everyone who opened the list.

**Fix:** all saved text is escaped when it is shown, so the script appears as plain text.

## 6 and 7. Sign-in

The old version allowed endless guesses and kept the same session ID before and after sign-in.

**Fix:** sign-in locks for 15 minutes after 8 failed attempts, and the session ID changes when someone signs in.

## How it was tested

Both versions ran on a local computer with sample data, and the same attacks were tried on each.

| Attack | First version | Rebuilt version |
|---|---|---|
| Read users through the search box | Admin and staff hashes shown | Nothing returned |
| `delete.php?id=0 OR 1=1` as a link | All 4 records deleted | `405`, nothing deleted |
| Staff member sends a delete request | Accepted | Refused, nothing deleted |
| Form sent without its token | Accepted | `400` |
| Student named `<script>alert(1)</script>` | Script in the page | Shown as text |
| Repeated wrong passwords | 30 of 30 checked | Locked after 8 |
| Session ID after sign-in | Unchanged | Changed |

## Still open

**The sign-in limit trusts an address the visitor may be able to fake.** Behind a hosting proxy, the app reads the visitor's address from the first value in the `X-Forwarded-For` header. In a local test, sending a different made-up value each time avoided the lock completely (15 of 15 guesses were checked).

Whether this works on the live demo depends on how the host handles that header, which hasn't been tested. The fix is to read the address only from a value the host sets itself, and to count failures per account as well as per address.

## What to take from it

Escaping input by hand is easy to forget: the login page did it and the search page didn't. Parameterised queries make the safe way the normal way.
