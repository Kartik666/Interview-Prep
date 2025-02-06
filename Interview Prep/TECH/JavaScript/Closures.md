A closure is a function that "remembers" and retains access to its lexical scope, even when the function is executed outside that scope.
	```
	function outerFunc() {
		let outerVar = "Outer Variable";
		return function innerFunc() {
			return outerVar;
		}
	}
	const myClosure = outerFunc();
	console.log(myClosure()); //Outer Variable
	```
Common Use Cases of Closures:
	1. **Data Privacy**: Closures can create private variables that are not directly accessible from outside a function.
	2. **Event Handlers**: Closures are frequently used in event handlers to retain access to variables.
	3. Currying

Factory Functions:
	```
	function createExponentFunc(exponent) {
		return function(base) {
			return base ** exponent;
		}
	}
	const square = createExponentFunc(2);
	const cube = createExponentFunc(3);
	console.log(square(2)); //4
	console.log(cube(2)); //8
	```

Event Handlers:
	```
		function createCounterButton(id) {
			let count = 0;
			const elem = document.getElementById("button1")
			elem.addEventListener("click", () => {
				count++;
			}) 
		}
		const button1 = createCounterButton("button1");
		const button2 = createCounterButton("button2");
		const button3 = createCounterButton("button3");
	```

