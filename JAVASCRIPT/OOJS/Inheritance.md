```js
// Base class
class Animal {
	constructor(name) {
		this.name = name;
	}
	
	speak() {
		console.log(`${this.name} makes a sound.`);
	}
}
  
// Derived class
class Dog extends Animal {
	constructor(name, breed) {
		super(name); // Call the parent class's constructor
		this.breed = breed;
	}

	speak() {
		console.log(`${this.name} barks.`);
	}


	showBreed() {
		console.log(`${this.name} is a ${this.breed}.`);
	}
}

// Example usage
const animal = new Animal("Generic Animal");
animal.speak(); // Output: Generic Animal makes a sound.

const dog = new Dog("Buddy", "Golden Retriever");
dog.speak(); // Output: Buddy barks.
dog.showBreed(); // Output: Buddy is a Golden Retriever.
```