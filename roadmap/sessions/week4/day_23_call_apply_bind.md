# **Week 4 – Day 6: JavaScript&#x20;**`this`**, call(), apply(), bind() and Prototypes**



Week 4 – Day 6

JavaScript Advanced



Today's focus is understanding how JavaScript decides the value of `this`, how to control it using `call()`, `apply()` and `bind()`, and how objects inherit properties through prototypes.

These concepts are important when building reusable JavaScript utilities, automation frameworks, API clients and Playwright test helpers.

## **1. Today's 60-minute schedule**

| Time        | Topic                                 |
| ----------- | ------------------------------------- |
| 11:00–11:10 | Theory: `this`, arrow functions       |
| 11:10–11:25 | Practical: call, apply, bind          |
| 11:25–11:40 | Prototypes, classes and SDET examples |
| 11:40–12:00 | Coding assignments and revision       |

## **2. What is&#x20;**`this`**&#x20;in JavaScript?**

`this` is a special keyword that refers to the object associated with the current function call.

**Important interview point:** In a regular JavaScript function, the value of `this` is determined by how the function is called, not where the function is defined.

Let's understand with an example.

```
const user = {
    name: "Rahul",

    greet: function () {
        console.log(this.name);
    }
};

user.greet();
```

Output:

```
Rahul
```

Why?

- `greet()` is called using `user.greet()`.
- Therefore, `this` refers to `user`.
- `this.name` becomes `user.name`.

### **Different ways&#x20;**`this`**&#x20;behaves**

**Case 1: Object method**

```
const user = {
    name: "Rahul",

    greet() {
        console.log(this.name);
    }
};

user.greet();
```

Output:

```
Rahul
```

**Case 2: Standalone regular function**

```
"use strict";

function greet() {
    console.log(this);
}

greet();
```

Output:

```
undefined
```

In strict mode, a standalone regular function call has `this` equal to `undefined`.

**Case 3: Constructor function**

```
function User(name) {
    this.name = name;
}

const user1 = new User("Rahul");

console.log(user1.name);
```

Output:

```
Rahul
```

When a function is called with `new`, JavaScript creates a new object and binds `this` to that object.

### **Quick summary**

| Function call            | Value of `this`      |
| ------------------------ | -------------------- |
| `user.greet()`           | `user`               |
| `greet()` in strict mode | `undefined`          |
| `new User()`             | Newly created object |
| `greet.call(user)`       | `user`               |

Note: Global and module-level behavior can differ between browsers, Node.js and ES modules. Avoid depending on implicit global `this`.

## **3. Regular functions vs Arrow functions**

This is one of the most frequently asked JavaScript interview topics.

### **Regular function**

A regular function gets its `this` value from its invocation.

```
const user = {
    name: "Rahul",

    greet: function () {
        console.log(this.name);
    }
};

user.greet();
```

Output:

```
Rahul
```

### **Arrow function**

Arrow functions do not have their own `this`.

They inherit `this` from their surrounding lexical scope.

```
const user = {
    name: "Rahul",

    greet: () => {
        console.log(this.name);
    }
};

user.greet();
```

Output: It will not print `"Rahul"`.

Why?

- The arrow function does not create its own `this`.
- It uses `this` from the surrounding scope.
- It does not automatically refer to the `user` object.

**Interview rule:** Avoid arrow functions for object methods when you need `this` to refer to the object.

### **A practical example: callback problem**

Suppose we have a test helper:

```
const testRunner = {
    testName: "Login Test",

    run() {
        console.log(this.testName);
    }
};

setTimeout(testRunner.run, 1000);
```

Expected output might be `Login Test`, but that is not guaranteed. The method has been passed as a standalone callback, so its original object context is lost. In strict mode, `this` will be `undefined`.

We can fix it using an arrow callback:

```
setTimeout(() => testRunner.run(), 1000);
```

Or using `bind()`:

