**Performance API** is a set of browser APIs that lets developers measure and analyze how their web applications perform in real-world conditions.

## Key Features of Performance API

**High-Resolution Timing**
    - Provides timestamps with **sub-millisecond accuracy** (`DOMHighResTimeStamp`) compared to `Date.now()` (millisecond only).
    - `performance.now(); // e.g., 1234.567 (ms since page load start)`

Navigation & Resource Timing
	- Gives detailed timing data about navigation and resource fetches.
```
	performance.getEntriesByType("navigation");
	performance.getEntriesByType("resource");
```

User Timing (Marks & Measures)
	- You can set **custom performance markers** and measure durations between them.
```
	performance.mark("start-task");
	// some work...
	performance.mark("end-task");
	performance.measure("task-duration", "start-task", "end-task");
	
	console.log(performance.getEntriesByType("measure"));

```
Paint Timing
	- Reports when the **first paint** and **first contentful paint (FCP)** happened.
	- `performance.getEntriesByType("paint");`

Long Tasks API
	- Detects **tasks blocking the main thread** for >50ms.
	- Useful for identifying performance bottlenecks.
```
	new PerformanceObserver(list => {
	  list.getEntries().forEach(entry => {
	    console.log("Long task detected:", entry);
	  });
	}).observe({ entryTypes: ["longtask"] });
```

Memory Usage (Chrome only)
	- Helps monitor JS heap usage.
	- `console.log(performance.memory);`
