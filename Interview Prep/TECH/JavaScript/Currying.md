A curried function can be called with any number of arguments.
If you call it with fewer arguments than it takes, it returns a partial which you can then call with remaining arguments.
Simple Example:

	```
	function add(a, b, c) {
		return a + b + c;
	}
	
	add(1,2,3); // 6
	
	function addCurry(a) {
		return function(b) {
			return function(c) {
				return a + b + c;
			}
		}
	}
	
	addCurry(1)(2)(3); // 6
	```
Advanced Currying:
	```
	function add3(x, y, z) {
		return x + y + z
	}
	
	function curry(fn) {
		return curriedFunc(...args) {
			if(args.length >= fn.length) {
				return fn.apply(this, args)
			} else {
				return function(...args2) {
					return curriedFunc.apply(this, args.concat(args2))
				}
			}
		}
	}
	
	const curriedAdd = curry(add3);
	curriedAdd(1,2,3); // 6
	curriedAdd(1)(2)(3); // 6
	const add1 = curriedAdd(1); // returns a function with x = 1 in add3 function
	const addRest = add1(2, 3); // 6
	```