```
setTimeout(testRunner.run.bind(testRunner), 1000);
```

Both preserve the intended object context.

## **4. call(), apply() and bind()**

These three methods allow us to explicitly control the `this` value of a regular function.

Let's use one common example.

```
function introduce(city, country) {
    console.log(
        `${this.name} lives in ${city}, ${country}`
    );
}

const user = {
    name: "Rahul"
};
```

### **A. call()**

`call()` invokes the function immediately and accepts arguments individually.

```
introduce.call(user, "Mumbai", "India");
```

Output:

```
Rahul lives in Mumbai, India
```

Syntax:

```
functionName.call(thisValue, arg1, arg2);
```

### **B. apply()**

`apply()` also invokes the function immediately, but arguments are passed as an array (or array-like object).

```
introduce.apply(user, ["Mumbai", "India"]);
```

Output:

```
Rahul lives in Mumbai, India
```

Syntax:

```
functionName.apply(thisValue, [arg1, arg2]);
```

### **C. bind()**

`bind()` does not invoke the function immediately.

It returns a new function with the specified `this` value.

```
const userIntro = introduce.bind(
    user,
    "Mumbai",
    "India"
);

userIntro();
```

Output:

```
Rahul lives in Mumbai, India
```

Syntax:

```
const newFunction = functionName.bind(thisValue);
```

### **Difference between call, apply and bind**

| Feature             | call()          | apply()         | bind()       |
| ------------------- | --------------- | --------------- | ------------ |
| Invokes immediately | Yes             | Yes             | No           |
| Controls `this`     | Yes             | Yes             | Yes          |
| Arguments           | Individually    | Array           | Individually |
| Returns             | Function result | Function result | New function |

**Easy way to remember**

- `call` → Call now with individual arguments.
- `apply` → Apply now with an array of arguments.
- `bind` → Bind now, execute later.

### **Practical SDET example**

Suppose we have a reusable test logger.

```
const logger = {
    prefix: "[PLAYWRIGHT]",

    log(message) {
        console.log(`${this.prefix} ${message}`);
    }
};

const logTest = logger.log.bind(logger);

logTest("Login test started");
logTest("Login test completed");
```

Output:

```
[PLAYWRIGHT] Login test started
[PLAYWRIGHT] Login test completed
```

This is useful when passing object methods as callbacks to other functions.

**One advanced point:** If a bound function is called with `new`, the newly constructed object becomes `this`; the `thisArg` supplied to `bind()` is ignored for that constructor call.

## **5. What are prototypes in JavaScript?**

JavaScript uses prototype-based inheritance.

Every ordinary object has an internal prototype reference, which connects it to another object from which it can inherit properties and methods.

Let's understand with an example.

```
const user = {
    name: "Rahul"
};

console.log(user.toString());
```

Output:

```
[object Object]
```

But we never created `toString()` inside our `user` object.

Where did it come from?

It is inherited through the prototype chain from `Object.prototype`.

### **How prototype inheritance works**

## **Prototype chain**

**user object**

name: "Rahul"

Prototype lookup

**Object.prototype**

toString(), hasOwnProperty(), etc.

**null**

End of prototype chain

When JavaScript looks for a property:

1. It first checks the object itself.
2. If not found, it checks the object's prototype.
3. It continues searching up the prototype chain.
4. If the property is not found, it returns `undefined`.

### **Inspecting a prototype**

Use `Object.getPrototypeOf()`:

```
const user = {
    name: "Rahul"
};

console.log(Object.getPrototypeOf(user) === Object.prototype);
```

Output:

```
true
```

Prefer `Object.getPrototypeOf()` for inspecting prototypes rather than using the legacy `__proto__` property.

### **Creating an object with a prototype**

We can use `Object.create()`.

```
const userMethods = {
    greet() {
        console.log(`Hello ${this.name}`);
    }
};

const user = Object.create(userMethods);

user.name = "Rahul";

user.greet();
```

