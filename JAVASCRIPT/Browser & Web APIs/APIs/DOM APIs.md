- **DOM (Document Object Model)** is a **tree-like structure** representing the HTML (or XML) of a web page.
- The browser parses HTML and creates this object-based structure so JavaScript can read and manipulate it.

### Categories of DOM APIs
#### Selecting Elements
- `document.getElementById("id")` – single element
- `document.getElementsByClassName("class")` – collection (HTMLCollection)
- `document.getElementsByTagName("tag")` – collection
- `document.querySelector("css-selector")` – first match
- `document.querySelectorAll("css-selector")` – NodeList (static)

#### Manipulating Elements
- `element.textContent` → change text
- `element.innerHTML` → change HTML inside (⚠️ can cause XSS if unsafe input)
- `element.setAttribute("attr", "value")`
- `element.getAttribute("attr")`
- `element.removeAttribute("attr")`

#### Styling
- `element.style.color = "red";`
- `element.classList.add("active")`
- `element.classList.remove("hidden")`
- `element.classList.toggle("dark-mode")`

#### Traversing the DOM
- `element.parentNode` / `element.parentElement`
- `element.children` (HTMLCollection)
- `element.firstChild` / `element.lastChild`
- `element.nextElementSibling` / `element.previousElementSibling`


#### Creating & Removing Nodes
- `document.createElement("div")`
- `parent.appendChild(child)`
- `parent.insertBefore(newNode, referenceNode)`
- `element.remove()`

#### Event Handling
- `element.addEventListener("click", handler)`
- `element.removeEventListener("click", handler)`
- Event objects (`event.target`, `event.preventDefault()`, `event.stopPropagation()`)
- [[EventTarget]]

## Generic Custom Event
```javascript
function createCustomGenericEvent(target, eventName, handler) {
    if (!(target instanceof EventTarget)) {
        throw new Error('Invalid target for dispatching event');
    }

    let event = new Event(eventName);

    (function addListener() {
        target.addEventListener(event.type, handler);
    })();

    function cleanup() {
        // break closure references for GC
        target = null;
        eventName = null;
        handler = null;
        event = null;
    }

    function dispatch() {
        target.dispatchEvent(event);
    }

    function destroy() {
        target.removeEventListener(event.type, handler);
        cleanup();
    }

    return { dispatch, destroy };
}

const { dispatch, destroy } = createCustomGenericEvent(
    document.querySelector("button"),
    "customClick",
    () => console.log("Custom event fired!")
);

dispatch(); // triggers listener
destroy();  // removes listener, breaks closure refs
```

## Custom Event With Payload
```javascript
function createCustomGenericEvent(target, eventName, options, handler) {
    if (!(target instanceof EventTarget)) {
        throw new Error('Invalid target for dispatching event');
    }

    let event = new CustomEvent(eventName, options);

    (function addListener() {
        target.addEventListener(event.type, handler);
    })();

    function cleanup() {
        // Break closure references for GC
        target = null;
        eventName = null;
        handler = null;
        event = null;
        options = null;
    }

    function dispatch() {
        target.dispatchEvent(event);
    }

    function destroy() {
        target.removeEventListener(event.type, handler);
        cleanup();
    }

    return { dispatch, destroy };
}

const { dispatch, destroy } = createCustomGenericEvent(
    document.querySelector("button"),
    "myEvent",
    {
        detail: { userId: 42, name: "Kartik" },
        bubbles: true,
        cancelable: true
    },
    () => console.log("Custom event fired!")
);

dispatch(); // triggers listener
destroy();  // removes listener, breaks closure refs
```