1. Axios Basics
    1. Difference from `fetch`
    2. Setting global defaults with `axios.create()`
    3. Config options: `baseURL`, `timeout`, `headers`
2. Interceptors
    1. Request interceptors (e.g., attach auth tokens)
    2. Response interceptors (e.g., normalize data, handle errors globally)
    3. Chaining and ejecting interceptors
3. Error Handling
    1. Distinguishing `4xx` vs `5xx`
    2. Axios `error.response`, `error.request`, `error.message`
    3. Retrying failed requests
4. Canceling Requests
    1. Using `AbortController` in Axios v1+
    2. Handling multiple simultaneous requests
5. Concurrency Control
    1. `axios.all()` / `Promise.all()` for parallel requests
    2. Request queues / batching
6. Data Transformation
    1. `transformRequest` and `transformResponse`
    2. Example: snake_case ↔ camelCase conversion
7. Pre-flight OPTIONS requests & CORS behavior
8. File Uploads & Downloads
    1. Upload with `FormData` and progress tracking (`onUploadProgress`)
    2. Download files as `blob`
9. Timeouts & Retries
    1. Custom retry logic
    2. Handling flaky networks gracefully
10. Testing Axios
    1. Mocking requests with libraries (`msw`, `jest.mock`)
    2. Verifying request payloads and headers
11. Common Pitfalls
	1. Error object structure (error.response, error.request).    
	2. Automatic transform of request & response data.
	3. How Axios handles timeouts (timeout config option).
	4. Cross-site request issues (CORS).