Output:

```
Hello Rahul
```

Here:

- `userMethods` is the prototype of `user`.
- `greet()` is inherited from `userMethods`.
- `name` is an own property of `user`.

## **6. Constructor functions and prototypes**

Before ES6 classes, JavaScript developers commonly used constructor functions.

```
function User(name, role) {
    this.name = name;
    this.role = role;
}

User.prototype.getDetails = function () {
    return `${this.name} - ${this.role}`;
};

const user1 = new User("Rahul", "Tester");
const user2 = new User("Amit", "Developer");

console.log(user1.getDetails());
console.log(user2.getDetails());
```

Output:

```
Rahul - Tester
Amit - Developer
```

Why put `getDetails()` on the prototype?

Because both objects can share the same method instead of each object getting its own separate copy.

**Memory concept**

**User.prototype**

`getDetails()`

**user1**

`name: Rahul`

`role: Tester`

**user2**

`name: Amit`

`role: Developer`

Both instances inherit the shared getDetails() method.

## **7. JavaScript classes**

ES6 introduced the `class` syntax to make object creation and inheritance easier to read.

Classes are built on JavaScript's prototype-based inheritance model.

### **Basic class**

```
class User {
    constructor(name, role) {
        this.name = name;
        this.role = role;
    }

    getDetails() {
        return `${this.name} - ${this.role}`;
    }
}

const user = new User("Rahul", "Tester");

console.log(user.getDetails());
```

Output:

```
Rahul - Tester
```

Explanation:

- `class User` defines a class.
- `constructor()` initializes the object.
- `this.name` stores the instance property.
- `getDetails()` defines a method shared through the prototype.
- `new User()` creates an instance.

### **Inheritance using extends and super**

Suppose we have a base `User` class and a specialized `Admin` class.

```
class User {
    constructor(name) {
        this.name = name;
    }

    login() {
        console.log(`${this.name} logged in`);
    }
}

class Admin extends User {
    constructor(name, permissions) {
        super(name);
        this.permissions = permissions;
    }

    manageUsers() {
        console.log(
            `${this.name} can manage users`
        );
    }
}

const admin = new Admin("Rahul", "ALL");

admin.login();
admin.manageUsers();
```

Output:

```
Rahul logged in
Rahul can manage users
```

Important concepts:

| Keyword         | Meaning                             |
| --------------- | ----------------------------------- |
| `extends`       | Creates inheritance between classes |
| `super()`       | Calls the parent class constructor  |
| `this`          | Refers to the current instance      |
| `constructor()` | Initializes an instance             |

In a derived class constructor, you must call `super()` before accessing `this`.

### **Important interview point**

Class methods are not automatically bound to their instance.

```
class User {
    constructor(name) {
        this.name = name;
    }

    greet() {
        console.log(this.name);
    }
}

const user = new User("Rahul");

const greetUser = user.greet;

greetUser(); // undefined in this strict-mode class method context
```

Fix:

```
const greetUser = user.greet.bind(user);

greetUser();
```

Output:

```
Rahul
```

## **8. Real-world SDET application: reusable API client**

Let's combine classes and `this` in a simple reusable API client.

```
class ApiClient {
    constructor(baseUrl) {
        this.baseUrl = baseUrl;
    }

    async getUsers() {
        const response = await fetch(
            `${this.baseUrl}/users`
        );

        if (!response.ok) {
            throw new Error("Failed to fetch users");
        }

        return response.json();
    }
}

const apiClient = new ApiClient(
    "https://api.example.com"
);

// In a real test, await the method and assert the response.
const users = await apiClient.getUsers();

console.log(users);
```

What is happening?

1. The class stores a reusable base URL.
2. `getUsers()` uses `this.baseUrl`.
3. The same client can be reused across multiple tests.
4. Errors are propagated to the calling test.

In Playwright, you could use a similar class as a reusable API helper, while using Playwright's `APIRequestContext` for requests:

