**The `new` keyword**
The `new` keyword does 4 things:
1. Creates an empty object
2. Sets `this` to be that object
3. Return that object (Return `this`)
4. Creates a link to the object's prototype

**PROTOTYPES**
**Prototypes** are a powerful feature that allows objects to inherit properties and methods from other objects. Each JavaScript object has a **prototype**, which is another object that serves as a template from which it inherits methods and properties.

Key Concepts of JavaScript Prototypes:
1. **Prototype Chain**:
	- When you try to access a property or method on an object, JavaScript will first look for it on the object itself. If it does not find it, it will look up the prototype chain until it reaches the top (`null`), which indicates the end of the chain.
	- This mechanism allows objects to share behaviours and properties without duplicating them.
2. **Prototype Property (`prototype`)**:
	- In JavaScript, functions have a special property called `prototype`. It is used to define properties and methods that should be shared across instances created by a constructor function.
	- The `prototype` property is not directly accessible on objects created from a function; it is used internally by JavaScript for the inheritance mechanism.
3. **`__proto__` Property**:
	- All objects have an internal property called `__proto__` (except `Object.prototype`, which has `null`). This property points to the object's prototype.
	- While it is not recommended for direct use in modern code, it helps to understand how objects are linked in the prototype chain.

```js
class Dog {
	constructor(name, breed) {
	  	this.name = name;
	    this.breed = breed;
	}

	//Will be defined on the object
	this.sleep = function() {
		console.log(`${this.name} is sleeping`);
	}

	//Will be defined in the prototype
	bark() {
	  console.log(`${this.name} is barking!!!`)
	}
}

const dog1 = new Dog('dog1', 'breed1');
console.log(dog1);
//Output:
{
    "name": "dog1",
    "breed": "breed1",
    "sleep": f(),
    [[Prototype]]: Object
}
```

Methods created in the prototype (bark()) will not create separate copies for every instance created.
Whereas this.bark is created every time a new instance is created of the class
```js
const elton = new Dog('elton', 'Aussie');
const wyatt = new Dog('wyatt', 'Aussie');

console.log(elton.sleep === wyatt.sleep); //Output: false
console.log(elton.bark === wyatt.bark); //Output: true
```

