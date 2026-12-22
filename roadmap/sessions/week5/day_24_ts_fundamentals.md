# **Week 5 – Day 1: TypeScript Fundamentals – Types, Variables, Functions and Type Inference**



Week 5 – Day 1

TypeScript



Today we start **TypeScript**, moving from JavaScript fundamentals to writing safer, more maintainable code.

For an SDET working with Playwright, TypeScript is particularly useful because it helps catch mistakes before test execution, improves code readability and provides better IDE autocomplete.

## **1. Today's learning objectives**

By the end of this lesson, you should be able to:

1. Explain what TypeScript is and why we use it.
2. Understand the difference between JavaScript and TypeScript.
3. Declare variables with types.
4. Understand primitive types.
5. Use type inference.
6. Define function parameter and return types.
7. Understand optional and default parameters.
8. Write basic TypeScript code for an SDET automation framework.

## **2. What is TypeScript?**

TypeScript is a programming language developed by Microsoft. It is a superset of JavaScript that adds static type checking.

In simple words:

- JavaScript allows variables to hold values of different types.
- TypeScript allows us to specify what type of value a variable should hold.
- TypeScript detects many type-related mistakes during development.
- TypeScript code is compiled into JavaScript before execution.

### **JavaScript example**

```
let age = 25;

age = "twenty five";

console.log(age);
```

JavaScript allows this assignment.

### **TypeScript example**

```
let age: number = 25;

age = "twenty five"; // Type error
```

TypeScript reports an error because `age` is declared as a number.

**How TypeScript works**

**TypeScript code**

example.ts

Type checking and compilation

**JavaScript code**

example.js

**JavaScript runtime**

Browser or Node.js

**Important:** TypeScript types are primarily checked during development and compilation. They are erased from the generated JavaScript, so TypeScript does not automatically validate runtime API responses or user input.

## **3. JavaScript vs TypeScript**

| JavaScript                          | TypeScript                                      |
| ----------------------------------- | ----------------------------------------------- |
| Dynamically typed                   | Statically type-checked                         |
| Types generally not declared        | Types can be explicitly declared                |
| Type errors often appear at runtime | Many type errors caught before runtime          |
| `.js` extension                     | `.ts` extension                                 |
| Runs directly in supported runtimes | Usually compiled or transformed into JavaScript |

### **Why should an SDET learn TypeScript?**

Consider an e-commerce application.

You are writing a test that verifies the product price.

JavaScript:

```
function calculateTotal(price, quantity) {
    return price * quantity;
}

console.log(calculateTotal("1000", 2));
```

JavaScript may convert the string `"1000"` into a number automatically.

TypeScript:

```
function calculateTotal(
    price: number,
    quantity: number
): number {
    return price * quantity;
}

console.log(calculateTotal("1000", 2));
// Type error
```

This helps prevent accidental incorrect data from entering test calculations.

**Interview answer:** TypeScript is a statically typed superset of JavaScript that adds compile-time type checking. It helps developers catch errors early and build more maintainable applications and automation frameworks.

## **4. TypeScript environment setup**

For practice, you can use the TypeScript Playground online or set up a local project.

If you already have Node.js installed:

```
mkdir typescript-learning

cd typescript-learning

npm init -y

npm install --save-dev typescript

npx tsc --init
```

Create a file:

```
day1.ts
```

Compile it:

```
npx tsc day1.ts
```

This generates:

```
day1.js
```

Run the generated JavaScript:

```
node day1.js
```

For this lesson, you do not need to install Playwright yet.

## **5. TypeScript variables: let, const and var**

You already learned these in JavaScript. The difference today is adding type annotations.

Syntax:

```
let variableName: type = value;
```

### **Example**

```
let userName: string = "Rahul";

let age: number = 25;

let isActive: boolean = true;

console.log(userName);
console.log(age);
console.log(isActive);
```

Output:

```
Rahul
25
true
```

### **Variable declaration examples**

```
let productName: string = "Laptop";

let price: number = 50000;

let quantity: number = 2;

let isAvailable: boolean = true;
```

### **Can we change the value?**

```
let age: number = 25;

age = 30; // Valid

age = "Thirty"; // Type error
```

With `const`:

```
const country: string = "India";

country = "USA"; // Error
```

Remember:

