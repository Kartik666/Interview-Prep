Static properties and methods are ideal for scenarios where functionality doesn't depend on the state of individual instances but is instead related to the class itself.
They are used in scenarios where shared functionality is needed, or to provide utility functions that don’t rely on instance-specific data.

Usage:
1. Utility or Helper Method
	- When you need functions that perform general tasks and don’t require any data from individual instances of the class.
	- Example: mathematical operations, string manipulations, or general-purpose utility functions.
	```js
	class MathUtils {
	  static add(a, b) {
	    return a + b;
	  }
	
	  static multiply(a, b) {
	    return a * b;
	  }
	}
	
	// Usage
	console.log(MathUtils.add(5, 10)); // Output: 15
	console.log(MathUtils.multiply(5, 10)); // Output: 50
	```
2. Constants
	- When you need to define values that should remain constant throughout the application and are related to the class conceptually.
	- This keeps constants organised and tied to the class’s purpose.
	```js
	class Config {
		static MAX_USERS = 100;
		static APP_NAME = 'MyApp';
	}
	//Usage
	console.log(Config.MAX_USERS); // Output: 100
	console.log(Config.APP_NAME); // Output: MyApp
	```
3. Factory Methods
	- When you want to create instances of a class with specific settings or configurations without having to use the `new` keyword.
	- This can make code more readable and encapsulate the creation logic.
	```js
	class User {
		constructor(name, age) {
			this.name = name;
		    this.age = age;
		}
		
		static createAdmin() {
			return new User("Admin", 30); }
		}
	}
	// Usage
	const admin = User.createAdmin();
	console.log(admin); // Output: User { name: 'Admin', age: 30 }

	```
4. Tracking State or Counting Instances
	- When you need to keep track of the state or count of instances created.
	- Since static properties are tied to the class itself, they can be used to maintain a shared state.
	```js
	class Car {
		static totalCars = 0;
	
		constructor(model) {
			this.model = model;
			Car.totalCars += 1;
		}
	
		static getTotalCars() {
			return Car.totalCars;
		}
	}
	
	// Creating instances
	const car1 = new Car("Toyota");
	const car2 = new Car("Honda");
	
	// Usage
	console.log(Car.getTotalCars()); // Output: 2
	```
5. Singletons
	- When you want to ensure a class has only one instance and provide a global point of access to that instance.
	- The static method can be used to control instance creation.
	```js
	class Database {
		static instance = null;
		constructor(connection) {
			if (Database.instance) {
				return Database.instance;
			}
		
			this.connection = connection;
			Database.instance = this;
		}
		
		static getInstance(connection) {
			if (!Database.instance) {
				Database.instance = new Database(connection);
			}
			return Database.instance;
		}
	}
	
	// Usage
	const db1 = Database.getInstance("DB1");
	const db2 = Database.getInstance("DB2");
	
	console.log(db1 === db2); // Output: true
	```