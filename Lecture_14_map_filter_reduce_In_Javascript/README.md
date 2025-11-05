
# 🔁 JavaScript Array Methods: `map()`, `filter()`, and `reduce()`

This guide explains three essential higher-order functions in JavaScript:
- `map()`
- `filter()`
- `reduce()`

They are among the most commonly asked topics in JavaScript interviews.

---

## 🗺️ 1. `map()`

### ✅ Description
The `map()` method creates a **new array** by applying a **callback function** to each element of the original array.

### 🧠 Syntax
```js
array.map((element, index, array) => {
  return transformedElement;
});
````

### 💡 Example

```js
const numbers = [1, 2, 3, 4];
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8]
```

### ⚙️ Key Points

* Returns a **new array**.
* Does **not** modify the original array.
* Executes the callback once for each element.

---

## 🔍 2. `filter()`

### ✅ Description

The `filter()` method creates a **new array** containing only the elements that **pass a test** (return `true`).

### 🧠 Syntax

```js
array.filter((element, index, array) => {
  return condition; // true to keep the element
});
```

### 💡 Example

```js
const numbers = [1, 2, 3, 4, 5, 6];
const even = numbers.filter(num => num % 2 === 0);
console.log(even); // [2, 4, 6]
```

### ⚙️ Key Points

* Returns a **new array** (can be empty).
* Does **not** modify the original array.
* Used for **filtering data**.

---

## ➕ 3. `reduce()`

### ✅ Description

The `reduce()` method reduces all array elements into **a single value** using an **accumulator**.

### 🧠 Syntax

```js
array.reduce((accumulator, currentValue, index, array) => {
  return updatedAccumulator;
}, initialValue);
```

### 💡 Example

```js
const numbers = [1, 2, 3, 4];
const sum = numbers.reduce((acc, num) => acc + num, 0);
console.log(sum); // 10
```

### ⚙️ Key Points

* Returns **one value** (not an array).
* Useful for **totals**, **counts**, **aggregations**.
* The **initial value** is optional but recommended.

---

## 🧠 Combined Example

```js
const numbers = [1, 2, 3, 4, 5, 6];

const result = numbers
  .map(num => num * 2)        // [2, 4, 6, 8, 10, 12]
  .filter(num => num > 5)     // [6, 8, 10, 12]
  .reduce((sum, num) => sum + num, 0); // 36

console.log(result);
```

---

## ⚖️ Comparison Table

| Feature          | `map()`            | `filter()`             | `reduce()`               |
| ---------------- | ------------------ | ---------------------- | ------------------------ |
| Purpose          | Transform elements | Select elements        | Combine into one value   |
| Returns          | New **array**      | New **filtered array** | Single **value**         |
| Changes original | ❌ No               | ❌ No                   | ❌ No                     |
| Callback returns | New element        | `true` / `false`       | Accumulator value        |
| Common use       | Transform data     | Filter data            | Sum, count, or aggregate |

---

## 💬 Common Interview Questions & Answers

### 🧩 **Q1: What is the difference between `map()` and `forEach()`?**

**A:**

* `map()` returns a **new array** with transformed elements.
* `forEach()` simply **executes a function** for each element and **returns undefined**.

Example:

```js
const arr = [1, 2, 3];
const doubled = arr.map(x => x * 2); // [2, 4, 6]
arr.forEach(x => console.log(x * 2)); // prints but returns undefined
```

---

### 🧩 **Q2: Can `filter()` change the number of elements?**

**A:**
Yes, it returns **only the elements that pass** the condition.
It can return fewer elements or even an **empty array**.

---

### 🧩 **Q3: What happens if you don’t give an initial value to `reduce()`?**

**A:**
If no `initialValue` is provided, the **first element** of the array is used as the initial accumulator, and iteration starts from the **second element**.
However, **this can cause errors** if the array is empty — so always provide one.

---

### 🧩 **Q4: Can you use `map()` and `filter()` on objects?**

**A:**
No, they are **array methods**.
To use them on objects, you must first convert the object into an array using:

```js
Object.keys(obj), Object.values(obj), or Object.entries(obj)
```

---

### 🧩 **Q5: Write a one-line code to find the sum of even numbers from an array.**

**A:**

```js
const sumEven = arr.filter(x => x % 2 === 0).reduce((a, b) => a + b, 0);
```

---

### 🧩 **Q6: What is the output of the following code?**

```js
[1, 2, 3].map(num => {
  if (num % 2 === 0) return num * 2;
});
```

**Answer:**
`[undefined, 4, undefined]` — because when the condition fails, nothing is returned (which defaults to `undefined`).

---

### 🧩 **Q7: Can `reduce()` return an object or array?**

**A:**
Yes! `reduce()` can return **any data type**, depending on what you accumulate.

Example:

```js
const names = ["Alice", "Bob", "Charlie"];
const nameLengths = names.reduce((acc, name) => {
  acc[name] = name.length;
  return acc;
}, {});
console.log(nameLengths); // { Alice: 5, Bob: 3, Charlie: 7 }
```

---

## 🧾 Summary

* **`map()`** → transforms every element → returns new array
* **`filter()`** → keeps elements that meet condition → returns new array
* **`reduce()`** → combines elements into one value → returns any type

---

### 🧩 Visual Flow

```
[1, 2, 3, 4, 5]
   │
   ├─ map(x => x * 2) → [2, 4, 6, 8, 10]
   │
   ├─ filter(x => x > 5) → [6, 8, 10]
   │
   └─ reduce((a, b) => a + b, 0) → 24
```



