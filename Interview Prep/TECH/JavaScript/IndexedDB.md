A low-level API for storing structured data, including large datasets.

> [!NOTE]
> indexedDB is asynchronous
> Stored in user system along with other browser preferences.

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