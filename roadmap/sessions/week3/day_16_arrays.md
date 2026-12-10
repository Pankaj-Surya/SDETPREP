# **Week 3 – Day 4: JavaScript Arrays and Array Methods**

**Today's topics:** Array fundamentals, accessing and modifying elements, `map()`, `filter()`, `reduce()`, `find()`, `some()`, `every()`, `forEach()`, and practical SDET examples.

**Goal:** Learn how to work with arrays efficiently because API responses, test data, product lists and test results frequently use arrays.

JavaScript

SDET Interview Prep

60 minutes

## **1. Today's study plan**

| Duration | Topic                           |
| -------- | ------------------------------- |
| 10 min   | Array fundamentals              |
| 10 min   | Add, remove and update elements |
| 15 min   | Important array methods         |
| 10 min   | SDET practical examples         |
| 10 min   | Coding problems                 |
| 5 min    | Interview revision              |

## **2. What is an Array?**

An array is a data structure used to store multiple values in a single variable.

For example, an ecommerce application may have multiple products in a cart.

Without an array:

```
const product1 = "Laptop";
const product2 = "Mobile";
const product3 = "Headphones";
```

With an array:

```
const products = ["Laptop", "Mobile", "Headphones"];
```

### **Array structure**

```
          products
             |
             v
     +---------+---------+---------+
     | Laptop  | Mobile  | Headphones |
     +---------+---------+---------+
         0         1         2
       Index     Index     Index
```

Important points:

- Array index starts from `0`.
- Arrays can store multiple values.
- Arrays can contain different data types.
- Arrays are zero-indexed and have a `length` property.
- JavaScript arrays are dynamic in size.

```
const data = ["Pankaj", 25, true, null];

console.log(data.length); // 4
console.log(data[0]);     // Pankaj
console.log(data[2]);     // true
console.log(data[4]);     // undefined
```

**Interview answer:**

An array is a collection used to store multiple values in a single variable. JavaScript arrays are zero-indexed, dynamically sized and can contain values of different data types.

## **3. Access, Add, Update and Remove Elements**

These are basic array operations you should know before learning array methods.

### **A. Access elements**

```
const fruits = ["Apple", "Banana", "Mango"];

console.log(fruits[0]); // Apple
console.log(fruits[1]); // Banana
console.log(fruits[2]); // Mango
```

Access the last element:

```
console.log(fruits[fruits.length - 1]); // Mango
```

### **B. Add elements**

**push()** – Adds an element at the end.

```
const fruits = ["Apple", "Banana"];

fruits.push("Mango");

console.log(fruits);
// ["Apple", "Banana", "Mango"]
```

**unshift()** – Adds an element at the beginning.

```
const fruits = ["Apple", "Banana"];

fruits.unshift("Orange");

console.log(fruits);
// ["Orange", "Apple", "Banana"]
```

### **C. Remove elements**

**pop()** – Removes the last element.

```
const fruits = ["Apple", "Banana", "Mango"];

fruits.pop();

console.log(fruits);
// ["Apple", "Banana"]
```

**shift()** – Removes the first element.

```
const fruits = ["Apple", "Banana", "Mango"];

fruits.shift();

console.log(fruits);
// ["Banana", "Mango"]
```

### **D. Update elements**

```
const fruits = ["Apple", "Banana", "Mango"];

fruits[1] = "Orange";

console.log(fruits);
// ["Apple", "Orange", "Mango"]
```

### **Quick comparison**

| Method      | Operation             | Modifies original array? |
| ----------- | --------------------- | ------------------------ |
| `push()`    | Add at end            | Yes                      |
| `pop()`     | Remove from end       | Yes                      |
| `unshift()` | Add at beginning      | Yes                      |
| `shift()`   | Remove from beginning | Yes                      |

**Interview answer:**

JavaScript provides methods such as `push`, `pop`, `shift` and `unshift` to add or remove array elements. These methods modify the original array.

## **4. Important Array Methods**

High priority for SDET interviews

Let's understand each method using one common ecommerce example.

Assume we have this array:

```
const products = [
    { name: "Laptop", price: 50000, inStock: true },
    { name: "Mobile", price: 20000, inStock: false },
    { name: "Headphones", price: 2000, inStock: true },
    { name: "Keyboard", price: 1500, inStock: true }
];
```

### **A. forEach() – Iterate over array**

Used when we want to perform an operation on each element.

