# **Week 5 – Day 2: TypeScript – Type vs Interface, Object Types and Type Aliases**



Week 5 – Day 2

TypeScript



Yesterday we learned TypeScript fundamentals, primitive types, type inference and function typing.

Today we will learn how to define the structure of objects using **type aliases and interfaces**.

These concepts are especially important for SDETs because automation frameworks work with different types of data:

- User details
- Product information
- Order details
- API request payloads
- API response objects
- Test data

By the end of today's lesson, you should be able to create reusable TypeScript data structures for a Playwright automation framework.

## **1. Today's learning objectives**

1. Understand object types in TypeScript.
2. Understand type aliases.
3. Understand interfaces.
4. Learn the difference between `type` and `interface`.
5. Understand optional properties.
6. Understand readonly properties.
7. Learn interface extension.
8. Learn type intersections.
9. Create reusable e-commerce test data models.
10. Apply these concepts in Playwright examples.

## **2. What are object types in TypeScript?**

In JavaScript, objects store data in key-value pairs.

```
const user = {
    name: "Rahul",
    age: 25,
    isActive: true
};
```

In TypeScript, we can define the expected structure of an object.

```
const user: {
    name: string;
    age: number;
    isActive: boolean;
} = {
    name: "Rahul",
    age: 25,
    isActive: true
};
```

Here we define:

| Property | Type    |
| -------- | ------- |
| name     | string  |
| age      | number  |
| isActive | boolean |

If we provide the wrong type, TypeScript reports an error.

```
const user: {
    name: string;
    age: number;
} = {
    name: "Rahul",
    age: "25" // Error: string is not assignable to number
};
```

**Problem:** Defining the complete object structure repeatedly can make code lengthy.

To solve this, TypeScript provides `type` and `interface`.

## **3. What is a type alias?**

A type alias allows us to give a name to a type.

Syntax:

```
type TypeName = {
    propertyName: dataType;
};
```

### **Example: User type**

```
type User = {
    name: string;
    age: number;
    email: string;
};

const user1: User = {
    name: "Rahul",
    age: 25,
    email: "rahul@example.com"
};

const user2: User = {
    name: "Amit",
    age: 28,
    email: "amit@example.com"
};
```

Instead of writing the object structure every time, we can reuse `User`.

**How type aliases help**

**User type**

`name: string`

`age: number`

`email: string`

**user1**

Rahul

**user2**

Amit

Both objects follow the same User structure.

### **Real-world SDET example**

Suppose we are testing user registration.

```
type RegistrationData = {
    username: string;
    email: string;
    password: string;
    phoneNumber: string;
};

const validUser: RegistrationData = {
    username: "rahul123",
    email: "rahul@example.com",
    password: "Test@123",
    phoneNumber: "9876543210"
};
```

Now every registration test can reuse the same data structure.

## **4. What is an interface?**

An interface defines the expected structure of an object.

Syntax:

```
interface InterfaceName {
    propertyName: dataType;
}
```

### **Example**

```
interface Product {
    id: number;
    name: string;
    price: number;
    isAvailable: boolean;
}

const laptop: Product = {
    id: 101,
    name: "Laptop",
    price: 50000,
    isAvailable: true
};
```

The `Product` interface defines what properties a product object should have.

Another object can reuse the same interface:

```
const mobile: Product = {
    id: 102,
    name: "Mobile",
    price: 25000,
    isAvailable: true
};
```

### **Why use interfaces?**

Imagine writing automation tests for:

- Product listing.
- Product details.
- Add to cart.
- Checkout.
- Payment.

Many tests need the same product structure.

Instead of defining the structure separately, create one interface and reuse it.

## **5. Difference between type and interface**

This is an important TypeScript interview question.

Both can define object structures, and both support many common use cases.

### **Example using type**

```
type User = {
    name: string;
    age: number;
};
```

### **Example using interface**

```
interface User {
    name: string;
    age: number;
}
```

Both allow us to create objects with the same structure.

### **Key differences**

| Feature                   | type           | interface                                    |
| ------------------------- | -------------- | -------------------------------------------- |
| Object structure          | Yes            | Yes                                          |
| Primitive aliases         | Yes            | No, not directly as an interface declaration |
| Union types               | Yes            | No, not directly                             |
| Intersection types        | Yes, using `&` | Can extend combined types                    |
| Extending                 | Using `&`      | Using `extends`                              |
| Declaration merging       | No             | Yes                                          |
| Reusable object contracts | Yes            | Yes                                          |

### **A. Type supports union types**

A union allows a value to be one of multiple types.

