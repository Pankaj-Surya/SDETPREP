# **Week 6 Day 5 – Hooks, test.describe, test.step and Test Annotations**

**Today's topics:** Playwright hooks, test organization, test steps and annotations\
**Practical:** Write structured e-commerce test cases.

**Learning objective:** Learn how to organize Playwright tests professionally, reuse setup and cleanup logic, group related test cases, and manage tests using annotations.

## **1. Today's learning plan**

| Time        | Topic                                    |
| ----------- | ---------------------------------------- |
| 11:00–11:10 | Hooks and test.describe                  |
| 11:10–11:25 | Practical: structured e-commerce tests   |
| 11:25–11:40 | test.step and annotations                |
| 11:40–12:00 | Coding, revision and interview questions |

# **Part 1 – Playwright Test Hooks**

## **2. What are hooks in Playwright?**

Hooks are special functions that execute at specific points during test execution.

They help us perform common operations such as:

- Opening an application before a test.
- Creating test data.
- Logging in before test execution.
- Cleaning up test data after a test.
- Closing or resetting resources.

For example, suppose we have five e-commerce test cases:

1. Verify login.
2. Search for a product.
3. Add product to cart.
4. Update cart quantity.
5. Place an order.

All five tests may need to open the application.

Instead of writing `page.goto()` in every test, we can use a hook.

### **Playwright provides four main hooks**

| Hook           | When it executes                   |
| -------------- | ---------------------------------- |
| `beforeEach()` | Before every test                  |
| `afterEach()`  | After every test                   |
| `beforeAll()`  | Once before all tests in its scope |
| `afterAll()`   | Once after all tests in its scope  |

Let's understand each one.

## **3. beforeEach()**

`beforeEach()` executes before every test in its scope.

Example:

```typescript
import { test, expect } from '@playwright/test';

test.beforeEach(async ({ page }) => {
  await page.goto('https://example.com');
});

test('Verify home page', async ({ page }) => {

  await expect(page).toHaveTitle(/Example/);

});

test('Verify search box', async ({ page }) => {

  await expect(
    page.getByPlaceholder('Search products')
  ).toBeVisible();

});
```

**Execution:**

```plaintext
beforeEach()
    |
    v
Verify home page
    |
    v
beforeEach()
    |
    v
Verify search box
```

Notice that `beforeEach()` runs separately before both tests.

**Real-world example:**

In an e-commerce application, every product test may need to start from the product listing page.

We can put navigation in `beforeEach()`.

## **4. afterEach()**

`afterEach()` executes after every test.

Example:

```typescript
import { test } from '@playwright/test';

test.afterEach(async ({ page }) => {

  console.log('Test execution completed');

});

test('Verify product search', async ({ page }) => {

  await page.goto('https://example.com');

  console.log('Searching product');

});

test('Verify cart', async ({ page }) => {

  await page.goto('https://example.com/cart');

  console.log('Checking cart');

});
```

Execution:

```plaintext
Verify product search
       |
       v
afterEach()
       |
       v
Verify cart
       |
       v
afterEach()
```

Common use cases:

- Logging test results.
- Capturing additional diagnostics.
- Cleaning up test data.
- Performing post-test actions.

Note: Playwright already manages its built-in browser fixtures. You generally don't need to manually close the `page` or browser provided by the test runner.

## **5. beforeAll()**

`beforeAll()` executes once before all tests in its scope.

Example:

```typescript
import { test } from '@playwright/test';

test.beforeAll(async () => {

  console.log('Starting test suite');

});

test('Test 1', async ({ page }) => {

  console.log('Executing test 1');

});

test('Test 2', async ({ page }) => {

  console.log('Executing test 2');

});
```

Execution:

```plaintext
beforeAll()
    |
    v
Test 1
    |
    v
Test 2
```

Common use cases:

- Starting a shared test service.
- Preparing external test infrastructure.
- Creating suite-level resources.
- Performing one-time setup.

**Important:** `beforeAll()` is not a replacement for `beforeEach()`.

It runs once per worker for its scope, not necessarily once for the entire project across all workers or shards.

