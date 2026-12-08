# **Week 3 – Day 3: JavaScript Functions**

**Today's topics:** Functions, Parameters, Arguments, Return Values, Function Expressions, Arrow Functions and Callback Functions.

**Goal:** Understand how to write reusable JavaScript functions and use them in real-world SDET automation.

JavaScript

SDET Interview Prep

60 minutes

## **1. Today's study plan**

| Duration | Topic                            |
| -------- | -------------------------------- |
| 10 min   | Function fundamentals            |
| 10 min   | Parameters, arguments and return |
| 10 min   | Function types                   |
| 10 min   | Callback functions               |
| 10 min   | SDET practical examples          |
| 10 min   | Coding practice and revision     |

## **2. What is a function?**

A function is a reusable block of code that performs a particular task.

Instead of writing the same code multiple times, we write it once inside a function and call it whenever required.

**Without a function:**

```
let price = 1000;
let quantity = 2;

let total = price * quantity;
console.log(total);

let price2 = 500;
let quantity2 = 3;

let total2 = price2 * quantity2;
console.log(total2);
```

We are repeating the same calculation.

**With a function:**

```
function calculateTotal(price, quantity) {
    return price * quantity;
}

console.log(calculateTotal(1000, 2)); // 2000
console.log(calculateTotal(500, 3));  // 1500
```

Now we can reuse the same function with different values.

### **Function execution flow**

```
       Call Function
            |
            v
 calculateTotal(1000, 2)
            |
            v
  price = 1000
  quantity = 2
            |
            v
  return price * quantity
            |
            v
         2000
```

**Interview answer:**

A function is a reusable block of code designed to perform a specific task. It helps avoid code duplication, improves readability and makes code easier to maintain and test.

## **3. Parameters vs Arguments**

These two terms are frequently asked in JavaScript interviews.

- **Parameters:** Variables declared when defining a function.
- **Arguments:** Actual values passed when calling a function.

```
function login(username, password) {
    console.log(username);
    console.log(password);
}

login("pankaj", "test123");
```

In this example:

| Term       | Values                  |
| ---------- | ----------------------- |
| Parameters | `username`, `password`  |
| Arguments  | `"pankaj"`, `"test123"` |

### **Default parameters**

JavaScript allows us to provide default values to parameters.

```
function createUser(role = "customer") {
    console.log(role);
}

createUser("admin"); // admin
createUser();        // customer
```

**Real-world SDET example:**

Suppose we have a reusable login function. Most test cases use a standard customer account, but some tests need an admin account.

```
function login(role = "customer") {
    console.log(`Login as ${role}`);
}

login();      // Login as customer
login("admin");
```

**Interview answer:**

Parameters are variables defined in a function declaration, whereas arguments are actual values passed during the function call. Default parameters provide fallback values when an argument is not supplied or is undefined.

## **4. Return vs console.log**

This is an important concept. Many beginners confuse these two.

### **Using console.log()**

```
function calculateTotal(price, quantity) {
    console.log(price * quantity);
}

let result = calculateTotal(100, 2);

console.log(result); // undefined
```

Why?

Because the function prints the result but does not return anything.

### **Using return**

```
function calculateTotal(price, quantity) {
    return price * quantity;
}

let result = calculateTotal(100, 2);

console.log(result); // 200
```

The returned value can be stored, reused or passed to another function.

| console.log()                       | return                                     |
| ----------------------------------- | ------------------------------------------ |
| Displays output                     | Sends value back to caller                 |
| Does not return the displayed value | Returns a value                            |
| Mainly useful for debugging         | Useful for calculations and reusable logic |

### **Important: Code after return**

```
function test() {
    return "Success";
    console.log("Hello");
}

test();
```

`Hello` will never be printed because `return` immediately exits the function.

**Interview answer:**

`console.log()` is used to display information in the console, whereas `return` sends a value back to the calling code. A function without an explicit return statement returns `undefined`.

## **5. Types of functions in JavaScript**

Let's understand the most commonly used function types.

