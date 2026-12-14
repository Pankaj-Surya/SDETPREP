# **Week 4 – Day 3: Async/Await and Error Handling in JavaScript**

**Today's topics:** `async`, `await`, `try`, `catch`, `finally` and converting Promise chains into async/await.

**Goal:** Learn to write clean asynchronous JavaScript code and handle API failures effectively in Playwright automation.

## **1. Today's 60-minute schedule**

| Time        | Activity                                 |
| ----------- | ---------------------------------------- |
| 11:00–11:10 | Async/await fundamentals                 |
| 11:10–11:25 | Error handling with try/catch/finally    |
| 11:25–11:40 | Playwright and real-world SDET scenarios |
| 11:40–12:00 | Coding practice and revision             |

## **2. Why do we need async/await?**

In Day 2, we learned how to handle asynchronous operations using Promises.

Consider this example:

```
function getOrder() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Order details received");
    }, 2000);
  });
}

getOrder()
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log(error);
  });
```

This works, but when multiple asynchronous operations depend on each other, Promise chaining can become difficult to read.

For example:

1. Get the user.
2. Get the user's cart.
3. Calculate the total.
4. Place the order.
5. Confirm the payment.

Async/await makes this code easier to understand by allowing us to write asynchronous operations in a sequential-looking style.

**Definition for interview:**

Async/await is a JavaScript syntax built on Promises that makes asynchronous code easier to write and read. It allows us to write code that looks synchronous while still executing asynchronously.

## **3. Understanding&#x20;**`async`

The `async` keyword is used before a function.

An async function always returns a Promise.

Example:

```
async function getMessage() {
  return "Hello JavaScript";
}

const result = getMessage();

console.log(result);
```

Output (conceptually):

```
Promise {<fulfilled>: "Hello JavaScript"}
```

Even though we returned a normal string, JavaScript automatically wraps it in a fulfilled Promise.

Compare:

```
function normalFunction() {
  return "Hello";
}

async function asyncFunction() {
  return "Hello";
}

console.log(normalFunction());
console.log(asyncFunction());
```

The first function returns a string. The second returns a Promise.

**Remember:** An async function always returns a Promise, even when you return a normal value.

## **4. Understanding&#x20;**`await`

The `await` keyword is used inside an async function to wait for a Promise to settle.

Example:

```
function getOrder() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Order received");
    }, 2000);
  });
}

async function displayOrder() {
  console.log("Start");

  const result = await getOrder();

  console.log(result);
  console.log("End");
}

displayOrder();
```

Output:

```
Start
Order received
End
```

Explanation:

1. `displayOrder()` starts executing.
2. `"Start"` is printed.
3. JavaScript reaches `await getOrder()`.
4. The async function pauses until the Promise settles.
5. Once fulfilled, the result is assigned to `result`.
6. The remaining statements execute.

**How await works**

**Async function starts**

**Encounter await**

**Wait for Promise to settle**

The async function is suspended; JavaScript can execute other work.

**Fulfilled**

Continue with result

**Rejected**

Throw an error

**Important interview point:** `await` does not block the entire JavaScript thread. It suspends the current async function until the awaited Promise settles.

## **5. Convert Promise chaining into async/await**

Let's compare both approaches.

**Using Promise chaining:**

```
function getUser() {
  return Promise.resolve({ id: 101, name: "Rahul" });
}

function getOrders(userId) {
  return Promise.resolve(["Order 1", "Order 2"]);
}

getUser()
  .then((user) => {
    console.log(user.name);
    return getOrders(user.id);
  })
  .then((orders) => {
    console.log(orders);
  })
  .catch((error) => {
    console.log(error);
  });
```

**Using async/await:**

```
async function displayUserOrders() {
  try {
    const user = await getUser();

    console.log(user.name);

    const orders = await getOrders(user.id);

    console.log(orders);
  } catch (error) {
    console.log(error);
  }
}

displayUserOrders();
```

Output:

```
Rahul
["Order 1", "Order 2"]
```

The async/await version is easier to read, especially when operations depend on each other.

## **6. Error handling using try/catch/finally**

Asynchronous operations can fail for several reasons:

- Network failure.
- API returns an error.
- Invalid test data.
- Database connection failure.
- Payment service unavailable.

We use `try`, `catch` and `finally` to handle errors.

### **A. try block**

Contains code that might throw an error.

### **B. catch block**

Handles the error if something fails inside the try block.

### **C. finally block**

Executes whether the operation succeeds or fails. Useful for cleanup.

Example:

```
async function processPayment() {
  try {
    console.log("Processing payment");

    const result = await Promise.reject(
      new Error("Payment declined")
    );

    console.log(result);
  } catch (error) {
    console.log("Error:", error.message);
  } finally {
    console.log("Payment process completed");
  }
}

processPayment();
```

Output:

```
Processing payment
Error: Payment declined
Payment process completed
```

### **What happens when there is no error?**

```
async function processPayment() {
  try {
    const result = await Promise.resolve(
      "Payment successful"
    );

    console.log(result);
  } catch (error) {
    console.log("Payment failed");
  } finally {
    console.log("Payment flow completed");
  }
}

processPayment();
```

