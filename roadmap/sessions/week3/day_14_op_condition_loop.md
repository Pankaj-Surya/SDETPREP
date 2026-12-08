# **Week 3 – Day 2: JavaScript Operators, Conditions and Loops**



Today's topic

&#x20;JavaScript Fundamentals



**Goal:** Understand how to perform calculations, make decisions and repeat operations using JavaScript. These concepts are frequently used in Playwright automation and SDET coding interviews.

Today we will cover:

1. Arithmetic, comparison and logical operators.
2. Assignment and ternary operators.
3. `if`, `else if` and `switch`.
4. `for`, `while` and `do...while` loops.
5. `break` and `continue`.
6. Practical SDET examples.
7. Coding problem: Check Even or Odd.
8. Interview questions and solved assignments.

## **Today's 60-minute plan**

| Time   | Topic                          |
| ------ | ------------------------------ |
| 10 min | JavaScript operators           |
| 10 min | Conditional statements         |
| 10 min | Loops                          |
| 10 min | Practical SDET examples        |
| 20 min | Coding: Even or Odd + revision |

# **Part 1 – JavaScript Operators**

## **1. What are operators?**

**Definition:** Operators are symbols used to perform operations on values or variables.

Example:

```
let a = 10;
let b = 5;

console.log(a + b); // 15
```

Here, `+` is an operator used to add two numbers.

JavaScript has several types of operators.

## **2. Arithmetic operators**

**Definition:** Arithmetic operators perform mathematical calculations.

| Operator | Meaning             | Example  | Output      |
| -------- | ------------------- | -------- | ----------- |
| `+`      | Addition            | `10 + 5` | 15          |
| `-`      | Subtraction         | `10 - 5` | 5           |
| `*`      | Multiplication      | `10 * 5` | 50          |
| `/`      | Division            | `10 / 5` | 2           |
| `%`      | Modulus (remainder) | `10 % 3` | 1           |
| `**`     | Exponentiation      | `2 ** 3` | 8           |
| `++`     | Increment           | `a++`    | Adds 1      |
| `--`     | Decrement           | `a--`    | Subtracts 1 |

**Important: Modulus operator&#x20;**`%`

The modulus operator returns the remainder after division.

```
console.log(10 % 2); // 0
console.log(10 % 3); // 1
console.log(15 % 4); // 3
```

Where do we use it?

- Check even or odd numbers.
- Find the last digit of a number.
- Check divisibility.
- Solve basic DSA problems.

Example:

```
const number = 10;

if (number % 2 === 0) {
    console.log("Even");
} else {
    console.log("Odd");
}
```

### **Pre-increment vs Post-increment**

This is a common interview question.

**Pre-increment (**`++a`**):** Increments the value first, then returns it.

**Post-increment (**`a++`**):** Returns the current value first, then increments it.

```
let a = 5;

console.log(++a); // 6
console.log(a);   // 6
```

```
let b = 5;

console.log(b++); // 5
console.log(b);   // 6
```

**Interview answer:** Pre-increment increases the value before using it, while post-increment uses the current value first and increases it afterwards.

## **3. Comparison operators**

**Definition:** Comparison operators compare two values and return a Boolean (`true` or `false`).

| Operator | Meaning                  | Example     | Output |
| -------- | ------------------------ | ----------- | ------ |
| `>`      | Greater than             | `10 > 5`    | true   |
| `<`      | Less than                | `10 < 5`    | false  |
| `>=`     | Greater than or equal    | `10 >= 10`  | true   |
| `<=`     | Less than or equal       | `5 <= 10`   | true   |
| `==`     | Equal after coercion     | `5 == "5"`  | true   |
| `===`    | Strict equality          | `5 === "5"` | false  |
| `!=`     | Not equal after coercion | `5 != "6"`  | true   |
| `!==`    | Strict not equal         | `5 !== "5"` | true   |

Example:

```
const age = 20;

console.log(age >= 18); // true
console.log(age < 18);  // false
```

**SDET example:** Verify that a customer is eligible to place an order only when the minimum age requirement is met, if such a rule applies.

