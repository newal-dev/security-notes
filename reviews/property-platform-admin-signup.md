# Property platform: sign up as an admin

**Project:** [mini-property-listing-platform](https://github.com/newal-dev/mini-property-listing-platform) (Node.js, Express, Prisma, PostgreSQL)<br>
**Severity:** Critical<br>
**Type:** Improper privilege management ([CWE-269](https://cwe.mitre.org/data/definitions/269.html))<br>
**Status:** Fixed in [`cb3fa86`](https://github.com/newal-dev/mini-property-listing-platform/commit/cb3fa86)

## Summary

The sign-up page only offered "renter" and "owner". The server behind it accepted any role it was sent, including `ADMIN`. Anyone who sent the request by hand could become an administrator.

## The problem

The server saved the role straight from the request:

```js
async function registerUser({ name, email, password, role }) {
    // ...
    const user = await prisma.user.create({
        data: { name, email, passwordHash, role: role || 'USER' },
    });
```

The page had a menu with two choices, but a menu is not a security check. The request can be sent without the page:

```bash
curl -X POST http://localhost:4000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Mallory","email":"m@example.com","password":"longpassword1","role":"ADMIN"}'
```

## What someone could do with it

The login token carries the role, and the admin routes trust it. An attacker could list every property, including unpublished ones, and take down other people's listings.

## The fix

The server now has its own list of roles people may choose, and rejects anything else:

```js
const SELF_SERVICE_ROLES = ['USER', 'OWNER'];

if (role !== undefined && !SELF_SERVICE_ROLES.includes(role)) {
    throw badRequest('Role must be USER or OWNER');
}
```

It lists what is allowed instead of blocking `ADMIN`, so a new powerful role added later is refused by default. Admins are created directly in the database.

## Other problems fixed at the same time

| Problem | Before | After |
|---|---|---|
| Weak passwords | A one-character password was accepted | 8 to 72 characters (72 bytes is the most bcrypt reads) |
| Login speed gave away who has an account ([CWE-208](https://cwe.mitre.org/data/definitions/208.html)) | About 53 ms for a real email, under 1 ms for an unknown one | 72 ms and 82 ms: both now do the same password check |
| Unlimited password guessing ([CWE-307](https://cwe.mitre.org/data/definitions/307.html)) | No limit | 20 sign-in or sign-up requests per 15 minutes |

## How it was tested

The old and new versions of the sign-up and login code were run side by side on a local computer, with an in-memory stand-in for the database.

| Test | Old code | New code |
|---|---|---|
| Register with `role: "ADMIN"` | Accepted, and the login token says `ADMIN` | `400 Role must be USER or OWNER` |
| Register with a one-character password | Accepted | `400 Password must be between 8 and 72 characters` |
| Time to reject a wrong password (middle value of 15 tries) | 52.7 ms known, 0.0 ms unknown | 71.5 ms known, 81.7 ms unknown |

## Still open

- **Tokens last 7 days and can't be cancelled.** The role is stored in the token, so someone who loses a role keeps it until the token expires. Shorter tokens, or checking the role in the database for admin actions, would fix this.
- **Any `vercel.app` site may call the API from a browser.** Tokens are sent in a header and not in a cookie, which limits the risk, but the list should name only the project's own site.

## What to take from it

Hiding an option on the page doesn't remove it. For every field the server accepts, ask who is allowed to set it, and check that on the server.
