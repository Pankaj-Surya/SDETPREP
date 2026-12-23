# **Week 5 Day 6 – Type Narrowing,&#x20;**`keyof`**,&#x20;**`typeof`**, Enums, Strict Mode and tsconfig**



Week 5

Day 6 of 6



**Today's goal:** Learn how to handle different data types safely, inspect object types, configure TypeScript strict mode and build a typed API response validator.

**Practical outcome:** Build a reusable API response validator that checks API data before using it in automation tests.

This is the final lesson of Week 5. After this, we will move to Playwright UI automation.

## **1. Today's 60-minute schedule**

| Time        | Topic                                    |
| ----------- | ---------------------------------------- |
| 11:00–11:10 | Type narrowing, `keyof`, `typeof`, enums |
| 11:10–11:25 | Strict mode and tsconfig                 |
| 11:25–11:40 | SDET practical implementation            |
| 11:40–12:00 | Coding assignments and revision          |

# **Part 1 – Type Narrowing**

## **2. What is Type Narrowing?**

**Definition:** Type narrowing is a TypeScript feature that helps reduce a variable's possible types based on conditions or checks.

In simple words:

When a variable can contain multiple types, TypeScript helps us identify which type it currently holds before using it.

### **Example: Without type narrowing**

Suppose a function accepts either a string or a number.

```typescript
function printValue(value: string | number) {
  console.log(value.toUpperCase());
}
```

This produces an error because `toUpperCase()` is available on strings, not numbers.

We need to check the type first.

### **Solution: Using typeof**

```typescript

function printValue(value: string | number): void {

  if (typeof value === "string") {
    console.log(value.toUpperCase());
  } else {
    console.log(value.toFixed(2));
  }

}

printValue("playwright");
printValue(1500);

```

**Output:**

```plaintext
PLAYWRIGHT
1500.00
```

### **Understand the logic**

```plaintext
             value
               |
       string OR number
               |
        typeof check
               |
        +------+------+
        |             |
      string        number
        |             |
  toUpperCase()    toFixed()
```

TypeScript understands that:

- Inside the first block, `value` is a string.
- Inside the `else` block, `value` is a number.

This is type narrowing.

## **3. Type Narrowing using&#x20;**`typeof`

The `typeof` operator checks the runtime type of a value.

Common results:

| JavaScript value | `typeof` result |
| ---------------- | --------------- |
| `"Hello"`        | `"string"`      |
| `100`            | `"number"`      |
| `true`           | `"boolean"`     |
| `undefined`      | `"undefined"`   |
| `10n`            | `"bigint"`      |
| `Symbol()`       | `"symbol"`      |
| `function(){}`   | `"function"`    |
| `{}`             | `"object"`      |

### **E-commerce example**

An API may return a discount value as either a number or a string.

```typescript

function calculateDiscount(
  discount: number | string
): number {

  if (typeof discount === "string") {
    return Number(discount);
  }

  return discount;
}

console.log(calculateDiscount(20));
console.log(calculateDiscount("15"));

```

**Output:**

```plaintext
20
15
```

**SDET application:** API responses and test data may contain different types. Type narrowing helps handle those values safely.

## **4. Type Narrowing using&#x20;**`instanceof`

**Definition:** `instanceof` checks whether an object belongs to a particular class or constructor's prototype chain.

### **Example**

```typescript

class CreditCard {
  pay(): void {
    console.log("Paying using Credit Card");
  }
}

class UPI {
  pay(): void {
    console.log("Paying using UPI");
  }
}

function processPayment(
  payment: CreditCard | UPI
): void {

  if (payment instanceof CreditCard) {
    console.log("Credit Card selected");
    payment.pay();
  } else {
    console.log("UPI selected");
    payment.pay();
  }
}

processPayment(new CreditCard());
processPayment(new UPI());

```

**Output:**

```plaintext
Credit Card selected
Paying using Credit Card
UPI selected
Paying using UPI
```

### **When should we use it?**

Use `instanceof` when you need to distinguish between class instances.

Remember:

- `typeof` is useful for primitive values.
- `instanceof` is useful for class instances.

## **5. Type Narrowing using&#x20;**`in`

The `in` operator checks whether a property exists in an object.

### **Example: User and Admin**

