## 1. Core Language Fundamentals
- [[JAVASCRIPT/Core Language Fundamentals/Introduction|Introduction]]
- [[Variables & Scope]]
    - `var`, `let`, `const`
    - Hoisting
    - Temporal Dead Zone
- [[Data Types]]
    - Primitives vs Reference types
    - Wrapper objects (`Number`, `String`, `Boolean`)
    - Type coercion (implicit, explicit)
    - Equality: `==` vs `===`
- [[Objects]]
    - Object creation patterns
    - `Object.create`, `Object.assign`, `Object.freeze`, `Object.seal`
    - Property descriptors & `Object.defineProperty`
- [[Shallow Copy & Deep Copy]]
- [[Functions]]
    - Function declarations vs expressions
    - Arrow functions vs normal functions
    - Default/rest/spread parameters
    - Higher-order functions
- [[`this` keyword]]
    - Implicit, explicit (`call`, `apply`, `bind`)
    - Arrow functions and lexical `this`

---

## 2. Execution & Memory
- JS & Browser
- Call Stack & Heap
- Lexical Environment & Scope Chain
- Closures
- Garbage Collection & Memory leaks

---

## 3. Advanced Objects & Prototypes
- Prototypal Inheritance
- Prototype chain
- `__proto__` vs `prototype`
- ES6 Classes
    - Class fields, private/public members
    - `extends` and `super`
- Mixins & Composition

---

## 4. Async JS
- Event Loop & Concurrency model
    - Call stack, Web APIs, Callback Queue, Microtask Queue
- Callbacks & Callback Hell
- Promises
    - States (`pending`, `fulfilled`, `rejected`)
    - Chaining & Error Handling
    - `Promise.all`, `Promise.race`, `Promise.allSettled`, `Promise.any`
- `async/await`
    - Error handling (`try...catch`)
    - Parallel vs Sequential execution
- Microtasks vs Macrotasks
- Real-world async flows (fetch, setTimeout, etc.)
- Workers

---

## 5. Browser & Web APIs
- DOM Manipulation
    - Document lifecycle
    - `querySelector`, `getElementById`, etc.
- Event System
    - Bubbling, Capturing
    - Event delegation
    - `stopPropagation`, `preventDefault`
- Timers: `setTimeout`, `setInterval`, `requestAnimationFrame`
- Storage
    - Cookies
    - `localStorage`, `sessionStorage`
    - IndexedDB
- BroadcastChannel API

---

## 6. Modules & Bundling
- ES6 Modules (`import`, `export`)
- CommonJS vs ESM
- Dynamic imports
- Tree-shaking
- Bundlers: Webpack, Vite, Parcel (conceptual)

---

## 7. Error Handling & Debugging
- `try...catch...finally`
- `throw` vs `Error` objects
- Custom errors
- Debugging in Chrome DevTools / Node.js Inspector

---

## 8. Advanced Patterns
- Functional Programming Concepts
    - Pure functions
    - Immutability
    - Currying
    - Partial application
    - Composition
- Object-Oriented Patterns
    - Constructor pattern
    - Factory pattern
    - Singleton
    - Observer (Pub/Sub)
- Module Pattern & Revealing Module
- Memoization & Caching
- Debounce & Throttle
- Proxy & Reflect API
- Generators & Iterators

---

## 9. Performance & Optimization
- Event loop optimizations
- Debouncing/Throttling
- Lazy loading
- Virtual DOM concept
- Memory leaks in JS
- Profiling & Performance measurement (`Performance API`)

---

## 10. Security in JS
- XSS basics (DOM sanitization)
- CSRF
- CORS
- `Content-Security-Policy

---

## 11. Networking
- Fetch
- Axios
- WebSockets
- SSE