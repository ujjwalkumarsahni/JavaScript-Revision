# ⚙️ JavaScript Conditional Statements

---

## 🟢 1. What are Conditional Statements in JavaScript?

**Answer:**
Conditional statements allow you to **execute different blocks of code** based on certain conditions (true or false).

They are used for **decision-making** in programs.

---

## 🟠 2. Types of Conditional Statements

1. `if` statement  
2. `if...else` statement  
3. `if...else if...else` statement  
4. `switch` statement  
5. (Ternary operator `? :` – shorthand version of if...else)

---

## 🔹 3. `if` Statement

**Syntax:**
```javascript
if (condition) {
  // code executes when condition is true
}
````

**Example:**

```javascript
let age = 20;

if (age >= 18) {
  console.log("You are eligible to vote");
}
```

**Output:**

```
You are eligible to vote
```

---

## 🔹 4. `if...else` Statement

**Syntax:**

```javascript
if (condition) {
  // runs if condition is true
} else {
  // runs if condition is false
}
```

**Example:**

```javascript
let isRaining = false;

if (isRaining) {
  console.log("Take an umbrella!");
} else {
  console.log("Enjoy the sunshine!");
}
```

**Output:**

```
Enjoy the sunshine!
```

---

## 🔹 5. `if...else if...else` Statement

**Syntax:**

```javascript
if (condition1) {
  // executes if condition1 is true
} else if (condition2) {
  // executes if condition2 is true
} else {
  // executes if none of the above conditions are true
}
```

**Example:**

```javascript
let marks = 85;

if (marks >= 90) {
  console.log("Grade: A+");
} else if (marks >= 75) {
  console.log("Grade: A");
} else if (marks >= 60) {
  console.log("Grade: B");
} else {
  console.log("Grade: C");
}
```

**Output:**

```
Grade: A
```

---

## 🔹 6. `switch` Statement

**Used when** you have multiple possible conditions to check against the same value.

**Syntax:**

```javascript
switch (expression) {
  case value1:
    // code block
    break;
  case value2:
    // code block
    break;
  default:
    // runs if no cases match
}
```

**Example:**

```javascript
let day = 3;
let dayName;

switch (day) {
  case 1:
    dayName = "Monday";
    break;
  case 2:
    dayName = "Tuesday";
    break;
  case 3:
    dayName = "Wednesday";
    break;
  default:
    dayName = "Invalid day";
}

console.log(dayName);
```

**Output:**

```
Wednesday
```

---

## 🔹 7. Using `switch` with Strings

**Example:**

```javascript
let color = "green";

switch (color) {
  case "red":
    console.log("Stop!");
    break;
  case "yellow":
    console.log("Get ready!");
    break;
  case "green":
    console.log("Go!");
    break;
  default:
    console.log("Invalid color!");
}
```

**Output:**

```
Go!
```

---

## 🔹 8. Nested Conditional Statements

**Example:**

```javascript
let username = "admin";
let password = "1234";

if (username === "admin") {
  if (password === "1234") {
    console.log("Login Successful");
  } else {
    console.log("Incorrect Password");
  }
} else {
  console.log("Invalid Username");
}
```

**Output:**

```
Login Successful
```

---

## 🔹 9. Short-Circuit (Ternary Operator)

**Shorthand of if...else**

**Syntax:**

```javascript
condition ? expression_if_true : expression_if_false;
```

**Example:**

```javascript
let age = 17;
let message = (age >= 18) ? "Adult" : "Minor";
console.log(message);
```

**Output:**

```
Minor
```

---

## Interview Questions & Answers

### Q1. Difference between `if...else` and `switch`?

| Feature     | `if...else`                                 | `switch`                            |
| ----------- | ------------------------------------------- | ----------------------------------- |
| Usage       | For comparing ranges and logical conditions | For comparing single variable/value |
| Performance | Slower if many conditions                   | Faster in fixed-value checks        |
| Data Type   | Works with any condition                    | Works with specific values          |

---

### Q2. Is `switch` case comparison strict?

**Answer:**
Yes ✅ — it uses **strict comparison (`===`)**, meaning type and value must match.

**Example:**

```javascript
switch (10) {
  case "10": console.log("String"); break;
  case 10: console.log("Number"); break;
}
```

**Output:**
`Number`

---

### Q3. What happens if you forget `break` in a switch?

**Answer:**
The next case(s) will **also execute** (called *fall-through*).

**Example:**

```javascript
let fruit = "apple";

switch (fruit) {
  case "apple":
    console.log("Apple");
  case "banana":
    console.log("Banana");
}
```

**Output:**

```
Apple
Banana
```

---

### Q4. Can we use logical operators in `if` conditions?

**Answer:**
✅ Yes.

**Example:**

```javascript
let age = 25;
let hasLicense = true;

if (age > 18 && hasLicense) {
  console.log("You can drive");
}
```

---

### Q5. Can we use expressions in `switch`?

**Answer:**
✅ Yes.

**Example:**

```javascript
switch (true) {
  case (marks >= 90):
    console.log("A+");
    break;
  case (marks >= 75):
    console.log("A");
    break;
}
```

---

## 🔹 11. Common Mistakes

❌ Forgetting `break` inside switch → fall-through
❌ Using `=` instead of `==` or `===` inside if condition
❌ Using wrong comparison (e.g., `if (x = 5)` assigns instead of checks)
✅ Always use `===` for strict comparison

---

## 🧾 Quick Recap

| Statement             | Description                        | Example                        |
| --------------------- | ---------------------------------- | ------------------------------ |
| `if`                  | Executes code if condition is true | `if (x > 0)`                   |
| `if...else`           | Chooses between two blocks         | `if (x > 0) else`              |
| `if...else if...else` | Multiple conditions                | `if (x>0) else if (x<0)`       |
| `switch`              | Matches exact values               | `switch (day)`                 |
| `? :`                 | Ternary shorthand                  | `age > 18 ? "Adult" : "Minor"` |

---

