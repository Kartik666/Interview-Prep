## var
- Function-scoped (or globally scoped if declared outside a function).
- Can be **redeclared** and **updated** in the same scope.
- Gets **hoisted** and initialized with `undefined`
```javascript
function test() {
  console.log(a); // undefined (hoisted, but not initialized)
  var a = 10;
  console.log(a); // 10
}
test();

```

##### Gotchas
***var*** ignores the block scope
```js
if (true) {
  var x = 100;
}
console.log(x); // 100
```

## let
- **Block-scoped**.
- Can be **updated**, but not redeclared in the same scope.
- Hoisted, but not initialized → **Temporal Dead Zone (TDZ)** applies.
- Safer default for mutable variables.
```js
if (true) {
  let x = 10;
  console.log(x); // 10
}
// console.log(x); // ReferenceError (block scoped)
```

## const
- **Block-scoped** like `let`.
- Must be initialized at declaration.
- Cannot be reassigned, but its **contents can still mutate** (for objects/arrays).
```js
const arr = [1, 2, 3];
arr.push(4); // ✅ works
// arr = [5, 6]; // ❌ TypeError: Assignment to constant variable

```


---

## Hoisting
- All variable declarations (`var`, `let`, `const`, and function declarations) are **hoisted to the top** of their scope.
- Key difference is **initialization**:
    - `var` → hoisted & initialized to `undefined`.
    - `let`/`const` → hoisted but not initialized → accessing before declaration throws error.
    - Functions → fully hoisted (can call before declaration).
```js
console.log(a); // undefined
var a = 5;

console.log(b); // ReferenceError (TDZ)
let b = 10;

console.log(c); // ReferenceError (TDZ)
const c = 20;

foo(); // Works: function hoisting
function foo() {
  console.log("Function is hoisted!");
}

```

## Temporal Dead Zone (TDZ)
- **Time between hoisting and initialization** of `let`/`const`.
- Accessing a variable in TDZ throws a **ReferenceError**.
- Exists from start of scope → until execution reaches the declaration.
```js
{
  // TDZ for `x` starts here
  // console.log(x); // ReferenceError
  let x = 10; // TDZ ends here
  console.log(x); // 10
}

```
**Why TDZ?**
- Prevents accidental access to uninitialized variables.
- Enforces safer, predictable code.


---

## Output Based Questions
```js
console.log(a); //undefined   
var a = 10;

console.log(b); //ReferenceError (TDZ)
let b = 20;

console.log(c); //ReferenceError (TDZ)
const c = 30;

-------------------------------------------
function test() {
  console.log(x); //undefined
  var x = 5;
  console.log(x); //5
}
test();

-------------------------------------------
if (true) {
  var x = 42;
}
console.log(x); //42
-------------------------------------------
let x = 1;
{
  console.log(x); //ReferenceError (TDZ)
  let x = 2;
}
-------------------------------------------
const user = { name: "Alice" };
user.name = "Bob";
console.log(user);

user = { name: "Charlie" };

/*
{ name: "Bob" }
TypeError: Assignment to constant variable
*/
--------------------------------------------
function test() {
  console.log(a); //undefined
  console.log(b); //ReferenceError (TDZ)

  var a = 10;
  let b = 20;
}
test();
--------------------------------------------
"use strict";
{
  foo(); 
  function foo() { console.log("foo"); }
}
/*
ES6+ strict mode: ReferenceError (function behaves like `let` in block → TDZ).
Non-strict mode (older JS engines): `"foo"`.
*/
---------------------------------------------
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
/*
3
3
3
*/
----------------------------------------------
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
/*
0
1
2
*/
----------------------------------------------
var x = 1;
var x = 2;
console.log(x); //2

let y = 1;
let y = 2; //SyntaxError: Identifier 'y' has already been declared
-----------------------------------------------
console.log(typeof a); 
let a = 10;

//ReferenceError
-----------------------------------------------
function foo(x = y, y = 2) {
  console.log(x, y);
}
foo();
//ReferenceError
//`y` is not initialized when `x = y` is evaluated.
-----------------------------------------------
{
  console.log(myVar); //ReferenceError (TDZ)
  let myVar = 100;
}
-----------------------------------------------
function test() {
  console.log(a); //undefined
  var a = 1;

  console.log(b); //ReferenceError  (TDZ)
  let b = 2;
}
test();
----------------------------------------------
(function() {
  console.log(a); //undefined
  var a = 10;
  console.log(a); //10
})();
-----------------------------------------------
{
  const a = 10;
  var b = 20;
}
console.log(a); //ReferenceError (a is block-scoped)
console.log(b); //20 (var leaks out)
--------------------------------------------------
x = 10;
console.log(x); //10
var x;

x = 10;
console.log(x); //ReferenceError (TDZ)
let x;
--------------------------------------------------
for (const i = 0; i < 3; i++) {
  console.log(i); //TypeError: Assignment to constant variable
}


```