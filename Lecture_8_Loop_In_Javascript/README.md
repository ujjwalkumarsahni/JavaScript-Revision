# 🔁 Loops in JavaScript (for, while, do...while)

---

## 🧠 What is a Loop?

A **loop** in JavaScript allows you to **execute a block of code repeatedly** as long as a specified **condition is true**.  
It helps automate repetitive tasks without writing the same code multiple times.

---

## 🎯 Why Use Loops?

| Reason | Description |
|--------|--------------|
| 🔁 **Repetition** | Execute the same code multiple times |
| ⏱️ **Efficiency** | Reduces code duplication |
| 💾 **Data Handling** | Iterate through arrays, lists, or objects |
| ⚙️ **Automation** | Perform tasks like counting, calculations, or searching |

---

## 🔹 Types of Loops (Basic)

JavaScript provides three primary looping statements:

1. **for loop**
2. **while loop**
3. **do...while loop**

---

## 🟢 1. `for` Loop

### 🔸 Definition:
The **for loop** runs a block of code **a specific number of times**.  
It’s commonly used when you know **how many times** you want the loop to run.

### 🔸 Syntax:
```javascript
for (initialization; condition; increment/decrement) {
  // code to execute
}
````

### 🔸 Example:

```javascript
for (let i = 1; i <= 5; i++) {
  console.log("Number:", i);
}
```

### 🔸 Output:

```
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

### 🧠 How It Works:

1. **Initialization** → Runs once before the loop starts.
2. **Condition** → Checked before each iteration.
3. **Increment/Decrement** → Updates the variable each time.

---

## 🟡 2. `while` Loop

### 🔸 Definition:

The **while loop** executes a block of code **as long as the condition is true**.
Use it when you **don’t know** how many times you’ll need to loop.

### 🔸 Syntax:

```javascript
while (condition) {
  // code to execute
}
```

### 🔸 Example:

```javascript
let i = 1;

while (i <= 3) {
  console.log("Count:", i);
  i++;
}
```

### 🔸 Output:

```
Count: 1
Count: 2
Count: 3
```

### ⚠️ Note:

If the condition never becomes false, the loop will run **infinitely** — be careful!

---

## 🟣 3. `do...while` Loop

### 🔸 Definition:

The **do...while loop** executes the code block **at least once**,
and then continues looping **while the condition remains true**.

### 🔸 Syntax:

```javascript
do {
  // code to execute
} while (condition);
```

### 🔸 Example:

```javascript
let i = 1;

do {
  console.log("Value:", i);
  i++;
} while (i <= 3);
```

### 🔸 Output:

```
Value: 1
Value: 2
Value: 3
```

### 🧠 Key Point:

Even if the condition is **false initially**, the loop runs **once**.

**Example:**

```javascript
let i = 5;
do {
  console.log("Executed Once!");
  i++;
} while (i < 3);
```

**Output:**

```
Executed Once!
```

---

## ⚖️ Difference Between Loops

| Feature                | `for`                      | `while`               | `do...while`           |
| ---------------------- | -------------------------- | --------------------- | ---------------------- |
| **Condition Checked**  | Before each iteration      | Before each iteration | After each iteration   |
| **Runs At Least Once** | ❌ No                       | ❌ No                  | ✅ Yes                  |
| **When to Use**        | Known number of iterations | Unknown iterations    | Must run at least once |
| **Example Use Case**   | Counting 1 to 10           | Wait for a condition  | Input validation       |

---

## 💬 Interview Questions & Answers

### Q1. What is a loop in JavaScript?

> A loop is used to execute a block of code multiple times until a given condition becomes false.

---

### Q2. What is the difference between `for` and `while` loops?

| `for`                                                    | `while`                                              |
| -------------------------------------------------------- | ---------------------------------------------------- |
| Used when the number of iterations is known              | Used when the number of iterations is unknown        |
| Initialization, condition, and increment are in one line | Initialization is outside, increment inside the loop |

---

### Q3. Which loop runs at least once, even if the condition is false?

> ✅ The `do...while` loop.

---

### Q4. What can cause an infinite loop?

> Forgetting to update the loop control variable or using a condition that never becomes false.

---

### Q5. Write a loop to print numbers 1 to 10.

```javascript
for (let i = 1; i <= 10; i++) {
  console.log(i);
}
```

---

### Q6. Real-World Example: Sum of Numbers 1 to 5

```javascript
let sum = 0;

for (let i = 1; i <= 5; i++) {
  sum += i;
}

console.log("Sum =", sum);
```

**Output:**

```
Sum = 15
```



