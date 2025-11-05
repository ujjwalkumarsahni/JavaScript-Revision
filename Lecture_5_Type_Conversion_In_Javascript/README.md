Excellent 👏 — this is another **core JavaScript interview topic**:
👉 **Type Conversion** (also known as **Type Casting**) — both **Implicit (Type Coercion)** and **Explicit Conversion**.

Below is a clean, **interview-ready `README.md`** file with clear definitions, examples, and **real interview Q&A** 👇

---

````markdown
# 🔄 JavaScript Type Conversion (Implicit & Explicit)

Type Conversion in JavaScript refers to **changing the data type** of a value from one type to another.

There are **two types** of conversions:

1. **Implicit Conversion (Type Coercion)** – done automatically by JavaScript.  
2. **Explicit Conversion** – done manually by the developer.

---

## 🟢 1. Implicit Type Conversion (Type Coercion)

**Definition:**
JavaScript **automatically converts** one data type to another during operations.

---

### 💡 Example 1: Number + String → String
```javascript
let result = 5 + "5";
console.log(result); // "55"
console.log(typeof result); // "string"
````

🧠 **Explanation:**
If one operand is a string, JavaScript **converts the other operand to string** and performs **string concatenation**.

---

### 💡 Example 2: String - Number → Number

```javascript
let result = "10" - 5;
console.log(result); // 5
console.log(typeof result); // "number"
```

🧠 **Explanation:**
`-`, `*`, `/` are **mathematical operators**, so JS converts strings to **numbers** automatically.

---

### 💡 Example 3: Boolean Conversion in Operations

```javascript
console.log(true + 1);  // 2  (true → 1)
console.log(false + 1); // 1  (false → 0)
```

---

### 💡 Example 4: Null and Undefined

```javascript
console.log(null + 1);      // 1  (null → 0)
console.log(undefined + 1); // NaN (undefined → NaN)
```

---

### 💡 Example 5: Implicit Boolean Conversion in Conditions

```javascript
if ("hello") console.log("True!"); // "True!"
if (0) console.log("False!"); // not executed
```

🧠 **Truthy values:** all except `0, "", null, undefined, NaN, false`
🧠 **Falsy values:** `0, "", null, undefined, NaN, false`

---

## 🟠 2. Explicit Type Conversion

**Definition:**
When the developer **manually converts** data types using JavaScript functions or constructors.

---

### ✅ Convert to String

| Method             | Example            | Output  |
| ------------------ | ------------------ | ------- |
| `String(value)`    | `String(123)`      | `"123"` |
| `value.toString()` | `(123).toString()` | `"123"` |
| `+ ""`             | `123 + ""`         | `"123"` |

**Example:**

```javascript
let num = 100;
console.log(String(num));      // "100"
console.log(num.toString());   // "100"
console.log(num + "");         // "100"
```

---

### ✅ Convert to Number

| Method              | Example                | Output   |
| ------------------- | ---------------------- | -------- |
| `Number(value)`     | `Number("123")`        | `123`    |
| `parseInt(value)`   | `parseInt("123.45")`   | `123`    |
| `parseFloat(value)` | `parseFloat("123.45")` | `123.45` |
| `+value`            | `+"123"`               | `123`    |

**Example:**

```javascript
console.log(Number("123"));     // 123
console.log(Number("123abc"));  // NaN
console.log(parseInt("123.45")); // 123
console.log(parseFloat("123.45")); // 123.45
console.log(+"123"); // 123
```

---

### ✅ Convert to Boolean

| Method           | Example      | Output  |
| ---------------- | ------------ | ------- |
| `Boolean(value)` | `Boolean(1)` | `true`  |
| `!!value`        | `!!0`        | `false` |

**Truthy →** non-zero numbers, non-empty strings, objects, arrays
**Falsy →** `0, "", null, undefined, NaN, false`

**Example:**

```javascript
console.log(Boolean("Hello")); // true
console.log(Boolean(""));      // false
console.log(Boolean(0));       // false
console.log(Boolean(42));      // true
console.log(!!"text");         // true
```

---

## 🔵 3. Type Conversion Summary Table

| Value       | To String     | To Number | To Boolean |
| ----------- | ------------- | --------- | ---------- |
| `"123"`     | `"123"`       | `123`     | `true`     |
| `"abc"`     | `"abc"`       | `NaN`     | `true`     |
| `true`      | `"true"`      | `1`       | `true`     |
| `false`     | `"false"`     | `0`       | `false`    |
| `null`      | `"null"`      | `0`       | `false`    |
| `undefined` | `"undefined"` | `NaN`     | `false`    |
| `0`         | `"0"`         | `0`       | `false`    |
| `1`         | `"1"`         | `1`       | `true`     |
| `NaN`       | `"NaN"`       | `NaN`     | `false`    |

---

## 🧠 4. Common Interview Questions

### 🔸 Q1. What is Type Coercion?

**Answer:**
Type coercion is **automatic (implicit)** type conversion performed by JavaScript to make operations compatible.

```javascript
console.log("5" - 1); // 4  (string → number)
console.log("5" + 1); // "51" (number → string)
```

---

### 🔸 Q2. Difference between `Number()` and `parseInt()`?

| Feature                | `Number()`               | `parseInt()`               |
| ---------------------- | ------------------------ | -------------------------- |
| Converts entire string | Yes                      | No (stops at non-digit)    |
| Example                | `Number("123abc") → NaN` | `parseInt("123abc") → 123` |

---

### 🔸 Q3. What is the Output?

```javascript
console.log(1 + "2" + 3); // "123"
console.log("10" - "4" - "3" - 2 + "5"); // "15"
```

🧠 Explanation:

* `+` concatenates when string appears.
* `-` converts to number.

---

### 🔸 Q4. How to Convert String `"false"` to Boolean false?

**Answer:**
You can’t directly — `"false"` is a non-empty string → truthy.
You must check its content:

```javascript
let value = "false";
let boolValue = (value === "true"); // false
```

---

### 🔸 Q5. What is the Output?

```javascript
console.log(Boolean([]));   // true
console.log(Boolean({}));   // true
console.log(Boolean(" "));  // true
console.log(Boolean(""));   // false
```

🧠 **Empty objects & arrays are truthy!**

---

# 💼 JavaScript Type Conversion — Interview Questions & Answers

---

## 🟢 1. What is Type Conversion in JavaScript?

**Answer:**
Type conversion is the process of **changing one data type to another**.

JavaScript supports:
1. **Implicit Conversion (Type Coercion)** – done automatically.
2. **Explicit Conversion** – done manually by the developer.

---

## 🟠 2. What is Type Coercion (Implicit Conversion)?

**Answer:**
When JavaScript **automatically converts** one type to another during operations.

**Example:**
```javascript
console.log("5" + 1); // "51" → Number is converted to string
console.log("5" - 1); // 4   → String is converted to number
````

