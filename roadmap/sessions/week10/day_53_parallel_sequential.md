# **Week 10 – Day 1: Sequential vs Parallel Execution and Workers**



SDET Master Preparation

40 min theory + practical



## **Today's learning objectives**

By the end of today's lesson, you should be able to:

1. Explain sequential vs parallel test execution.
2. Understand Playwright workers.
3. Configure multiple workers in Playwright.
4. Understand how parallel execution reduces execution time.
5. Explain when to use parallel execution in product-based companies.

## **1. What is sequential test execution?**

**Definition:** Sequential execution means executing test cases one after another. The next test starts only after the previous test finishes.

### **Real-world example**

Imagine an e-commerce application with five test cases:

- Test 1: Login
- Test 2: Search product
- Test 3: Add product to cart
- Test 4: Checkout
- Test 5: Logout

In sequential execution:

## **Sequential execution**

1. Test 1 – Login&#x20;

   Running

2. Test 2 – Search product

3. Test 3 – Add to cart

4. Test 4 – Checkout

5. Test 5 – Logout

Each test waits for the previous test to finish.

Suppose each test takes 10 seconds.

Total execution time:

\\[ 5 \times 10 = 50 \text{ seconds} \\]

**Advantages:**

- Easy to understand and debug.
- Less resource consumption.
- Useful when tests depend on shared state.

**Disadvantages:**

- Slower execution.
- Poor scalability for large test suites.
- CI/CD pipelines take longer.

## **2. What is parallel test execution?**

**Definition:** Parallel execution means executing multiple independent test cases simultaneously instead of running them one after another.

In Playwright, parallel execution is managed using **workers**.

### **Real-world example**

Imagine you have five independent test cases and configure five workers.

## **Parallel execution**

**Worker 1**

Running

Test 1

**Worker 2**

Running

Test 2

**Worker 3**

Running

Test 3

**Worker 4**

Running

Test 4

**Worker 5** – Test 5

Running

All five independent tests can run simultaneously.

If all five tests take 10 seconds:

\\[ \text{Total time} \approx 10 \text{ seconds} \\]

Actual execution time can be higher because of browser startup, machine resources and scheduling overhead.

### **Sequential vs parallel comparison**

| Parameter      | Sequential | Parallel       |
| -------------- | ---------- | -------------- |
| Execution      | One by one | Simultaneously |
| Speed          | Slower     | Faster         |
| Workers        | Usually 1  | Multiple       |
| Resource usage | Lower      | Higher         |
| Debugging      | Easier     | Can be harder  |
| Test isolation | Important  | Critical       |

## **3. What are workers in Playwright?**

**Definition:** A worker is an independent process that executes test cases.

Each Playwright worker:

- Runs tests independently.
- Has its own browser instance.
- Has its own worker-level fixtures.
- Can execute multiple tests during its lifetime.
- Can run tests concurrently with other workers.

### **Example**

Suppose you have 100 test cases and configure four workers.

Playwright distributes test execution across the available workers.

## **100 tests distributed across 4 workers**

**Worker 1**

Tests 1–25

**Worker 2**

Tests 26–50

**Worker 3**

Tests 51–75

**Worker 4**

Tests 76–100

Illustrative distribution. Actual scheduling is managed by Playwright and need not be evenly divided.

Important: A worker does not necessarily execute exactly 25 tests. Playwright schedules tests based on availability and execution duration.

## **4. How to configure workers in Playwright**

Let's implement this practically.

### **Step 1: Create a Playwright project**

If you already have a Playwright project, continue to Step 2.

```bash
npm init playwright@latest
```

### **Step 2: Understand the default configuration**

Open `playwright.config.ts`.

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests',

  workers: 4,

  use: {
    headless: true,
  },
});
```

**Important configuration:**

```typescript
workers: 4
```

This tells Playwright to use up to four worker processes.

### **Step 3: Create test cases**

Create `tests/parallel.spec.ts`.

```typescript
import { test, expect } from '@playwright/test';

test('Login test', async ({ page }) => {
  console.log('Login test running');

  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);
});

test('Product search test', async ({ page }) => {
  console.log('Product search running');

  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);
});

test('Cart test', async ({ page }) => {
  console.log('Cart test running');

  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);
});

