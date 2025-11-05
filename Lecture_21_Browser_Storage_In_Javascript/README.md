# 🗄️ Browser Storage in JavaScript (localStorage, sessionStorage, Cookies)

---

## 📘 Introduction

Modern web applications often need to **store data in the browser** — for example:
- User preferences (theme, language)
- Login sessions
- Cart items
- Temporary form data

JavaScript provides **three main mechanisms** for client-side storage:

| Storage Type | Lifespan | Size Limit | Accessible From | Stored On |
|---------------|-----------|-------------|------------------|------------|
| **localStorage** | Permanent (until manually cleared) | ~5MB | Same origin | Browser |
| **sessionStorage** | Until tab/window closed | ~5MB | Same tab only | Browser |
| **Cookies** | Configurable (can expire) | ~4KB | Every request (sent to server) | Browser & Server |

---

# 🔹 1. localStorage

### 🧩 What is localStorage?

`localStorage` is a **key-value storage** mechanism that stores data **persistently** in the browser.  
Even after you close and reopen the browser, the data remains — until explicitly removed.

---

### 🧩 Syntax & Methods

| Method | Description |
|---------|--------------|
| `localStorage.setItem(key, value)` | Store a key-value pair |
| `localStorage.getItem(key)` | Retrieve a value |
| `localStorage.removeItem(key)` | Remove a specific item |
| `localStorage.clear()` | Remove all items |
| `localStorage.key(index)` | Get the key at a specific index |

---

### 🧩 Example: Basic Usage

```javascript
// Store data
localStorage.setItem("username", "JohnDoe");

// Retrieve data
const user = localStorage.getItem("username");
console.log(user); // "JohnDoe"

// Remove specific item
localStorage.removeItem("username");

// Clear all data
localStorage.clear();
````

---

### 🧩 Storing Objects (using JSON)

`localStorage` can only store strings —
so you must convert objects using `JSON.stringify()` and parse them using `JSON.parse()`.

```javascript
const user = { name: "Alice", age: 25 };

// Store
localStorage.setItem("user", JSON.stringify(user));

// Retrieve
const data = JSON.parse(localStorage.getItem("user"));
console.log(data.name); // "Alice"
```

---

# 🔹 2. sessionStorage

### 🧩 What is sessionStorage?

`sessionStorage` works like `localStorage`, but data lasts **only for the current browser tab/session**.
Once you close the tab or window, the data is deleted automatically.

---

### 🧩 Example

```javascript
sessionStorage.setItem("sessionId", "12345");

console.log(sessionStorage.getItem("sessionId")); // "12345"

// After closing the tab → sessionId is gone
```

---

### 🧠 When to Use sessionStorage

* Temporary form data
* Non-critical user preferences
* Data that should reset when the tab closes

---

# 🔹 3. Cookies 🍪

### 🧩 What are Cookies?

Cookies are **small pieces of data** (max 4KB) stored on the user's computer.
They are primarily used for **authentication, tracking, and sessions**.

Unlike `localStorage` and `sessionStorage`, cookies are sent to the **server** with every HTTP request.

---

### 🧩 Basic Example

```javascript
// Create a cookie
document.cookie = "username=John; expires=Tue, 10 Nov 2025 12:00:00 UTC; path=/";

// Read cookies
console.log(document.cookie); // "username=John"

// Update cookie
document.cookie = "username=Jane; path=/";

// Delete cookie (set past date)
document.cookie = "username=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/";
```

---

### 🧩 Cookie Attributes

| Attribute  | Description                                  |
| ---------- | -------------------------------------------- |
| `expires`  | Set expiration date                          |
| `max-age`  | Set expiration in seconds                    |
| `path`     | Define accessible URL path                   |
| `domain`   | Specify domain                               |
| `secure`   | Send only over HTTPS                         |
| `HttpOnly` | Prevent JavaScript access (server-side only) |

---

### 🧩 Example with Expiration

```javascript
// Cookie that expires after 7 days
const days = 7;
const expires = new Date(Date.now() + days * 24 * 60 * 60 * 1000).toUTCString();
document.cookie = `theme=dark; expires=${expires}; path=/`;
```

---

# 🔹 4. Comparing localStorage, sessionStorage, and Cookies

| Feature                  | localStorage           | sessionStorage        | Cookies                  |
| ------------------------ | ---------------------- | --------------------- | ------------------------ |
| **Lifetime**             | Until manually cleared | Until tab is closed   | Configurable             |
| **Capacity**             | ~5MB                   | ~5MB                  | ~4KB                     |
| **Accessible by Server** | ❌ No                   | ❌ No                  | ✅ Yes                    |
| **Persistence**          | Long-term              | Short-term            | Depends on expiry        |
| **Use Case**             | Save settings, themes  | Temp data, session ID | Authentication, tracking |
| **API Access**           | JS API                 | JS API                | JS & HTTP headers        |

---

# 🔹 5. Practical Use Cases

### 🧩 Theme Preference (Dark/Light Mode)

```javascript
// Save user preference
function saveTheme(theme) {
  localStorage.setItem("theme", theme);
}

