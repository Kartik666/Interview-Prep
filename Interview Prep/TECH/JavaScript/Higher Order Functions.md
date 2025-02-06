A function that receives another function as an argument or returns a function or both.

```
function HOF(func) {
	func();
}

function multiplyBy(factor) {
	return function(num) {
		number * factor;
	}
}
```