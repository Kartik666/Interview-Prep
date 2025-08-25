A **Web Worker** is a JavaScript script that runs **in the background** (separate thread) from the main UI thread.

**Purpose**: offload **CPU-intensive or blocking tasks** so the main thread (UI, event loop) stays smooth.
Example: parsing large JSON, image processing, encryption, simulations.

## Types of Web Workers
1. **Dedicated Worker**
    - Linked to a single script/page.
    - Must be served from the **same origin** as the main page (for security).
    - Most common type.
2. **Shared Worker**
    - Can be accessed by multiple scripts/tabs from the same origin.
    - This allows **different browsing contexts** (e.g. multiple tabs of your app) to **communicate with each other** via the same worker.
    - Communication happens through a `MessagePort`.
    - TIP: With **Shared Worker + WebSocket** you can avoid multiple connections when the user has your app open in 10 tabs. (alternative - [[BroadcastChannel API]])
3. **Service Worker**
    - Special kind (lives between app and network).
    - Used for caching, offline apps, push notifications, PWAs.
    - It can **intercept requests**, **cache resources**, and even work when the user is **offline**.
    - Works only on **HTTPS** (except `localhost` for dev).
	- **Persistent** — it remains active even after the user closes your tab.

## How Web Workers Work
- Workers run in a **separate thread** and **separate execution context** and **cannot access the DOM directly**.
- Communication between main thread ↔ worker happens via **message passing** (`postMessage` and `onmessage`)

## Limitations of Web Workers
- No direct access to the DOM (can’t modify UI).
- Limited APIs available (but can use `fetch`, `setTimeout`, WebSockets, etc.).
- Need extra code for message-passing overhead.
- Lifecycle tied to the page (except service workers).

## When to Use Web Workers
CPU-heavy tasks:
- Image/video processing
- Cryptography / hashing
- Data parsing / compression
- Large mathematical calculations
- Background syncing

Don’t use for:
- Simple tasks (message-passing overhead > task itself)
- Direct DOM updates (workers can’t do that)

## Cleanup
Cleanup is critical when working with **Web Workers**, otherwise you can easily run into memory leaks or orphaned threads eating CPU.
- **Short-lived tasks** → terminate right after completion.
- **Long-running workers** → manage cleanup with timeouts, page unload, or component lifecycle.
- Always handle cleanup in both **main thread (`terminate`)** and **worker (`self.close`)** depending on use case.

## Communication between Main Thread and Worker Thread
#### 1. **Default way → Structured Clone Algorithm**
- By default, objects are **deep-copied** when sent via `postMessage`.
- You can pass **any JSON-like object** (numbers, strings, arrays, plain objects, dates, maps, sets, blobs, etc.).

  **Limitations**
- Functions, DOM nodes, and prototype chains are lost.
- Safe and straightforward, but **inefficient for very large objects** (serialization overhead).

#### 2. **Efficient way → Transferable Objects**
- Instead of cloning, you can **transfer ownership** of certain object types.
- Best for **large binary data** (images, video, audio buffers, typed arrays).
- Once transferred, the object in the sender thread becomes **detached** (unusable).
- Much faster than cloning since no serialization occurs.

#### **3. Hybrid Strategy (Real-world)**
- **Small/medium objects** → just clone (`postMessage(obj)`).
- **Large binary objects** → use **transferable objects** (`postMessage(obj, [obj])`).

## CODE SNIPPETS
#### Dedicated Worker
```javascript
//main.js
const worker = new Worker('worker.js');

worker.postMessage('Hello from the main thread!');

worker.onmessage = function (event) {
    console.log('Message received from worker:', event.data);
    worker.terminate();
}

worker.onerror = function (error) {
    console.error('Error in worker:', error.message);
}


//worker.js
self.onmessage = function (event) {
    console.log('Message received from main thread:', event.data);
    postMessage('Hello from the worker!');
}
```

#### Service Worker
```javascript
//main.js
//Registration of a service worker
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js')
    .then(reg => console.log("Service Worker registered", reg))
    .catch(err => console.error("SW registration failed", err));
}

//sw.js
//Installation of a service worker
self.addEventListener('install', event => {
    event.waitUntil(
        caches.open('v1').then(cache => {
            return cache.addAll([
                '/',
                '/index.html',
                '/styles.css',
                '/script.js'
            ]);
        })
    );
});

//Activation of a service worker
self.addEventListener('activate', event => {
    console.log("Service Worker activated");
});

//Fetch Interception to handle network requests
self.addEventListener('fetch', event => {
    event.respondWith(
        caches.match(event.request).then(response => {
            return response || fetch(event.request);
        })
    );
});

```