test('Checkout test', async ({ page }) => {
  console.log('Checkout test running');

  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);
});
```

These are independent demonstration tests, not actual e-commerce workflows.

### **Step 4: Execute tests**

Run:

```bash
npx playwright test
```

Playwright will use the configured four workers.

### **Step 5: Override workers from the command line**

You can override the configuration without modifying the config file.

```bash
npx playwright test --workers=2
```

Run with one worker:

```bash
npx playwright test --workers=1
```

Run with four workers:

```bash
npx playwright test --workers=4
```

## **5. How much time can parallel execution save?**

Let's consider a product company's automation suite.

Assumptions:

- 100 independent tests.
- Each test takes 10 seconds.
- Ignore startup and scheduling overhead.

| Workers | Approx. execution time |
| ------- | ---------------------- |
| 1       | 1,000 seconds          |
| 2       | 500 seconds            |
| 4       | 250 seconds            |
| 5       | 200 seconds            |
| 10      | 100 seconds            |

Execution time vs workers

Illustrative time for 100 tests, each taking 10 seconds.

0 sec300 sec600 sec900 sec1.2K sec124510

**Interview point:** Increasing workers does not always improve execution time. Too many workers can cause CPU, memory and network contention.

## **6. Product-company real-world scenario**

Imagine an e-commerce company with 1,000 automated UI tests.

Initially:

- Tests run sequentially.
- Execution takes 3 hours.
- Developers wait for automation results.
- CI/CD feedback becomes slow.

The SDET team decides to introduce parallel execution.

Their strategy:

1. Analyse test dependencies.
2. Identify tests that can execute independently.
3. Configure multiple workers.
4. Ensure every test manages its own test data.
5. Monitor CPU and memory usage.
6. Track execution time and flaky tests.

Result: Faster feedback and improved CI/CD efficiency.

**Important:** Parallel execution should not be enabled blindly. First, make sure tests are independent and properly isolated.

## **7. Interview questions and answers**

**Q1. What is parallel execution in Playwright?**

Parallel execution means running multiple independent test cases simultaneously using multiple worker processes to reduce overall execution time.

**Q2. What is a worker in Playwright?**

A worker is an independent process responsible for executing test cases. Each worker has its own browser instance and execution environment.

**Q3. How do you configure workers in Playwright?**

We can configure workers in `playwright.config.ts`:

```typescript
export default defineConfig({
  workers: 4,
});
```

Alternatively:

```bash
npx playwright test --workers=4
```

**Q4. Does increasing workers always improve performance?**

No. Increasing workers consumes more CPU and memory. Excessive parallelism can cause resource contention and make tests slower or unstable.

**Q5. What is the difference between a worker and a browser page?**

A worker is an independent process that executes tests. A page is a browser tab used for interacting with a web application. A worker can create and use multiple pages during execution.

**Q6. What challenges can occur during parallel execution?**

- Shared test data conflicts.
- Multiple tests modifying the same records.
- Resource contention.
- Race conditions.
- Tests depending on execution order.
- Flaky tests.

We will explore these problems in detail on Day 2.

## **8. Today's practical assignment**

Hands-on task

Create a Playwright project with the following requirements:

**Task 1:** Create five independent test cases.

**Task 2:** Configure four workers.

**Task 3:** Execute the test suite using:

```bash
npx playwright test
```

**Task 4:** Execute again using one worker:

```bash
npx playwright test --workers=1
```

**Task 5:** Compare the execution duration.

**Task 6:** Answer:

1. Which execution was faster?
2. How many workers were used?
3. Did all tests pass?
4. Why might parallel execution fail even when individual tests pass sequentially?

## **9. 20-minute coding and revision**

Today's coding revision:

| Time  | Activity                       |
| ----- | ------------------------------ |
| 5 min | Explain sequential vs parallel |
| 5 min | Configure workers              |
| 5 min | Run with 1 and 4 workers       |
| 5 min | Compare execution results      |

### **Quick revision notes**

- Sequential = one test after another.
- Parallel = multiple tests simultaneously.
- Worker = independent process executing tests.
- `workers: 4` = configure four workers.
- `--workers=1` = execute using one worker.
- Parallel execution improves feedback speed.
- Test isolation is essential for reliable parallel execution.

## **10. Assessment – Check your understanding**

**Day 1 knowledge check**

0/5 answered

**1. What is the main purpose of parallel execution?**

Reduce test coverage

Reduce execution time

Avoid assertions

Remove test dependencies

**2. What does a Playwright worker represent?**

A browser locator

An independent process

An API endpoint

A test assertion

**3. How do you configure four workers?**

parallel: 4

threads: 4

workers: 4

pages: 4

**4. What can happen if too many workers are configured?**

CPU and memory contention

Automatic test isolation

All tests become faster

Assertions are skipped

**5. What is essential for reliable parallel execution?**

Using the same test data everywhere

Depending on test order

Test isolation

Disabling assertions

Submit answers

**Next lesson: Week 10 Day 2 – Fully Parallel, Serial Execution and Test Isolation**

We will cover `fullyParallel`, `test.describe.configure({ mode: 'serial' })`, shared-state problems, race conditions, and how to make tests safe for parallel execution.
