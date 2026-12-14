# **Week 4 – Day 4: Promise.all, Promise.allSettled, Promise.race and Promise.any**

**Today's goal:** Understand how to execute multiple asynchronous operations concurrently, handle failures and use these Promise methods in real-world SDET automation.

This topic is particularly important because product-based companies expect SDETs to understand asynchronous execution and parallel API operations.

## **1. Today's 60-minute schedule**

| Time        | Activity                                     |
| ----------- | -------------------------------------------- |
| 11:00–11:10 | Why do we need Promise combinators?          |
| 11:10–11:25 | Promise.all and Promise.allSettled           |
| 11:25–11:40 | Promise.race, Promise.any and SDET scenarios |
| 11:40–12:00 | Coding practice and revision                 |

## **2. Why do we need these Promise methods?**

Imagine an e-commerce application dashboard that needs to fetch:

1. User details.
2. Product details.
3. Cart details.
4. Order history.
5. Payment details.

All five API calls are independent.

One approach is to execute them sequentially.

```
async function getDashboardData() {
  const user = await getUser();
  const products = await getProducts();
  const cart = await getCart();
  const orders = await getOrders();
  const payment = await getPayment();

  return { user, products, cart, orders, payment };
}
```

The problem is that each operation waits for the previous operation to finish.

We can improve this by executing independent operations concurrently.

JavaScript provides four important Promise methods:

| Method                 | Purpose                                                 |
| ---------------------- | ------------------------------------------------------- |
| `Promise.all()`        | Wait for all Promises to fulfill; reject if any rejects |
| `Promise.allSettled()` | Wait for all Promises to settle                         |
| `Promise.race()`       | Return the outcome of the first Promise to settle       |
| `Promise.any()`        | Return the first fulfilled Promise                      |

Let's understand each one.

## **3. Promise.all()**

Most important for interviews

**Definition:** `Promise.all()` accepts an iterable of Promises and returns a Promise that fulfills when all input Promises fulfill. It rejects as soon as one input rejects.

### **Syntax**

```
Promise.all([
  promise1,
  promise2,
  promise3
]);
```

### **Example**

```
const userPromise = Promise.resolve("User details");
const productPromise = Promise.resolve("Product details");
const cartPromise = Promise.resolve("Cart details");

Promise.all([
  userPromise,
  productPromise,
  cartPromise
])
.then((results) => {
  console.log(results);
})
.catch((error) => {
  console.log("Error:", error);
});
```

Output:

```
[
  "User details",
  "Product details",
  "Cart details"
]
```

### **Important concept: Result order**

`Promise.all()` preserves the input order of results, not the order in which Promises complete.

Example:

```
const promise1 = new Promise((resolve) => {
  setTimeout(() => resolve("First"), 3000);
});

const promise2 = new Promise((resolve) => {
  setTimeout(() => resolve("Second"), 1000);
});

const promise3 = new Promise((resolve) => {
  setTimeout(() => resolve("Third"), 2000);
});

Promise.all([promise1, promise2, promise3])
  .then((results) => {
    console.log(results);
  });
```

Output after approximately three seconds:

```
["First", "Second", "Third"]
```

Even though the second Promise completes first, the result order remains the same as the input order.

### **What happens if one Promise fails?**

```
const promise1 = Promise.resolve("User details");

const promise2 = Promise.reject(
  new Error("Product API failed")
);

const promise3 = Promise.resolve("Cart details");

Promise.all([promise1, promise2, promise3])
  .then((results) => {
    console.log(results);
  })
  .catch((error) => {
    console.log(error.message);
  });
```

Output:

```
Product API failed
```

The returned Promise rejects because one input rejected.

**Important:** `Promise.all()` does not automatically cancel the other operations. They may continue executing even after the returned Promise rejects.

### **When should we use Promise.all()?**

Use it when all operations are required for the final result.

Examples:

- Fetching all dashboard data.
- Validating multiple independent API responses.
- Loading required test configuration.
- Creating multiple independent test records.

## **4. Promise.allSettled()**

**Definition:** `Promise.allSettled()` waits until every input Promise has settled, regardless of whether it fulfilled or rejected.

Unlike `Promise.all()`, one failure does not cause the returned Promise to reject.

### **Example**

```
const promise1 = Promise.resolve("User details");

const promise2 = Promise.reject(
  new Error("Product API failed")
);

const promise3 = Promise.resolve("Cart details");

Promise.allSettled([
  promise1,
  promise2,
  promise3
])
.then((results) => {
  console.log(results);
});
```

