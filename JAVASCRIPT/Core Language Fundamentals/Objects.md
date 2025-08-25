## Object creation patterns
#### Object literal (fastest to read/write)
```js
const user = { id: 1, name: "Kartik" };
// enumerable, writable, configurable by default
```

#### Factory function (encapsulation; easy composition)
```js
function createCounter(start = 0) {
  let value = start;                 // private
  return {
    inc() { value++; },
    get value() { return value; },   // accessor property
  };
}
const c = createCounter(); c.inc(); // c.value === 1
```

#### Constructor + prototype (memory-efficient methods; classic inheritance)
```js
function Person(name) { this.name = name; }     // `this` bound by `new`
Person.prototype.greet = function () { return `Hi ${this.name}`; };
const p = new Person("Ava");
```
Pitfall: calling `Person()` without `new` binds `this` to `global` (sloppy mode) or `undefined` (strict)
→ use `new.target` guard:
```js
function Person(name) {
  if (!new.target) return new Person(name);
  this.name = name;
}
```

#### ES6 class (syntax sugar over prototypes)
```js
class Person {
  #secret = 42;          // private field
  constructor(name) { this.name = name; }
  greet() { return `Hi ${this.name}`; }
}
```

#### `Object.create(proto, descriptors)` (precise prototype & descriptors)
```js
const dict = Object.create(null); // no prototype; safe “map” object
dict.ok = true; // no risk of prototype pollution
```

#### Mixins (share behavior without inheritance)
```js
const canLog = { log() { console.log(this.toString()); } };
class Box { toString() { return "[Box]"; } }
Object.assign(Box.prototype, canLog); // shallow copy of methods
new Box().log();
```


---

## Core utilities & their semantics

#### Object.create(proto, props)
- Creates an object with **exact prototype** and **optional property descriptors**.
- Great for dictionary objects (`Object.create(null)`) and fine-grained control.
```js
const user = Object.create(Object.prototype, {
  id: { value: 1, writable: false, enumerable: true, configurable: false },
});
```

```js
const obj = {a: 1};
const obj2 = Object.create(obj);
console.log(obj2.a); //1
```
- `obj2` first checks if it has a property `a`. 
- Since it doesn't find it, it looks up it's prototype and logs `1`

#### Object.assign(target, ...sources)
- **Shallow** copy/merge of **own enumerable** properties (string & symbol keys).
- Copies **values** (invokes getters on source; defines **data** properties on target). **Does not preserve** source descriptors or accessors.
- Calls setters on the target if present.
```js
const src = {
  get n() { return 7; } // getter invoked
};
const dst = {};
Object.assign(dst, src);
// dst has { n: 7 } as a data property (no getter)

//For preserving getters/setters or attributes → use `Object.getOwnPropertyDescriptors` + `Object.defineProperties`.
```

#### Object.freeze(obj)
Prevents extensions, sets **configurable: false** on all own props, and for **data** props sets **writable: false**. **Shallow**.
```js
const o = Object.freeze({ a: 1, nested: { x: 1 } });
o.a = 2;             // no-op (throws in strict mode)
o.nested.x = 2;      // still allowed (shallow freeze)
Object.isFrozen(o);  // true
```

#### Object.seal(obj)
Prevents extensions; sets **configurable: false** on all own props; **writable unchanged**.
```js
const o = Object.seal({ a: 1 });
o.a = 2;             // allowed (writable true)
delete o.a;          // false
Object.isSealed(o);  // true
```

#### Object.preventExtensions(obj)
Cannot add new props; existing props’ configurability/writability unchanged.
```js
const o = Object.preventExtensions({ a: 1 });
// o.b = 2; // no-op (throws in strict mode)
Object.isExtensible(o); // false
```

**Arrays:**
- `seal` → blocks `delete arr[i]` & descriptor changes; `length` remains writable; can still `push` if space exists (but pushing changes length → blocked because non-extensible).
- `freeze` → also makes indices & `length` non-writable → no `push/pop/splice`.


---

