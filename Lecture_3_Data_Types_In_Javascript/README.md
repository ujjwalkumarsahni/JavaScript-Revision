# 🧠 JavaScript Data Types

In JavaScript, **data types** specify the kind of values that can be stored and manipulated within a program.

JavaScript has **two main categories** of data types:

1. **Primitive Data Types** (7 types)
2. **Non-Primitive / Reference Data Types**

---

## 🟢 1. Primitive Data Types
Primitive data types are **immutable** (cannot be changed) and **store a single value**.

| Type | Description | Example |
|------|--------------|----------|
| **String** | Sequence of characters | `"Hello World"` |
| **Number** | Numeric values | `10`, `10.5` |
| **Boolean** | Logical values (`true` / `false`) | `true` |
| **Null** | Represents intentional absence of value | `null` |
| **Undefined** | A variable declared but not assigned a value | `undefined` |
| **Symbol** | Unique and immutable identifier | `Symbol('id')` |
| **BigInt** | For large integers beyond the `Number` limit | `12345678901234567890n` |

---

### 🔹 String
A **string** represents text enclosed in quotes (`''`, `""`, or `` `` ``).

**Example:**
```javascript
let name = "John";
let message = 'Welcome to JavaScript!';
let greeting = `Hello, ${name}!`; // Template literal
console.log(greeting); // Output: Hello, John!
````

**Type check:**

```javascript
console.log(typeof name); // string
```

---

### 🔹 Number

The **number** type represents both **integer** and **floating-point** values.

**Example:**

```javascript
let age = 25;
let price = 99.99;
let temperature = -5;
```

**Special numeric values:**

```javascript
console.log(1 / 0);    // Infinity
console.log(-1 / 0);   // -Infinity
console.log("A" * 2);  // NaN (Not a Number)
```

**Type check:**

```javascript
console.log(typeof age); // number
```

---

### 🔹 Boolean

A **Boolean** has only two values: `true` or `false`.
Used in **conditions and logical operations**.

**Example:**

```javascript
let isLoggedIn = true;
let isAdult = false;

console.log(10 > 5); // true
console.log(10 < 5); // false
```

**Type check:**

```javascript
console.log(typeof isLoggedIn); // boolean
```

---

### 🔹 Null

The **null** value represents **intentional absence** or “no value”.

**Example:**

```javascript
let data = null;
console.log(data); // null
console.log(typeof data); // object (known JavaScript bug)
```

🧠 **Note:**
`typeof null` returns `"object"` — this is a historical JavaScript quirk.

---

### 🔹 Undefined

A variable that has been declared but **not assigned** a value is `undefined`.

**Example:**

```javascript
let x;
console.log(x); // undefined
console.log(typeof x); // undefined
```

---

### 🔹 Symbol

Introduced in **ES6**, a **Symbol** is a unique and immutable identifier — often used as object keys to avoid property name conflicts.

**Example:**

```javascript
const id1 = Symbol('id');
const id2 = Symbol('id');
console.log(id1 === id2); // false (always unique)
```

**Type check:**

```javascript
console.log(typeof id1); // symbol
```

---

### 🔹 BigInt

Introduced in **ES11 (2020)**, **BigInt** allows representation of integers **larger than `Number.MAX_SAFE_INTEGER`** (`2^53 - 1`).

**Example:**

```javascript
const bigNum = 123456789012345678901234567890n;
console.log(bigNum);
console.log(typeof bigNum); // bigint
```

**Note:** BigInt cannot be mixed with regular numbers:

```javascript
let x = 10n;
let y = 5;
// console.log(x + y); ❌ TypeError
```

---

## 🟠 2. Non-Primitive (Reference) Data Types

These data types **store references** to values (not the actual values).

| Type         | Example                     |
| ------------ | --------------------------- |
| **Object**   | `{ name: "John", age: 30 }` |
| **Array**    | `[1, 2, 3, 4]`              |
| **Function** | `function greet() { ... }`  |

**Example:**

```javascript
let person = { name: "Alice", age: 25 };
let numbers = [10, 20, 30];

