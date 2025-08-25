- Dangling listeners/timers
```js
useEffect(() => {
  window.addEventListener('resize', onResize);
  const id = setInterval(poll, 5000);
  return () => { window.removeEventListener('resize', onResize); clearInterval(id); };
}, []);
```
- **Detached DOM nodes** kept in arrays/closures after removal.
- **Unbounded caches** (`Map` keyed by user input). Prefer `WeakMap` for object keys or cap sizes (LRU).
- **Global singletons** holding component references.
- **Observable/subscription leaks** (don’t forget `unsubscribe`, `AbortController` for fetch).

Detect & prevent:
- Take **heap snapshots**; compare before/after navigation.
- Watch **retained sizes** and **dominator trees** for unexpected retainers.
- Use `WeakRef`/`FinalizationRegistry` sparingly for advanced cases.
- Cap cache growth; expose `.clear()`; evict on visibility change/tab close.