Output (simplified):

```
[
  {
    status: "fulfilled",
    value: "User details"
  },
  {
    status: "rejected",
    reason: Error("Product API failed")
  },
  {
    status: "fulfilled",
    value: "Cart details"
  }
]
```

Notice that each result contains a status.

| Status    | Available field | Meaning             |
| --------- | --------------- | ------------------- |
| fulfilled | `value`         | Operation succeeded |
| rejected  | `reason`        | Operation failed    |

### **Example: Identify failed operations**

```
async function checkServices() {
  const results = await Promise.allSettled([
    getUser(),
    getProducts(),
    getCart(),
    getOrders()
  ]);

  results.forEach((result, index) => {
    if (result.status === "fulfilled") {
      console.log(`Operation ${index + 1} succeeded`);
    } else {
      console.log(
        `Operation ${index + 1} failed:`,
        result.reason
      );
    }
  });
}

checkServices();
```

### **When should we use Promise.allSettled()?**

Use it when you need the result of every operation, including failures.

Examples:

- Checking the health of multiple services.
- Running independent validation checks.
- Collecting results from multiple APIs.
- Generating a report showing successful and failed operations.

**Interview point:** `Promise.allSettled()` is useful when partial success is acceptable and we need to know the outcome of every operation.

## **5. Promise.race()**

**Definition:** `Promise.race()` settles with the outcome of the first input Promise that settles.

The first Promise could be fulfilled or rejected.

### **Example**

```
const promise1 = new Promise((resolve) => {
  setTimeout(() => resolve("API 1 completed"), 3000);
});

const promise2 = new Promise((resolve) => {
  setTimeout(() => resolve("API 2 completed"), 1000);
});

const promise3 = new Promise((resolve) => {
  setTimeout(() => resolve("API 3 completed"), 2000);
});

Promise.race([promise1, promise2, promise3])
  .then((result) => {
    console.log(result);
  });
```

Output after approximately one second:

```
API 2 completed
```

Why?

- API 1 takes three seconds.
- API 2 takes one second.
- API 3 takes two seconds.
- API 2 settles first.

### **What if the first Promise rejects?**

```
const promise1 = new Promise((resolve, reject) => {
  setTimeout(() => reject(new Error("API 1 failed")), 500);
});

const promise2 = new Promise((resolve) => {
  setTimeout(() => resolve("API 2 successful"), 1000);
});

Promise.race([promise1, promise2])
  .then((result) => console.log(result))
  .catch((error) => console.log(error.message));
```

Output:

```
API 1 failed
```

The first settled Promise rejected, so the race result also rejects.

### **When should we use Promise.race()?**

- Implementing timeouts.
- Choosing the first response from competing operations.
- Monitoring which operation finishes first.

### **Practical example: API timeout**

```
function timeout(ms) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      reject(new Error("Request timed out"));
    }, ms);
  });
}

async function fetchWithTimeout() {
  try {
    const result = await Promise.race([
      fetch("https://example.com/api/products"),
      timeout(3000)
    ]);

    console.log("Request completed");
    return result;

  } catch (error) {
    console.log(error.message);
  }
}

fetchWithTimeout();
```

The example races the request against a three-second timeout.

**Important:** `Promise.race()` does not cancel the losing operation. If the timeout wins, the fetch may still continue in the background. We will discuss cancellation separately when working with advanced API scenarios.

## **6. Promise.any()**

**Definition:** `Promise.any()` fulfills as soon as the first input Promise fulfills. It ignores rejected Promises unless every input Promise rejects.

### **Example**

```
const promise1 = Promise.reject("Server 1 failed");

const promise2 = new Promise((resolve) => {
  setTimeout(() => resolve("Server 2 successful"), 2000);
});

const promise3 = new Promise((resolve) => {
  setTimeout(() => resolve("Server 3 successful"), 1000);
});

Promise.any([promise1, promise2, promise3])
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log(error);
  });
```

Output after approximately one second:

```
Server 3 successful
```

Why?

- Server 1 rejects.
- Server 2 takes two seconds.
- Server 3 fulfills after one second.
- `Promise.any()` returns the first successful result.

### **What happens if all Promises reject?**

