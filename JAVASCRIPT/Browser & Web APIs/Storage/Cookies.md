A **cookie** is a small piece of data (usually ≤ 4KB) stored in the browser and sent back to the server with **every HTTP request** to the same domain.

They’re used to **persist state** between requests (since HTTP is stateless -[[Stateless HTTP]]).

### How Cookies Work
1. Server sets a cookie
   Server response includes a `Set-Cookie` header:

> [!NOTE]
>    Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Strict; Path=/; Expires=Wed, 21 Aug 2025 07:28:00 GMT

2. Browser stores the cookie
   The browser saves it for the domain/path.

3. Browser sends cookie back
   For every request to that domain, browser attaches:

> [!NOTE]
>    Cookie: sessionId=abc123

### Cookie Attributes (VERY important in interviews)
- Name=Value → Actual key-value pair.
- Domain → Which domain can read it.
- Path → Restricts cookie to a URL path.
- Expires / Max-Age → When cookie should expire.
- HttpOnly → JS cannot access it (`document.cookie` won’t work). Prevents XSS.
- Secure → Only sent over HTTPS.
- SameSite → Mitigates CSRF. Options:
    - `Strict`: Sent only for same-site requests.
    - `Lax`: Sent for top-level navigations.
    - `None`: Sent for all requests (must also use `Secure`).

### Types of Cookies
1. Session Cookie
    - No expiration date, removed when browser closes.
2. Persistent Cookie
    - Has expiration date, stored on disk.
3. First-party Cookie
    - Set by the same domain you’re visiting.
4. Third-party Cookie
    - Set by another domain (e.g., ad trackers).
    - Modern browsers are blocking these by default.