## Lexical Environment
A **Lexical Environment** is:
- The **environment (or record)** that holds variable bindings (identifiers → values).
- Created whenever:
    - A function is invoked,
    - A block `{}` with `let`/`const` is executed,
    - Or the global execution starts.

It has two parts:
1. **Environment Record** → a mapping of variable names to their values.  
    Example: `{ x: 10, y: 20 }`
2. **Reference to Outer Environment** → a pointer to the parent’s lexical environment.

---
## Scope Chain
The **Scope Chain** is the _linked list_ of lexical environments.  
When the JS engine looks up a variable:
1. Checks current environment record.
2. If not found → goes up the outer reference.
3. Repeats until it hits **global** or `null`.