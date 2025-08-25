Use *Promise* with *new* keyword to create promises.
```js
function customWait(ms) {
	return new Promise(function(resolve, reject) {
		if(ms > 10000) reject("Rejected");
		
		setTimeout(function() {
			resolve("Resolved");
		}, ms);
	})
}

async function foo() {
	try {
		const val = await customWait(5000);
		console.log(val); //Resolved
	} catch (e) {
		console.log(e);
	}
}

OR

foo().then(resp => console.log(resp)).catch(e => console.log(e))
```