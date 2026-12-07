# **Week 3 – Day 1: JavaScript Fundamentals**



Today's topic

&#x20;Variables, Data Types and Type Coercion



**Goal:** Build strong JavaScript fundamentals before moving into TypeScript and Playwright automation.

Today we will learn:

1. `var`, `let` and `const`
2. JavaScript data types
3. Primitive vs non-primitive data types
4. Type coercion
5. Practical JavaScript examples
6. Coding problem: Reverse a String

This follows your SDET roadmap.&#x20;

Pasted text(1).txt



## **Today's 60-minute plan**

| Time   | What we will cover                           |
| ------ | -------------------------------------------- |
| 10 min | Variables and data types                     |
| 15 min | Scope, reassignment and type coercion        |
| 15 min | Practical examples and interview explanation |
| 20 min | Reverse a String coding problem              |

# **Part 1 – Variables in JavaScript**

## **1. What is a variable?**

**Definition:** A variable is a named container used to store data in a program.

Example:

```
let username = "Pankaj";
let age = 30;
let isLoggedIn = true;
```

Here:

- `username` stores a string.
- `age` stores a number.
- `isLoggedIn` stores a boolean.

We can declare variables using three keywords:

- `var`
- `let`
- `const`

## **2. Difference between var, let and const**

This is a very common JavaScript interview question.

| Feature                     | var                             | let             | const           |
| --------------------------- | ------------------------------- | --------------- | --------------- |
| Scope                       | Function                        | Block           | Block           |
| Reassignment                | Yes                             | Yes             | No              |
| Redeclaration in same scope | Yes                             | No              | No              |
| Hoisting                    | Yes, initialized as `undefined` | Yes, but in TDZ | Yes, but in TDZ |

### **A. var**

- `var` is function-scoped.
- It can be reassigned.
- It can be redeclared in the same scope.
- It can cause unexpected behaviour because it ignores block scope.

```
var name = "John";
var name = "David"; // Allowed

console.log(name); // David
```

Example of function scope:

```
if (true) {
    var message = "Hello";
}

console.log(message); // Hello
```

Even though `message` was declared inside the `if` block, it is accessible outside that block.

### **B. let**

- `let` is block-scoped.
- It can be reassigned.
- It cannot be redeclared in the same scope.

```
let age = 25;

age = 30; // Allowed

console.log(age); // 30
```

Block scope example:

```
if (true) {
    let message = "Hello";
}

console.log(message); // ReferenceError
```

The variable is available only inside the block.

### **C. const**

- `const` is block-scoped.
- It cannot be reassigned.
- It must be initialized when declared.
- It is commonly used when a variable should not point to a different value.

```
const country = "India";

country = "USA"; // TypeError
```

**Important: const with objects and arrays**

`const` does not make an object immutable. It prevents reassignment of the variable.

```
const user = {
    name: "John",
    age: 25
};

user.age = 30; // Allowed

console.log(user.age); // 30

// user = {}; // Not allowed
```

The object properties can change, but the variable cannot be assigned a completely new object.

### **Interview answer: var vs let vs const**

"I use `const` by default when I don't need to reassign a variable. I use `let` when the value needs to change. I generally avoid `var` because it is function-scoped and can create unexpected behaviour due to hoisting and lack of block scope."

# **Part 2 – Scope and Hoisting**

## **3. What is scope?**

**Definition:** Scope determines where a variable can be accessed in a program.

There are three important types:

- **Global Scope:** Variable can be accessed throughout its accessible program context.
- **Function Scope:** Variable can be accessed inside the function where it is declared.
- **Block Scope:** Variable can be accessed only inside the block `{}` where it is declared.

Example:

```
const globalName = "Pankaj";

function greet() {
    var message = "Hello";

    if (true) {
        let age = 30;
        console.log(globalName); // Accessible
        console.log(message);    // Accessible
        console.log(age);        // Accessible
    }

    // console.log(age); // ReferenceError
}

greet();
```

Remember:

- `var` → function scope.
- `let` and `const` → block scope.

## **4. What is hoisting?**