```
Promise.any([
  Promise.reject("Server 1 failed"),
  Promise.reject("Server 2 failed"),
  Promise.reject("Server 3 failed")
])
.catch((error) => {
  console.log(error.name);
  console.log(error.errors);
});
```

Output:

```
AggregateError
["Server 1 failed", "Server 2 failed", "Server 3 failed"]
```

When every input rejects, `Promise.any()` rejects with an `AggregateError` containing the individual rejection reasons.

### **When should we use Promise.any()?**

- Trying multiple available service endpoints.
- Using fallback data providers.
- Selecting the first successful response from multiple replicas.

**Interview point:** `Promise.any()` is success-oriented, whereas `Promise.race()` is settlement-oriented.

## **7. Understand all four methods together**

This is one of the most important interview comparisons.

| Feature                         | Promise.all                       | Promise.allSettled      | Promise.race                   | Promise.any                       |
| ------------------------------- | --------------------------------- | ----------------------- | ------------------------------ | --------------------------------- |
| Waits for all?                  | Until all fulfill, or one rejects | Yes                     | No                             | Until one fulfills, or all reject |
| Rejects when one input rejects? | Yes                               | No                      | If first settled input rejects | No                                |
| Returns                         | Array of values                   | Array of result objects | First settled outcome          | First fulfilled value             |
| Main use                        | All required                      | Collect all outcomes    | First settled                  | First successful                  |

### **Visual understanding**

**Promise.all()**

A

B

C

**All fulfilled**

One rejection makes the combined Promise reject.

**Promise.allSettled()**

A

B

C

**All outcomes**

Collects both successful and failed results.

**Promise.race()**

A

B

C

**First settled**

The first fulfillment or rejection wins.

**Promise.any()**

A rejected

B fulfilled

C pending

**First success**

Ignores rejections until a fulfillment occurs or all reject.

## **8. SDET practical: Execute five API-like operations in parallel**

Let's use an e-commerce dashboard scenario.

We need five independent operations:

1. Get user details.
2. Get product details.
3. Get cart details.
4. Get order history.
5. Get payment details.

### **Step 1: Create API-like functions**

For learning purposes, we'll simulate API calls using Promises and timers.

```
function getUser() {
  return new Promise((resolve) => {
    setTimeout(() => resolve("User details"), 1000);
  });
}

function getProducts() {
  return new Promise((resolve) => {
    setTimeout(() => resolve("Product details"), 2000);
  });
}

function getCart() {
  return new Promise((resolve) => {
    setTimeout(() => resolve("Cart details"), 1500);
  });
}

function getOrders() {
  return new Promise((resolve) => {
    setTimeout(() => resolve("Order history"), 1000);
  });
}

function getPayment() {
  return new Promise((resolve) => {
    setTimeout(() => resolve("Payment details"), 2500);
  });
}
```

### **Step 2: Execute all five in parallel**

```
async function getDashboardData() {
  const results = await Promise.all([
    getUser(),
    getProducts(),
    getCart(),
    getOrders(),
    getPayment()
  ]);

  console.log(results);
}

getDashboardData();
```

Output after approximately 2.5 seconds:

```
[
  "User details",
  "Product details",
  "Cart details",
  "Order history",
  "Payment details"
]
```

Why approximately 2.5 seconds?

Because all five operations start without waiting for one another.

The total time is approximately the duration of the slowest operation.

**Parallel execution timeline**

Illustrative duration in seconds

User

1s

Products

2s

Cart

1.5s

Orders

1s

Payment

2.5s

**Total time**

# **\~2.5s**

## **9. Sequential vs parallel execution**

Let's compare the two approaches.

**Sequential execution:**

```
async function sequentialExecution() {
  console.time("Sequential");

  await getUser();
  await getProducts();
  await getCart();
  await getOrders();
  await getPayment();

  console.timeEnd("Sequential");
}

sequentialExecution();
```

Expected duration:

\\(1 + 2 + 1.5 + 1 + 2.5 = 8\\) seconds.

**Parallel execution:**

```
async function parallelExecution() {
  console.time("Parallel");

  await Promise.all([
    getUser(),
    getProducts(),
    getCart(),
    getOrders(),
    getPayment()
  ]);

  console.timeEnd("Parallel");
}

parallelExecution();
```

Expected duration:

\\(\max(1, 2, 1.5, 1, 2.5) = 2.5\\) seconds.

Sequential vs parallel execution

Expected duration for the five simulated operations.

