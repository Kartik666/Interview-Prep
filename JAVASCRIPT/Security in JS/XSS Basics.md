## XSS (Cross-Site Scripting)
**What it is**:
- Attacker injects malicious JS into your page (via user input, query params, or 3rd-party scripts).
- Runs in the victim’s browser → can steal cookies, tokens, or manipulate DOM.

```html
<input value="<script>alert('Hacked!')</script>">
```
If inserted via `innerHTML`, it will execute.

**Mitigation**:
- **DOM Sanitization**: never trust raw input.
    - Use libraries: `DOMPurify`, `sanitize-html`.
- Use `textContent` instead of `innerHTML`.
- Escape dynamic content in templates.
- Apply **CSP (see below)** to restrict inline script execution.
- Avoid `eval`, `new Function`, or unsanitized template literals.