Also, the `page` and `context` fixtures are test-scoped. You cannot directly use the normal test-scoped `page` fixture inside `beforeAll()`.

If you need a browser for one-time setup, you can use the `browser` fixture and create a separate context and page manually.

## **6. afterAll()**

`afterAll()` executes once after all tests in its scope have completed.

Example:

```typescript
import { test } from '@playwright/test';

test.afterAll(async () => {

  console.log('Test suite completed');

});

test('Test 1', async ({ page }) => {

  console.log('Executing test 1');

});

test('Test 2', async ({ page }) => {

  console.log('Executing test 2');

});
```

Common use cases:

- Cleaning up suite-level resources.
- Stopping a test service.
- Removing shared test data.
- Closing manually created resources.

### **6.1 Difference between all four hooks**

| Hook           | Execution frequency       | Typical purpose       |
| -------------- | ------------------------- | --------------------- |
| `beforeAll()`  | Once per worker and scope | One-time setup        |
| `beforeEach()` | Before each test          | Test-specific setup   |
| `afterEach()`  | After each test           | Test-specific cleanup |
| `afterAll()`   | Once per worker and scope | One-time cleanup      |

### **Interview answer**

Hooks are used to execute setup and teardown operations at different stages of test execution. I use `beforeEach()` for common test setup, `afterEach()` for cleanup, `beforeAll()` for one-time suite setup, and `afterAll()` for suite-level cleanup.

# **Part 2 – test.describe()**

## **7. What is test.describe()?**

`test.describe()` is used to group related test cases together.

Imagine our e-commerce application has these test scenarios:

- Login tests.
- Product search tests.
- Cart tests.
- Checkout tests.

We can organize them using `test.describe()`.

Example:

```typescript
import { test, expect } from '@playwright/test';

test.describe('Login Tests', () => {

  test('Valid login', async ({ page }) => {

    await page.goto('https://example.com/login');

    await expect(
      page.getByRole('heading', { name: 'Login' })
    ).toBeVisible();

  });

  test('Invalid login', async ({ page }) => {

    await page.goto('https://example.com/login');

    await expect(
      page.getByRole('button', { name: 'Login' })
    ).toBeVisible();

  });

});
```

Here, both test cases belong to the Login Tests group.

### **7.1 Organizing multiple test suites**

```typescript
import { test } from '@playwright/test';

test.describe('E-commerce Application', () => {

  test.describe('Login Tests', () => {

    test('Valid login', async ({ page }) => {
      // Login test
    });

    test('Invalid login', async ({ page }) => {
      // Invalid login test
    });

  });

  test.describe('Product Tests', () => {

    test('Search product', async ({ page }) => {
      // Search test
    });

    test('Verify product price', async ({ page }) => {
      // Price test
    });

  });

  test.describe('Cart Tests', () => {

    test('Add product to cart', async ({ page }) => {
      // Cart test
    });

  });

});
```

Visual structure:

```plaintext
E-commerce Application
       |
       |--- Login Tests
       |       |--- Valid login
       |       |--- Invalid login
       |
       |--- Product Tests
       |       |--- Search product
       |       |--- Verify price
       |
       |--- Cart Tests
               |--- Add product to cart
```

Benefits:

- Better test organization.
- Easier debugging.
- Shared hooks within a group.
- Easier filtering and reporting.
- Improved maintainability.

## **8. Hooks inside test.describe()**

You can define hooks inside a describe block.

These hooks apply to tests in that block and its nested blocks.

Example:

```typescript
import { test, expect } from '@playwright/test';

test.describe('Product Tests', () => {

  test.beforeEach(async ({ page }) => {
    await page.goto('https://example.com/products');
  });

  test('Verify product listing', async ({ page }) => {

    await expect(
      page.locator('.product-card')
    ).toHaveCount(3);

  });

  test('Verify product heading', async ({ page }) => {

    await expect(
      page.getByRole('heading', { name: 'Products' })
    ).toBeVisible();

  });

});
```

Both tests execute the `beforeEach()` hook before running.

# **Part 3 – test.step()**

## **9. What is test.step()?**

`test.step()` is used to divide a test case into meaningful steps.