- `let`: Value can be reassigned.
- `const`: Variable cannot be reassigned.
- `var`: Older declaration style; generally avoid it in modern TypeScript.

## **6. Primitive data types in TypeScript**

TypeScript supports several built-in primitive types.

### **A. string**

Used for text values.

```
let userName: string = "Rahul";

let message: string = "Login successful";

console.log(message);
```

### **B. number**

Used for integer and decimal numbers.

```
let age: number = 25;

let price: number = 999.99;

let quantity: number = 5;
```

JavaScript and TypeScript use the same `number` type for integers and decimals.

### **C. boolean**

Used for true or false values.

```
let isLoggedIn: boolean = true;

let isPaymentSuccessful: boolean = false;
```

### **D. undefined**

Represents a variable that has been declared but has not been assigned a value.

```
let userRole: undefined = undefined;
```

### **E. null**

Represents an intentional absence of a value.

```
let selectedProduct: null = null;
```

In real projects, `null` and `undefined` are often combined with another type using union types, which we will study later.

### **F. bigint**

Used for very large integers.

```
let largeNumber: bigint = 12345678901234567890n;
```

### **G. symbol**

Used to create unique identifiers.

```
let id: symbol = Symbol("userId");
```

### **Primitive type revision**

| Type      | Example         |
| --------- | --------------- |
| string    | `"Rahul"`       |
| number    | `100`, `99.5`   |
| boolean   | `true`, `false` |
| undefined | `undefined`     |
| null      | `null`          |
| bigint    | `100n`          |
| symbol    | `Symbol("id")`  |

## **7. Type inference**

This is an important TypeScript concept.

**Type inference means TypeScript automatically identifies the data type based on the assigned value.**

Example:

```
let userName = "Rahul";

let age = 25;

let isActive = true;
```

TypeScript understands:

```
let userName: string = "Rahul";

let age: number = 25;

let isActive: boolean = true;
```

Therefore, we do not always need to explicitly mention types.

### **Example with incorrect assignment**

```
let price = 1000;

price = 2000; // Valid

price = "Two thousand"; // Type error
```

TypeScript inferred `price` as a number.

### **Explicit type vs type inference**

| Explicit type                  | Type inference              |
| ------------------------------ | --------------------------- |
| `let age: number = 25`         | `let age = 25`              |
| Developer specifies type       | TypeScript determines type  |
| Useful when type needs clarity | Useful when type is obvious |

**Interview answer:** Type inference is TypeScript's ability to automatically determine a variable's type from its initial value, reducing the need for unnecessary type annotations.

## **8. The any type**

The `any` type disables most TypeScript type checking for that value.

```
let data: any = 100;

data = "Hello";

data = true;

data = { name: "Rahul" };
```

All these assignments are allowed.

### **Why should we avoid any?**

Consider:

```
let price: any = "1000";

console.log(price.toFixed(2));
```

This may compile, but it fails at runtime because strings do not have the number method `toFixed()`.

Better:

```
let price: number = 1000;

console.log(price.toFixed(2));
```

Output:

```
1000.00
```

**SDET recommendation:** Avoid `any` in test data, API response handling and reusable framework utilities whenever possible. Prefer properly defined types. We will learn `unknown` and type narrowing in a later lesson.

## **9. Functions in TypeScript**

In JavaScript, we learned how to create functions.

In TypeScript, we can define the types of:

- Function parameters.
- Function return values.

Syntax:

```
function functionName(
    parameter: type
): returnType {
    // Logic
}
```

### **Example 1: Function with parameters**

```
function add(a: number, b: number): number {
    return a + b;
}

console.log(add(10, 20));
```

Output:

```
30
```

Explanation:

- `a: number` means the first parameter must be a number.
- `b: number` means the second parameter must be a number.
- `: number` after the parentheses specifies the return type.

Incorrect example:

```
add("10", 20); // Type error
```

### **Example 2: Function returning a string**

```
function getUserName(id: number): string {
    return `User-${id}`;
}

console.log(getUserName(101));
```

Output:

```
User-101
```

### **Example 3: Function returning nothing – void**

Use `void` when a function does not return a meaningful value.

```
function printMessage(message: string): void {
    console.log(message);
}

printMessage("Test execution started");
```

Output:

```
Test execution started
```

### **Example 4: Arrow function**

