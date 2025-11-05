## 🧩 1. `forEach()` Loop

### ✅ Basic Idea
`forEach()` is an **array method** in JavaScript.  
It executes a **callback function** once for each element in the array.

### 🧠 Syntax
```js
array.forEach(function(element, index, array) {
  // code to execute for each element
});
````

### 💡 Example

```js
const numbers = [1, 2, 3, 4];

numbers.forEach(function(num, index) {
  console.log(`Index ${index}: ${num}`);
});
```

**Output:**

```
Index 0: 1
Index 1: 2
Index 2: 3
Index 3: 4
```

### ⚙️ Key Points

* Works **only on arrays**.
* **Cannot** use `break` or `continue`.
* Always iterates **all elements**.
* Does **not return** a new array.

### 🔥 Advanced Tip

Use arrow functions for cleaner code:

```js
numbers.forEach((num, i) => console.log(`num: ${num}, index: ${i}`));
```

---

## 🧾 2. `for...in` Loop

### ✅ Basic Idea

`for...in` loops iterate over the **keys (property names)** of an **object**.

### 🧠 Syntax

```js
for (let key in object) {
  // code using object[key]
}
```

### 💡 Example

```js
const person = { name: "Alice", age: 25, city: "Paris" };

for (let key in person) {
  console.log(`${key}: ${person[key]}`);
}
```

**Output:**

```
name: Alice
age: 25
city: Paris
```

### ⚙️ Key Points

* Iterates **enumerable properties** (keys).
* Keys are returned as **strings**.
* Works on arrays but **not recommended** (order not guaranteed).

```js
const arr = ["a", "b", "c"];
for (let i in arr) {
  console.log(i); // prints 0, 1, 2 (indexes)
}
```

### ⚠️ Avoid Inherited Properties

Use `hasOwnProperty()` to filter inherited keys:

```js
for (let key in obj) {
  if (obj.hasOwnProperty(key)) {
    console.log(key);
  }
}
```

---

## 🔁 3. `for...of` Loop

### ✅ Basic Idea

`for...of` iterates over **iterable objects** like:

* Arrays
* Strings
* Maps
* Sets

### 🧠 Syntax

```js
for (let value of iterable) {
  // use value
}
```

### 💡 Example

```js
const numbers = [10, 20, 30];

for (let num of numbers) {
  console.log(num);
}
```

**Output:**

```
10
20
30
```

### 🧵 Works on Strings

```js
for (let char of "Hello") {
  console.log(char);
}
```

**Output:**

```
H
e
l
l
o
```

### 🗺️ Works on Maps/Sets

```js
const map = new Map([
  ["name", "Alice"],
  ["age", 25],
]);

for (let [key, value] of map) {
  console.log(`${key} = ${value}`);
}
```

**Output:**

```
name = Alice
age = 25
```

### ⚙️ Key Points

* Iterates **values**, not keys.
* Works on **iterables only**.
* Supports `break` and `continue`.

---

## ⚖️ Comparison Table

| Feature            | `forEach()`                   | `for...in`                  | `for...of`                |
| ------------------ | ----------------------------- | --------------------------- | ------------------------- |
| Type               | Array method                  | Loop construct              | Loop construct            |
| Iterates over      | Array **values**              | Object **keys**             | Iterable **values**       |
| Works on Objects   | ❌ No                          | ✅ Yes                       | ❌ No                      |
| Works on Arrays    | ✅ Yes                         | ⚠️ Yes (not recommended)    | ✅ Yes                     |
| Can break/continue | ❌ No                          | ✅ Yes                       | ✅ Yes                     |
| Returns value      | ❌ No                          | ❌ No                        | ❌ No                      |
| Best use case      | Apply function to array items | Loop over object properties | Loop over iterable values |

---

## 🧠 Example: All Three Together

```js
const arr = ["apple", "banana", "cherry"];
const obj = { a: 1, b: 2, c: 3 };

// forEach
arr.forEach(item => console.log("forEach:", item));

// for...in
for (let key in obj) {
  console.log("for...in:", key, obj[key]);
}

// for...of
for (let fruit of arr) {
  console.log("for...of:", fruit);
}
```

---

## 📘 Summary

* Use **`forEach()`** for arrays when you don’t need to break early.
* Use **`for...in`** for object keys.
* Use **`for...of`** for iterating over iterable values (arrays, strings, maps, sets).

---