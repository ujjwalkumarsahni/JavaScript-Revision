# ⚙️ JavaScript Operators

In JavaScript, **operators** are special symbols that perform operations on operands (variables or values).  
They are used to **manipulate data**, perform **calculations**, and **make decisions** in code.

---

## 🧩 Types of Operators

1. **Arithmetic Operators**
2. **Assignment Operators**
3. **Comparison Operators**
4. **Logical Operators**
5. **Ternary (Conditional) Operator**

---

## 🟢 1. Arithmetic Operators

Arithmetic operators are used to perform **mathematical operations**.

| Operator | Name | Description | Example | Result |
|-----------|------|--------------|----------|---------|
| `+` | Addition | Adds two values | `5 + 2` | `7` |
| `-` | Subtraction | Subtracts second value from first | `5 - 2` | `3` |
| `*` | Multiplication | Multiplies two values | `5 * 2` | `10` |
| `/` | Division | Divides first value by second | `10 / 2` | `5` |
| `%` | Modulus | Returns remainder | `5 % 2` | `1` |
| `**` | Exponentiation | Raises to the power | `2 ** 3` | `8` |
| `++` | Increment | Increases by 1 | `x++` | `x = x + 1` |
| `--` | Decrement | Decreases by 1 | `x--` | `x = x - 1` |

**Example:**
```javascript
let a = 10, b = 3;
console.log(a + b); // 13
console.log(a - b); // 7
console.log(a * b); // 30
console.log(a / b); // 3.3333
console.log(a % b); // 1
console.log(a ** b); // 1000
````

---

## 🟠 2. Assignment Operators

Assignment operators are used to **assign values** to variables.

| Operator | Description         | Example   | Equivalent To |
| -------- | ------------------- | --------- | ------------- |
| `=`      | Assign              | `x = 5`   | —             |
| `+=`     | Add and assign      | `x += 3`  | `x = x + 3`   |
| `-=`     | Subtract and assign | `x -= 2`  | `x = x - 2`   |
| `*=`     | Multiply and assign | `x *= 4`  | `x = x * 4`   |
| `/=`     | Divide and assign   | `x /= 2`  | `x = x / 2`   |
| `%=`     | Modulus and assign  | `x %= 3`  | `x = x % 3`   |
| `**=`    | Exponent and assign | `x **= 2` | `x = x ** 2`  |

**Example:**

```javascript
let x = 10;
x += 5; // 15
x *= 2; // 30
x -= 10; // 20
x /= 2; // 10
console.log(x); // 10
```

---

## 🔵 3. Comparison Operators

Used to **compare two values**.
They return a **Boolean (`true` or `false`)**.

| Operator | Description                     | Example     | Result  |
| -------- | ------------------------------- | ----------- | ------- |
| `==`     | Equal to (value only)           | `5 == '5'`  | `true`  |
| `===`    | Strict equal (value + type)     | `5 === '5'` | `false` |
| `!=`     | Not equal (value only)          | `5 != '6'`  | `true`  |
| `!==`    | Strict not equal (value + type) | `5 !== '5'` | `true`  |
| `>`      | Greater than                    | `10 > 5`    | `true`  |
| `<`      | Less than                       | `3 < 5`     | `true`  |
| `>=`     | Greater than or equal           | `10 >= 10`  | `true`  |
| `<=`     | Less than or equal              | `5 <= 10`   | `true`  |

**Example:**

```javascript
console.log(5 == "5");   // true
console.log(5 === "5");  // false
console.log(10 > 5);     // true
console.log(10 <= 5);    // false
console.log(5 != "6");   // true
```

🧠 **Tip:**
Use **`===`** and **`!==`** for accurate comparisons (avoid type coercion).

---

## 🟣 4. Logical Operators

Logical operators are used to **combine multiple conditions**.

| Operator | Description | Example         | Result  |       |   |        |        |
| -------- | ----------- | --------------- | ------- | ----- | - | ------ | ------ |
| `&&`     | AND         | `true && false` | `false` |       |   |        |        |
| `        |             | `               | OR      | `true |   | false` | `true` |
| `!`      | NOT         | `!true`         | `false` |       |   |        |        |

**Example:**

```javascript
let a = 10, b = 20;

console.log(a > 5 && b > 10);  // true (both true)
console.log(a > 15 || b > 15); // true (one true)
console.log(!(a > 15));        // true (negation)
```

🧠 **Short-circuit behavior:**

* `true || anything` → returns `true`
* `false && anything` → returns `false`

---

## 🟡 5. Ternary (Conditional) Operator

Used as a **short form of if...else**.

**Syntax:**

```javascript
condition ? valueIfTrue : valueIfFalse
```

**Example:**

```javascript
let age = 18;
let result = (age >= 18) ? "Adult" : "Minor";
console.log(result); // "Adult"
```

**Nested Example:**

```javascript
let marks = 85;
let grade = (marks >= 90) ? "A+" :
             (marks >= 75) ? "A" :
             (marks >= 50) ? "B" : "Fail";
console.log(grade); // "A"
```


# 💼 JavaScript Operators — Interview Questions & Answers

## 🟢 1. What are Operators in JavaScript?

**Answer:**
Operators are symbols that perform operations on values or variables.  
Example:
```javascript
let x = 5 + 3; // '+' is an arithmetic operator
````

---

## 🟠 2. What are the Different Types of Operators in JavaScript?

**Answer:**