```
type Status = "pending" | "success" | "failed";

let paymentStatus: Status = "success";

paymentStatus = "failed"; // Valid

paymentStatus = "completed"; // Error
```

This is useful when defining allowed states in an automation framework.

For example:

```
type OrderStatus =
    | "created"
    | "confirmed"
    | "shipped"
    | "delivered"
    | "cancelled";
```

### **B. Type supports primitive aliases**

```
type UserId = number;

type UserName = string;

let id: UserId = 101;

let name: UserName = "Rahul";
```

### **C. Interface supports declaration merging**

An interface can be declared more than once with the same name. TypeScript merges its members.

```
interface User {
    name: string;
}

interface User {
    age: number;
}

const user: User = {
    name: "Rahul",
    age: 25
};
```

Both declarations combine into one `User` interface.

A type alias cannot be redeclared in this way.

### **D. Extending an interface**

```
interface User {
    name: string;
    email: string;
}

interface Admin extends User {
    role: string;
    permissions: string[];
}

const admin: Admin = {
    name: "Rahul",
    email: "rahul@example.com",
    role: "Admin",
    permissions: ["READ", "WRITE"]
};
```

The `Admin` interface inherits all properties of `User` and adds its own properties.

### **E. Extending types using intersection**

```
type User = {
    name: string;
    email: string;
};

type Admin = User & {
    role: string;
    permissions: string[];
};

const admin: Admin = {
    name: "Rahul",
    email: "rahul@example.com",
    role: "Admin",
    permissions: ["READ", "WRITE"]
};
```

Here `&` combines the properties of both types.

**Interview recommendation**

- Use `interface` when defining object contracts that may be extended or implemented by classes.
- Use `type` when defining unions, intersections, primitives, tuples and other type combinations.
- Both are suitable for reusable object structures.

There is no universal rule that one is always better than the other.

## **6. Optional properties**

Sometimes an object does not need to contain every property.

For example, a user might have a phone number, but it is not mandatory.

Use `?` to define optional properties.

```
interface User {
    name: string;
    email: string;
    phone?: string;
}

const user1: User = {
    name: "Rahul",
    email: "rahul@example.com"
};

const user2: User = {
    name: "Amit",
    email: "amit@example.com",
    phone: "9876543210"
};
```

Both objects are valid.

### **Real-world SDET example**

Suppose a registration API accepts optional address information.

```
interface RegistrationData {
    username: string;
    email: string;
    password: string;
    address?: string;
}
```

Now we can test both:

- Registration without address.
- Registration with address.

This is useful for positive and negative test scenarios.

## **7. Readonly properties**

Sometimes we want a property to be assigned during object creation but not reassigned later.

Use `readonly`.

```
interface Product {
    readonly id: number;
    name: string;
    price: number;
}

const product: Product = {
    id: 101,
    name: "Laptop",
    price: 50000
};

product.name = "Gaming Laptop"; // Valid

product.price = 60000; // Valid

product.id = 102; // Error
```

Why?

Because `id` is declared as readonly.

### **SDET example**

An order ID should generally remain unchanged after an order object has been created.

```
interface Order {
    readonly orderId: string;
    amount: number;
    status: string;
}
```

**Important:** `readonly` provides compile-time protection against reassignment through that property. It does not automatically freeze an object at runtime.

## **8. Extending interfaces**

Let's understand interface inheritance in a practical way.

Suppose an e-commerce application has two types of users:

- Customer
- Admin

Both users have common properties.

Instead of duplicating them, define a base interface.

```
interface User {
    id: number;
    name: string;
    email: string;
}
```

Now create a customer interface.

```
interface Customer extends User {
    address: string;
    phone: string;
}
```

And an admin interface.

```
interface Admin extends User {
    role: string;
    permissions: string[];
}
```

Example objects:

```
const customer: Customer = {
    id: 101,
    name: "Rahul",
    email: "rahul@example.com",
    address: "Mumbai",
    phone: "9876543210"
};

const admin: Admin = {
    id: 102,
    name: "Amit",
    email: "amit@example.com",
    role: "Admin",
    permissions: ["READ", "WRITE"]
};
```

### **Visual understanding**

**User interface**

`id`, `name`, `email`

**Customer**

address, phone

**Admin**

role, permissions

## **9. Type intersection (&)**

An intersection combines multiple types into one.

Example:

```
type User = {
    name: string;
    email: string;
};

type Employee = {
    employeeId: number;
    department: string;
};

type Tester = User & Employee;

const tester: Tester = {
    name: "Rahul",
    email: "rahul@example.com",
    employeeId: 101,
    department: "QA"
};
```

