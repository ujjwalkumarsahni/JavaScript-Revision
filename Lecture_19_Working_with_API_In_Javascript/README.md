# 🌐 Working with APIs in JavaScript

---

## 📘 What is an API?

**API (Application Programming Interface)** allows different software systems to communicate with each other.

In JavaScript (especially in web apps), we commonly use **Web APIs** (like `fetch`) to:
- Get or send data to a server.
- Perform CRUD (Create, Read, Update, Delete) operations.
- Build dynamic, data-driven applications.

---

# 🔹 1. Fetch API

The **Fetch API** provides a simple, modern way to make network requests.

It returns a **Promise**, which resolves to a `Response` object.

---

### 🧩 Basic Example

```javascript
fetch("https://jsonplaceholder.typicode.com/posts/1")
  .then(response => response.json())  // Parse JSON
  .then(data => console.log(data))
  .catch(error => console.error("Error:", error));
````

**Output:**

```json
{
  "userId": 1,
  "id": 1,
  "title": "Sample Title",
  "body": "Post content..."
}
```

✅ `fetch()` → returns a Promise
✅ `.json()` → parses the response body as JSON

---

### 🧩 Using async / await (Cleaner Syntax)

```javascript
async function getPost() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");
    const data = await response.json();
    console.log(data);
  } catch (err) {
    console.error("Fetch Error:", err);
  }
}
getPost();
```

---

# 🔹 2. Sending Data with Fetch (POST, PUT, DELETE)

### 🧩 POST (Create)

```javascript
fetch("https://jsonplaceholder.typicode.com/posts", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    title: "New Post",
    body: "Post content here",
    userId: 1
  })
})
  .then(res => res.json())
  .then(data => console.log("Created:", data))
  .catch(err => console.error(err));
```

---

### 🧩 PUT (Update)

```javascript
fetch("https://jsonplaceholder.typicode.com/posts/1", {
  method: "PUT",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    title: "Updated Title",
    body: "Updated content"
  })
})
  .then(res => res.json())
  .then(data => console.log("Updated:", data));
```

---

### 🧩 DELETE

```javascript
fetch("https://jsonplaceholder.typicode.com/posts/1", {
  method: "DELETE"
})
  .then(() => console.log("Deleted successfully"))
  .catch(err => console.error(err));
```

---

# 🔹 3. XMLHttpRequest (Old Method)

Before `fetch()`, developers used `XMLHttpRequest` (XHR) to make API calls.
It still works, but is more verbose and callback-based.

---

### 🧩 Example with XHR

```javascript
const xhr = new XMLHttpRequest();
xhr.open("GET", "https://jsonplaceholder.typicode.com/posts/1");
xhr.onload = function () {
  if (xhr.status === 200) {
    console.log(JSON.parse(xhr.responseText));
  } else {
    console.error("Error:", xhr.status);
  }
};
xhr.onerror = function () {
  console.error("Network Error");
};
xhr.send();
```

✅ Works in all browsers (including older ones)
⚠️ Harder to read and maintain compared to `fetch`.

---

# 🔹 4. JSON — Parsing & Stringifying

Most APIs send data in **JSON (JavaScript Object Notation)** format.

---

### 🧩 Parsing JSON → JS Object

```javascript
const jsonString = '{"name": "Alice", "age": 25}';
const obj = JSON.parse(jsonString);
console.log(obj.name); // Alice
```

---

### 🧩 Stringifying JS Object → JSON

```javascript
const user = { name: "Alice", age: 25 };
const json = JSON.stringify(user);
console.log(json); // {"name":"Alice","age":25}
```

✅ Always use `JSON.stringify()` when sending data in a request body.
✅ Use `JSON.parse()` when reading JSON from an API.

---

# 🔹 5. RESTful APIs & CRUD Operations

**REST (Representational State Transfer)** is a standard architecture for designing APIs.

APIs expose **endpoints (URLs)** that follow CRUD operations:

| HTTP Method | Operation      | Description           | Example Endpoint |
| ----------- | -------------- | --------------------- | ---------------- |
| **GET**     | Read           | Get data              | `/api/users`     |
| **POST**    | Create         | Add new data          | `/api/users`     |
| **PUT**     | Update         | Replace existing data | `/api/users/1`   |
| **PATCH**   | Partial Update | Update part of data   | `/api/users/1`   |
| **DELETE**  | Delete         | Remove data           | `/api/users/1`   |

---

### 🧩 Example: Full CRUD Implementation (Fetch API)

```javascript
const baseURL = "https://jsonplaceholder.typicode.com/posts";

