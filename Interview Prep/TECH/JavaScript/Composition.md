Mechanism of combining multiple functions  to build a more complicated one.
When composing functions together, it's often best to not use methods, but instead create independent functions with minimal arguments.

```
function compose(...funcArgs) {
	return function(data) {
		return funcArgs.reduceRight((val, func) => func(val), data);
	}
}

function lowerCase(str) {
	return str.toLowerCase();
}

function splitWords(str) {
	return str.split(" ");
}

function joinWithDash(arr) {
	return arr.join("-");
}

const sluggify = compose(joinWithDash, splitWords, lowerCase);
sluggify("Fancy Product 12"); // fancy-product-12
```