The `Tester` type requires all four properties.

### **Difference between union and intersection**

\| Union `|` | Intersection `&` |\
\|---|---|\
\| One of the specified types | All combined requirements |\
\| `string \| number` | `User & Employee` |\
\| Value can be either type | Value must satisfy both types |

Example:

```
type Status = "success" | "failed";
```

A value can be either `"success"` or `"failed"`.

```
type ProductDetails = Product & {
    category: string;
};
```

An object must satisfy both the `Product` and additional category requirements.

## **10. Practical SDET example: Create e-commerce data models**

Now let's combine everything into a small test data model.

### **Step 1: Define the product interface**

```
interface Product {
    readonly productId: number;
    name: string;
    price: number;
    quantity: number;
    category?: string;
}
```

### **Step 2: Define the user interface**

```
interface User {
    userId: number;
    name: string;
    email: string;
    phone?: string;
}
```

### **Step 3: Define the order type**

```
type OrderStatus =
    | "created"
    | "confirmed"
    | "shipped"
    | "delivered"
    | "cancelled";

interface Order {
    readonly orderId: string;
    user: User;
    product: Product;
    status: OrderStatus;
    totalAmount: number;
}
```

### **Step 4: Create test data**

```
const testOrder: Order = {
    orderId: "ORD101",

    user: {
        userId: 1,
        name: "Rahul",
        email: "rahul@example.com"
    },

    product: {
        productId: 101,
        name: "Laptop",
        price: 50000,
        quantity: 2,
        category: "Electronics"
    },

    status: "confirmed",

    totalAmount: 100000
};

console.log(testOrder.orderId);
console.log(testOrder.totalAmount);
console.log(testOrder.status);
```

Output:

```
ORD101
100000
confirmed
```

### **Why is this useful for SDET?**

Imagine you are writing 50 e-commerce automation tests.

Instead of repeatedly defining product and order objects, you can reuse these interfaces and types.

Benefits:

- Consistent test data.
- Fewer accidental property mistakes.
- Better autocomplete.
- Easier framework maintenance.
- Clearer API request and response structures.

## **11. Playwright practical example**

Let's use a typed test data structure inside Playwright.

```
import { test, expect } from "@playwright/test";

interface LoginData {
    username: string;
    password: string;
    expectedMessage: string;
}

const validLogin: LoginData = {
    username: "testuser",
    password: "Test@123",
    expectedMessage: "Login successful"
};

test("should login successfully", async ({ page }) => {
    await page.goto("/login");

    await page.locator("#username").fill(validLogin.username);

    await page.locator("#password").fill(validLogin.password);

    await page.locator("#loginButton").click();

    await expect(
        page.locator(".success-message")
    ).toHaveText(validLogin.expectedMessage);
});
```

The interface ensures that our test data follows the expected structure.

For a real project, credentials should come from a secure test configuration or secret-management system rather than being committed to source control.

## **12. Common mistakes**

\| Mistake | Correct approach |\
\|---|---|\
\| Confusing type and interface | Understand their overlapping and unique features |\
\| Forgetting optional `?` | Use it for properties that may be absent |\
\| Changing readonly properties | Treat them as non-reassignable |\
\| Using `&` when you mean alternatives | Use `|` for union |\
\| Duplicating common object properties | Use interface extension |\
\| Assuming TypeScript checks runtime API data | Add runtime validation when needed |

## **13. Interview questions and answers**

**Q1. What is a type alias in TypeScript?**

A type alias gives a name to an existing type. It can define object structures, primitive aliases, unions, intersections and more.

**Q2. What is an interface?**

An interface defines a contract describing the properties and their types that an object or class should provide.

**Q3. What is the difference between type and interface?**

Both can define object structures. Type aliases support unions, intersections and primitive aliases. Interfaces support declaration merging and can be extended using `extends`.

**Q4. Can an interface extend another interface?**

Yes. We use the `extends` keyword to inherit properties from another interface.

**Q5. What is an optional property?**

An optional property is a property that does not have to be provided when creating an object. We define it using `?`.

**Q6. What is a readonly property?**

A readonly property cannot be reassigned after the object has been initialized, according to TypeScript's compile-time checks.

**Q7. What is the difference between union and intersection?**

Union (`|`) allows a value to satisfy one of multiple types. Intersection (`&`) combines requirements so a value must satisfy all the combined types.

**Q8. Can we use interfaces in Playwright?**

Yes. We commonly use interfaces to define test data, API request payloads, response structures and reusable fixture data.

## **14. Coding assignments – solved**

### **Assignment 1: Create a Student interface**

Requirements:

