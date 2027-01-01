# **Week 10 – Day 3: Worker Fixtures vs Test Fixtures**



SDET Master Preparation

40 min theory + practical



## **Today's learning objectives**

By the end of today's lesson, you should understand:

1. What fixtures are in Playwright.
2. What test-scoped fixtures are.
3. What worker-scoped fixtures are.
4. Differences between test and worker fixtures.
5. How to create worker-specific resources.
6. How to manage users, database connections and test data across workers.
7. How product companies use fixtures in large automation frameworks.

## **1. What are fixtures in Playwright?**

**Definition:** Fixtures are reusable setup and teardown mechanisms that provide the resources required by test cases.

In simple words:

Fixtures help us prepare everything before a test and clean up everything after a test.

### **Real-world e-commerce example**

Imagine you are testing an e-commerce application.

Before executing a test, you might need:

- Browser
- Browser context
- Page
- Logged-in user
- Test data
- API client
- Database connection

Instead of writing setup and cleanup code repeatedly in every test, we can use fixtures.

### **Without fixtures**

Imagine three tests need login functionality.

```typescript
test('Test 1', async ({ page }) => {
  await page.goto('/login');

  // Login implementation
});

test('Test 2', async ({ page }) => {
  await page.goto('/login');

  // Login implementation
});

test('Test 3', async ({ page }) => {
  await page.goto('/login');

  // Login implementation
});
```

Problems:

- Duplicate code.
- Difficult maintenance.
- Repeated setup logic.
- Changes need to be made in multiple places.

### **With fixtures**

We can create reusable setup logic and share it across tests.

```typescript
import { test, expect } from '@playwright/test';

test('Verify product page', async ({ page }) => {
  await page.goto('/products');

  await expect(page).toHaveURL(/products/);
});
```

Here, Playwright's built-in `page` fixture automatically provides a page.

You don't need to manually create and close the browser context for every test.

## **2. Understanding test-scoped fixtures**

Important

**Definition:** A test-scoped fixture is created separately for each test and is cleaned up after that test finishes.

In Playwright, the default fixture scope is `test`.

### **Example**

Suppose you have three tests.

- Test 1 needs a browser page.
- Test 2 needs a browser page.
- Test 3 needs a browser page.

Each test gets its own isolated page and browser context.

**Test-scoped fixture lifecycle**

**Test 1**

Create

New page/context

Execute

Cleanup

**Test 2**

Create

New page/context

Execute

Cleanup

**Test 3**

Create

New page/context

Execute

Cleanup

Every test receives its own test-scoped resources.

### **Practical example**

```typescript
import { test, expect } from '@playwright/test';

test('Login test', async ({ page }) => {
  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);
});

test('Product test', async ({ page }) => {
  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);
});
```

What happens internally?

1. Playwright creates the required page fixture.
2. Test executes.
3. Playwright cleans up the test-scoped resources.
4. The next test gets its own page and context.

**Important:** The browser process itself is generally reused within a worker. The browser context and page are isolated per test.

## **3. Understanding worker-scoped fixtures**

**Definition:** A worker-scoped fixture is created once per worker process and can be reused by tests executed within that worker.

Unlike test-scoped fixtures, worker-scoped fixtures are not recreated for every test.

### **Real-world example**

Suppose your Playwright configuration has four workers.

Each worker needs a separate test user.

Instead of creating a new user for every test, you can create one user per worker and reuse it for tests within that worker.

## **Worker-scoped fixture lifecycle**

**Worker 1**

**User 1**

Created once per worker

Test 1

Test 2

Test 3

Reused

**Worker 2**

**User 2**

Created once per worker

Test 1

Test 2

Test 3

Reused

**Worker 3**

**User 3**

Created once per worker

Test 1

Test 2

Test 3

Reused

**Worker 4**

**User 4**

Created once per worker

Test 1

Test 2

Test 3

Reused

Illustrative example: each worker owns its own user resource.

For example:

| Worker   | User   |
| -------- | ------ |
| Worker 1 | user-1 |
| Worker 2 | user-2 |
| Worker 3 | user-3 |
| Worker 4 | user-4 |

This avoids multiple workers modifying the same user account.

### **How to create a worker-scoped fixture**

Playwright supports custom fixtures using `test.extend()`.

Example:

```typescript
import { test as base } from '@playwright/test';

type WorkerFixtures = {
  workerUser: {
    username: string;
    password: string;
  };
};

export const test = base.extend<{}, WorkerFixtures>({

  workerUser: [
    async ({}, use, workerInfo) => {

      const user = {
        username: `worker-${workerInfo.workerIndex}@example.com`,
        password: 'Test@123'
      };

      await use(user);

    },
    { scope: 'worker' }
  ]

});
```

Let's understand the important parts.