### **A. Function Declaration**

A function declared using the `function` keyword.

```
function add(a, b) {
    return a + b;
}

console.log(add(10, 20)); // 30
```

One important feature: function declarations are hoisted, so they can be called before their declaration.

```
greet();

function greet() {
    console.log("Hello");
}
```

### **B. Function Expression**

A function stored inside a variable.

```
const add = function(a, b) {
    return a + b;
};

console.log(add(10, 20)); // 30
```

Unlike function declarations, a function expression assigned to a `const` variable cannot be called before initialization.

```
// add(10, 20); // ReferenceError

const add = function(a, b) {
    return a + b;
};
```

### **C. Arrow Function**

Introduced in ES6. It provides a shorter syntax for writing functions.

```
const add = (a, b) => {
    return a + b;
};

console.log(add(10, 20)); // 30
```

For a single expression, we can write it even shorter:

```
const add = (a, b) => a + b;

console.log(add(10, 20)); // 30
```

More examples:

```
// No parameters
const greet = () => "Hello";

// One parameter
const square = number => number * number;

// Multiple parameters
const multiply = (a, b) => a * b;
```

### **Comparison**

| Function type | Syntax                      | Key point          |
| ------------- | --------------------------- | ------------------ |
| Declaration   | `function add() {}`         | Hoisted            |
| Expression    | `const add = function() {}` | Stored in variable |
| Arrow         | `const add = () => {}`      | Shorter syntax     |

### **Important interview concept: Arrow function vs normal function**

Arrow functions do not have their own `this`. They inherit `this` from their surrounding lexical scope.

Normal functions have their own `this`, depending on how they are called.

For now, remember:

- Use arrow functions for short callbacks and utility functions.
- Use normal functions when you need a function's own `this`, such as certain object methods or constructors.
- Arrow functions cannot be used as constructors with `new`.

**Interview answer:**

JavaScript supports function declarations, function expressions and arrow functions. Function declarations are hoisted. Arrow functions provide shorter syntax and use lexical `this`, unlike normal functions.

## **6. Callback Functions**

Important for Playwright and JavaScript interviews

A callback is a function passed as an argument to another function so that it can be executed by that function.

Let's understand with a simple example.

```
function greet(name, callback) {
    console.log("Hello " + name);

    callback();
}

function sayWelcome() {
    console.log("Welcome to our application");
}

greet("Pankaj", sayWelcome);
```

**Output:**

```
Hello Pankaj
Welcome to our application
```

Here:

- `sayWelcome` is passed as an argument.
- `callback` receives that function.
- `callback()` executes it.

### **Callback with arrow function**

```
function calculate(a, b, callback) {
    return callback(a, b);
}

const result = calculate(10, 5, (x, y) => x + y);

console.log(result); // 15
```

We are passing an arrow function as a callback.

### **Real-world SDET example**

Suppose we want to perform different validations on an API response.

```
function validateResponse(response, callback) {
    callback(response);
}

validateResponse(
    { status: 200, message: "Success" },
    (response) => {
        console.log(response.status === 200);
    }
);
```

The callback allows us to pass different validation logic without changing the main function.

### **Callback in Playwright**

You will frequently see callbacks in Playwright.

```
import { test, expect } from '@playwright/test';

test('Verify login page', async ({ page }) => {
    await page.goto('https://example.com/login');

    await expect(page.locator('#login')).toBeVisible();
});
```

Here:

```
test('Verify login page', async ({ page }) => {
    // Test steps
});
```

The `async ({ page }) => { ... }` function is passed as a callback to `test()`.

Playwright executes this callback as part of the test lifecycle.

**Interview answer:**

A callback function is a function passed as an argument to another function. The receiving function can execute the callback when required. Callbacks are commonly used in event handling, asynchronous programming and automation frameworks like Playwright.

## **7. SDET practical example – Reusable test functions**

Imagine we are testing an ecommerce application.

We need to validate:

1. Product price.
2. Product quantity.
3. Cart total.
4. Discounted price.

