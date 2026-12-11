# **Week 3 – Day 5: JavaScript Objects, Destructuring, Spread/Rest Operators and JSON**

**Today's goal:** Understand how JavaScript stores structured data and how to access, copy, update and pass that data. These concepts are especially important for API testing and Playwright automation.

JavaScript

SDET Interview Prep

60 minutes

## **1. Today's study plan**

| Duration | Topic                             |
| -------- | --------------------------------- |
| 10 min   | Objects fundamentals              |
| 10 min   | Object methods and nested objects |
| 10 min   | Destructuring                     |
| 10 min   | Spread and Rest operators         |
| 10 min   | JSON handling and API examples    |
| 10 min   | Coding practice and revision      |

## **2. What is an Object in JavaScript?**

An object is a collection of data stored in key-value pairs.

For example, an ecommerce application may store customer information like name, email, age and account status.

```
const user = {
    name: "Pankaj",
    email: "pankaj@test.com",
    age: 28,
    isActive: true
};
```

Here:

- `name`, `email`, `age` and `isActive` are keys (properties).
- `"Pankaj"`, `"pankaj@test.com"`, `28` and `true` are values.

### **Object structure**

```
             user
               |
      +--------+--------+
      |        |        |
     name     email     age
      |        |        |
   Pankaj   ...@...     28
```

**Interview answer:**

An object is a non-primitive data type in JavaScript that stores information in key-value pairs. It is commonly used to represent real-world entities such as users, products, orders and API responses.

## **3. Accessing Object Properties**

There are two common ways to access object properties.

### **A. Dot notation**

```
const user = {
    name: "Pankaj",
    age: 28
};

console.log(user.name); // Pankaj
console.log(user.age);  // 28
```

### **B. Bracket notation**

```
console.log(user["name"]); // Pankaj
console.log(user["age"]);  // 28
```

When should we use bracket notation?

When the property name is stored in a variable or contains special characters.

```
const key = "name";

console.log(user[key]); // Pankaj
```

### **Adding and updating properties**

```
const user = {
    name: "Pankaj",
    age: 28
};

// Add property
user.email = "pankaj@test.com";

// Update property
user.age = 29;

console.log(user);
```

### **Deleting properties**

```
delete user.age;

console.log(user);
```

**Interview answer:**

Object properties can be accessed using dot notation or bracket notation. Dot notation is commonly used for fixed property names, while bracket notation is useful when property names are dynamic.

## **4. Nested Objects and Arrays inside Objects**

In real applications, API responses often contain nested objects and arrays.

Example:

```
const order = {
    orderId: 101,
    status: "Confirmed",

    customer: {
        name: "Pankaj",
        email: "pankaj@test.com"
    },

    items: [
        {
            product: "Laptop",
            price: 50000,
            quantity: 1
        },
        {
            product: "Mouse",
            price: 1000,
            quantity: 2
        }
    ],

    payment: {
        method: "UPI",
        status: "Success"
    }
};
```

### **Access nested properties**

```
console.log(order.customer.name);
// Pankaj

console.log(order.payment.status);
// Success

console.log(order.items[0].product);
// Laptop

console.log(order.items[1].quantity);
// 2
```

### **Practical SDET example**

Suppose an API returns an order response. We want to validate the order ID, customer name and payment status.

```
console.log(order.orderId === 101); 
// true

console.log(order.customer.name === "Pankaj");
// true

console.log(order.payment.status === "Success");
// true
```

### **Optional chaining (**`?.`**)**

What happens if a nested property does not exist?

```
const user = {
    name: "Pankaj"
};

console.log(user.address.city);
// TypeError
```

We can use optional chaining:

```
console.log(user.address?.city);
// undefined
```

Optional chaining safely accesses nested properties. If the value before `?.` is `null` or `undefined`, it returns `undefined` instead of throwing an error.

**Interview answer:**

Nested objects allow us to represent complex structured data. Optional chaining (`?.`) helps access nested properties safely without throwing an error when an intermediate property is null or undefined.

## **5. Object Methods**

An object can also contain functions. A function stored inside an object is commonly called a method.

```
const user = {
    name: "Pankaj",

    greet: function() {
        return "Hello " + this.name;
    }
};

console.log(user.greet());
// Hello Pankaj
```