```
class UserApi {
    constructor(request) {
        this.request = request;
    }

    async getUsers() {
        const response = await this.request.get("/users");

        if (!response.ok()) {
            throw new Error("Get users API failed");
        }

        return await response.json();
    }
}
```

Example usage inside a Playwright test:

```
import { test, expect } from "@playwright/test";

test("should fetch users", async ({ request }) => {
    const userApi = new UserApi(request);

    const users = await userApi.getUsers();

    expect(Array.isArray(users)).toBeTruthy();
});
```

The `request` fixture should be configured with an appropriate `baseURL` in the Playwright configuration or supplied as a complete URL.

## **9. Common interview mistakes**

| Mistake                                          | Correct understanding                   |
| ------------------------------------------------ | --------------------------------------- |
| `this` always refers to the current object       | It depends on the function invocation   |
| Arrow functions have their own `this`            | They inherit lexical `this`             |
| `bind()` invokes immediately                     | It returns a new function               |
| `call()` and `apply()` are identical             | Their argument formats differ           |
| Every object has all methods directly            | Some methods are inherited              |
| Classes are completely different from prototypes | Classes use prototype-based inheritance |
| Class methods are automatically bound            | They are not                            |

## **10. Coding assignments – solved**

### **Assignment 1: Predict the output of&#x20;**`this`

**Question:** What is the output?

```
const product = {
    name: "Laptop",

    showName() {
        console.log(this.name);
    }
};

product.showName();
```

**Solution:**

```
Laptop
```

**Explanation:** The function is called using `product.showName()`, so `this` refers to `product`.

### **Assignment 2: Use call() and apply()**

**Question:** Create a function that calculates the final product price using an object's price and discount.

**Solution:**

```
function calculatePrice(discount) {
    return this.price - discount;
}

const product = {
    price: 1000
};

console.log(calculatePrice.call(product, 100));
console.log(calculatePrice.apply(product, [200]));
```

Output:

```
900
800
```

### **Assignment 3: Use bind()**

**Question:** Create a function that remembers the user object even when called separately.

**Solution:**

```
const user = {
    name: "Rahul",

    greet() {
        console.log(`Hello ${this.name}`);
    }
};

const greetUser = user.greet.bind(user);

greetUser();
```

Output:

```
Hello Rahul
```

### **Assignment 4: Create an object using Object.create()**

**Question:** Create a `Vehicle` object with a `start()` method. Create a `car` object that inherits that method.

**Solution:**

```
const vehicle = {
    start() {
        console.log(`${this.name} started`);
    }
};

const car = Object.create(vehicle);

car.name = "BMW";

car.start();

console.log(
    Object.getPrototypeOf(car) === vehicle
);
```

Output:

```
BMW started
true
```

### **Assignment 5: Create a class and subclass**

**Question:** Create a `TestUser` class with a name and a `runTest()` method. Create an `AdminUser` subclass with an additional `role` property.

**Solution:**

```
class TestUser {
    constructor(name) {
        this.name = name;
    }

    runTest() {
        console.log(`${this.name} is running tests`);
    }
}

class AdminUser extends TestUser {
    constructor(name, role) {
        super(name);
        this.role = role;
    }

    showRole() {
        console.log(`Role: ${this.role}`);
    }
}

const admin = new AdminUser("Rahul", "Admin");

admin.runTest();
admin.showRole();
```

Output:

```
Rahul is running tests
Role: Admin
```

### **Assignment 6: Fix the detached method callback**

**Question:** Fix the following code so it prints the correct test name.

```
const test = {
    name: "Checkout Test",

    run() {
        console.log(this.name);
    }
};

const execute = test.run;

execute();
```

**Solution using bind():**

```
const execute = test.run.bind(test);

execute();
```

Output:

```
Checkout Test
```

**Alternative using an arrow function:**

```
const execute = () => test.run();

execute();
```

