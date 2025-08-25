## CSP (Content-Security-Policy)
**What it is**:
- A powerful HTTP header that acts as a _safelist_ for what kinds of content can load (scripts, images, styles, etc).
- Major defense against **XSS**.

```HTTP
Content-Security-Policy: 
  default-src 'self'; 
  script-src 'self' https://apis.google.com; 
  style-src 'self' 'unsafe-inline'; 
  object-src 'none';
```
**Meaning**:
- Only load scripts from same-origin + Google APIs.
- Allow inline styles (but `'unsafe-inline'` is dangerous).
- Block `<object>`, `<embed>`, `<applet>`.

**Best practices**:
- Prefer nonces (`script-src 'nonce-abc123'`) instead of `'unsafe-inline'`.
- Use reporting: `Content-Security-Policy-Report-Only` during rollout.