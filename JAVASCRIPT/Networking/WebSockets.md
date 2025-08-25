A **WebSocket** is a communication protocol that provides a **full-duplex (two-way), persistent connection** between a client (browser) and a server over a single TCP connection.

Unlike HTTP (which is request–response), WebSockets allow **both client and server to send data anytime**, making them ideal for **real-time apps**.

### How WebSockets Work

1. **Handshake**
    - Starts as an HTTP request with `Upgrade: websocket` header.
    - Server responds with `101 Switching Protocols`.
    - Connection upgrades to WebSocket protocol.
2. **Persistent Connection**
    - Now both client & server can send/receive messages at any time.
    - No need to re-establish the connection.

Example (Browser Client)
```javascript
// Open connection
const socket = new WebSocket("wss://example.com/socket");

// Connection opened
socket.onopen = () => {
  console.log("Connected to server");
  socket.send("Hello Server!");
};

// Receive messages
socket.onmessage = (event) => {
  console.log("Message from server:", event.data);
};

// Handle errors
socket.onerror = (error) => console.error("WebSocket error:", error);

// Connection closed
socket.onclose = () => console.log("Connection closed");
```

> [!NOTE]
>
> - `ws://` = WebSocket (insecure).
> - `wss://` = WebSocket Secure (TLS/SSL, recommended).

### Use Cases
- Chat/messaging apps (WhatsApp Web, Slack, Discord).
- Live notifications (stock prices, sports scores).
- Multiplayer games.
- Real-time dashboards (IoT, monitoring).
- Collaborative apps (Google Docs, Figma).


### Advantages
- Low latency, real-time.
- Efficient (single TCP connection).
- Works well for continuous data flow.

### Limitations
- Not cacheable (unlike HTTP via Cache-Control: max-age=3600).
- More complex server scaling (need sticky sessions or WS-aware load balancers).
- Firewalls/proxies can sometimes block non-HTTP traffic.


### WebSockets are NOT Cacheable
- WebSockets are **persistent, full-duplex connections**.
- After the initial HTTP handshake, the protocol **upgrades** from HTTP → WS (`101 Switching Protocols`).
- From then on, **messages are just arbitrary data frames** (binary or text) flowing between client and server.
- These frames don’t have HTTP semantics like `headers`, `status codes`, or `cache-control`.
- Since WebSocket messages are dynamic streams (like chat messages or live stock prices), caching them doesn’t make sense — **you always want the latest data**.

> [!NOTE]
> You _can_ implement your **own caching layer** _on top of WebSockets_.  
> For example:
> - Cache the **last N messages** in memory (client or server).
> - Replay missed events if a client reconnects.
> - Store data in **IndexedDB** or **localStorage**.
> But this is **application-managed caching**, not **protocol-level caching** like HTTP.