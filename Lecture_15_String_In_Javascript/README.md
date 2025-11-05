# 🧵 Deep Study: Strings in JavaScript

Strings in JavaScript are one of the most commonly used **primitive data types**.  
They are used to represent and manipulate sequences of characters.

---

## 📘 1. What is a String?

A **string** is a sequence of characters enclosed in quotes.

### ✅ Example
```js
let str1 = "Hello";
let str2 = 'World';
let str3 = `Hello World`; // Template literal
````

### ✅ String Type

```js
typeof str1; // "string"
```

---

## 📗 2. Creating Strings

JavaScript provides **3 ways** to create strings:

### 🔹 Using String Literals

```js
const name = "Alice";
```

### 🔹 Using the String Constructor

```js
const nameObj = new String("Alice");
console.log(typeof nameObj); // "object"
```

⚠️ Avoid using `new String()` — it creates a String **object**, not a primitive.

---

## 🧩 3. String Immutability

Strings in JavaScript are **immutable**, meaning they **cannot be changed** once created.

```js
let name = "John";
name[0] = "M"; // ❌ No effect
console.log(name); // "John"
```

To “change” a string, you must **create a new one**:

```js
name = "M" + name.slice(1);
console.log(name); // "Mohn"
```

---

## 🧠 4. Common String Properties

| Property  | Description                      | Example               |
| --------- | -------------------------------- | --------------------- |
| `.length` | Returns the number of characters | `"hello".length // 5` |

---

## 🛠️ 5. Common String Methods

### 🔹 `toUpperCase()` / `toLowerCase()`

```js
"hello".toUpperCase(); // "HELLO"
"WORLD".toLowerCase(); // "world"
```

---

### 🔹 `charAt()` and `charCodeAt()`

```js
const str = "ABC";
str.charAt(1);     // "B"
str.charCodeAt(1); // 66 (Unicode)
```

---

### 🔹 `indexOf()` / `lastIndexOf()`

```js
const message = "hello world hello";
message.indexOf("hello");     // 0
message.lastIndexOf("hello"); // 12
```

---

### 🔹 `includes()`

```js
"JavaScript".includes("Script"); // true
```

---

### 🔹 `startsWith()` / `endsWith()`

```js
"developer".startsWith("dev"); // true
"developer".endsWith("er");    // true
```

---

### 🔹 `slice()` / `substring()` / `substr()`

```js
const text = "JavaScript";
text.slice(0, 4);     // "Java"
text.substring(4, 10); // "Script"
text.substr(4, 6);     // "Script" (deprecated but works)
```

🧠 Difference:

* `slice(start, end)` → can take **negative** indexes.
* `substring(start, end)` → swaps arguments if start > end, doesn’t support negative indexes.

---

### 🔹 `replace()` and `replaceAll()`

```js
const sentence = "I love cats. Cats are cute.";
sentence.replace("cats", "dogs");     // "I love dogs. Cats are cute."
sentence.replaceAll("cats", "dogs");  // "I love dogs. Dogs are cute."
```

Can also use **regex**:

```js
sentence.replace(/cats/gi, "dogs");
```

---

### 🔹 `trim()`, `trimStart()`, `trimEnd()`

```js
"   hello   ".trim();      // "hello"
"   hello".trimStart();    // "hello"
"hello   ".trimEnd();      // "hello"
```

---

### 🔹 `split()`

Converts string to array.

```js
"apple,banana,cherry".split(",");
// ["apple", "banana", "cherry"]
```

---

### 🔹 `concat()`

```js
"Hello".concat(" ", "World"); // "Hello World"
```

(Usually replaced by `+` or template literals.)

---

### 🔹 `repeat()`

```js
"Hi ".repeat(3); // "Hi Hi Hi "
```

---

### 🔹 `padStart()` / `padEnd()`

```js
"5".padStart(3, "0"); // "005"
"5".padEnd(3, "*");   // "5**"
```

---

## 💡 6. Template Literals (ES6)

Template literals use backticks `` ` `` and allow:

* Multiline strings
* Variable interpolation
* Expressions inside `${ }`

```js
const name = "Alice";
const age = 25;

const info = `My name is ${name} and I am ${age} years old.`;
console.log(info); // My name is Alice and I am 25 years old.
```

### 🧠 Multiline Example

```js
const msg = `
This is
a multiline
string.
`;
```

---

## 🧰 7. Escape Characters

| Code | Meaning      | Example                |
| ---- | ------------ | ---------------------- |
| `\'` | Single quote | `'It\'s OK'`           |
| `\"` | Double quote | `"He said, \"Hello\""` |
| `\\` | Backslash    | `"C:\\path\\to\\file"` |
| `\n` | New line     | `"Hello\nWorld"`       |
| `\t` | Tab          | `"Hello\tWorld"`       |

---

## 🧮 8. String Comparison

Strings are compared **lexicographically** (Unicode order):

```js
"apple" < "banana"; // true
"Zebra" > "apple";  // false
```

To compare ignoring case:

```js
"HELLO".toLowerCase() === "hello".toLowerCase(); // true
```

---

## 🔢 9. String Conversion

### Convert to String:

```js
String(123);   // "123"
(123).toString(); // "123"
```

### Convert from String:

```js
Number("42"); // 42
parseInt("42px"); // 42
parseFloat("42.5"); // 42.5
```

---

## 🧩 10. Advanced Topics

### 🔹 String Iteration

```js
for (let char of "Hello") {
  console.log(char);
}
```

### 🔹 Tagged Templates

```js
function tag(strings, name, age) {
  return `${strings[0]}${name.toUpperCase()}${strings[1]}${age * 2}`;
}

const result = tag`Name: ${"Alice"}, Age: ${25}`;
console.log(result); // Name: ALICE, Age: 50
```

---

## 💬 11. Common Interview Questions

### 🧩 Q1: Are strings mutable in JavaScript?

**A:** No. Strings are **immutable** — you cannot change a character directly. You must create a **new string**.

---

### 🧩 Q2: What is the difference between `slice()` and `substring()`?

**A:**

* `slice()` supports **negative indexes** and does **not** swap arguments.
* `substring()` does **not** support negatives and swaps if `start > end`.

---

### 🧩 Q3: How to reverse a string?

**A:**
Convert to array → reverse → join back:

```js
const reversed = "hello".split("").reverse().join("");
console.log(reversed); // "olleh"
```

---

### 🧩 Q4: How to count occurrences of a character?

```js
const str = "banana";
const count = str.split("a").length - 1;
console.log(count); // 3
```

---

### 🧩 Q5: Difference between `==` and `===` with strings?

**A:**

* `==` performs **type coercion**.
* `===` checks **type and value strictly**.

```js
'42' == 42   // true
'42' === 42  // false
```

---

### 🧩 Q6: How to check if a string is a palindrome?

```js
function isPalindrome(str) {
  str = str.toLowerCase().replace(/[^a-z0-9]/g, "");
  return str === str.split("").reverse().join("");
}
console.log(isPalindrome("Racecar")); // true
```

---

### 🧩 Q7: How to remove duplicates from a string?

```js
const str = "aabbcc";
const unique = [...new Set(str)].join("");
console.log(unique); // "abc"
```

---

## 🧾 Summary

* Strings are **immutable** and **primitive**.
* Use **string methods** for manipulation (they return new strings).
* **Template literals** (backticks) support interpolation & multiline text.
* Always remember **Unicode-based comparison**.
* Common operations: `split()`, `replace()`, `includes()`, `slice()`, `trim()`.

---
