# EduTrack: student records system

**Project:** a student records system, first built as a university team project (PHP, MySQL)<br>
**Reviewed:** the first version, compared with the rebuilt version now running as a [live demo](https://edutrack-54hy.onrender.com/login.php)<br>
**Status:** All findings fixed. A weakness I later found in my own rate-limit fix (finding 8) is also fixed now.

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
| 8 | My own sign-in limit could be bypassed by faking an address | Medium | [CWE-290](https://cwe.mitre.org/data/definitions/290.html) |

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

## 8. My own sign-in limit could be bypassed

Finding 6 added a limit of 8 failed sign-ins per address per 15 minutes. Reviewing my own fix, I found it trusted an address the attacker controls.

The host (Render) sits in front of the app and passes the visitor's address in the `X-Forwarded-For` header. My code read the **first** value in that header. But a browser can send that header itself, and the host adds the real address **after** it. So the first value is whatever the attacker types. Sending a different made-up value on each request gave every guess its own counter, and in a local test all 15 guesses went through.

**Fix, two parts:**

1. **Read the address the host actually saw.** `TRUST_PROXY` is now the number of proxies in front of the app (Render is 1). The real visitor is that many places from the **end** of the list, which the attacker can't push past. Anything before it is ignored, and if the header is missing or malformed the app falls back to the direct connection.

   ```php
   $hops = (int) getenv('TRUST_PROXY');           // Render = 1
   $chain = array_values(array_filter(array_map('trim',
       explode(',', $_SERVER['HTTP_X_FORWARDED_FOR']))));
   $ip = $chain[count($chain) - $hops] ?? null;    // count from the right
   if ($ip !== null && filter_var($ip, FILTER_VALIDATE_IP)) return $ip;
   return $_SERVER['REMOTE_ADDR'] ?? 'unknown';
   ```

2. **Also count failures per username.** Even if an attacker could still rotate addresses, each wrong try now also counts against the username, and sign-in locks when **either** the address or the username reaches 8. So guessing one account's password is capped no matter how the address changes.

### How it was tested

The old and new limit code ran on a local copy, and `client_ip()` was unit-tested on its own.

| Test | Before this fix | After |
|---|---|---|
| Forge a different leftmost address each try (host adds the real one) | Every guess counted separately | Locks after 8 |
| Rotate the whole address each try, same username | Not stopped | Locks after 8 (username counter) |
| `client_ip` with a forged leftmost value | Returned the forged value | Returns the address the host added |
| A real sign-in after a few wrong tries | Works | Works, and clears the lock |
| A different user from a different address | — | Not affected by another account's lock |

### What to take from it

A fix is code too, and can have its own holes. The first version trusted input from the attacker; the limit is only as trustworthy as the address it counts against.

## What to take from it

Escaping input by hand is easy to forget: the login page did it and the search page didn't. Parameterised queries make the safe way the normal way.
