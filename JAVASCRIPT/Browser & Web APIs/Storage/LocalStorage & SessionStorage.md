### LocalStorage
Store data for a domain in key-value pairs in a web browser persistently across sessions even after closing the browser or shut down the computer.
All browsers have a limit on the size of data stored in localStorage.
Only supports strings.
```javascript
localStorage.setItem("nums", [1,2,3,4]); // nums: "1,2,3,4"
```
Use JSON.stringify to store non-string data types.

Don't store sensitive data in localStorage.

localStorage won't be automatically removed when the browser is closed or refreshed. However, it can be cleared in several ways:

1. Programmatically: Using methods like localStorage.removeItem() for specific keys or localStorage.clear() to remove all stored data.
2. User Action: When a user manually clears their browser data (including site data).
3. Browser Settings/Private Mode: Some browsers may not persist localStorage in private or incognito mode.
4. Storage Quotas or Policies: In rare cases, if the storage quota is exceeded or due to specific browser policies, data may be cleared.

Unlike cache systems, localStorage doesn’t have an eviction policy, so older items won't be removed automatically. The exact behaviour can vary by browser, but in general, attempts to store new data will fail without overriding older data.

Syncing localStorage between tabs of the same domain (without refreshing all the tabs):
	```
```javascript
	window.addEventListener("storage",  (e) => {
		if(e.key === "theme") applyTheme(e.newValue);
	})
```

> [!NOTE]
> 
> localStorage is synchronous.  
> Stored in Browser.

### SessionStorage
Store data in key-value pairs for a single session.

sessionStorage is designed to store data for the duration of a page session. This means:

1. Tab/Window Lifetime: Data persists as long as the browser tab or window remains open. Once the tab or window is closed, the data is cleared.
2. Page Reloads: Refreshing or navigating within the same tab does not clear the data. It remains available throughout the session.
3. Manual Clearing: The data can also be cleared programmatically using sessionStorage.clear() or by removing specific items.

sessionStorage has a 5MB limit per origin.

> [!NOTE]
> sessionStorage is synchronous.
> Stored in Browser.