Output:

```
Payment successful
Payment flow completed
```

**Remember:**

| Keyword | Responsibility           |
| ------- | ------------------------ |
| try     | Execute risky operations |
| catch   | Handle errors            |
| finally | Execute cleanup          |

## **7. Handling different types of errors**

In automation, simply catching an error is not enough. We should understand what failed.

Consider this example:

```
async function getProduct(productId) {
  try {
    const response = await fetch(
      `https://example.com/api/products/${productId}`
    );

    if (!response.ok) {
      throw new Error(
        `API failed with status ${response.status}`
      );
    }

    const product = await response.json();

    console.log(product);
    return product;

  } catch (error) {
    console.log("Unable to fetch product:", error.message);
    throw error;

  } finally {
    console.log("Product API execution completed");
  }
}
```

Notice these two important things:

1. `fetch()` generally rejects for network-level failures, but HTTP errors such as 404 or 500 do not automatically reject. We check `response.ok`.
2. We use `throw error` after logging because we don't want to silently hide the failure.

**SDET interview point:** In automation frameworks, avoid swallowing exceptions. Log useful information and rethrow errors when the test should fail.

## **8. Real-world SDET example: E-commerce checkout**

Let's automate an order workflow.

Scenario:

1. Fetch product details.
2. Validate product availability.
3. Place an order.
4. Verify order confirmation.

```
import { test, expect } from "@playwright/test";

test("Complete order workflow", async ({ request }) => {
  try {
    // Step 1: Fetch product
    const productResponse = await request.get(
      "https://example.com/api/products/101"
    );

    expect(productResponse.status()).toBe(200);

    const product = await productResponse.json();

    // Step 2: Validate availability
    expect(product.stock).toBeGreaterThan(0);

    // Step 3: Place order
    const orderResponse = await request.post(
      "https://example.com/api/orders",
      {
        data: {
          productId: product.id,
          quantity: 1
        }
      }
    );

    expect(orderResponse.status()).toBe(201);

    const order = await orderResponse.json();

    // Step 4: Verify confirmation
    expect(order.status).toBe("CONFIRMED");

  } catch (error) {
    console.error("Checkout test failed:", error);
    throw error;
  }
});
```

The endpoint is illustrative; replace it with your application's actual API.

**What should you explain in an interview?**

"I use async/await in Playwright because browser interactions and API operations are asynchronous. I await each operation before validating its result. I use try/catch for meaningful error logging, and rethrow errors so Playwright correctly marks the test as failed."

## **9. Common mistakes in async/await**

### **Mistake 1: Forgetting await**

Incorrect:

```
async function getOrder() {
  const order = getOrderFromAPI();

  console.log(order);
}
```

Here, `order` contains a Promise, not the resolved order data.

Correct:

```
async function getOrder() {
  const order = await getOrderFromAPI();

  console.log(order);
}
```

### **Mistake 2: Not handling errors**

```
async function getData() {
  const result = await fetchData();
  return result;
}
```

This function can reject if `fetchData()` fails. The caller must handle that rejection or deliberately allow it to propagate.

### **Mistake 3: Using await without async in ordinary functions**

Incorrect:

```
function getData() {
  const result = await fetchData();
}
```

Correct:

```
async function getData() {
  const result = await fetchData();
}
```

Note: Modern JavaScript also permits top-level `await` in ES modules, but not in ordinary non-async functions.

### **Mistake 4: Thinking await blocks everything**

It does not block the entire JavaScript thread. It suspends only the current async function.

### **Mistake 5: Ignoring returned Promises**

Incorrect:

```
async function testOrder() {
  validateOrder();
}
```

If `validateOrder()` is asynchronous, the test may finish before its result is handled.

Correct:

```
async function testOrder() {
  await validateOrder();
}
```

## **10. Coding practice – solved assignments**

### **Assignment 1: Convert Promise chain to async/await**

Given:

```
function getUser() {
  return Promise.resolve({
    id: 101,
    name: "Rahul"
  });
}

getUser().then((user) => {
  console.log(user.name);
});
```

**Solution:**

```
async function displayUser() {
  const user = await getUser();

  console.log(user.name);
}

displayUser();
```

Output:

```
Rahul
```

### **Assignment 2: Handle rejected Promise**

Create a function that rejects with `"Invalid credentials"` and handle the error using try/catch.

**Solution:**

```
function login() {
  return Promise.reject(
    new Error("Invalid credentials")
  );
}

async function validateLogin() {
  try {
    const result = await login();
    console.log(result);
  } catch (error) {
    console.log(error.message);
  }
}

validateLogin();
```

Output:

```
Invalid credentials
```

### **Assignment 3: Create an async order function**

Requirements:

1. Accept an order amount.
2. Reject if the amount is less than or equal to zero.
3. Otherwise return order confirmation.
4. Handle errors.

**Solution:**

```
async function placeOrder(amount) {
  try {
    if (amount <= 0) {
      throw new Error("Invalid order amount");
    }

    return {
      status: "CONFIRMED",
      amount: amount
    };

  } catch (error) {
    console.log("Order failed:", error.message);
    throw error;
  }
}

