# 🧱 Break and Continue Statements in JavaScript

---

## 🧠 Introduction

In JavaScript, **`break`** and **`continue`** are **loop control statements** used to control the flow of loops like `for`, `while`, and `do...while`.

They help you **interrupt** or **skip** parts of a loop based on certain conditions.

---

## 🔹 1. The `break` Statement

### 📘 Definition:
The **`break`** statement is used to **terminate** a loop immediately —  
it stops the execution of the loop even if the condition is still true.

After a `break`, control jumps to the **first statement after the loop**.

---

### 🧩 Syntax:
```javascript
break;
````

---

### 🧠 Example 1: Using `break` in a `for` loop

```javascript
for (let i = 1; i <= 10; i++) {
  if (i === 5) {
    break; // exit the loop when i = 5
  }
  console.log(i);
}
```

**🟢 Output:**

```
1
2
3
4
```

✅ The loop **stopped when i reached 5**.

---

### 🧠 Example 2: Using `break` in a `while` loop

```javascript
let i = 1;
while (i <= 10) {
  if (i === 6) {
    break;
  }
  console.log(i);
  i++;
}
```

**🟢 Output:**

```
1
2
3
4
5
```

---

### 📌 Real-Life Example:

Stop searching after finding an item.

```javascript
let items = ["pen", "book", "bottle", "mouse"];

for (let item of items) {
  if (item === "bottle") {
    console.log("Item found!");
    break;
  }
  console.log("Checking:", item);
}
```

**🟢 Output:**

```
Checking: pen
Checking: book
Item found!
```

---

## 🔹 2. The `continue` Statement

### 📘 Definition:

The **`continue`** statement **skips the current iteration** of a loop
and moves directly to the **next iteration**.

The loop itself **does not stop**, it just ignores the remaining code in the current iteration.

---

### 🧩 Syntax:

```javascript
continue;
```

---

### 🧠 Example 1: Using `continue` in a `for` loop

```javascript
for (let i = 1; i <= 5; i++) {
  if (i === 3) {
    continue; // skip iteration when i = 3
  }
  console.log(i);
}
```

**🟢 Output:**

```
1
2
4
5
```

✅ The loop **skipped printing 3** but continued running.

---

### 🧠 Example 2: Using `continue` in a `while` loop

```javascript
let i = 0;

while (i < 5) {
  i++;
  if (i === 2) {
    continue; // skip when i = 2
  }
  console.log(i);
}
```

**🟢 Output:**

```
1
3
4
5
```

---

### 📌 Real-Life Example:

Skip unavailable products.

```javascript
let products = ["available", "out of stock", "available"];

for (let item of products) {
  if (item === "out of stock") {
    continue;
  }
  console.log("Selling:", item);
}
```

**🟢 Output:**

```
Selling: available
Selling: available
```

---

## ⚖️ 3. Difference Between `break` and `continue`

| Feature           | `break`                      | `continue`                  |
| ----------------- | ---------------------------- | --------------------------- |
| **Purpose**       | Terminates the loop entirely | Skips the current iteration |
| **Effect**        | Exits the loop immediately   | Moves to next iteration     |
| **Control Flow**  | Jumps out of the loop        | Stays inside the loop       |
| **Usage Example** | Stop when found              | Skip unwanted items         |

---

## 🧠 4. Combined Example — `break` vs `continue`

```javascript
for (let i = 1; i <= 5; i++) {
  if (i === 2) {
    continue; // skip when i = 2
  }
  if (i === 4) {
    break; // stop when i = 4
  }
  console.log(i);
}
```

**🟢 Output:**

```
1
3
```

---

## 💬 5. Interview Questions & Answers

### Q1. What is the use of `break` statement?

> It immediately terminates the loop and transfers control to the first line after the loop.

---

### Q2. What is the use of `continue` statement?

> It skips the rest of the current iteration and moves to the next one.

---

### Q3. Difference between `break` and `continue`?

| `break`               | `continue`               |
| --------------------- | ------------------------ |
| Stops the entire loop | Skips one iteration      |
| Exits immediately     | Moves to next loop cycle |

---

### Q4. Can we use `break` and `continue` in nested loops?

> ✅ Yes.
> In nested loops, `break` or `continue` affects **only the innermost loop** where it’s written.

```javascript
for (let i = 1; i <= 3; i++) {
  for (let j = 1; j <= 3; j++) {
    if (j === 2) break;
    console.log(i, j);
  }
}
```

**Output:**

```
1 1
2 1
3 1
```

