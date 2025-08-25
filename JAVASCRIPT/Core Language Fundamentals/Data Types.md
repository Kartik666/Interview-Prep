## Primitives (Stack memory)
7 primitive types:
- `string`
- `number`
- `boolean`
- `null`
- `undefined`
- `symbol` (ES6)
- `bigint` (ES11)

## Reference Types (Heap memory)
- **Objects (including arrays, functions)**.
- Stored **by reference** (in heap).
- Assignment copies the **reference**, not the value.
- Mutations affect all references.

👉 **Key Gotcha**:
```js
console.log([] == []);   // false (different references)
console.log({} == {});   // false
```

## Wrapper Objects
Primitives (`string`, `number`, `boolean`) have **object wrappers** (`String`, `Number`, `Boolean`).  
JS **autoboxes** primitives when calling methods.
```js
let x = "hello";         // primitive
let y = new String("hello"); // wrapper object

console.log(typeof x); // "string"
console.log(typeof y); // "object"

console.log(x == y);   // true (y is coerced to primitive)
console.log(x === y);  // false (different types)

```

## Type Coercion
#### Implicit Coercion
Happens in operations like `+`, comparisons, `==`.
```js
console.log(1 + "2");     // "12"  (number → string)
console.log("5" - 1);     // 4     (string → number)
console.log(true + 1);    // 2     (true → 1)
console.log(false == 0);  // true
console.log("" == 0);     // true

//Special Cases
console.log([] + []);     // ""   (array → "")
console.log([] + {});     // "[object Object]"
console.log({} + []);     // 0 or "[object Object]" depending on context
console.log(null + 1);    // 1
console.log(undefined + 1); // NaN
```

#### Explicit Coercion
Done intentionally via functions/operators.
```js
String(123);     // "123"
Number("123");   // 123
Boolean(0);      // false

+"123"           // 123
!!"hello"        // true
```

## Equality: `==` vs `===`
#### `==` (Abstract Equality)
- Performs **type coercion** before comparison.
- Rules are complex, but key ones:
    - `null == undefined` → true
    - `true == 1` → true
    - `false == 0` → true
    - `"" == 0` → true
    - Object compared to primitive → object converted to primitive (`toString` / `valueOf`)
```js
console.log("5" == 5);      // true
console.log(0 == false);    // true
console.log([] == "");      // true
console.log([1] == 1);      // true
console.log(null == undefined); // true
console.log(NaN == NaN);    // false
```

#### `===` (Strict Equality)
No coercion → values must be **same type & value**.
```js
console.log("5" === 5);   // false
console.log(0 === false); // false
console.log(null === undefined); // false
```

#### Special Case: NaN
```js
console.log(NaN === NaN);   // false
console.log(Object.is(NaN, NaN)); // true
```

## Takeaways
1. **Primitive vs Reference**
    - Primitives compared by value, objects by reference.
    - Watch out for `[] == []` → false.
2. **Wrapper objects**
    - Auto-boxing lets you call methods on primitives.
    - `new String("x") !== "x"`.
3. **Coercion traps**
    - `"5" - 1` → 4, but `"5" + 1` → "51".
    - `[] == 0` → true, `[] === 0` → false.
4. **Equality**
    - Always prefer `===` to avoid coercion surprises.
    - Know the few exceptions (`null == undefined`, `NaN !== NaN`).


---
## Output Based Questions
```js
let a = [1, 2, 3];
let b = a;
b.push(4);
console.log(a, b);
// Both show [1,2,3,4]
// Because arrays are reference types → b points to same object.
----------------------------------------------------
console.log({} !== {}); //true
console.log([] !== []); //true
/*
- Each object/array literal creates a **new reference**.
- Objects/arrays are compared **by reference**, not value.
*/
----------------------------------------------------
//How would you safely compare objects?
let o1 = { a: 1 };
let o2 = { a: 1 };
/*
- Use `JSON.stringify(o1) === JSON.stringify(o2)` (naive).
- Or deep equality libraries (`lodash.isEqual`).
*/
----------------------------------------------------
let x = "hello";
let y = new String("hello");
console.log(x == y); //true; x == y (coerced to primitive)
console.log(x === y); //false; x (string primitive) !== y (object)
----------------------------------------------------
let b = new Boolean(false);
if (b) console.log("Runs!"); //Runs!
// Logs "Runs!" because objects are always truthy, 
// even if Boolean object wraps `false`.
----------------------------------------------------
console.log([] + []); //""; [] → "" when stringified
console.log([] + {}); //"[object Object]"; {} → "[object Object]"
console.log({} + []); //0; Treated as empty block + [] → 0
console.log({} + {}); //"[object Object][object Object]"
----------------------------------------------------
console.log("5" - 2);  // 3
console.log("5" + 2);  // "52"
/*
- `-` only works on numbers → string coerced to number.
- `+` works for both numbers & strings → string wins → concatenation.
*/
----------------------------------------------------
console.log([] == 0);   // true
console.log([0] == 0);  // true
console.log([1] == 1);  // true
console.log([2] == 2);  // true
/*
- Array → primitive conversion calls `.toString()`.
- `[] → "" → 0`
- `[0] → "0" → 0`
- `[1] → "1" → 1`
*/
----------------------------------------------------
console.log(null == undefined);
console.log(null === undefined);
/*
true  // == treats them as equal (special case in spec)
false // === compares type also

*/
----------------------------------------------------
console.log(NaN == NaN);
/*
- By spec, **NaN is not equal to anything**, not even itself. 
- Use `Number.isNaN()` or `Object.is(NaN, NaN)`.
*/
----------------------------------------------------
console.log(0 == false); //true   -> false → 0, 0 == 0
console.log(0 === false); //false  -> different types
console.log("" == false); //true   -> "" → 0, false → 0
console.log([] == false); //true   -> [] → "" → 0, false → 0
console.log([0] == false); //true   -> [0] → "0" → 0, false → 0
----------------------------------------------------
console.log("0" == false); //true   -> "0" → 0, false → 0
console.log("0" === false); //false  -> strict check (string vs boolean)
----------------------------------------------------
console.log([] == ![]);
/*
- `![]` → `false` (any object is truthy).
- So expression is `[] == false`.
- `[] → "" → 0`, `false → 0`.
- So `0 == 0` → true. ✅
*/
----------------------------------------------------
console.log(Object.is(+0, -0)); // ?
console.log(+0 === -0);         // ?
/*
false // Object.is distinguishes +0 and -0
true  // === treats them as equal
*/
----------------------------------------------------
console.log(null >= 0); // true
console.log(null > 0);  // false
console.log(null == 0); // false
/*
- `>=` and `<` comparisons convert `null` → `0`.
- But `==` only makes `null` equal to `undefined`.
*/
```