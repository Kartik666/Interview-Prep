## JSON.parse(JSON.stringify(obj))

#### ➕ Pros:
- Simple, built-in (no imports needed)
- Handles deeply nested structures
- Fast for pure JSON data

#### ➖ Limitations:
- ❌ Loses undefined, functions, Symbol, BigInt
- ❌ Date becomes string
- ❌ RegExp becomes plain object
- ❌ Circular references will throw an error
- ❌ Loses class instances, prototype chain


---

## structuredClone(obj)
#### ➕ Pros:
- Handles Date, Map, Set, ArrayBuffer, typed arrays, etc.
-  Handles circular references
-  Handles deeply nested structures
-  Preserves object structure accurately
#### ➖ Limitations:
- ❌ Not available in all environments (older browsers, some Node versions < 17) 
- ❌ Doesn’t support function, DOM elements, or Error objects**
```js
const obj = {name: "Kartik", greet: () => {}}  
const ob2 = structuredClone(obj);  
//Error: DataCloneError: function could not be cloned.
```


---

## Object.assign({}, obj) or { ...obj } (Spread Operator)
#### ➕ Pros:
 - Simple and fast
 - Good for shallow copies
#### ➖ Limitations:
- ❌ Not a deep copy
- ❌ Nested objects/arrays still share references



---

## lodash.cloneDeep()
#### ➕ Pros:
- Handles deeply nested structures
-  Preserves arrays, dates, class instances, etc.
- Supports circular references
#### ➖ Limitations:
- ❌ External dependency (adds to bundle size)
- ❌ Slightly slower than JSON for basic objects



---

## Summary

| Situation                                 | Recommended Method               |
| ----------------------------------------- | -------------------------------- |
| Simple JSON-safe objects                  | JSON.parse(JSON.stringify())     |
| Complex data (Map, Date, circular, typed) | structuredClone() or cloneDeep() |
| Full control & customization needed       | Manual recursive copy            |
| Performance matters & only shallow needed | Spread / Object.assign()         |
