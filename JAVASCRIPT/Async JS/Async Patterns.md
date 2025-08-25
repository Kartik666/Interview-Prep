## Many independent calls but Don't Block
```js
//Promises
fetch(url1).then().catch()
fetch(url2).then().catch()
fetch(url3).then().catch()

//Async/Await
async function networkCall(url) {
	try {
		await fetch(url);
	} catch (e) {
		console.log(e);	
	}
}
networkCall(url1);
networkCall(url2);
networkCall(url3);
```

## Many calls in Sequence
```js
//Promises
fetch(url)
.then(resp => {
	return fetch(url2);
})
.then(resp2 => {
	return fetch(url3)
})
.then(resp3 => {
	console.log(resp3);
})
.catch(err => {
	console.log(err)
})

//Async/Await
const r1 = await fetch(url1);
const r2 = await fetch(url2);
const r3 = await fetch(url3);
const results = [r1,r2,r3];
```

---
## Promise.all()
Many independent calls but stop if any call gets Rejected.
Fail-fast, all must succeed.

- Waits for all to fulfill (resolve).
- If any fail, reject immediately.
- Fastest for batch processing if you want everything to succeed.

```js
const asyncOperations = [fetch(url1), fetch(url2), fetch(url3)];
Promise.all(asyncOperations)
.then()
.catch()
```

## Promise.allSettled()
Wait for all, succeed or fail.
- Resolves after all settle, regardless of status. (catch block never executes)
- Returns { status, value/reason }
- Great for non-critical failures.

```js
const asyncOperations = [fetch(url1), fetch(url2), fetch(url3)];
const res = await Promise.allSettled(asyncOperations);
```
## Promise.any()
First success wins.
- Resolves with the first fulfilled promise.
- Ignore rejections unless all fail → AggregateError.
```js
const promise1 = Promise.reject(new Error("error"));
const promise2 = new Promise((resolve) => setTimeout(resolve, 100, "quick"));
const promise3 = new Promise((resolve) => setTimeout(resolve, 500, "slow"));
const promises = [promise1, promise2, promise3];
Promise.any(promises).then((value) => console.log(value));
// Expected output: "quick"
```

## Promise.race()
First settled (resolved/rejected) wins
- Resolves/rejects with first settled promise.
- Useful for timeouts or choosing the fastest response.
```js
const promise1 = new Promise((resolve, reject) => {
  setTimeout(resolve, 500, "one");
});

const promise2 = new Promise((resolve, reject) => {
  setTimeout(resolve, 100, "two");
});

Promise.race([promise1, promise2]).then((value) => {
  console.log(value);
  // Both resolve, but promise2 is faster
});
// Expected output: "two"
```


## Summary

| Promise Type  |                                           |
| ------------- | ----------------------------------------- |
| .all()        | Fail Fast                                 |
| .allSettled() | Wait till all settled (resolved/rejected) |
| .any()        | First fulfilled(resolved) wins            |
| .race()       | First settled wins                        |