console.log(typeof person); // object
console.log(typeof numbers); // object
```


## 💬 JavaScript Data Types – Interview Questions & Answers

---

### 🟢 1. What are data types in JavaScript?

**Answer:**

> Data types define the type of value a variable can hold.
> JavaScript is a **dynamically typed language**, meaning you don’t need to declare the type explicitly — it’s determined at runtime.

**Example:**

```javascript
let name = "John";  // String
let age = 25;       // Number
let isAdmin = true; // Boolean
```

---

### 🟠 2. How many data types are there in JavaScript?

**Answer:**

> JavaScript has **7 primitive data types** and **1 non-primitive (reference) type**.

**Primitive Data Types:**

1. String
2. Number
3. Boolean
4. Null
5. Undefined
6. Symbol
7. BigInt

**Non-Primitive Data Type:**

* Object (includes Arrays and Functions)

---

### 🔵 3. What is a String in JavaScript?

**Answer:**

> A **string** represents a sequence of characters enclosed in quotes (`'`, `"`, or `` ` ``).

**Example:**

```javascript
let name = "Alice";
let message = `Hello, ${name}!`;
```

**Output:**
`Hello, Alice!`

---

### 🟣 4. What is a Number in JavaScript?

**Answer:**

> The **number** type represents both integers and floating-point numbers.

**Example:**

```javascript
let age = 30;
let price = 99.99;
let temperature = -5;
```

**Special numeric values:**

```javascript
console.log(1 / 0);     // Infinity
console.log(-1 / 0);    // -Infinity
console.log("Hi" * 3);  // NaN (Not a Number)
```

---

### 🟡 5. What is a Boolean in JavaScript?

**Answer:**

> A **Boolean** represents logical values — either `true` or `false`.

**Example:**

```javascript
let isOnline = true;
let isAdult = false;

console.log(10 > 5); // true
```

---

### 🟠 6. What is Null in JavaScript?

**Answer:**

> The **null** type represents the intentional absence of any object value.

**Example:**

```javascript
let data = null;
console.log(data); // null
console.log(typeof data); // object (known bug)
```

🧠 **Note:**
`typeof null` returns `"object"` — this is a long-standing bug in JavaScript.

---

### 🔵 7. What is Undefined in JavaScript?

**Answer:**

> A variable that has been declared but not assigned a value is **undefined**.

**Example:**

```javascript
let x;
console.log(x); // undefined
console.log(typeof x); // "undefined"
```

---

### 🟣 8. What is a Symbol in JavaScript?

**Answer:**

> A **Symbol** is a unique and immutable identifier introduced in **ES6**.
> It’s often used to avoid naming conflicts in objects.

**Example:**

```javascript
const id1 = Symbol("id");
const id2 = Symbol("id");
console.log(id1 === id2); // false
```

---

### 🟢 9. What is BigInt in JavaScript?

**Answer:**

> **BigInt** was introduced in **ES2020** to represent integers larger than `2^53 - 1` (Number’s limit).

**Example:**

```javascript
const bigNum = 123456789012345678901234567890n;
console.log(bigNum);
console.log(typeof bigNum); // bigint
```

⚠️ **Note:**
BigInt cannot be mixed with regular numbers.

```javascript
let x = 10n;
let y = 5;
// console.log(x + y); // TypeError
```

---

### 🟡 10. What is the difference between Primitive and Non-Primitive data types?

| Feature    | Primitive                     | Non-Primitive                     |
| ---------- | ----------------------------- | --------------------------------- |
| Type       | Single value                  | Collection/reference              |
| Mutability | Immutable                     | Mutable                           |
| Example    | String, Number, Boolean, etc. | Object, Array, Function           |
| Stored     | Value stored directly         | Reference (memory address) stored |

---

### 🟠 11. What does `typeof` operator do?

**Answer:**

> The `typeof` operator is used to find the **data type** of a value or variable.

**Example:**

```javascript
console.log(typeof "Hello");    // string
console.log(typeof 123);        // number
console.log(typeof true);       // boolean
console.log(typeof null);       // object
console.log(typeof undefined);  // undefined
console.log(typeof Symbol());   // symbol
console.log(typeof 123n);       // bigint
```

---

### 🟢 12. What is the output of `typeof null`?

**Answer:**

> It returns `"object"` — this is a **bug** in JavaScript that exists for historical reasons.

---

### 🟣 13. Is JavaScript dynamically typed or statically typed?

**Answer:**

> JavaScript is a **dynamically typed language**, meaning the data type of a variable is determined **at runtime**, not during declaration.

**Example:**

```javascript
let data = 5;      // number
data = "Hello";    // string
```