Here:

- `greet` is a method.
- `this.name` accesses the object's `name` property.

A shorter method syntax is also available:

```
const user = {
    name: "Pankaj",

    greet() {
        return `Hello ${this.name}`;
    }
};
```

Remember: arrow functions do not have their own `this`. Be careful when using them as object methods if you expect `this` to refer to the object.

## **6. Object Destructuring**

Important interview concept

Destructuring allows us to extract properties from an object and store them in variables.

### **Without destructuring**

```
const user = {
    name: "Pankaj",
    age: 28,
    email: "pankaj@test.com"
};

const name = user.name;
const age = user.age;
const email = user.email;
```

### **With destructuring**

```
const user = {
    name: "Pankaj",
    age: 28,
    email: "pankaj@test.com"
};

const { name, age, email } = user;

console.log(name);
console.log(age);
console.log(email);
```

Much cleaner!

### **A. Rename variables during destructuring**

```
const user = {
    name: "Pankaj",
    age: 28
};

const { name: userName } = user;

console.log(userName); // Pankaj
```

Here, `name` is the object property and `userName` is the new variable.

### **B. Default values**

```
const user = {
    name: "Pankaj"
};

const { name, role = "Customer" } = user;

console.log(role); // Customer
```

A default value is used when the property is `undefined`.

### **C. Nested object destructuring**

```
const order = {
    orderId: 101,

    payment: {
        method: "UPI",
        status: "Success"
    }
};

const {
    payment: { method, status }
} = order;

console.log(method); // UPI
console.log(status); // Success
```

### **D. Array destructuring**

We can also extract values from arrays.

```
const products = ["Laptop", "Mobile", "Mouse"];

const [first, second, third] = products;

console.log(first);  // Laptop
console.log(second); // Mobile
```

Skip elements:

```
const numbers = [10, 20, 30];

const [first, , third] = numbers;

console.log(first); // 10
console.log(third); // 30
```

### **SDET practical example**

In Playwright, you will frequently see:

```
test('Verify login', async ({ page }) => {
    await page.goto('https://example.com/login');
});
```

Here:

```
async ({ page }) => {
```

The `page` variable is extracted from the object passed by Playwright using object destructuring.

**Interview answer:**

Destructuring is an ES6 feature that allows us to extract values from arrays or properties from objects and assign them to variables. It improves readability and reduces repetitive property access.

## **7. Spread Operator (**`...`**)**

The spread operator expands elements of an array or properties of an object.

### **A. Copy an object**

```
const user = {
    name: "Pankaj",
    age: 28
};

const copiedUser = { ...user };

console.log(copiedUser);
```

### **B. Add properties while copying**

```
const user = {
    name: "Pankaj",
    age: 28
};

const updatedUser = {
    ...user,
    role: "SDET"
};

console.log(updatedUser);
```

Output:

```
{
    name: "Pankaj",
    age: 28,
    role: "SDET"
}
```

### **C. Update existing properties**

```
const user = {
    name: "Pankaj",
    age: 28
};

const updatedUser = {
    ...user,
    age: 29
};

console.log(updatedUser);
```

The later property value overrides the earlier one.

### **D. Merge objects**

```
const personalDetails = {
    name: "Pankaj",
    age: 28
};

const jobDetails = {
    role: "SDET",
    company: "ABC"
};

const employee = {
    ...personalDetails,
    ...jobDetails
};

console.log(employee);
```

### **E. Spread with arrays**

```
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

const result = [...arr1, ...arr2];

console.log(result);
// [1, 2, 3, 4, 5, 6]
```

### **Important: Shallow copy**

Spread creates a shallow copy, not a deep copy.

```
const user = {
    name: "Pankaj",
    address: {
        city: "Mumbai"
    }
};

const copiedUser = { ...user };

copiedUser.address.city = "Pune";

console.log(user.address.city);
// Pune
```

Why did the original object change?

Because the nested `address` object is still shared between both objects.

**Interview answer:**

The spread operator expands elements of an iterable or properties of an object. It is commonly used to copy, merge and update arrays and objects. It creates a shallow copy, so nested objects are not independently copied.