Both approaches preserve the intended context.

## **11. Interview questions and answers**

**Q1. What is&#x20;**`this`**&#x20;in JavaScript?**

`this` is a special keyword that refers to the execution context associated with a function call. In regular functions, its value depends on how the function is invoked.

**Q2. What is the difference between regular and arrow functions?**

Regular functions have their own `this`, determined by the call-site. Arrow functions do not have their own `this`; they inherit it from the surrounding lexical scope.

**Q3. What is the difference between call(), apply() and bind()?**

All three can explicitly set `this`. `call()` accepts individual arguments, `apply()` accepts an array of arguments, and `bind()` returns a new function for later execution.

**Q4. What is a prototype in JavaScript?**

A prototype is an object from which another object can inherit properties and methods. JavaScript searches the prototype chain when a property is not found directly on an object.

**Q5. What is prototype inheritance?**

It is JavaScript's mechanism of allowing objects to inherit properties and methods from other objects through the prototype chain.

**Q6. What is the difference between a class and a constructor function?**

Both can be used to create objects and support inheritance. ES6 classes provide cleaner syntax and stricter semantics, while JavaScript still uses prototypes underneath.

**Q7. Why do we use&#x20;**`super()`**?**

`super()` calls the parent class constructor from a child class constructor. It allows the child to initialize inherited properties.

**Q8. Why can a detached method lose its&#x20;**`this`**&#x20;context?**

Because calling a method separately from its object removes the original receiver. We can preserve the context using `bind()` or an arrow callback.

## **12. Quick revision notes**

| Concept           | Remember                                    |
| ----------------- | ------------------------------------------- |
| `this`            | Depends on how a regular function is called |
| Arrow function    | Lexical `this`                              |
| `call()`          | Immediate invocation, individual arguments  |
| `apply()`         | Immediate invocation, array of arguments    |
| `bind()`          | Returns a new bound function                |
| Prototype         | Object inheritance mechanism                |
| Prototype chain   | Lookup path for inherited properties        |
| `Object.create()` | Creates object with a specified prototype   |
| Class             | Cleaner syntax over prototype inheritance   |
| `extends`         | Inherits from a parent class                |
| `super()`         | Calls parent constructor                    |

## **13. Knowledge assessment**

Try these five questions before checking your understanding.

**Week 4 Day 6 Quiz**

0/5 answered

**1. What determines \`this\` in a regular JavaScript function?**

Where the function is defined

How the function is called

The function name

The return type

**2. Which function inherits \`this\` from its surrounding scope?**

Regular function

Constructor function

Arrow function

Generator function

**3. Which method returns a new function instead of invoking immediately?**

call()

apply()

bind()

Both call() and apply()

**4. Where does JavaScript look when an object does not have a requested property?**

Only global scope

Prototype chain

Call stack

Event loop

**5. Which keyword calls the parent class constructor?**

extends

this

prototype

super

Submit answers

## **14. Today's completion checklist**

- Understand `this` in regular functions.
- Understand lexical `this` in arrow functions.
- Use `call()`, `apply()` and `bind()`.
- Understand prototype inheritance.
- Create objects using `Object.create()`.
- Create classes using constructors and methods.
- Understand `extends` and `super()`.
- Solve the six coding assignments.
- Complete the knowledge assessment.

## **Next lesson: Week 4 – Day 7**

**JavaScript Advanced – Weekly Assessment**

We will revise and assess the complete Week 4 syllabus:

1. Call Stack and Event Loop.
2. Microtasks and Macrotasks.
3. Promises and Promise chaining.
4. Async/Await and error handling.
5. Promise.all, allSettled, race and any.
6. Sequential vs Parallel execution.
7. `this`, call, apply, bind and prototypes.
8. Practical coding: reusable retry, timeout and async utility functions.

**Week 4 deliverable:** Build reusable asynchronous JavaScript utilities that can later be applied in Playwright API and UI automation frameworks.
