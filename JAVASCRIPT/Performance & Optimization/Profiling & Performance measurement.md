- **High-res timing:** `performance.now()` for micro-benchmarks (beware JIT warmup).
- **User Timing API:** mark/measure critical paths.

```js
performance.mark('list-start');
renderList();
performance.mark('list-end');
performance.measure('list render', 'list-start', 'list-end');
console.table(performance.getEntriesByType('measure'));
```

- Observers
	`PerformanceObserver` for **longtask**, **paint** (FP/FCP), **largest-contentful-paint**, **resource**, **layout-shift**, **event** (INP).
```js
new PerformanceObserver((list) => {
for (const e of list.getEntries()) console.log(e.entryType, e.duration, e.name);
}).observe({ entryTypes: ['longtask','largest-contentful-paint','layout-shift'] });
```

- **Resource Timing:** inspect slow assets, caching, TTFB.
- **Chrome DevTools:**
	- **Performance panel** (flame charts, Main vs Worker, long tasks).
	- **Memory** (heap snapshots, allocation instrumentation).
	- **Coverage** (unused JS/CSS).
	- **Lighthouse** for lab CWV (LCP, CLS, INP, TBT).
- **Real User Monitoring (RUM):** send selected perf entries to your backend (sampling!) for real-world CWV.