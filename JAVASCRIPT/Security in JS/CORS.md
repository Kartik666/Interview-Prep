## CORS (Cross-Origin Resource Sharing)
**What it is**:
- Browser security mechanism that restricts JS from making cross-origin requests unless the server explicitly allows it.
- Protects against malicious sites reading sensitive API data.

**How it works**:
- Simple requests (GET with safe headers) may succeed silently.
- Non-simple requests (e.g., with `Content-Type: application/json`) trigger a **preflight OPTIONS request**.
- Server must respond with headers:
    - `Access-Control-Allow-Origin: https://trusted-client.com`
    - `Access-Control-Allow-Methods: GET, POST, PUT`
    - `Access-Control-Allow-Headers: Authorization, Content-Type`

**Pitfall**:  
Setting `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true` is **forbidden** (would allow credential theft).