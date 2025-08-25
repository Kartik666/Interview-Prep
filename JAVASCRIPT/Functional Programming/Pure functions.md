First class functions:
In JS, Functions are first class objects. It means functions can be treated as any other value.

Pure Functions:
1. Should always give the same result for the same arguments.
2. Should not depend on mutable state.
3. Should be side-effect free. (writing to console or log file, re-assigning variable etc)

Impure Function Example:
```js
let value = 2;
function square(num) {
 value = num * num;
 return value
}
//Has side-effect
```

Pure Function Example:
```js
function square(num) {
 return num * num;
}
```