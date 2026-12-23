# **Week 5 Day 5 – TypeScript Generics, Constraints and Utility Types**



Week 5

Day 5 of 6



**Today's goal:** Learn how to write reusable, strongly typed TypeScript code using Generics, Generic Constraints and Utility Types.

**Practical outcome:** Build a reusable generic API response type that can handle different API responses in an SDET automation framework.

## **1. Today's 60-minute schedule**

| Time        | Topic                                   |
| ----------- | --------------------------------------- |
| 11:00–11:10 | Generics, constraints and utility types |
| 11:10–11:25 | Practical TypeScript implementation     |
| 11:25–11:40 | API automation and interview scenarios  |
| 11:40–12:00 | Coding assignments and revision         |

# **Part 1 – Generics**

## **2. What are Generics?**

**Definition:** Generics allow us to create reusable functions, classes and interfaces that work with different data types while maintaining type safety.

In simple words:

Instead of writing separate functions for numbers, strings and objects, we can write one generic function that works with different types.

### **Example: Without Generics**

Suppose we want to return the same value passed to a function.

We might write:

```typescript

function getNumber(value: number): number {
  return value;
}

function getString(value: string): string {
  return value;
}

function getBoolean(value: boolean): boolean {
  return value;
}

console.log(getNumber(100));
console.log(getString("Playwright"));
console.log(getBoolean(true));

```

**Problem:**

- We need separate functions for different data types.
- Code becomes repetitive.
- Maintaining multiple functions becomes difficult.

### **Solution: Use Generics**

```typescript

function getValue<T>(value: T): T {
  return value;
}

const numberValue = getValue<number>(100);
const stringValue = getValue<string>("Playwright");
const booleanValue = getValue<boolean>(true);

console.log(numberValue);
console.log(stringValue);
console.log(booleanValue);

```

**Output:**

```plaintext
100
Playwright
true
```

### **Understand&#x20;**`<T>`

```typescript
function getValue<T>(value: T): T
```

| Part       | Meaning                       |
| ---------- | ----------------------------- |
| `T`        | Generic type parameter        |
| `<T>`      | Declares a generic type       |
| `value: T` | Input must have type T        |
| `: T`      | Return value must have type T |

`T` is just a conventional name. You can use other names, such as `TData`, `TResponse` or `TItem`.

### **Important: Type inference**

You don't always need to explicitly pass the type.

```typescript
function getValue<T>(value: T): T {
  return value;
}

const result1 = getValue(100); 
const result2 = getValue("Hello");
```

TypeScript infers:

- `result1` → number
- `result2` → string

**Interview point**

Generics provide code reusability without sacrificing type safety. TypeScript can often infer the generic type from the supplied arguments.

## **3. Generic functions with multiple types**

Sometimes a function needs to work with more than one data type.

Example: A function that accepts a key and value.

```typescript

function createPair<T, U>(
  first: T,
  second: U
): [T, U] {
  return [first, second];
}

const userPair = createPair<string, number>(
  "Pankaj",
  101
);

const productPair = createPair<number, string>(
  501,
  "Laptop"
);

console.log(userPair);
console.log(productPair);

```

**Output:**

```plaintext
["Pankaj", 101]
[501, "Laptop"]
```

Here:

- `T` represents the first value's type.
- `U` represents the second value's type.
- `[T, U]` represents a tuple containing those two types.

## **4. Generic interfaces**

Generics are also useful when defining reusable interfaces.

### **Example: API response**

Consider an e-commerce application.

Different API endpoints return different data:

- User API returns user information.
- Product API returns product information.
- Order API returns order information.

Instead of creating separate response interfaces with the same structure, we can create one generic interface.