#### Caching Strategies
```javascript
//Cache-First Strategy
self.addEventListener("fetch", event => {
  event.respondWith(
    caches.match(event.request).then(response => {
      return response || fetch(event.request);
    })
  );
});

//Network-First Strategy
self.addEventListener("fetch", event => {
  event.respondWith(
    fetch(event.request)
      .then(response => {
        let clone = response.clone();
        caches.open("dynamic").then(cache => cache.put(event.request, clone));
        return response;
      })
      .catch(() => caches.match(event.request))
  );
});

//Cache-Only Strategy
self.addEventListener("fetch", event => {
  event.respondWith(caches.match(event.request));
});

//Network-Only Strategy
self.addEventListener("fetch", event => {
  event.respondWith(fetch(event.request));
});

//Stale-While-Revalidate Strategy
self.addEventListener("fetch", event => {
  event.respondWith(
    caches.open("dynamic").then(cache =>
      cache.match(event.request).then(cachedResponse => {
        const networkFetch = fetch(event.request).then(networkResponse => {
          cache.put(event.request, networkResponse.clone());
          return networkResponse;
        });
        return cachedResponse || networkFetch;
      })
    )
  );
});

```

#### Background Syncing
```javascript
//main.js

// Register the service worker
if ('serviceWorker' in navigator) {
    navigator.serviceWorker.register('/service-worker.js')
        .then(reg => console.log("Service Worker registered", reg))
        .catch(err => console.error("SW registration failed", err));
}

document.querySelector("form").addEventListener("submit", async e => {
    e.preventDefault();

    const formData = { message: e.target.message.value };

    if (navigator.onLine) {
        // Send immediately if online
        await fetch("/api/messages", {
            method: "POST",
            body: JSON.stringify(formData),
            headers: { "Content-Type": "application/json" }
        });
    } else {
        // Store in IndexedDB and register sync
        await saveToIndexedDB(formData);
        navigator.serviceWorker.ready.then(reg => {
            reg.sync.register("sync-messages");
        });
    }
});


// service-worker.js
self.addEventListener("sync", event => {
    if (event.tag === "sync-messages") {
        event.waitUntil(sendMessagesFromIndexedDB());
    }
});

async function sendMessagesFromIndexedDB() {
    const messages = await readAllFromIndexedDB();
    for (let msg of messages) {
        try {
            await fetch("/api/messages", {
                method: "POST",
                body: JSON.stringify(msg),
                headers: { "Content-Type": "application/json" }
            });
            await removeFromIndexedDB(msg.id); // remove after success
        } catch (err) {
            console.error("Retry later:", err);
            // If still fails, leave in IndexedDB for next sync
        }
    }
}

// IndexedDB functions
async function saveToIndexedDB(data) {
    const db = await openIndexedDB();
    const tx = db.transaction("messages", "readwrite");
    tx.objectStore("messages").add(data);
    return tx.complete;
}

async function readAllFromIndexedDB() {
    const db = await openIndexedDB();
    const tx = db.transaction("messages", "readonly");
    return tx.objectStore("messages").getAll();
}

async function removeFromIndexedDB(id) {
    const db = await openIndexedDB();
    const tx = db.transaction("messages", "readwrite");
    tx.objectStore("messages").delete(id);
    return tx.complete;
}

// IndexedDB setup
function openIndexedDB() {
    return new Promise((resolve, reject) => {
        const request = indexedDB.open("syncDB", 1);

        request.onupgradeneeded = () => {
            const db = request.result;
            db.createObjectStore("messages", { keyPath: "id", autoIncrement: true });
        };

        request.onsuccess = () => resolve(request.result);
        request.onerror = () => reject(request.error);
    });
}
```

#### Push Notifications
```javascript
// main.js - Register Service Worker & Subscribe
async function subscribeUser() {
    const registration = await navigator.serviceWorker.register("/sw.js");

    // Ask for notification permission
    const permission = await Notification.requestPermission();
    if (permission !== "granted") {
        alert("Push notifications blocked!");
        return;
    }

    // Subscribe to push
    const subscription = await registration.pushManager.subscribe({
        userVisibleOnly: true, // Required: every push must show a notification
        applicationServerKey: "<Your-VAPID-Public-Key-Here>"
    });

    // Send subscription to backend
    await fetch("/subscribe", {
        method: "POST",
        body: JSON.stringify(subscription),
        headers: { "Content-Type": "application/json" }
    });

    console.log("Subscribed:", subscription);
}

subscribeUser();

// sw.js — Listen for Push & Show Notification
self.addEventListener("push", event => {
    const data = event.data?.json() || {};

    event.waitUntil(
        self.registration.showNotification(data.title || "New Message!", {
            body: data.body || "You’ve got a new notification.",
            icon: "/icons/icon-192.png",
            badge: "/icons/badge.png",
            actions: [
                { action: "open_app", title: "Open App" },
                { action: "dismiss", title: "Dismiss" }
            ]
        })
    );
});

// Handle notification click
self.addEventListener("notificationclick", event => {
    event.notification.close();
    if (event.action === "open_app") {
        event.waitUntil(clients.openWindow("/inbox"));
    }
});

// Server-side (Example in Node.js with Web Push)
import webpush from "web-push";

webpush.setVapidDetails(
    "mailto:your@email.com",
    process.env.VAPID_PUBLIC,
    process.env.VAPID_PRIVATE
);

app.post("/subscribe", (req, res) => {
    const subscription = req.body;

    // Store subscription in DB for later
    // ...

    res.status(201).json({});
});

app.post("/send", async (req, res) => {
    const { subscription, message } = req.body;

    await webpush.sendNotification(subscription, JSON.stringify({
        title: "Hello!",
        body: message
    }));

    res.json({ success: true });
});

```

#### 