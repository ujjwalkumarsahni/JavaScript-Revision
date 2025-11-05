# 🧮 JavaScript Variables

## 🟢 What is a Variable?
A **variable** in JavaScript is a **named storage location** used to hold data or values that can be used and manipulated in a program.

You can think of a variable as a **container** for storing information.

**Example:**
```javascript
let name = "John";
let age = 25;
````

---

## 🟠 Declaring Variables

In JavaScript, variables can be declared using three keywords:

1. `var`
2. `let`
3. `const`

---

## 🔹 1. var

* Introduced in **ES5** and earlier.
* **Function-scoped** (accessible inside the function where declared).
* **Can be redeclared and updated**.
* Supports **hoisting**, meaning it is moved to the top of its scope during execution.

**Example:**

```javascript
var city = "Delhi";
var city = "Mumbai"; // Redeclaration allowed
console.log(city);   // Output: Mumbai
```

🧠 **Note:** `var` can cause bugs in large codebases because of its loose scoping behavior.

---

## 🔹 2. let

* Introduced in **ES6 (2015)**.
* **Block-scoped** (only accessible inside `{}` where declared).
* **Can be updated but not redeclared** in the same scope.
* **Hoisted** but **not initialized** (known as Temporal Dead Zone).

**Example:**

```javascript
let language = "JavaScript";
language = "Python"; // Allowed (update)
console.log(language); // Output: Python
```

❌ Redeclaration not allowed:

```javascript
let language = "JavaScript";
let language = "Python"; // Error
```

---

## 🔹 3. const

* Introduced in **ES6**.
* **Block-scoped** (like `let`).
* **Cannot be updated or redeclared**.
* Must be **initialized** at the time of declaration.

**Example:**

```javascript
const PI = 3.14159;
console.log(PI); // Output: 3.14159
```

❌ Reassignment or redeclaration not allowed:

```javascript
const PI = 3.14159;
PI = 3.14; // Error
```

---

## 🧠 Difference Between var, let, and const

| Feature                 | var                                | let           | const         |
| ----------------------- | ---------------------------------- | ------------- | ------------- |
| Scope                   | Function-scoped                    | Block-scoped  | Block-scoped  |
| Redeclaration           | ✅ Allowed                          | ❌ Not allowed | ❌ Not allowed |
| Reassignment            | ✅ Allowed                          | ✅ Allowed     | ❌ Not allowed |
| Hoisting                | ✅ Yes (initialized as `undefined`) | ⚠️ Yes (TDZ)  | ⚠️ Yes (TDZ)  |
| Initialization Required | ❌ No                               | ❌ No          | ✅ Yes         |

---

## 🔵 Hoisting

**Hoisting** is JavaScript’s default behavior of **moving declarations to the top** of the current scope during compilation.

**Example:**

```javascript
console.log(a); // Output: undefined
var a = 10;
```

But with `let` and `const`, accessing before declaration gives an error:

```javascript
console.log(b); // ReferenceError
let b = 20;
```

---

## 🟣 Variable Naming Rules

1. Must begin with a **letter**, **underscore (`_`)**, or **dollar sign (`$`)**
2. Cannot start with a number
3. Case-sensitive (`name` ≠ `Name`)
4. No reserved words (like `if`, `for`, `while`, etc.)

**Examples:**

```javascript
let _name = "Alex";
let $price = 100;
let userAge = 25;
```


## 🧮 JavaScript Variables – Interview Questions & Answers

## 🟢 1. What is a Variable in JavaScript?
A **variable** is a container for storing data values in JavaScript.  
It allows developers to **store, reuse, and manipulate data** throughout a program.

**Example:**
```javascript
let name = "John";
let age = 25;
````

---

## 🟠 2. How Do You Declare Variables in JavaScript?

Variables can be declared using **three keywords**:

* `var`
* `let`
* `const`

**Example:**

```javascript
var city = "Delhi";
let country = "India";
const PI = 3.14;
```

---

## 🔵 3. What Is the Difference Between var, let, and const?

| Feature        | var                                | let                         | const                       |
| -------------- | ---------------------------------- | --------------------------- | --------------------------- |
| Scope          | Function-scoped                    | Block-scoped                | Block-scoped                |
| Redeclaration  | ✅ Allowed                          | ❌ Not allowed               | ❌ Not allowed               |
| Reassignment   | ✅ Allowed                          | ✅ Allowed                   | ❌ Not allowed               |
| Hoisting       | ✅ Yes (initialized as `undefined`) | ⚠️ Yes (Temporal Dead Zone) | ⚠️ Yes (Temporal Dead Zone) |
| Initialization | Optional                           | Optional                    | Required                    |

**Example:**

```javascript
var x = 10; // can be redeclared
let y = 20; // can be updated but not redeclared
const z = 30; // cannot be changed
```

---

## 🟣 4. What Is the Scope of a Variable?

**Scope** determines where a variable can be accessed.

* `var` → **Function-scoped**
* `let` and `const` → **Block-scoped**

**Example:**

```javascript
{
  let name = "John";
  console.log(name); // Works
}
console.log(name); // Error - block scoped
```

---

## 🟡 5. What Is Hoisting in JavaScript?

**Hoisting** is JavaScript’s default behavior of moving variable declarations to the top of their scope during execution.

**Example with `var`:**

```javascript
console.log(a); // Output: undefined
var a = 10;
```

**Example with `let` and `const`:**

```javascript
console.log(b); // ReferenceError
let b = 20;
```

---

## 🟠 6. Can You Redeclare and Reassign Variables?

| Keyword | Redeclare | Reassign |
| ------- | --------- | -------- |
| `var`   | ✅ Yes     | ✅ Yes    |
| `let`   | ❌ No      | ✅ Yes    |
| `const` | ❌ No      | ❌ No     |

**Example:**

```javascript
var a = 10;
var a = 20; // OK

let b = 30;
b = 40; // OK
// let b = 50; ❌ Error

const c = 100;
// c = 200; ❌ Error
```

---

## 🔵 7. What Are the Rules for Naming Variables?

1. Must start with a **letter**, **underscore (`_`)**, or **dollar sign (`$`)**
2. Cannot start with a **number**
3. **Case-sensitive** (`name` ≠ `Name`)
4. Cannot use **JavaScript reserved words** (`if`, `for`, `while`, etc.)

**Example:**

```javascript
let _count = 10;
let $price = 99;
let userName = "Alice";
```

---

## 🟣 8. What Happens If You Use a Variable Without Declaring It?

If you assign a value to an undeclared variable, JavaScript creates it as a **global variable**, which is considered **bad practice**.

**Example:**

```javascript
x = 10; // No declaration
console.log(x); // Works, but bad practice
```

---

## 🟢 9. Which Keyword Should You Use Most Often?

**Answer:**

* Use **`const`** → when the value should not change.
* Use **`let`** → when you need to reassign the value.
* Avoid **`var`** → in modern JavaScript (ES6+) due to scoping issues.

---

## 🔴 10. What Is the Temporal Dead Zone (TDZ)?

The **Temporal Dead Zone (TDZ)** is the time between a variable being hoisted and initialized.
During this time, the variable **cannot be accessed**.

**Example:**

```javascript
console.log(x); // ReferenceError
let x = 5;
```




