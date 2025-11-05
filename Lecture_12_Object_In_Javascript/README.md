# 🧱 JavaScript Objects (Basic ➜ Advanced)

---

## 📘 What is an Object?

In JavaScript, an **object** is a collection of **key–value pairs**.  
Keys are called **properties**, and values can be **anything** (string, number, array, function, or even another object).

Objects are used to represent **real-world entities** — such as a person, car, or user.

---

## 🧩 Example

```javascript
let person = {
  name: "John",
  age: 30,
  isStudent: false
};

console.log(person.name); // John
console.log(person["age"]); // 30
````

---

## 🧠 Why Use Objects?

| Reason                                                               | Description |
| -------------------------------------------------------------------- | ----------- |
| 📦 Store related data in one place                                   |             |
| 🧮 Access data via keys                                              |             |
| 🧠 Useful for modeling real-world entities                           |             |
| ⚙️ Can contain both **data (properties)** and **behavior (methods)** |             |

---

## 🛠️ Ways to Create Objects

### 1️⃣ Object Literal (Most Common)

```javascript
let user = { name: "Alice", age: 25 };
```

### 2️⃣ Using `new Object()`

```javascript
let user = new Object();
user.name = "Alice";
user.age = 25;
```

### 3️⃣ Using a Constructor Function

```javascript
function Person(name, age) {
  this.name = name;
  this.age = age;
}
let person1 = new Person("John", 30);
```

### 4️⃣ Using `Object.create()`

```javascript
let proto = { greet() { console.log("Hello!"); } };
let user = Object.create(proto);
user.name = "Bob";
```

### 5️⃣ Using ES6 Classes

```javascript
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
}
let p1 = new Person("Sara", 22);
```

---

# 🔹 Object Properties

Properties are **key–value pairs** in an object.

```javascript
let car = {
  brand: "Tesla",
  model: "Model S",
  price: 80000
};
```

### Access Properties:

```javascript
console.log(car.brand);    // dot notation
console.log(car["model"]); // bracket notation
```

### Add / Update Properties:

```javascript
car.year = 2024;
car.price = 90000;
```

### Delete Property:

```javascript
delete car.price;
```

---

# 🔹 Object Methods

Objects can also contain **functions**, called **methods**.

```javascript
let user = {
  name: "John",
  greet: function() {
    console.log("Hello, " + this.name);
  }
};

user.greet(); // "Hello, John"
```

---

# 🔹 The `this` Keyword

`this` refers to the **current object** that owns the method.

```javascript
let person = {
  name: "Alice",
  greet() {
    console.log(`Hi, I'm ${this.name}`);
  }
};
person.greet(); // Hi, I'm Alice
```

⚠️ **Note:** Arrow functions **don’t have their own `this`**.

```javascript
let person = {
  name: "Alice",
  greet: () => console.log(this.name)
};
person.greet(); // undefined
```

---

# 🧠 Useful Object Methods (Basic ➜ Advanced)

| Method                          | Description                                    | Example                       |
| ------------------------------- | ---------------------------------------------- | ----------------------------- |
| `Object.keys(obj)`              | Returns all keys                               | `Object.keys(user)`           |
| `Object.values(obj)`            | Returns all values                             | `Object.values(user)`         |
| `Object.entries(obj)`           | Returns key-value pairs                        | `Object.entries(user)`        |
| `Object.assign(target, source)` | Copy properties                                | `Object.assign({}, user)`     |
| `Object.freeze(obj)`            | Prevent changes                                | `Object.freeze(user)`         |
| `Object.seal(obj)`              | Prevent adding/removing props (but allow edit) | `Object.seal(user)`           |
| `Object.create(proto)`          | Create new object with prototype               | `Object.create(proto)`        |
| `Object.hasOwn(obj, key)`       | Check if key exists                            | `Object.hasOwn(user, "name")` |

---

## 🧩 Example

```javascript
let user = { name: "John", age: 30 };

// Get keys, values, entries
console.log(Object.keys(user));   // ["name", "age"]
console.log(Object.values(user)); // ["John", 30]
console.log(Object.entries(user));// [["name","John"],["age",30]]
```

---

# 🔹 Object Destructuring

Destructuring allows easy **extraction of values** from an object.

```javascript
let person = { name: "John", age: 25, city: "NY" };

