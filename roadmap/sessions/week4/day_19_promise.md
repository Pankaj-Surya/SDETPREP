# **Week 4 – Day 2: JavaScript Promises**

**Topic:** Promise states, `.then()`, `.catch()`, `.finally()` and creating custom Promises.

**Today's goal:** Understand how JavaScript handles asynchronous operations and how to manage success and failure in real-world SDET automation.

## **1. Today's 60-minute schedule**

| Time        | Activity                            |
| ----------- | ----------------------------------- |
| 11:00–11:10 | Promise fundamentals and states     |
| 11:10–11:25 | `.then()`, `.catch()`, `.finally()` |
| 11:25–11:40 | SDET real-world scenarios           |
| 11:40–12:00 | Coding practice and revision        |

## **2. What is a Promise?**

A **Promise is a JavaScript object that represents the eventual result of an asynchronous operation.**

An asynchronous operation might take some time to complete, such as:

- Calling an API.
- Reading data from a database.
- Loading a file.
- Waiting for a payment response.
- Fetching product details from a server.

Instead of blocking JavaScript while waiting, a Promise represents the result that will be available later.

**Real-world example: E-commerce order**

Imagine a customer places an order.

1. The application sends an order request.
2. The server processes the request.
3. The server either confirms or rejects the order.
4. The application handles the result.

The Promise represents this pending operation.

```
const orderPromise = placeOrder();

orderPromise
  .then((response) => {
    console.log("Order successful");
  })
  .catch((error) => {
    console.log("Order failed");
  });
```

## **3. Promise states**

A Promise has three possible states.

Initial state

**PENDING**

Operation is still in progress.

Success

**FULFILLED**

Operation completed successfully.

Failure

**REJECTED**

Operation failed.

A Promise can settle only once: fulfilled or rejected. It cannot return to pending.

| State     | Meaning              | Example            |
| --------- | -------------------- | ------------------ |
| Pending   | Operation is running | Payment processing |
| Fulfilled | Operation succeeded  | Payment successful |
| Rejected  | Operation failed     | Payment declined   |

**Important interview point:** Fulfilled and rejected are collectively called *settled* states.

## **4. How to create a Promise**

JavaScript provides a built-in `Promise` constructor.

Syntax:

```
const promise = new Promise((resolve, reject) => {
  // asynchronous operation

  if (success) {
    resolve("Operation successful");
  } else {
    reject("Operation failed");
  }
});
```

There are two important functions:

- `resolve()` – marks the Promise as fulfilled, or adopts the state of the supplied value/Promise.
- `reject()` – marks the Promise as rejected.

### **Example 1: Successful Promise**

```
const orderPromise = new Promise((resolve, reject) => {
  const paymentSuccessful = true;

  if (paymentSuccessful) {
    resolve("Order placed successfully");
  } else {
    reject("Payment failed");
  }
});

console.log(orderPromise);
```

The Promise is fulfilled because `paymentSuccessful` is true.

### **Example 2: Rejected Promise**

```
const orderPromise = new Promise((resolve, reject) => {
  const paymentSuccessful = false;

  if (paymentSuccessful) {
    resolve("Order placed successfully");
  } else {
    reject("Payment failed");
  }
});

console.log(orderPromise);
```

The Promise is rejected.

**One important concept:** The Promise executor function runs immediately and synchronously when the Promise is created. The result handlers such as `.then()` and `.catch()` execute asynchronously as microtasks.

## **5. Understanding&#x20;**`.then()`

`.then()` handles the fulfilled result of a Promise.

Syntax:

```
promise.then((result) => {
  console.log(result);
});
```

Example:

```
const orderPromise = new Promise((resolve, reject) => {
  resolve("Order placed successfully");
});

orderPromise.then((result) => {
  console.log(result);
});
```

Output:

```
Order placed successfully
```

### **Important:&#x20;**`.then()`**&#x20;returns another Promise**

This is what makes Promise chaining possible.

```
Promise.resolve(10)
  .then((value) => {
    console.log(value);
    return value * 2;
  })
  .then((value) => {
    console.log(value);
  });
```

Output:

```
10
20
```

Explanation:

1. First `.then()` receives `10`.
2. It returns `20`.
3. The next `.then()` receives `20`.

**Interview point:** Each `.then()` returns a new Promise. The next `.then()` receives the previous handler's returned value. If that handler returns another Promise, the chain waits for it to settle.

## **6. Understanding&#x20;**`.catch()`

`.catch()` handles a rejected Promise or an error thrown in an earlier Promise handler.

Syntax:

```
promise.catch((error) => {
  console.log(error);
});
```

Example:

```
const paymentPromise = new Promise((resolve, reject) => {
  reject("Payment declined");
});

paymentPromise
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log("Error:", error);
  });
```

Output:

```
Error: Payment declined
```

### **Error propagation in Promise chaining**