- studentId: number
- name: string
- email: string
- phone: optional string

**Solution:**

```
interface Student {
    studentId: number;
    name: string;
    email: string;
    phone?: string;
}

const student: Student = {
    studentId: 101,
    name: "Rahul",
    email: "rahul@example.com"
};

console.log(student);
```

### **Assignment 2: Create a Product type**

Requirements:

- productId: readonly number
- productName: string
- price: number
- quantity: number

**Solution:**

```
type Product = {
    readonly productId: number;
    productName: string;
    price: number;
    quantity: number;
};

const product: Product = {
    productId: 101,
    productName: "Laptop",
    price: 50000,
    quantity: 2
};

console.log(product.productName);
```

### **Assignment 3: Create an Admin interface extending User**

**Solution:**

```
interface User {
    id: number;
    name: string;
}

interface Admin extends User {
    role: string;
}

const admin: Admin = {
    id: 101,
    name: "Rahul",
    role: "Admin"
};

console.log(admin);
```

### **Assignment 4: Create a union type for payment status**

Requirements:

Allowed values:

- pending
- success
- failed

**Solution:**

```
type PaymentStatus =
    | "pending"
    | "success"
    | "failed";

function checkPayment(status: PaymentStatus): void {
    console.log(`Payment status: ${status}`);
}

checkPayment("success");
checkPayment("pending");

// checkPayment("completed"); // Type error
```

Output:

```
Payment status: success
Payment status: pending
```

### **Assignment 5: Combine two types using intersection**

Requirements:

Create a Tester using:

- User: name, email.
- Employee: employeeId, department.

**Solution:**

```
type User = {
    name: string;
    email: string;
};

type Employee = {
    employeeId: number;
    department: string;
};

type Tester = User & Employee;

const tester: Tester = {
    name: "Rahul",
    email: "rahul@example.com",
    employeeId: 101,
    department: "Automation QA"
};

console.log(tester);
```

### **Assignment 6: Create an Order interface**

Requirements:

- orderId: readonly string
- customerName: string
- amount: number
- status: union type of pending, confirmed or cancelled

**Solution:**

```
type OrderStatus =
    | "pending"
    | "confirmed"
    | "cancelled";

interface Order {
    readonly orderId: string;
    customerName: string;
    amount: number;
    status: OrderStatus;
}

const order: Order = {
    orderId: "ORD101",
    customerName: "Rahul",
    amount: 5000,
    status: "confirmed"
};

console.log(order);
```

## **15. Quick revision notes**

| Concept             | Syntax                   | Meaning                         |
| ------------------- | ------------------------ | ------------------------------- |
| Type alias          | `type User = {}`         | Creates a reusable type         |
| Interface           | `interface User {}`      | Defines an object contract      |
| Optional property   | `phone?: string`         | Property may be absent          |
| Readonly            | `readonly id: number`    | Prevents reassignment           |
| Interface extension | `extends`                | Inherits interface properties   |
| Union               | `string \\| number`      | One of multiple types           |
| Intersection        | `User & Employee`        | Combines type requirements      |
| Declaration merging | Repeated interface names | Combines interface declarations |

## **16. Knowledge assessment**

Try these five questions.

**Week 5 Day 2 Quiz**

0/5 answered

**1. Which feature is supported by type aliases but not directly by interface declarations?**

Object properties

Optional properties

Union types

String properties

**2. Which keyword is used to inherit another interface?**

implements

extends

super

inherit

**3. What does the question mark mean in phone?: string?**

Property is required

Property is optional

Property is readonly

Property is a number

**4. What does the & operator represent in TypeScript types?**

Union

Optional property

Intersection

Type inference

**5. Can an interface be declared more than once with the same name?**

No, never

Yes, declarations can merge

Only inside a class

Only with any

Submit answers

## **17. Completion checklist**

- Understand object types.
- Understand type aliases.
- Understand interfaces.
- Explain type vs interface in an interview.
- Understand optional properties.
- Understand readonly properties.
- Use interface extension.
- Understand union and intersection.
- Create e-commerce test data models.
- Complete all six coding assignments.
- Complete the knowledge assessment.

## **Next lesson – Week 5 Day 3**

**TypeScript – Union Types, Intersection Types, Literal Types and Type Narrowing**

We will cover:

1. Union types in depth.
2. Intersection types in practical examples.
3. Literal types.
4. Type narrowing.
5. `typeof` and `in` operators.
6. Discriminated unions.
7. Real-world API response handling.
8. Playwright automation examples.

**Practical target:** Handle different API response states safely using TypeScript, without relying on `any`.
