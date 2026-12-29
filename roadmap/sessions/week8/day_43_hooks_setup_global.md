# **Week 8 – Day 3: Hooks, Setup and Teardown, Global Setup**



Week 8 · Day 3

Playwright Framework Architecture



**Today's goal:** Understand how to manage test execution using hooks, implement setup and teardown, and create an authentication setup that allows tests to reuse a logged-in session.

By the end of today's lesson, you should be able to:

1. Understand Playwright hooks.
2. Differentiate `beforeEach`, `afterEach`, `beforeAll` and `afterAll`.
3. Understand setup and teardown execution order.
4. Understand global setup and project dependencies.
5. Implement reusable authentication setup using `storageState`.
6. Explain authentication setup in an SDET interview.

## **1. What are hooks in Playwright?**

**Definition:** Hooks are special functions that execute at specific stages of test execution. They help us perform common setup and cleanup operations without repeating the same code in every test.

Imagine an e-commerce application with 50 tests.

Before each test, we may need to:

- Open the application.
- Login as a customer.
- Prepare test data.
- Navigate to a particular page.

After each test, we may need to:

- Log out.
- Delete temporary test data.
- Close resources.
- Capture diagnostic information.

Instead of writing this logic inside every test, we use hooks.

### **Playwright provides four main hooks**

| Hook           | Execution                           |
| -------------- | ----------------------------------- |
| `beforeEach()` | Before every test                   |
| `afterEach()`  | After every test                    |
| `beforeAll()`  | Once per worker for that hook scope |
| `afterAll()`   | Once per worker for that hook scope |

### **Basic example**

```typescript
import { test, expect } from '@playwright/test';

test.describe('Login Tests', () => {

  test.beforeEach(async ({ page }) => {
    await page.goto('/login');
  });

  test.afterEach(async ({ page }) => {
    console.log('Test completed');
  });

  test('Valid login', async ({ page }) => {
    await expect(page).toHaveURL(/login/);
  });

  test('Login page title', async ({ page }) => {
    await expect(page).toHaveTitle(/Login/);
  });

});
```

Here:

- `beforeEach()` runs before both tests.
- `afterEach()` runs after both tests.
- We avoid repeating `page.goto('/login')` in every test.

## **2. Understand each hook with practical examples**

### **A. beforeEach()**

Runs before every test in its scope.

**Example:** Navigate to the login page before every login test.

```typescript
test.beforeEach(async ({ page }) => {
  await page.goto('/login');
});
```

Use cases:

- Navigate to an application page.
- Prepare test data.
- Set common browser state.
- Perform common preconditions.

### **B. afterEach()**

Runs after every test in its scope.

**Example:** Capture test information after execution.

```typescript
test.afterEach(async ({ page }, testInfo) => {
  console.log(`Test status: ${testInfo.status}`);
  console.log(`Test title: ${testInfo.title}`);
});
```

Use cases:

- Log test results.
- Clean up test data.
- Perform test-specific cleanup.
- Capture additional diagnostics.

Note: Playwright's built-in screenshot, video and trace options can also collect artifacts automatically; we'll cover reporting and artifacts on Day 5.

### **C. beforeAll()**

Runs once per worker for the applicable hook scope.

**Example:** Prepare worker-level data.

```typescript
test.beforeAll(async () => {
  console.log('Preparing worker-level test data');
});
```

Use cases:

- Prepare worker-specific resources.
- Create a worker-level test account.
- Initialize a resource shared by tests in that worker.

**Important:** `page` and `context` are test-scoped fixtures. Do not try to receive them directly in `beforeAll()`.

If you need a browser context in `beforeAll()`, you can create it manually using the `browser` fixture, but you must manage its cleanup.

### **D. afterAll()**

Runs once per worker for the applicable hook scope, after the tests in that scope have finished.

```typescript
test.afterAll(async () => {
  console.log('Cleaning up worker-level test data');
});
```

Use cases:

- Delete worker-level test data.
- Close manually created resources.
- Clean up worker-specific accounts or records.

## **3. Understand execution order**

Consider this example:

```typescript
import { test } from '@playwright/test';

test.beforeAll(async () => {
  console.log('Before All');
});

test.beforeEach(async () => {
  console.log('Before Each');
});

test('Test 1', async () => {
  console.log('Test 1 execution');
});

test('Test 2', async () => {
  console.log('Test 2 execution');
});

test.afterEach(async () => {
  console.log('After Each');
});

test.afterAll(async () => {
  console.log('After All');
});
```

Expected order in a single worker with no retries or failures:

```plaintext
Before All

Before Each
Test 1 execution
After Each

Before Each
Test 2 execution
After Each

After All
```

### **Visual execution flow**

**beforeAll()**

Once per worker and hook scope

**Test 1**

beforeEach()

Test execution

afterEach()

**Test 2**

beforeEach()

Test execution

afterEach()

**afterAll()**

Once per worker and hook scope

### **Important interview point: Hooks and parallel execution**

Suppose you have 10 tests and configure 4 workers.

`beforeAll()` is not guaranteed to run once for the entire test suite. It runs once in each worker that executes tests in the relevant scope.

Similarly, `afterAll()` runs for each worker's applicable scope.

Also remember:

- Hooks may execute again when Playwright retries a failed test in a new worker.
- Test execution order can differ when parallelism is enabled.
- Never assume tests will always execute in the same sequence.

## **4. What is setup and teardown?**

**Setup:** Preparing the required environment or resources before a test.

**Teardown:** Cleaning up resources after a test.

Example:

```typescript
test.beforeEach(async ({ page }) => {
  // Setup
  await page.goto('/login');
});

test.afterEach(async ({ page }) => {
  // Teardown
  console.log('Test finished');
});
```

### **Real-world e-commerce example**

| Test          | Setup                        | Teardown                       |
| ------------- | ---------------------------- | ------------------------------ |
| Login test    | Open login page              | Clear test data if required    |
| Cart test     | Create test product          | Remove temporary cart data     |
| Checkout test | Prepare customer and address | Clean up test order if allowed |
| Payment test  | Prepare payment sandbox      | Reset test transaction data    |

**SDET perspective:** Good setup and teardown make tests independent, repeatable and reliable.

Avoid using UI logout as universal teardown if the browser context is already isolated and discarded after the test. Cleanup should focus on resources that actually need cleaning.

## **5. What is Global Setup?**

**Definition:** Global setup is a function that runs once before the Playwright test run begins. It is commonly used for suite-level preparation such as creating test data or performing authentication.

It is configured using `globalSetup` in `playwright.config.ts`.

### **Example**

File: `global-setup.ts`

```typescript
import { chromium, FullConfig } from '@playwright/test';

async function globalSetup(config: FullConfig) {
  const browser = await chromium.launch();

  const page = await browser.newPage();

  await page.goto(`${config.projects[0].use.baseURL}/login`);

  console.log('Global setup completed');

  await browser.close();
}

export default globalSetup;
```