## Property descriptors & `Object.defineProperty`
### Property descriptor types
- **Data descriptor**: `{ value, writable, enumerable, configurable }`
- **Accessor descriptor**: `{ get, set, enumerable, configurable }`

> You cannot mix `value/writable` with `get/set`.

### Defaults
- With `defineProperty`, unspecified flags default to **false** (and value to `undefined`).
- With object literals / class fields, defaults are generally enumerable/writable/configurable **true** for data properties.

### Examples
```js
//Create a hidden (non-enumerable) read-only property
const user = {};
Object.defineProperty(user, "id", {
  value: 123,
  writable: false,
  enumerable: false,
  configurable: false
});

//Define computed (accessor) property
const point = { x: 1, y: 2 };
Object.defineProperty(point, "len", {
  get() { return Math.hypot(this.x, this.y); },
  enumerable: true
});

//Define multiple with `defineProperties`
Object.defineProperties(point, {
  x: { value: 3, writable: true, enumerable: true },
  y: { value: 4, writable: true, enumerable: true }
});

//Clone while preserving descriptors (and accessors)
function cloneWithDescriptors(obj) {
  const proto = Object.getPrototypeOf(obj);
  const descs = Object.getOwnPropertyDescriptors(obj);
  return Object.create(proto, descs);
}

//Make an object immutable-ish (shallow) with read-only, non-configurable props
function deepFreezeShallow(obj) {
  for (const key of Reflect.ownKeys(obj)) {
    const d = Object.getOwnPropertyDescriptor(obj, key);
    if ("value" in d) {
      Object.defineProperty(obj, key, { ...d, writable: false, configurable: false });
    } else {
      Object.defineProperty(obj, key, { ...d, configurable: false });
    }
  }
  return Object.preventExtensions(obj);
}
```


---

## Enumeration & introspection (commonly asked)
- Own keys (enumerable only): `Object.keys(obj)`
- Own keys (all string keys): `Object.getOwnPropertyNames(obj)`
- Own symbol keys: `Object.getOwnPropertySymbols(obj)`
- Own keys (strings + symbols): `Reflect.ownKeys(obj)`
- Prototype: `Object.getPrototypeOf(obj)` / `Object.setPrototypeOf(obj)`
- Ownership: `Object.hasOwn(obj, key)` (ES2022) ← prefer over `hasOwnProperty`
- Enumerability test: `obj.propertyIsEnumerable("k")`

**for…in** iterates over **enumerable own + inherited** keys → often surprising. Prefer `Object.keys` + `forEach`.


---

## Copying objects—correctly
- **Shallow copy (values only)**: `{ ...obj }` or `Object.assign({}, obj)`  
    (accessors become data properties; descriptors lost)
- **Preserve descriptors/accessors**: see `cloneWithDescriptors` above.
- **Deep copy**: `structuredClone(obj)` (built-in, handles Dates/Maps/Sets/typed arrays; not functions/DOM nodes).  
    `JSON.parse(JSON.stringify(obj))` loses `Date`, `Map/Set`, `Infinity`, `NaN`, `undefined`, symbols, functions.
For more detailed explanation on [[Shallow Copy & Deep Copy]]


---

## Choosing Between `Object.assign`, `Object.create`, and `Object.defineProperty`

#### Object.assign(target, ...sources)
👉 **When to use:**
- You want to **copy or merge properties** from one or more objects into another.
- Useful for **shallow cloning** or **merging configurations**.
- All enumerable own properties (including symbols) are copied **by value (primitives)** or **by reference (objects/arrays)**.
```js
const defaults = { dark: false, lang: "en" };
const userPrefs = { dark: true };

const settings = Object.assign({}, defaults, userPrefs);
console.log(settings); // { dark: true, lang: "en" }
```

⚠️ **Pitfalls:**
- Shallow copy only → nested objects still share references.
- Doesn’t preserve property descriptors (getters/setters, `writable`, `configurable`, etc.).

✅ **Use `Object.assign` when:**
- You want a **quick merge or clone**.
- You don’t care about property descriptors.
- Example: Merging configs, extending objects in React props, etc.