```
const multiply = (a: number, b: number): number => {
    return a * b;
};

console.log(multiply(5, 4));
```

Output:

```
20
```

## **10. Optional and default parameters**

### **A. Optional parameters**

Use `?` when a parameter is optional.

```
function greet(name: string, city?: string): void {
    if (city) {
        console.log(`Hello ${name} from ${city}`);
    } else {
        console.log(`Hello ${name}`);
    }
}

greet("Rahul");

greet("Rahul", "Mumbai");
```

Output:

```
Hello Rahul
Hello Rahul from Mumbai
```

### **B. Default parameters**

Use a default value when the caller does not provide a parameter.

```
function createUser(
    name: string,
    role: string = "Tester"
): void {
    console.log(`${name} - ${role}`);
}

createUser("Rahul");

createUser("Amit", "Admin");
```

Output:

```
Rahul - Tester
Amit - Admin
```

### **Optional vs default parameters**

| Optional parameter | Default parameter         |
| ------------------ | ------------------------- |
| Uses `?`           | Uses `=`                  |
| May be undefined   | Uses default when omitted |
| `city?: string`    | `role = "Tester"`         |

Note: Optional parameters must come after required parameters. A default parameter can also be omitted by passing `undefined`.

## **11. Practical SDET examples**

Let's apply today's concepts to an e-commerce testing scenario.

### **Example 1: Validate product price**

```
function calculateTotal(
    price: number,
    quantity: number
): number {
    return price * quantity;
}

const total = calculateTotal(1000, 3);

console.log(total);
```

Output:

```
3000
```

### **Example 2: Validate login result**

```
function validateLogin(
    username: string,
    password: string
): boolean {
    return username === "admin" &&
           password === "admin123";
}

const result = validateLogin("admin", "admin123");

console.log(result);
```

Output:

```
true
```

This is a simplified example for learning. Real tests should not hardcode credentials.

### **Example 3: Create reusable test utility**

```
function logTestResult(
    testName: string,
    status: boolean
): void {
    const result = status ? "PASSED" : "FAILED";

    console.log(`${testName}: ${result}`);
}

logTestResult("Login Test", true);

logTestResult("Checkout Test", false);
```

Output:

```
Login Test: PASSED
Checkout Test: FAILED
```

### **Example 4: Playwright-style assertion helper**

```
import { expect } from "@playwright/test";

function verifyProductPrice(
    actualPrice: number,
    expectedPrice: number
): void {
    expect(actualPrice).toBe(expectedPrice);
}
```

Usage:

```
verifyProductPrice(1000, 1000);
```

The TypeScript annotations help prevent passing strings where numeric prices are expected.

## **12. Common TypeScript mistakes**

| Mistake                                                | Correct approach                          |
| ------------------------------------------------------ | ----------------------------------------- |
| Using `any` everywhere                                 | Use specific types                        |
| Assuming TypeScript validates API responses at runtime | Validate external data at runtime         |
| Declaring every variable's type unnecessarily          | Use type inference when clear             |
| Forgetting function return types                       | Add explicit types for reusable functions |
| Using `void` when returning data                       | Use the actual return type                |
| Assigning string to number                             | Match the declared type                   |

## **13. Interview questions and answers**

**Q1. What is TypeScript?**

TypeScript is a superset of JavaScript that adds static type checking. It helps catch type-related errors during development and improves maintainability.

**Q2. What is the difference between JavaScript and TypeScript?**

JavaScript is dynamically typed, whereas TypeScript provides static type checking and supports explicit type annotations. TypeScript is compiled or transformed into JavaScript.

**Q3. What is type inference?**

Type inference is the ability of TypeScript to automatically identify the type of a variable based on its assigned value.

**Q4. What are primitive data types in TypeScript?**

The primitive types include string, number, boolean, bigint, symbol, null and undefined.

**Q5. What is the difference between any and unknown?**

`any` disables most type checking. `unknown` accepts values of any type, but we must check or narrow its type before using it in type-specific operations. We will explore this in detail later.

**Q6. What is void?**

`void` is used for functions that do not return a meaningful value.

**Q7. Can TypeScript run directly in a browser?**

Browsers execute JavaScript, not TypeScript directly. TypeScript is normally compiled or transformed into JavaScript first.

**Q8. Why is TypeScript useful in Playwright?**

