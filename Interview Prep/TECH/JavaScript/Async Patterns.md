Many independent calls but Don't Block
	Promises
		```
		fetch(url1).then().catch()
		fetch(url2).then().catch()
		fetch(url3).then().catch()
		```
	Async/Await
		```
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
Many calls in Sequence
	Promises
		```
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
		```
	Async/Await
		```
		const r1 = await fetch(url1);
		const r2 = await fetch(url2);
		const r3 = fetch(url3);
		const results = [r1,r2,r3];
		```
Many independent calls but stop if any call gets Rejected (Promise.all())
	Promises:
		```
		const asyncOperations = [fetch(url1), fetch(url2), fetch(url3)];
		Promise.all(asyncOperations)
		.then()
		.catch()
		```
	Async/Await:
		```
		const asyncOperations = [fetch(url1), fetch(url2), fetch(url3)];
		try {
			const res = await Promise.all(asyncOperations);
			console.log(res);
		} catch (e) {
			console.log(e);
		}
		```
Many independent calls but finish once all calls are fulfilled (Resolved/Rejected) (Promise.allSettled())
	```
	const asyncOperations = [fetch(url1), fetch(url2), fetch(url3)];
	const res = await Promise.allSettled(asyncOperations);
	```