```typescript

interface ApiResponse<T> {
  status: number;
  message: string;
  data: T;
}

interface User {
  id: number;
  name: string;
  email: string;
}

interface Product {
  id: number;
  name: string;
  price: number;
}

const userResponse: ApiResponse<User> = {
  status: 200,
  message: "User fetched successfully",
  data: {
    id: 1,
    name: "Rahul",
    email: "rahul@example.com"
  }
};

const productResponse: ApiResponse<Product> = {
  status: 200,
  message: "Product fetched successfully",
  data: {
    id: 101,
    name: "Laptop",
    price: 50000
  }
};

```

### **Understand the structure**

```plaintext
ApiResponse<T>
      |
      |---- status
      |---- message
      |---- data: T
                  |
                  |---- User
                  |
                  |---- Product
                  |
                  |---- Order
```

The response structure remains the same, but the `data` type changes.

**SDET application:** This is especially useful when building reusable API automation utilities. The same response type can represent user, product, order and payment API responses.

## **5. Generic classes**

Generics can also be used with classes.

### **Example: Generic API data holder**

```typescript

class DataStore<T> {
  private data: T[] = [];

  add(item: T): void {
    this.data.push(item);
  }

  getAll(): T[] {
    return this.data;
  }
}

const userStore = new DataStore<User>();

userStore.add({
  id: 1,
  name: "Rahul",
  email: "rahul@example.com"
});

const productStore = new DataStore<Product>();

productStore.add({
  id: 101,
  name: "Laptop",
  price: 50000
});

console.log(userStore.getAll());
console.log(productStore.getAll());

```

The same `DataStore` class can store different types of data while maintaining type safety.

# **Part 2 – Generic Constraints**

## **6. What are Generic Constraints?**

**Definition:** Generic constraints restrict the types that can be passed to a generic function, class or interface.

In simple words:

Generics allow different types, but constraints allow only types that satisfy specific requirements.

### **Problem without constraints**

Consider this function:

```typescript

function printLength<T>(value: T): void {
  console.log(value.length);
}

```

This causes a TypeScript error because not every type has a `length` property.

For example:

- String has `length`.
- Array has `length`.
- Number does not have `length`.

TypeScript cannot guarantee that `T` supports `.length`.

### **Solution: Use&#x20;**`extends`

```typescript

function printLength<T extends { length: number }>(
  value: T
): void {
  console.log(value.length);
}

printLength("Playwright"); 

printLength([10, 20, 30]);

// printLength(100); // TypeScript error

```

**Output:**

```plaintext
10
3
```

### **Understand the constraint**

```typescript
<T extends { length: number }>
```

It means:

The generic type `T` must have a `length` property whose type is `number`.

This allows strings, arrays and other compatible objects.

## **7. Generic constraints with interfaces**

Let's consider an e-commerce product.

Every product must have an `id`.

We can enforce this using an interface.

```typescript

interface HasId {
  id: number;
}

function getItemById<T extends HasId>(
  items: T[],
  id: number
): T | undefined {

  return items.find(item => item.id === id);
}

const products = [
  { id: 1, name: "Laptop", price: 50000 },
  { id: 2, name: "Mobile", price: 20000 }
];

const product = getItemById(products, 2);

console.log(product);

```

**Output:**

```plaintext
{ id: 2, name: "Mobile", price: 20000 }
```

Why does this work?

- `HasId` defines the required property.
- `T extends HasId` ensures every item has an `id`.
- We can safely access `item.id`.

### **Real-world SDET use case**

Imagine you are building a reusable test-data utility.

You want to find test users or products by their IDs.

Instead of writing separate functions, you can write one generic function that works with any object having an `id`.

# **Part 3 – TypeScript Utility Types**

## **8. What are Utility Types?**

**Definition:** Utility types are built-in TypeScript types that help transform existing types into new types without rewriting their structure.

In simple words:

Create a type once, then reuse or modify it for different requirements.

We will focus on five important utility types:

1. `Partial`
2. `Required`
3. `Pick`
4. `Omit`
5. `Readonly`

Let's use one common example throughout.

### **Base User interface**

```typescript

interface User {
  id: number;
  name: string;
  email: string;
  age?: number;
  isActive: boolean;
}

```

## **9. Partial**

