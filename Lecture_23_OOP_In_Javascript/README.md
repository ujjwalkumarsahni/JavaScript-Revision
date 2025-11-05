# 🧱 Object-Oriented Programming (OOP) in JavaScript

---

## 📘 Introduction

### 🔹 What is Object-Oriented Programming (OOP)?

**Object-Oriented Programming (OOP)** is a programming paradigm that organizes code into **objects**,  
which combine **data (properties)** and **behavior (methods)**.

In JavaScript, almost everything is an object — arrays, functions, and even other objects are derived from the **Object prototype**.

---

## 🧩 Why Use OOP?

- Promotes **code reusability** through inheritance  
- Improves **modularity** and **maintainability**  
- Makes complex applications **easier to understand**  
- Helps model **real-world entities** (User, Car, Product, etc.)

---

## 🔹 Core Concepts of OOP in JavaScript

---

# 1️⃣ Classes and Objects

### 🧩 Definition

- A **class** is a **blueprint** for creating objects.
- An **object** is an **instance** of a class — it holds specific data and methods.

---

### 🧩 Example

```javascript
// Class Declaration
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  // Method
  greet() {
    console.log(`Hello, my name is ${this.name} and I'm ${this.age} years old.`);
  }
}

// Creating an object (instance)
const person1 = new Person("Alice", 25);
person1.greet(); // Output: Hello, my name is Alice and I'm 25 years old.
````

---

### ✅ Benefits

* Organizes code into logical structures
* Simplifies object creation
* Encourages code reuse

### ⚠️ Challenges

* Can lead to complex inheritance chains
* Requires understanding of `this` context

### 💡 Best Practices

* Use **meaningful class names**
* Keep class methods **focused and small**
* Prefer **composition over inheritance** for flexibility

---

# 2️⃣ Prototypes and Prototype Chain

### 🧩 Definition

JavaScript uses **prototypal inheritance** — every object has a hidden internal property `[[Prototype]]`,
which refers to another object (its prototype).

If a property/method isn’t found on an object, JS looks up the **prototype chain**.

---

### 🧩 Example

```javascript
function Animal(name) {
  this.name = name;
}

Animal.prototype.speak = function() {
  console.log(`${this.name} makes a noise.`);
};

const dog = new Animal("Buddy");
dog.speak(); // Buddy makes a noise.
```

Even if `speak()` isn’t defined directly on `dog`, JS finds it in `Animal.prototype`.

---

### ✅ Benefits

* Saves memory (shared methods)
* Enables inheritance before ES6 classes

### ⚠️ Challenges

* Prototype chains can become confusing
* Harder debugging due to implicit behavior

### 💡 Best Practices

* Use `Object.create()` for clean inheritance
* Avoid modifying built-in prototypes (like `Array.prototype`)

---

# 3️⃣ Inheritance

### 🧩 Definition

**Inheritance** allows one class to **extend another**,
so the child class inherits properties and methods from the parent.

---

### 🧩 Example

```javascript
class Animal {
  constructor(name) {
    this.name = name;
  }

  speak() {
    console.log(`${this.name} makes a noise.`);
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name); // Calls parent constructor
    this.breed = breed;
  }

  speak() {
    console.log(`${this.name} barks.`);
  }
}

const dog1 = new Dog("Rocky", "Labrador");
dog1.speak(); // Rocky barks.
```

---

### ✅ Benefits

* Encourages **code reuse**
* Simplifies **hierarchical relationships**
* Enables method overriding for customization

### ⚠️ Challenges

* Deep inheritance chains become fragile
* Harder to refactor in large systems

### 💡 Best Practices

* Use inheritance **only when there’s a true “is-a” relationship**
* Prefer **composition** when sharing behavior among unrelated objects

---

# 4️⃣ Encapsulation

### 🧩 Definition

**Encapsulation** means **hiding internal details** and **exposing only necessary functionality**.
This prevents direct modification of object properties from outside.

---

### 🧩 Example (Private Fields)

