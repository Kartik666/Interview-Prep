Arrow functions don't make their own `this` context. Instead, they inherit `this` from the enclosing scope at the time they are defined. This is known as **lexical scoping**.

```
function Person() {
    this.age = 30;

    setTimeout(() => {
        console.log(this.age); // Output: 30
    }, 1000);
}

const person = new Person();

```