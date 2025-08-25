async:
	You can declare a function as asynchronous.
	async function always returns promises.
	You write code that looks synchronous but doesn't block javascript.

await:
	Inside an async function we use await that pauses execution of that function until a promise is fulfilled.

```js
function wait(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

async function simpleAsyncFunction() {
  try {
	  console.log("Step 1: Start");
	  await wait(1000); // Wait for 1 second
	  console.log("Step 2: Middle");
	  await wait(1000); // Wait for another 1 second
	  console.log("Step 3: End");
  } catch (e) {
	  console.log("Error")
  }
}

simpleAsyncFunction();
```

