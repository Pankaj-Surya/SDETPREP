# **Week 5 – Day 3: TypeScript Classes, Constructors, Access Modifiers and Inheritance**



Week 5 – Day 3

TypeScript and OOP



Today's lesson follows your updated Week 5 roadmap. We will focus on **classes and object-oriented programming**, not union types and type narrowing.

The goal is to learn how to create reusable, strongly typed classes for automation frameworks and implement `User` and `Admin` classes using inheritance.

## **1. Today's learning objectives**

By the end of this lesson, you should understand:

1. What classes and objects are.
2. How constructors initialize objects.
3. Access modifiers: `public`, `private` and `protected`.
4. The `readonly` modifier.
5. Inheritance using `extends`.
6. Parent constructors and `super()`.
7. Method overriding.
8. How to implement `User` and `Admin` classes in TypeScript.

## **2. Today's 60-minute schedule**

| Time        | Topic                                         |
| ----------- | --------------------------------------------- |
| 11:00–11:10 | Classes, objects and constructors             |
| 11:10–11:25 | Access modifiers and practical implementation |
| 11:25–11:40 | Inheritance, `super()` and method overriding  |
| 11:40–12:00 | Coding assignment and revision                |

## **3. What is a class in TypeScript?**

A **class is a blueprint for creating objects**.

A class defines:

- Properties – data an object stores.
- Methods – actions an object can perform.
- Constructor – initializes an object when it is created.

Consider an e-commerce application. Every user has a name, email and login functionality.

Instead of creating separate objects manually, we can create a reusable `User` class.

### **JavaScript example**

```
class User {
    constructor(name, email) {
        this.name = name;
        this.email = email;
    }

    login() {
        console.log(`${this.name} logged in`);
    }
}

const user1 = new User("Rahul", "rahul@example.com");

user1.login();
```

Output:

```
Rahul logged in
```

### **TypeScript example**

```
class User {
    name: string;
    email: string;

    constructor(name: string, email: string) {
        this.name = name;
        this.email = email;
    }

    login(): void {
        console.log(`${this.name} logged in`);
    }
}

const user1 = new User("Rahul", "rahul@example.com");

user1.login();
```

The main difference is that TypeScript allows us to define property types, parameter types and return types.

## **4. What is a constructor?**

A constructor is a special method that executes automatically when we create an object using `new`.

Its main purpose is to initialize object properties.

```
class Product {
    productName: string;
    price: number;

    constructor(productName: string, price: number) {
        this.productName = productName;
        this.price = price;
    }

    displayProduct(): void {
        console.log(`${this.productName}: ₹${this.price}`);
    }
}

const product = new Product("Laptop", 50000);

product.displayProduct();
```

Output:

```
Laptop: ₹50000
```

**How it works:**

1. `new Product()` creates a new object.
2. The constructor executes automatically.
3. `this.productName` stores the supplied product name.
4. `this.price` stores the supplied price.
5. The object can use the `displayProduct()` method.

### **Constructor syntax**

```
constructor(parameters) {
    // Initialize properties
}
```

Important points:

- A class can have only one constructor implementation.
- A constructor does not have an explicit return type.
- It executes when an instance is created using `new`.
- If no constructor is defined, TypeScript provides a default constructor.

### **Shortcut: Parameter properties**

TypeScript provides a shorter way to declare and initialize properties directly through constructor parameters.

```
class User {
    constructor(
        public name: string,
        public email: string
    ) {}

    login(): void {
        console.log(`${this.name} logged in`);
    }
}

const user = new User("Rahul", "rahul@example.com");

user.login();
```

Here, `public name` and `public email` automatically declare and initialize class properties.

This is called a **parameter property**.

## **5. Access modifiers in TypeScript**

Access modifiers control where class properties and methods can be accessed.

TypeScript provides three main access modifiers:

1. `public`
2. `private`
3. `protected`

### **A. public**

A `public` property can be accessed from anywhere.

It is also the default access level if no modifier is specified.

```
class User {
    public name: string;

    constructor(name: string) {
        this.name = name;
    }
}

const user = new User("Rahul");

console.log(user.name);
```

Output:

```
Rahul
```

The property is accessible outside the class.

### **B. private**

A `private` property can only be accessed inside the class where it is declared.

```
class User {
    public name: string;
    private password: string;

    constructor(name: string, password: string) {
        this.name = name;
        this.password = password;
    }

    login(): void {
        console.log(`${this.name} logged in`);
    }
}

const user = new User("Rahul", "secret123");

console.log(user.name); // Valid

// console.log(user.password); // TypeScript error
```

