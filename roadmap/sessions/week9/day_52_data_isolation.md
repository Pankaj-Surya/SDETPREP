# **Week 9 – Day 6: Data Isolation, Test Independence and Worker-Specific Data**

**Today's goal:** Design automated tests that can run independently and safely in parallel without interfering with each other's test data.

**20-minute coding/revision:** Generate independent test data for parallel Playwright tests using TypeScript.

## **1. What is test data isolation?**

**Test data isolation** means each test should use its own data or a safely isolated set of shared data so that one test cannot affect another test's result.

Imagine two tests running against the same e-commerce application:

- Test A adds a laptop to a customer's cart.
- Test B removes all products from that customer's cart.

If both tests use the same customer account and cart, their execution can interfere.

**Without data isolation**

**Shared customer account**

customer\@example.com

**Test A**

Adds laptop

**Test B**

Clears cart

Possible conflict

Test A may fail because Test B changed the cart.

**With data isolation**

**Test A**

Account A

Own cart

**Test B**

Account B

Own cart

Independent execution

**Interview definition:** Test data isolation ensures that each test operates on independent data, preventing interference and making test results reliable.

## **2. What is test independence?**

A test is independent when it can execute:

- Without depending on another test.
- In any execution order.
- Individually or as part of the complete suite.
- In parallel with other tests.
- After a previous test has failed.

### **Example: Dependent tests (bad design)**

```typescript
test('Register user', async ({ page }) => {
  // Creates a customer account
});

test('Login user', async ({ page }) => {
  // Assumes previous test created the account
});

test('Place order', async ({ page }) => {
  // Assumes previous tests created and logged in the user
});
```

Problem: If the registration test fails, the next two tests may also fail.

### **Independent tests (better design)**

```typescript
test('Register user', async ({ page }) => {
  const user = createUser();

  // Register this test's own user
});

test('Login user', async ({ page }) => {
  // Use a dedicated, pre-created login account
});

test('Place order', async ({ page }) => {
  // Create or prepare this test's own customer and cart
});
```

Each test prepares its own prerequisites.

**Important:** Test independence does not mean every test must create a brand-new account. A stable, read-only shared product catalogue can be reused. The key is that tests must not mutate shared state in ways that affect each other.

## **3. Why does parallel execution create problems?**

Playwright can run multiple tests simultaneously using worker processes.

Suppose you have four tests:

- Test A: Update customer address.
- Test B: Update customer phone number.
- Test C: Place an order.
- Test D: Empty the cart.

If all four tests use the same customer account, they may overwrite each other's changes.

This is a **race condition**: the outcome depends on the timing and order of concurrent operations.

