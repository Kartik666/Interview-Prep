The process of executing a function with some or all of its arguments. The partially applied function then gets returned for later use.
Ex: bind

```js
function multiply(a, b) {
	return a * b;
}

const double = multiply.bind(null, 2);
const triple = multiply.bind(null, 3);

double(4);// 8
triple(2);// 6
```

Custom Partial Function:
```js
function multiply(a, b) {
	return a * b;
}

function partial(func, ...fixedArgs) {
	return function(...remainingArgs) {
		return func(...fixedArgs, ..remainingArgs)
	}
}
const double = partial(multiply, 2);
const triple = partial(multiply, 3);

double(4);// 8
triple(2);// 6
```