Why use `private`?

Suppose a user has a password. We generally do not want other parts of the application to access it directly.

We can provide a controlled method instead.

```
class User {
    private password: string;

    constructor(password: string) {
        this.password = password;
    }

    verifyPassword(input: string): boolean {
        return this.password === input;
    }
}

const user = new User("secret123");

console.log(user.verifyPassword("secret123"));
```

Output:

```
true
```

The password is private, but the class exposes a controlled way to verify it.

### **C. protected**

A `protected` property can be accessed:

- Inside its own class.
- Inside classes that inherit from it.

It cannot be accessed directly from an external object.

```
class User {
    protected name: string;

    constructor(name: string) {
        this.name = name;
    }
}

class Admin extends User {
    displayName(): void {
        console.log(this.name);
    }
}

const admin = new Admin("Rahul");

admin.displayName();

// console.log(admin.name); // TypeScript error
```

The `Admin` class can access `name` because it inherits from `User`.

### **Access modifier comparison**

| Modifier  | Inside class | Child class | Outside class |
| --------- | ------------ | ----------- | ------------- |
| public    | Yes          | Yes         | Yes           |
| private   | Yes          | No          | No            |
| protected | Yes          | Yes         | No            |

**Easy interview memory trick**

- `public` – accessible everywhere.
- `private` – accessible only inside its declaring class.
- `protected` – accessible inside its class and subclasses.

**Important distinction:** TypeScript's `private` and `protected` modifiers provide compile-time access restrictions. JavaScript's native `#privateField` syntax provides runtime-enforced private fields. We will focus on TypeScript modifiers in this lesson.

## **6. readonly modifier**

`readonly` prevents a property from being reassigned after initialization.

Example:

```
class User {
    readonly userId: number;
    name: string;

    constructor(userId: number, name: string) {
        this.userId = userId;
        this.name = name;
    }
}

const user = new User(101, "Rahul");

user.name = "Amit"; // Valid

// user.userId = 102; // Error
```

Why is this useful?

In an application, a user ID or order ID should generally not change after the object has been created.

`readonly` provides compile-time protection against reassignment.

## **7. What is inheritance?**

Inheritance allows one class to reuse properties and methods from another class.

Consider an e-commerce application:

- Every user has a name and email.
- A customer can place orders.
- An admin can manage users.

Instead of repeating common properties in every class, we can create a parent `User` class.

Then create `Customer` and `Admin` classes that inherit from it.

### **Inheritance syntax**

```
class ChildClass extends ParentClass {
    // Additional properties and methods
}
```

### **Visual understanding**

**Parent class: User**

`name`, `email`, `login()`

Inheritance using extends

**Customer**

`placeOrder()`

**Admin**

`manageUsers()`

Both child classes inherit the common properties and methods of `User`.

## **8. Understanding extends and super()**

Let's implement inheritance with code.

### **Parent class**

```
class User {
    name: string;
    email: string;

    constructor(name: string, email: string) {
        this.name = name;
        this.email = email;
    }

    login(): void {
        console.log(`${this.name} logged in`);
    }
}
```

### **Child class**

```
class Admin extends User {
    role: string;

    constructor(name: string, email: string, role: string) {
        super(name, email);
        this.role = role;
    }

    manageUsers(): void {
        console.log(`${this.name} can manage users`);
    }
}
```

### **Create an Admin object**

```
const admin = new Admin(
    "Rahul",
    "rahul@example.com",
    "Super Admin"
);

admin.login();
admin.manageUsers();

console.log(admin.role);
```

Output:

```
Rahul logged in
Rahul can manage users
Super Admin
```

### **What does super() do?**

`super()` calls the parent class constructor.

In our example:

```
super(name, email);
```

It initializes the inherited properties from the `User` class.

Important rule:

In a child class constructor, `super()` must execute before accessing `this`.

## **9. Method overriding**

Method overriding happens when a child class provides its own implementation of a method inherited from the parent class.

Example:

```
class User {
    login(): void {
        console.log("User login");
    }
}

class Admin extends User {
    override login(): void {
        console.log("Admin login with additional security");
    }
}

const user = new User();
const admin = new Admin();

user.login();
admin.login();
```

Output:

```
User login
Admin login with additional security
```

The `Admin` class overrides the parent implementation.

