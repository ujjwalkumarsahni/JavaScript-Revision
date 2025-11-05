# 🔹 Functions in JavaScript

---

## 🧠 What is a Function?

A **function** in JavaScript is a **block of code** designed to **perform a specific task**.  
It runs only when it is **called (invoked)**.

Functions make code **modular, reusable, and organized**.

---

## 🧩 Syntax

```javascript
function functionName(parameters) {
  // code to execute
}
````

**Calling the function:**

```javascript
functionName();
```

---

## 🎯 Why Use Functions?

| Reason                 | Description                             |
| ---------------------- | --------------------------------------- |
| ♻️ **Reusability**     | Write once, use multiple times          |
| 🧠 **Modularity**      | Break large programs into smaller parts |
| ⚙️ **Organization**    | Improves code structure and readability |
| 🧾 **Maintainability** | Easier to debug and update              |

---

## 🔸 1. Function Declaration (Named Function)

### 📘 Definition:

A **function declaration** defines a named function that can be **hoisted** (called before definition).

### 🧩 Example:

```javascript
function greet() {
  console.log("Hello, JavaScript!");
}

greet(); // Calling the function
```

**🟢 Output:**

```
Hello, JavaScript!
```

✅ Function declarations are **hoisted** to the top of their scope.

---

## 🔸 2. Function Expression

### 📘 Definition:

A **function expression** involves assigning a function to a **variable**.
Unlike declarations, it is **not hoisted**.

### 🧩 Example:

```javascript
const greet = function() {
  console.log("Hello from Function Expression!");
};

greet();
```

**🟢 Output:**

```
Hello from Function Expression!
```

🚫 You **cannot call** it before its definition.

---

## 🔸 3. Arrow Functions (ES6)

### 📘 Definition:

Arrow functions are a **shorter syntax** for writing function expressions.
They also **do not bind their own `this`**.

### 🧩 Syntax:

```javascript
const functionName = (parameters) => {
  // code
};
```

### 🧩 Example:

```javascript
const add = (a, b) => {
  return a + b;
};

console.log(add(5, 3));
```

**🟢 Output:**

```
8
```

### 🧠 Short Form (Implicit Return):

If the function body has only one expression, you can omit `{}` and `return`.

```javascript
const multiply = (x, y) => x * y;
console.log(multiply(4, 5)); // 20
```

---

## 🔸 4. Parameters and Arguments

### 📘 Definition:

Parameters act as **variables** inside a function that accept values (**arguments**) when the function is called.

### 🧩 Example:

```javascript
function greet(name) {
  console.log("Hello, " + name);
}

greet("Alice"); // "Alice" is an argument
```

**🟢 Output:**

```
Hello, Alice
```

---

## 🔸 5. Default Parameter Values

### 📘 Definition:

You can assign **default values** to parameters to avoid `undefined` if no argument is passed.

### 🧩 Example:

```javascript
function greet(name = "Guest") {
  console.log("Welcome, " + name);
}

greet("Bob");   // Output: Welcome, Bob
greet();        // Output: Welcome, Guest
```

---

## 🔸 6. Return Statement

### 📘 Definition:

The `return` statement sends a value **back to the caller** and **ends function execution**.

### 🧩 Example:

```javascript
function sum(a, b) {
  return a + b;
}

let result = sum(10, 5);
console.log("Result:", result);
```

**🟢 Output:**

```
Result: 15
```

---

## 🔸 7. Scope in JavaScript

Scope determines **where variables and functions are accessible**.

| Scope Type               | Description                         | Example                                                  |
| ------------------------ | ----------------------------------- | -------------------------------------------------------- |
| **Global Scope**         | Accessible anywhere                 | Declared outside all blocks                              |
| **Local/Function Scope** | Accessible only inside the function | Declared with `var`, `let`, or `const` inside a function |
| **Block Scope**          | Accessible only inside `{}` block   | Declared with `let` or `const` inside blocks             |

---

### 🧩 Example:

```javascript
let globalVar = "Global";

function example() {
  let localVar = "Local";
  if (true) {
    let blockVar = "Block";
    console.log(blockVar); // ✅ accessible here
  }
  console.log(localVar); // ✅ accessible here
}

example();
console.log(globalVar); // ✅ accessible
// console.log(localVar); ❌ Error: not defined
```

---

## 🔸 8. Hoisting in JavaScript

### 📘 Definition:

**Hoisting** is JavaScript’s behavior of **moving declarations to the top** of the current scope before code execution.

---

### 🧠 Function Hoisting:

Function **declarations** are hoisted, meaning you can call them before defining them.

```javascript
sayHello(); // ✅ Works due to hoisting

function sayHello() {
  console.log("Hello!");
}
```

---

### 🚫 Function Expression & Arrow Function Hoisting:

They are **not hoisted**, so calling them before declaration causes an error.

```javascript
sayHi(); // ❌ Error: Cannot access 'sayHi' before initialization

const sayHi = function() {
  console.log("Hi!");
};
```

---

### 🧠 Variable Hoisting:

Variables declared with `var` are **hoisted** but **initialized as undefined**.
Variables declared with `let` or `const` are **not accessible before declaration** (temporal dead zone).

```javascript
console.log(a); // undefined
var a = 5;

console.log(b); // ❌ ReferenceError
let b = 10;
```

---

## ⚖️ Comparison Summary

| Concept                | Description                     | Hoisted? |
| ---------------------- | ------------------------------- | -------- |
| `function declaration` | Standard named function         | ✅ Yes    |
| `function expression`  | Function assigned to a variable | ❌ No     |
| `arrow function`       | Short syntax, no `this` binding | ❌ No     |

---

## 💬 Common Interview Questions & Answers

### Q1. What is the difference between Function Declaration and Function Expression?

| Function Declaration            | Function Expression                     |
| ------------------------------- | --------------------------------------- |
| Named function                  | Assigned to a variable                  |
| Hoisted                         | Not hoisted                             |
| Example:<br>`function test(){}` | Example:<br>`const test = function(){}` |

---

### Q2. What is an Arrow Function and how is it different?

> Arrow functions are a concise syntax for function expressions and do **not have their own `this`, `arguments`, or `super`** bindings.

---

### Q3. What is the use of the `return` statement?

> It returns a value from a function to where it was called and stops further execution inside that function.

---

### Q4. What is Scope in JavaScript?

> Scope defines where variables and functions can be accessed — Global, Function (Local), or Block level.

---

### Q5. What is Hoisting?

> Hoisting is JavaScript’s behavior of moving declarations to the top of their scope before code execution.

---

### Q6. Can Arrow Functions be hoisted?

> ❌ No, arrow functions (and function expressions) are **not hoisted**.

---

### Q7. Can we have default parameter values?

> ✅ Yes, by assigning default values to parameters:

```javascript
function greet(name = "Guest") {
  console.log("Hi", name);
}
```

---

### Q8. Can a function return multiple values?

> ✅ Yes, by returning an **array** or **object**:

```javascript
function getUser() {
  return { name: "Alice", age: 25 };
}
```

