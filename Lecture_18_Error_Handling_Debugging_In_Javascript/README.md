# 🧩 Error Handling & Debugging in JavaScript

---

## 📘 Why Error Handling is Important

Errors are inevitable in any program — network failures, invalid user input, syntax issues, etc.  
Proper error handling ensures your app **doesn’t crash** and gives **meaningful feedback** to users or developers.

---

# 🔹 1. try...catch...finally

`try...catch` is used to handle runtime errors gracefully.

### 🧩 Syntax
```javascript
try {
  // Code that might throw an error
} catch (error) {
  // Handle the error
} finally {
  // (Optional) Runs no matter what
}
````

---

### 🧩 Example

```javascript
try {
  let result = 10 / 0;
  console.log(result);
  throw new Error("Something went wrong!");
} catch (err) {
  console.error("Caught Error:", err.message);
} finally {
  console.log("Execution completed.");
}
```

**Output:**

```
Infinity
Caught Error: Something went wrong!
Execution completed.
```

✅ `finally` always executes — even if an error occurs or the function returns early.

---

# 🔹 2. Throwing Custom Errors

You can manually **throw** an error using the `throw` keyword.

### 🧩 Example

```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error("Division by zero is not allowed!");
  }
  return a / b;
}

try {
  console.log(divide(10, 0));
} catch (err) {
  console.error("Error:", err.message);
}
```

**Output:**

```
Error: Division by zero is not allowed!
```

---

### 🧩 Throwing Custom Error Types

You can create **custom error classes** by extending the `Error` class.

```javascript
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = "ValidationError";
  }
}

function validateUser(user) {
  if (!user.name) throw new ValidationError("Name is required!");
}

try {
  validateUser({});
} catch (error) {
  if (error instanceof ValidationError) {
    console.error("Validation Error:", error.message);
  } else {
    console.error("Unknown Error:", error);
  }
}
```

✅ This is common in **large applications or APIs** to identify specific error types.

---

# 🔹 3. Error Object Properties

When an error occurs, the `catch` block receives an `Error` object.

| Property  | Description                                         |
| --------- | --------------------------------------------------- |
| `name`    | Type of error (e.g., `TypeError`, `ReferenceError`) |
| `message` | Description of the error                            |
| `stack`   | Stack trace (useful for debugging)                  |

### 🧩 Example

```javascript
try {
  let x = y + 10; // ReferenceError
} catch (error) {
  console.log("Error Name:", error.name);
  console.log("Message:", error.message);
  console.log("Stack Trace:", error.stack);
}
```

---

# 🔹 4. Using console Methods for Debugging

The `console` object provides multiple tools for debugging and tracking issues.

---

### 🧩 Common Console Methods

| Method                                   | Description                     | Example                                              |
| ---------------------------------------- | ------------------------------- | ---------------------------------------------------- |
| `console.log()`                          | General output                  | `console.log("Debug:", value)`                       |
| `console.error()`                        | Error messages                  | `console.error("Something went wrong")`              |
| `console.warn()`                         | Warnings                        | `console.warn("Deprecated method")`                  |
| `console.info()`                         | Informational logs              | `console.info("Server started")`                     |
| `console.table()`                        | Display array/object as a table | `console.table(users)`                               |
| `console.group()` / `console.groupEnd()` | Group logs together             | `console.group("Debug Group")`                       |
| `console.time()` / `console.timeEnd()`   | Measure time taken              | `console.time("Loop"); ... console.timeEnd("Loop");` |

---

### 🧩 Example

```javascript
console.group("User Info");
console.log("Name:", "Alice");
console.log("Age:", 25);
console.groupEnd();

console.table([{ name: "Alice" }, { name: "Bob" }]);

console.time("Process");
for (let i = 0; i < 1000000; i++) {}
console.timeEnd("Process");
```

---

# 🔹 5. Debugging with Browser DevTools

Modern browsers like **Chrome**, **Edge**, and **Firefox** have powerful developer tools.

---

### 🧭 Common Debugging Features

| Tool                                 | Description                                 |
| ------------------------------------ | ------------------------------------------- |
| **Sources Panel**                    | View, edit, and debug JavaScript            |
| **Breakpoints**                      | Pause execution at a specific line          |
| **Step Over / Step Into / Step Out** | Control code execution flow                 |
| **Watch Expressions**                | Monitor variable values                     |
| **Call Stack View**                  | See function call history                   |
| **Network Tab**                      | Inspect API calls, status codes, and timing |
| **Console Tab**                      | Run JS commands and check logs in real-time |

---

### 🧩 Example: Debugging Code

```javascript
function calculateTotal(price, tax) {
  let total = price + tax;
  debugger; // Pauses execution in DevTools
  return total;
}

calculateTotal(100, 15);
```

🧠 The `debugger;` statement acts as a **manual breakpoint** — the browser will pause execution at that line.

---

# 🔹 6. Handling Errors in Asynchronous Code

### Using `.catch()` in Promises

```javascript
fetch("invalid-url")
  .then(res => res.json())
  .catch(err => console.error("Promise Error:", err.message));
```

---

### Using `try...catch` with async/await

```javascript
async function loadData() {
  try {
    let response = await fetch("https://jsonplaceholder.typicode.com/posts/1");
    let data = await response.json();
    console.log(data);
  } catch (error) {
    console.error("Async Error:", error.message);
  }
}
loadData();
```

---

# 💬 Interview Questions & Answers

### Q1. What is the purpose of try...catch?

> To handle runtime errors and prevent the application from crashing.

---

### Q2. What is the use of finally block?

> It always runs, regardless of whether an error occurred or not — often used for cleanup (e.g., closing connections).

---

### Q3. How do you throw a custom error?

> Using `throw new Error("message")` or by creating a class extending `Error`.

---

### Q4. What is the difference between SyntaxError and ReferenceError?

| Error Type       | When It Occurs                          |
| ---------------- | --------------------------------------- |
| `SyntaxError`    | Invalid code syntax (`missing bracket`) |
| `ReferenceError` | Accessing undefined variables           |

---

### Q5. What are the benefits of using custom error classes?

> Helps identify and handle specific error types in large applications (e.g., `ValidationError`, `DatabaseError`).

---

### Q6. What are console methods used for debugging?

> `console.log`, `console.error`, `console.warn`, `console.table`, `console.time`.

---

### Q7. What does the `debugger` statement do?

> Pauses code execution at that line — useful for inspecting variables in DevTools.

---

### Q8. How to handle errors in async functions?

> Wrap `await` statements in `try...catch`.

---

### Q9. What are common JavaScript error types?

| Error Type       | Example                       |
| ---------------- | ----------------------------- |
| `SyntaxError`    | `JSON.parse("{")`             |
| `ReferenceError` | `x is not defined`            |
| `TypeError`      | `undefined is not a function` |
| `RangeError`     | `new Array(-1)`               |
| `EvalError`      | `eval` misuse                 |

---