```typescript

interface User {
  name: string;
  email: string;
}

interface Admin {
  name: string;
  permissions: string[];
}

function displayUser(user: User | Admin): void {

  if ("permissions" in user) {
    console.log("Admin permissions:", user.permissions);
  } else {
    console.log("User email:", user.email);
  }

}

displayUser({
  name: "Rahul",
  email: "rahul@example.com"
});

displayUser({
  name: "Amit",
  permissions: ["READ", "WRITE"]
});

```

**Output:**

```plaintext
User email: rahul@example.com
Admin permissions: [ 'READ', 'WRITE' ]
```

TypeScript understands the object type based on the property check.

## **6. Custom Type Guards**

**Definition:** A custom type guard is a function that checks whether a value belongs to a particular type and communicates the result to TypeScript using a type predicate.

The syntax is:

```typescript
function isUser(value: unknown): value is User
```

The `value is User` part tells TypeScript that when the function returns `true`, the value can be treated as a `User`.

### **Example**

```typescript

interface User {
  id: number;
  name: string;
  email: string;
}

function isUser(value: unknown): value is User {

  if (typeof value !== "object" || value === null) {
    return false;
  }

  const user = value as Record<string, unknown>;

  return (
    typeof user.id === "number" &&
    typeof user.name === "string" &&
    typeof user.email === "string"
  );
}

const apiData: unknown = {
  id: 1,
  name: "Rahul",
  email: "rahul@example.com"
};

if (isUser(apiData)) {
  console.log(apiData.name);
  console.log(apiData.email);
} else {
  console.log("Invalid user response");
}

```

**Output:**

```plaintext
Rahul
rahul@example.com
```

### **Why is&#x20;**`unknown`**&#x20;used instead of&#x20;**`any`**?**

| `any`                              | `unknown`                         |
| ---------------------------------- | --------------------------------- |
| Allows operations without checking | Requires type checking before use |
| Weakens type safety                | Preserves type safety             |
| Can hide mistakes                  | Encourages validation             |

**Interview point:** When handling external API data, `unknown` is generally safer than `any` because the data must be checked before being used.

# **Part 2 –&#x20;**`keyof`**&#x20;and&#x20;**`typeof`

## **7. What is&#x20;**`keyof`**?**

**Definition:** `keyof` is a TypeScript operator that creates a union of the property names of an object type.

In simple words:

It gives us all the available keys of an object as a type.

### **Example**

```typescript

interface User {
  id: number;
  name: string;
  email: string;
}

type UserKeys = keyof User;

```

The resulting type is:

```typescript
type UserKeys = "id" | "name" | "email";
```

You can use this type to restrict which property can be accessed.

### **Practical example**

```typescript

interface Product {
  id: number;
  name: string;
  price: number;
}

function getProperty<T, K extends keyof T>(
  object: T,
  key: K
): T[K] {
  return object[key];
}

const product: Product = {
  id: 101,
  name: "Laptop",
  price: 50000
};

console.log(getProperty(product, "name"));
console.log(getProperty(product, "price"));

```

**Output:**

```plaintext
Laptop
50000
```

This would produce a TypeScript error:

```typescript
getProperty(product, "quantity");
```

Because `quantity` is not a key of `Product`.

### **SDET application**

You can use `keyof` to create reusable test-data utilities that only allow valid property names.

## **8. What is&#x20;**`typeof`**&#x20;in TypeScript?**

You have already seen JavaScript's runtime `typeof` operator.

TypeScript also uses `typeof` in a type position to obtain the type of an existing variable or value.

### **Example**

```typescript

const user = {
  id: 1,
  name: "Rahul",
  email: "rahul@example.com"
};

type User = typeof user;

```

TypeScript infers:

```typescript
type User = {
  id: number;
  name: string;
  email: string;
};
```

Now we can reuse this type.

```typescript

const user1: User = {
  id: 2,
  name: "Amit",
  email: "amit@example.com"
};

```

### **Difference between&#x20;**`keyof`**&#x20;and&#x20;**`typeof`

| `keyof`                            | `typeof`                  |
| ---------------------------------- | ------------------------- |
| Extracts keys from a type          | Gets the type of a value  |
| Produces a union of property names | Produces the value's type |
| `keyof User`                       | `typeof user`             |

### **Combining&#x20;**`typeof`**&#x20;and&#x20;**`keyof`

This is a useful TypeScript pattern.

```typescript

const paymentStatus = {
  PENDING: "PENDING",
  SUCCESS: "SUCCESS",
  FAILED: "FAILED"
} as const;

type PaymentStatus = keyof typeof paymentStatus;

const status: PaymentStatus = "SUCCESS";

```

