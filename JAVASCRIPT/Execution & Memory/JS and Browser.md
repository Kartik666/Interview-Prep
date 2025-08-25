**Summary:**  
When JS runs in a browser:

1. JS engine parses → compiles → executes.
2. Single-threaded execution via call stack.
3. Browser APIs (and [[Web Workers]] if any) handle async work.
4. [[JAVASCRIPT/Event Loop|Event Loop]] + task queues coordinate async tasks.
5. Rendering & JS compete for main thread time.
6. Engine optimizations keep code fast.
7. Security sandbox ensures safe execution.


### Where JavaScript Runs in a Browser

- Every browser (Chrome, Firefox, Safari, Edge) has a **JavaScript engine**.
    - **Chrome / Edge** → V8
    - **Firefox** → SpiderMonkey
    - **Safari** → JavaScriptCore (Nitro)

The engine’s job:
1. Parse JS code
2. Compile (or interpret) it
3. Execute it
4. [[Memory Management and Garbage Collection]]

### JavaScript Engine Internals

The engine is made of key components:
- **Parser → AST**
    - Source code is parsed into an Abstract Syntax Tree (AST).
- **Interpreter (Ignition in V8)**
    - Quickly converts AST into bytecode for execution.
- **JIT Compiler (TurboFan in V8)**
    - Hot code (frequently executed) is optimized into machine code.
- **Garbage Collector**
    - Frees memory from unreachable objects.

So, your JS code often starts interpreted, then gets optimized over time.

### Single-threaded Nature

JavaScript in browsers runs **on a single thread** — the **main thread**.
- Only **one piece of JS executes at a time**.
- No true parallel execution of JS code (though Web Workers allow background threads).
- This is why long-running JS can **block rendering and user interaction**.

### Execution Contexts & Call Stack

- **Global Execution Context** is created when your script loads.
- Every function call creates a **new Execution Context** pushed onto the **Call Stack**.
- When the function returns, its context is popped off.
👉 If the stack is busy, nothing else runs (UI freezes)

### [[Browser APIs]] vs JavaScript Engine

The JS engine alone doesn’t handle things like `setTimeout`, `fetch`, or DOM.
- Those are **Web APIs provided by the browser** (not part of JS itself).
- Examples:
    - DOM APIs (`document.querySelector`)
    - Timers (`setTimeout`)
    - Fetch/XHR
    - Geolocation, WebRTC, etc.

The engine **requests the browser** to perform those operations.


### Rendering Pipeline & Repaints

While JS runs, rendering is paused.  
Steps in rendering:
1. Parse HTML → DOM
2. Parse CSS → CSSOM
3. Combine → Render Tree
4. Layout → Painting → Compositing

If JS blocks the main thread, rendering delays → poor UX.


### Optimizations by Browsers

Modern engines apply optimizations:
- **Hidden classes & inline caching** → faster object property lookups.
- **Hot code optimization** → JIT compiles critical paths.
- **Garbage collection** → mark-and-sweep for memory cleanup.
- **Speculative optimizations** → but if assumptions break (e.g., type changes), code gets **de-optimized**.

### Security & Sandbox

- JS runs in a **sandboxed environment** — no direct access to file system, OS, or hardware (except via secure APIs).
- Same-Origin Policy (SOP) & CORS restrict data access between sites.
- Modern features (like WebAssembly, SharedArrayBuffer) are gated behind strict security checks.