```
products.forEach((product) => {
    console.log(product.name);
});
```

Output:

```
Laptop
Mobile
Headphones
Keyboard
```

Important:

- Executes a callback for each element.
- Does not return a new array.
- Returns `undefined`.
- Cannot stop early using `break` like a regular loop.

**Use case:** Print each product or execute an action for each test result.

### **B. map() – Transform elements**

Used when we want to create a new array by transforming each element.

```
const productNames = products.map((product) => {
    return product.name;
});

console.log(productNames);
```

Output:

```
["Laptop", "Mobile", "Headphones", "Keyboard"]
```

We can also use shorter arrow syntax:

```
const prices = products.map(product => product.price);

console.log(prices);
// [50000, 20000, 2000, 1500]
```

Important:

- Returns a new array.
- Original array remains unchanged if the callback doesn't mutate its elements.
- Output array has the same number of elements as the input array.

**Use case:** Extract product names or transform API response data.

### **C. filter() – Filter elements**

Used when we want to select elements based on a condition.

Example: Get only products that are in stock.

```
const availableProducts = products.filter(product => {
    return product.inStock === true;
});

console.log(availableProducts);
```

Output:

```
[
    { name: "Laptop", price: 50000, inStock: true },
    { name: "Headphones", price: 2000, inStock: true },
    { name: "Keyboard", price: 1500, inStock: true }
]
```

Another example: Products above ₹5,000.

```
const expensiveProducts = products.filter(
    product => product.price > 5000
);
```

Important:

- Returns a new array.
- May return an empty array if no elements match.
- Original array remains unchanged unless callback code mutates it.

**Use case:** Filter failed test cases, available products or active users.

### **D. find() – Find first matching element**

Used when we want the first element that satisfies a condition.

```
const product = products.find(
    product => product.name === "Mobile"
);

console.log(product);
```

Output:

```
{ name: "Mobile", price: 20000, inStock: false }
```

What if the element does not exist?

```
const result = products.find(
    product => product.name === "Tablet"
);

console.log(result); // undefined
```

Important:

- Returns the first matching element.
- Returns `undefined` if no match is found.
- Does not return an array.

**Use case:** Find a specific user, order or product from an API response.

### **E. reduce() – Calculate a single result**

Used when we want to combine all array elements into a single value.

Example: Calculate total cart price.

```
const prices = [1000, 2000, 3000];

const total = prices.reduce((sum, price) => {
    return sum + price;
}, 0);

console.log(total); // 6000
```

Understand the execution:

```
Initial sum = 0

Iteration 1:
sum = 0 + 1000 = 1000

Iteration 2:
sum = 1000 + 2000 = 3000

Iteration 3:
sum = 3000 + 3000 = 6000

Final result = 6000
```

Here:

- `sum` is the accumulator.
- `price` is the current element.
- `0` is the initial accumulator value.

**SDET use case:** Calculate total order amount, total failed tests or total API response values.

### **F. some() – Check whether at least one element matches**

Returns `true` if at least one element satisfies the condition.

Example: Check whether any product is out of stock.

```
const hasOutOfStockProduct = products.some(
    product => product.inStock === false
);

console.log(hasOutOfStockProduct); // true
```

**Use case:** Check whether at least one test case failed.

### **G. every() – Check whether all elements match**

Returns `true` only when every element satisfies the condition.

Example: Check whether all products are in stock.

```
const allProductsAvailable = products.every(
    product => product.inStock === true
);

console.log(allProductsAvailable); // false
```

**Use case:** Check whether all API records have valid IDs or all tests passed.

## **5. Most important methods – Comparison**

This is one of the most useful tables for interview revision.

| Method      | Purpose                           | Returns                   |
| ----------- | --------------------------------- | ------------------------- |
| `forEach()` | Execute operation on each element | `undefined`               |
| `map()`     | Transform elements                | New array                 |
| `filter()`  | Select matching elements          | New array                 |
| `find()`    | Find first matching element       | Element / undefined       |
| `reduce()`  | Combine elements                  | Single accumulated result |
| `some()`    | Check if at least one matches     | Boolean                   |
| `every()`   | Check if all match                | Boolean                   |

### **Remember with this shortcut**

```
forEach() → Do something
map()     → Transform
filter()  → Select multiple
find()    → Find first
reduce()  → Calculate one result
some()    → At least one?
every()   → All?
```

## **6. Other useful array methods**

### **includes() – Check whether a value exists**

