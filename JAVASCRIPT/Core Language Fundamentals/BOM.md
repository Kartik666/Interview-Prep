- **BOM (Browser Object Model)** represents the **browser environment** in which a web page runs.
- Unlike the **DOM** (which is about the HTML document), BOM gives you APIs to **interact with the browser itself**.
- There is **no official standard** for BOM (unlike DOM, which is W3C standardized). But most modern browsers implement it consistently.


### The Root: `window` Object
- The **global object** in the browser is `window`.
- Everything in BOM (and DOM) hangs off of `window`.


## Main Parts of BOM
#### (a) Window
- Represents the browser window/tab.
- Properties:
    - `window.innerWidth`, `window.innerHeight` → viewport size
    - `window.open("url")` → open new tab/window
    - `window.close()` → close the window
    - `window.alert()`, `window.confirm()`, `window.prompt()`

#### (b) Navigator
- Provides info about the browser & device.
- Modern uses: detecting features, PWA install, geolocation (`navigator.geolocation`).

#### (c) Location
- Represents the current URL.

#### (d) History
- Lets you navigate the session history.
- Modern: `history.pushState()` and `history.replaceState()` used in SPAs (Single Page Apps) for routing.

#### (e) Screen
- Info about the user’s screen.