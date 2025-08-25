## RESOURCES
[JavaScript Visualized - Event Loop, Web APIs, (Micro)task Queue - Lydia Hallie](https://www.youtube.com/watch?v=eiC58R16hb8)

### Summary

The **Event Loop** connects JS execution with Browser APIs.
1. JS runs → requests async work (`fetch`, `setTimeout`).
2. [[Browser APIs]] finishes → pushes callback to a queue.
3. Event loop checks:
    - If Call Stack is empty → pick next task → execute.

### Task Queue types

- **Micro-task queue** → `Promise.then`, `MutationObserver`, `queueMicrotask`.
- **Macro-task queue** → `setTimeout`, `setInterval`, DOM events, etc.

👉 Microtasks always run **before** the next macro-task.


### Detailed Breakdown of Event Loop

1. Call Stack – Executes synchronous code in a last‑in‑first‑out (LIFO) order.
2. Web APIs – Provided by the browser (or Node.js), these handle async operations like setTimeout, HTTP requests, and DOM events externally.
3. Task Queues:
4. Microtask Queue – For tasks like Promise, .then() callbacks and queueMicrotask().
5. Macrotask Queue – Standard tasks like setTimeout, setInterval, I/O callbacks.
6. Event Loop – Continuously monitors and moves callbacks from these queues to the call stack when it's empty
  

### Execution Flow

1. Synchronous code pushes functions onto the call stack and executes them in LIFO.
2. Async operations (timers, promises) are handled outside the stack by Web APIs.
3. Once complete, callbacks are queued
4. When the call stack is clear:
	1. Process all pending microtasks before any macrotasks.
	2. Then, pick the earliest macrotask.
	3. The process repeats indefinitely, ensuring consistent non-blocking execution