**Definition:** `Partial<T>` makes all properties of a type optional.

### **Example**

Suppose we want to update only the user's email.

Without `Partial`, we might need to provide every required property.

With `Partial`, we can provide only the fields we want to update.

```typescript

interface User {
  id: number;
  name: string;
  email: string;
  age?: number;
  isActive: boolean;
}

const updateUser: Partial<User> = {
  email: "newemail@example.com"
};

console.log(updateUser);

```

**Meaning:**

```typescript
type PartialUser = {
  id?: number;
  name?: string;
  email?: string;
  age?: number;
  isActive?: boolean;
};
```

**SDET use case:** Updating only selected fields in an API PATCH request.

## **10. Required**

**Definition:** `Required<T>` makes all properties of a type mandatory, including optional properties.

### **Example**

```typescript

interface User {
  id: number;
  name: string;
  email: string;
  age?: number;
  isActive: boolean;
}

const completeUser: Required<User> = {
  id: 1,
  name: "Rahul",
  email: "rahul@example.com",
  age: 28,
  isActive: true
};

```

Here, `age` was originally optional, but `Required<User>` makes it mandatory.

**SDET use case:** Validating that all mandatory fields are provided in a complete test-data object.

## **11. Pick**

**Definition:** `Pick<T, Keys>` creates a new type containing only the selected properties of an existing type.

### **Example**

Suppose the login API requires only email and password.

We don't need the complete User object.

```typescript

interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  isActive: boolean;
}

type LoginUser = Pick<User, "email" | "password">;

const loginData: LoginUser = {
  email: "rahul@example.com",
  password: "test123"
};

```

The resulting type contains only:

```typescript
type LoginUser = {
  email: string;
  password: string;
};
```

**SDET use case:** Creating a login request payload using only the fields required by the API.

## **12. Omit**

**Definition:** `Omit<T, Keys>` creates a new type by excluding selected properties from an existing type.

### **Example**

Suppose the registration API should not accept an `id` because the backend generates it.

```typescript

interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

type CreateUser = Omit<User, "id">;

const newUser: CreateUser = {
  name: "Rahul",
  email: "rahul@example.com",
  password: "test123"
};

```

The resulting type:

```typescript
type CreateUser = {
  name: string;
  email: string;
  password: string;
};
```

**SDET use case:** Preparing POST request payloads without including server-generated fields.

## **13. Readonly**

**Definition:** `Readonly<T>` makes all properties of a type read-only, preventing reassignment through that type.

### **Example**

```typescript

interface Product {
  id: number;
  name: string;
  price: number;
}

const product: Readonly<Product> = {
  id: 101,
  name: "Laptop",
  price: 50000
};

console.log(product.name);

// product.price = 45000;
// TypeScript error: Cannot assign to readonly property

```

**SDET use case:** Protecting shared test configuration or test-data objects from accidental property reassignment.

**Important:** `Readonly` is a compile-time restriction. It does not freeze an object at runtime, and it is shallow by default.

## **14. Utility types – Quick comparison**

| Utility type  | What it does                   | Example              |
| ------------- | ------------------------------ | -------------------- |
| `Partial<T>`  | Makes all properties optional  | PATCH payload        |
| `Required<T>` | Makes all properties mandatory | Complete user data   |
| `Pick<T, K>`  | Selects specific properties    | Login payload        |
| `Omit<T, K>`  | Excludes specific properties   | Registration payload |
| `Readonly<T>` | Prevents property reassignment | Test configuration   |

### **Easy way to remember**

```plaintext
Partial  → Make optional
Required → Make mandatory
Pick     → Keep selected fields
Omit     → Remove selected fields
Readonly → Prevent reassignment
```

# **Part 4 – Practical SDET implementation**

## **15. Build a reusable generic API response type**

This is today's main practical assignment.

Imagine your automation framework tests these APIs:

| API           | Response data |
| ------------- | ------------- |
| GET /users    | User          |
| GET /products | Product       |
| GET /orders   | Order         |
| GET /payments | Payment       |

