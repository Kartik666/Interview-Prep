### Core DOM & BOM APIs
- [[DOM APIs]]
    - `document.querySelector`, `createElement`, `appendChild`, etc.
    - Event handling: `addEventListener`, `dispatchEvent`.
    - Useful for dynamic content manipulation.
- [[BOM]] (Browser Object Model)
    - `window` object: timers (`setTimeout`, `setInterval`), navigation (`window.location`), dialogs (`alert`, `confirm`, `prompt`), and history (`history.pushState`).

### Storage APIs
- [[LocalStorage & SessionStorage]]
    - Key–value storage, string-only.
    - `localStorage.setItem("key", "value")` persists until cleared.
    - `sessionStorage` clears on tab close.
- [[Cookies]]
    - Smaller, often used for server communication (esp. sessions).
- [[JAVASCRIPT/IndexedDB|IndexedDB]]
    - NoSQL DB inside the browser for large, structured data.

### Networking APIs
- Fetch API (modern way of HTTP requests)
    - `fetch("/api/data").then(r => r.json())`.
    - Supports streaming, `AbortController`, etc.
- XMLHttpRequest (older, still used sometimes).
- [[WebSockets]]
    - Full-duplex real-time communication (`new WebSocket("ws://...")`).
- [[Server-Sent Events (EventSource API)]] (SSE)
    - One-way push from server.

### Multimedia & Graphics
- [[Canvas API]]
    - For 2D drawing (`getContext("2d")`).
- [[WebGL & WebGPU]]
    - 3D rendering.
- [[Web Audio API]]
    - Processing and playing audio.
- [[MediaDevices API]]
    - `navigator.mediaDevices.getUserMedia` → mic/camera access.

### Device & Sensor APIs
- [[Geolocation API]]
    - `navigator.geolocation.getCurrentPosition`.
- [[Clipboard API]]
    - `navigator.clipboard.readText()` / `.writeText()`.

### Worker APIs
- [[Web Workers]]
    - Run scripts in background threads.
    - `new Worker("worker.js")`.
- [[Service Workers]]
    - Enable offline apps, caching, background sync, push notifications.
    - Foundation of Progressive Web Apps (PWAs).

### Performance & Observers
- [[Performance API]]
    - Measure timings (`performance.now()`, `performance.mark`).
- [[IntersectionObserver]]
    - Detects when an element enters the viewport (useful for lazy-loading).
- [[MutationObserver]]
    - Watches for DOM changes.

### Security-Related APIs
- [[CORS]] & Fetch with credentials
- [[Content Security Policy]] (CSP) (configured by server, but browsers enforce).
- [[Credential Management API]]
- [[Web Authentication API]] (WebAuthn) for biometrics / keys.