## **8. Rest Operator (**`...`**)**

The rest operator collects multiple values into a single array or object.

Although spread and rest use the same `...` syntax, their purpose is different.

### **A. Rest with function parameters**

```
function calculateTotal(...prices) {
    return prices.reduce((sum, price) => sum + price, 0);
}

console.log(calculateTotal(100, 200, 300));
// 600
```

Here, `...prices` collects all arguments into an array.

### **B. Rest with array destructuring**

```
const numbers = [10, 20, 30, 40, 50];

const [first, second, ...remaining] = numbers;

console.log(first);     // 10
console.log(second);    // 20
console.log(remaining); // [30, 40, 50]
```

### **C. Rest with object destructuring**

```
const user = {
    name: "Pankaj",
    age: 28,
    city: "Mumbai",
    role: "SDET"
};

const { name, ...otherDetails } = user;

console.log(name);
// Pankaj

console.log(otherDetails);
// { age: 28, city: "Mumbai", role: "SDET" }
```

### **Spread vs Rest**

| Spread                        | Rest                                          |
| ----------------------------- | --------------------------------------------- |
| Expands values                | Collects values                               |
| Used in copying and merging   | Used in function parameters and destructuring |
| Example: `[...arr1, ...arr2]` | Example: `function test(...args)`             |

**Interview answer:**

Spread expands an array or object into individual elements or properties. Rest collects multiple elements or properties into a single array or object. Both use the same syntax but serve opposite purposes.

## **9. JSON – JavaScript Object Notation**

Very important for API testing

JSON is a lightweight data format used to exchange data between systems.

For example, when a frontend application calls a backend API, the server commonly returns data in JSON format.

### **JavaScript object**

```
const user = {
    name: "Pankaj",
    age: 28,
    isActive: true
};
```

### **JSON representation**

```
{
    "name": "Pankaj",
    "age": 28,
    "isActive": true
}
```

### **Important JSON rules**

- Keys must be double-quoted strings.
- String values must use double quotes.
- No trailing commas.
- JSON does not support functions or `undefined`.
- JSON supports strings, numbers, booleans, null, arrays and objects.

### **A. JSON.stringify()**

Converts a JavaScript object into a JSON string.

```
const user = {
    name: "Pankaj",
    age: 28
};

const jsonString = JSON.stringify(user);

console.log(jsonString);

console.log(typeof jsonString);
// string
```

### **B. JSON.parse()**

Converts a JSON string into a JavaScript object.

```
const jsonString = '{"name":"Pankaj","age":28}';

const user = JSON.parse(jsonString);

console.log(user.name);
// Pankaj

console.log(typeof user);
// object
```

### **JSON conversion flow**

```
JavaScript Object
       |
       | JSON.stringify()
       v
    JSON String
       |
       | Sent through API
       v
   Server / Client
       |
       | JSON.parse()
       v
JavaScript Object
```

**Interview answer:**

JSON stands for JavaScript Object Notation. It is a lightweight data-interchange format commonly used in API communication. `JSON.stringify()` converts a JavaScript value into a JSON string, while `JSON.parse()` converts a valid JSON string into a JavaScript value.

## **10. Real-world API testing example**

Suppose an ecommerce API returns the following response:

```
const response = {
    status: 200,
    message: "Order fetched successfully",

    data: {
        orderId: 101,
        customer: {
            name: "Pankaj",
            email: "pankaj@test.com"
        },
        items: [
            {
                product: "Laptop",
                price: 50000,
                quantity: 1
            },
            {
                product: "Mouse",
                price: 1000,
                quantity: 2
            }
        ],
        payment: {
            method: "UPI",
            status: "Success"
        }
    }
};
```

### **Task 1: Extract order ID and customer name using destructuring.**

```
const {
    data: {
        orderId,
        customer: { name }
    }
} = response;

console.log(orderId); // 101
console.log(name);    // Pankaj
```

### **Task 2: Calculate the order amount.**

```
const totalAmount = response.data.items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
);

console.log(totalAmount);
// 52000
```

### **Task 3: Extract product names.**

```
const productNames = response.data.items.map(
    item => item.product
);

console.log(productNames);
// ["Laptop", "Mouse"]
```