**Interview answer:** Comparison operators compare values and return Boolean results. I generally prefer strict comparison operators like `===` and `!==` to avoid unexpected type coercion.

## **4. Logical operators**

**Definition:** Logical operators combine multiple conditions or reverse a condition.

| Operator | Meaning                                  | Example                    |
| -------- | ---------------------------------------- | -------------------------- |
| `&&`     | AND – all conditions must be true        | `age >= 18 && isVerified`  |
| `\\|\\|` | OR – at least one condition must be true | `isAdmin \\|\\| isManager` |
| `!`      | NOT – reverses the Boolean result        | `!isLoggedIn`              |

### **A. AND (**`&&`**)**

Returns true only when both conditions are true.

```
const isLoggedIn = true;
const hasProducts = true;

console.log(isLoggedIn && hasProducts); // true
```

### **B. OR (**`||`**)**

Returns true when at least one condition is true.

```
const isAdmin = false;
const isManager = true;

console.log(isAdmin || isManager); // true
```

### **C. NOT (**`!`**)**

Reverses the Boolean value.

```
const isLoggedIn = false;

console.log(!isLoggedIn); // true
```

### **Truth table**

| A     | B     | A && B | A \|\| B |
| ----- | ----- | ------ | -------- |
| true  | true  | true   | true     |
| true  | false | false  | true     |
| false | true  | false  | true     |
| false | false | false  | false    |

**SDET example:**

A user can proceed to checkout only when logged in and the cart is not empty.

```
const isLoggedIn = true;
const cartCount = 2;

if (isLoggedIn && cartCount > 0) {
    console.log("Proceed to checkout");
} else {
    console.log("Cannot proceed");
}
```

**Interview answer:** Logical operators help combine multiple conditions. AND requires all conditions to be true, OR requires at least one, and NOT reverses a condition.

## **5. Assignment operators**

**Definition:** Assignment operators assign or update values in variables.

| Operator | Example  | Equivalent  |
| -------- | -------- | ----------- |
| `=`      | `a = 10` | Assign 10   |
| `+=`     | `a += 5` | `a = a + 5` |
| `-=`     | `a -= 5` | `a = a - 5` |
| `*=`     | `a *= 2` | `a = a * 2` |
| `/=`     | `a /= 2` | `a = a / 2` |
| `%=`     | `a %= 3` | `a = a % 3` |

Example:

```
let total = 100;

total += 50;
console.log(total); // 150

total -= 20;
console.log(total); // 130
```

## **6. Ternary operator**

**Definition:** The ternary operator is a shorter way to write a simple `if...else` condition.

Syntax:

```
condition ? valueIfTrue : valueIfFalse;
```

Example:

```
const age = 20;

const result = age >= 18 ? "Eligible" : "Not Eligible";

console.log(result); // Eligible
```

Equivalent using `if...else`:

```
const age = 20;
let result;

if (age >= 18) {
    result = "Eligible";
} else {
    result = "Not Eligible";
}
```

**Interview answer:** The ternary operator is a concise alternative to `if...else` when we need to select between two values based on a condition.

# **Part 2 – Conditional Statements**

## **7. What are conditional statements?**

**Definition:** Conditional statements allow a program to make decisions based on conditions.

JavaScript provides:

- `if`
- `if...else`
- `if...else if...else`
- `switch`

## **8. if statement**

Executes a block only when the condition is true.

```
const amount = 1500;

if (amount >= 1000) {
    console.log("Coupon eligible");
}
```

Output:

```
Coupon eligible
```

## **9. if...else statement**

Executes one block if the condition is true and another if it is false.

```
const paymentSuccessful = true;

if (paymentSuccessful) {
    console.log("Order confirmed");
} else {
    console.log("Payment failed");
}
```

## **10. if...else if...else**

Used when multiple conditions need to be checked.

Example: Order discount calculation.

```
const amount = 5000;

if (amount >= 5000) {
    console.log("20% discount");
} else if (amount >= 2000) {
    console.log("10% discount");
} else if (amount >= 1000) {
    console.log("5% discount");
} else {
    console.log("No discount");
}
```

