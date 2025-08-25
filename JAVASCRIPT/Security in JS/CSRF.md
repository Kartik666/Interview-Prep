## CSRF (Cross-Site Request Forgery)
**What it is**:
- Attacker tricks a logged-in user into making unwanted requests to a server where they’re authenticated.
- Exploits browser automatically sending cookies on cross-site requests.

```html
<img src="https://bank.com/transfer?to=hacker&amount=1000" />
```
If the user is logged into `bank.com`, the request carries their session cookie.

**Mitigation**:
- Use **SameSite cookies** (`Set-Cookie: ...; SameSite=Strict|Lax`).
- Use **CSRF tokens**: server generates random token, must be sent with every state-changing request.
- Use **Double Submit Cookie** or JWT with custom headers.
- Require `POST` with CSRF validation for dangerous actions.