# **Week 10 – Day 2: Fully Parallel, Serial Execution and Test Isolation**



SDET Master Preparation

40 min theory + practical



## **Today's learning objectives**

By the end of today's lesson, you should understand:

1. What fully parallel execution means in Playwright.
2. Difference between default parallelism and fully parallel execution.
3. What serial execution means.
4. How to configure test execution modes.
5. What test isolation means.
6. How shared-state problems occur during parallel execution.
7. How to design independent tests for product-company automation frameworks.

## **1. Default parallel execution vs fully parallel execution**

First, understand an important Playwright concept.

By default, Playwright runs test files in parallel, but tests within the same file run sequentially.

Let's understand with an example.

Suppose you have two files:

```plaintext
tests/
├── login.spec.ts
└── cart.spec.ts
```

Each file contains three tests.

**Default execution behaviour:**

**Worker 1 – login.spec.ts**

1. Login test
2. Invalid login test
3. Logout test

**Worker 2 – cart.spec.ts**

1. Add to cart test
2. Remove from cart test
3. Update quantity test

Both files can execute concurrently

Notice:

- Different files can run in parallel.
- Tests inside the same file run sequentially by default.

### **What is fully parallel execution?**

**Definition:** Fully parallel execution allows individual tests within the same test file to execute in parallel across available workers.

For example:

```typescript
import { test, expect } from '@playwright/test';

test.describe.configure({ mode: 'parallel' });

test('Login test', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle(/Example/);
});

test('Search test', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle(/Example/);
});

test('Cart test', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle(/Example/);
});
```

Here, tests inside the same `describe` block can execute in parallel.

### **Global fully parallel configuration**

You can also enable fully parallel execution across the entire project.

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests',

  fullyParallel: true,

  workers: 4,
});
```

Now Playwright can distribute individual tests across workers, including tests from the same file.

### **Important comparison**

| Feature         | Default    | Fully parallel        |
| --------------- | ---------- | --------------------- |
| Different files | Parallel   | Parallel              |
| Same file tests | Sequential | Parallel              |
| Configuration   | Default    | `fullyParallel: true` |
| Test isolation  | Important  | Critical              |

Note: Individual tests in a parallel describe group also run in separate worker processes, and should not depend on shared in-memory state.

## **2. What is serial execution?**

**Definition:** Serial execution means executing tests in a particular group sequentially, where the next test starts after the previous test completes.

In Playwright, we can configure serial execution using:

```typescript
test.describe.configure({ mode: 'serial' });
```

### **Real-world e-commerce example**

Imagine a checkout workflow:

1. Login.
2. Add product to cart.
3. Proceed to checkout.
4. Complete payment.

These operations depend on the previous steps.

## **Serial checkout workflow**

1. Login
2. Add product to cart
3. Proceed to checkout
4. Complete payment

Sequential dependency

Example:

```typescript
import { test, expect } from '@playwright/test';

