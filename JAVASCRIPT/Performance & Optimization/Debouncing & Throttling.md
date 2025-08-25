---
aliases:
  - Debouncing/Throttling
---
## Debounce
run _after_ activity stops (search-as-you-type).
```js
const debounce = (fn, delay, {leading=false, trailing=true}={}) => {
  let t, invoked=false;
  return (...args) => {
    if (leading && !t && !invoked) { fn(...args); invoked=true; }
    clearTimeout(t);
    t = setTimeout(() => { invoked=false; if (trailing) fn(...args); }, delay);
  };
};
```

## Throttle
run at most once per interval (scroll, resize).
```js
const throttle = (fn, interval) => {
  let last = 0, pending;
  return (...args) => {
    const now = Date.now();
    if (now - last >= interval) { last = now; fn(...args); }
    else if (!pending) {
      const wait = interval - (now - last);
      pending = setTimeout(() => { last = Date.now(); pending=null; fn(...args); }, wait);
    }
  };
};
```