Configure it:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  globalSetup: './global-setup.ts',

  use: {
    baseURL: 'https://your-test-application.com'
  }
});
```

### **Important limitations of global setup**

- It runs outside the normal test fixture lifecycle.
- It does not receive the normal test fixtures such as `{ page }`.
- It is not automatically repeated for every test.
- It requires manual resource management.
- It is not automatically rerun for every retry.

Global setup is useful, but Playwright also offers a more integrated alternative: **setup projects and project dependencies**.

## **6. Project dependencies vs Global Setup**

This is an important interview topic.

A setup project is a normal Playwright project that runs before dependent projects.

It allows authentication setup to use regular Playwright tests, fixtures, assertions and reporting.

| Global setup                          | Project dependency                          |
| ------------------------------------- | ------------------------------------------- |
| Configured using `globalSetup`        | Configured using `dependencies`             |
| Runs outside normal test execution    | Runs as a normal Playwright project         |
| No standard test fixtures             | Can use standard test fixtures              |
| Less integrated with test reporting   | Setup tests appear in reports               |
| Useful for suite-level initialization | Preferred for many reusable setup workflows |

**Recommendation:** For authentication setup in a Playwright Test framework, project dependencies are generally the more maintainable choice.

# **7. Practical: Implement authentication setup**

This is today's main exercise.

Imagine we have an e-commerce application.

Every time we run a test, we currently perform login manually:

```plaintext
Test 1 → Login → Search product
Test 2 → Login → Add to cart
Test 3 → Login → Checkout
Test 4 → Login → Order history
```

This repeats login steps unnecessarily.

Instead, we can authenticate once in a setup project, save the authenticated browser state, and reuse it in other tests.

### **Architecture**

**Authentication Setup Project**

auth.setup.ts

Login using test credentials

Save authenticated browser state

**storageState/customer.json**

Cookies + localStorage (for applicable origins)

Reuse in dependent project

**Authenticated Test Cases**

Product · Cart · Checkout · Orders

### **Step 1: Create folder structure**

```plaintext
playwright-project/
│
├── tests/
│   ├── auth.setup.ts
│   ├── product.spec.ts
│   ├── cart.spec.ts
│   └── checkout.spec.ts
│
├── pages/
│   └── LoginPage.ts
│
├── fixtures/
│   └── test-fixtures.ts
│
├── playwright/
│   └── .auth/
│       └── customer.json
│
├── playwright.config.ts
└── package.json
```

Add the authentication directory to `.gitignore`:

```gitignore
playwright/.auth/
```

**Never commit authentication state files.** They may contain session cookies or tokens that can grant access to an account.

### **Step 2: Create authentication setup test**

File: `tests/auth.setup.ts`

```typescript
import { test as setup, expect } from '@playwright/test';
import path from 'path';

const authFile = path.join(
  __dirname,
  '../playwright/.auth/customer.json'
);

setup('authenticate customer', async ({ page }) => {

  await page.goto('/login');

  await page.getByLabel('Email').fill(
    process.env.E2E_USERNAME!
  );

  await page.getByLabel('Password').fill(
    process.env.E2E_PASSWORD!
  );

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await expect(page).toHaveURL(/dashboard/);

  await page.context().storageState({
    path: authFile
  });

});
```

**Understand the important code:**

```typescript
const authFile = path.join(
  __dirname,
  '../playwright/.auth/customer.json'
);
```

Defines where the authenticated state will be stored.

```typescript
await page.context().storageState({
  path: authFile
});
```

Saves browser authentication state.

This normally includes:

- Cookies.
- Local storage for relevant origins.

It does not save `sessionStorage` by default. IndexedDB can be included using the appropriate `storageState` option when required.

The credentials come from environment variables instead of being hardcoded.

Example environment variables:

```bash
E2E_USERNAME=customer@test.com
E2E_PASSWORD=your-test-password
```

Use a secure environment-variable or CI secret-management mechanism. The `!` in TypeScript only tells the compiler that a value is present; it does not validate the environment variable at runtime.

### **Step 3: Configure setup project and dependency**

File: `playwright.config.ts`

```typescript
import { defineConfig, devices } from '@playwright/test';

import path from 'path';

const authFile = path.join(
  __dirname,
  'playwright/.auth/customer.json'
);

export default defineConfig({

  testDir: './tests',

  projects: [

    {
      name: 'setup',

      testMatch: /auth\.setup\.ts/
    },

    {
      name: 'chromium',

      use: {
        ...devices['Desktop Chrome'],

        baseURL: 'https://your-test-application.com',

        storageState: authFile
      },

      dependencies: ['setup'],

      testIgnore: /auth\.setup\.ts/
    }

  ]

});
```

### **Understand project dependencies**

```typescript
dependencies: ['setup']
```

This means the `chromium` project depends on the `setup` project.

Playwright executes the setup project successfully before starting the dependent project.

The authentication setup test saves the browser state. The Chromium project then loads that state when creating its test contexts.

**Important:** Project dependencies run before dependent projects, but authentication state is not automatically refreshed if a session expires during the run.

### **Step 4: Use authenticated state in product tests**

File: `tests/product.spec.ts`

```typescript
import { test, expect } from '@playwright/test';