Output:

```
20% discount
```

**Important:** Conditions are checked from top to bottom. Once a condition is true, the remaining branches are skipped.

## **11. switch statement**

**Definition:** `switch` is used when we want to execute different blocks based on the value of a single expression.

Example:

```
const paymentStatus = "SUCCESS";

switch (paymentStatus) {
    case "SUCCESS":
        console.log("Order confirmed");
        break;

    case "FAILED":
        console.log("Payment failed");
        break;

    case "PENDING":
        console.log("Payment is processing");
        break;

    default:
        console.log("Unknown payment status");
}
```

Output:

```
Order confirmed
```

**Why use&#x20;**`break`**?**

It prevents execution from continuing into the next case.

Without `break`, JavaScript may execute subsequent case blocks. This is called *fall-through*.

**Interview answer:** I use `if...else` for evaluating conditions or ranges, and `switch` when checking one expression against multiple possible values.

# **Part 3 – Loops in JavaScript**

## **12. What is a loop?**

**Definition:** A loop is used to execute a block of code repeatedly until a condition is no longer satisfied.

Why do we need loops?

Imagine you have 100 products and want to print every product name. Writing 100 separate statements is not practical.

Loops help us automate repetitive tasks.

JavaScript has:

- `for`
- `while`
- `do...while`
- `for...of`
- `for...in`

## **13. for loop**

**Definition:** A `for` loop is used when we generally know how many times we want to execute a block of code.

Syntax:

```
for (initialization; condition; update) {
    // code
}
```

Example:

```
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

Output:

```
1
2
3
4
5
```

**Understand the three parts:**

- Initialization: `let i = 1` – starting value.
- Condition: `i <= 5` – continue while this is true.
- Update: `i++` – increment after each iteration.

### **Dry run**

| Iteration | i | Condition | Output |
| --------- | - | --------- | ------ |
| 1         | 1 | true      | 1      |
| 2         | 2 | true      | 2      |
| 3         | 3 | true      | 3      |
| 4         | 4 | true      | 4      |
| 5         | 5 | true      | 5      |
| 6         | 6 | false     | Stop   |

## **14. while loop**

**Definition:** A `while` loop executes repeatedly as long as the condition is true.

Example:

```
let i = 1;

while (i <= 5) {
    console.log(i);
    i++;
}
```

Output:

```
1
2
3
4
5
```

**Important:** Make sure the condition eventually becomes false. Otherwise, you may create an infinite loop.

Example of an infinite loop:

```
// Do not execute
while (true) {
    console.log("Running");
}
```

## **15. do...while loop**

**Definition:** A `do...while` loop executes the block at least once before checking the condition.

Example:

```
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 5);
```

Output:

```
1
2
3
4
5
```

### **Important difference: while vs do...while**

```
let a = 10;

while (a < 5) {
    console.log("While");
}
```

Output: Nothing, because the condition is false initially.

Now:

```
let b = 10;

do {
    console.log("Do while");
} while (b < 5);
```

Output:

```
Do while
```

Even though the condition is false, the `do...while` block runs once.

## **16. for...of loop**

**Definition:** `for...of` iterates over the values of an iterable, such as an array or string.

Example:

```
const products = ["Laptop", "Mobile", "Tablet"];

for (const product of products) {
    console.log(product);
}
```

Output:

```
Laptop
Mobile
Tablet
```

It is useful when we want to access array values directly.

## **17. for...in loop**

**Definition:** `for...in` iterates over the enumerable property keys of an object.

Example:

```
const user = {
    name: "John",
    age: 25,
    city: "Mumbai"
};