// CREATE
async function createPost(post) {
  const res = await fetch(baseURL, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(post)
  });
  return res.json();
}

// READ
async function getPost(id) {
  const res = await fetch(`${baseURL}/${id}`);
  return res.json();
}

// UPDATE
async function updatePost(id, updatedData) {
  const res = await fetch(`${baseURL}/${id}`, {
    method: "PUT",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(updatedData)
  });
  return res.json();
}

// DELETE
async function deletePost(id) {
  await fetch(`${baseURL}/${id}`, { method: "DELETE" });
  console.log(`Post ${id} deleted`);
}

// Usage:
(async () => {
  const newPost = await createPost({ title: "API Post", body: "Testing...", userId: 1 });
  console.log("Created:", newPost);

  const post = await getPost(1);
  console.log("Fetched:", post);

  const updated = await updatePost(1, { title: "Updated Post", body: "Updated content" });
  console.log("Updated:", updated);

  await deletePost(1);
})();
```

---

# 🔹 6. Handling Errors and Response Status

Always check for network errors and invalid status codes (e.g., 404, 500).

---

### 🧩 Example

```javascript
async function safeFetch(url) {
  try {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`HTTP Error: ${res.status}`);
    const data = await res.json();
    console.log("Data:", data);
  } catch (err) {
    console.error("Error fetching data:", err.message);
  }
}
safeFetch("https://jsonplaceholder.typicode.com/invalid");
```

---

# 💬 Interview Questions & Answers

### Q1. What is the difference between Fetch API and XMLHttpRequest?

| Feature         | Fetch API        | XMLHttpRequest |
| --------------- | ---------------- | -------------- |
| Syntax          | Promise-based    | Callback-based |
| Simplicity      | Easier & cleaner | Verbose        |
| Streaming       | Supported        | Limited        |
| Browser Support | Modern browsers  | All browsers   |

---

### Q2. What are the advantages of Fetch API?

> Simpler syntax, uses Promises, supports async/await, easier to chain and handle errors.

---

### Q3. What does `response.json()` do?

> Converts a response body into a JavaScript object using JSON parsing.

---

### Q4. What are common HTTP methods used in REST APIs?

> GET, POST, PUT, PATCH, DELETE — used for CRUD operations.

---

### Q5. How to handle failed API responses?

> Use `response.ok` or check `response.status` to detect failure and throw custom errors.

---

### Q6. What is the purpose of `JSON.stringify()` and `JSON.parse()`?

| Method             | Description                     |
| ------------------ | ------------------------------- |
| `JSON.stringify()` | Convert JS object → JSON string |
| `JSON.parse()`     | Convert JSON string → JS object |

---

### Q7. What’s the difference between PUT and PATCH?

| Method  | Behavior                     |
| ------- | ---------------------------- |
| `PUT`   | Replaces the entire resource |
| `PATCH` | Updates only specific fields |

---

### Q8. How do you send headers in a Fetch request?

```javascript
fetch(url, {
  headers: {
    "Content-Type": "application/json",
    "Authorization": "Bearer token"
  }
});
```

---

### Q9. How to handle multiple requests simultaneously?

```javascript
Promise.all([
  fetch("/api/users").then(res => res.json()),
  fetch("/api/posts").then(res => res.json())
]).then(([users, posts]) => console.log(users, posts));
```

---

### Q10. What are RESTful APIs?

> RESTful APIs follow REST principles — stateless, resource-based, and use HTTP methods for CRUD operations.

---

# ✅ Summary

| Concept              | Description                 | Example                      |
| -------------------- | --------------------------- | ---------------------------- |
| **Fetch API**        | Modern HTTP request method  | `fetch(url).then()`          |
| **XMLHttpRequest**   | Legacy API for requests     | `xhr.open('GET', url)`       |
| **JSON.parse()**     | JSON → Object               | `JSON.parse(str)`            |
| **JSON.stringify()** | Object → JSON               | `JSON.stringify(obj)`        |
| **RESTful APIs**     | CRUD via HTTP methods       | GET, POST, PUT, DELETE       |
| **Error Handling**   | Use `try...catch`, `res.ok` | `if (!res.ok) throw Error()` |

---