# 🌳 JavaScript DOM (Document Object Model)

---

## 📘 Introduction to the DOM

### 🔹 What is the DOM?

The **Document Object Model (DOM)** is a **programming interface for HTML and XML documents**.  
It represents the structure of a web page as a **tree of nodes** (objects), where each node corresponds to a part of the document (elements, attributes, text, etc.).

The DOM allows JavaScript to:
- Access and modify HTML elements.
- Change styles and attributes dynamically.
- Respond to user interactions (clicks, input, keypress, etc.).
- Create, remove, or rearrange elements in real-time.

---

### 🧠 DOM Tree Visualization

Example HTML:
```html
<html>
  <body>
    <div id="container">
      <h1>Hello World</h1>
      <p>Welcome to JavaScript DOM!</p>
    </div>
  </body>
</html>
````

DOM Structure:

```
Document
 └── html
      └── body
           └── div#container
                ├── h1
                └── p
```

Every tag, attribute, and text node can be accessed and manipulated with JavaScript.

---

# 🔹 1. Accessing DOM Elements

JavaScript provides multiple methods to select elements in the DOM.

---

### 🧩 getElementById()

Selects a single element by its unique ID.

```html
<h1 id="title">Hello</h1>
<script>
  const heading = document.getElementById("title");
  console.log(heading.textContent); // Hello
</script>
```

---

### 🧩 getElementsByClassName()

Returns a **collection (HTMLCollection)** of elements by class name.

```html
<p class="text">One</p>
<p class="text">Two</p>
<script>
  const paras = document.getElementsByClassName("text");
  console.log(paras[0].textContent); // One
</script>
```

---

### 🧩 getElementsByTagName()

Selects elements by their tag name.

```javascript
const divs = document.getElementsByTagName("div");
console.log(divs.length);
```

---

### 🧩 querySelector() and querySelectorAll()

Modern and powerful — uses **CSS selectors**.

```javascript
document.querySelector("#title");        // ID
document.querySelector(".text");         // Class
document.querySelector("div p");         // Nested element
document.querySelectorAll(".item");      // All matching elements (NodeList)
```

✅ `querySelector()` returns the **first match**.
✅ `querySelectorAll()` returns **all matches** as a NodeList.

---

# 🔹 2. Modifying Content and Attributes

---

### 🧩 Changing Text or HTML Content

| Property      | Description                 |
| ------------- | --------------------------- |
| `textContent` | Updates text (ignores HTML) |
| `innerHTML`   | Updates text + HTML         |
| `innerText`   | Updates visible text only   |

```html
<p id="info">Old Text</p>
<script>
  const para = document.getElementById("info");
  para.textContent = "New Text";           // Change text only
  para.innerHTML = "<b>Bold Text</b>";     // Insert HTML
</script>
```

---

### 🧩 Changing Attributes

| Method                      | Description                |
| --------------------------- | -------------------------- |
| `setAttribute(attr, value)` | Set or change an attribute |
| `getAttribute(attr)`        | Get an attribute value     |
| `removeAttribute(attr)`     | Remove an attribute        |

```javascript
const img = document.querySelector("img");
img.setAttribute("src", "photo.jpg");
img.setAttribute("alt", "Profile Picture");
console.log(img.getAttribute("alt"));
img.removeAttribute("alt");
```

---

### 🧩 Changing Styles Dynamically

```javascript
const heading = document.getElementById("title");
heading.style.color = "blue";
heading.style.backgroundColor = "lightgray";
```

✅ You can also toggle CSS classes:

```javascript
heading.classList.add("active");
heading.classList.remove("inactive");
heading.classList.toggle("highlight");
```

---

# 🔹 3. Event Handling

Events are actions that occur in the browser — clicks, keypresses, form submissions, etc.
JavaScript can **listen** to these events and **respond** dynamically.

---

### 🧩 Inline Event Handling (Old)

```html
<button onclick="showMessage()">Click Me</button>
<script>
  function showMessage() {
    alert("Button clicked!");
  }
</script>
```

⚠️ Not recommended — mixes HTML and JS.

---

### 🧩 addEventListener() — Modern Way

```javascript
const btn = document.querySelector("button");
btn.addEventListener("click", () => {
  alert("Button clicked!");
});
```

✅ You can attach multiple listeners to the same element.
✅ Use `removeEventListener()` to detach.

---

### 🧩 Event Object

```javascript
btn.addEventListener("click", (event) => {
  console.log("Clicked element:", event.target);
});
```

---

### 🧩 Common Event Types

| Event               | Description               |
| ------------------- | ------------------------- |
| `click`             | Mouse click               |
| `mouseover`         | Mouse hovers over element |
| `mouseout`          | Mouse leaves element      |
| `keydown` / `keyup` | Keyboard press            |
| `submit`            | Form submission           |
| `input` / `change`  | Input value changes       |

---

### 🧩 Event Bubbling & Capturing

Events flow in two phases:

1. **Capturing phase:** From document → target element.
2. **Bubbling phase:** From target element → document.

```javascript
document.getElementById("parent").addEventListener("click", () => {
  console.log("Parent clicked");
});