### **What is the override keyword?**

The `override` keyword explicitly indicates that a method is intended to override a parent class member.

It helps TypeScript detect mistakes, such as misspelling the method name.

For example:

```
class Admin extends User {
    override loginn(): void {
        console.log("Admin login");
    }
}
```

TypeScript reports an error because `loginn()` does not override a method in the parent class.

To enforce this checking consistently, enable `noImplicitOverride` in `tsconfig.json`.

## **10. Complete practical: Implement User and Admin classes**

Now let's combine today's concepts into one example.

**Requirement:**

Create a `User` class with:

- User ID
- Name
- Email
- Private password
- Login method
- Password verification method

Create an `Admin` class that inherits from `User` with:

- Admin role
- User management functionality
- Overridden login method

### **Complete solution**

```
class User {
    readonly userId: number;
    protected name: string;
    public email: string;
    private password: string;

    constructor(
        userId: number,
        name: string,
        email: string,
        password: string
    ) {
        this.userId = userId;
        this.name = name;
        this.email = email;
        this.password = password;
    }

    login(): void {
        console.log(`${this.name} logged in`);
    }

    verifyPassword(input: string): boolean {
        return this.password === input;
    }
}

class Admin extends User {
    public role: string;

    constructor(
        userId: number,
        name: string,
        email: string,
        password: string,
        role: string
    ) {
        super(userId, name, email, password);
        this.role = role;
    }

    override login(): void {
        console.log(
            `${this.name} logged in with admin access`
        );
    }

    manageUsers(): void {
        console.log(`${this.name} can manage users`);
    }
}

// Create normal user
const user = new User(
    101,
    "Rahul",
    "rahul@example.com",
    "user123"
);

// Create admin
const admin = new Admin(
    102,
    "Amit",
    "amit@example.com",
    "admin123",
    "Super Admin"
);

user.login();

console.log(user.verifyPassword("user123"));

admin.login();
admin.manageUsers();

console.log(admin.role);
console.log(admin.email);
```

Output:

```
Rahul logged in
true
Amit logged in with admin access
Amit can manage users
Super Admin
amit@example.com
```

### **Understand the design**

| Property / Method  | Modifier  | Reason                           |
| ------------------ | --------- | -------------------------------- |
| `userId`           | readonly  | ID should not be reassigned      |
| `name`             | protected | Child class needs access         |
| `email`            | public    | Accessible outside the class     |
| `password`         | private   | Should not be directly exposed   |
| `login()`          | public    | Users can invoke login           |
| `verifyPassword()` | public    | Controlled password verification |
| `manageUsers()`    | public    | Admin-specific functionality     |

Notice that `Admin` reuses the common user functionality instead of implementing everything again.

This is the main benefit of inheritance.

## **11. Real-world SDET application**

How do these concepts help in automation frameworks?

Imagine you are building a Playwright framework for an e-commerce application.

You might have:

- A base user class.
- An admin user class.
- A customer user class.
- Reusable login functionality.
- Role-specific actions.

A simplified framework design could look like this:

```
                User
                 |
       ---------------------
       |                   |
    Customer              Admin
       |                   |
   placeOrder()        manageUsers()
   viewOrders()        manageProducts()
```

A test could create an admin user and reuse its methods:

```
const admin = new Admin(
    102,
    "Amit",
    "amit@example.com",
    "admin123",
    "Super Admin"
);

admin.login();
admin.manageUsers();
```

In a real Playwright framework, authentication would interact with the application through a page object or API helper. The class above demonstrates the TypeScript design, not a complete login automation implementation.

### **Suggested framework folder structure**

```
tests/
    login.spec.ts
    admin.spec.ts

src/
    models/
        User.ts
        Admin.ts

    pages/
        LoginPage.ts
        AdminPage.ts

    test-data/
        users.ts
```

The important distinction:

- **Models:** Represent data and domain behavior.
- **Page objects:** Represent application pages and UI interactions.
- **Tests:** Verify application behavior.

Avoid putting every responsibility into one large class.

## **12. Common interview mistakes**

| Mistake                                             | Correct understanding                                        |
| --------------------------------------------------- | ------------------------------------------------------------ |
| Class and object are the same                       | Class is a blueprint; object is an instance                  |
| Constructor is called manually                      | It executes when creating an instance with `new`             |
| Private properties are accessible in child classes  | TypeScript `private` is not accessible in subclasses         |
| Protected properties are accessible everywhere      | They are accessible inside the class and subclasses          |
| `super()` creates the child object                  | It calls the parent constructor                              |
| Inheritance requires rewriting parent methods       | Child classes inherit accessible methods                     |
| Overriding means overloading                        | Overriding replaces inherited behavior                       |
| `readonly` means the object is completely immutable | It prevents reassignment of that property through TypeScript |

