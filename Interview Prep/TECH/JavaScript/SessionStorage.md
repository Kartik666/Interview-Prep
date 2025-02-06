Store data in key-value pairs for a single session.

sessionStorage is designed to store data for the duration of a page session. This means:

1. Tab/Window Lifetime: Data persists as long as the browser tab or window remains open. Once the tab or window is closed, the data is cleared.
2. Page Reloads: Refreshing or navigating within the same tab does not clear the data. It remains available throughout the session.
3. Manual Clearing: The data can also be cleared programmatically using sessionStorage.clear() or by removing specific items.

sessionStorage has a 5MB limit per origin.

> [!NOTE]
> sessionStorage is synchronous.
> Stored in Browser.