**Definition:** Hoisting is JavaScript's default behavior of moving variable, function, and class declarations to the top of their current scope before the code executes.

Example with `var`:

```
console.log(name); // undefined

var name = "John";
```

JavaScript effectively processes this like:

```
var name;

console.log(name); // undefined

name = "John";
```

Example with `let`:

```
console.log(age); // ReferenceError

let age = 25;
```
### TDZ:  The Temporal Dead Zone is the period where a let or const variable exists but cannot be accessed until initialization occurs.

`let` and `const` are also hoisted, but they cannot be accessed before their declaration is initialized. This period is called the **Temporal Dead Zone (TDZ)**.

**Interview answer:** Hoisting means declarations are processed before code execution. Variables declared using `var` are initialized with `undefined`, while `let` and `const` remain inaccessible in the Temporal Dead Zone until initialization.

# **Part 3 – JavaScript Data Types**

## **5. What are data types?**

**Definition:** Data types define what kind of value a variable can store.

JavaScript has two broad categories:

**JavaScript Data Types**

**Primitive Types**

String

Number

Boolean

Undefined

Null

BigInt

Symbol

**Non-Primitive (Reference) Types**

Object

Array

Function

### **A. Primitive data types**

| Type      | Example                 |
| --------- | ----------------------- |
| String    | `"Hello"`               |
| Number    | `100`, `10.5`           |
| Boolean   | `true`, `false`         |
| Undefined | `let x;`                |
| Null      | `let x = null;`         |
| BigInt    | `12345678901234567890n` |
| Symbol    | `Symbol("id")`          |

Example:

```
let username = "John";       // String
let price = 100;             // Number
let isActive = true;         // Boolean
let result;                  // Undefined
let selectedValue = null;    // Null
let largeNumber = 123n;      // BigInt
let id = Symbol("userId");   // Symbol
```

### **B. Non-primitive data types**

**Object:** Stores data as key-value pairs.

```
const user = {
    name: "John",
    age: 25
};
```

**Array:** Stores an ordered collection of values.

```
const products = ["Laptop", "Mobile", "Tablet"];
```

**Function:** A reusable block of code.

```
function add(a, b) {
    return a + b;
}
```

### **Primitive vs Non-primitive**

| Primitive               | Non-primitive                          |
| ----------------------- | -------------------------------------- |
| Stores a value          | Works with objects/references          |
| Immutable value         | Objects can be modified                |
| Compared by value       | Objects compared by identity/reference |
| Example: number, string | Example: object, array                 |

Example:

```
let a = 10;
let b = a;

b = 20;

console.log(a); // 10
console.log(b); // 20
```

Changing `b` does not change `a`.

Now compare objects:

```
const user1 = { name: "John" };
const user2 = user1;

user2.name = "David";

console.log(user1.name); // David
```

Both variables refer to the same object.

**Interview answer:** JavaScript has seven primitive types and objects as its non-primitive type. Primitive values are compared by value, while objects are compared by reference identity.

# **Part 4 – Type Coercion**

## **6. What is type coercion?**

**Definition:** Type coercion means JavaScript automatically converts one data type into another during an operation.

There are two types:

- **Implicit coercion:** JavaScript automatically converts the type.
- **Explicit conversion:** Developer manually converts the type.

### **A. Implicit coercion**

Example 1:

```
console.log("5" + 2);
```

Output:

```
52
```

Why?

- `"5"` is a string.
- `2` is a number.
- `+` with a string performs concatenation.

Example 2:

```
console.log("5" - 2);
```

Output:

```
3
```

Why?

- JavaScript converts `"5"` into a number.
- Then it performs subtraction.

Example 3:

```
console.log(true + 1); // 2
console.log(false + 1); // 1
```

Boolean conversion:

- `true` → 1
- `false` → 0

### **B. Explicit conversion**

We can manually convert data types.

```
let value = "100";

let numberValue = Number(value);

console.log(numberValue);        // 100
console.log(typeof numberValue); // number
```

Other examples:

```
String(100);       // "100"
Number("50");      // 50
Boolean(1);        // true
parseInt("100px"); // 100
parseFloat("10.5"); // 10.5
```

