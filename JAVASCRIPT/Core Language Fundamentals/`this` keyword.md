`this` refers to the **execution context** — i.e., _the object that owns the function being executed_.  
⚠️ But its value depends entirely on **how a function is called**, not where it’s defined.

## Implicit Binding
When a function is called as a method of an object, `this` refers to that object.
```js
const user = {
  name: "Kartik",
  greet() {
    console.log(this.name);
  }
};

user.greet(); // "Kartik"
```
- Here, `this` implicitly points to `user`.
- If you detach the function, the binding is lost:
```js
const greetFn = user.greet;
greetFn(); // undefined (in strict mode), or window/global in non-strict
```

---

## Explicit Binding (`call`, `apply`, `bind`)
Sometimes you want to **control what `this` points to**.

#### call
Invokes the function immediately, with a specific `this`.
```js
function greet(greeting) {
  console.log(`${greeting}, ${this.name}`);
}

const person = { name: "Kartik" };
greet.call(person, "Hello"); // Hello, Kartik
```

#### apply
Same as `call`, but arguments are passed as an array.
```js
greet.apply(person, ["Hi"]); // Hi, Kartik
```

#### bind
Returns a _new function_ permanently bound to the given `this`.
```js
const boundGreet = greet.bind(person, "Hey");
boundGreet(); // Hey, Kartik
```

---

## Arrow Functions and Lexical `this`
Arrow functions **do not have their own `this`**. Instead, they **lexically capture `this` from the surrounding scope**.
```js
const user = {
  name: "Kartik",
  normal: function () {
    console.log(this.name);
  },
  arrow: () => {
    console.log(this.name);
  }
};

user.normal(); // "Kartik"
user.arrow();  // undefined (because arrow `this` comes from module/global scope)
```

#### Inside Callbacks
This is where arrow functions shine:
```js
function Timer() {
  this.seconds = 0;

  // normal function loses `this` unless bound
  setInterval(function () {
    this.seconds++;
    console.log("Normal:", this.seconds);
  }, 1000);

  // arrow inherits `this` from Timer constructor
  setInterval(() => {
    this.seconds++;
    console.log("Arrow:", this.seconds);
  }, 1000);
}

new Timer();
```
- Normal function → `this` points to `window`/`global` (unless `bind`ed).
- Arrow function → `this` stays bound to the `Timer` instance.

---

## Gotchas
```js
//Global context
console.log(this); // window (browser), {} in Node
---------------------------------------------------------

//In Strict Mode
"use strict";
function f() {
  console.log(this);
}
f(); // undefined

---------------------------------------------------------

//Event Listeners

const btn = document.querySelector("button");
btn.addEventListener("click", function () {
  console.log(this); // button element
});
btn.addEventListener("click", () => {
  console.log(this); // outer scope (likely window)
});

---------------------------------------------------------

//Constructor Functions

function Person(name) {
  this.name = name;
}
const p = new Person("Kartik");
console.log(p.name); // Kartik

```