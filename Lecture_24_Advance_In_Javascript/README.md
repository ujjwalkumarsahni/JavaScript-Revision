
# 🧠 Advanced JavaScript

## 🔹 Closures & Lexical Scope

### **Lexical Scope**

* The scope of a variable is defined by its position in the source code (at compile time).
* Inner functions have access to variables defined in their outer (lexical) environment.

```js
function outer() {
  let count = 0;
  function inner() {
    console.log(count);
  }
  inner();
}
outer(); // 0
```

### **Closures**

* A closure is created when a function "remembers" its lexical scope, even when executed outside that scope.
* Useful for **data privacy**, **stateful functions**, and **function factories**.

```js
function makeCounter() {
  let count = 0;
  return function() {
    return ++count;
  };
}
const counter = makeCounter();
counter(); // 1
counter(); // 2
```

---

## 🔹 `this` Keyword Deep Dive

* `this` refers to the **object** that is executing the current function.
* Its value depends on **how** (not where) a function is called.

| Invocation Type      | `this` Value                                        |
| -------------------- | --------------------------------------------------- |
| Global Scope         | `window` (in browser), `undefined` (in strict mode) |
| Object Method        | The object itself                                   |
| Constructor Function | The newly created instance                          |
| Arrow Function       | Lexically inherits `this` from its parent scope     |
| Event Listener       | The element that received the event                 |

---

## 🔹 Event Bubbling & Capturing

* **Bubbling:** Event flows from the target element **up** to the root (`child → parent → document`).
* **Capturing:** Event flows **down** from the root to the target (`document → parent → child`).

```js
element.addEventListener('click', handler, true); // Capturing phase
element.addEventListener('click', handler, false); // Bubbling phase
```

* You can stop propagation using:

```js
event.stopPropagation();
event.stopImmediatePropagation();
```

---

## 🔹 Debouncing & Throttling

### **Debounce**

* Ensures a function runs **only after** a certain time has passed **without further calls**.
* Common use: search input, resize events.

```js
function debounce(fn, delay) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}
```

### **Throttle**

* Ensures a function runs **at most once** in a given time interval.
* Common use: scroll, mousemove events.

```js
function throttle(fn, limit) {
  let inThrottle;
  return function(...args) {
    if (!inThrottle) {
      fn.apply(this, args);
      inThrottle = true;
      setTimeout(() => inThrottle = false, limit);
    }
  };
}
```

---

## 🔹 Memoization

* Caching the result of expensive function calls and returning the cached result when the same inputs occur again.

```js
function memoize(fn) {
  const cache = {};
  return function(...args) {
    const key = JSON.stringify(args);
    if (!cache[key]) cache[key] = fn(...args);
    return cache[key];
  };
}
```

---

## 🔹 Module Pattern & Revealing Module Pattern

### **Module Pattern**

Encapsulates private variables and exposes only what’s necessary.

```js
const CounterModule = (function() {
  let count = 0;
  return {
    increment() { count++; },
    getCount() { return count; }
  };
})();
```

### **Revealing Module Pattern**

Cleaner syntax — define all functions privately and expose only the ones you want.

```js
const Counter = (function() {
  let count = 0;
  function inc() { count++; }
  function get() { return count; }

  return { inc, get }; // Revealed interface
})();
```

---

## 🔹 Factory Functions

* Functions that **return new objects** without using `class` or `new`.

```js
function createUser(name) {
  return {
    name,
    greet() {
      console.log(`Hello, ${this.name}`);
    }
  };
}
```

---

## 🔹 IIFE (Immediately Invoked Function Expression)

* Executes immediately after it’s defined.
* Useful for **scope isolation** and **avoiding global pollution**.

```js
(function() {
  console.log("IIFE executed!");
})();
```

---

# ⚙️ JavaScript Engine & Internals

## 🔹 Call Stack

* Stack-based data structure used to manage **function execution**.
* Each function call creates a new **stack frame**.
* The call stack is **LIFO** (Last In, First Out).

---

## 🔹 Memory Management (Heap & Stack)

* **Stack:** Stores primitive values and function calls.
* **Heap:** Stores objects and reference types.
* JavaScript uses **automatic garbage collection** to reclaim unused memory.

---

## 🔹 Execution Context

1. **Creation Phase:**

   * `this` binding
   * Lexical environment creation
   * Hoisting variables and functions
2. **Execution Phase:**

   * Code is executed line by line.

---

## 🔹 Hoisting (in depth)

* Variables and function declarations are moved ("hoisted") to the top of their scope during the creation phase.

```js
console.log(a); // undefined
var a = 10;
```

* `let` and `const` are **hoisted but uninitialized** (Temporal Dead Zone).

---

## 🔹 Scope Chain

* When accessing a variable, JS looks up the **scope chain**:

  * Local → Outer → Global
* Created via lexical scoping during the creation of execution contexts.

---

## 🔹 Garbage Collection

* JS uses **mark-and-sweep algorithm**:

  * Marks objects reachable from roots (like global objects or local variables).
  * Sweeps away unreferenced ones from memory.

---

## 🔹 Event Loop & Concurrency Model

* JavaScript is **single-threaded** but **asynchronous** via the event loop.
* **Call Stack:** Runs synchronous code.
* **Callback Queue / Microtask Queue:** Holds async callbacks (promises, timeouts).
* **Event Loop:** Moves tasks from queues to the stack when it’s empty.

```js
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
console.log('D');

// Output: A D C B
```