```javascript
class BankAccount {
  #balance = 0; // private property

  deposit(amount) {
    if (amount > 0) this.#balance += amount;
  }

  getBalance() {
    return this.#balance;
  }
}

const account = new BankAccount();
account.deposit(500);
console.log(account.getBalance()); // 500
console.log(account.#balance); // ❌ Error: Private field '#balance' must be declared
```

---

### ✅ Benefits

* Protects object integrity
* Prevents unintended access/modification
* Promotes maintainable code

### ⚠️ Challenges

* Limited support for older browsers (private fields `#`)
* Can increase verbosity

### 💡 Best Practices

* Always use **getter/setter methods**
* Use **private fields (`#`)** or closures for hidden state
* Keep **public APIs minimal**

---

# 5️⃣ Polymorphism

### 🧩 Definition

**Polymorphism** means “many forms.”
It allows **different classes** to define methods with the **same name**,
but with **different behaviors**.

---

### 🧩 Example

```javascript
class Shape {
  area() {
    return 0;
  }
}

class Circle extends Shape {
  constructor(radius) {
    super();
    this.radius = radius;
  }

  area() {
    return Math.PI * this.radius ** 2;
  }
}

class Rectangle extends Shape {
  constructor(width, height) {
    super();
    this.width = width;
    this.height = height;
  }

  area() {
    return this.width * this.height;
  }
}

const shapes = [new Circle(3), new Rectangle(4, 5)];

shapes.forEach(shape => console.log(shape.area()));
// 28.27, 20
```

---

### ✅ Benefits

* Enables flexible and dynamic behavior
* Simplifies interface design
* Makes code extensible without modification

### ⚠️ Challenges

* Requires careful design to avoid confusion
* Can obscure logic if overused

### 💡 Best Practices

* Keep method names consistent across subclasses
* Use abstract base classes for shared contracts

---

# 6️⃣ `this` Keyword in OOP

### 🧩 Definition

`this` refers to the **object that is executing the function**.

---

### 🧩 Example

```javascript
class Car {
  constructor(model) {
    this.model = model;
  }

  showModel() {
    console.log(this.model);
  }
}

const myCar = new Car("Tesla");
myCar.showModel(); // Tesla
```

But in callbacks, `this` may behave differently:

```javascript
const car = {
  model: "BMW",
  showModel() {
    setTimeout(function() {
      console.log(this.model); // undefined (this = window/global)
    }, 1000);
  },
};

car.showModel();
```

✅ Fix: Use arrow functions (they don’t bind their own `this`):

```javascript
setTimeout(() => console.log(this.model), 1000);
```

---

# 7️⃣ Object Composition (Alternative to Inheritance)

### 🧩 Definition

Instead of inheriting, you **compose** objects by combining small, reusable functions (mixins).

---

### 🧩 Example

```javascript
const canEat = {
  eat() {
    console.log(`${this.name} is eating.`);
  },
};

const canWalk = {
  walk() {
    console.log(`${this.name} is walking.`);
  },
};

function createPerson(name) {
  return Object.assign({ name }, canEat, canWalk);
}

const person = createPerson("Alice");
person.eat(); // Alice is eating.
```

---

### ✅ Benefits

* Avoids complex inheritance chains
* Increases flexibility and reusability
* Encourages modular design

---

# 🧾 Summary Table

| Concept            | Description                          | Example                             |
| ------------------ | ------------------------------------ | ----------------------------------- |
| **Class & Object** | Blueprint and instance               | `class Person {}`                   |
| **Prototype**      | Object inheritance mechanism         | `Animal.prototype.speak()`          |
| **Inheritance**    | Reuse behavior from another class    | `class Dog extends Animal`          |
| **Encapsulation**  | Hide internal details                | `#balance`, `getBalance()`          |
| **Polymorphism**   | Same method name, different behavior | `shape.area()`                      |
| **Composition**    | Combine functionalities              | `Object.assign({}, mixin1, mixin2)` |

---