Here:

- `typeof paymentStatus` obtains the object's type.
- `keyof` extracts its property names.
- The resulting type is `"PENDING" | "SUCCESS" | "FAILED"`.

# **Part 3 – Enums**

## **9. What are Enums?**

**Definition:** Enums allow us to define a set of named constants.

In simple words:

Instead of repeatedly writing fixed strings or numbers, we can define a set of allowed values.

### **Example: Payment status**

```typescript

enum PaymentStatus {
  PENDING,
  SUCCESS,
  FAILED
}

const status: PaymentStatus = PaymentStatus.SUCCESS;

console.log(status);

```

**Output:**

```plaintext
1
```

By default, numeric enums start at `0`.

| Enum member | Default value |
| ----------- | ------------- |
| PENDING     | 0             |
| SUCCESS     | 1             |
| FAILED      | 2             |

### **10. String enums**

For API testing, string values are often easier to read and align with backend response values.

```typescript

enum OrderStatus {
  PENDING = "PENDING",
  CONFIRMED = "CONFIRMED",
  SHIPPED = "SHIPPED",
  DELIVERED = "DELIVERED",
  CANCELLED = "CANCELLED"
}

const orderStatus: OrderStatus = OrderStatus.CONFIRMED;

console.log(orderStatus);

```

**Output:**

```plaintext
CONFIRMED
```

### **E-commerce example**

An order can have one of the following statuses:

```plaintext
PENDING
   |
   v
CONFIRMED
   |
   v
SHIPPED
   |
   v
DELIVERED
```

It may also be cancelled according to business rules.

Using an enum makes it easier to avoid accidental values such as `"DELIVERD"`.

### **11. Are enums always necessary?**

No. A string literal union is often a simpler alternative.

```typescript

type PaymentStatus =
  | "PENDING"
  | "SUCCESS"
  | "FAILED";

const status: PaymentStatus = "SUCCESS";

```

**Enum vs string union**

| Enum                                          | String union                      |
| --------------------------------------------- | --------------------------------- |
| Defines named constants                       | Defines allowed literal values    |
| Can generate JavaScript runtime code          | Usually exists only at type level |
| Useful when named enum members are convenient | Lightweight for API status values |
| Supports numeric and string members           | Supports literal types            |

**Interview point:** Both are useful. For simple API status values, string literal unions are often a good lightweight choice. Use enums when their named-member behavior is useful to the application.

# **Part 4 – TypeScript Strict Mode**

## **12. What is Strict Mode?**

**Definition:** Strict mode enables stronger type-checking rules in TypeScript to catch potential errors during development.

In simple words:

Strict mode makes TypeScript more careful about types and helps prevent common programming mistakes.

### **Example without strict checking**

Consider this function:

```typescript
function greet(name) {
  return "Hello " + name;
}
```

If strict checking is disabled, TypeScript may allow the implicit `any` parameter.

With `noImplicitAny` enabled, TypeScript reports an error because the parameter type is missing.

### **Correct implementation**

```typescript
function greet(name: string): string {
  return "Hello " + name;
}

console.log(greet("Rahul"));
```

### **Important strict settings**

| Setting                        | Purpose                                                      |
| ------------------------------ | ------------------------------------------------------------ |
| `strict`                       | Enables the strict family of checks                          |
| `noImplicitAny`                | Reports parameters or variables that implicitly become `any` |
| `strictNullChecks`             | Requires handling `null` and `undefined` safely              |
| `strictFunctionTypes`          | Applies stricter function parameter type checking            |
| `strictPropertyInitialization` | Checks that class properties are initialized                 |
| `noImplicitThis`               | Reports `this` expressions with an implicit `any` type       |

### **Example: strictNullChecks**

```typescript

function getUserName(name: string | null): string {

  if (name === null) {
    return "Guest";
  }

  return name.toUpperCase();
}

console.log(getUserName("Rahul"));
console.log(getUserName(null));

```

**Output:**

```plaintext
RAHUL
Guest
```

The null check ensures that `toUpperCase()` is called only when the value is a string.

**Interview point**

Enabling `"strict": true` is a good default for TypeScript projects because it catches many potential type-related errors during development rather than allowing them to reach runtime.

# **Part 5 – tsconfig.json**

## **13. What is tsconfig.json?**

