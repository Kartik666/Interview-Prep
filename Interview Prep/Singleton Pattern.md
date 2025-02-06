Assures only one instance of a class is created.

Best Use Cases for Singleton Pattern
1. **Database Connection Management**
    - Prevents multiple database connections from being created unnecessarily.
    - Example: A **MongoDB/MySQL connection pool** where multiple requests use the same connection.
2. **Configuration Management**
    - Ensures a **single config instance** is shared across the app.
    - Example: An app’s **theme settings, API keys, or environment variables**.
3. **Logging System**
    - Prevents multiple loggers from being created, ensuring **centralised logging**.
    - Example: A **global logger** that logs errors, warnings, and debug info to a file or console.
4. **Caching Mechanisms**
    - Ensures efficient **data caching** and avoids redundant API calls or computations.
    - Example: **In-memory cache** storing user sessions, API responses, or computed values.
5. **Thread Pools in Multi-Threaded Applications**
    - Ensures a **fixed number of worker threads** instead of creating new ones dynamically.
    - Example: **Job schedulers** in background task processing systems.
6. **State Management in Frontend Applications**
    - Manages **global state** in frameworks like **React, Vue, or Angular**.
    - Example: A **singleton store (Redux store, Vuex store, or Context API)** that shares app state.
7. **Service Locator / Dependency Injection**
    - Ensures that services like authentication or analytics are used consistently.
    - Example: **Singleton AuthService** for user authentication.

> [!NOTE]
> Redux store uses singleton pattern.
> Node.js module system caches modules.

```
class DatabaseConnection {
	constructor() {
		if(!DatabaseConnection.instance) {
			DatabaseConnection.instance = this;
			this.instance = this.createConnection();
		}
	
		return DatabaseConnection.instance;
	}

	createConnection() {
		//logic to connect to database
		console.log("Connecting to Database"); 
	}
}
```