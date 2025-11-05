# 🟢 JavaScript Arrays and Their Methods

---

## 📘 What is an Array?


An **array** is a **collection of elements** stored in a single variable.
Each value is called an **element**, and every element has an **index number** (starting from `0`).

---

## 🧩 Example:

```javascript
let fruits = ["apple", "banana", "cherry"];
console.log(fruits[0]); // "apple"
console.log(fruits.length); // 3
````

---

## 🧠 Why Use Arrays?

| Reason                                   | Description |
| ---------------------------------------- | ----------- |
| 📦 Store multiple values in one variable |             |
| 🔁 Iterate easily with loops             |             |
| ⚡ Many powerful built-in methods         |             |
| 🧾 Dynamic — can grow or shrink in size  |             |

---

## 🛠️ Array Creation

```javascript
let arr1 = [10, 20, 30];               // Literal notation (recommended)
let arr2 = new Array(1, 2, 3);         // Constructor
let arr3 = Array.of(5, 6, 7);          // ES6 method
let arr4 = Array.from("Hello");        // Converts string → ['H','e','l','l','o']
```

---

# ⚙️ Common Array Properties

| Property      | Description                 | Example                  |
| ------------- | --------------------------- | ------------------------ |
| `length`      | Returns array size          | `arr.length`             |
| `constructor` | Function that created array | `arr.constructor`        |
| `prototype`   | Used to add new methods     | `Array.prototype.myFunc` |

---

# 🧩 Array Methods — (Basic ➜ Advanced)

---

## 🔸 1. push() — Add element at end

```javascript
let nums = [1, 2];
nums.push(3);
console.log(nums); // [1, 2, 3]
```

---

## 🔸 2. pop() — Remove last element

```javascript
let nums = [1, 2, 3];
nums.pop();
console.log(nums); // [1, 2]
```

---

## 🔸 3. unshift() — Add element at start

```javascript
let nums = [2, 3];
nums.unshift(1);
console.log(nums); // [1, 2, 3]
```

---

## 🔸 4. shift() — Remove first element

```javascript
let nums = [1, 2, 3];
nums.shift();
console.log(nums); // [2, 3]
```

---

## 🔸 5. concat() — Merge arrays

```javascript
let a = [1, 2];
let b = [3, 4];
let merged = a.concat(b);
console.log(merged); // [1,2,3,4]
```

---

## 🔸 6. slice() — Extract portion (non-mutating)

```javascript
let arr = [10, 20, 30, 40];
let part = arr.slice(1, 3);
console.log(part); // [20, 30]
```

---

## 🔸 7. splice() — Add/Remove elements (mutates)

```javascript
let arr = [1, 2, 3, 4];
arr.splice(2, 1, "X"); // remove 1 element at index 2, add 'X'
console.log(arr); // [1, 2, "X", 4]
```

---

## 🔸 8. indexOf() / lastIndexOf()

```javascript
let arr = [10, 20, 30, 10];
console.log(arr.indexOf(10));      // 0
console.log(arr.lastIndexOf(10));  // 3
```

---

## 🔸 9. includes() — Check existence

```javascript
let arr = [1, 2, 3];
console.log(arr.includes(2)); // true
```

---

## 🔸 10. join() — Convert to string

```javascript
let arr = ["a", "b", "c"];
console.log(arr.join("-")); // "a-b-c"
```

---

## 🔸 11. reverse()

```javascript
let arr = [1, 2, 3];
arr.reverse();
console.log(arr); // [3,2,1]
```

---

## 🔸 12. sort()

```javascript
let nums = [30, 5, 100];
nums.sort();             // ["100","30","5"] — sorts as strings
nums.sort((a, b) => a-b);// [5,30,100] — correct numeric sort
```

---

## 🔸 13. forEach() — Loop through array

```javascript
let arr = [10, 20, 30];
arr.forEach((val, index) => console.log(index, val));
```

---

## 🔸 14. map() — Create new transformed array

```javascript
let nums = [1, 2, 3];
let double = nums.map(x => x * 2);
console.log(double); // [2,4,6]
```

---

## 🔸 15. filter() — Filter based on condition

```javascript
let nums = [5, 10, 15];
let result = nums.filter(x => x > 8);
console.log(result); // [10,15]
```

---

## 🔸 16. reduce() — Accumulate to single value

```javascript
let nums = [1, 2, 3, 4];
let sum = nums.reduce((total, val) => total + val, 0);
console.log(sum); // 10
```

---

## 🔸 17. some() — Check if *any* element passes condition

```javascript
let nums = [1, 2, 3];
console.log(nums.some(x => x > 2)); // true
```

---

## 🔸 18. every() — Check if *all* elements pass condition

```javascript
let nums = [1, 2, 3];
console.log(nums.every(x => x > 0)); // true
```

---

## 🔸 19. find() — Return first matching element

```javascript
let nums = [5, 10, 15];
console.log(nums.find(x => x > 6)); // 10
```

---

## 🔸 20. findIndex() — Return index of first match

```javascript
let nums = [5, 10, 15];
console.log(nums.findIndex(x => x > 6)); // 1
```

---

## 🔸 21. flat() — Flatten nested arrays

```javascript
let arr = [1, [2, [3, [4]]]];
console.log(arr.flat(2)); // [1,2,3,[4]]
```

---

## 🔸 22. fill() — Fill array with specific value

```javascript
let arr = [1, 2, 3, 4];
arr.fill(0, 1, 3);
console.log(arr); // [1,0,0,4]
```

---

## 🔸 23. copyWithin() — Copy part of array within itself

```javascript
let arr = [1, 2, 3, 4, 5];
arr.copyWithin(0, 3);
console.log(arr); // [4,5,3,4,5]
```

---

## 🔸 24. toString()

```javascript
let arr = [1, 2, 3];
console.log(arr.toString()); // "1,2,3"
```

---

## 🔸 25. at() — Access using negative index (ES2022)

```javascript
let arr = [10, 20, 30];
console.log(arr.at(-1)); // 30
```

---

## 🧮 Looping Through Arrays

### for loop

```javascript
for (let i = 0; i < arr.length; i++) console.log(arr[i]);
```

### for...of

```javascript
for (let item of arr) console.log(item);
```

### for...in (keys)

```javascript
for (let index in arr) console.log(index);
```

---

# 🧠 Advanced Concepts

---

## 🔹 Array.isArray()

Checks if a value is an array.

```javascript
Array.isArray([1,2,3]); // true
Array.isArray("test");  // false
```

---

## 🔹 Spread Operator (copy/merge arrays)

```javascript
let arr1 = [1,2];
let arr2 = [3,4];
let combined = [...arr1, ...arr2];
console.log(combined); // [1,2,3,4]
```

---

## 🔹 Destructuring Arrays

```javascript
const [first, second] = [10, 20];
console.log(first); // 10
```

---

# 💬 Common Interview Questions

### Q1. What is the difference between `forEach()` and `map()`?

* `forEach()` — executes a function for each element (doesn’t return anything).
* `map()` — creates and returns a new transformed array.

---

### Q2. What’s the difference between `slice()` and `splice()`?

| Feature                 | `slice()`              | `splice()`                      |
| ----------------------- | ---------------------- | ------------------------------- |
| Mutates original array? | ❌ No                   | ✅ Yes                           |
| Returns                 | New array              | Removed elements                |
| Syntax                  | `arr.slice(start,end)` | `arr.splice(start,count,items)` |

---

### Q3. Difference between `find()` and `filter()`?

* `find()` → Returns **first** matching element.
* `filter()` → Returns **all** matching elements.

---

### Q4. How to remove duplicates from an array?

```javascript
let arr = [1, 2, 2, 3];
let unique = [...new Set(arr)];
console.log(unique); // [1,2,3]
```

---

### Q5. How to flatten a nested array?

```javascript
let nested = [1, [2, [3]]];
console.log(nested.flat(2)); // [1,2,3]
```

---

### Q6. How to merge two arrays without duplicates?

```javascript
let a = [1,2], b = [2,3];
let merged = [...new Set([...a, ...b])];
console.log(merged); // [1,2,3]
```

---

### Q7. How to sum all numbers in an array?

```javascript
let arr = [1,2,3,4];
let total = arr.reduce((sum, val) => sum + val, 0);
console.log(total); // 10
```

---

# ✅ Quick Summary Table

| Method      | Purpose          | Mutates? |
| ----------- | ---------------- | -------- |
| `push()`    | Add to end       | ✅        |
| `pop()`     | Remove last      | ✅        |
| `shift()`   | Remove first     | ✅        |
| `unshift()` | Add to start     | ✅        |
| `concat()`  | Merge arrays     | ❌        |
| `slice()`   | Extract subarray | ❌        |
| `splice()`  | Add/remove items | ✅        |
| `map()`     | Transform        | ❌        |
| `filter()`  | Filter items     | ❌        |
| `reduce()`  | Accumulate       | ❌        |
| `find()`    | Find first match | ❌        |
| `some()`    | Test any         | ❌        |
| `every()`   | Test all         | ❌        |
| `sort()`    | Sort array       | ✅        |
| `reverse()` | Reverse array    | ✅        |

---
