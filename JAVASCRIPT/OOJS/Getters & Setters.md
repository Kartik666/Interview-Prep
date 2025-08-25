Getters and setters in JavaScript are special methods that allow you to define custom behaviour for accessing and updating object properties. They enable encapsulation and control over how properties are accessed or modified, often used to validate data, transform values, or trigger side effects.

```js
class Person {
  constructor(firstName, lastName) {
	//Using an underscore to indicate a "private" variable
    this._firstName = firstName; 
    this._lastName = lastName;
  }

  // Getter for fullName
  get fullName() {
    return `${this._firstName} ${this._lastName}`;
  }

  // Setter for fullName
  set fullName(name) {
    const [firstName, lastName] = name.split(" ");
    this._firstName = firstName;
    this._lastName = lastName;
  }

  // Getter for firstName
  get firstName() {
    return this._firstName;
  }

  // Setter for firstName
  set firstName(name) {
    if (typeof name === "string" && name.length > 0) {
      this._firstName = name;
    } else {
      console.error("Invalid first name");
    }
  }
}

// Example usage
const person = new Person("John", "Doe");
console.log(person.fullName); // Output: John Doe

// Using the setter to change the full name
person.fullName = "Jane Smith";
console.log(person.fullName); // Output: Jane Smith

// Using the getter for firstName
console.log(person.firstName); // Output: Jane

// Using the setter to update the first name
person.firstName = "Emily";
console.log(person.fullName); // Output: Emily Smith

// Trying to set an invalid first name
person.firstName = ""; // Output: Invalid first name
```

### Use Cases for Getters and Setters
- **Encapsulation**: Control how properties are accessed and modified.
- **Validation**: Validate input values before setting a property.
- **Computed Properties**: Create properties that are derived from other values.
- **Debugging or Logging**: Track changes to properties by adding logs in the setters.

### Important Points
- Getters and setters allow you to treat methods like properties, making the code more readable.
- If a setter is defined without a corresponding getter, the property will be write-only, and vice versa.
- Avoid excessive use of getters and setters as it can make the code harder to debug.