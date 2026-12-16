# **Week 4 – Day 5: Sequential vs Parallel Execution in JavaScript**

**Today's topics:** Sequential execution, parallel execution, concurrency, execution time, independent vs dependent operations and race conditions.

**Goal:** Understand how to execute asynchronous operations efficiently and safely. These concepts are essential for building reliable Playwright automation frameworks.

## **1. Today's 60-minute schedule**

| Time        | Activity                                     |
| ----------- | -------------------------------------------- |
| 11:00–11:10 | Sequential vs parallel fundamentals          |
| 11:10–11:25 | Implementation and execution-time comparison |
| 11:25–11:40 | SDET scenarios and race conditions           |
| 11:40–12:00 | Coding practice and revision                 |

## **2. What is sequential execution?**

**Definition:** Sequential execution means executing one operation after another. The next operation starts only after the previous operation completes.

### **Real-world example: E-commerce checkout**

Consider the checkout workflow:

1. Validate customer details.
2. Check product availability.
3. Calculate order amount.
4. Create order.
5. Process payment.
6. Confirm order.

Some of these operations depend on previous results, so they must execute sequentially.

### **JavaScript example**

```
function validateUser() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("1. User validated");
      resolve("User");
    }, 1000);
  });
}

function checkProduct() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("2. Product checked");
      resolve("Product");
    }, 2000);
  });
}

function createOrder() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("3. Order created");
      resolve("Order");
    }, 1500);
  });
}

async function checkout() {
  console.time("Sequential Execution");

  await validateUser();
  await checkProduct();
  await createOrder();

  console.timeEnd("Sequential Execution");
}

checkout();
```

Output:

```
1. User validated
2. Product checked
3. Order created
Sequential Execution: approximately 4.5 seconds
```

Why?

- User validation: 1 second.
- Product check: 2 seconds.
- Order creation: 1.5 seconds.

Total execution time:

\\[ T = 1 + 2 + 1.5 = 4.5 \text{ seconds} \\]

**Sequential execution timeline**

**User**

1 sec

**Product**

2 sec

**Order**

1.5 sec

0 sec

4.5 sec total

## **3. What is parallel execution?**

**Definition:** Parallel execution in everyday JavaScript discussions means starting multiple independent asynchronous operations without waiting for each one to finish before starting the next.

For I/O operations, these requests can be in progress concurrently.

### **Real-world example: E-commerce dashboard**

Suppose a dashboard needs:

- User details.
- Product details.
- Cart details.
- Order history.

These operations are independent. We don't need to wait for user details before requesting product details.

### **JavaScript example**

```
async function dashboard() {
  console.time("Parallel Execution");

  await Promise.all([
    validateUser(),
    checkProduct(),
    createOrder()
  ]);

  console.timeEnd("Parallel Execution");
}

dashboard();
```

Expected output:

```
1. User validated
3. Order created
2. Product checked
Parallel Execution: approximately 2 seconds
```

The order of completion depends on the duration of each operation.

Total execution time:

\\[ T = \max(1, 2, 1.5) = 2 \text{ seconds} \\]

**Parallel execution timeline**

User

1s

Product

2s

Order

1.5s

0 sec

**2 sec total**

**Important:** `Promise.all()` does not itself start functions. The function calls inside the array start the operations; `Promise.all()` coordinates their results.

## **4. Sequential vs parallel: Comparison**

| Parameter        | Sequential                          | Parallel                                     |
| ---------------- | ----------------------------------- | -------------------------------------------- |
| Execution        | One after another                   | Operations overlap                           |
| Start time       | Next starts after previous finishes | Independent operations start without waiting |
| Duration         | Sum of operation durations          | Approximately longest operation              |
| Dependency       | Suitable for dependent operations   | Suitable for independent operations          |
| Complexity       | Usually simpler                     | Requires concurrency management              |
| Failure handling | Easier to isolate step-by-step      | Depends on Promise combinator                |