Suppose we are automating an e-commerce checkout process.

The test contains:

1. Login.
2. Search product.
3. Add product to cart.
4. Open cart.
5. Place order.
6. Verify confirmation.

Without `test.step()`, all operations appear as part of one large test body.

With `test.step()`, we can organize the test into readable sections.

### **Example without test.step()**

```typescript
test('Complete checkout', async ({ page }) => {

  await page.goto('https://example.com');

  await page.getByLabel('Email').fill('user@test.com');

  await page.getByLabel('Password').fill('Password123');

  await page.getByRole('button', { name: 'Login' }).click();

  await page.getByPlaceholder('Search products').fill('iPhone');

  await page.getByRole('button', { name: 'Search' }).click();

});
```

### **Example with test.step()**

```typescript
import { test, expect } from '@playwright/test';

test('Complete checkout', async ({ page }) => {

  await test.step('Open application', async () => {

    await page.goto('https://example.com');

  });

  await test.step('Login to application', async () => {

    await page.getByLabel('Email').fill('user@test.com');

    await page.getByLabel('Password').fill('Password123');

    await page.getByRole('button', { name: 'Login' }).click();

  });

  await test.step('Search for product', async () => {

    await page.getByPlaceholder('Search products').fill('iPhone');

    await page.getByRole('button', { name: 'Search' }).click();

  });

});
```

### **Why use test.step()?**

- Makes tests readable.
- Groups related operations.
- Improves test reports.
- Helps identify which step failed.
- Makes complex workflows easier to understand.

### **Expected test report structure**

```plaintext
Complete checkout
    |
    |--- Open application          PASSED
    |
    |--- Login to application      PASSED
    |
    |--- Search for product        PASSED
    |
    |--- Add to cart               FAILED
```

This makes debugging easier because the report shows the failed step.

**Important:** `test.step()` does not create separate test cases. It creates named steps within one test case.

# **Part 4 – Test annotations**

## **10. What are test annotations?**

Annotations provide additional information or control how a test is executed.

For example:

- Skip a test temporarily.
- Mark a test as expected to fail.
- Run a test only on certain browsers.
- Mark a test as slow.
- Add metadata or tags.

Let's understand the important annotations.

## **11. test.skip()**

Used to skip a test.

Example:

```typescript
import { test } from '@playwright/test';

test('Payment feature test', async ({ page }) => {

  test.skip();

  await page.goto('https://example.com/payment');

});
```

This test is skipped.

You can also provide a reason:

```typescript
test('Payment feature test', async ({ page }) => {

  test.skip(true, 'Payment feature is temporarily unavailable');

  await page.goto('https://example.com/payment');

});
```

Conditional skip:

```typescript
test('Mobile-only test', async ({ page, browserName }) => {

  test.skip(
    browserName !== 'chromium',
    'This test runs only on Chromium'
  );

});
```

## **12. test.only()**

Used to run only a particular test or describe block during local debugging.

```typescript
test.only('Verify login', async ({ page }) => {

  await page.goto('https://example.com/login');

});
```

Other tests in the same run are not executed.



Use carefully

&#x20;Never commit `test.only()` accidentally. It can prevent other tests from running. You can configure the test runner to forbid focused tests in CI.



## **13. test.fixme()**

Used to mark a test as needing a fix.

Example:

```typescript
test('Verify refund feature', async ({ page }) => {

  test.fixme(true, 'Refund feature is not implemented yet');

  await page.goto('https://example.com/refund');

});
```

This test is marked as fixme and does not run normally.

**Difference between skip and fixme:**

- `skip()` means do not execute this test.
- `fixme()` means this test needs fixing and should not currently run.

Both result in a test being reported as not executed.

## **14. test.slow()**

Used to mark a test as slow.

It increases the test timeout to three times the default timeout.

Example:

```typescript
test('Generate large monthly report', async ({ page }) => {

  test.slow();

  await page.goto('https://example.com/reports');

  // Perform report generation

});
```

Use it when a legitimate operation takes longer than normal.

Do not use it to hide performance problems or unreliable test behavior.

## **15. test.fail()**

