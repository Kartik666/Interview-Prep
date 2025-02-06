Variable Scopes:
	var has functional block scope
	let and const are code block scope
	```
	var var1 = "var1";
	let var2 = "var2";
	const var3 = "var3";
	function print() {
		var var4 = "var4";
		let var5 = "var5";
		const var6 = "var6";
		console.log(var1); //var1
		console.log(var2); //var2
		console.log(var3); //var3
		console.log(var4); //var4
		console.log(var5); //var5
		console.log(var6); //var6
	}
	if(true) {
		var var7 = "var7";
		let var8 = "var8";
		const var9 = "var9";
		console.log(var7); //var7
		console.log(var8); //var8
		console.log(var9); //var9
	}
	console.log(var1); //var1
	console.log(var2); //var2
	console.log(var3); //var3
	console.log(var4); //undefined -  declared inside functional block
	console.log(var5); //undefined -  declared inside functional block
	console.log(var6); //undefined -  declared inside functional block
	console.log(var7); //var7 - declared inside code block
	console.log(var8); //undefined - declared inside code block
	console.log(var9); //undefined - declared inside code block
	```
Scope Chain
	1. Local Scope
	2. Any outer functions
	3. Global Scope

	```
	let age = 10; //global scope
	function outer() {
		let age = "ageless"; //outer function scope
		function inner() {
			let age = 99; //local scope
			console.log(age); //99
		}
		inner();
	}
	```
Javascript is Static or Lexical Scope

	```
	let animal = "Lion";
	
	function printAnimal() {
		console.log(animal)
	}
	
	function alsoPrintAnimal() {
		let animal = "Tiger";
		printAnimal();
	}
	
	printAnimal(); //Lion
	alsoPrintAnimal(); //Lion
	```
Hoisting
	var variable declarations and functions are hoisted to the top of their function scope.
	So until the variable is declared it's value will be *undefined*
	NOTE:
		- Only Declarations are hoisted and not Definitions.
		- let variables are not hoisted (error: cannot access before initialization). Techincally let variables are hoisted but they are in a "Temporal Dead Zone" until they are defined.
		- const variables need to be defined while declaring.
	
	```
		var greet = "Hey";	
		console.log(greet); // Hey
	```
	```
		console.log(greet); // undefined
		var greet2 = "Hi";
		
		This is same as:
		var greet2 = undefined;
		console.log(greet2);
		// undefined because only declaration is hoisted and not definition
		greet2 = "Hi";
	```
	```
		console.log(greet) //undefined
	```
	```
	console.log(greet);//cannot access 'greet' before initialization
	let greet = "Hey";
	```
IIFE (Immediately Invoked Function Expressions)
	```
	var name = "KG";
	(function() {
		var name = "Kartik";
		console.log(name); //Kartik
	})()
	console.log(name);//KG
	```