## **13. Interview questions and answers**

**Q1. What is a class in TypeScript?**

A class is a blueprint for creating objects. It defines properties, methods and a constructor to initialize objects.

**Q2. What is a constructor?**

A constructor is a special method that executes automatically when an object is created using `new`. It initializes the object's properties.

**Q3. What are access modifiers in TypeScript?**

TypeScript provides `public`, `private` and `protected` access modifiers to control where class members can be accessed.

**Q4. What is the difference between private and protected?**

A private member can only be accessed inside its declaring class. A protected member can be accessed inside its class and its subclasses.

**Q5. What is inheritance?**

Inheritance allows one class to reuse properties and methods from another class using the `extends` keyword.

**Q6. What is the purpose of super()?**

`super()` calls the parent class constructor and initializes inherited properties. It must be called before accessing `this` in a derived class constructor.

**Q7. What is method overriding?**

Method overriding occurs when a child class provides a different implementation of a method inherited from its parent class.

**Q8. What is the difference between readonly and private?**

`readonly` prevents reassignment after initialization, while `private` restricts access to the declaring class.

**Q9. Can we create an object of an abstract class?**

No. An abstract class cannot be instantiated directly. It is intended to be extended by other classes. We will cover abstraction in Day 4.

**Q10. Why is inheritance useful in automation frameworks?**

It helps reuse common functionality, reduce duplication and organize related classes. However, composition is often preferable when classes do not have a genuine parent-child relationship.

## **14. Coding assignments – solved**

### **Assignment 1: Create an Employee class**

**Requirements:**

- Employee ID.
- Employee name.
- Salary.
- Constructor to initialize properties.
- Method to display employee details.

**Solution:**

```
class Employee {
    constructor(
        public employeeId: number,
        public name: string,
        public salary: number
    ) {}

    displayDetails(): void {
        console.log(
            `${this.employeeId} - ${this.name} - ${this.salary}`
        );
    }
}

const employee = new Employee(101, "Rahul", 50000);

employee.displayDetails();
```

Output:

```
101 - Rahul - 50000
```

### **Assignment 2: Demonstrate private and protected**

**Requirements:**

- Create a parent class `Account`.
- Make account number protected.
- Make balance private.
- Provide a method to display the balance.
- Create a child class `SavingsAccount`.

**Solution:**

```
class Account {
    protected accountNumber: string;
    private balance: number;

    constructor(accountNumber: string, balance: number) {
        this.accountNumber = accountNumber;
        this.balance = balance;
    }

    displayBalance(): void {
        console.log(`Balance: ${this.balance}`);
    }
}

class SavingsAccount extends Account {
    displayAccount(): void {
        console.log(`Account: ${this.accountNumber}`);
    }
}

const account = new SavingsAccount("ACC101", 50000);

account.displayAccount();
account.displayBalance();
```

Output:

```
Account: ACC101
Balance: 50000
```

### **Assignment 3: Implement User and Admin inheritance**

**Requirements:**

- User has name and email.
- User has a login method.
- Admin inherits User.
- Admin has a manageProducts method.

**Solution:**

```
class User {
    constructor(
        public name: string,
        public email: string
    ) {}

    login(): void {
        console.log(`${this.name} logged in`);
    }
}

class Admin extends User {
    manageProducts(): void {
        console.log(`${this.name} manages products`);
    }
}

const admin = new Admin(
    "Rahul",
    "rahul@example.com"
);

admin.login();
admin.manageProducts();
```

Output:

```
Rahul logged in
Rahul manages products
```

### **Assignment 4: Demonstrate method overriding**

**Requirements:**

- Parent class has a `calculateDiscount()` method.
- Admin class overrides the method with a different discount.

**Solution:**

```
class Customer {
    calculateDiscount(price: number): number {
        return price * 0.05;
    }
}

class PremiumCustomer extends Customer {
    override calculateDiscount(price: number): number {
        return price * 0.15;
    }
}

const customer = new Customer();
const premium = new PremiumCustomer();

console.log(customer.calculateDiscount(1000));
console.log(premium.calculateDiscount(1000));
```

