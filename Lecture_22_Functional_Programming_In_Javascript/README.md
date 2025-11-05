# 🧠 Functional Programming (FP) in JavaScript

---

## 📘 Introduction

### 🔹 What is Functional Programming (FP)?

**Functional Programming (FP)** is a **declarative programming paradigm** focused on **writing pure functions** and **avoiding shared mutable state**.

It emphasizes:
- **Functions as first-class citizens**
- **Immutability**
- **Avoiding side effects**
- **Predictable, reusable code**

FP is significant in modern software development because:
- It leads to **cleaner, testable code**.
- Promotes **reusability and modularity**.
- Encourages **stateless, predictable** applications (especially useful in frameworks like React, Redux, and Node.js).

---

## 🔹 Key Concepts in Functional Programming

---

# 1️⃣ Higher-Order Functions (HOFs)

### 🧩 Definition
A **Higher-Order Function** is a function that:
- Takes another function as an **argument**, or
- **Returns** a function as a **result**.

HOFs are a cornerstone of FP because they allow **abstraction of behavior**, not just values.

---

### 🧩 Example

```javascript
// A higher-order function that takes a function as an argument
function applyOperation(a, b, operation) {
  return operation(a, b);
}

// Callback functions
const add = (x, y) => x + y;
const multiply = (x, y) => x * y;

console.log(applyOperation(5, 3, add));      // 8
console.log(applyOperation(5, 3, multiply)); // 15
````

Another example using **built-in HOFs**:

```javascript
const numbers = [1, 2, 3, 4];
const squared = numbers.map(n => n * n);
console.log(squared); // [1, 4, 9, 16]
```

---

### ✅ Benefits

* Promotes **reusability and modularity**
* Reduces repetitive code
* Enhances readability by **abstracting control flow**

### ⚠️ Challenges

* Can be confusing for beginners
* Harder debugging due to multiple layers of function calls

### 💡 Best Practices

* Keep HOFs **pure** (no side effects)
* Use **arrow functions** for concise syntax
* Leverage built-in HOFs like `map`, `filter`, `reduce`

---

# 2️⃣ Pure Functions

### 🧩 Definition

A **Pure Function**:

1. Always returns the same output for the same input.
2. Has **no side effects** (doesn’t modify external variables or states).

---

### 🧩 Example

```javascript
// Pure function
function add(a, b) {
  return a + b;
}

// Impure function (has side effect)
let counter = 0;
function increment() {
  counter += 1; // modifies external state
}
```

---

### ✅ Benefits

* Predictable and **easy to test**
* **Referential transparency** (can replace calls with results)
* Simplifies debugging and reasoning

### ⚠️ Challenges

* Sometimes requires copying data (can affect performance)
* Hard to maintain purity in complex systems

### 💡 Best Practices

* Avoid modifying global variables
* Return new values instead of mutating existing ones
* Keep functions small and focused

---

# 3️⃣ Immutability

### 🧩 Definition

**Immutability** means **data cannot be changed** once created.
Instead of modifying an object or array, you create a **new one**.

---

### 🧩 Example

```javascript
// Mutable (not recommended)
const user = { name: "Alice" };
user.name = "Bob"; // modified original object

// Immutable (recommended)
const user2 = { ...user, name: "Bob" };
console.log(user2); // { name: "Bob" }
console.log(user);  // { name: "Alice" }
```

Using arrays:

```javascript
const numbers = [1, 2, 3];
const newNumbers = [...numbers, 4]; // creates a new array
```

---

### ✅ Benefits

* Prevents unintended side effects
* Makes debugging and state management easier
* Encourages predictable, stable applications

### ⚠️ Challenges

* May increase memory usage
* Requires learning new update patterns

### 💡 Best Practices

* Use **spread operators** or **immutable libraries** (e.g., Immer)
* Never mutate state directly (especially in React)
* Prefer array methods like `map`, `filter`, `concat` instead of `push` or `splice`

---

# 4️⃣ Closures

### 🧩 Definition

A **Closure** is created when a function “remembers” the variables from its outer scope,
even after that scope has finished executing.

---

### 🧩 Example

```javascript
function makeCounter() {
  let count = 0; // private variable
  return function() {
    count++;
    return count;
  };
}

const counter1 = makeCounter();
console.log(counter1()); // 1
console.log(counter1()); // 2
```

✅ The inner function retains access to `count` even after `makeCounter` has finished.

---

### ✅ Benefits

* Enables **data privacy** (encapsulation)
* Useful for creating **function factories**
* Helps maintain **state** without global variables

### ⚠️ Challenges

* Can cause **memory leaks** if not managed properly
* Overuse can make code harder to follow

### 💡 Best Practices

* Use closures for **encapsulation**, not global state
* Clean up references when not needed
* Be cautious with large closures (can retain memory)

---

# 5️⃣ Currying

### 🧩 Definition

**Currying** transforms a function with **multiple parameters** into a series of **nested functions**,
each taking one argument at a time.

---

### 🧩 Example

```javascript
// Normal function
function add(a, b, c) {
  return a + b + c;
}

// Curried version
function curriedAdd(a) {
  return (b) => (c) => a + b + c;
}

console.log(curriedAdd(2)(3)(4)); // 9
```

---

### ✅ Benefits

* Enables **function reusability and composition**
* Helps in **partial application**
* Enhances **modularity**

### ⚠️ Challenges

* Can be less intuitive for beginners
* Deeply nested calls may reduce readability

### 💡 Best Practices

* Use currying for configurable or reusable functions
* Consider libraries like **Lodash** (`_.curry`) for cleaner syntax

---

# 6️⃣ Partial Application

### 🧩 Definition

**Partial Application** involves **fixing some arguments** of a function
and returning a new function with fewer parameters.

---

### 🧩 Example

```javascript
function multiply(a, b, c) {
  return a * b * c;
}

const double = multiply.bind(null, 2); // Fix 'a' as 2
console.log(double(3, 4)); // 24
```

Or with arrow functions:

```javascript
const add = (a, b, c) => a + b + c;
const add5 = (b, c) => add(5, b, c);
console.log(add5(3, 2)); // 10
```

---

### ✅ Benefits

* Simplifies complex function calls
* Reduces repetition
* Improves code readability and reusability

### ⚠️ Challenges

* Hard to debug if overused
* May complicate function signatures

### 💡 Best Practices

* Use for **pre-configured functions**
* Combine with **currying** for cleaner composition

---

# 7️⃣ Function Composition

### 🧩 Definition

**Function Composition** is combining multiple functions to form a **new function**.
The output of one function becomes the input of the next.

---

### 🧩 Example

```javascript
const add = (x) => x + 2;
const multiply = (x) => x * 3;

// Compose manually
const composed = (x) => multiply(add(x));
console.log(composed(5)); // (5 + 2) * 3 = 21
```

Using a composition utility:

```javascript
const compose = (f, g) => (x) => f(g(x));
const result = compose(multiply, add);
console.log(result(5)); // 21
```

---

### ✅ Benefits

* Promotes **code reusability**
* Encourages **clean, declarative flow**
* Reduces intermediate variables

### ⚠️ Challenges

* Hard to trace errors in deep compositions
* Readability suffers if overused

### 💡 Best Practices

* Keep composed functions **small and pure**
* Use tools like **Ramda** or **Lodash/fp** for cleaner composition
* Write compositions **left-to-right** for better readability (e.g., using `pipe()`)

---