### **Task 4: Check whether payment succeeded.**

```
const isPaymentSuccessful =
    response.data.payment.status === "Success";

console.log(isPaymentSuccessful);
// true
```

### **Task 5: Create an updated response without modifying the original.**

```
const updatedResponse = {
    ...response,
    data: {
        ...response.data,
        payment: {
            ...response.data.payment,
            status: "Refunded"
        }
    }
};

console.log(updatedResponse.data.payment.status);
// Refunded

console.log(response.data.payment.status);
// Success
```

This example combines nested spread operations to avoid modifying the original objects.

## **11. Playwright API testing example**

Let's apply today's concepts to an API test.

```
import { test, expect } from '@playwright/test';

test('Validate order API response', async ({ request }) => {

    const response = await request.get(
        'https://example.com/api/orders/101'
    );

    expect(response.status()).toBe(200);

    const body = await response.json();

    const {
        orderId,
        customer: { name },
        payment: { status }
    } = body.data;

    expect(orderId).toBe(101);
    expect(name).toBe('Pankaj');
    expect(status).toBe('Success');

    const totalAmount = body.data.items.reduce(
        (total: number, item: any) => {
            return total + item.price * item.quantity;
        },
        0
    );

    expect(totalAmount).toBe(52000);
});
```

What did we use?

| Concept       | Usage                         |
| ------------- | ----------------------------- |
| Object        | API response body             |
| Nested object | Customer and payment          |
| Array         | Order items                   |
| Destructuring | Extract order ID and customer |
| Reduce        | Calculate total amount        |
| Spread        | Create updated test data      |
| JSON          | API response format           |

*Note: The API URL and response structure are illustrative. The example assumes the API returns the stated JSON structure.*

## **12. Coding interview questions – Solved**

### **Problem 1: Count the frequency of each character in a string.**

```
function characterFrequency(str) {
    const frequency = {};

    for (const char of str) {
        frequency[char] = (frequency[char] || 0) + 1;
    }

    return frequency;
}

console.log(characterFrequency("automation"));
```

Output:

```
{
    a: 2,
    u: 1,
    t: 2,
    o: 2,
    m: 1,
    i: 1,
    n: 1
}
```

**Complexity:**

- Time: O(n)
- Space: O(k), where k is the number of distinct characters.

### **Problem 2: Find the employee with the highest salary.**

```
const employees = [
    { name: "Amit", salary: 40000 },
    { name: "Rahul", salary: 60000 },
    { name: "Pankaj", salary: 80000 }
];

const highestPaid = employees.reduce((max, employee) => {
    return employee.salary > max.salary ? employee : max;
});

console.log(highestPaid);
```

Output:

```
{ name: "Pankaj", salary: 80000 }
```

**Complexity:**

- Time: O(n)
- Space: O(1) auxiliary space.

Assumption: The employee array is non-empty.

### **Problem 3: Merge two objects.**

```
const obj1 = {
    name: "Pankaj",
    age: 28
};

const obj2 = {
    role: "SDET",
    city: "Mumbai"
};

const result = {
    ...obj1,
    ...obj2
};

console.log(result);
```

Output:

```
{
    name: "Pankaj",
    age: 28,
    role: "SDET",
    city: "Mumbai"
}
```

### **Problem 4: Remove a property from an object without modifying the original.**

```
const user = {
    name: "Pankaj",
    age: 28,
    password: "secret"
};

const { password, ...safeUser } = user;

console.log(safeUser);
// { name: "Pankaj", age: 28 }
```

This is useful when creating a safe representation of test data. In production, never rely on client-side property removal as a security control.

## **13. Practical assignment – Solved**

Use the following data:

```
const products = [
    {
        id: 1,
        name: "Laptop",
        price: 50000,
        category: "Electronics",
        inStock: true
    },
    {
        id: 2,
        name: "Mobile",
        price: 20000,
        category: "Electronics",
        inStock: false
    },
    {
        id: 3,
        name: "Chair",
        price: 5000,
        category: "Furniture",
        inStock: true
    }
];
```

### **Assignment 1: Extract all product names.**

```
const names = products.map(product => product.name);

console.log(names);
// ["Laptop", "Mobile", "Chair"]
```

