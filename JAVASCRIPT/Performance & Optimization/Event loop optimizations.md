**Goal:** keep the main thread responsive (<16.7ms per frame @60fps).

## Know your queues
- **Microtasks** (Promises, `queueMicrotask`) run **before** the browser can paint; don’t chain long microtask loops or you’ll starve rendering.
- **Macrotasks** (`setTimeout`, `MessageChannel`) yield to the browser between turns → good for chunking work.

## Schedule work appropriately
- **Animation work**: `requestAnimationFrame` (rAF).
- **Low-priority/background**: `requestIdleCallback` (with a timeout fallback).

## Offload heavy work
Use **Web Workers** for CPU-heavy tasks;
pass large data via **Transferable objects** (`postMessage(data, [data.buffer])`).
Canvas work → `OffscreenCanvas` in a worker.

## Avoid Long Tasks (>50ms)
Long tasks block input/paint. Break them up;
measure with the **Long Tasks API** via `PerformanceObserver`.