**Definition:** `tsconfig.json` is the configuration file for a TypeScript project. It defines compiler options and specifies how TypeScript should compile and check the project.

In simple words:

It tells TypeScript how your project should be compiled.

### **Example tsconfig.json**

```json

{
  "compilerOptions": {
    "target": "ES2022",
    "module": "CommonJS",
    "moduleResolution": "Node",
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules", "dist"]
}

```

### **Important configuration options**

| Option             | Meaning                                      |
| ------------------ | -------------------------------------------- |
| `target`           | JavaScript version generated by the compiler |
| `module`           | Module system used for generated JavaScript  |
| `moduleResolution` | How imported modules are resolved            |
| `strict`           | Enables strict type checking                 |
| `noImplicitAny`    | Prevents implicit any                        |
| `strictNullChecks` | Checks null and undefined                    |
| `esModuleInterop`  | Improves compatibility with CommonJS modules |
| `skipLibCheck`     | Skips type checking of declaration files     |
| `outDir`           | Output directory for compiled JavaScript     |
| `rootDir`          | Root directory of source files               |
| `include`          | Files included in compilation                |
| `exclude`          | Files excluded from compilation              |

**Important:** The example is a learning configuration for a conventional TypeScript project. Playwright's own TypeScript setup can use a different module configuration depending on whether the project uses CommonJS or ESM.

### **Useful TypeScript commands**

```bash
# Initialize TypeScript configuration
npx tsc --init

# Compile TypeScript files
npx tsc

# Check types without generating JavaScript
npx tsc --noEmit

# Compile continuously when files change
npx tsc --watch
```

For an SDET, `npx tsc --noEmit` is especially useful in CI/CD because it checks types without producing build output.

# **Part 6 – Practical SDET implementation**

## **14. Build a typed API response validator**

This is today's main practical exercise.

Imagine your e-commerce application has a product API:

`GET /api/products/101`

Expected response:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 50000,
  "inStock": true
}
```

We want to validate that the API response contains the expected properties and types.

### **Step 1 – Create the Product interface**

```typescript

interface Product {
  id: number;
  name: string;
  price: number;
  inStock: boolean;
}

```

### **Step 2 – Create a custom type guard**

```typescript

function isProduct(data: unknown): data is Product {

  if (typeof data !== "object" || data === null) {
    return false;
  }

  const product = data as Record<string, unknown>;

  return (
    typeof product.id === "number" &&
    typeof product.name === "string" &&
    typeof product.price === "number" &&
    typeof product.inStock === "boolean"
  );
}

```

### **Step 3 – Validate API data**

```typescript

const validProduct: unknown = {
  id: 101,
  name: "Laptop",
  price: 50000,
  inStock: true
};

const invalidProduct: unknown = {
  id: "101",
  name: "Laptop",
  price: 50000,
  inStock: true
};

if (isProduct(validProduct)) {
  console.log("Valid product:", validProduct.name);
} else {
  console.log("Invalid product response");
}

if (isProduct(invalidProduct)) {
  console.log("Valid product:", invalidProduct.name);
} else {
  console.log("Invalid product response");
}

```

**Output:**

```plaintext
Valid product: Laptop
Invalid product response
```

### **Step 4 – Improve validation using a reusable function**

```typescript

function validateResponse<T>(
  data: unknown,
  validator: (value: unknown) => value is T
): T {

  if (!validator(data)) {
    throw new Error("Invalid API response");
  }

  return data;
}

const product = validateResponse(
  validProduct,
  isProduct
);

console.log(product.name);
console.log(product.price);

```

**Output:**

```plaintext
Laptop
50000
```

### **Understand the design**

```plaintext
         API Response
              |
              v
            unknown
              |
              v
      validateResponse()
              |
              v
        isProduct()
              |
        +-----+-----+
        |           |
      Valid       Invalid
        |           |
        v           v
     Product      Error
        |
        v
  Strongly typed data
```

This combines multiple TypeScript concepts:

| Concept    | Application                         |
| ---------- | ----------------------------------- |
| Interface  | Defines Product structure           |
| `unknown`  | Represents untrusted API data       |
| `typeof`   | Checks property types               |
| Type guard | Confirms data matches Product       |
| Generics   | Makes validator reusable            |
| `T`        | Preserves the validated return type |

### **Step 5 – Use it in a Playwright API test**

```typescript

import { test, expect } from "@playwright/test";