```
Promise.resolve("Order created")
  .then((result) => {
    console.log(result);
    throw new Error("Inventory service failed");
  })
  .then((result) => {
    console.log("This will not execute");
  })
  .catch((error) => {
    console.log(error.message);
  });
```

Output:

```
Order created
Inventory service failed
```

Why?

- The first `.then()` throws an error.
- The chain becomes rejected.
- The next fulfillment handler is skipped.
- `.catch()` handles the error.

**Interview point:** An error in a Promise chain propagates to the next rejection handler until it is handled.

## **7. Understanding&#x20;**`.finally()`

`.finally()` executes whether the Promise is fulfilled or rejected.

It is commonly used for cleanup activities.

Examples:

- Closing a loading indicator.
- Releasing resources.
- Logging operation completion.
- Cleaning up temporary test data.

Example:

```
const paymentPromise = new Promise((resolve, reject) => {
  resolve("Payment successful");
});

paymentPromise
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log(error);
  })
  .finally(() => {
    console.log("Payment process completed");
  });
```

Output:

```
Payment successful
Payment process completed
```

What if payment fails?

```
const paymentPromise = Promise.reject("Payment declined");

paymentPromise
  .then((result) => console.log(result))
  .catch((error) => console.log(error))
  .finally(() => console.log("Payment process completed"));
```

Output:

```
Payment declined
Payment process completed
```

**Important interview point:**

- `.then()` handles success.
- `.catch()` handles failure.
- `.finally()` executes regardless of the outcome.

Normally, `.finally()` preserves the original fulfilled value or rejection reason. However, if its callback throws an error or returns a rejected Promise, the resulting chain becomes rejected.

## **8. Complete real-world example: E-commerce order**

Let's combine everything.

Scenario:

A customer places an order. The application checks payment and displays the result.

```
function processPayment(amount) {
  return new Promise((resolve, reject) => {
    if (amount > 0) {
      resolve({
        status: "SUCCESS",
        amount: amount
      });
    } else {
      reject(new Error("Invalid payment amount"));
    }
  });
}

processPayment(1500)
  .then((payment) => {
    console.log("Payment successful");
    console.log("Amount:", payment.amount);

    return "Order confirmed";
  })
  .then((message) => {
    console.log(message);
  })
  .catch((error) => {
    console.log("Payment error:", error.message);
  })
  .finally(() => {
    console.log("Payment flow completed");
  });
```

Output:

```
Payment successful
Amount: 1500
Order confirmed
Payment flow completed
```

If the amount is `0`, the Promise rejects and `.catch()` handles the error.

This pattern is useful when validating API responses and handling failures in automation.

## **9. SDET practical: Handling API responses using Playwright**

Suppose we want to verify an order API response.

```
import { test, expect } from "@playwright/test";

test("Verify order API response", async ({ request }) => {
  const response = await request.get(
    "https://example.com/api/orders/101"
  );

  expect(response.status()).toBe(200);

  const order = await response.json();

  expect(order.status).toBe("CONFIRMED");
  expect(order.amount).toBeGreaterThan(0);
});
```

The URL above is illustrative; replace it with your application's API endpoint.

Here, Playwright provides Promise-based methods:

- `request.get()` returns a Promise.
- `response.json()` returns a Promise.
- `await` waits for their results.

**SDET interview explanation:**

"When I automate API testing using Playwright, I handle asynchronous API operations using Promises and async/await. I validate HTTP status codes and response data, and handle failures so that unexpected API behavior is reported clearly."

We will explore `async/await` and structured error handling in detail on Day 3.

## **10. Promise execution order – interview practice**

Consider this example:

```
console.log("Start");

const promise = new Promise((resolve, reject) => {
  console.log("Promise executor");

  resolve("Promise resolved");
});

promise.then((result) => {
  console.log(result);
});

console.log("End");
```

What is the output?

Answer

```
Start
Promise executor
End
Promise resolved
```

Explanation:

1. `Start` executes synchronously.
2. Promise executor executes immediately.
3. `.then()` callback is scheduled as a microtask.
4. `End` executes synchronously.
5. The microtask runs after the synchronous code finishes.

This connects directly to yesterday's lesson on the event loop and microtask queue.

## **11. Coding assignments – solved**

### **Assignment 1: Create a Promise**

Create a Promise that resolves with `"User logged in"`.

**Solution:**

```
const loginPromise = new Promise((resolve, reject) => {
  resolve("User logged in");
});

loginPromise.then((message) => {
  console.log(message);
});
```

Output:

```
User logged in
```

### **Assignment 2: Handle an invalid order**

If the order amount is less than or equal to zero, reject the Promise.

**Solution:**

```
function validateOrder(amount) {
  return new Promise((resolve, reject) => {
    if (amount > 0) {
      resolve("Valid order");
    } else {
      reject(new Error("Invalid order amount"));
    }
  });
}

validateOrder(-100)
  .then((result) => console.log(result))
  .catch((error) => console.log(error.message));
```