🧠 **Rule:**

* If `+` is used → String concatenation if one operand is a string.
* If `-`, `*`, `/` → JavaScript converts operands to **numbers**.

---

## 🔵 3. What is Explicit Type Conversion?

**Answer:**
Explicit conversion means **manually converting** one type to another using built-in functions.

**Examples:**

```javascript
Number("123");   // 123
String(123);     // "123"
Boolean(0);      // false
Boolean("Hi");   // true
```

---

## 🟣 4. Difference Between Implicit and Explicit Conversion

| Feature      | Implicit (Coercion) | Explicit              |
| ------------ | ------------------- | --------------------- |
| Performed By | JavaScript Engine   | Developer             |
| Control      | Automatic           | Manual                |
| Example      | `"5" - 2` → 3       | `Number("5") - 2` → 3 |

---

## 🟡 5. What is the Output of These Examples?

### Q1:

```javascript
console.log(1 + "2" + 3);
```

**Answer:** `"123"`
➡️ Because `1 + "2"` becomes `"12"`, and then `"12" + 3` → `"123"`

---

### Q2:

```javascript
console.log("10" - "4" - "3" - 2 + "5");
```

**Answer:** `"15"`
➡️ `"10" - "4" - "3" - 2` → numeric operations → `1`,
then `1 + "5"` → `"15"`

---

### Q3:

```javascript
console.log(true + false);
console.log(true + 2);
```

**Answer:**

```javascript
1
3
```

➡️ `true → 1`, `false → 0`

---

### Q4:

```javascript
console.log(null + 1);
console.log(undefined + 1);
```

**Answer:**

```javascript
1
NaN
```

➡️ `null → 0`, `undefined → NaN`

---

## 🟢 6. What are Truthy and Falsy Values?

**Answer:**
JavaScript treats some values as **false** when converted to Boolean.

**Falsy values:**

```
0, "", null, undefined, NaN, false
```

**Truthy values:**

```
Everything else → e.g. "hello", [], {}, 42
```

**Example:**

```javascript
if ("") console.log("True"); else console.log("False"); // False
if ("hello") console.log("True"); // True
```

---

## 🟠 7. How to Convert String to Number?

**Answer:**
You can use any of these:

```javascript
Number("123");   // 123
parseInt("123.45"); // 123
parseFloat("123.45"); // 123.45
+"123"; // 123
```

🧠 **Note:** `parseInt()` stops at non-numeric characters.
Example: `parseInt("123abc")` → `123`, but `Number("123abc")` → `NaN`.

---

## 🔵 8. How to Convert Number to String?

**Answer:**

```javascript
String(123);      // "123"
(123).toString(); // "123"
123 + "";         // "123"
```

---

## 🟣 9. How to Convert a Value to Boolean?

**Answer:**

```javascript
Boolean(0);      // false
Boolean("Hi");   // true
!!"text";        // true (double NOT trick)
!!0;             // false
```

---

## 🟡 10. What is the Output of These Trick Questions?

### Q1:

```javascript
console.log(Boolean([]));
console.log(Boolean({}));
console.log(Boolean(""));
```

**Answer:**

```javascript
true
true
false
```

✅ Empty objects & arrays are **truthy** in JavaScript.

---

### Q2:

```javascript
console.log(typeof NaN);
```

**Answer:** `"number"`
🧠 **NaN** (Not a Number) is still considered a **number type**.

---

### Q3:

```javascript
console.log(Number(false));
console.log(Number(true));
```

**Answer:**

```javascript
0
1
```

---

## 🧠 11. What Happens When You Compare Different Types?

**Answer:**
JavaScript automatically **coerces** values to the same type.

```javascript
console.log("5" == 5);   // true → type coercion
console.log("5" === 5);  // false → strict comparison (no coercion)
```

🧠 Use `===` and `!==` to avoid automatic type coercion.

---

## 🟣 12. How to Convert "false" (string) to Boolean false?

**Answer:**
The string `"false"` is **truthy**, so you must compare it directly:

```javascript
let str = "false";
let boolValue = (str === "true"); // false
```

---

## 🟢 13. What is the Output?

```javascript
console.log(1 + true + "true" + false);
```

**Answer:** `"2truefalse"`

➡️ `1 + true` → `2`,
`2 + "true"` → `"2true"`,
`"2true" + false` → `"2truefalse"`

---