test("Validate product API response", async ({ request }) => {

  const response = await request.get("/api/products/101");

  expect(response.status()).toBe(200);

  const responseData: unknown = await response.json();

  const product = validateResponse(
    responseData,
    isProduct
  );

  expect(product.id).toBe(101);
  expect(product.name).toBe("Laptop");
  expect(product.price).toBeGreaterThan(0);
  expect(product.inStock).toBe(true);
});

```

**Why is this useful?**

- You don't blindly trust API response data.
- You validate the response structure.
- You get strongly typed data after validation.
- You can reuse the validator for other API models.

**Important distinction:** This custom validator checks the fields and types we defined. It does not automatically validate every business rule, such as whether a price is positive. Those checks should be added separately to the validator or the test assertions.

# **Part 7 – Coding assignments with complete solutions**

## **Assignment 1 – Use type narrowing**

**Question:** Create a function that accepts `string | number` and returns the string length or the number multiplied by two.

**Solution:**

```typescript

function processValue(value: string | number): number {

  if (typeof value === "string") {
    return value.length;
  }

  return value * 2;
}

console.log(processValue("Playwright"));
console.log(processValue(100));

```

**Output:**

```plaintext
10
200
```

## **Assignment 2 – Use keyof**

**Question:** Create a Product interface and a function that accepts only valid property names.

**Solution:**

```typescript

interface Product {
  id: number;
  name: string;
  price: number;
}

function getProductProperty<K extends keyof Product>(
  product: Product,
  key: K
): Product[K] {

  return product[key];
}

const product: Product = {
  id: 101,
  name: "Laptop",
  price: 50000
};

console.log(getProductProperty(product, "name"));
console.log(getProductProperty(product, "price"));

```

## **Assignment 3 – Use typeof**

**Question:** Create an object containing order information and derive its type using `typeof`.

**Solution:**

```typescript

const order = {
  orderId: 501,
  amount: 2500,
  status: "CONFIRMED"
};

type Order = typeof order;

const newOrder: Order = {
  orderId: 502,
  amount: 3000,
  status: "PENDING"
};

console.log(newOrder);

```

## **Assignment 4 – Use enum**

**Question:** Create an enum for payment status and write a function to display the status.

**Solution:**

```typescript

enum PaymentStatus {
  PENDING = "PENDING",
  SUCCESS = "SUCCESS",
  FAILED = "FAILED"
}

function displayStatus(status: PaymentStatus): void {
  console.log(`Payment status: ${status}`);
}

displayStatus(PaymentStatus.SUCCESS);
displayStatus(PaymentStatus.FAILED);

```

**Output:**

```plaintext
Payment status: SUCCESS
Payment status: FAILED
```

## **Assignment 5 – Create a custom type guard**

**Question:** Create a type guard that checks whether an unknown value is a valid User object.

**Solution:**

```typescript

interface User {
  id: number;
  name: string;
  email: string;
}

function isUser(data: unknown): data is User {

  if (typeof data !== "object" || data === null) {
    return false;
  }

  const user = data as Record<string, unknown>;

  return (
    typeof user.id === "number" &&
    typeof user.name === "string" &&
    typeof user.email === "string"
  );
}

const data: unknown = {
  id: 1,
  name: "Rahul",
  email: "rahul@example.com"
};

if (isUser(data)) {
  console.log(data.name);
} else {
  console.log("Invalid user");
}

