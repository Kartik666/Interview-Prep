## Images
- native `loading="lazy"`
- use `IntersectionObserver` for finer control & LQIP/blur-up.
```html
<img src="hero.jpg" loading="lazy" width="1200" height="800" alt="">
```

---
## Code
dynamic import + route/component-level splitting.
```js
// vanilla
if (needChart) { const {Chart} = await import('./Chart.js'); new Chart(...); }

// React
const Chart = React.lazy(() => import('./Chart'));
<Suspense fallback={<Spinner/>}><Chart/></Suspense>
```

---
## Preload/Prefetch/Defer/Async Loading of Resources
### Preload
- Tells the browser: _“I need this resource ASAP for the current page — download it early.”_
- It’s about **critical resources**.
- **misuse**: If you preload too many things, you can **waste bandwidth** and block critical loads.
```html
<link rel="preload" href="/fonts/roboto.woff2" as="font" type="font/woff2" crossorigin>
```

H**ow it works**:
- Browser downloads the resource **with high priority** during initial page load, **before it’s discovered naturally** in the render/parse process.
- Common for **fonts, images above the fold, CSS, hero videos**.

**Example**:  
Fonts normally load late → with `preload`, text won’t flash invisible (FOIT/FOUT).
Use `as="..."` so the browser knows the type (`script`, `style`, `font`, `image`, etc).

### Prefetch
- Tells the browser: _“I might need this resource for a **future navigation** or user action — download it when you’re idle.”_
- It’s about **non-critical, future resources**.
- **pitfalls**: Browser may ignore prefetch on slow networks or if the tab isn’t active.
```html
<link rel="prefetch" href="/next-page.js" as="script">
```

**How it works**:
- Browser gives it **low priority** and downloads only when the network is idle.
- Useful for **next page assets, routes, or large scripts**.
**Example**:  
On `/home`, prefetch `/about.js` route → when the user clicks “About”, it loads instantly.

### defer
- Loads script **in parallel** with HTML parsing.
- Execution is **deferred until DOM parsing is complete**, right before `DOMContentLoaded`.
- Maintains **execution order** if multiple defer scripts are present.
- Good for scripts that **depend on DOM being fully available** (e.g. app entry scripts).
```html
<script defer src="main.js"></script>
<script defer src="vendor.js"></script>
Both load concurrently, execute in order **after DOM is ready.
```

### async
- Loads script **in parallel** with HTML parsing.
- Executes **as soon as it’s available** (may interrupt parsing).
- Execution order is **not guaranteed**.
- Best for **independent scripts** (analytics, ads, tracking pixels).
- Loads in background, executes whenever ready, doesn’t wait for DOM.
```html
<script async src="analytics.js"></script>
```
### Critical Rendering Path
```
HTML Parse -> encounters script:

Normal <script>: 
   - Blocks HTML parsing until fetched & executed.

<script defer>: 
   - Downloads in parallel, executes after DOM parse.

<script async>: 
   - Downloads in parallel, executes ASAP (may pause parsing).

<link rel="preconnect">:
   - Opens connection early (DNS+TCP+TLS).

<link rel="preload">:
   - Fetches resource immediately (high priority).

<link rel="prefetch">:
   - Fetches resource when idle (low priority).
```