Used when a test is expected to fail.

Example:

```typescript
test('Known cart calculation bug', async ({ page }) => {

  test.fail(true, 'Known issue: discount calculation is incorrect');

  await page.goto('https://example.com/cart');

  await expect(
    page.getByTestId('cart-total')
  ).toHaveText('₹900');

});
```

If the test fails as expected, Playwright reports the expected failure.

If the test unexpectedly passes, Playwright reports an unexpected pass.

This is useful when tracking known bugs.

### **Annotation revision table**

| Annotation     | Purpose                         |
| -------------- | ------------------------------- |
| `test.skip()`  | Skip a test                     |
| `test.only()`  | Run only selected tests         |
| `test.fixme()` | Mark test as needing a fix      |
| `test.slow()`  | Increase test timeout threefold |
| `test.fail()`  | Mark test as expected to fail   |

# **Part 5 – Tags and test metadata**

## **16. What are test tags?**

Tags help categorize and filter tests.

For example:

- Smoke tests
- Regression tests
- Sanity tests
- Payment tests
- Critical tests

Example:

```typescript
import { test, expect } from '@playwright/test';

test('Verify login @smoke', async ({ page }) => {

  await page.goto('https://example.com/login');

  await expect(
    page.getByRole('button', { name: 'Login' })
  ).toBeVisible();

});

test('Verify payment @regression', async ({ page }) => {

  await page.goto('https://example.com/payment');

});
```

Run only smoke tests:

```bash
npx playwright test --grep "@smoke"
```

Run regression tests:

```bash
npx playwright test --grep "@regression"
```

You can also use the `tag` option:

```typescript
test('Verify login', {
  tag: '@smoke'
}, async ({ page }) => {

  await page.goto('https://example.com/login');

});
```

This provides a structured way to define tags.

# **Part 6 – Practical implementation**

## **17. Real-world scenario: Structured e-commerce test suite**

Let's build a structured test suite for our e-commerce application.

Requirements:

1. Group tests using `test.describe()`.
2. Navigate to the application using `beforeEach()`.
3. Log execution using `afterEach()`.
4. Divide checkout into steps using `test.step()`.
5. Add smoke and regression tags.
6. Mark an unavailable feature using `test.skip()`.

Create:

`tests/ecommerce.spec.ts`

### **Complete example**

```typescript
import { test, expect } from '@playwright/test';

test.describe('E-commerce Application Tests', () => {

  // Runs before every test in this group
  test.beforeEach(async ({ page }) => {

    await page.goto('https://example.com');

  });

  // Runs after every test in this group
  test.afterEach(async ({ page }, testInfo) => {

    console.log(`Test completed: ${testInfo.title}`);

  });

  test('Verify homepage @smoke', async ({ page }) => {

    await expect(
      page.getByRole('heading', { name: 'Welcome' })
    ).toBeVisible();

  });

  test('Search product @smoke', async ({ page }) => {

    await test.step('Search for iPhone', async () => {

      await page.getByPlaceholder('Search products')
        .fill('iPhone');

      await page.getByRole('button', {
        name: 'Search'
      }).click();

    });

    await test.step('Verify search result', async () => {

      await expect(
        page.getByText('iPhone 17')
      ).toBeVisible();

    });

  });

  test('Add product to cart @regression', async ({ page }) => {

    await test.step('Open product', async () => {

      await page.getByText('iPhone 17').click();

    });

    await test.step('Add product to cart', async () => {

      await page.getByRole('button', {
        name: 'Add to Cart'
      }).click();

    });

    await test.step('Verify cart confirmation', async () => {

      await expect(
        page.getByText('Added to cart')
      ).toBeVisible();

    });

  });

  test('Verify refund feature', async ({ page }) => {

    test.skip(true, 'Refund feature is not available yet');

    await page.goto('https://example.com/refund');

  });

});
```

The URLs, headings and messages are illustrative. Replace them with the actual application's content.

### **Understand the structure**