```
const browsers = ["Chrome", "Firefox", "Edge"];

console.log(browsers.includes("Chrome")); // true
console.log(browsers.includes("Safari")); // false
```

### **indexOf() – Find element index**

```
const browsers = ["Chrome", "Firefox", "Edge"];

console.log(browsers.indexOf("Firefox")); // 1
console.log(browsers.indexOf("Safari"));  // -1
```

### **slice() – Extract part of an array**

Does not modify the original array.

```
const numbers = [10, 20, 30, 40, 50];

const result = numbers.slice(1, 4);

console.log(result);  // [20, 30, 40]
console.log(numbers); // [10, 20, 30, 40, 50]
```

The ending index is excluded.

### **splice() – Add or remove elements**

Modifies the original array.

```
const numbers = [10, 20, 30, 40];

numbers.splice(1, 2);

console.log(numbers); // [10, 40]
```

Here:

- First argument `1`: starting index.
- Second argument `2`: number of elements to remove.

### **sort() – Sort array**

```
const names = ["Pankaj", "Amit", "Rahul"];

names.sort();

console.log(names);
// ["Amit", "Pankaj", "Rahul"]
```

**Important numerical sorting trap:**

By default, `sort()` converts values to strings and sorts them lexicographically.

```
const numbers = [10, 2, 30, 4];

numbers.sort();

console.log(numbers);
// [10, 2, 30, 4]
```

For numerical sorting, provide a comparator:

```
const numbers = [10, 2, 30, 4];

numbers.sort((a, b) => a - b);

console.log(numbers);
// [2, 4, 10, 30]
```

Descending order:

```
numbers.sort((a, b) => b - a);
```

### **Important: Mutating vs non-mutating methods**

| Method      | Modifies original array? |
| ----------- | ------------------------ |
| `push()`    | Yes                      |
| `pop()`     | Yes                      |
| `shift()`   | Yes                      |
| `unshift()` | Yes                      |
| `splice()`  | Yes                      |
| `sort()`    | Yes                      |
| `reverse()` | Yes                      |
| `map()`     | No                       |
| `filter()`  | No                       |
| `slice()`   | No                       |
| `concat()`  | No                       |
| `find()`    | No                       |
| `reduce()`  | No                       |

Note: Non-mutating methods return a new result, but a new array containing objects still holds references to the same objects. Mutating an object through one of those references can affect the original data.

## **7. Real-world SDET examples**

### **Example 1: Validate API response using map()**

Suppose an API returns a list of users.

```
const users = [
    { id: 1, name: "Amit", active: true },
    { id: 2, name: "Rahul", active: false },
    { id: 3, name: "Pankaj", active: true }
];

const userNames = users.map(user => user.name);

console.log(userNames);
// ["Amit", "Rahul", "Pankaj"]
```

### **Example 2: Filter failed test cases**

```
const testResults = [
    { test: "Login", status: "Passed" },
    { test: "Cart", status: "Failed" },
    { test: "Payment", status: "Passed" },
    { test: "Checkout", status: "Failed" }
];

const failedTests = testResults.filter(
    test => test.status === "Failed"
);

console.log(failedTests);
```

Output:

```
[
    { test: "Cart", status: "Failed" },
    { test: "Checkout", status: "Failed" }
]
```

### **Example 3: Calculate total cart amount using reduce()**

```
const cart = [
    { product: "Laptop", price: 50000, quantity: 1 },
    { product: "Mouse", price: 1000, quantity: 2 },
    { product: "Keyboard", price: 2000, quantity: 1 }
];

const totalAmount = cart.reduce((total, item) => {
    return total + (item.price * item.quantity);
}, 0);

console.log(totalAmount); // 54000
```

### **Example 4: Check whether all API records have IDs**

```
const users = [
    { id: 1, name: "Amit" },
    { id: 2, name: "Rahul" },
    { id: 3, name: "Pankaj" }
];

const allHaveIds = users.every(user => user.id !== undefined);

console.log(allHaveIds); // true
```

### **Example 5: Check whether any test failed**

```
const results = ["Passed", "Passed", "Failed", "Passed"];

const hasFailure = results.some(
    status => status === "Failed"
);

console.log(hasFailure); // true
```

## **8. Playwright practical example**

Let's use array methods with Playwright to validate multiple products.