Output:

```
Invalid order amount
```

### **Assignment 3: Use Promise chaining**

Perform these operations:

1. Start with value `5`.
2. Multiply by `2`.
3. Add `10`.
4. Print the final result.

**Solution:**

```
Promise.resolve(5)
  .then((value) => {
    return value * 2;
  })
  .then((value) => {
    return value + 10;
  })
  .then((result) => {
    console.log(result);
  });
```

Output:

```
20
```

### **Assignment 4: Use&#x20;**`.finally()`

Print `"Cleanup completed"` whether the Promise succeeds or fails.

**Solution:**

```
const orderPromise = Promise.reject(
  new Error("Order failed")
);

orderPromise
  .then((result) => console.log(result))
  .catch((error) => console.log(error.message))
  .finally(() => {
    console.log("Cleanup completed");
  });
```

Output:

```
Order failed
Cleanup completed
```

### **Assignment 5: Create a reusable delay function**

Create a function that returns a Promise and resolves after a specified number of milliseconds.

**Solution:**

```
function delay(milliseconds) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Delay completed");
    }, milliseconds);
  });
}

delay(2000).then((message) => {
  console.log(message);
});
```

Output after approximately two seconds:

```
Delay completed
```

This is a useful utility for asynchronous test scenarios. In Playwright tests, prefer condition-based waits and locator auto-waiting over arbitrary delays.

## **12. Important interview questions and answers**

**Q1. What is a Promise in JavaScript?**

A Promise is an object representing the eventual success or failure of an asynchronous operation.

**Q2. What are the three states of a Promise?**

Pending, fulfilled and rejected.

**Q3. What is the difference between resolve and reject?**

`resolve()` fulfills a Promise with a value or adopts another Promise's state. `reject()` rejects it with a reason.

**Q4. Can a Promise change from fulfilled to rejected?**

No. Once a Promise is settled, its state cannot change.

**Q5. What is the difference between&#x20;**`.then()`**&#x20;and&#x20;**`.catch()`**?**

`.then()` handles fulfillment, while `.catch()` handles rejection.

**Q6. What is&#x20;**`.finally()`**&#x20;used for?**

It executes after fulfillment or rejection and is useful for cleanup activities.

**Q7. Does&#x20;**`.then()`**&#x20;return a Promise?**

Yes. It returns a new Promise, which allows us to chain multiple asynchronous operations.

**Q8. Does the Promise executor run synchronously or asynchronously?**

Synchronously. Its `.then()` and `.catch()` handlers run asynchronously as microtasks.

**Q9. What happens when an error is thrown inside&#x20;**`.then()`**?**

The returned Promise becomes rejected, and the error propagates to the next rejection handler.

**Q10. What happens if we don't handle a rejected Promise?**

It may result in an unhandled Promise rejection, which can cause warnings or failures depending on the runtime.

## **13. Quick revision notes**

| Concept          | Remember                          |
| ---------------- | --------------------------------- |
| Promise          | Represents an asynchronous result |
| Pending          | Operation in progress             |
| Fulfilled        | Operation successful              |
| Rejected         | Operation failed                  |
| resolve()        | Fulfill/adopt result              |
| reject()         | Reject Promise                    |
| then()           | Handle fulfillment                |
| catch()          | Handle rejection                  |
| finally()        | Run cleanup                       |
| Promise chaining | Connect asynchronous operations   |
| Executor         | Runs synchronously                |
| Promise handlers | Run as microtasks                 |

## **14. Today's assessment**

Try these five questions to check your understanding.

**Week 4 Day 2 – Quiz**

0/5 answered

**1. Which Promise state means the operation is still in progress?**

Fulfilled

Pending

Rejected

**2. When does the Promise executor function run?**

Only after setTimeout

Synchronously during Promise creation

After .then()

**3. Which method handles a rejected Promise?**

then() only

finally()

catch()

**4. What does .finally() do?**

Runs only on success

Runs after fulfillment or rejection

Changes every rejection to success

**5. What does .then() return?**

Always undefined

A new Promise

A boolean

Submit answers

## **15. Day 2 completion checklist**

- I can explain what a Promise is.
- I understand pending, fulfilled and rejected states.
- I can create a custom Promise.
- I understand `resolve()` and `reject()`.
- I can use `.then()`, `.catch()` and `.finally()`.
- I understand Promise chaining and error propagation.
- I can explain why Promise handlers execute as microtasks.

**Mastery target:** Score at least 4/5 in the quiz and be able to explain the e-commerce Promise example without referring to the notes.

**Next lesson – Week 4 Day 3: Async/Await and Error Handling**

We will learn:

- `async` and `await` fundamentals.
- Converting Promise chains into async/await.
- `try`, `catch` and `finally`.
- Handling API failures in Playwright.
- Practical assignment: convert an asynchronous order workflow into async/await.