| Code              | Meaning                               |
| ----------------- | ------------------------------------- |
| `base.extend()`   | Creates custom fixtures               |
| `workerUser`      | Fixture name                          |
| `scope: 'worker'` | Creates fixture once per worker       |
| `workerInfo`      | Provides worker information           |
| `workerIndex`     | Identifies the worker                 |
| `use(user)`       | Makes the resource available to tests |

Note: This example creates user credentials as an object. In a real application, you would also provision the user through an API or database and clean it up when the worker fixture finishes.

### **Using the worker fixture**

```typescript
import { test, expect } from './fixtures';

test('Verify worker user', async ({ workerUser }) => {

  console.log(workerUser.username);

  expect(workerUser.username).toContain('worker-');

});
```

Every test running in the same worker can access that worker's user.

## **4. Test fixtures vs worker fixtures**

This is one of today's most important interview topics.

| Parameter      | Test-scoped fixture        | Worker-scoped fixture             |
| -------------- | -------------------------- | --------------------------------- |
| Lifetime       | One test                   | One worker                        |
| Creation       | Before each consuming test | Once per worker                   |
| Cleanup        | After each consuming test  | When worker shuts down            |
| Resource reuse | Not across tests           | Across tests in same worker       |
| Isolation      | Per test                   | Per worker                        |
| Example        | Page, browser context      | Worker user, worker DB connection |

### **Easy way to remember**

- Test fixture = One resource for one test.
- Worker fixture = One resource for multiple tests within one worker.

**Important interview point:** Worker-scoped does not mean globally shared across all workers. Each worker has its own instance.

## **5. Real-world implementation: Worker-specific users**

Let's implement a more practical e-commerce scenario.

### **Problem statement**

Your company has 100 automated tests running with four workers.

Every worker needs a unique user account to avoid data conflicts.

Expected result:

- Worker 0 → User 0
- Worker 1 → User 1
- Worker 2 → User 2
- Worker 3 → User 3

### **Step 1: Create fixture file**

Create:

`tests/fixtures.ts`

```typescript
import { test as base } from '@playwright/test';

type WorkerFixtures = {
  testUser: {
    email: string;
    password: string;
  };
};

export const test = base.extend<{}, WorkerFixtures>({

  testUser: [
    async ({}, use, workerInfo) => {

      const user = {
        email: `user-${workerInfo.workerIndex}@example.com`,
        password: 'Test@123'
      };

      console.log('Creating worker user:', user.email);

      // In a real project:
      // Create the user through an API.

      await use(user);

      // In a real project:
      // Delete the user through an API.

      console.log('Cleaning worker user:', user.email);

    },
    { scope: 'worker' }
  ]

});

export { expect } from '@playwright/test';
```

### **Step 2: Use the fixture in test cases**

Create:

`tests/worker-user.spec.ts`

```typescript
import { test, expect } from './fixtures';

test('Verify worker user 1', async ({ testUser }) => {

  console.log('Executing:', testUser.email);

  expect(testUser.email).toContain('user-');

});

test('Verify worker user 2', async ({ testUser }) => {

  console.log('Executing:', testUser.email);

  expect(testUser.email).toContain('user-');

});
```

### **Step 3: Configure workers**

In `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({

  testDir: './tests',

  workers: 4,

  fullyParallel: true,

});
```

### **Step 4: Execute**

```bash
npx playwright test worker-user.spec.ts
```

Observe the console output.

Tests running in the same worker will receive the same worker user.

Tests running in different workers will receive different worker users.

**Note:** Playwright can restart a worker after a failure. A restarted worker gets a new worker-scoped fixture instance, so do not assume its resources survive worker restarts.

## **6. When should we use test fixtures vs worker fixtures?**

Let's consider some real-world SDET scenarios.

| Resource                | Recommended scope | Reason                                 |
| ----------------------- | ----------------- | -------------------------------------- |
| Browser page            | Test              | Each test needs an isolated page       |
| Browser context         | Test              | Isolated cookies and sessions          |
| Test user               | Depends           | Unique per test or reusable per worker |
| Database connection     | Depends           | Can be worker-specific                 |
| API client              | Depends           | Can be test or worker scoped           |
| Worker-specific account | Worker            | Reused within that worker              |
| Temporary order         | Test              | Each test should own its order         |

### **Product-company example**

Imagine you are automating a banking application.

You have 20 workers executing tests.

You can design:

- One unique customer account per worker.
- One database connection per worker.
- One browser context per test.
- One page per test.
- One transaction record per test.

This architecture reduces data conflicts and supports scalable parallel execution.

However, if tests modify the same worker account, you still need to prevent conflicts between tests within that worker. Worker-scoped resources are reusable, not automatically isolated.

## **7. Important interview scenario**

**Interviewer:** You have 500 Playwright tests running across 10 workers. Every worker needs a unique user account. How would you implement this?

