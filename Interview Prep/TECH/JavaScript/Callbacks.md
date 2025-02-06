A callback function is simply a function that we pass to another function that that function will then call.
```
const nums = [1,2,3,4,5,6];
const even = nums.filter(function() {
	return num % 2 === 0;
});
```
The function inside the filter function is a callback. It can be a arrow function aswell.

Event Driven Programming:
	```
	$("#submit").on("submit", sendData); //sendData is a callback function.
	```

Asynchronous Code:
	```
	setTimeout(function() {
		console.log("Hello from callback function");
	}, 1000); 
	ajax.get(url, callMeWhenResponseArrives);
	```

Callback Hell/Pyramid of Doom:
	Nested callbacks can be hard to understand.
	```
	setTimeout(() => {
	  console.log("Step 1");
	  setTimeout(() => {
		console.log("Step 2");
		setTimeout(() => {
		  console.log("Step 3");
		}, 1000);
	  }, 1000);
	}, 1000);
	```