### **Assignment 2: Find all available products.**

```
const available = products.filter(
    product => product.inStock
);

console.log(available);
```

### **Assignment 3: Find a product by ID.**

```
const product = products.find(
    product => product.id === 2
);

console.log(product.name);
// Mobile
```

### **Assignment 4: Calculate total price of all products.**

```
const total = products.reduce(
    (sum, product) => sum + product.price,
    0
);

console.log(total);
// 75000
```

### **Assignment 5: Create a new product object with a discount property.**

```
const discountedProducts = products.map(product => ({
    ...product,
    discount: 10
}));

console.log(discountedProducts);
```

### **Assignment 6: Extract product name and price using destructuring.**

```
const { name, price } = products[0];

console.log(name);  // Laptop
console.log(price); // 50000
```

### **Assignment 7: Convert a JavaScript object into JSON and back.**

```
const user = {
    name: "Pankaj",
    role: "SDET"
};

const jsonString = JSON.stringify(user);

const convertedObject = JSON.parse(jsonString);

console.log(convertedObject.name);
// Pankaj
```

## **14. Common interview questions**

**Q1. What is the difference between an object and an array?**

An object stores data using key-value pairs, whereas an array stores an ordered collection of elements accessed using indexes.

**Q2. What is object destructuring?**

It is a way to extract properties from an object and assign them to variables.

**Q3. What is the spread operator?**

It expands values from an array or properties from an object.

**Q4. What is the rest operator?**

It collects multiple values into an array or object.

**Q5. What is the difference between spread and rest?**

Spread expands values; rest collects values.

**Q6. What is shallow copy?**

A shallow copy creates a new outer object, but nested objects are still shared by reference.

**Q7. What is optional chaining?**

It allows safe access to nested properties using `?.`, returning undefined when an intermediate value is null or undefined.

**Q8. What is JSON.stringify()?**

It converts a JavaScript value into a JSON string.

**Q9. What is JSON.parse()?**

It converts a valid JSON string into a JavaScript value.

**Q10. Why is destructuring useful in Playwright?**

It makes it easy to extract fixtures such as `page` and `request` from the fixture object passed to a test callback.

## **15. Quick revision cheat sheet**

| Concept           | Remember                       |
| ----------------- | ------------------------------ |
| Object            | Key-value pairs                |
| Dot notation      | `user.name`                    |
| Bracket notation  | `user["name"]`                 |
| Nested object     | Object inside another object   |
| Optional chaining | `user.address?.city`           |
| Object method     | Function inside object         |
| Destructuring     | Extract object/array values    |
| Spread            | Expand values                  |
| Rest              | Collect values                 |
| Shallow copy      | Nested references are shared   |
| JSON.stringify()  | Object/value → JSON string     |
| JSON.parse()      | JSON string → JavaScript value |

## **16. Today's assessment**

Try these five questions before checking the explanations.

**5-question quiz**

0/5 answered

**Q1. What is the output of this code?**

const user = { name: 'Amit', age: 25 };\
const { name } = user;\
console.log(name);

undefined

Amit

Error

**Q2. What does the spread operator do?**

Collects multiple values

Expands array elements or object properties

Deletes object properties

**Q3. What is the output?**

const user = { name: 'Amit', address: { city: 'Mumbai' } };\
const copy = { ...user };\
copy.address.city = 'Pune';\
console.log(user.address.city);

Mumbai

Pune

undefined

**Q4. Which method converts a JavaScript object into a JSON string?**

JSON.parse()

JSON.stringify()

Object.entries()

**Q5. In Playwright, what does this syntax use?**

test('Login', async ({ page }) => { });

Array destructuring

Object destructuring

Rest operator

Submit answers

## **17. What you should remember for SDET interviews**

Focus on these concepts:

1. Object vs array.
2. Nested objects and optional chaining.
3. Object and array destructuring.
4. Spread vs Rest operators.
5. Shallow copy vs deep copy.
6. JSON parsing and serialization.
7. Extracting and validating nested API response data.
8. Using destructuring with Playwright fixtures.

**Next lesson – Week 3 Day 6:** JavaScript Strings, String Methods, Template Literals and Practical String Coding Problems for SDET interviews.