All APIs have a common response structure.

We want one reusable interface.

### **Step 1 – Define data models**

```typescript

interface User {
  id: number;
  name: string;
  email: string;
}

interface Product {
  id: number;
  name: string;
  price: number;
}

interface Order {
  orderId: number;
  totalAmount: number;
  status: string;
}

```

### **Step 2 – Create a generic response interface**

```typescript

interface ApiResponse<T> {
  status: number;
  message: string;
  data: T;
}

```

### **Step 3 – Use the interface for different APIs**

```typescript

const userApiResponse: ApiResponse<User> = {
  status: 200,
  message: "User fetched successfully",
  data: {
    id: 1,
    name: "Rahul",
    email: "rahul@example.com"
  }
};

const productApiResponse: ApiResponse<Product> = {
  status: 200,
  message: "Product fetched successfully",
  data: {
    id: 101,
    name: "Laptop",
    price: 50000
  }
};

const orderApiResponse: ApiResponse<Order> = {
  status: 200,
  message: "Order fetched successfully",
  data: {
    orderId: 501,
    totalAmount: 50000,
    status: "CONFIRMED"
  }
};

```

### **Step 4 – Create a reusable response validation function**

```typescript

function validateApiResponse<T>(
  response: ApiResponse<T>
): boolean {

  return response.status === 200 &&
         response.data !== undefined;
}

console.log(validateApiResponse(userApiResponse));
console.log(validateApiResponse(productApiResponse));
console.log(validateApiResponse(orderApiResponse));

```

**Output:**

```plaintext
true
true
true
```

### **Step 5 – Access strongly typed response data**

```typescript

const userName = userApiResponse.data.name;
const productPrice = productApiResponse.data.price;
const orderStatus = orderApiResponse.data.status;

console.log(userName);
console.log(productPrice);
console.log(orderStatus);

```

**Output:**

```plaintext
Rahul
50000
CONFIRMED
```

Notice that TypeScript knows which properties exist on each response.

For example:

- `userApiResponse.data.name` is valid.
- `productApiResponse.data.price` is valid.
- `orderApiResponse.data.status` is valid.

But `userApiResponse.data.price` will produce a TypeScript error because `price` is not part of `User`.

**Why this is important for SDET**

A generic response model allows your framework to reuse the same API response structure across multiple endpoints while preserving the correct response data type.

This reduces duplicate interfaces and improves test-code maintainability.

# **Part 5 – Applying generics to Playwright API automation**

## **16. Generic API helper**

Let's create a reusable helper that sends an API GET request and returns a typed response.

Example using Playwright's APIRequestContext

```typescript

import {
  APIRequestContext,
  expect
} from "@playwright/test";

interface ApiResponse<T> {
  status: number;
  message: string;
  data: T;
}

interface User {
  id: number;
  name: string;
  email: string;
}

async function getApiData<T>(
  request: APIRequestContext,
  endpoint: string
): Promise<T> {

  const response = await request.get(endpoint);

  expect(response.ok()).toBeTruthy();

  return await response.json() as T;
}

```

### **Use the helper in a Playwright test**

```typescript

import { test, expect } from "@playwright/test";

test("Verify user API response", async ({ request }) => {

  const user = await getApiData<User>(
    request,
    "/api/users/1"
  );

  expect(user.id).toBe(1);
  expect(user.name).toBeTruthy();
  expect(user.email).toContain("@");
});

```

### **Understand this line**

```typescript
const user = await getApiData<User>(
  request,
  "/api/users/1"
);
```

Here:

- `getApiData<T>` is a generic function.
- `<User>` tells TypeScript the expected response type.
- `Promise<T>` means the function asynchronously returns a value of type `T`.
- The returned data is treated as `User`.

**Important interview point:** `as T` is a TypeScript type assertion, not runtime validation. It does not prove that the API actually returned valid `User` data. Your tests must validate the response structure and values, or use a runtime schema validator when appropriate.

