A promise is a one-time guarantee of future value.

Promise states:
1. Pending - doesn't have a value yet
2. Resolved - successfully obtained a value
3. Rejected - failed to obtain a value

Promise Doom:
	```
		fetch(url)
		.then(resp => {
			fetch(url2)
			.then(resp2 => {
				fetch(url3)
				.then(resp3 => {
				})
				.catch(err3 => {
					console.log(err3);
				})
			})
			.catch(err2 => {
				console.log(err2);
			})
		})
		.catch(err => {
			console.log(err)
		})
	```

Avoiding Doom with Promise Chaining:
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
