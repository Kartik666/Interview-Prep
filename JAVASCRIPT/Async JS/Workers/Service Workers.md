## Lifecycle of a Service Worker
1. Registration
2. Installation (Usually cache essential files)
3. Activation (Cleanup old caches)
4. Fetch Interception (Serve cached files or fetch from network)

## Service Worker vs Other Workers
|Feature|Service Worker|Web Worker|Shared Worker|
|---|---|---|---|
|Runs in background|✅|✅|✅|
|Persistent across sessions|✅|❌|❌|
|Intercepts network requests|✅|❌|❌|
|DOM access|❌|❌|❌|
|Communication|`postMessage`, Fetch interception|`postMessage`|MessagePorts|
|Use case|Offline, caching, push, PWA|Heavy computation|Share logic across tabs

## Caching Strategies
#### Cache-First Strategy
- **Use when:** assets don’t change often (fonts, icons, libraries).
- **How it works:** return from cache if available, otherwise go to network.
- ✅ Fastest, good for static assets.
- ❌ Risk: outdated content if cache never refreshes.

#### Network-First Strategy
- **Use when:** data must be fresh (APIs, dynamic content).
- **How it works:** try network first; if offline, fall back to cache.
- ✅ Always fresh. 
- ❌ Slower if network is poor.

#### Cache-Only Strategy
- **Use when:** you only want cached files, never hit the network.
- Example: offline game assets.
- ✅ Zero network dependency.
- ❌ No updates unless you manually update cache.

#### Network-Only Strategy
- **Use when:** caching makes no sense (admin actions, auth requests).
- ✅ Always real-time.
- ❌ Breaks when offline.

#### Stale-While-Revalidate Strategy (⚡ most popular)
- **Use when:** you want instant response + background refresh.
- **How it works:** return cache immediately, fetch in background and update cache.
- ✅ Best of both worlds → fast + eventually fresh.
- ❌ Slightly complex to implement.


## Real-world mapping
- **Cache-first:** Fonts, images, CSS, JS.
- **Network-first:** API calls, user-generated content.
- **Stale-while-revalidate:** Homepage shell, product listings.


## Background Syncing
Background Sync lets your app **defer network actions until the user has stable connectivity**.  
Example: user submits a form while offline → request is queued → service worker retries when back online.

#### Real-world Use Cases
- Messaging apps: send chat message when network restores.
- E-commerce: queue “Add to cart” or checkout requests.
- Social apps: upload post/images when online again.
- Analytics: reliably send tracking events without losing them.
- [[Push Notifications]]

#### How it works (flow)
- User does an action offline (like submitting a form).
- Service worker intercepts the request, stores it in **IndexedDB**.
- Service worker registers a **sync task** (`self.registration.sync.register("my-sync-tag")`).
- When network is back, the `"sync"` event fires inside the service worker.
- Service worker retries the queued requests.

#### Key Notes
- **`event.waitUntil()`** keeps the service worker alive until the async task finishes.
- Uses **IndexedDB** as a persistent queue for offline actions.
- Background Sync only triggers when **network restores & SW is alive**.