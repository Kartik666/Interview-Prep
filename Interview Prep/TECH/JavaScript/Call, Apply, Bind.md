**Call**
the `call()` method is used to invoke a function with a specified `this` context and arguments. It allows you to call a method from one object on another object.

```
function greet(greeting, punctuation) {
    console.log(greeting + ', ' + this.name + punctuation);
}

const person = { name: 'Alice' };

greet.call(person, 'Hello', '!');

```

**Apply**
the `apply()` method is similar to `call()`, as it allows you to invoke a function with a specified `this` context, but the key difference is in how arguments are passed. While `call()` passes arguments individually, `apply()` takes them as an array (or array-like object).

```
function greet(greeting, punctuation) {
    console.log(greeting + ', ' + this.name + punctuation);
}

const person = { name: 'Alice' };

greet.apply(person, ['Hello', '!']);

```

**Bind**
the `bind()` method creates a new function that, when called, has its `this` context set to the specified value. Unlike `call()` and `apply()`, `bind()` does not immediately invoke the function. Instead, it returns a new function with a permanently bound `this` value and optionally prepends arguments.

```
function greet(greeting, punctuation) {
    console.log(greeting + ', ' + this.name + punctuation);
}

const person = { name: 'Bob' };

const greetBob = greet.bind(person, 'Hello'); //Partial arguments can be passed
greetBob('!'); // Output: Hello, Bob!


```