Output:

```
50
150
```

### **Assignment 5: Create a readonly order ID**

**Requirements:**

- Create an `Order` class.
- Order ID should be readonly.
- Amount should be changeable.
- Create a method to display order details.

**Solution:**

```
class Order {
    constructor(
        public readonly orderId: string,
        public amount: number
    ) {}

    displayOrder(): void {
        console.log(
            `Order: ${this.orderId}, Amount: ${this.amount}`
        );
    }
}

const order = new Order("ORD101", 5000);

order.amount = 6000;

order.displayOrder();

// order.orderId = "ORD102"; // TypeScript error
```

Output:

```
Order: ORD101, Amount: 6000
```

### **Assignment 6: Build a small payment account hierarchy**

**Requirements:**

- Create a base `PaymentAccount` class.
- Store account holder and balance.
- Keep balance private.
- Implement a deposit method.
- Create a `PremiumPaymentAccount` child class.
- Add a method to display premium account details.

**Solution:**

```
class PaymentAccount {
    private balance: number;

    constructor(
        public accountHolder: string,
        initialBalance: number
    ) {
        this.balance = initialBalance;
    }

    deposit(amount: number): void {
        if (amount <= 0) {
            throw new Error("Deposit must be positive");
        }

        this.balance += amount;
    }

    getBalance(): number {
        return this.balance;
    }
}

class PremiumPaymentAccount extends PaymentAccount {
    constructor(
        accountHolder: string,
        initialBalance: number,
        public rewardPoints: number
    ) {
        super(accountHolder, initialBalance);
    }

    displayDetails(): void {
        console.log(`Account holder: ${this.accountHolder}`);
        console.log(`Reward points: ${this.rewardPoints}`);
        console.log(`Balance: ${this.getBalance()}`);
    }
}

const account = new PremiumPaymentAccount(
    "Rahul",
    10000,
    500
);

account.deposit(2000);
account.displayDetails();
```

Output:

```
Account holder: Rahul
Reward points: 500
Balance: 12000
```

Notice that the child class cannot directly access `balance` because it is private. It uses the parent's public `getBalance()` method.

## **15. Quick revision notes**

| Concept     | Meaning                     | Syntax                     |
| ----------- | --------------------------- | -------------------------- |
| Class       | Blueprint for objects       | `class User {}`            |
| Object      | Instance of a class         | `new User()`               |
| Constructor | Initializes object          | `constructor()`            |
| Public      | Accessible everywhere       | `public name: string`      |
| Private     | Only inside declaring class | `private password: string` |
| Protected   | Class and subclasses        | `protected name: string`   |
| Readonly    | Prevents reassignment       | `readonly id: number`      |
| Inheritance | Reuses parent functionality | `extends`                  |
| Super       | Calls parent constructor    | `super()`                  |
| Override    | Replaces inherited method   | `override login()`         |

## **16. Knowledge assessment**

Try these five interview-style questions.

**Week 5 Day 3 Quiz**

0/5 answered

**1. What is a constructor used for?**

Destroying objects

Initializing object properties

Creating interfaces

Compiling TypeScript

**2. Which access modifier allows access inside a parent class and its child classes?**

public

private

protected

readonly

**3. Which keyword is used for class inheritance?**

implements

extends

inherits

super

**4. What must a child constructor do before accessing this?**

Call return

Call super()

Call override

Call private

**5. What is method overriding?**

Creating a new object

Changing a variable type

Providing a child class implementation of an inherited method

Making a property private

Submit answers

## **17. Completion checklist**

- Understand classes and objects.
- Create constructors.
- Use parameter properties.
- Understand `public`, `private` and `protected`.
- Understand `readonly`.
- Implement inheritance using `extends`.
- Understand `super()`.
- Implement method overriding.
- Build User and Admin classes.
- Complete all six coding assignments.
- Complete the knowledge assessment.

## **Next lesson – Week 5 Day 4**

**TypeScript OOP – Encapsulation, Abstraction, Polymorphism and Composition**

We will cover:

1. Encapsulation with real-world examples.
2. Abstraction using abstract classes.
3. Polymorphism and method overriding.
4. Composition vs inheritance.
5. Interface-based design.
6. Build a payment-method example using Credit Card, UPI and Net Banking.
7. Apply OOP principles to reusable automation framework design.

**Practical target:** Build a payment processing design that supports multiple payment methods without putting all payment logic into one large class.
