1. Basic syntax
2. Default GET request and handling JSON (res.json() returns a Promise).
3. Handling HTTP status codes — fetch only rejects on network errors, not on HTTP errors.
4. Setting request headers (Content-Type, Authorization, etc.).
5. Sending JSON data (body: JSON.stringify({...})).
6. Query params in URLs (new URLSearchParams()).
7. Difference between fetch and XMLHttpRequest (XHR).
8. Common Pitfalls
	1. Why fetch() doesn’t throw on 404/500.
	2. How to manually check status
	3. Handling network errors vs HTTP errors.
	4. Timeouts — fetch has no built-in timeout; needs AbortController.