```
import { test, expect } from '@playwright/test';

test('Verify product names', async ({ page }) => {
    await page.goto('https://example.com/products');

    const productNames = await page
        .locator('.product-name')
        .allTextContents();

    console.log(productNames);

    expect(productNames.length).toBeGreaterThan(0);

    const hasLaptop = productNames.some(
        name => name.trim() === 'Laptop'
    );

    expect(hasLaptop).toBeTruthy();
});
```

What is happening?

1. `allTextContents()` returns an array of product names.
2. `some()` checks whether Laptop exists.
3. `expect()` validates the result.

Another example: Check all product names are non-empty.

```
const productNames = await page
    .locator('.product-name')
    .allTextContents();

const allNamesPresent = productNames.every(
    name => name.trim().length > 0
);

expect(allNamesPresent).toBeTruthy();
```

This is useful when testing product listing pages, search results and API responses.

## **9. Coding interview problems – Solved**

These are common beginner-level JavaScript coding questions.

### **Problem 1: Find the sum of all array elements**

```
function findSum(numbers) {
    return numbers.reduce((sum, number) => sum + number, 0);
}

console.log(findSum([10, 20, 30, 40]));
// 100
```

**Complexity:**

- Time: O(n)
- Space: O(1) auxiliary space.

### **Problem 2: Find the largest number in an array**

```
function findLargest(numbers) {
    return numbers.reduce((max, number) => {
        return number > max ? number : max;
    }, numbers[0]);
}

console.log(findLargest([10, 50, 20, 80, 30]));
// 80
```

**Complexity:**

- Time: O(n)
- Space: O(1) auxiliary space.

Assumption: The input array is non-empty.

### **Problem 3: Count even and odd numbers**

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
// { even: 3, odd: 3 }
```

**Complexity:**

- Time: O(n)
- Space: O(1) auxiliary space.

### **Problem 4: Remove duplicate elements from an array**

```
function removeDuplicates(numbers) {
    return [...new Set(numbers)];
}

console.log(removeDuplicates([1, 2, 2, 3, 4, 4, 5]));
// [1, 2, 3, 4, 5]
```

**Complexity:**

- Time: O(n) expected.
- Space: O(n).

### **Problem 5: Find the second largest distinct number**

```
function secondLargest(numbers) {
    let largest = -Infinity;
    let second = -Infinity;

    for (const number of numbers) {
        if (number > largest) {
            second = largest;
            largest = number;
        } else if (number < largest && number > second) {
            second = number;
        }
    }

    return second === -Infinity ? undefined : second;
}

console.log(secondLargest([10, 50, 20, 80, 30]));
// 50
```

**Complexity:**

- Time: O(n)
- Space: O(1) auxiliary space.

Assumption: We want the second largest distinct value. If no such value exists, return `undefined`.

### **Problem 6: Find common elements in two arrays**

```
function findCommon(arr1, arr2) {
    return arr1.filter(number => arr2.includes(number));
}

console.log(findCommon([1, 2, 3, 4], [3, 4, 5, 6]));
// [3, 4]
```

**Complexity:**

- Time: O(n × m) in this implementation.
- Space: O(k) for the output, where k is the number of matching elements.

## **10. TypeScript example**

In TypeScript, we can define the data type of array elements.

```
const prices: number[] = [1000, 2000, 3000];

const total: number = prices.reduce(
    (sum, price) => sum + price,
    0
);

console.log(total); // 6000
```

For object arrays:

```
interface Product {
    name: string;
    price: number;
    inStock: boolean;
}

const products: Product[] = [
    { name: "Laptop", price: 50000, inStock: true },
    { name: "Mobile", price: 20000, inStock: false }
];