1. Arithmetic Operators (`+`, `-`, `*`, `/`, `%`, `**`)
2. Assignment Operators (`=`, `+=`, `-=`, `*=`, `/=`)
3. Comparison Operators (`==`, `===`, `!=`, `>`, `<`, `>=`, `<=`)
4. Logical Operators (`&&`, `||`, `!`)
5. Ternary Operator (`condition ? valueIfTrue : valueIfFalse`)
6. Bitwise Operators (`&`, `|`, `^`, `~`, `<<`, `>>`) — *less common in interviews*
7. Type Operators (`typeof`, `instanceof`)

---

## 🔵 3. Difference between `==` and `===`?

**Answer:**

* `==` compares **values only** (performs type conversion).
* `===` compares **values and data types** (no type conversion).

**Example:**

```javascript
5 == "5";   // true  → same value after conversion
5 === "5";  // false → different types (number vs string)
```

**Interview Tip:**
✅ Always use **`===`** and **`!==`** to avoid unexpected results.

---

## 🟣 4. What is the Difference Between `!=` and `!==`?

**Answer:**

* `!=` → compares **value only**
* `!==` → compares **value and type**

```javascript
5 != "5";   // false
5 !== "5";  // true
```

---

## 🟡 5. What are Logical Operators in JavaScript?

**Answer:**
Logical operators are used to **combine multiple conditions**.

| Operator | Meaning | Example             | Output |         |   |          |      |
| -------- | ------- | ------------------- | ------ | ------- | - | -------- | ---- |
| `&&`     | AND     | `(5 > 3 && 10 > 5)` | true   |         |   |          |      |
| `        |         | `                   | OR     | `(5 > 3 |   | 10 < 5)` | true |
| `!`      | NOT     | `!(5 > 3)`          | false  |         |   |          |      |

---

## 🟢 6. What is Short-Circuit Evaluation in Logical Operators?

**Answer:**
JavaScript stops evaluating once the result is known.

```javascript
false && console.log("No"); // nothing prints
true || console.log("No");  // nothing prints
```

✅ `&&` returns the **first false** value.
✅ `||` returns the **first true** value.

**Example:**

```javascript
console.log(0 || "Hello"); // "Hello"
console.log(10 && "Hi");   // "Hi"
```

---

## 🟠 7. What is the Ternary Operator?

**Answer:**
The ternary operator (`? :`) is a **shorthand for `if...else`**.

```javascript
let age = 18;
let result = (age >= 18) ? "Adult" : "Minor";
console.log(result); // "Adult"
```

---

## 🔵 8. Can You Use Multiple Ternary Operators Together?

**Answer:**
Yes, but it reduces readability.

```javascript
let marks = 85;
let grade = (marks >= 90) ? "A+" :
             (marks >= 75) ? "A" :
             (marks >= 50) ? "B" : "Fail";

console.log(grade); // "A"
```

---

## 🟣 9. What is the Difference Between Arithmetic and Assignment Operators?

**Answer:**

* **Arithmetic operators** perform calculations (`+`, `-`, `*`, `/`).
* **Assignment operators** assign values (`=`, `+=`, `-=`).

**Example:**

```javascript
let x = 5;
x += 3; // same as x = x + 3
```

---

## 🟡 10. What is Operator Precedence in JavaScript?

**Answer:**
Operator precedence determines **which operator executes first**.

Example:

```javascript
let result = 10 + 5 * 2; // * executes first → 10 + 10 = 20
```

🧠 **Precedence order (high to low):**

1. `()` → Parentheses
2. `**` → Exponentiation
3. `* / %` → Multiplication/Division
4. `+ -` → Addition/Subtraction
5. Comparison (`>`, `<`, `==`, `===`)
6. Logical (`&&`, `||`)

---

## 🟢 11. What Does the `typeof` Operator Do?

**Answer:**
It returns the **data type** of a variable.

```javascript
typeof 123;        // "number"
typeof "Hello";    // "string"
typeof true;       // "boolean"
typeof undefined;  // "undefined"
typeof null;       // "object"  ← known JS bug
typeof {};         // "object"
typeof [];         // "object"
typeof function(){}; // "function"
```

---

## 🟠 12. What is the Result of `"5" + 2` and `"5" - 2`?

**Answer:**

* `"5" + 2` → `"52"` (string concatenation)
* `"5" - 2` → `3` (number subtraction, JS converts `"5"` to number)

🧠 **Reason:**
`+` works for both addition and string concatenation.
If any operand is a string → result becomes string.

---

## 🔵 13. What Happens When You Use `+` with Boolean Values?

**Answer:**
Booleans are converted to numbers:

* `true → 1`
* `false → 0`

```javascript
console.log(true + true); // 2
console.log(true + false); // 1
console.log(false + false); // 0
```

---

## 🟣 14. How Does JavaScript Handle `null` and `undefined` in Comparisons?

**Answer:**

```javascript
null == undefined;  // true
null === undefined; // false
```

🧠 **Why?**

* `==` performs type conversion (they’re treated equal).
* `===` checks type — `null` and `undefined` are different types.

---

## 🟡 15. What is the Difference Between `++x` and `x++`?

**Answer:**

* `++x` → **Pre-increment:** increments first, then returns new value.
* `x++` → **Post-increment:** returns current value, then increments.

```javascript
let x = 5;
console.log(++x); // 6
console.log(x++); // 6 (but x becomes 7 after)
```

---

## ⚡ Bonus: Trick Questions

### 🔸 `console.log(1 + "2" + 3);`

👉 `"123"` (string concatenation)

### 🔸 `console.log(1 + 2 + "3");`

👉 `"33"` (addition first, then string)

### 🔸 `console.log("10" - "5" + 3);`

👉 `8` (string to number → math)

### 🔸 `console.log("10" + "5" - 3);`

👉 `102` (string first → `"105" - 3 = 102`)

---