### **Important interview examples**

| Expression      | Output  |
| --------------- | ------- |
| `"5" + 2`       | `"52"`  |
| `"5" - 2`       | `3`     |
| `5 + true`      | `6`     |
| `5 == "5"`      | `true`  |
| `5 === "5"`     | `false` |
| `Boolean(0)`    | `false` |
| `Number("abc")` | `NaN`   |

## **7. == vs ===**

- `==` compares values after performing type coercion when needed.
- `===` compares both value and type without coercing the operands.

```
console.log(5 == "5");  // true
console.log(5 === "5"); // false
```

**Interview answer:** I prefer using `===` because it avoids unexpected type conversion and makes comparisons more predictable.

## **8. Truthy and Falsy Values**

**Definition:** JavaScript converts values into booleans when they are used in conditional expressions.

Falsy values:

```
false
0
-0
0n
""
null
undefined
NaN
```

Most other values are truthy, including:

- `"0"`
- `"false"`
- `[]`
- `{}`

Example:

```
if ("") {
    console.log("True");
} else {
    console.log("False");
}

// Output: False
```

**Interview answer:** Truthy and falsy values determine how JavaScript evaluates a value inside a condition. Empty strings, zero, null, undefined, false and NaN are falsy.

# **Part 5 – Practical SDET Examples**

JavaScript fundamentals are important because Playwright automation uses JavaScript/TypeScript for test logic, test data and assertions.

### **Example 1: Validate login input**

```
const username = "testuser@example.com";
const password = "Password123";

if (username && password) {
    console.log("Login request can be submitted");
} else {
    console.log("Username and password are required");
}
```

### **Example 2: Handle API response**

```
const response = {
    status: 200,
    success: true,
    message: "Login successful"
};

if (response.status === 200 && response.success === true) {
    console.log("Test Passed");
} else {
    console.log("Test Failed");
}
```

### **Example 3: Calculate cart total**

```
const price = 1000;
const quantity = 2;
const discount = 200;

const total = (price * quantity) - discount;

console.log(total); // 1800
```

**SDET interview connection:** A strong understanding of variables, data types and type coercion helps avoid incorrect test data, unexpected comparisons and calculation errors in automation scripts.

# **Part 6 – 20-Minute Coding Practice**

## **Problem: Reverse a String**

**Problem statement:** Given a string, return the string in reverse order.

Example:

```
Input:  "hello"
Output: "olleh"
```

### **Approach 1: Using a loop**

**Logic:**

- Start from the last character.
- Read each character backwards.
- Append it to a new string.
- Return the reversed string.

```
function reverseString(str) {
    let reversed = "";

    for (let i = str.length - 1; i >= 0; i--) {
        reversed += str[i];
    }

    return reversed;
}

console.log(reverseString("hello")); // olleh
```

### **Approach 2: Using built-in methods**

```
function reverseString(str) {
    return str.split("").reverse().join("");
}

console.log(reverseString("hello")); // olleh
```

### **Dry run**

Input: `"hello"`

| Iteration | Character | Reversed |
| --------- | --------- | -------- |
| 1         | o         | o        |
| 2         | l         | ol       |
| 3         | l         | oll      |
| 4         | e         | olle     |
| 5         | h         | olleh    |



Final output

`olleh`



### **TypeScript version**

```
function reverseString(str: string): string {
    let reversed: string = "";

    for (let i = str.length - 1; i >= 0; i--) {
        reversed += str[i];
    }

    return reversed;
}

console.log(reverseString("hello"));
```

### **Complexity**

| Approach         | Time | Extra space |
| ---------------- | ---- | ----------- |
| Loop             | O(n) | O(n)        |
| Built-in methods | O(n) | O(n)        |

*The built-in method creates intermediate arrays and strings. Complexity is expressed in terms of input length.*

# **Part 7 – Interview Questions and Answers**

Try to answer these questions aloud.

**Q1. What is the difference between var, let and const?**