#### Object.create(proto, descriptors)
👉 **When to use:**
- You need to **create a new object with a specific prototype**.
- Cleaner alternative to `new` for prototype-based inheritance.
- Allows defining properties with descriptors at creation time.
```js
const animal = { speak() { console.log("sound"); } };
const dog = Object.create(animal, {
  name: { value: "Rover", writable: true }
});

dog.speak(); // sound
console.log(dog.name); // Rover
```

⚠️ **Pitfalls:**
- Prototype chain can cause confusion in large systems (shadowing vs inherited props).
- If descriptors are not passed, properties are not created — just a bare prototype.

✅ **Use `Object.create` when:**
- You want **prototype inheritance** without classes.
- You’re building **object hierarchies** (polyfills, custom OOP).
- You want to create **null-prototype objects** (safe dictionaries).
```js
const dict = Object.create(null);
dict.apple = "fruit";
console.log(Object.getPrototypeOf(dict)); // null (no prototype pollution)
```

#### Object.defineProperty(obj, key, descriptor)
👉 **When to use:**
- You need **fine-grained control** over how a property behaves.
- Useful for **non-enumerable props, read-only values, getters/setters, or immutability guarantees**.
```js
const user = {};
Object.defineProperty(user, "id", {
  value: 123,
  writable: false,
  enumerable: false,
  configurable: false
});

console.log(user.id); // 123
user.id = 456; // silently ignored (strict mode: TypeError)
console.log(Object.keys(user)); // [] → not enumerable
```

⚠️ **Pitfalls:**
- Default descriptor flags are `false`, so you must explicitly set `writable`, `configurable`, etc.
- More verbose than `Object.assign`.

✅ **Use `Object.defineProperty` when:**
- You want **read-only constants**.
- You need **hidden (non-enumerable) properties**.
- You’re implementing **data encapsulation** (e.g., frameworks, internal APIs).
- You’re building **polyfills** (e.g., `Array.prototype.map` with non-enumerable definition).

---
## Property/Method on a object vs on it's Prototype

#### Adding properties/methodds on an object
When you add a property or method **directly** to an object, it belongs **only** to that object.
```js
function Person(name) {
  this.name = name;
  this.sayHi = function() {   // Directly on the object
    console.log(`Hi, I'm ${this.name}`);
  };
}

const p1 = new Person("Alice");
const p2 = new Person("Bob");

console.log(p1.sayHi === p2.sayHi); // ❌ false (two different function instances)
```
- **Each object gets its own copy** of the property or method.
- This consumes **more memory** if many objects are created.
- Best for **object-specific data** (e.g., `this.name`).

#### Adding properties/methods on the prototype
When you add a property/method to the **prototype**, all instances share the same method via **prototype chain lookup**.
```js
function Person(name) {
  this.name = name;
}

Person.prototype.sayHi = function() {   // On the prototype
  console.log(`Hi, I'm ${this.name}`);
};

const p1 = new Person("Alice");
const p2 = new Person("Bob");

console.log(p1.sayHi === p2.sayHi); // ✅ true (same shared function)
```
- Methods/properties defined on the **prototype** are **shared** across all instances.
- Saves memory (only one function exists).
- Changes to prototype methods reflect in **all instances**.
- Good for **behavior/methods** that all objects of the same type should have.

👉 **Rule of thumb**:
- Put **data properties** directly on the object.
- Put **methods** (shared behavior) on the prototype.

---
## Interview Questions

```js
Object.assign({}, {a:1}, {a:2}); // {a: 2} -> The last source wins
------------------------------------------------------------------------
const a = { x: { y: 1 } };
const b = {};
Object.assign(b, a);
b.x.y = 2;
console.log(a.x.y);
// 2 -> Because it’s a shallow copy, both `a.x` and `b.x` point to the same object.
------------------------------------------------------------------------
const obj = Object.freeze({ inner: { a: 1 } });
obj.inner.a = 2; // Works! because freeze is shallow.
------------------------------------------------------------------------
const obj = {};
Object.defineProperty(obj, "x", { value: 10, writable: false });
obj.x = 20; 
console.log(obj.x); // 10
```