```

# **Part 8 – Interview questions and answers**

## **Q1. What is Type Narrowing?**

Type narrowing is the process of reducing the possible types of a variable based on conditions or checks. We can use `typeof`, `instanceof`, `in` and custom type guards.

## **Q2. Difference between typeof and instanceof?**

`typeof` checks primitive types and returns a string representing the runtime type. `instanceof` checks whether an object belongs to a particular class or constructor's prototype chain.

## **Q3. What is a custom type guard?**

A custom type guard is a function that checks whether a value belongs to a particular type and uses a type predicate such as `value is User` to communicate that information to TypeScript.

## **Q4. What is keyof?**

`keyof` extracts the property names of a type and creates a union of those keys.

For example:

```typescript
type UserKeys = keyof User;
```

## **Q5. What is typeof in TypeScript?**

In a type position, `typeof` obtains the type of an existing variable or value. This allows us to reuse inferred types without manually defining them again.

## **Q6. What are Enums?**

Enums define a set of named constants. They can be numeric or string-based and help represent a fixed set of allowed values.

## **Q7. What is strict mode?**

Strict mode enables stronger TypeScript type-checking rules and helps catch potential errors during development.

## **Q8. What is tsconfig.json?**

It is the TypeScript project configuration file. It defines compiler options, strictness settings, module configuration and which files should be compiled.

## **Q9. Difference between any and unknown?**

`any` allows operations without type checking. `unknown` requires checking the type before performing operations, making it safer for untrusted data.

## **Q10. How would you validate an API response in TypeScript?**

I would define an interface for the expected response, receive external data as `unknown`, validate its structure using a type guard or runtime schema validator, and then use the validated data in assertions.

# **Part 9 – Week 5 complete revision**

You have now completed all six days of TypeScript fundamentals.

| Day   | Topics covered                                                              | Key outcome                                |
| ----- | --------------------------------------------------------------------------- | ------------------------------------------ |
| Day 1 | Type annotations, inference, primitive types, functions                     | Convert JavaScript functions to TypeScript |
| Day 2 | Type, interface, optional and readonly properties, unions and intersections | Model application data                     |
| Day 3 | Classes, constructors, access modifiers, inheritance                        | Build User and Admin classes               |
| Day 4 | Encapsulation, abstraction, polymorphism, composition                       | Build a payment system                     |
| Day 5 | Generics, constraints, utility types                                        | Build generic API response types           |
| Day 6 | Narrowing, keyof, typeof, enums, strict mode, tsconfig                      | Build a typed API validator                |

## **Important TypeScript concepts to remember for SDET interviews**

```plaintext
TypeScript Fundamentals
       |
       +---- Types and Interfaces
       |
       +---- OOP
       |       |
       |       +---- Classes
       |       +---- Encapsulation
       |       +---- Inheritance
       |       +---- Polymorphism
       |       +---- Composition
       |
       +---- Generics
       |       |
       |       +---- Generic Functions
       |       +---- Generic Interfaces
       |       +---- Constraints
       |
       +---- Utility Types
       |       |
       |       +---- Partial
       |       +---- Required
       |       +---- Pick
       |       +---- Omit
       |       +---- Readonly
       |
       +---- Advanced Types
               |
               +---- Type Narrowing
               +---- keyof
               +---- typeof
               +---- Enums
               +---- Strict Mode
               +---- tsconfig
```

# **Part 10 – Week 5 final assessment**

## **Week 5 Final Assessment**

7 multiple-choice questions

0/7 answered

**1. Which TypeScript feature checks whether a value is a string or number?**

instanceof

typeof

keyof

enum

**2. What does keyof User return?**

The values of User properties

A union of User property names

A new class

A JavaScript object

**3. Which operator checks whether an object is an instance of a class?**

typeof

keyof

instanceof

extends

**4. Which TypeScript setting enables the strict family of checks?**

target

strict

outDir

include

**5. What is the safest default type for untrusted API data?**

any

string

unknown

never

**6. What does value is User mean in a function return type?**

The value is always a User at runtime

A type predicate that informs TypeScript about the type when true

It converts a value into a User

It creates a User class

**7. What is the main purpose of tsconfig.json?**

Store API credentials

Configure TypeScript compilation and type checking

Run Playwright tests

Store test data

Submit assessment

## **Week 5 completion checklist**

- Complete all six lessons.
- Revise TypeScript types and interfaces.
- Practise classes and OOP concepts.
- Practise generic API response types.
- Understand utility types.
- Build the API response validator.
- Revise TypeScript interview questions.
- Complete the final assessment.

# **Next: Week 6 – Playwright UI Automation Fundamentals**

Next milestone

**Goal:** Start building real browser automation tests using TypeScript and Playwright.

| Day   | Topics                                                             |
| ----- | ------------------------------------------------------------------ |
| Day 1 | Playwright introduction, architecture, installation, project setup |
| Day 2 | First test, test runner, `test`, `expect`, assertions              |
| Day 3 | Locators – getByRole, getByText, getByLabel, CSS, XPath            |
| Day 4 | Click, fill, type, check, select, keyboard and mouse actions       |
| Day 5 | Assertions, auto-waiting, timeouts and flaky tests                 |
| Day 6 | Browser, context, page, tabs, windows and frames                   |

**Week 6 practical deliverable:** Create your first Playwright automation project and automate an e-commerce login and product-search workflow.

The next lesson is **Week 6 Day 1 – Playwright Introduction, Architecture, Installation and Project Setup**.