Instead of repeating the logic, we can create reusable functions.

```
function calculateTotal(price, quantity) {
    return price * quantity;
}

function calculateDiscount(total, discountPercentage) {
    return total * discountPercentage / 100;
}

function calculateFinalAmount(total, discount) {
    return total - discount;
}

// Test data
const price = 1000;
const quantity = 2;
const discountPercentage = 10;

// Execute functions
const total = calculateTotal(price, quantity);
const discount = calculateDiscount(total, discountPercentage);
const finalAmount = calculateFinalAmount(total, discount);

console.log("Total:", total);
console.log("Discount:", discount);
console.log("Final Amount:", finalAmount);
```

**Output:**

```
Total: 2000
Discount: 200
Final Amount: 1800
```

### **Flow diagram**

```
 Product Price = 1000
 Quantity = 2
        |
        v
 Calculate Total
        |
        v
 Total = 2000
        |
        v
 Calculate 10% Discount
        |
        v
 Discount = 200
        |
        v
 Calculate Final Amount
        |
        v
 Final Amount = 1800
```

### **Why are functions important in automation?**

- Reusability: Avoid duplicate code.
- Maintainability: Update logic in one place.
- Readability: Keep test cases simple.
- Modularity: Divide complex logic into smaller functions.
- Testability: Test individual utility functions independently.

## **8. Practical Playwright example – Reusable login function**

Consider that multiple test cases need to log in before performing their actions.

We can create a reusable login function.

```
import { Page, expect } from '@playwright/test';

async function login(
    page: Page,
    username: string,
    password: string
) {
    await page.goto('https://example.com/login');

    await page.locator('#username').fill(username);
    await page.locator('#password').fill(password);

    await page.locator('#login').click();

    await expect(page.locator('#dashboard')).toBeVisible();
}
```

Using the function in multiple tests:

```
import { test } from '@playwright/test';

test('Customer login', async ({ page }) => {
    await login(page, 'customer@test.com', 'password123');
});

test('Admin login', async ({ page }) => {
    await login(page, 'admin@test.com', 'password123');
});
```

Here:

- `login()` is a reusable asynchronous function.
- `page`, `username` and `password` are parameters.
- The test passes actual arguments.
- `async` allows us to use `await` inside the function.
- The function is called by multiple test cases.

*Note: The URL and selectors are illustrative. In a real project, use the application's actual URL and locators.*

## **9. Async function – Introduction**

Since Playwright uses asynchronous operations heavily, let's understand the basics.

An `async` function always returns a Promise.

```
async function getUser() {
    return "Pankaj";
}

console.log(getUser());
```

The output is a Promise, not the direct string.

To get the resolved value, use `await` inside another async function:

```
async function getUser() {
    return "Pankaj";
}

async function main() {
    const user = await getUser();

    console.log(user); // Pankaj
}

main();
```

### **Promise flow**

```
 Call async function
        |
        v
    Promise
        |
        v
      await
        |
        v
 Wait for resolution
        |
        v
 Get actual value
```

**Interview answer:**

An async function always returns a Promise. The `await` keyword pauses execution within the async function until the Promise settles, allowing us to write asynchronous code in a readable way.

## **10. Common interview questions and answers**

**Q1. What is a function in JavaScript?**

A reusable block of code that performs a specific task.

**Q2. What is the difference between parameters and arguments?**

Parameters are variables defined in the function declaration. Arguments are actual values passed during the function call.

**Q3. What is the difference between return and console.log?**

`return` sends a value back to the caller. `console.log()` only displays information.

**Q4. What is an arrow function?**

An arrow function is a shorter way to write functions using the `=>` syntax.

**Q5. What is a callback function?**

A function passed as an argument to another function and executed by it.

**Q6. What is function hoisting?**

Function declarations are available before their position in the code because JavaScript processes their declarations before execution.

**Q7. Does an arrow function have its own this?**

No. It inherits `this` from its surrounding lexical scope.

**Q8. What does an async function return?**

An async function always returns a Promise.