It provides type checking, autocomplete, better function signatures and easier maintenance of test helpers, fixtures, API utilities and page objects.

## **14. Today's coding assignments – solved**

### **Assignment 1: Declare variables**

Create variables for:

- Product name.
- Product price.
- Product quantity.
- Product availability.

**Solution:**

```
const productName: string = "Laptop";

let price: number = 50000;

let quantity: number = 2;

let isAvailable: boolean = true;

console.log(productName, price, quantity, isAvailable);
```

### **Assignment 2: Create a function to calculate discount**

Requirements:

- Accept original price.
- Accept discount percentage.
- Return final price.

**Solution:**

```
function calculateDiscount(
    price: number,
    discountPercentage: number
): number {
    const discount = price * discountPercentage / 100;

    return price - discount;
}

console.log(calculateDiscount(1000, 10));
```

Output:

```
900
```

### **Assignment 3: Create a function to check stock**

Requirements:

- Accept available quantity.
- Return true if quantity is greater than zero.
- Otherwise return false.

**Solution:**

```
function isProductAvailable(quantity: number): boolean {
    return quantity > 0;
}

console.log(isProductAvailable(10));
console.log(isProductAvailable(0));
```

Output:

```
true
false
```

### **Assignment 4: Create a function with optional parameters**

Requirements:

- Accept username.
- Accept optional role.
- If role is missing, print `Tester`.

**Solution:**

```
function displayUser(
    username: string,
    role?: string
): void {
    console.log(`${username} - ${role ?? "Tester"}`);
}

displayUser("Rahul");
displayUser("Amit", "Admin");
```

Output:

```
Rahul - Tester
Amit - Admin
```

### **Assignment 5: Create a reusable test result function**

Requirements:

- Accept test name.
- Accept execution status.
- Return a formatted result string.

**Solution:**

```
function getTestResult(
    testName: string,
    passed: boolean
): string {
    const status = passed ? "PASSED" : "FAILED";

    return `${testName}: ${status}`;
}

console.log(getTestResult("Login Test", true));

console.log(getTestResult("Payment Test", false));
```

Output:

```
Login Test: PASSED
Payment Test: FAILED
```

## **15. Quick revision notes**

| Topic              | Key takeaway                              |
| ------------------ | ----------------------------------------- |
| TypeScript         | JavaScript + static type checking         |
| Compilation        | TypeScript converts to JavaScript         |
| `string`           | Text                                      |
| `number`           | Numeric values                            |
| `boolean`          | true/false                                |
| `let`              | Reassignable                              |
| `const`            | Cannot be reassigned                      |
| Type inference     | TypeScript identifies types automatically |
| `any`              | Disables most type checking               |
| Function parameter | `name: string`                            |
| Return type        | `): number`                               |
| `void`             | No meaningful return value                |
| Optional parameter | `city?: string`                           |
| Default parameter  | `role = "Tester"`                         |

## **16. Knowledge assessment**

Try these five questions.

**Week 5 Day 1 Quiz**

0/5 answered

**1. What is TypeScript?**

A database

A superset of JavaScript with static type checking

A browser

A testing framework

**2. What happens when you write let age = 25?**

Type is any

Type is string

TypeScript infers number

Compilation fails

**3. Which type is used for a function that returns no meaningful value?**

string

number

void

boolean

**4. Which syntax declares an optional parameter?**

name: string

name?: string

name!: string

name = string

**5. Does TypeScript automatically validate an API response at runtime?**

Yes, always

No, runtime validation is separate

Only for GET requests

Only in Playwright

Submit answers

## **17. Completion checklist**

- Understand JavaScript vs TypeScript.
- Understand TypeScript compilation.
- Declare variables with types.
- Understand primitive types.
- Understand type inference.
- Understand `any`.
- Define function parameter and return types.
- Use optional and default parameters.
- Complete all five coding assignments.
- Complete the knowledge assessment.

## **Next lesson – Week 5 Day 2**

**TypeScript: Type vs Interface, Object Types and Type Aliases**

We will cover:

1. What is a type alias?
2. What is an interface?
3. Difference between `type` and `interface`.
4. Defining object structures.
5. Optional and readonly properties.
6. Extending interfaces.
7. Real-world e-commerce test data models.
8. Playwright test data examples.

**Practical target:** Create strongly typed user, product, order and API response structures for an SDET automation framework.