```plaintext
E-commerce Application Tests
            |
            |--- beforeEach()
            |       Open application
            |
            |--- Homepage test
            |       @smoke
            |
            |--- Search product test
            |       @smoke
            |       |--- Search
            |       |--- Verify result
            |
            |--- Add to cart test
            |       @regression
            |       |--- Open product
            |       |--- Add to cart
            |       |--- Verify confirmation
            |
            |--- Refund test
            |       SKIPPED
            |
            |--- afterEach()
                    Runs after each test
```

# **Part 7 – Important advanced concepts for interviews**

## **18. Hook execution order**

Suppose we have hooks at both file level and describe level.

```typescript
import { test } from '@playwright/test';

test.beforeEach(async () => {
  console.log('File beforeEach');
});

test.describe('Login Tests', () => {

  test.beforeEach(async () => {
    console.log('Describe beforeEach');
  });

  test('Login test', async () => {
    console.log('Test execution');
  });

  test.afterEach(async () => {
    console.log('Describe afterEach');
  });

});

test.afterEach(async () => {
  console.log('File afterEach');
});
```

Expected execution order:

```plaintext
File beforeEach
       |
       v
Describe beforeEach
       |
       v
Login test
       |
       v
Describe afterEach
       |
       v
File afterEach
```

For nested describe blocks, setup hooks run from outer to inner, and teardown hooks run from inner to outer.

## **19. beforeAll vs beforeEach – practical SDET scenario**

Imagine 100 product test cases.

You might think that logging in once in `beforeAll()` is always better than logging in before every test.

However, there is an important consideration.

If all tests share the same browser session:

- One test may change cart data.
- Another test may remove items.
- One test may log out.
- Other tests may become dependent on previous tests.

This creates test dependencies.

**Recommended approach:**

Use isolated test sessions where possible. For authentication, consider reusing a prepared authentication state through Playwright's `storageState` feature, while keeping each test's browser context isolated.

Remember:

- `beforeAll()` is useful for suite-level setup.
- `beforeEach()` is useful for per-test setup.
- Test isolation is more important than avoiding every repeated setup operation.

## **20. What is the difference between test.describe() and test.step()?**

| test.describe()             | test.step()                     |
| --------------------------- | ------------------------------- |
| Groups multiple tests       | Groups operations inside a test |
| Organizes test suite        | Organizes test execution        |
| Contains test cases         | Contains actions and assertions |
| Helps manage test structure | Helps improve test reports      |

Example:

```plaintext
test.describe('Checkout Tests')
        |
        |--- Test 1: Successful checkout
        |       |--- test.step('Login')
        |       |--- test.step('Add product')
        |       |--- test.step('Place order')
        |
        |--- Test 2: Failed payment
                |--- test.step('Enter payment details')
                |--- test.step('Verify failure')
```

# **Part 8 – Assignments with solutions**

## **Assignment 1: Use beforeEach and afterEach**

Requirement:

- Open login page before every test.
- Print a message after every test.
- Create two tests: verify heading and verify login button.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test.describe('Login Tests', () => {

  test.beforeEach(async ({ page }) => {

    await page.goto('https://example.com/login');

  });

  test.afterEach(async () => {

    console.log('Login test completed');

  });

  test('Verify login heading', async ({ page }) => {

    await expect(
      page.getByRole('heading', { name: 'Login' })
    ).toBeVisible();

  });

  test('Verify login button', async ({ page }) => {

    await expect(
      page.getByRole('button', { name: 'Login' })
    ).toBeVisible();

  });

});
```

## **Assignment 2: Use test.step()**

Requirement:

- Open product page.
- Search for Laptop.
- Verify the product result.
- Add it to cart.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Search and add laptop to cart', async ({ page }) => {

  await test.step('Open application', async () => {

    await page.goto('https://example.com');

  });

  await test.step('Search laptop', async () => {

    await page.getByPlaceholder('Search products')
      .fill('Laptop');

    await page.getByRole('button', {
      name: 'Search'
    }).click();

  });

  await test.step('Verify product', async () => {

    await expect(
      page.getByText('Laptop')
    ).toBeVisible();

  });

  await test.step('Add laptop to cart', async () => {

    await page.getByRole('button', {
      name: 'Add to Cart'
    }).click();

  });

});
```