let { name, age } = person;
console.log(name); // John
console.log(age);  // 25
```

### Rename Variables

```javascript
let { name: fullName } = person;
console.log(fullName); // John
```

### Default Values

```javascript
let { gender = "Male" } = person;
console.log(gender); // Male
```

---

# 🔹 Nested Object Destructuring

```javascript
let user = {
  id: 1,
  profile: {
    username: "Alex",
    info: { age: 25, country: "USA" }
  }
};

const {
  profile: {
    info: { age, country }
  }
} = user;

console.log(age, country); // 25 "USA"
```

---

# 🔹 Spread and Rest Operators with Objects

### Spread `...` — Copy or Merge Objects

```javascript
let user = { name: "John", age: 25 };
let info = { city: "NY", country: "USA" };

let merged = { ...user, ...info };
console.log(merged); // {name:"John", age:25, city:"NY", country:"USA"}
```

### Rest `...` — Extract remaining properties

```javascript
let { name, ...details } = merged;
console.log(name);     // "John"
console.log(details);  // {age:25, city:"NY", country:"USA"}
```

---

# 🔹 Looping Through Objects

### 1️⃣ Using `for...in`

```javascript
let user = { name: "John", age: 30 };
for (let key in user) {
  console.log(key, user[key]);
}
```

### 2️⃣ Using `Object.entries()`

```javascript
Object.entries(user).forEach(([key, value]) => {
  console.log(key, value);
});
```

---

# 🔹 Object Comparison

Two objects are **never equal** (by reference).

```javascript
let a = { name: "John" };
let b = { name: "John" };

console.log(a === b); // false (different references)
```

✅ To compare contents:

```javascript
JSON.stringify(a) === JSON.stringify(b); // true
```

---

# 🔹 Object Cloning (Shallow vs Deep Copy)

### Shallow Copy (1-level)

```javascript
let clone1 = Object.assign({}, a);
let clone2 = { ...a };
```

### Deep Copy (nested objects)

```javascript
let deepClone = JSON.parse(JSON.stringify(a));
```

---

# 🧠 Advanced Object Concepts

### 1️⃣ Optional Chaining (`?.`)

```javascript
let user = { profile: { name: "John" } };
console.log(user?.profile?.name); // "John"
console.log(user?.address?.city); // undefined (no error)
```

---

### 2️⃣ Nullish Coalescing (`??`)

```javascript
let name = null;
console.log(name ?? "Guest"); // "Guest"
```

---

### 3️⃣ Object.freeze() vs Object.seal()

| Method     | Add | Remove | Modify | Description               |
| ---------- | --- | ------ | ------ | ------------------------- |
| `freeze()` | ❌   | ❌      | ❌      | Fully immutable           |
| `seal()`   | ❌   | ❌      | ✅      | Only modify existing keys |

---

# 💬 Interview Questions

### Q1. How to check if a property exists in an object?

```javascript
"name" in user;
user.hasOwnProperty("name");
Object.hasOwn(user, "name");
```

---

### Q2. What is the difference between `Object.freeze()` and `Object.seal()`?

> `freeze()` makes the object completely immutable,
> while `seal()` only prevents adding/removing properties.

---

### Q3. How do you clone an object?

> * Shallow copy → `Object.assign()` or spread `{...obj}`
> * Deep copy → `JSON.parse(JSON.stringify(obj))`

---

### Q4. What does `this` refer to inside an object method?

> `this` refers to the **object that owns the method**.

---

### Q5. Difference between dot and bracket notation?

| Dot Notation                 | Bracket Notation                  |
| ---------------------------- | --------------------------------- |
| `obj.key`                    | `obj["key"]`                      |
| Key must be valid identifier | Key can be dynamic or with spaces |

---

### Q6. How to iterate over object properties?

> Using `for...in`, `Object.keys()`, or `Object.entries()`.

---

### Q7. What are getter and setter methods?

```javascript
let user = {
  firstName: "John",
  lastName: "Doe",
  get fullName() {
    return this.firstName + " " + this.lastName;
  },
  set fullName(value) {
    [this.firstName, this.lastName] = value.split(" ");
  }
};

user.fullName = "Jane Smith";
console.log(user.fullName); // Jane Smith
```