It's the process of building software by composing pure functions, avoiding shared state, mutable data, and side effects.
Some examples of functional programming methods: map, filter, find, some/every, reduce

Functional Programming avoids:
1. Looping
2. Mutation and shared state
3. Variable declaration

Imperative Programming vs Functional Programming:
1. Imperative Programming:
	Definition: Focuses on describing how a program should execute tasks by providing step-by-step instructions.
	
	Characteristics
	✅ Uses loops (for, while).
	✅ Relies on mutable variables (let, var).
	✅ Uses explicit state changes (obj.property = value).
	✅ Side effects are common (console.log, modifying DOM).
	```js
	//Squaring Numbers
	const numbers = [1, 2, 3, 4, 5];
	const squaredNumbers = [];
	for (let i = 0; i < numbers.length; i++) {
	    squaredNumbers.push(numbers[i] * numbers[i]);
	}
	console.log(squaredNumbers); // Output: [1, 4, 9, 16, 25]
	
	```
2. Functional Programming:
	**Definition**: Focuses on describing _what_ the program should do, using **pure functions** and avoiding state mutations.

	### **Characteristics**
	
	✅ Uses **higher-order functions** (`map`, `filter`, `reduce`).  
	✅ Favors **immutability** (`const`, avoiding reassignment).  
	✅ Uses **pure functions** (functions without side effects).  
	✅ Encourages **declarative code** (express _what_ to do, not _how_).
	```js
	//Squaring Numbers
	const numbers = [1, 2, 3, 4, 5];
	const squaredNumbers = numbers.map(num => num * num);
	console.log(squaredNumbers); // Output: [1, 4, 9, 16, 25]
	```

When to Use Each?
✔ Use Imperative JS when dealing with DOM manipulation, step-by-step logic, or performance-critical code (e.g., game loops).
✔ Use Functional JS for data transformation, working with React/Redux, and making maintainable, reusable code.