### **Expected answer**

I would create a custom worker-scoped fixture using Playwright's `test.extend()`.

Inside the fixture, I would use `workerInfo.workerIndex` to generate a unique identifier for each worker.

I would provision a dedicated user through an API, expose that user to all tests running within that worker, and clean up the account when the worker finishes.

This would reduce repeated user creation and prevent different workers from modifying the same user account.

I would also ensure that tests do not conflict while using the same worker account.

## **8. Common mistakes to avoid**

**Mistake 1: Using worker scope for everything**

Not every resource should be worker-scoped.

A page or browser context should generally be test-scoped to maintain test isolation.

**Mistake 2: Sharing the same user across all workers**

This can cause cart, order and account conflicts.

**Mistake 3: Forgetting cleanup**

Worker-specific users and database records should be cleaned up after execution.

**Mistake 4: Assuming worker fixtures survive retries**

Workers can restart after failures. Worker fixtures may be recreated.

**Mistake 5: Confusing worker scope with global scope**

Each worker has its own fixture instance. There is no automatic sharing between workers.

## **9. Interview questions and answers**

**Q1. What are fixtures in Playwright?**

Fixtures are reusable setup and teardown mechanisms that provide resources required by test cases.

**Q2. What is the difference between test-scoped and worker-scoped fixtures?**

Test-scoped fixtures are created for individual tests, whereas worker-scoped fixtures are created once per worker and reused by tests running in that worker.

**Q3. How do you create a worker-scoped fixture?**

Using `test.extend()` and specifying:

```typescript
{ scope: 'worker' }
```

**Q4. What is&#x20;**`workerInfo.workerIndex`**?**

It provides the index of the worker process, which can help generate unique test data and resources for each worker.

**Q5. Can multiple workers share the same worker-scoped fixture instance?**

No. Each worker creates and maintains its own fixture instance.

**Q6. Why are worker fixtures useful in large automation frameworks?**

They reduce repeated resource setup and allow workers to use dedicated resources such as test accounts, API clients or database connections.

**Q7. Does a worker-scoped fixture guarantee test isolation?**

No. It isolates resources between workers, but tests within the same worker may still modify shared resources. Additional test-data management is required.

## **10. Today's practical assignment**

Hands-on assignment

Build a worker fixture for an e-commerce application.

**Requirements:**

1. Create a custom fixture named `workerUser`.
2. Configure four workers.
3. Generate unique email addresses using `workerInfo.workerIndex`.
4. Create the user through an API (or simulate user creation initially).
5. Reuse the user across tests in the same worker.
6. Clean up the user after the worker finishes.

**Expected output:**

```plaintext
Worker 0 -> user-0@example.com
Worker 1 -> user-1@example.com
Worker 2 -> user-2@example.com
Worker 3 -> user-3@example.com
```

### **Bonus assignment**

Create another fixture named `testOrder` with the default test scope.

Compare:

- How many times `workerUser` is created.
- How many times `testOrder` is created.
- When each resource is cleaned up.

## **11. 20-minute coding and revision**

| Time  | Activity                                    |
| ----- | ------------------------------------------- |
| 5 min | Revise fixture fundamentals                 |
| 5 min | Implement test-scoped fixture               |
| 5 min | Implement worker-scoped fixture             |
| 5 min | Explain worker-specific resource management |

### **Quick revision notes**

- Fixture = Reusable setup and teardown.
- Test scope = One instance per test.
- Worker scope = One instance per worker.
- `test.extend()` = Create custom fixtures.
- `workerInfo.workerIndex` = Identify worker.
- Worker fixtures reduce repeated setup.
- Worker-specific resources help avoid cross-worker conflicts.
- Worker scope does not automatically guarantee test isolation.

## **12. Assessment – Check your understanding**

**Day 3 knowledge check**

0/5 answered

**1. What is a fixture in Playwright?**

A locator strategy

Reusable setup and teardown mechanism

A browser extension

A reporting tool

**2. What is the default fixture scope?**

Worker

Project

Test

Global

**3. How do you define a worker-scoped fixture?**

scope: 'test'

scope: 'worker'

worker: true

parallel: true

**4. What is the purpose of workerInfo.workerIndex?**

Get the browser URL

Identify the worker process

Count assertions

Find the test title

**5. If four workers use a worker-scoped fixture, how many instances are created?**

One

Two

Four

One per test

Submit answers

## **Next lesson**

**Week 10 – Day 4: Sharding and Distributed Execution**

Topics we will cover:

- What is test sharding?
- Why do product companies use sharding?
- Difference between workers and shards.
- Running tests across four shards.
- Sharding in CI/CD pipelines.
- Combining workers and sharding.
- Practical Playwright implementation.

**Interview focus:** How would you distribute a 1,000-test Playwright suite across multiple CI machines to reduce execution time?