test('Customer can view products', async ({ page }) => {

  await page.goto('/dashboard');

  await expect(page).toHaveURL(/dashboard/);

  await page.goto('/products');

  await expect(
    page.getByRole('heading', { name: 'Products' })
  ).toBeVisible();

});
```

Notice that we do not write login steps in this test.

The authenticated state is loaded by the Chromium project.

### **Step 5: Run the tests**

```bash
npx playwright test
```

To run only the Chromium project:

```bash
npx playwright test --project=chromium
```

The setup project runs as a dependency when the dependent project is selected.

## **8. Important: Authentication and parallel execution**

Imagine we run 20 tests using the same customer account.

If all tests modify the same account simultaneously:

- One test adds a product to the cart.
- Another test removes it.
- A third test modifies the profile.
- Another test changes the address.

The tests may interfere with one another.

This is called a **test data concurrency problem**.

### **Recommended strategy**

| Scenario                     | Recommended approach                                  |
| ---------------------------- | ----------------------------------------------------- |
| Read-only product tests      | Shared authenticated state may be fine                |
| Independent user tests       | Separate users or accounts                            |
| Cart and checkout tests      | Isolated test accounts or independently prepared data |
| Tests modifying same account | Avoid concurrent execution or isolate data            |
| Admin and customer tests     | Separate authentication states                        |

For example:

```plaintext
playwright/.auth/
    customer.json
    admin.json
    seller.json
```

You can configure separate projects or setup workflows for each role.

**Interview point:** Reusing authentication state reduces execution time, but we must still manage account isolation and session expiry.

## **9. Hooks vs Fixtures vs Global Setup**

This is a very common SDET interview comparison.

| Feature              | Hooks                                | Fixtures                         | Global setup                                   |
| -------------------- | ------------------------------------ | -------------------------------- | ---------------------------------------------- |
| Main purpose         | Run actions at test lifecycle stages | Provide reusable dependencies    | Run suite-level preparation                    |
| Examples             | `beforeEach`, `afterEach`            | `page`, `loginPage`              | Authentication initialization                  |
| Setup and teardown   | Yes                                  | Yes                              | Usually setup; cleanup can use global teardown |
| Reusability          | Within applicable test scope         | Across tests using fixture       | Across the test run                            |
| Dependency injection | No direct fixture-provisioning role  | Yes                              | No standard test fixture injection             |
| Best use             | Common preconditions and cleanup     | Page objects, resources, helpers | One-time suite initialization                  |

### **Which one should you choose?**

- Need to navigate to the login page before every test? Use `beforeEach()`.
- Need to inject `LoginPage` into tests? Use a custom fixture.
- Need to authenticate before a group of tests? Use a setup project with project dependencies.
- Need one-time initialization outside the test runner's regular fixture lifecycle? Consider global setup.

## **10. Common mistakes to avoid**

| Mistake                                                     | Correct approach                                |
| ----------------------------------------------------------- | ----------------------------------------------- |
| Using `beforeAll()` to create a shared `page` for all tests | Use test-scoped `page` fixtures                 |
| Assuming `beforeAll()` runs only once globally              | Remember it runs once per worker per hook scope |
| Logging in through UI in every test unnecessarily           | Reuse `storageState` where appropriate          |
| Committing authentication JSON files                        | Add them to `.gitignore`                        |
| Sharing one account across parallel state-changing tests    | Use separate accounts or isolated data          |
| Assuming `storageState` includes sessionStorage             | Handle sessionStorage separately if required    |
| Using global setup for every small precondition             | Use fixtures and hooks where appropriate        |

## **11. Interview questions and answers**

### **Q1. What are hooks in Playwright?**

Hooks are lifecycle functions that execute before or after tests. The main hooks are `beforeEach`, `afterEach`, `beforeAll` and `afterAll`.

### **Q2. What is the difference between beforeEach and beforeAll?**

`beforeEach` executes before every test, whereas `beforeAll` executes once per worker for the applicable hook scope.

### **Q3. What is the difference between beforeAll and global setup?**

`beforeAll` belongs to a test or describe scope and executes per worker. Global setup runs once before the overall test run and operates outside the normal test fixture lifecycle.

### **Q4. How do you avoid logging in for every Playwright test?**

I use an authentication setup project. It logs in using test credentials, saves browser state using `storageState()`, and dependent projects reuse the saved state.

### **Q5. What is storageState in Playwright?**

`storageState` saves and restores browser authentication-related state, including cookies and local storage for relevant origins. It helps reuse authenticated sessions across tests.

### **Q6. Does storageState save sessionStorage?**

No. Session storage is not included by default. If the application relies on it, we need a separate initialization strategy, such as `page.addInitScript()`.

### **Q7. What is a project dependency?**

A project dependency allows one Playwright project to execute before another project. It is useful for authentication setup, data preparation and other reusable setup workflows.

### **Q8. Why should we avoid sharing the same account across parallel tests?**

Because concurrent tests may modify the same server-side data and interfere with each other. Separate accounts or isolated test data help maintain test independence.

## **12. Today's coding assignment – Solved**

**Assignment:** Implement authentication setup and reuse the session in product tests.

| Requirement                  | Solution                  |
| ---------------------------- | ------------------------- |
| Create `auth.setup.ts`       | Section 7, Step 2         |
| Login using test credentials | Environment variables     |
| Save authenticated state     | `context.storageState()`  |
| Configure setup project      | Project named `setup`     |
| Add project dependency       | `dependencies: ['setup']` |
| Reuse authenticated state    | `storageState: authFile`  |
| Create product test          | `product.spec.ts`         |
| Avoid repeated login         | Reuse saved browser state |

### **Additional challenge**

Extend the setup to support two user roles:

- Customer
- Admin

Create separate authentication files:

```plaintext
playwright/.auth/
    customer.json
    admin.json
