Mechanism of combining multiple functions  to build a more complicated one.
When composing functions together, it's often best to not use methods, but instead create independent functions with minimal arguments.

```js
function compose(...funcArgs) {
	return function(data) {
		return funcArgs.reduceRight((val, func) => func(val), data);
	}
}
```

```js
function lowerCase(str) {
	return str.toLowerCase();
}

function splitWords(str) {
	return str.split(" ");
}

function joinWithDash(arr) {
	return arr.join("-");
}

const sluggify = compose(joinWithDash, splitWords, lowerCase);
sluggify("Fancy Product 12"); // fancy-product-12
```

Some Use Cases:
1. Form Input Processing:
	Before saving input to a database, compose several validators or formatters.
```js
const escapeHTML = (str) => str.replace(/</g, "&lt;").replace(/>/g, "&gt;");
const enforceMaxLength = (max) => (str) => str.slice(0, max);

const sanitizeInput = compose(escapeHTML, enforceMaxLength(100));

const safeInput = sanitizeInput("<script>alert('hi')</script>");
console.log(safeInput); // "&lt;script&gt;alert('hi')&lt;/script&gt;"
```

2. UI Behavior composition:
	Compose multiple HOCs (higher-order components) or hooks.
```js
const withAuth = (Component) => (props) =>
isLoggedIn() ? <Component {...props} /> : <Redirect to="/login" />;

const withLoading = (Component) => (props) =>
  props.loading ? <Spinner /> : <Component {...props} />;

const enhance = compose(withAuth, withLoading);
const EnhancedComponent = enhance(MyComponent);
```

3. Functional Pipelines:
	Libraries like `lodash/fp` and `ramda` use composition heavily to write declarative logic.
```js
import { compose } from 'lodash/fp';

const process = compose(
JSON.stringify,
arr => arr.filter(n => n > 5),
arr => arr.map(n => n * 2)
);

console.log(process([1, 4, 6, 8])); // "[12,16]"
```