[Test Automation Frameworks: Playwright, Selenium, Cypress, and Appium Compared | Autonoma AI](https://images.openai.com/static-rsc-4/teLw8amwnWy8ZReGr1GdKrF2mns0zSk5GWr3TxPCv89G_sqUbyfET3JqNM3V3jZBWjnJcYe4ETQet9J8oXnG8BqWrzt-tW1piJNwKn_i5ksrH4JJoysmOBtNnobBx1HyCsSqVxUJPmNJ-nf2RbM6mescQeCucsVZS7jbfyjfncM?purpose=inline)

[getautonoma.com](https://www.getautonoma.com/blog/test-automation-frameworks-guide?utm_source=chatgpt.com)

### **Example**

```plaintext
Worker 1                  Worker 2
   |                         |
   | Read cart               |
   |                         | Read cart
   |                         |
   | Add laptop              |
   |                         | Remove all items
   |                         |
   | Verify laptop           |
   |                         |
   | Test may fail!          |
```

Both workers are modifying the same cart.

**Solution:** Give each test its own customer, cart and order wherever possible.

## **4. Understand Playwright workers**

A worker is a separate operating-system process that executes Playwright tests.

Example configuration:

```typescript
// playwright.config.ts

import { defineConfig } from '@playwright/test';

export default defineConfig({
  fullyParallel: true,

  workers: process.env.CI ? 2 : 4,

  retries: process.env.CI ? 2 : 0,

  use: {
    baseURL: 'https://qa.shop.example.com'
  }
});
```

Here:

- Local execution can use four workers.
- CI execution uses two workers.
- `fullyParallel: true` allows individual tests to run in parallel, subject to Playwright's scheduling and test grouping rules.
- Retries rerun failed tests according to the configured policy.

The worker count should be chosen based on machine resources and the capacity of the test environment. More workers do not always mean faster or more reliable tests.

### **Worker execution diagram**

```plaintext
             Playwright Test Runner
                       |
          ---------------------------
          |            |            |
       Worker 0     Worker 1     Worker 2
          |            |            |
       Test A       Test B       Test C
       Test D       Test E       Test F
          |            |            |
          ----------- Database -----------
```

Workers are separate processes, not simply JavaScript threads.

## **5.&#x20;**`workerIndex`**&#x20;vs&#x20;**`parallelIndex`

This is an important Playwright interview topic.

Playwright provides two useful properties through `testInfo` and `workerInfo`.

| Property        | Meaning                                                   |
| --------------- | --------------------------------------------------------- |
| `parallelIndex` | Identifies the worker slot, starting at 0                 |
| `workerIndex`   | Identifies the worker process within the current test run |

Example:

```typescript
import { test } from '@playwright/test';

test('Check worker information', async ({ page }, testInfo) => {
  console.log('Parallel Index:', testInfo.parallelIndex);
  console.log('Worker Index:', testInfo.workerIndex);
});
```

Suppose you run four workers:

| Worker slot | `parallelIndex` | Initial `workerIndex` |
| ----------- | --------------- | --------------------- |
| Worker 1    | 0               | 0                     |
| Worker 2    | 1               | 1                     |
| Worker 3    | 2               | 2                     |
| Worker 4    | 3               | 3                     |

If a worker is restarted after a failure, its replacement gets a new `workerIndex`, while the parallel slot's `parallelIndex` is reused.

**Which should you use?**

- Use `parallelIndex` when assigning a worker-specific account or resource to a parallel slot.
- Use `workerIndex` when you need to identify a particular worker process.
- Neither value alone guarantees uniqueness across separate CI runs. Include a run ID or UUID.

## **6. Three strategies for test data isolation**

### **Strategy 1: Unique data per test**

Generate a new customer for each test.

```typescript
import { faker } from '@faker-js/faker';

export function createUser() {
  const id = faker.string.uuid();

  return {
    name: faker.person.fullName(),
    email: `customer-${id}@example.com`,
    password: 'TestPassword@123'
  };
}
```

Each test receives a different email address.

Best for:

- Registration tests.
- Checkout tests.
- Order creation.
- Customer profile updates.

### **Strategy 2: Worker-specific data**

Each worker gets a different account.

```plaintext
Worker 0 → customer-worker-0
Worker 1 → customer-worker-1
Worker 2 → customer-worker-2
```

Best when:

- Creating a customer is expensive.
- Multiple tests within a worker can safely reuse an account.
- The account state can be reset between tests.

Be careful: a worker-scoped account is shared by tests running in that worker. If those tests modify the account, you must reset its state or use unique test-level data instead.

### **Strategy 3: Separate database or tenant**

For larger applications, teams may use:

- Separate databases.
- Separate schemas.
- Separate tenants.
- Dedicated test environments.
- Isolated test namespaces.

This provides stronger isolation, but requires infrastructure support.

## **7. Practical implementation: independent data for parallel tests**

Let's build a small framework example using our e-commerce application.

### **Recommended folder structure**

```plaintext
automation-framework/
│
├── config/
│   └── env.ts
│
├── test-data/
│   ├── user.factory.ts
│   └── worker-data.ts
│
├── fixtures/
│   └── user.fixture.ts
│
├── services/
│   └── user-api.service.ts
│
├── tests/
│   └── parallel-checkout.spec.ts
│
└── playwright.config.ts
```

### **Step 1: Create a unique user factory**

File: `test-data/user.factory.ts`

```typescript
import { faker } from '@faker-js/faker';

export interface User {
  name: string;
  email: string;
  password: string;
}

export function createUser(): User {
  const uniqueId = faker.string.uuid();

  return {
    name: faker.person.fullName(),
    email: `customer-${uniqueId}@example.com`,
    password: 'TestPassword@123'
  };
}
```

Every call to `createUser()` generates a different email address.

### **Step 2: Create worker-specific data**

File: `test-data/worker-data.ts`

```typescript
import { faker } from '@faker-js/faker';

export function createWorkerUser(
  parallelIndex: number,
  runId: string
) {
  return {
    name: faker.person.fullName(),
    email: `worker-${parallelIndex}-${runId}@example.com`,
    password: 'TestPassword@123'
  };
}
```

Example:

```typescript
const user = createWorkerUser(0, 'build-123');

console.log(user.email);
```

Expected email:

```plaintext
worker-0-build-123@example.com
```

Here, `build-123` represents a unique test-run identifier. In real CI, obtain it from your CI provider or generate a UUID for the run.

**Why include a run ID?**

Imagine yesterday's CI run created:

```plaintext
worker-0-build-123@example.com
```

Today's run could use the same parallel index. Without a run ID, the email might collide with existing test data.

### **Step 3: Create a worker-scoped fixture**

A worker-scoped fixture is initialized once per worker process and shared by tests running in that worker.

File: `fixtures/worker.fixture.ts`

```typescript
import { test as base } from '@playwright/test';
import { createWorkerUser } from '../test-data/worker-data';

type WorkerFixtures = {
  workerUser: ReturnType<typeof createWorkerUser>;
};

export const test = base.extend<{}, WorkerFixtures>({
  workerUser: [
    async ({}, use, workerInfo) => {
      const runId =
        process.env.TEST_RUN_ID ?? 'local-run';

      const user = createWorkerUser(
        workerInfo.parallelIndex,
        runId
      );

      console.log(
        `Worker ${workerInfo.parallelIndex}: ${user.email}`
      );

      await use(user);

      // Worker-level cleanup can be added here.
    },
    { scope: 'worker' }
  ]
});

export { expect } from '@playwright/test';
```

**Important fixture syntax:**

```typescript
base.extend<{}, WorkerFixtures>
```

The first generic represents test-scoped custom fixtures; the second represents worker-scoped custom fixtures.

Also notice that this fixture does not use the built-in `request` fixture. That fixture is test-scoped and cannot be injected into a worker-scoped fixture.

### **Step 4: Create a test-scoped fixture**

A test-scoped fixture creates separate data for each test. This is usually the safer choice when tests modify customer data.

File: `fixtures/user.fixture.ts`

```typescript
import { test as base, request } from '@playwright/test';
import { createUser, User } from '../test-data/user.factory';

type UserFixtures = {
  registeredUser: User;
};

export const test = base.extend<UserFixtures>({
  registeredUser: async ({}, use) => {
    const apiContext = await request.newContext({
      baseURL: process.env.API_URL
    });

    const user = createUser();
    let userId: string | undefined;

    try {
      const response = await apiContext.post('/users', {
        data: user
      });

      if (response.status() !== 201) {
        throw new Error(
          `User creation failed with status ${response.status()}`
        );
      }

      const responseBody = await response.json();
      userId = responseBody.id;

      if (!userId) {
        throw new Error('Created user ID was not returned');
      }

      await use(user);
    } finally {
      try {
        if (userId) {
          const deleteResponse = await apiContext.delete(
            `/users/${userId}`
          );

          if (!deleteResponse.ok()) {
            throw new Error(
              `User cleanup failed: ${deleteResponse.status()}`
            );
          }
        }
      } finally {
        await apiContext.dispose();
      }
    }
  }
});

export { expect } from '@playwright/test';
```

This fixture:

1. Generates a unique user.
2. Creates the user through an API.
3. Provides the user to the test.
4. Deletes the user after the test.
5. Disposes of the API context.

The API URL and endpoints are illustrative. The actual application must support these operations.

**One important production consideration:** A cleanup failure should be visible in the test results, but your framework should also preserve the original test failure. In a mature framework, capture both errors and report them separately rather than accidentally replacing the original failure with a teardown error.

### **Step 5: Use the fixture in parallel tests**

File: `tests/parallel-checkout.spec.ts`

```typescript
import { test, expect } from '../fixtures/user.fixture';

test('Customer A can access checkout', async ({
  page,
  registeredUser
}) => {
  console.log('Test A:', registeredUser.email);

  await page.goto('/login');

  await page.getByLabel('Email').fill(
    registeredUser.email
  );

  await page.getByLabel('Password').fill(
    registeredUser.password
  );

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await page.goto('/checkout');

  await expect(
    page.getByRole('heading', { name: 'Checkout' })
  ).toBeVisible();
});

test('Customer B can access checkout', async ({
  page,
  registeredUser
}) => {
  console.log('Test B:', registeredUser.email);

  await page.goto('/login');

  await page.getByLabel('Email').fill(
    registeredUser.email
  );

  await page.getByLabel('Password').fill(
    registeredUser.password
  );

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await page.goto('/checkout');

  await expect(
    page.getByRole('heading', { name: 'Checkout' })
  ).toBeVisible();
});
```

Each test gets its own `registeredUser`, even when both tests run at the same time.

### **Step 6: Run tests in parallel**

```bash
npx playwright test tests/parallel-checkout.spec.ts --workers=2
```

For CI:

```bash
TEST_RUN_ID=build-123 npx playwright test --workers=2
```

PowerShell:

```powershell
$env:TEST_RUN_ID="build-123"
npx playwright test --workers=2
```

**Expected execution concept**

**Worker 0**

Test A

Unique User A

Own cart and order

**Worker 1**

Test B

Unique User B

Own cart and order

Both tests can run without sharing mutable customer data.

The exact worker assignment is controlled by Playwright's scheduler. Do not assume a particular test will always run in a particular worker.

## **8. Worker-scoped vs test-scoped fixtures**

This is a frequently asked interview question.

| Feature              | Test-scoped fixture      | Worker-scoped fixture                       |
| -------------------- | ------------------------ | ------------------------------------------- |
| Created              | For each test            | Once per worker process                     |
| Shared between tests | No                       | Yes, within that worker                     |
| Typical use          | Unique user, cart, order | Worker-specific account, expensive resource |
| Isolation            | Stronger                 | Requires careful state management           |
| Cleanup              | After each test          | When worker fixture is torn down            |

Example:

```typescript
// Test-scoped
myUser: async ({}, use) => {
  const user = createUser();
  await use(user);
}

// Worker-scoped
workerUser: [
  async ({}, use) => {
    const user = createUser();
    await use(user);
  },
  { scope: 'worker' }
]
```

**Interview tip:** Prefer test-scoped data for mutable business entities. Use worker-scoped resources only when sharing is safe and the performance benefit justifies the additional state-management complexity.

## **9. Common mistakes in parallel test execution**

| Mistake                                       | Better approach                                             |
| --------------------------------------------- | ----------------------------------------------------------- |
| Same customer account in every test           | Generate unique users or isolated accounts                  |
| Same cart in multiple tests                   | Create independent carts                                    |
| Tests depend on execution order               | Make each test prepare its own prerequisites                |
| Use worker index as global unique ID          | Combine run ID with worker index or UUID                    |
| Assume worker survives retries                | Make setup recoverable and idempotent                       |
| Reuse worker account without resetting state  | Reset it or create test-scoped data                         |
| Add `waitForTimeout()` to fix race conditions | Synchronize on actual application state                     |
| Use serial execution for the whole suite      | Make tests independent; serialize only genuine dependencies |

### **What about retries?**

Playwright may restart a worker after a test failure. Therefore:

- A worker-scoped fixture may be created again.
- The replacement worker can have a different `workerIndex`.
- Its `parallelIndex` identifies the same parallel slot.
- Existing test data may still exist in the backend.

Your setup should be able to handle retries without accidentally reusing stale or conflicting records.

### **Should we use serial execution?**

Playwright supports:

```typescript
test.describe.configure({ mode: 'serial' });
```

This is useful when tests genuinely require an ordered sequence. However, it is generally better to design tests independently rather than rely on serial execution to hide shared-data problems.

## **10. Practical assignment**

**Scenario:** You have four Playwright tests running in parallel:

1. Register a customer.
2. Update customer address.
3. Add a product to cart.
4. Place an order.

All tests currently use the same customer account.

**Your task:** Redesign the test data strategy to avoid conflicts.

### **Recommended solution**

| Test              | Test data strategy           | Cleanup               |
| ----------------- | ---------------------------- | --------------------- |
| Register customer | Unique Faker-generated email | Delete customer       |
| Update address    | Unique customer per test     | Delete customer       |
| Add to cart       | Unique customer and cart     | Delete cart/customer  |
| Place order       | Unique customer and order    | Delete order/customer |

**Implementation principles:**

1. Use `createUser()` to generate unique users.
2. Use API calls to create test prerequisites.
3. Use test-scoped fixtures for mutable data.
4. Use `try...finally` for cleanup.
5. Add a unique run ID to avoid collisions across CI runs.
6. Never let tests depend on another test's data.
7. Verify that the test environment supports parallel writes.

**Why this solution is better:** Each test controls its own data lifecycle. A failure in one test should not affect the remaining tests.

## **11. Interview questions and answers**

**Q1. What is test data isolation?**

Test data isolation means providing each test with independent data so that tests do not interfere with each other. It helps ensure reliable and repeatable test results.

**Q2. What is test independence?**

Test independence means every test can execute individually, in any order, or in parallel without depending on another test's execution or result.

**Q3. Why can parallel tests fail unexpectedly?**

Parallel tests can modify shared data simultaneously. This can cause race conditions, overwritten values, duplicate records and inconsistent application state.

**Q4. How do you manage test data in parallel execution?**

I generate unique test data using Faker and UUIDs, use test-scoped fixtures, create prerequisites through APIs and clean up data after execution. For expensive shared resources, I can use worker-specific fixtures with proper state management.

**Q5. What is the difference between&#x20;**`parallelIndex`**&#x20;and&#x20;**`workerIndex`**?**

`parallelIndex` identifies a worker slot and is reused if that slot gets a replacement worker. `workerIndex` identifies a worker process and changes when the process is restarted.

**Q6. What is the difference between test-scoped and worker-scoped fixtures?**

Test-scoped fixtures are initialized separately for each test. Worker-scoped fixtures are initialized once per worker process and shared by tests running in that worker.

**Q7. Why should we avoid shared accounts in automation?**

Shared accounts can cause tests to overwrite each other's profile, cart, order or authentication state. This creates flaky tests, especially during parallel execution.

**Q8. How do you handle test data cleanup?**

I prefer API-based cleanup in fixture teardown using `try...finally`. I also use environment-level cleanup strategies for orphaned records and make cleanup safe to retry.

**Q9. Does increasing the number of workers always improve execution time?**

No. More workers can increase CPU, memory, database and application load. The correct worker count depends on available infrastructure and environment capacity.

**Q10. What happens to worker-scoped fixtures when a worker crashes?**

Playwright can restart the worker, and its worker-scoped fixtures are initialized again. Therefore, setup should be repeatable and must not assume previously created resources are automatically removed.

## **12. Quick revision notes**

| Topic                 | Remember                                     |
| --------------------- | -------------------------------------------- |
| Data isolation        | Each test has independent mutable data       |
| Test independence     | Tests don't depend on other tests            |
| Race condition        | Concurrent operations interfere              |
| Worker                | Separate process executing tests             |
| `parallelIndex`       | Identifies worker slot                       |
| `workerIndex`         | Identifies worker process                    |
| Test-scoped fixture   | One instance per test                        |
| Worker-scoped fixture | One instance per worker process              |
| Faker + UUID          | Generates unique test data                   |
| API setup             | Creates prerequisites quickly                |
| `try...finally`       | Supports cleanup after failures              |
| Retry                 | Worker may restart; data must be recoverable |

## **13. Knowledge assessment**

Try answering these questions before checking the answers.

**Week 9 Day 6 Quiz**

0/5 answered

**1. Which fixture scope is suitable for creating a unique customer for every test?**

Worker-scoped

Test-scoped

Global

**2. Which property identifies a parallel worker slot?**

workerIndex

parallelIndex

testId

**3. Two tests modify the same shopping cart simultaneously. What is the main risk?**

TypeScript compilation

Race condition

Locator strictness

**4. What should you add to a worker-specific email to avoid collisions between CI runs?**

Only workerIndex

A unique run ID

A fixed password

**5. What is the best general approach to test independence?**

Run all tests serially

Make each test prepare its own prerequisites

Use one shared account

Submit answers

## **14. Completion checklist**

- Understand test data isolation.
- Understand test independence.
- Understand parallel execution and race conditions.
- Understand Playwright workers.
- Know `parallelIndex` vs `workerIndex`.
- Understand test-scoped vs worker-scoped fixtures.
- Generate unique users using Faker and UUID.
- Understand API-based setup and cleanup.
- Handle retries and worker restarts.
- Design independent e-commerce tests.

**Interview takeaway:** A reliable automation framework should not only automate application behavior; it should also manage test data lifecycle, isolation, cleanup and parallel execution.

**Next lesson: Week 9 Day 7 – Assessment: Design Test Data Strategy and Explain Test Data Architecture in an Interview.**