0 seconds3 seconds6 seconds9 secondsSequentialParallel

**Interview takeaway:** Parallel execution can reduce total execution time when operations are independent. However, operations that depend on previous results must be executed sequentially.

## **10. Practical Playwright example**

Suppose we need to validate three independent APIs.

```
import { test, expect } from "@playwright/test";

test("Validate multiple independent APIs", async ({ request }) => {
  const [userResponse, productResponse, cartResponse] =
    await Promise.all([
      request.get("https://example.com/api/users/101"),
      request.get("https://example.com/api/products/101"),
      request.get("https://example.com/api/cart/101")
    ]);

  expect(userResponse.status()).toBe(200);
  expect(productResponse.status()).toBe(200);
  expect(cartResponse.status()).toBe(200);

  const [user, product, cart] = await Promise.all([
    userResponse.json(),
    productResponse.json(),
    cartResponse.json()
  ]);

  expect(user.id).toBe(101);
  expect(product.id).toBe(101);
  expect(cart.items.length).toBeGreaterThan(0);
});
```

The URLs are illustrative.

**What is happening here?**

- Three independent API calls execute concurrently.
- We wait for all three responses.
- We validate their status codes.
- We parse their response bodies concurrently.
- We verify the returned data.

This is a practical example of Promise-based parallel API execution in Playwright.

**Important distinction:** Promise concurrency inside one test is different from Playwright's worker-based parallel test execution. We will cover test workers and sharding in Week 10.

## **11. Common mistakes**

**Mistake 1: Using Promise.all when partial success is acceptable**

If one Promise rejects, the combined Promise rejects.

Use `Promise.allSettled()` when you need every operation's outcome.

**Mistake 2: Confusing Promise.race and Promise.any**

- `race()` returns the first settled result, success or failure.
- `any()` returns the first successful result.

**Mistake 3: Thinking Promise.all cancels other requests**

It does not. Other operations can continue after one Promise rejects.

**Mistake 4: Running dependent operations in parallel**

Incorrect:

```
const [user, orders] = await Promise.all([
  getUser(),
  getOrders(user.id)
]);
```

Here, `user` is not available when `getOrders(user.id)` is evaluated.

Correct:

```
const user = await getUser();

const orders = await getOrders(user.id);
```

**Mistake 5: Forgetting that Promise methods accept values too**

They accept ordinary values as well as Promises. Ordinary values are treated like fulfilled Promises.

```
Promise.all([10, 20, 30]).then(console.log);
```

Output:

```
[10, 20, 30]
```

## **12. Coding assignments – solved**

### **Assignment 1: Use Promise.all()**

Execute three operations concurrently and print their results.

**Solution:**

```
const task1 = Promise.resolve("Task 1 completed");
const task2 = Promise.resolve("Task 2 completed");
const task3 = Promise.resolve("Task 3 completed");

async function executeTasks() {
  const results = await Promise.all([
    task1,
    task2,
    task3
  ]);

  console.log(results);
}

executeTasks();
```

### **Assignment 2: Use Promise.allSettled()**

Execute three operations where one fails. Print the status of every operation.

**Solution:**

```
async function executeTasks() {
  const results = await Promise.allSettled([
    Promise.resolve("User fetched"),
    Promise.reject(new Error("Product API failed")),
    Promise.resolve("Cart fetched")
  ]);

  results.forEach((result) => {
    if (result.status === "fulfilled") {
      console.log("Success:", result.value);
    } else {
      console.log("Failure:", result.reason.message);
    }
  });
}

executeTasks();
```

### **Assignment 3: Use Promise.race()**

Create two Promises. The first takes one second and the second takes three seconds. Print the first settled result.

**Solution:**

```
const task1 = new Promise((resolve) => {
  setTimeout(() => resolve("Task 1 completed"), 1000);
});

const task2 = new Promise((resolve) => {
  setTimeout(() => resolve("Task 2 completed"), 3000);
});

Promise.race([task1, task2])
  .then((result) => console.log(result));
```

Output:

```
Task 1 completed
```

### **Assignment 4: Use Promise.any()**

Create three Promises:

- First rejects.
- Second fulfills after three seconds.
- Third fulfills after one second.

Print the first successful result.

**Solution:**