## **Assignment 3: Skip an unavailable test**

Requirement:

- Create a payment test.
- Skip it because the payment gateway is unavailable.
- Provide a reason.

**Solution:**

```typescript
import { test } from '@playwright/test';

test('Verify payment', async ({ page }) => {

  test.skip(
    true,
    'Payment gateway is currently unavailable'
  );

  await page.goto('https://example.com/payment');

});
```

## **Assignment 4: Run only smoke tests**

Requirement:

- Create two tests.
- Tag one as smoke.
- Tag another as regression.
- Run only smoke tests.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify homepage @smoke', async ({ page }) => {

  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);

});

test('Verify checkout @regression', async ({ page }) => {

  await page.goto('https://example.com/checkout');

});
```

Run:

```bash
npx playwright test --grep "@smoke"
```

Only the smoke test should execute.

## **Assignment 5: Understand beforeAll and afterAll**

Requirement:

- Print a message before all tests.
- Print a message after all tests.
- Create two test cases.

**Solution:**

```typescript
import { test } from '@playwright/test';

test.describe('Product Test Suite', () => {

  test.beforeAll(async () => {

    console.log('Starting product test suite');

  });

  test.afterAll(async () => {

    console.log('Completed product test suite');

  });

  test('Verify product listing', async ({ page }) => {

    await page.goto('https://example.com/products');

  });

  test('Verify product details', async ({ page }) => {

    await page.goto('https://example.com/products/iphone');

  });

});
```

# **Part 9 – Quick revision notes**

## **21. Important methods cheat sheet**

| Method              | Purpose                      |
| ------------------- | ---------------------------- |
| `test.beforeEach()` | Before every test            |
| `test.afterEach()`  | After every test             |
| `test.beforeAll()`  | Before all tests in scope    |
| `test.afterAll()`   | After all tests in scope     |
| `test.describe()`   | Group tests                  |
| `test.step()`       | Organize steps inside a test |
| `test.skip()`       | Skip test                    |
| `test.only()`       | Run selected test(s) only    |
| `test.fixme()`      | Mark test as needing a fix   |
| `test.slow()`       | Triple the test timeout      |
| `test.fail()`       | Expect test to fail          |

## **22. Five important interview takeaways**

1. Hooks help manage setup and teardown.
2. `beforeEach()` is useful for test-specific initialization.
3. `test.describe()` organizes related test cases.
4. `test.step()` improves test readability and reporting.
5. Annotations help control and categorize test execution.

# **Part 10 – Knowledge assessment**

**Week 6 Day 5 Quiz**

0/5 answered

**1. Which hook executes before every test?**

beforeAll()

beforeEach()

afterEach()

**2. Which method groups related test cases?**

test.step()

test.describe()

test.skip()

**3. What is the purpose of test.step()?**

Create another browser

Organize operations inside a test

Skip a test

**4. Which annotation marks a test as expected to fail?**

test.skip()

test.slow()

test.fail()

**5. Which command runs tests tagged @smoke?**

npx playwright test --grep '@smoke'

npx playwright test --skip '@smoke'

npx playwright test --only '@smoke'

Submit answers

## **Day 5 completion checklist**

- Understand all four Playwright hooks.
- Understand `beforeEach()` vs `beforeAll()`.
- Understand `afterEach()` vs `afterAll()`.
- Understand `test.describe()`.
- Understand `test.step()`.
- Understand `test.skip()`.
- Understand `test.only()`.
- Understand `test.fixme()`.
- Understand `test.slow()` and `test.fail()`.
- Understand test tags and `--grep`.
- Build a structured e-commerce test suite.
- Explain hooks and annotations in an interview.

## **Next lesson – Week 6 Day 6**

**Browser selection, headed/headless execution and debugging**

We will cover:

1. Chromium, Firefox and WebKit.
2. Browser selection in Playwright.
3. Headed vs headless execution.
4. Debugging using Playwright Inspector.
5. Trace Viewer and screenshots.
6. Running tests in Chromium and Firefox.
7. Practical cross-browser testing.

This will complete the Week 6 learning topics before the Day 7 assessment.
