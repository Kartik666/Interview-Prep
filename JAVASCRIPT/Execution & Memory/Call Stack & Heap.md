JavaScript is a **single-threaded, synchronous** language at its core (before async/event loop comes into play). That means **one call stack, one heap**.

## The Call Stack (Execution Context Stack)
The **call stack** is a data structure (LIFO – Last In, First Out) that tracks **where in the program execution currently is**.

Every time a function is invoked:
- A new **execution context** is created (function scope, variables, `this` binding, etc.).
- That context is **pushed** onto the stack.
- When the function returns, the context is **popped**.

```js
function c() {
  console.log("c");
}
function b() {
  c();
}
function a() {
  b();
}
a();
```
Call Stack trace:
1. `a()` pushed
2. `b()` pushed
3. `c()` pushed
4. `console.log` pushed → executed → popped
5. `c()` popped
6. `b()` popped
7. `a()` popped

💡 **Errors like `RangeError: Maximum call stack size exceeded`** happen when recursion fills the stack (stack overflow).

---
## The Heap (Memory Allocation)
The **heap** is where **objects and reference types** live.
- Unlike primitives (stored on the stack), objects/arrays/functions are stored in the heap.
- The stack holds **references (pointers)** to them.

```js
let num = 42;         // primitive → stored directly on stack
let obj = { x: 10 };  // object → stored in heap
let arr = [1, 2, 3];  // array → stored in heap
```

What happens:
- `num` is stored directly in the stack.
- For `obj` and `arr`, only **references** are in the stack → they point to the actual data in the heap.

---
## How Call Stack & Heap Work Together
```js
function greet() {
  const name = "Alice";       // primitive → stack
  const details = { age: 25 } // object → heap
  sayHello(details);
}

function sayHello(info) {
  console.log("Hello", info.age);
}

greet();
```

1. `greet()` pushed on call stack
    - `name` stored on stack
    - `details` stored in heap → reference kept in stack
2. `sayHello()` pushed on call stack
    - Receives reference to `details` (not a copy!)
3. `console.log` executes → popped
4. Functions return → popped

---
## Stack vs Heap Performance
- **Stack** is fast (small, fixed-size memory, contiguous).
- **Heap** is slower (dynamic memory, fragmentation possible).

---
## Tricky Question
What gets logged here, and why?
```js
function outer() {
  let count = 0; // primitive → stack
  const user = { name: "Alice" }; // object → heap

  function inner() {
    count++;
    user.name = "Bob";
    console.log(count, user.name);
  }

  return inner;
}

const fn1 = outer();
const fn2 = outer();

fn1(); // 1 "Bob"
fn1(); // 2 "Bob"
fn2(); // 1 "Bob"
```

#### Reasoning
- **`outer()` call (for `fn1`)**
    - Creates a new execution context.
    - `count = 0` → stored in stack (inside closure scope).
    - `user = { name: "Alice" }` → stored in heap, reference in stack.
    - Returns `inner` (closure) → keeps a reference to `count` & `user`.
- **`outer()` call (for `fn2`)**
    - New execution context again (independent from `fn1`).
    - A **new `count` (0)** and **new `user` object** allocated separately.
- **First `fn1()` call**
    - `count = 0 → 1`
    - `user.name = "Bob"`
    - Logs: `1 "Bob"`
- **Second `fn1()` call**
    - Uses the same closure from first `outer()`
    - `count = 1 → 2`
    - `user.name = "Bob"` (already Bob, stays Bob)
    - Logs: `2 "Bob"`
- **`fn2()` call**
    - Different closure (fresh `outer()` execution)
    - Its own `count = 0 → 1`
    - Its own `user.name = "Bob"`
    - Logs: `1 "Bob"`