test.describe('Checkout workflow', () => {

  test.describe.configure({ mode: 'serial' });

  test('Login', async ({ page }) => {
    await page.goto('https://example.com');
  });

  test('Add product to cart', async ({ page }) => {
    console.log('Adding product');
  });

  test('Checkout', async ({ page }) => {
    console.log('Proceeding to checkout');
  });

  test('Payment', async ({ page }) => {
    console.log('Completing payment');
  });

});
```

**Important:** Serial mode is not the same as fully parallel mode.

In serial mode:

- Tests execute in order.
- If a test fails, subsequent tests in the serial group are skipped.
- Playwright retries the serial group together if retries are configured.

### **Should we use serial execution frequently?**

Generally, no.

A good automation framework should have independent test cases.

Instead of depending on the Login test to execute before the Checkout test, each test should establish its own required preconditions.

For example, each test can log in through an API or use an authenticated storage state.

This makes tests more reliable and easier to distribute across workers.

## **3. What is test isolation?**

Very important interview topic

**Definition:** Test isolation means every test should execute independently without depending on the execution or data of another test.

Consider two tests:

- Test A: Add product to cart.
- Test B: Remove product from cart.

If Test B depends on Test A to add the product, the tests are not independent.

### **Problem with shared state**

Imagine two workers executing tests simultaneously.

**Shared database record**

**User ID: 101**

# **Cart = Empty**

**Worker 1**

Add product

Updates cart for User 101.

**Worker 2**

Remove product

Attempts to remove an item from the same cart.

**Potential conflict**

Both tests modify the same user/cart data. The result depends on execution timing.

This is a shared-state problem.

### **Common shared-state problems**

| Problem                | Example                                       |
| ---------------------- | --------------------------------------------- |
| Shared user            | Two tests modify the same account             |
| Shared cart            | Two tests add/remove products                 |
| Shared database record | One test deletes another's record             |
| Shared file            | Multiple workers overwrite a file             |
| Shared account balance | Two tests perform transactions simultaneously |

### **How to solve test isolation problems**

**Approach 1: Use unique test data**

Instead of using the same user for every test:

```typescript
const user = `test-user-${Date.now()}@example.com`;
```

For real parallel execution, generate a collision-resistant identifier and manage cleanup.

**Approach 2: Create independent test data**

Each test should create its own user, cart or order wherever practical.

**Approach 3: Use API-based test setup**

Instead of manually creating data through the UI, create it through APIs.

```typescript
test('Add product to cart', async ({ request }) => {

  const response = await request.post('/api/cart', {
    data: {
      userId: 'user-101',
      productId: 'product-001',
      quantity: 1
    }
  });

  expect(response.ok()).toBeTruthy();

});
```

This is an illustrative API example; the endpoint and authentication depend on your application.

**Approach 4: Clean up test data**

Delete test-created records after execution using fixtures or API calls.

## **4. Understanding Playwright execution modes**

Let's summarize the three important modes.

| Mode       | Behaviour                                         |
| ---------- | ------------------------------------------------- |
| `default`  | Files parallel, tests within each file sequential |
| `parallel` | Tests in the configured describe group parallel   |
| `serial`   | Tests in the configured describe group sequential |

### **Configuration examples**

**Default mode**

```typescript
test.describe('Login tests', () => {
  // Default: tests in this file/group run sequentially
});
```

**Parallel mode**

```typescript
test.describe.configure({
  mode: 'parallel'
});
```

**Serial mode**

```typescript
test.describe.configure({
  mode: 'serial'
});
```

**Fully parallel project**

```typescript
export default defineConfig({
  fullyParallel: true,
  workers: 4,
});
```

## **5. Practical implementation**

Let's create an example with independent e-commerce tests.

### **Project structure**

```plaintext
tests/
├── login.spec.ts
├── product.spec.ts
└── cart.spec.ts
```

### **Example 1: Independent tests**

```typescript
import { test, expect } from '@playwright/test';

test('User login', async ({ page }) => {
  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);
});

test('Product page', async ({ page }) => {
  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);
});

test('Cart page', async ({ page }) => {
  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);
});
```

Each test receives an isolated page and browser context through Playwright's built-in fixtures.

### **Example 2: Shared-state problem**

Avoid this approach:

```typescript
let cartItems: string[] = [];

test('Add product', async () => {
  cartItems.push('Laptop');
});