async function executeOrder() {
  try {
    const order = await placeOrder(1500);

    console.log(order);

  } catch (error) {
    console.log("Test failed:", error.message);
  }
}

executeOrder();
```

Output:

```
{ status: "CONFIRMED", amount: 1500 }
```

### **Assignment 4: Create a delay function using async/await**

Requirements:

1. Create a delay function.
2. Wait for two seconds.
3. Print `"Test execution completed"`.

**Solution:**

```
function delay(ms) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

async function executeTest() {
  console.log("Test started");

  await delay(2000);

  console.log("Test execution completed");
}

executeTest();
```

Output:

```
Test started
Test execution completed
```

### **Assignment 5: Handle API response failure**

Requirements:

1. Call an API.
2. Validate the HTTP status.
3. Throw an error if the response is unsuccessful.
4. Handle the error.

**Solution:**

```
async function getProduct() {
  try {
    const response = await fetch(
      "https://example.com/api/products/101"
    );

    if (!response.ok) {
      throw new Error(
        `Request failed: ${response.status}`
      );
    }

    const product = await response.json();

    return product;

  } catch (error) {
    console.log("API error:", error.message);
    throw error;
  }
}

async function testProduct() {
  try {
    const product = await getProduct();

    console.log("Product:", product);

  } catch (error) {
    console.log("Product test failed");
  }
}

testProduct();
```

## **11. Important interview questions and answers**

**Q1. What is async/await?**

Async/await is syntax built on Promises that makes asynchronous JavaScript code easier to read and maintain.

**Q2. What does an async function return?**

An async function always returns a Promise.

**Q3. What is the purpose of await?**

It suspends the current async function until the awaited Promise settles and gives us its fulfillment value. If the Promise rejects, the rejection is thrown as an exception.

**Q4. What is the difference between Promise chaining and async/await?**

Both handle asynchronous operations. Promise chaining uses `.then()` and `.catch()`, while async/await provides a more sequential-looking syntax and works naturally with try/catch.

**Q5. Does await block the JavaScript thread?**

No. It suspends the current async function, allowing other JavaScript work to continue.

**Q6. How do you handle errors in async/await?**

Using try/catch/finally. The catch block handles errors, and finally is used for cleanup.

**Q7. What happens if an awaited Promise rejects?**

The rejection is thrown at the await expression. It can be handled using try/catch or propagated to the caller.

**Q8. Why should we rethrow errors in automation?**

To ensure failures are not silently ignored and the test runner correctly reports the test as failed.

**Q9. Can we use await outside an async function?**

Yes, at the top level of supported JavaScript ES modules. Otherwise, use it inside an async function.

**Q10. What is the difference between return and return await inside try/catch?**

In general, `return promise` is sufficient to return a Promise. But `return await promise` inside a try block allows a rejection to be caught by that function's catch block.

Example:

```
async function getData() {
  try {
    return await fetchData();
  } catch (error) {
    console.log("Caught here");
    throw error;
  }
}
```

## **12. Quick revision notes**

| Concept          | Explanation                                   |
| ---------------- | --------------------------------------------- |
| async            | Makes a function return a Promise             |
| await            | Waits for a Promise inside an async function  |
| try              | Contains potentially failing operations       |
| catch            | Handles errors                                |
| finally          | Runs cleanup regardless of success or failure |
| throw            | Creates or propagates an error                |
| Promise chaining | Uses then/catch                               |
| Async/await      | Cleaner syntax for Promise-based code         |
| Rethrow          | Propagates error to the caller                |

## **13. Today's assessment**

Test your understanding with these five questions.

**Week 4 Day 3 – Quiz**

0/5 answered

**1. What does an async function always return?**

String

Promise

Boolean

**2. What happens when JavaScript encounters await?**

Entire JavaScript thread stops

Current async function suspends

Promise is automatically rejected

**3. How do you handle a rejected Promise when using await?**

try/catch

if/else only

for loop

**4. What happens if you forget await on an asynchronous function?**

You always get the final result

You may receive a Promise instead of the result

The Promise is automatically cancelled

**5. Why rethrow an error in a Playwright test?**

To hide the error

To ensure the failure propagates to the test runner

To make the test pass

Submit answers

## **14. Day 3 completion checklist**

- I can explain async and await.
- I understand why async functions return Promises.
- I can convert Promise chains into async/await.
- I can handle errors using try/catch/finally.
- I understand why await does not block the JavaScript thread.
- I can handle API errors in Playwright.
- I understand when to rethrow an error.

**Mastery target:** Score at least 4/5 and independently implement the order workflow using async/await.

## **Next lesson – Week 4 Day 4**

**Promise.all, Promise.allSettled, Promise.race and Promise.any**

We will cover:

- Executing multiple API calls concurrently.
- Understanding the differences between the four Promise methods.
- Handling partial API failures.
- Practical SDET example: executing five API-like operations in parallel.
- Comparing execution time of sequential and parallel operations.

This is particularly important for understanding parallel execution in automation frameworks.
