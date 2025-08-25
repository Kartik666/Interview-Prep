- `EventTarget` is a **DOM interface** that is the **base class** for all objects that can receive and handle events.
- This means: anything that can have an event listener (like `document`, `window`, or any DOM element) inherits from `EventTarget`.

## Main Methods of `EventTarget`
1. **addEventListener(type, listener, options)** - Attaches an event handler.
	Options:
	- `capture: true` → use capturing phase instead of bubbling
	- `once: true` → listener runs only once
	- `passive: true` → listener won’t call `preventDefault()` (optimizes scrolling)
2. **removeEventListener(type, listener, options)** - Removes an event handler (must use the same reference as when added).
3. **dispatchEvent(event)** - Manually dispatches an event. Useful for **custom events** or simulating user actions.


## Event Flow (How EventTarget Works)
When an event happens, `EventTarget` controls **event propagation** through 3 phases:
1. **Capturing Phase** → event moves from `window` down to target.
2. **Target Phase** → event reaches the target element.
3. **Bubbling Phase** → event bubbles back up to ancestors.


## Creating Custom Event
1. new Event(type, options)
	Creates a **generic event object**.
	`const ev = new Event("myEvent", { bubbles: true, cancelable: true });`
	**Limitation**: No way to carry custom data.
2. new CustomEvent(type, options)
	Subclass of `Event` that allows you to attach **extra data**.
```javascript
	const ev = new CustomEvent("myEvent", {
	  detail: { userId: 42, name: "Kartik" },
	  bubbles: true,
	  cancelable: true
	});
	//`event.detail` → holds your custom payload.
```

#### **Rule of Thumb**:
- Use **`new Event()`** → when you only care about triggering a generic signal (no payload).
- Use **`new CustomEvent()`** → when you need to pass custom data (`detail`).