**Q9. Can a function return multiple values?**

JavaScript functions return one value, but that value can be an array or object containing multiple values.

```
function getUser() {
    return {
        name: "Pankaj",
        role: "SDET"
    };
}

const user = getUser();
console.log(user.name);
```

**Q10. What happens if a function has no return statement?**

It returns `undefined`.

## **11. Practical assignment – Solved**

Try understanding each solution and run the code yourself.

### **Problem 1: Create a function to check whether a number is even or odd.**

Solution

```
function checkEvenOdd(number) {
    if (number % 2 === 0) {
        return "Even";
    }

    return "Odd";
}

console.log(checkEvenOdd(10)); // Even
console.log(checkEvenOdd(7));  // Odd
```

### **Problem 2: Create a function to find the largest of three numbers.**

```
function findLargest(a, b, c) {
    if (a >= b && a >= c) {
        return a;
    } else if (b >= a && b >= c) {
        return b;
    } else {
        return c;
    }
}

console.log(findLargest(10, 25, 15)); // 25
```

### **Problem 3: Create a function to reverse a string.**

```
function reverseString(str) {
    let reversed = "";

    for (let i = str.length - 1; i >= 0; i--) {
        reversed += str[i];
    }

    return reversed;
}

console.log(reverseString("Playwright"));
// thgirwyalP
```

### **Problem 4: Create a function to count even numbers in an array.**

```
function countEvenNumbers(numbers) {
    let count = 0;

    for (const number of numbers) {
        if (number % 2 === 0) {
            count++;
        }
    }

    return count;
}

console.log(countEvenNumbers([1, 2, 3, 4, 5, 6]));
// 3
```

### **Problem 5: Create a callback function to calculate the total price.**

```
function calculate(price, quantity, callback) {
    const total = price * quantity;

    return callback(total);
}

const result = calculate(1000, 2, (total) => {
    return total * 0.9;
});

console.log(result); // 1800
```

Here, the callback applies a 10% discount to the total.

### **Problem 6: Create a reusable function to validate an API response status.**

```
function validateStatus(response, expectedStatus) {
    return response.status === expectedStatus;
}

const response = {
    status: 200,
    message: "Success"
};

console.log(validateStatus(response, 200)); // true
console.log(validateStatus(response, 201)); // false
```

## **12. Quick revision cheat sheet**

| Concept              | Remember                            |
| -------------------- | ----------------------------------- |
| Function             | Reusable block of code              |
| Parameter            | Variable in function definition     |
| Argument             | Value passed during function call   |
| Return               | Sends value back                    |
| Function declaration | `function add() {}`                 |
| Function expression  | `const add = function() {}`         |
| Arrow function       | `const add = () => {}`              |
| Callback             | Function passed to another function |
| Async                | Always returns a Promise            |
| Await                | Waits for Promise settlement        |

## **13. Today's assessment**

**5-question quiz**

0/5 answered

**Q1. What is the difference between parameters and arguments?**

Both are exactly the same

Parameters are defined in a function; arguments are passed during the call

Arguments are defined in a function; parameters are returned

**Q2. What will this function return?**

function test() { console.log('Hello'); }

Hello

null

undefined

**Q3. Which function type does not have its own this?**

Normal function

Arrow function

Function declaration

**Q4. What does an async function always return?**

String

Array

Promise

**Q5. What is a callback function?**

A function passed as an argument to another function

A function that never returns

A function that can only run once

Submit answers

## **14. What you should remember for interviews**

The most important concepts from today are:

1. Difference between parameters and arguments.
2. Difference between `return` and `console.log()`.
3. Function declaration vs function expression vs arrow function.
4. Callback functions and their use in Playwright.
5. Why Playwright functions frequently use `async` and `await`.
6. Writing reusable functions for login, API validation and test data preparation.

**Next lesson – Week 3 Day 4:** JavaScript Arrays and Array Methods (`map`, `filter`, `reduce`, `find`, `some`, `every`, `forEach`) with practical SDET examples and coding interview problems.