document.getElementById("child").addEventListener("click", (e) => {
  console.log("Child clicked");
  e.stopPropagation(); // Prevent bubbling
});
```

**Default:** Bubbling (child → parent)

---

### 🧩 Event Delegation (Efficient Handling)

Attach an event listener to a parent instead of multiple children.

```javascript
document.querySelector("#list").addEventListener("click", (e) => {
  if (e.target.tagName === "LI") {
    console.log("Item clicked:", e.target.textContent);
  }
});
```

✅ Improves performance, especially for dynamic content.

---

# 🔹 4. DOM Traversal (Navigating Elements)

You can move between elements in the DOM tree using **parent**, **child**, and **sibling** properties.

---

### 🧩 Example Structure

```html
<div id="parent">
  <p id="child1">Paragraph 1</p>
  <p id="child2">Paragraph 2</p>
</div>
```

### 🧩 Traversal Methods

```javascript
const parent = document.getElementById("parent");

console.log(parent.children);            // HTMLCollection of children
console.log(parent.firstElementChild);   // <p id="child1">
console.log(parent.lastElementChild);    // <p id="child2">

const child = document.getElementById("child1");
console.log(child.parentElement);        // <div id="parent">
console.log(child.nextElementSibling);   // <p id="child2">
console.log(child.previousElementSibling); // null
```

✅ You can loop through `children` or `childNodes` for iteration.

---

### 🧠 Visual Diagram

```
parentElement
 ├── firstElementChild (child1)
 └── lastElementChild (child2)
       ↑
   nextElementSibling ←→ previousElementSibling
```

---

# 🔹 5. Creating & Removing Elements Dynamically

---

### 🧩 Create and Append Element

```javascript
const newDiv = document.createElement("div");
newDiv.textContent = "I am a new DIV!";
document.body.appendChild(newDiv);
```

---

### 🧩 Insert Before or After

```javascript
const parent = document.querySelector("#container");
const newPara = document.createElement("p");
newPara.textContent = "Inserted paragraph.";

const reference = document.querySelector("h1");
parent.insertBefore(newPara, reference); // insert before h1
```

---

### 🧩 Remove Elements

```javascript
const element = document.querySelector("#remove-me");
element.remove(); // Modern way
```

Or using parent node:

```javascript
element.parentElement.removeChild(element);
```

---

### 🧩 Clone Elements

```javascript
const original = document.querySelector("#box");
const clone = original.cloneNode(true); // true → deep clone (includes children)
document.body.appendChild(clone);
```

---

# 💬 Interview Questions & Answers

### Q1. What is the DOM?

> The DOM is a programming interface that represents HTML as a tree of objects, enabling JavaScript to dynamically access and manipulate web content.

---

### Q2. Difference between `innerText`, `textContent`, and `innerHTML`?

| Property      | Includes Hidden Text? | Parses HTML? | Use Case                    |
| ------------- | --------------------- | ------------ | --------------------------- |
| `textContent` | Yes                   | No           | For all text                |
| `innerText`   | No                    | No           | For visible text            |
| `innerHTML`   | Yes                   | Yes          | To insert or read HTML tags |

---

### Q3. What is Event Delegation?

> Attaching a single event listener to a parent element to handle events on its child elements — improves performance for dynamic lists.

---

### Q4. What is the difference between `appendChild()` and `append()`?

| Method          | Description                       |
| --------------- | --------------------------------- |
| `appendChild()` | Adds only one node                |
| `append()`      | Can add multiple nodes or strings |

---

### Q5. How to prevent event bubbling?

> Use `event.stopPropagation()` inside the handler.

---

### Q6. What is the difference between `childNodes` and `children`?

| Property     | Includes Text Nodes? | Type           |
| ------------ | -------------------- | -------------- |
| `childNodes` | Yes                  | NodeList       |
| `children`   | No                   | HTMLCollection |

---

### Q7. How to dynamically create and insert elements in the DOM?

> Use `document.createElement()`, set properties, then append using `appendChild()` or `append()`.

---


