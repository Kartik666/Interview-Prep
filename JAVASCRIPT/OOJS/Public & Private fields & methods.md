```js
class Person {
  name; // Public field
  #id; // Private field

  constructor(name, age) {
    this.name = name; // Setting Public field
    this.age = age; // Setting Public field
    this.#id = '1234'; //Setting Private field
  }

  // Public method
  greet() {
    console.log(`Hello, my name is ${this.name}.`);
    console.log('Your id is: ', this.#id)
  }
  
  //Private method
  #getId() {
	return this.#id;
  }
}

// Example usage
const person = new Person("Alice", 25);
console.log(person.name); // Output: Alice
person.greet(); // Output: Hello, my name is Alice. Your id is: 1234

// Modifying public field
person.name = "Bob";
console.log(person.name); // Output: Bob

```

Trying to access or modify private fields and methods outside the class will result in a `SyntaxError`