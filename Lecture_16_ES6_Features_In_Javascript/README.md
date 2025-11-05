# 🚀 Modern JavaScript (ES6+) Features

---

## 📘 What is ES6 (ECMAScript 2015+)?

**ES6 (ECMAScript 2015)** introduced many new features to make JavaScript  
more powerful, readable, and easier to maintain.

Newer updates (ES7, ES8, etc.) continue to improve on this foundation.

---

# 🔹 1. Template Literals (`` ` ` ``)

Template literals allow embedding **variables**, **expressions**, and **multi-line strings** using backticks (`` ` ``).

### 📘 Syntax:
```javascript
`string text ${expression}`
````

### 🧩 Example:

```javascript
let name = "Alice";
let age = 25;

console.log(`My name is ${name} and I am ${age} years old.`);
// Output: My name is Alice and I am 25 years old
```

### ✅ Multi-line String:

```javascript
let msg = `Hello,
Welcome to JavaScript!`;
console.log(msg);
```

### 💬 Interview Tip:

> Template literals improve readability and help avoid string concatenation with `+`.

---

# 🔹 2. Destructuring Assignment

Destructuring allows you to **unpack values** from arrays or objects into variables.

---

## 🟢 Array Destructuring

```javascript
const fruits = ["apple", "banana", "cherry"];
const [a, b] = fruits;
console.log(a); // apple
console.log(b); // banana
```

### Skip Elements:

```javascript
const [first, , third] = fruits;
console.log(third); // cherry
```

### Default Values:

```javascript
const [x, y, z = "default"] = ["A", "B"];
console.log(z); // "default"
```

---

## 🟢 Object Destructuring

```javascript
const person = { name: "John", age: 30 };
const { name, age } = person;
console.log(name, age); // John 30
```

### Rename Variables:

```javascript
const { name: fullName } = person;
console.log(fullName); // John
```

### Default Value:

```javascript
const { country = "USA" } = person;
console.log(country); // USA
```

---

# 🔹 3. Modules (import / export)

Modules help organize code into **separate files** and **re-use** it using `export` and `import`.

---

## 🧩 Exporting from a File

### 👉 `math.js`

```javascript
export const add = (a, b) => a + b;
export const multiply = (a, b) => a * b;
```

---

## 🧩 Importing in Another File

### 👉 `app.js`

```javascript
import { add, multiply } from './math.js';

console.log(add(2, 3)); // 5
```

---

## 🟢 Default Export

### 👉 `greet.js`

```javascript
export default function greet(name) {
  console.log(`Hello, ${name}!`);
}
```

### 👉 `main.js`

```javascript
import greet from './greet.js';
greet("Alice");
```

---

# 🔹 4. Default, Rest, and Spread Parameters

---

## 🧩 Default Parameters

Used to assign default values to function parameters.

```javascript
function greet(name = "Guest") {
  console.log(`Hello, ${name}!`);
}
greet(); // Hello, Guest!
```

---

## 🧩 Rest Parameter (`...`)

Collects all remaining arguments into an array.

```javascript
function sum(...numbers) {
  return numbers.reduce((a, b) => a + b);
}
console.log(sum(1, 2, 3, 4)); // 10
```

---

## 🧩 Spread Operator (`...`)

Expands (spreads) elements of an array or object.

```javascript
let arr = [1, 2, 3];
let newArr = [...arr, 4, 5];
console.log(newArr); // [1, 2, 3, 4, 5]
```

### Copy Object:

```javascript
let user = { name: "John" };
let copy = { ...user, age: 25 };
console.log(copy); // { name: "John", age: 25 }
```

---

# 🔹 5. Enhanced Object Literals

Introduced shorthand and dynamic property names.

---

## 🧩 Property Shorthand

```javascript
let name = "Alice";
let age = 25;

let person = { name, age }; // same as { name: name, age: age }
console.log(person);
```

---

## 🧩 Method Shorthand

```javascript
let user = {
  greet() {
    console.log("Hello!");
  }
};
user.greet();
```

---

## 🧩 Computed Property Names

```javascript
let key = "email";
let user = {
  [key]: "test@example.com"
};
console.log(user.email);
```

---

# 🔹 6. Optional Chaining (`?.`)

Prevents runtime errors when accessing **deeply nested properties**
that might not exist.

```javascript
let user = { profile: { name: "John" } };

console.log(user?.profile?.name);  // John
console.log(user?.address?.city);  // undefined (no error)
```

### Without optional chaining:

```javascript
console.log(user.address.city); // ❌ Error
```

✅ Optional chaining safely returns `undefined` instead of throwing an error.

---

# 🔹 7. Nullish Coalescing Operator (`??`)

Returns the **right-hand value** if the left-hand side is `null` or `undefined`.

```javascript
let name = null;
let displayName = name ?? "Guest";
console.log(displayName); // Guest
```

### ⚠️ Difference from `||` (OR)

`||` treats `false`, `0`, `''`, and `NaN` as falsy,
while `??` only checks for `null` or `undefined`.

```javascript
let count = 0;
console.log(count || 10); // 10  (|| replaces 0)
console.log(count ?? 10); // 0   (?? keeps 0)
```

---

# 💬 Interview Questions

### Q1. Difference between `var`, `let`, and `const`?

> `var` → function-scoped
> `let` & `const` → block-scoped
> `const` can’t be reassigned.

---

### Q2. What are template literals and why are they useful?

> They allow variable interpolation and multi-line strings using backticks (`` ` ``).

---

### Q3. What’s the difference between default, rest, and spread?

| Feature | Purpose                      | Example                |
| ------- | ---------------------------- | ---------------------- |
| Default | Default value for parameter  | `function f(x=1)`      |
| Rest    | Collect arguments into array | `function f(...args)`  |
| Spread  | Expand array/object          | `[...arr]`, `{...obj}` |

---

### Q4. What does optional chaining do?

> Prevents errors by safely accessing nested properties (returns `undefined` instead of throwing).

---

### Q5. What is the difference between `??` and `||`?

| Operator | Returns RHS if LHS is | Example  |                             |    |   |    |
| -------- | --------------------- | -------- | --------------------------- | -- | - | -- |
| `??`     | `null` or `undefined` | `x ?? y` |                             |    |   |    |
| `        |                       | `        | Falsy (`0, '', false, NaN`) | `x |   | y` |

---

### Q6. What are enhanced object literals?

> Shorthand syntax for defining object properties, methods, and dynamic keys.

---

### Q7. How do ES6 modules differ from CommonJS?

| Feature | ES6 Modules              | CommonJS                 |
| ------- | ------------------------ | ------------------------ |
| Syntax  | `import/export`          | `require/module.exports` |
| Loading | Static                   | Dynamic                  |
| Used In | Browsers + Node (modern) | Node.js (old)            |