const availableProducts: Product[] = products.filter(
    product => product.inStock
);
```

This is useful in automation frameworks where API response structures and test data should have defined types.

## **11. Common interview questions and answers**

**Q1. What is the difference between map() and forEach()?**

`map()` returns a new array after transforming elements. `forEach()` executes an operation for each element and returns `undefined`.

**Q2. What is the difference between filter() and find()?**

`filter()` returns all matching elements in a new array. `find()` returns only the first matching element.

**Q3. What is reduce() used for?**

It processes array elements and combines them into a single accumulated result, such as a sum or total price.

**Q4. What is the difference between some() and every()?**

`some()` returns true if at least one element matches. `every()` returns true only if all elements match.

**Q5. Does map() modify the original array?**

No. It creates a new array. However, if the callback mutates an object referenced by an element, that object can still be changed.

**Q6. What does find() return if no element matches?**

`undefined`.

**Q7. What is the difference between slice() and splice()?**

`slice()` extracts elements without modifying the original array. `splice()` adds or removes elements and modifies the original array.

**Q8. How do you remove duplicates from an array?**

One simple approach is:

```
const unique = [...new Set([1, 2, 2, 3, 3])];
```

**Q9. Why does sort() give unexpected results for numbers?**

By default, it sorts values as strings. Use `(a, b) => a - b` for ascending numerical sorting.

**Q10. Which array methods are useful in automation testing?**

`map`, `filter`, `find`, `some`, `every` and `reduce` are useful for processing API responses, validating test results, extracting data and calculating totals.

## **12. Practical assignment – Solved**

Use the following ecommerce order data:

```
const orders = [
    { id: 101, amount: 1000, status: "Completed" },
    { id: 102, amount: 2000, status: "Failed" },
    { id: 103, amount: 1500, status: "Completed" },
    { id: 104, amount: 3000, status: "Pending" },
    { id: 105, amount: 2500, status: "Failed" }
];
```

### **Assignment 1: Get all completed orders.**

```
const completedOrders = orders.filter(
    order => order.status === "Completed"
);

console.log(completedOrders);
```

**Expected:** Orders 101 and 103.

### **Assignment 2: Get only order IDs.**

```
const orderIds = orders.map(order => order.id);

console.log(orderIds);
// [101, 102, 103, 104, 105]
```

### **Assignment 3: Find order 103.**

```
const order = orders.find(order => order.id === 103);

console.log(order);
```

**Expected:**

```
{ id: 103, amount: 1500, status: "Completed" }
```

### **Assignment 4: Calculate total amount of all orders.**

```
const totalAmount = orders.reduce(
    (sum, order) => sum + order.amount,
    0
);

console.log(totalAmount); // 10000
```

### **Assignment 5: Check whether any order failed.**

```
const hasFailedOrder = orders.some(
    order => order.status === "Failed"
);

console.log(hasFailedOrder); // true
```

### **Assignment 6: Check whether all orders are completed.**

```
const allCompleted = orders.every(
    order => order.status === "Completed"
);

console.log(allCompleted); // false
```

### **Assignment 7: Calculate total amount of completed orders only.**

```
const completedAmount = orders
    .filter(order => order.status === "Completed")
    .reduce((sum, order) => sum + order.amount, 0);

console.log(completedAmount); // 2500
```

This is a very common interview pattern: **filter first, then reduce.**

## **13. Quick revision cheat sheet**

| Method       | One-line meaning                | Returns                |
| ------------ | ------------------------------- | ---------------------- |
| `forEach()`  | Perform action on every element | undefined              |
| `map()`      | Transform every element         | Array                  |
| `filter()`   | Select matching elements        | Array                  |
| `find()`     | Find first matching element     | Element / undefined    |
| `reduce()`   | Combine elements                | Single value           |
| `some()`     | At least one matches?           | Boolean                |
| `every()`    | All match?                      | Boolean                |
| `includes()` | Does value exist?               | Boolean                |
| `slice()`    | Extract elements                | New array              |
| `splice()`   | Add/remove elements             | Removed elements array |
| `sort()`     | Sort elements                   | Same array, modified   |

## **14. Today's assessment**

**5-question quiz**

0/5 answered

**Q1. Which method creates a new array by transforming every element?**

forEach()

map()

find()

**Q2. Which method returns only the first matching element?**

filter()

reduce()

find()

**Q3. What is the output of [10, 2, 30].sort()?**

[2, 10, 30]

[10, 2, 30]

[30, 10, 2]

**Q4. Which method checks whether every element satisfies a condition?**

some()

every()

filter()

**Q5. What is the result of [1, 2, 3].reduce((sum, n) => sum + n, 0)?**

3

5

6

Submit answers

## **15. What you should remember for interviews**

Prioritize these concepts:

1. Difference between `map()` and `forEach()`.
2. Difference between `filter()` and `find()`.
3. How `reduce()` works with an accumulator.
4. Difference between `some()` and `every()`.
5. Difference between `slice()` and `splice()`.
6. How to remove duplicates using `Set`.
7. How to process API response arrays in Playwright.

**Next lesson – Week 3 Day 5:** JavaScript Objects, Destructuring, Spread/Rest Operators and JSON Handling, with practical API testing and Playwright examples.
