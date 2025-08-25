### What is IndexedDB?
- A **client-side NoSQL database** built into modern browsers.
- Lets you store **large amounts of structured data** (much more than localStorage/cookies).
- Data is stored as **key-value pairs** in **object stores** (similar to tables).
- Works asynchronously and event-driven (non-blocking).
    
💡 Unlike `localStorage`, which only stores strings, IndexedDB supports **objects, files, and blobs**.

**What’s the drawback?**  
→ API is verbose/complex → many devs use wrappers like **Dexie.js**, **idb**, or libraries like **localForage**


### Why IndexedDB?
- **localStorage/sessionStorage limits** → only 5–10MB, sync, string-only.
- **IndexedDB** allows:  
    ✅ Larger storage (hundreds of MBs or more, depends on browser/quota).  
    ✅ Storing structured data (objects, JSON).  
    ✅ Transactions (atomic read/write).  
    ✅ Searching/sorting with indexes.  
    ✅ Offline support for PWAs.

### IndexedDB Structure
Think of it like this:
- **Database** → Holds multiple object stores.
- **Object Store** → Like a table, holds records (key → value).
- **Record** → An object stored with a unique key.
- **Index** → Secondary key for searching data.
- **Transaction** → Group of operations that succeed/fail together.

### Basic Workflow
**Open/Create DB**
```javascript
let request = indexedDB.open("MyDB", 1);
request.onupgradeneeded = function(event) {
  let db = event.target.result;
  db.createObjectStore("users", { keyPath: "id" }); 
};
```

**Add Data**
```javascript
let db = request.result;
let tx = db.transaction("users", "readwrite");
let store = tx.objectStore("users");
store.add({ id: 1, name: "Alice", age: 25 });
```

**Read Data**
```javascript
let tx = db.transaction("users", "readonly");
let store = tx.objectStore("users");
let getUser = store.get(1);
getUser.onsuccess = () => console.log(getUser.result);
```

**Use Indexes**
```javascript
store.createIndex("by_name", "name", { unique: false });
let index = store.index("by_name");
let requestName = index.get("Alice");
requestName.onsuccess = () => console.log(requestName.result);
```

IndexedDB is cleared when:
1. User Manually Clears Site Data
	- If the user clears browser cache/storage via settings, IndexedDB is deleted.
	  Storage Quota Exceeded
	
2. If the browser runs low on disk space, it may evict non-persistent data.
	- Chrome follows the Least Recently Used (LRU) eviction policy.
	
3. Private/Incognito Mode
	- IndexedDB is not stored permanently in incognito mode; it's deleted when the session ends.
4. Uninstalled Progressive Web Apps (PWAs)
	- If a PWA using IndexedDB is uninstalled, its IndexedDB data might be removed.
5. Storage Cleanup Policies (Safari’s Aggressive Deletion)
	- Safari (iOS/macOS) clears IndexedDB if a user doesn’t visit a site for a few days (usually 7 days).
	- This applies to all client-side storage (IndexedDB, localStorage, caches, etc.).
6. Browser Data Sync and Profile Deletion
	- On some browsers, clearing the sync data or deleting a browser profile may remove IndexedDB.
## Use Cases
- Offline-first apps ([[PWAs]]).
- Storing large JSON responses for faster reload.
- Media storage (images, audio, video files).
- Caching user data (e.g., email drafts, chat history).
- Complex applications like Google Docs, Trello, or Figma use IndexedDB.