test('Verify cart', async () => {
  expect(cartItems).toContain('Laptop');
});
```

Why is this problematic?

- The second test depends on the first.
- Parallel tests may run in different worker processes.
- In-memory variables are not shared reliably between workers.
- Test execution order is not guaranteed in parallel mode.

### **Better approach**

```typescript
test('Verify cart', async ({ page }) => {

  // Create or prepare independent test data.
  // Login using this test's own setup.
  // Add the product.
  // Verify the cart.

});
```

Each test should prepare its own required state.

## **6. Important product-company interview scenario**

**Interviewer:** Your Playwright test suite passes when executed with one worker but fails when executed with four workers. How will you debug the issue?

### **Expected answer**

I would investigate test isolation and shared-state issues first.

My debugging approach would be:

1. Run the suite with one worker and confirm the baseline.
2. Run with multiple workers and identify failing tests.
3. Check whether tests are using the same user accounts.
4. Check for shared database records, carts and orders.
5. Check whether tests depend on execution order.
6. Check whether tests share files or other external resources.
7. Introduce unique test data and independent setup.
8. Re-run the suite with multiple workers.

I would also review application rate limits and machine resource contention if the failures are not caused by test dependencies.

**Interview takeaway:** A test suite that passes sequentially but fails in parallel often has a test isolation, shared-state or resource contention problem.

## **7. Interview questions and answers**

**Q1. What is fully parallel execution in Playwright?**

Fully parallel execution allows individual tests, including tests within the same file, to run simultaneously across available workers.

**Q2. What is the difference between parallel and serial execution?**

Parallel execution runs independent tests simultaneously, whereas serial execution runs tests in a defined sequence.

**Q3. What is test isolation?**

Test isolation ensures that one test does not depend on another test's execution, data or state.

**Q4. Why do tests fail in parallel but pass sequentially?**

Possible reasons include shared test data, race conditions, execution-order dependencies, shared resources and resource contention.

**Q5. How do you enable fully parallel execution?**

```typescript
export default defineConfig({
  fullyParallel: true,
  workers: 4,
});
```

**Q6. How do you configure serial execution?**

```typescript
test.describe.configure({
  mode: 'serial'
});
```

**Q7. Should we use serial execution to fix flaky tests?**

Not as the first solution. We should identify the underlying dependency or shared-state problem and make tests independent wherever possible. Serial execution is appropriate when a genuine sequence of dependent operations needs to be tested as a workflow.

## **8. Today's practical assignment**

Hands-on task

Build an e-commerce test suite with the following scenarios.

| Test   | Scenario             |
| ------ | -------------------- |
| Test 1 | Create user          |
| Test 2 | Login                |
| Test 3 | Search product       |
| Test 4 | Add product to cart  |
| Test 5 | Verify product price |

Complete these activities:

1. Run all tests with one worker.
2. Enable `fullyParallel: true`.
3. Run with four workers.
4. Identify any tests that depend on shared data.
5. Modify tests to use independent test data.
6. Compare sequential and parallel results.

**Important challenge:** Make sure Test 5 does not depend on Test 4. It should create or prepare its own cart state.

## **9. 20-minute coding and revision**

| Time  | Activity                                     |
| ----- | -------------------------------------------- |
| 5 min | Revise default vs fully parallel             |
| 5 min | Implement serial mode                        |
| 5 min | Identify shared-state problems               |
| 5 min | Explain test isolation in interview language |

### **Quick revision notes**

- Default: Different files can execute in parallel.
- Fully parallel: Individual tests can execute in parallel.
- Serial: Tests execute sequentially within a serial group.
- Test isolation: Every test manages its own required state.
- Shared state: Multiple tests access or modify the same resource.
- Race condition: Execution timing affects the result.
- Best practice: Independent tests with unique test data.

## **10. Assessment – Check your understanding**

**Day 2 knowledge check**

0/5 answered

**1. By default, how does Playwright execute tests within the same file?**

Always in parallel

Sequentially

Only one test executes

Randomly

**2. Which configuration enables fully parallel execution?**

parallel: true

workers: true

fullyParallel: true

serial: false

**3. Which mode executes tests sequentially within a describe group?**

parallel

serial

fullyParallel

worker

**4. Two workers modify the same shopping cart. What is the primary concern?**

Test isolation

Browser version

Locator syntax

TypeScript compilation

**5. A suite passes with one worker but fails with four. What should you investigate first?**

Remove assertions

Increase timeout everywhere

Shared state and test dependencies

Disable reporting

Submit answers

## **Next lesson**

**Week 10 – Day 3: Worker Fixtures vs Test Fixtures**

We will cover:

- What are test fixtures?
- What are worker-scoped fixtures?
- Test-scoped vs worker-scoped resources.
- Creating worker-specific users.
- Sharing resources safely across tests within a worker.
- Practical implementation using Playwright custom fixtures.

**Interview focus:** How would you create unique users or database connections for each Playwright worker?
