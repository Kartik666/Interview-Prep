## Function Declarations vs Function Expressions
#### Function Declarations
- **Hoisted**: You can call them before they are defined.
- Bound to their name in the scope.
```js
console.log(greet("Kartik")); // Works
function greet(name) {
  return `Hello, ${name}`;
}
```

#### Function Expressions
- **Not hoisted** (only the variable is hoisted, not the function value).
- Can be anonymous or named
- Useful for passing as callbacks, assigning conditionally.
```js
const greet = function (name) { //anonymous
  return `Hello, ${name}`;
};

const f = function namedFn() {}; // named function expression
```


---

## Arrow Functions vs Normal Functions
**`this` binding**
- Arrows **don’t have their own `this`**; they close over the `this` of the surrounding scope.
- Normal functions: `this` depends on how the function is called.
```js
const obj = {
  name: "Kartik",
  normalFn: function () { console.log(this.name); },
  arrowFn: () => console.log(this.name)
};
obj.normalFn(); // Kartik
obj.arrowFn();  // undefined (this = global/outer scope)

```

`arguments` object
- Arrows **don’t have `arguments`**, normal functions do.
```js
function normal() { console.log(arguments); }
const arrow = () => console.log(arguments);
normal(1,2,3); // [1,2,3]
arrow(1,2,3);  // ReferenceError
```

Constructors
- Arrows **cannot be used with `new`** (no `[[Construct]]`).
- Normal functions can.
```js
function normal() { console.log(arguments); }
const arrow = () => console.log(arguments);
normal(1,2,3); // [1,2,3]
arrow(1,2,3);  // ReferenceError
```

---

## Default / Rest / Spread Parameters
#### Default Parameters
Provide fallback values if no argument is passed (or if `undefined` is passed).
```js
function greet(name = "Guest") {
  return `Hello, ${name}`;
}
console.log(greet()); // Hello, Guest
```

#### Rest Parameters (`...args`)
Collects remaining arguments into an array.
```js
function sum(...nums) {
  return nums.reduce((a, b) => a + b, 0);
}
console.log(sum(1, 2, 3, 4)); // 10
```

#### Spread Parameters
Expands an iterable into individual elements.
```js
const arr = [1, 2, 3];
console.log(Math.max(...arr)); // 3
```

---

## Higher-Order Functions (HOFs)
A function that:
- Takes another function as an argument, **or**
- Returns a function.
- Examples: **map**, **filter**, **reduce** → built-in HOFs

#### Real World Scenarios
**Logging & Debugging Wrappers**
You often want to log inputs/outputs of multiple functions without modifying them all.
```js
function withLogging(fn) {
  return function (...args) {
    console.log(`Calling ${fn.name} with`, args);
    const result = fn(...args);
    console.log(`Result:`, result);
    return result;
  };
}

const multiply = (a, b) => a * b;
const loggedMultiply = withLogging(multiply);

loggedMultiply(3, 4);
// Logs args and result
```

**Authentication/Authorization Guards**
Restrict function execution to authorized users.
```js
function withAuth(fn, role) {
  return function (user, ...args) {
    if (user.role !== role) {
      throw new Error("Unauthorized");
    }
    return fn(...args);
  };
}

function deleteUser(userId) {
  return `User ${userId} deleted`;
}

const adminDeleteUser = withAuth(deleteUser, "admin");

adminDeleteUser({ role: "admin" }, 123); // ✅ works
adminDeleteUser({ role: "guest" }, 123); // ❌ throws Unauthorized
```

**Retry Logic for Network Calls**
Wrap any function that might fail and retry automatically.
```js
function withRetry(fn, retries = 3) {
  return async function (...args) {
    let lastError;
    for (let i = 0; i < retries; i++) {
      try {
        return await fn(...args);
      } catch (err) {
        lastError = err;
      }
    }
    throw lastError;
  };
}

const fetchData = async (url) => {
  const res = await fetch(url);
  if (!res.ok) throw new Error("Network error");
  return res.json();
};

const fetchWithRetry = withRetry(fetchData, 3);
```

**Rate Limiting / Throttling**
Prevent expensive functions from being called too frequently.
```js
function throttle(fn, delay) {
  let last = 0;
  return function (...args) {
    const now = Date.now();
    if (now - last >= delay) {
      last = now;
      return fn(...args);
    }
  };
}

const logScroll = () => console.log("Scrolled!");
const throttledScroll = throttle(logScroll, 500);

window.addEventListener("scroll", throttledScroll);
```

**Currying for Configurable Utilities**
Partially apply arguments to create reusable functions.
```js
function withPrefix(prefix) {
  return function (str) {
    return `${prefix} ${str}`;
  };
}

const warn = withPrefix("⚠️ Warning:");
console.log(warn("Disk space low"));
// ⚠️ Warning: Disk space low
```

**Middleware Pipelines**
Chain transformations or validations.
```js
function withValidation(fn, validators) {
  return function (data) {
    for (const validate of validators) {
      if (!validate(data)) throw new Error("Validation failed");
    }
    return fn(data);
  };
}

const saveUser = (user) => `Saved ${user.name}`;
const validateName = (u) => !!u.name;
const validateAge = (u) => u.age > 18;

const safeSaveUser = withValidation(saveUser, [validateName, validateAge]);

safeSaveUser({ name: "Kartik", age: 31 }); // ✅
safeSaveUser({ name: "", age: 10 });       // ❌
```