```
const task1 = Promise.reject("Task 1 failed");

const task2 = new Promise((resolve) => {
  setTimeout(() => resolve("Task 2 completed"), 3000);
});

const task3 = new Promise((resolve) => {
  setTimeout(() => resolve("Task 3 completed"), 1000);
});

Promise.any([task1, task2, task3])
  .then((result) => console.log(result))
  .catch((error) => console.log(error));
```

Output:

```
Task 3 completed
```

### **Assignment 5: Execute five API-like operations in parallel**

Use the five functions from the SDET practical section and return all five results using `Promise.all()`.

**Solution:**

```
async function executeDashboard() {
  try {
    const [
      user,
      products,
      cart,
      orders,
      payment
    ] = await Promise.all([
      getUser(),
      getProducts(),
      getCart(),
      getOrders(),
      getPayment()
    ]);

    console.log({
      user,
      products,
      cart,
      orders,
      payment
    });

  } catch (error) {
    console.log("Dashboard loading failed:", error);
  }
}

executeDashboard();
```

## **13. Important interview questions and answers**

**Q1. What is Promise.all()?**

It executes multiple Promises concurrently and fulfills when all fulfill. It rejects if any input rejects.

**Q2. What is the difference between Promise.all() and Promise.allSettled()?**

`Promise.all()` rejects when one input rejects, whereas `Promise.allSettled()` waits for every input and returns each outcome.

**Q3. What is the difference between Promise.race() and Promise.any()?**

`Promise.race()` returns the first settled outcome, while `Promise.any()` returns the first fulfilled result.

**Q4. Does Promise.all execute operations in parallel?**

It enables concurrent execution of the supplied asynchronous operations. The operations begin when their Promises are created or their functions are invoked, not because `Promise.all()` itself starts arbitrary functions.

**Q5. Does Promise.all cancel other Promises after one fails?**

No. It rejects the combined Promise, but other operations may continue.

**Q6. Does Promise.all preserve result order?**

Yes. Results follow input order, regardless of completion order.

**Q7. When would you use Promise.allSettled() in automation?**

When I need to collect outcomes from multiple independent checks, even when some fail.

**Q8. How can Promise.race() help with API timeouts?**

I can race an API operation against a timeout Promise. Whichever settles first determines the result. Actual cancellation requires a separate mechanism.

**Q9. What happens when every Promise passed to Promise.any() rejects?**

It rejects with an `AggregateError` containing all rejection reasons.

**Q10. When should we avoid Promise.all()?**

When operations depend on one another or when we need to tolerate and report individual failures without failing the entire combined operation.

## **14. Quick revision notes**

| Method               | One-line revision     |
| -------------------- | --------------------- |
| Promise.all()        | All must fulfill      |
| Promise.allSettled() | Wait for all outcomes |
| Promise.race()       | First settled wins    |
| Promise.any()        | First fulfilled wins  |

**Remember these four interview statements:**

- All = all successful.
- AllSettled = collect every result.
- Race = first settled.
- Any = first successful.

## **15. Today's assessment**

**Week 4 Day 4 – Quiz**

0/5 answered

**1. Which method rejects if even one input Promise rejects?**

Promise.all()

Promise.allSettled()

Promise.any()

**2. Which method waits for every Promise to settle?**

Promise.race()

Promise.allSettled()

Promise.any()

**3. Which method returns the first settled outcome, including rejection?**

Promise.any()

Promise.all()

Promise.race()

**4. Which method returns the first fulfilled result?**

Promise.any()

Promise.race()

Promise.allSettled()

**5. Five independent operations take 1, 2, 1.5, 1 and 2.5 seconds. Approximately how long will Promise.all take?**

8 seconds

2.5 seconds

5 seconds

Submit answers

## **16. Day 4 completion checklist**

- I understand why Promise combinators are needed.
- I can explain Promise.all().
- I can explain Promise.allSettled().
- I understand Promise.race() vs Promise.any().
- I can execute independent API calls concurrently.
- I can explain sequential vs parallel execution.
- I understand why dependent operations should run sequentially.

**Mastery target:** Score at least 4/5 and independently implement five concurrent API-like operations.

## **Next lesson – Week 4 Day 5**

**Sequential vs Parallel Execution**

We will cover:

1. Sequential and parallel execution in depth.
2. Measuring execution duration.
3. Independent vs dependent asynchronous operations.
4. Race conditions and shared data.
5. Practical example: running multiple e-commerce API tests.
6. Interview scenarios around concurrency and execution time.

This will also build the foundation for Playwright workers, parallel execution and sharding in Weeks 9–10.