for (const key in user) {
    console.log(key, user[key]);
}
```

Output:

```
name John
age 25
city Mumbai
```

### **for...of vs for...in**

| for...of                                      | for...in                    |
| --------------------------------------------- | --------------------------- |
| Iterates over values                          | Iterates over property keys |
| Used with arrays, strings and other iterables | Commonly used with objects  |
| Returns array values                          | Returns object keys         |

**Interview answer:** I use `for...of` to iterate through array values and `for...in` to iterate over object keys.

## **18. break and continue**

**break:** Stops the loop completely.

```
for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        break;
    }

    console.log(i);
}
```

Output:

```
1
2
```

**continue:** Skips the current iteration and moves to the next iteration.

```
for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        continue;
    }

    console.log(i);
}
```

Output:

```
1
2
4
5
```

**Interview answer:** `break` terminates the loop, whereas `continue` skips the current iteration and continues with the next one.

# **Part 4 – Practical SDET Examples**

These concepts are frequently used when writing test automation.

## **Example 1: Validate checkout eligibility**

```
const isLoggedIn = true;
const cartAmount = 1500;

if (isLoggedIn && cartAmount >= 1000) {
    console.log("Eligible for checkout");
} else {
    console.log("Not eligible for checkout");
}
```

## **Example 2: Verify payment status**

```
const paymentStatus = "PENDING";

if (paymentStatus === "SUCCESS") {
    console.log("Order confirmed");
} else if (paymentStatus === "FAILED") {
    console.log("Show payment failure message");
} else if (paymentStatus === "PENDING") {
    console.log("Wait for payment confirmation");
} else {
    console.log("Invalid payment status");
}
```

## **Example 3: Iterate through API response data**

```
const users = [
    { id: 1, name: "John", active: true },
    { id: 2, name: "David", active: false },
    { id: 3, name: "Sam", active: true }
];

for (const user of users) {
    if (user.active) {
        console.log(user.name);
    }
}
```

Output:

```
John
Sam
```

## **Example 4: Playwright test with conditions**

```
import { test, expect } from '@playwright/test';

test('Verify checkout button', async ({ page }) => {
    await page.goto('/cart');

    const checkoutButton = page.getByRole('button', {
        name: 'Checkout'
    });

    if (await checkoutButton.isEnabled()) {
        await checkoutButton.click();
        await expect(page).toHaveURL(/checkout/);
    } else {
        console.log('Checkout button is disabled');
    }
});
```

**What is happening?**

- Open the cart page.
- Locate the checkout button.
- Check whether it is enabled.
- Click only when enabled.
- Verify navigation.

In a real test suite, if checkout must be available for the given test data, use an assertion such as `await expect(checkoutButton).toBeEnabled()` rather than silently skipping the action. This ensures an unexpected disabled button fails the test.

# **Part 5 – 20-Minute Coding Practice**

## **Problem: Check Whether a Number Is Even or Odd**

**Problem statement:** Given an integer, determine whether it is even or odd.

Example:

```
Input: 10
Output: Even

Input: 7
Output: Odd
```

### **Approach 1: Using modulus operator**

**Logic:**

- Divide the number by 2.
- If the remainder is 0, the number is even.
- Otherwise, the number is odd.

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

### **Dry run**

Input: `10`

| Step | Calculation | Result |
| ---- | ----------- | ------ |
| 1    | 10 % 2      | 0      |
| 2    | 0 === 0     | true   |
| 3    | Return      | Even   |

Input: `7`

| Step | Calculation | Result |
| ---- | ----------- | ------ |
| 1    | 7 % 2       | 1      |
| 2    | 1 === 0     | false  |
| 3    | Return      | Odd    |

### **Approach 2: Using ternary operator**

```
function checkEvenOdd(number) {
    return number % 2 === 0 ? "Even" : "Odd";
}

console.log(checkEvenOdd(15)); // Odd
```

### **TypeScript version**

```
function checkEvenOdd(number: number): string {
    return number % 2 === 0 ? "Even" : "Odd";
}