- `var` is function-scoped.
- `let` and `const` are block-scoped.
- `let` allows reassignment.
- `const` does not allow reassignment.
- Prefer `const` by default and `let` when reassignment is required.

**Q2. What is the difference between null and undefined?**

- `undefined` means a variable has been declared but not assigned a value.
- `null` represents an intentionally empty value.

**Q3. Is JavaScript statically or dynamically typed?**

JavaScript is dynamically typed. A variable can hold values of different types at different times.

```
let value = 10;
value = "Hello"; // Allowed
```

**Q4. What is the difference between primitive and non-primitive data types?**

Primitive types represent individual values. Objects, arrays and functions are reference types and are compared by identity.

**Q5. What is type coercion?**

Automatic or manual conversion of one data type into another.

**Q6. What is the difference between == and ===?**

`==` allows type coercion, while `===` checks value and type without coercion.

**Q7. What is hoisting?**

JavaScript processes declarations before executing code in their scope. `var` is initialized as `undefined`, while `let` and `const` remain in the TDZ until initialized.

**Q8. Can we modify a const object?**

Yes. We can modify its properties, but cannot reassign the variable to a different object.

**Q9. What are truthy and falsy values?**

Values that evaluate to true or false when JavaScript converts them into booleans.

**Q10. Why do you prefer const over var?**

`const` provides block scope and prevents accidental reassignment, making code easier to maintain.

# **Part 8 – Practice Assignment**

Here are five questions. I have included the expected answers so you can check your understanding.

### **Assignment 1: Predict the output**

```
console.log(typeof "Hello");
console.log(typeof 100);
console.log(typeof true);
console.log(typeof undefined);
console.log(typeof null);
```

**Answer:**

```
string
number
boolean
undefined
object
```

Note: `typeof null` returning `"object"` is a historical JavaScript behaviour.

### **Assignment 2: Predict the output**

```
let a = 10;
let b = "10";

console.log(a == b);
console.log(a === b);
```

**Answer:**

```
true
false
```

### **Assignment 3: Predict the output**

```
console.log("10" + 5);
console.log("10" - 5);
console.log(true + 5);
console.log(false + 5);
```

**Answer:**

```
105
5
6
5
```

### **Assignment 4: Identify the issue**

```
const user = {
    name: "John"
};

user = {
    name: "David"
};
```

**Answer:** TypeError because a `const` variable cannot be reassigned.

### **Assignment 5: Reverse a string without using built-in reverse methods**

Input:

```
"Playwright"
```

Expected output:

```
"thgirwyalP"
```

**Solution:**

```
function reverseString(str) {
    let result = "";

    for (let i = str.length - 1; i >= 0; i--) {
        result += str[i];
    }

    return result;
}

console.log(reverseString("Playwright"));
```

# **Quick Revision Cheat Sheet**

| Topic         | Remember                                                 |
| ------------- | -------------------------------------------------------- |
| `var`         | Function scope                                           |
| `let`         | Block scope, reassignment allowed                        |
| `const`       | Block scope, reassignment not allowed                    |
| Scope         | Where a variable is accessible                           |
| Hoisting      | Declarations processed before execution                  |
| TDZ           | Cannot access let/const before initialization            |
| Primitive     | String, Number, Boolean, Undefined, Null, BigInt, Symbol |
| Non-primitive | Objects, Arrays, Functions                               |
| Type coercion | Conversion from one type to another                      |
| `==`          | Compares after coercion if needed                        |
| `===`         | Compares value and type                                  |
| Truthy        | Evaluates to true                                        |
| Falsy         | false, 0, "", null, undefined, NaN, etc.                 |

## **Today's completion checklist**

**Week 3 Day 1 progress**

0/6

Understand var, let and const

Understand scope and hoisting

Understand primitive and non-primitive types

Understand type coercion and strict equality

Solve Reverse a String independently

Practise the 10 interview questions

**Today's key takeaway:** Understand how JavaScript stores values, how variables behave and how automatic type conversion works. These are the building blocks for writing reliable TypeScript and Playwright automation code.

**Next lesson – Week 3 Day 2:** JavaScript Operators, Conditions and Loops, with an even/odd coding problem.
