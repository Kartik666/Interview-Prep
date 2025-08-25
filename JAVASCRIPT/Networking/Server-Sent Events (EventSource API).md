- Server-Sent Events (SSE) is a one-way communication channel where the server can push updates to the client over HTTP.
- Implemented via the EventSource API in browsers.
- Unlike WebSockets (full-duplex), SSE is server → client only (e.g., notifications, live feeds)****.
- Browser automatically reconnects with `Last-Event-ID` header to resume.
- *Content-Type: text/event-stream*


### How SSE Works
1. Client opens a connection:
```
	const evtSource = new EventSource("/events");
	evtSource.onmessage = (event) => {
	  console.log("New message:", event.data);
	};
```

2. Server responds with a **streaming HTTP response** (`text/event-stream`):
```
	HTTP/1.1 200 OK
	Content-Type: text/event-stream
	Cache-Control: no-cache
	Connection: keep-alive
	
	data: Hello client
	data: Another message
	event: customEvent
	data: 42
```

3. Connection stays **open**, and the server keeps sending new `data:` lines.
4. Browser automatically **reconnects** if the connection drops.


### Key Features
- One-way: **Server → Client** only.
- Built-in **auto-reconnect** in browsers.
- Lightweight (uses normal HTTP).
- Text-based messages (UTF-8).

### Use Cases
- Live news feeds.
- Real-time dashboards (stocks, weather, monitoring).
- Social media notifications.
- Collaborative editing (if only server pushes).

### Advantages:
- Easy to implement (native EventSource API).
- Works over existing HTTP/1.1 infra (proxies, firewalls, CDNs).
- Auto-reconnect & retry built-in.

### Limitations:
- One-way only.
- Text only (no binary).
- Browser support is good but not universal on older IE/Edge.
- Not as low-latency as WebSockets.