console.log(checkEvenOdd(10));
```

### **Complexity**

| Complexity | Value | Reason                          |
| ---------- | ----- | ------------------------------- |
| Time       | O(1)  | Only one modulus and comparison |
| Space      | O(1)  | No extra data structure         |

# **Part 6 – Interview Questions and Answers**

**Q1. What is the difference between&#x20;**`==`**&#x20;and&#x20;**`===`**?**

- `==` compares after type coercion if needed.
- `===` compares value and type without coercion.

**Q2. What is the difference between&#x20;**`&&`**&#x20;and&#x20;**`||`**?**

- `&&` requires all conditions to be true.
- `||` requires at least one condition to be true.

**Q3. What is the difference between&#x20;**`for`**&#x20;and&#x20;**`while`**&#x20;loops?**

- `for` is useful when the iteration count or loop structure is known.
- `while` is useful when repetition depends on a condition.

**Q4. What is the difference between&#x20;**`while`**&#x20;and&#x20;**`do...while`**?**

- `while` checks the condition before execution.
- `do...while` executes at least once before checking.

**Q5. What is the difference between&#x20;**`break`**&#x20;and&#x20;**`continue`**?**

- `break` stops the loop.
- `continue` skips the current iteration.

**Q6. What is the difference between&#x20;**`for...of`**&#x20;and&#x20;**`for...in`**?**

- `for...of` iterates over values.
- `for...in` iterates over enumerable property keys.

**Q7. What is the modulus operator?**

The modulus operator `%` returns the remainder after division. It is commonly used to check even or odd numbers and divisibility.

**Q8. What is a ternary operator?**

It is a short form of `if...else` used to choose between two expressions based on a condition.

**Q9. What happens if we forget to update a variable in a while loop?**

The loop may become infinite if its condition remains true.

**Q10. When would you use switch instead of if...else?**

I use `switch` when I need to compare one expression against several fixed values, such as payment statuses.

# **Part 7 – Solved Assignment**

## **Assignment 1: Print numbers from 1 to 10**

```
for (let i = 1; i <= 10; i++) {
    console.log(i);
}
```

## **Assignment 2: Print even numbers from 1 to 20**

```
for (let i = 1; i <= 20; i++) {
    if (i % 2 === 0) {
        console.log(i);
    }
}
```

Output: `2, 4, 6, 8, 10, 12, 14, 16, 18, 20`

## **Assignment 3: Find the sum of numbers from 1 to 5**

```
let sum = 0;

for (let i = 1; i <= 5; i++) {
    sum += i;
}

console.log(sum); // 15
```

## **Assignment 4: Find the largest of three numbers**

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

## **Assignment 5: Count even and odd numbers in an array**

```
function countEvenOdd(numbers) {
    let even = 0;
    let odd = 0;

    for (const number of numbers) {
        if (number % 2 === 0) {
            even++;
        } else {
            odd++;
        }
    }

    return { even, odd };
}

console.log(countEvenOdd([1, 2, 3, 4, 5, 6]));
```

Output:

```
{
    even: 3,
    odd: 3
}
```

**Complexity:** O(n) time and O(1) auxiliary space.

# **Quick Revision Cheat Sheet**

| Topic                | Remember                                       |
| -------------------- | ---------------------------------------------- |
| Arithmetic operators | `+ - * / % **`                                 |
| Modulus              | Returns remainder                              |
| Comparison           | `> < >= <= === !==`                            |
| Logical AND          | All conditions true                            |
| Logical OR           | At least one condition true                    |
| Logical NOT          | Reverses Boolean                               |
| Assignment           | `= += -= *=`                                   |
| Ternary              | Short form of if...else                        |
| if...else            | Conditional execution                          |
| switch               | Match multiple fixed values                    |
| for                  | Loop with initialization, condition and update |
| while                | Repeats while condition is true                |
| do...while           | Executes at least once                         |
| for...of             | Iterates over values                           |
| for...in             | Iterates over keys                             |
| break                | Terminates loop                                |
| continue             | Skips current iteration                        |

# **Today's Completion Checklist**

**Week 3 Day 2 progress**

0/8

Understand arithmetic and modulus operators

Understand comparison and logical operators

Practise assignment and ternary operators

Understand if, else and switch

Understand for, while and do...while

Understand for...of and for...in

Solve Even or Odd independently

Revise the interview questions

**Key takeaway:** Operators help perform operations, conditions help make decisions, and loops help repeat tasks. These three concepts form the foundation of JavaScript coding and Playwright automation.

**Next lesson – Week 3 Day 3:** JavaScript Functions, Parameters, Return Values, Arrow Functions and Callback Functions, with practical SDET examples.