# **Part 6 – Coding assignments with complete solutions**

## **Assignment 1 – Create a generic function**

**Question:** Write a generic function `getFirstItem()` that accepts an array and returns its first element.

**Solution:**

```typescript

function getFirstItem<T>(items: T[]): T | undefined {
  return items[0];
}

const numbers = [10, 20, 30];
const names = ["Rahul", "Amit", "Vijay"];

console.log(getFirstItem(numbers));
console.log(getFirstItem(names));

```

**Output:**

```plaintext
10
Rahul
```

`T | undefined` is used because an empty array has no first element.

## **Assignment 2 – Create a generic constraint**

**Question:** Write a generic function that accepts objects having an `id` property and returns their IDs.

**Solution:**

```typescript

interface HasId {
  id: number;
}

function getIds<T extends HasId>(items: T[]): number[] {
  return items.map(item => item.id);
}

const users = [
  { id: 1, name: "Rahul" },
  { id: 2, name: "Amit" }
];

console.log(getIds(users));

```

**Output:**

```plaintext
[1, 2]
```

## **Assignment 3 – Use Partial**

**Question:** Create a `Partial<User>` object that updates only the user's name.

**Solution:**

```typescript

interface User {
  id: number;
  name: string;
  email: string;
  isActive: boolean;
}

const updateData: Partial<User> = {
  name: "Amit"
};

console.log(updateData);

```

## **Assignment 4 – Use Pick and Omit**

**Question:** Create:

1. A `UserLogin` type containing only email and password.
2. A `NewUser` type excluding the id.

**Solution:**

```typescript

interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

type UserLogin = Pick<User, "email" | "password">;

type NewUser = Omit<User, "id">;

const login: UserLogin = {
  email: "test@example.com",
  password: "test123"
};

const newUser: NewUser = {
  name: "Rahul",
  email: "rahul@example.com",
  password: "test123"
};

```

## **Assignment 5 – Build a generic API response**

**Question:** Create a generic interface that supports User and Product API responses.

**Solution:**

```typescript

interface ApiResponse<T> {
  status: number;
  message: string;
  data: T;
}

interface User {
  id: number;
  name: string;
}

interface Product {
  id: number;
  price: number;
}

const userResponse: ApiResponse<User> = {
  status: 200,
  message: "User fetched",
  data: {
    id: 1,
    name: "Rahul"
  }
};

const productResponse: ApiResponse<Product> = {
  status: 200,
  message: "Product fetched",
  data: {
    id: 101,
    price: 50000
  }
};

console.log(userResponse.data.name);
console.log(productResponse.data.price);

```

**Output:**

```plaintext
Rahul
50000
```

# **Part 7 – Interview questions and answers**

## **Q1. What are Generics in TypeScript?**

Generics allow us to create reusable functions, classes and interfaces that work with multiple data types while maintaining type safety.

For example, `ApiResponse<T>` can represent user, product or order API responses.

## **Q2. Why do we need Generics?**

Generics reduce code duplication, improve reusability and maintain type safety.

Without generics, we might need separate response interfaces or functions for different data types.

## **Q3. What is the difference between&#x20;**`any`**&#x20;and Generics?**

| `any`                                                 | Generics                                           |
| ----------------------------------------------------- | -------------------------------------------------- |
| Disables type checking for the value                  | Maintains type information                         |
| Can accept any type without preserving a relationship | Preserves relationships between inputs and outputs |
| Reduces type safety                                   | Provides type safety                               |
| Often requires additional care                        | Helps create reusable typed code                   |

Example:

```typescript
function getAny(value: any): any {
  return value;
}

function getGeneric<T>(value: T): T {
  return value;
}
```

## **Q4. What are Generic Constraints?**

Generic constraints restrict which types can be passed to a generic function or class.

Example:

```typescript
function getId<T extends { id: number }>(item: T): number {
  return item.id;
}
```

Only types containing a numeric `id` property are accepted.