### **Formula**

For sequential execution:

\\[ T\_{seq} = T_1 + T_2 + T_3 + \dots + T_n \\]

For concurrent execution of independent operations:

\\[ T\_{parallel} \approx \max(T_1,T_2,\dots,T_n) \\]

These are idealized estimates; real execution also has scheduling, network and processing overhead.

## **5. How to decide between sequential and parallel execution?**

This is an important SDET interview topic.

Consider these two scenarios.

### **Scenario A: Independent operations**

We need to fetch:

- Customer details.
- Product details.
- Cart details.

None of these operations depends on the others.

Parallel execution

```
async function loadDashboard() {
  const [user, product, cart] = await Promise.all([
    getUser(),
    getProduct(),
    getCart()
  ]);

  return { user, product, cart };
}
```

### **Scenario B: Dependent operations**

We need to:

1. Fetch the customer.
2. Use the customer ID to fetch their orders.
3. Use the order ID to fetch payment details.

Sequential execution

```
async function getCustomerOrderDetails() {
  const customer = await getCustomer();

  const orders = await getOrders(customer.id);

  const payment = await getPayment(orders[0].id);

  return {
    customer,
    orders,
    payment
  };
}
```

Why sequential?

Because each operation requires data from the previous operation.

### **Visual decision flow**

```
        Multiple operations
                 |
                 v
       Are they independent?
             /       \
           Yes        No
            |          |
            v          v
       Parallel     Sequential
       execution    execution
            |          |
            v          v
       Promise.all   await one
                     by one
```

**Interview answer:**

"I use parallel execution when operations are independent because it reduces execution time. When one operation depends on the result of another, I use sequential execution to ensure data availability and correctness."

## **6. What is concurrency vs parallelism?**

These two terms are often confused in interviews.

### **Concurrency**

Concurrency means multiple operations can make progress during overlapping periods of time.

Example:

A JavaScript application starts three API requests. While waiting for one network response, the application can continue processing other work.

### **Parallelism**

Parallelism means multiple operations are actually executing at the same instant, typically using multiple CPU cores or execution workers.

Example:

A machine with multiple CPU cores processes separate computational tasks simultaneously.

| Concurrency                                             | Parallelism                           |
| ------------------------------------------------------- | ------------------------------------- |
| Managing multiple overlapping tasks                     | Executing tasks at the same instant   |
| Tasks may take turns progressing                        | Tasks execute simultaneously          |
| Possible on a single JS thread through asynchronous I/O | Requires suitable execution resources |
| Example: multiple pending API requests                  | Example: multiple worker processes    |

**Important JavaScript point:** JavaScript's main execution thread is generally single-threaded, but asynchronous I/O allows concurrent operations. True CPU parallelism can be achieved using mechanisms such as Web Workers or Node.js worker threads.

## **7. What is a race condition?**

**Definition:** A race condition occurs when the result of a program depends on the unpredictable timing or ordering of concurrent operations accessing shared state.

### **Real-world e-commerce example**

Suppose a product has only one item in stock.

Two customers try to purchase it simultaneously.

Initial stock:

```
Available stock = 1
```

Both requests read the same stock value before either updates it.

**Race condition scenario**

**Customer A**

Reads stock = 1

Purchases 1 item

**Customer B**

Reads stock = 1

Purchases 1 item

Potential defect

**Two orders confirmed for one available item**

This can result in overselling.

### **JavaScript simulation**

```
let stock = 1;

async function purchaseProduct(customer) {
  if (stock > 0) {
    await new Promise((resolve) =>
      setTimeout(resolve, 100)
    );

    stock--;

    console.log(`${customer} purchased product`);
  } else {
    console.log(`${customer} - Out of stock`);
  }
}

Promise.all([
  purchaseProduct("Customer A"),
  purchaseProduct("Customer B")
]);
```

Possible output:

