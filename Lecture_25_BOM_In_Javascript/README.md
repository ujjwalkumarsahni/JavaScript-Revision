# 🌐 Browser Object Model (BOM)

The **Browser Object Model (BOM)** allows JavaScript to **interact with the browser** (outside the webpage content).
It gives access to browser features such as **window management, navigation, history, screen, location**, and **timing events**.

BOM is **not part of the ECMAScript specification**, but it is implemented by all modern browsers.

---

## 🔹 What is BOM?

* BOM is the hierarchy of **browser-specific objects** that allow interaction with the browser environment.
* The **`window` object** is the **global root** of the BOM.
* It provides methods, properties, and objects to **control the browser window** and **interact with the environment**.

### Example

```js
console.log(window.innerWidth);  // Width of browser viewport
alert("Hello from BOM!");        // Shows browser alert box
```

---

## 🧱 BOM Hierarchy

```
Window
 ├── Document (DOM)
 ├── Location
 ├── History
 ├── Navigator
 ├── Screen
 └── localStorage / sessionStorage
```

Each of these objects provides specific browser-related functionalities.

---

## 🔸 1. Window Object

The **`window`** object represents the **browser window or tab** that displays the web page.

### Common Properties

| Property             | Description                            |
| -------------------- | -------------------------------------- |
| `window.innerHeight` | Height of the viewport (content area)  |
| `window.innerWidth`  | Width of the viewport                  |
| `window.location`    | Reference to the location (URL) object |
| `window.history`     | Reference to the browser history       |
| `window.navigator`   | Information about the browser          |
| `window.screen`      | Information about the user’s screen    |
| `window.document`    | The DOM object for the loaded page     |

### Common Methods

| Method                   | Description                           |
| ------------------------ | ------------------------------------- |
| `alert(msg)`             | Displays an alert dialog              |
| `confirm(msg)`           | Displays a confirm dialog (OK/Cancel) |
| `prompt(msg, default)`   | Displays an input dialog              |
| `setTimeout(fn, ms)`     | Runs a function once after delay      |
| `setInterval(fn, ms)`    | Runs a function repeatedly            |
| `clearTimeout(id)`       | Cancels a timeout                     |
| `clearInterval(id)`      | Cancels an interval                   |
| `open(url, name, specs)` | Opens a new browser window            |
| `close()`                | Closes the current window             |

### Example

```js
window.alert("Welcome!");
let name = window.prompt("Enter your name:");
window.confirm(`Are you sure, ${name}?`);
```

---

## 🔸 2. Location Object

Represents the **current URL** of the browser window and allows navigation.

### Common Properties

| Property            | Description                  |
| ------------------- | ---------------------------- |
| `location.href`     | Full URL                     |
| `location.protocol` | Protocol (http:, https:)     |
| `location.hostname` | Domain name                  |
| `location.pathname` | Path after the domain        |
| `location.port`     | Port number                  |
| `location.hash`     | Fragment identifier (#value) |
| `location.search`   | Query string (?key=value)    |

### Common Methods

| Method                  | Description                                         |
| ----------------------- | --------------------------------------------------- |
| `location.assign(url)`  | Loads a new document                                |
| `location.reload()`     | Reloads the current page                            |
| `location.replace(url)` | Replaces the current document without history entry |

### Example

```js
console.log(location.href);
if (confirm("Reload page?")) location.reload();
```

---

## 🔸 3. History Object

Allows navigation through the browser’s **session history**.

### Common Properties & Methods

| Method              | Description                               |
| ------------------- | ----------------------------------------- |
| `history.length`    | Number of entries in history stack        |
| `history.back()`    | Moves to the previous page                |
| `history.forward()` | Moves to the next page                    |
| `history.go(n)`     | Moves n steps forward/backward in history |

### Example

```js
history.back();   // Go to previous page
history.forward(); // Go to next page
history.go(-2);   // Go two pages back
```

---

## 🔸 4. Navigator Object

Provides information about the **browser, device, and user environment**.

### Common Properties

| Property                  | Description                           |
| ------------------------- | ------------------------------------- |
| `navigator.userAgent`     | Browser and OS details                |
| `navigator.language`      | User’s preferred language             |
| `navigator.platform`      | Operating system                      |
| `navigator.onLine`        | Returns `true` if online              |
| `navigator.cookieEnabled` | Returns `true` if cookies are enabled |

### Example

```js
console.log(navigator.userAgent);
if (!navigator.onLine) alert("You are offline!");
```

---

## 🔸 5. Screen Object

Provides information about the **user’s screen and display resolution**.

### Common Properties

| Property             | Description                            |
| -------------------- | -------------------------------------- |
| `screen.width`       | Total screen width                     |
| `screen.height`      | Total screen height                    |
| `screen.availWidth`  | Available width excluding OS taskbars  |
| `screen.availHeight` | Available height excluding OS taskbars |
| `screen.colorDepth`  | Color depth (bits per pixel)           |

### Example

```js
console.log(`Screen: ${screen.width}x${screen.height}`);
```

---

## 🔸 6. Storage Objects

### **Local Storage**

* Stores data **persistently** in the browser.
* Data is saved even after the browser is closed.

```js
localStorage.setItem('theme', 'dark');
console.log(localStorage.getItem('theme'));
localStorage.removeItem('theme');
```

### **Session Storage**

* Stores data for the **current session** only.
* Cleared when the tab or window is closed.

```js
sessionStorage.setItem('token', '12345');
console.log(sessionStorage.getItem('token'));
```

---

## 🔸 7. Timing Methods

### **setTimeout()**

Executes a function after a specified time.

```js
setTimeout(() => console.log('Executed after 2 seconds'), 2000);
```

### **setInterval()**

Executes a function repeatedly at intervals.

```js
const id = setInterval(() => console.log('Running...'), 1000);
setTimeout(() => clearInterval(id), 5000); // Stops after 5 seconds
```

---

## 🔸 8. Dialog Boxes

| Method      | Description                                 |
| ----------- | ------------------------------------------- |
| `alert()`   | Display a simple message                    |
| `confirm()` | Ask for confirmation (returns boolean)      |
| `prompt()`  | Ask for user input (returns string or null) |

```js
alert("Hello!");
if (confirm("Continue?")) {
  const name = prompt("Enter your name:");
  console.log(`Welcome, ${name}`);
}
```

---

## 🔸 9. Window Control

| Method                    | Description              |
| ------------------------- | ------------------------ |
| `open(url, name, specs)`  | Open a new window        |
| `close()`                 | Close the current window |
| `moveTo(x, y)`            | Move window position     |
| `resizeTo(width, height)` | Resize window            |

> ⚠️ Note: Many modern browsers restrict these features for security reasons.