## **Q5. What is the difference between&#x20;**`T`**&#x20;and&#x20;**`T extends SomeType`**?**

- `T` allows the generic type to be inferred or explicitly supplied without a specific structural requirement.
- `T extends SomeType` requires the supplied type to satisfy the specified constraint.

## **Q6. What is&#x20;**`Partial<T>`**?**

`Partial<T>` makes all properties of an existing type optional. It is commonly useful for update requests and PATCH API payloads.

## **Q7. Difference between Pick and Omit?**

`Pick` keeps selected properties, whereas `Omit` removes selected properties from an existing type.

## **Q8. What is&#x20;**`Readonly<T>`**?**

It makes properties read-only through that type, preventing reassignment at compile time.

## **Q9. Can we use Generics with Playwright?**

Yes. We can use generics to build reusable API helpers, typed response models, test-data utilities and reusable framework components.

## **Q10. Does&#x20;**`as User`**&#x20;validate an API response at runtime?**

No. It only tells TypeScript to treat the value as a `User`. Runtime validation requires checking the response or using a schema validator.

# **Part 8 – Quick revision notes**

| Topic             | Interview-ready explanation                                 |
| ----------------- | ----------------------------------------------------------- |
| Generics          | Reusable code that supports multiple types with type safety |
| `<T>`             | Generic type parameter                                      |
| Type inference    | TypeScript automatically determines a generic type          |
| Generic interface | Reusable interface accepting a type parameter               |
| Generic class     | Reusable class accepting a type parameter                   |
| Constraint        | Restricts generic types using `extends`                     |
| Partial           | Makes properties optional                                   |
| Required          | Makes properties mandatory                                  |
| Pick              | Selects properties                                          |
| Omit              | Excludes properties                                         |
| Readonly          | Prevents property reassignment through the type             |

### **Important syntax to remember**

```typescript
// Generic function
function getValue<T>(value: T): T {
  return value;
}

// Generic interface
interface ApiResponse<T> {
  data: T;
}

// Generic constraint
function getId<T extends { id: number }>(item: T) {
  return item.id;
}

// Utility types
type A = Partial<User>;
type B = Required<User>;
type C = Pick<User, "name" | "email">;
type D = Omit<User, "id">;
type E = Readonly<User>;
```

# **Part 9 – Knowledge assessment**

Try these five questions before moving to Day 6.

**Week 5 Day 5 Quiz**

0/5 answered

**1. What is the main purpose of Generics?**

Disable type checking

Create reusable and type-safe code

Convert TypeScript to JavaScript

Replace interfaces

**2. What does T extends { id: number } mean?**

T must be a string

T must have a numeric id property

T must be an array

T can be any type without restrictions

**3. Which utility type makes all properties optional?**

Required

Readonly

Partial

Pick

**4. Which utility type excludes selected properties?**

Pick

Omit

Required

Readonly

**5. Does as User validate API data at runtime?**

Yes, always

Only for GET requests

No, it is a compile-time type assertion

Only when using Playwright

Submit answers

## **Week 5 Day 5 – Completion checklist**

- Understand generic functions.
- Understand generic interfaces and classes.
- Understand generic constraints using `extends`.
- Understand `Partial`, `Required`, `Pick`, `Omit` and `Readonly`.
- Build a generic API response interface.
- Understand generics in Playwright API automation.
- Complete the coding assignments.
- Attempt the knowledge assessment.

## **Next lesson – Week 5 Day 6**

**Type Narrowing,&#x20;**`keyof`**,&#x20;**`typeof`**, Enums, Strict Mode and tsconfig**

We will cover:

1. Type narrowing using `typeof`, `instanceof` and custom type guards.
2. `keyof` and `typeof` operators.
3. Enums and alternatives.
4. TypeScript strict mode.
5. Important `tsconfig.json` settings.
6. Build a typed API response validator.
7. Week 5 revision and assessment.

**Week 5 Day 6 will complete your TypeScript fundamentals before we move to Playwright UI automation in Week 6.**
