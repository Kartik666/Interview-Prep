Factory functions in JavaScript are **functions that return new objects**. They're an alternative to using classes or constructor functions to create multiple instances of similar objects.
```js
function createUser(name, age) {
  return {
	name,
	age,
	greet() {
	  console.log(`Hi, I'm ${name} and I'm ${age} years old.`);
	}
  };
}

const user1 = createUser('Alice', 30);
const user2 = createUser('Bob', 25);

user1.greet(); // Hi, I'm Alice and I'm 30 years old.
user2.greet(); // Hi, I'm Bob and I'm 25 years old.
```

