Generator functions are a special type of function that can pause its execution and later resume from where it paused. They are defined using the `function*` syntax and allow the use of the `yield` keyword to return values incrementally.

```js
function* generatorFunction() {
    yield 'First value';
    yield 'Second value';
    return 'Final value';
}

const generator = generatorFunction();

console.log(generator.next()); // { value: 'First value', done: false }
console.log(generator.next()); // { value: 'Second value', done: false }
console.log(generator.next()); // { value: 'Final value', done: true }
console.log(generator.next()); // { value: undefined, done: true }
```

Why Generators?
	1. **Iterating Over Large Datasets**:
		Generators can be used to produce values on demand, which is helpful when working with large or potentially infinite data sets.
	2. **Custom Iterators**:
		Generators can simplify the creation of custom iterators.