```
Customer A purchased product
Customer B purchased product
```

Why?

1. Both customers check `stock > 0`.
2. Both see stock as 1.
3. Both wait.
4. Both decrement the stock.
5. Both receive confirmation.

Stock may even become `-1`.

**Note:** This simulation illustrates the logical race. In a real e-commerce system, the problem must be prevented at the server/database level, not just in browser JavaScript.

### **How do we prevent race conditions?**

Common techniques:

1. **Database transactions:** Keep related operations atomic.
2. **Atomic updates:** Update stock only if sufficient stock remains.
3. **Optimistic locking:** Use version numbers to detect conflicting updates.
4. **Pessimistic locking:** Lock a record while updating it.
5. **Idempotency keys:** Prevent duplicate processing of the same request.

Example of an atomic database update:

```
UPDATE products
SET stock = stock - 1
WHERE product_id = 101
  AND stock > 0;
```

The application should confirm the purchase only if the update affected one row.

## **8. Race conditions in test automation**

Race conditions also occur in automated tests.

### **Example: Shared test data**

Suppose two Playwright tests use the same user account.

- Test A updates the user's address.
- Test B checks the user's address.
- Both execute concurrently.

Test B may read unexpected data depending on when Test A updates it.

### **Problematic approach**

```
import { test, expect } from "@playwright/test";

test("Update user address", async ({ request }) => {
  await request.put("/api/users/101", {
    data: { address: "Mumbai" }
  });
});

test("Verify user address", async ({ request }) => {
  const response = await request.get("/api/users/101");

  const user = await response.json();

  expect(user.address).toBe("Mumbai");
});
```

These tests share the same user and have an execution dependency.

They may fail intermittently when executed in parallel.

### **Better approach: Isolated test data**

```
import { test, expect } from "@playwright/test";

test("Update user address", async ({ request }) => {
  const userId = 201; // Unique test user

  await request.put(`/api/users/${userId}`, {
    data: { address: "Mumbai" }
  });
});

test("Verify user address", async ({ request }) => {
  const userId = 202; // Different test user

  const response = await request.get(`/api/users/${userId}`);

  expect(response.status()).toBe(200);
});
```

In a real framework, unique test users should be created dynamically through API setup or a test-data factory rather than relying on hardcoded IDs.

**SDET best practice:** Tests should be independent, isolated and repeatable. Avoid sharing mutable test data between parallel tests.

## **9. Practical Playwright example: Independent vs dependent API calls**

### **Example A: Independent API calls**

```
import { test, expect } from "@playwright/test";

test("Validate independent APIs", async ({ request }) => {
  const [userResponse, productResponse, cartResponse] =
    await Promise.all([
      request.get("/api/users/101"),
      request.get("/api/products/101"),
      request.get("/api/cart/101")
    ]);

  expect(userResponse.status()).toBe(200);
  expect(productResponse.status()).toBe(200);
  expect(cartResponse.status()).toBe(200);
});
```

### **Example B: Dependent API calls**

```
import { test, expect } from "@playwright/test";

test("Validate dependent order workflow", async ({ request }) => {
  const userResponse = await request.get("/api/users/101");

  expect(userResponse.status()).toBe(200);

  const user = await userResponse.json();

  const orderResponse = await request.get(
    `/api/users/${user.id}/orders`
  );

  expect(orderResponse.status()).toBe(200);

  const orders = await orderResponse.json();

  const paymentResponse = await request.get(
    `/api/orders/${orders[0].id}/payment`
  );

  expect(paymentResponse.status()).toBe(200);
});
```

The second example is sequential because each request depends on data returned by the previous request.

The API paths are illustrative.

## **10. Common interview mistakes**

