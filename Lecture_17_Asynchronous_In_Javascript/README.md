
# ⚙️ Asynchronous JavaScript 

---

## 📘 What is Asynchronous JavaScript?

JavaScript is **single-threaded**, meaning it executes **one task at a time** in a single main thread.  

However, tasks like fetching data or waiting for timers shouldn’t block execution.  
So, JavaScript uses **asynchronous programming** to handle such operations efficiently.

---

## 🧠 Synchronous vs Asynchronous

| Type | Description | Example |
|-------|--------------|----------|
| **Synchronous** | Executes line-by-line; each statement waits for the previous one | Blocking |
| **Asynchronous** | Doesn’t wait for previous operations; allows other tasks to continue | Non-blocking |

---

### 🧩 Example

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Async Task Done");
}, 2000);

console.log("End");
````

**Output:**

```
Start
End
Async Task Done
```

✅ The `setTimeout` runs asynchronously — doesn’t block main thread.

---

# 🔹 1. Callbacks

A **callback** is a function passed as an argument to another function
and executed after some operation completes.

---

### 🧩 Example

```javascript
function fetchData(callback) {
  console.log("Fetching data...");
  setTimeout(() => {
    callback("Data received!");
  }, 2000);
}

fetchData((result) => {
  console.log(result);
});
```

**Output:**

```
Fetching data...
Data received!
```

---

### ❌ Callback Hell

When multiple async operations depend on each other, callbacks can become **deeply nested** and hard to manage.

```javascript
getUser(function (user) {
  getPosts(user.id, function (posts) {
    getComments(posts[0].id, function (comments) {
      console.log(comments);
    });
  });
});
```

This is called **Callback Hell** → hard to read, debug, and maintain.

---

# 🔹 2. Promises

A **Promise** represents the eventual **completion (or failure)** of an asynchronous operation.

---

### 📘 States of a Promise

| State       | Description          |
| ----------- | -------------------- |
| `pending`   | initial state        |
| `fulfilled` | operation successful |
| `rejected`  | operation failed     |

---

### 🧩 Example

```javascript
let promise = new Promise((resolve, reject) => {
  let success = true;

  setTimeout(() => {
    if (success) resolve("Data Loaded");
    else reject("Error Loading Data");
  }, 2000);
});

promise
  .then(result => console.log(result))
  .catch(error => console.log(error))
  .finally(() => console.log("Operation complete"));
```

**Output (success case):**

```
Data Loaded
Operation complete
```

---

### 🔁 Promise Chaining

To avoid callback hell, you can chain `.then()` calls.

```javascript
fetchUser()
  .then(user => fetchPosts(user.id))
  .then(posts => fetchComments(posts[0].id))
  .then(comments => console.log(comments))
  .catch(err => console.log("Error:", err));
```

---

# 🔹 3. async / await (ES8)

Introduced in ES8 (2017), `async/await` makes asynchronous code look **synchronous**.

---

### 📘 Syntax

* `async` makes a function return a Promise.
* `await` pauses execution until the Promise resolves.

---

### 🧩 Example

```javascript
async function getData() {
  console.log("Fetching...");
  let response = await new Promise((resolve) =>
    setTimeout(() => resolve("Data Received!"), 2000)
  );
  console.log(response);
}

getData();
```

**Output:**

```
Fetching...
Data Received!
```

---

### 🧩 Example with Real API (fetch)

```javascript
async function getUser() {
  try {
    let res = await fetch("https://jsonplaceholder.typicode.com/users/1");
    let data = await res.json();
    console.log(data);
  } catch (error) {
    console.error("Error fetching user:", error);
  }
}
getUser();
```

✅ Cleaner and easier to read than nested promises.

---

# 🔹 4. Error Handling in Async Code

### Using `.catch()` with Promises

```javascript
fetch("wrong-url")
  .then(res => res.json())
  .catch(err => console.error("Promise Error:", err));
```

---

### Using `try...catch` with async/await

```javascript
async function fetchData() {
  try {
    let res = await fetch("invalid-url");
    let data = await res.json();
    console.log(data);
  } catch (err) {
    console.error("Caught Error:", err);
  }
}
fetchData();
```

✅ `try...catch` provides structured and readable error handling.

---

# 🔹 5. Event Loop, Microtasks, and Macrotasks

This is one of the most **common interview topics**.

---

## 🧠 Event Loop Overview

The **event loop** continuously checks:

1. Is the **call stack** empty?
2. If yes, it pushes tasks from **callback queues** into the stack.

---

### 📘 Execution Order:

1. **Call Stack** executes main code.
2. **Microtask Queue** (Promises, `queueMicrotask`)
3. **Macrotask Queue** (setTimeout, setInterval, setImmediate)

---

### 🧩 Example

```javascript
console.log("Start");

setTimeout(() => console.log("Macrotask"), 0);

Promise.resolve().then(() => console.log("Microtask"));

console.log("End");
```

**Output:**

```
Start
End
Microtask
Macrotask
```

✅ Microtasks (Promises) are executed **before** macrotasks (setTimeout).

---

## ⚖️ Microtask vs Macrotask

| Type          | Example                              | Queue           | Priority |
| ------------- | ------------------------------------ | --------------- | -------- |
| **Microtask** | `Promise.then()`, `queueMicrotask()` | Microtask Queue | Higher   |
| **Macrotask** | `setTimeout()`, `setInterval()`      | Callback Queue  | Lower    |

---

# 💬 Interview Questions

### Q1. What is the difference between synchronous and asynchronous JavaScript?

> Synchronous blocks code line-by-line.
> Asynchronous allows other code to run while waiting for tasks (like APIs).

---

### Q2. What is a callback function?

> A function passed into another function, executed after a task completes.

---

### Q3. What is Callback Hell and how to avoid it?

> Nested callbacks → unreadable code.
> Avoid using **Promises** or **async/await**.

---

### Q4. What are the three states of a Promise?

> `pending`, `fulfilled`, `rejected`.

---

### Q5. What is the difference between `.then()` and `await`?

| Feature        | `.then()`     | `await`           |
| -------------- | ------------- | ----------------- |
| Style          | Chained       | Sequential        |
| Error Handling | `.catch()`    | `try...catch`     |
| Syntax         | Promise-based | Looks synchronous |

---

### Q6. How does the Event Loop work?

> It manages the execution of asynchronous tasks.
> Executes main stack first, then **microtasks**, then **macrotasks**.

---

### Q7. Difference between Microtask and Macrotask?

| Microtask         | Macrotask                   |
| ----------------- | --------------------------- |
| Higher priority   | Lower priority              |
| Promise callbacks | `setTimeout`, `setInterval` |

---

### Q8. What happens if both a Promise and setTimeout are scheduled?

> The **Promise (microtask)** executes first.

---

### Q9. How do you handle errors in async/await?

> Using `try...catch` block.

---

### Q10. What is `finally()` in Promises?

> Runs code regardless of success or failure.

```javascript
fetchData()
  .then(handleSuccess)
  .catch(handleError)
  .finally(() => console.log("Done"));
```

---