// Load theme on page load
const savedTheme = localStorage.getItem("theme") || "light";
document.body.className = savedTheme;
```

---

### 🧩 Session Example (Cart Data)

```javascript
sessionStorage.setItem("cartItems", JSON.stringify(["Apple", "Banana"]));

const cart = JSON.parse(sessionStorage.getItem("cartItems"));
console.log(cart); // ["Apple", "Banana"]
```

---

### 🧩 Cookie Example (Remember Me)

```javascript
function setCookie(name, value, days) {
  const expires = new Date(Date.now() + days * 864e5).toUTCString();
  document.cookie = `${name}=${value}; expires=${expires}; path=/`;
}

setCookie("rememberUser", "true", 7);
```

---

# 🔹 6. Security Considerations

| Concern                        | Description                                  | Prevention                                            |
| ------------------------------ | -------------------------------------------- | ----------------------------------------------------- |
| **XSS (Cross-Site Scripting)** | Attackers inject JS to steal stored data     | Use `HttpOnly` cookies, sanitize inputs               |
| **Data Exposure**              | localStorage/sessionStorage accessible to JS | Avoid storing sensitive info like passwords or tokens |
| **Data Synchronization**       | Different browsers/devices                   | Use server-side storage for critical data             |

---

# 💬 Interview Questions & Answers

### Q1. Difference between localStorage and sessionStorage?

> `localStorage` persists data permanently, while `sessionStorage` clears data when the tab/window is closed.

---

### Q2. Can you store objects in localStorage?

> No, only strings can be stored directly.
> Convert using `JSON.stringify()` and retrieve using `JSON.parse()`.

---

### Q3. How do cookies differ from localStorage?

> Cookies are sent with every HTTP request (used for authentication), while localStorage is client-side only and not automatically shared with the server.

---

### Q4. How to delete a cookie?

> Set its expiration date to a past time:

```javascript
document.cookie = "username=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/";
```

---

### Q5. Is localStorage synchronous or asynchronous?

> It is **synchronous**, meaning it can block execution for large data operations.

---

### Q6. How much data can be stored in localStorage?

> Around **5–10 MB** per origin, depending on browser limits.

---

### Q7. Should you store JWT tokens in localStorage?

> ❌ Not recommended for sensitive tokens — they can be stolen via XSS attacks.
> ✅ Use **HttpOnly cookies** for secure authentication.

---

### Q8. How to check all keys stored in localStorage?

```javascript
for (let i = 0; i < localStorage.length; i++) {
  console.log(localStorage.key(i));
}
```

---

### Q9. What happens to sessionStorage when you open a new tab?

> Each new tab gets a **new sessionStorage** — it’s not shared between tabs.

---

### Q10. When should you prefer cookies over localStorage?

> When data must be **sent to the server automatically** (e.g., login tokens or session identifiers).

---

# ✅ Quick Summary

| Feature              | localStorage          | sessionStorage | Cookies        |
| -------------------- | --------------------- | -------------- | -------------- |
| Lifetime             | Persistent            | Tab session    | Configurable   |
| Storage Limit        | ~5MB                  | ~5MB           | ~4KB           |
| Data Type            | String                | String         | String         |
| Accessible by Server | ❌ No                  | ❌ No           | ✅ Yes          |
| Use Case             | Settings, preferences | Temporary data | Authentication |
| API                  | JS API                | JS API         | JS / HTTP      |

---