| Incorrect understanding                            | Correct understanding                                               |
| -------------------------------------------------- | ------------------------------------------------------------------- |
| Parallel is always faster                          | Parallel helps when operations are independent and resources permit |
| Promise.all creates parallelism automatically      | The supplied operations must already be started                     |
| JavaScript is always parallel                      | Main JavaScript execution is generally single-threaded              |
| await blocks the entire application                | It suspends the current async function                              |
| Race conditions happen only in backend code        | They can occur in UI automation and shared test data too            |
| Every test should run in parallel                  | Tests need proper isolation and independent data                    |
| Promise.all cancels other operations after failure | Other operations may continue                                       |

## **11. Coding assignments – solved**

### **Assignment 1: Execute three tasks sequentially**

Tasks take 1, 2 and 1.5 seconds.

**Solution:**

```
function task(name, duration) {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log(`${name} completed`);
      resolve();
    }, duration);
  });
}

async function executeSequentially() {
  console.time("Sequential");

  await task("Task 1", 1000);
  await task("Task 2", 2000);
  await task("Task 3", 1500);

  console.timeEnd("Sequential");
}

executeSequentially();
```

Expected duration: approximately 4.5 seconds.

### **Assignment 2: Execute the same tasks in parallel**

**Solution:**

```
async function executeParallel() {
  console.time("Parallel");

  await Promise.all([
    task("Task 1", 1000),
    task("Task 2", 2000),
    task("Task 3", 1500)
  ]);

  console.timeEnd("Parallel");
}

executeParallel();
```

Expected duration: approximately 2 seconds.

### **Assignment 3: Execute independent and dependent tasks together**

Requirements:

1. Fetch user details.
2. Fetch product details independently.
3. Fetch orders using the user ID.
4. Return all results.

**Solution:**

```
async function executeWorkflow() {
  // Independent operations start together.
  const [user, product] = await Promise.all([
    getUser(),
    getProduct()
  ]);

  // Dependent operation starts after user is available.
  const orders = await getOrders(user.id);

  return {
    user,
    product,
    orders
  };
}
```

This is a common real-world pattern: combine parallel execution with sequential execution where dependencies exist.

### **Assignment 4: Fix a race condition**

Given:

```
let balance = 1000;

async function withdraw(amount) {
  if (balance >= amount) {
    await new Promise((resolve) =>
      setTimeout(resolve, 100)
    );

    balance -= amount;

    console.log("Withdrawal successful");
  } else {
    console.log("Insufficient balance");
  }
}

Promise.all([
  withdraw(800),
  withdraw(800)
]);
```

Both withdrawals may succeed even though the balance is only 1000.

**Solution – serialize the operations for this in-memory demonstration:**

```
let balance = 1000;

async function withdraw(amount) {
  if (balance >= amount) {
    await new Promise((resolve) =>
      setTimeout(resolve, 100)
    );

    balance -= amount;

    console.log("Withdrawal successful");
  } else {
    console.log("Insufficient balance");
  }
}

async function executeWithdrawals() {
  await withdraw(800);
  await withdraw(800);

  console.log("Final balance:", balance);
}

executeWithdrawals();
```

Output:

```
Withdrawal successful
Insufficient balance
Final balance: 200
```

This fixes the race in this single-process example by executing withdrawals sequentially. A production banking application needs atomic server-side/database transaction handling because multiple application instances may process withdrawals simultaneously.

### **Assignment 5: Measure performance improvement**

Create three operations taking 1, 2 and 3 seconds. Compare sequential and parallel execution.

**Solution:**

```
function operation(duration) {
  return new Promise((resolve) => {
    setTimeout(resolve, duration);
  });
}

async function compareExecution() {
  console.time("Sequential");

  await operation(1000);
  await operation(2000);
  await operation(3000);

  console.timeEnd("Sequential");

  console.time("Parallel");

  await Promise.all([
    operation(1000),
    operation(2000),
    operation(3000)
  ]);

  console.timeEnd("Parallel");
}

compareExecution();
```

Expected results:

| Execution  | Expected duration |
| ---------- | ----------------- |
| Sequential | 6 seconds         |
| Parallel   | 3 seconds         |