```

Then configure separate projects so customer tests use customer authentication and admin tests use admin authentication.

**Expected design:**

```plaintext
Customer Setup ──> customer.json ──> Customer Tests

Admin Setup ─────> admin.json ─────> Admin Tests
```

This is a common requirement in real-world product-company automation frameworks.

## **13. Quick revision notes**

| Topic                | Remember                                   |
| -------------------- | ------------------------------------------ |
| `beforeEach`         | Before every test                          |
| `afterEach`          | After every test                           |
| `beforeAll`          | Once per worker per scope                  |
| `afterAll`           | Once per worker per scope                  |
| Setup                | Prepare required resources                 |
| Teardown             | Clean up resources                         |
| Global setup         | Suite-level initialization                 |
| Project dependency   | Run setup project before dependent project |
| `storageState()`     | Save or restore browser state              |
| Authentication setup | Login once and reuse saved state           |
| Parallel execution   | Avoid shared mutable test data             |

## **14. Mini assessment**

**Week 8 Day 3 quiz**

0/5 answered

**1. Which hook runs before every test?**

beforeAll

beforeEach

afterEach



**2. How often does beforeAll run in a parallel test suite?**

Exactly once globally

Once per worker for its hook scope

Before every test



**3. Which Playwright method saves authentication state?**

page.saveAuth()

context.storageState()

browser.saveState()



**4. What is the recommended Playwright mechanism for reusable authentication setup?**

Project dependency

afterEach

page.pause()



**5. Does storageState save sessionStorage by default?**

Yes

No

Only in Firefox



Submit answers

## **15. Day 3 completion checklist**

- Understand all four Playwright hooks.
- Understand hook execution order.
- Understand test-scoped vs worker-scoped execution.
- Understand setup and teardown.
- Understand global setup.
- Understand project dependencies.
- Create `auth.setup.ts`.
- Save browser state using `storageState()`.
- Reuse authentication in product tests.
- Understand parallel authentication and test data isolation.
- Complete the mini assessment.

**Interview preparation target:** Be able to explain how you designed authentication setup in a Playwright framework, why you chose project dependencies, how you reused `storageState`, and how you handled parallel execution safely.

**Next lesson: Week 8 Day 4 – Reusable Assertions, Utilities and Test Annotations.** We'll build reusable assertion utilities and learn how to organize common validation logic in a scalable framework.