## **12. Important interview questions and answers**

**Q1. What is the difference between sequential and parallel execution?**

Sequential execution runs operations one after another, whereas concurrent execution allows independent asynchronous operations to overlap.

**Q2. When should you use Promise.all()?**

When multiple operations are independent and all results are required.

**Q3. Can dependent operations execute in parallel?**

Not when one operation requires the result of another. We must wait for the required result first.

**Q4. What is concurrency?**

Concurrency means multiple operations can make progress during overlapping periods, even if they are not executing at exactly the same instant.

**Q5. What is parallelism?**

Parallelism means multiple operations execute at the same instant, generally using multiple execution resources.

**Q6. What is a race condition?**

A race condition occurs when the outcome depends on unpredictable timing or ordering of concurrent operations accessing shared state.

**Q7. How do you prevent race conditions in automation?**

I use isolated test data, unique user accounts, independent test setup and cleanup, and avoid shared mutable state between parallel tests.

**Q8. Why should we avoid shared test data?**

Because one test may modify data while another test is reading or validating it, resulting in flaky failures.

**Q9. Is parallel execution always faster?**

No. Resource contention, network limitations, rate limits and coordination overhead can reduce performance.

**Q10. How do you improve Playwright test execution time?**

I identify independent tests, enable appropriate worker-based execution, isolate test data, reduce unnecessary waits and optimize setup/cleanup operations.

## **13. Quick revision notes**

| Concept          | Simple explanation                               |
| ---------------- | ------------------------------------------------ |
| Sequential       | One operation after another                      |
| Concurrent       | Multiple operations overlap                      |
| Parallel         | Multiple operations execute simultaneously       |
| Promise.all      | Coordinate independent operations                |
| Race condition   | Result depends on execution timing               |
| Test isolation   | Tests use independent data/state                 |
| Shared state     | Data accessed or modified by multiple operations |
| Atomic operation | Operation completes as one indivisible unit      |

### **Important formulas**

Sequential:

\\[ T = T_1 + T_2 + \cdots + T_n \\]

Parallel (idealized):

\\[ T = \max(T_1,T_2,\ldots,T_n) \\]

## **14. Today's assessment**

Try these five questions.

**Week 4 Day 5 – Quiz**

0/5 answered

**1. Three independent operations take 1, 2 and 3 seconds. Approximately how long will Promise.all take?**

6 seconds

3 seconds

2 seconds

**2. Which execution model should you use when the second API requires the first API's response?**

Parallel

Sequential

Promise.race

**3. What is a race condition?**

A syntax error

An outcome that depends on unpredictable operation timing

A slow API response

**4. How can you reduce race conditions in Playwright tests?**

Share one user account across all tests

Use arbitrary timeouts

Use isolated test data

**5. Does JavaScript's await block the entire JavaScript thread?**

Yes

No, it suspends the current async function

Only when used with Promise.all

Submit answers

## **15. Day 5 completion checklist**

- I can explain sequential execution.
- I can explain parallel/concurrent execution.
- I can calculate expected execution duration.
- I can identify independent and dependent operations.
- I understand concurrency vs parallelism.
- I can explain race conditions with an e-commerce example.
- I understand test data isolation in Playwright.
- I can combine sequential and parallel operations.

**Mastery target:** Score at least 4/5 and independently implement a workflow combining independent and dependent API calls.

## **Next lesson – Week 4 Day 6**

**JavaScript&#x20;**`this`**, call(), apply(), bind() and Prototypes**

We will cover:

1. Understanding `this` in JavaScript.
2. Difference between regular and arrow functions.
3. `call()`, `apply()` and `bind()`.
4. Prototype and prototype inheritance.
5. Classes and objects.
6. Practical examples relevant to test automation and framework design.

This completes the core Week 4 JavaScript topics before the weekly asynchronous JavaScript assessment on Day 7.
