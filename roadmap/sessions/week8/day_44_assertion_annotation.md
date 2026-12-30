# **Week 8 – Day 4: Reusable Assertions, Utilities and Test Annotations**



Week 8 · Day 4

Playwright Framework Architecture



**Today's goal:** Learn how to create reusable assertion methods and utility functions, and understand how test annotations help organize and manage test execution.

By the end of today's lesson, you should be able to:

1. Understand reusable assertions and why we need them.
2. Differentiate Playwright assertions from JavaScript assertions.
3. Create custom assertion utility classes.
4. Create reusable utility functions.
5. Understand test annotations such as `skip`, `only`, `fixme`, `slow` and `fail`.
6. Build a reusable assertion utility for an e-commerce automation framework.

## **1. What are assertions in Playwright?**

**Definition:** An assertion verifies whether the actual application behavior matches the expected result.

For example, after a customer logs in, we expect the application to redirect to the dashboard.

```typescript
await expect(page).toHaveURL(/dashboard/);
```

Here:

- Actual result: Current browser URL.
- Expected result: URL contains `dashboard`.
- Assertion: Verifies whether the expected behavior occurred.

### **Common Playwright assertions**

| Assertion         | Purpose                                     |
| ----------------- | ------------------------------------------- |
| `toBeVisible()`   | Element is visible                          |
| `toBeHidden()`    | Element is hidden                           |
| `toHaveText()`    | Element contains expected text              |
| `toContainText()` | Element contains partial text               |
| `toHaveValue()`   | Input has expected value                    |
| `toBeEnabled()`   | Element is enabled                          |
| `toBeDisabled()`  | Element is disabled                         |
| `toHaveURL()`     | Page has expected URL                       |
| `toHaveTitle()`   | Page has expected title                     |
| `toHaveCount()`   | Locator matches expected number of elements |

Example:

```typescript
import { test, expect } from '@playwright/test';

test('Verify product page', async ({ page }) => {

  await page.goto('/products');

  await expect(
    page.getByRole('heading', { name: 'Products' })
  ).toBeVisible();

  await expect(page).toHaveURL(/products/);

});
```

### **Important: Web-first assertions**

Playwright assertions such as `toBeVisible()` and `toHaveText()` automatically retry until the condition passes or the assertion timeout expires.

For example:

```typescript
await expect(
  page.getByText('Order placed successfully')
).toBeVisible();
```

Playwright waits for the expected condition instead of immediately failing if the element is not visible at the first instant.

This makes tests more reliable when the UI updates asynchronously.

## **2. What are reusable assertions?**

Imagine an e-commerce application where 30 test cases need to verify successful login.

Every test might contain:

```typescript
await expect(page).toHaveURL(/dashboard/);

await expect(
  page.getByText('Welcome')
).toBeVisible();
```

We repeat the same validation logic in multiple places.

If the application's success message changes, we may need to update many tests.

**Reusable assertion:** A reusable assertion is a centralized method that contains common validation logic and can be called from multiple test cases.

### **Without reusable assertions**

```typescript
test('Login test', async ({ page }) => {

  await expect(page).toHaveURL(/dashboard/);

  await expect(
    page.getByText('Welcome')
  ).toBeVisible();

});

test('Another login test', async ({ page }) => {

  await expect(page).toHaveURL(/dashboard/);

  await expect(
    page.getByText('Welcome')
  ).toBeVisible();

});
```

### **With reusable assertions**

```typescript
await loginAssertions.verifySuccessfulLogin(page);
```

Now the validation logic is centralized.

### **Benefits**

1. Avoid duplicate assertion code.
2. Improve readability.
3. Make maintenance easier.
4. Standardize validations.
5. Keep test cases focused on business scenarios.

## **3. Practical: Create an assertion utility**

Let's create a reusable assertion class for our e-commerce application.

### **Step 1: Project structure**

```plaintext
playwright-project/
│
├── tests/
│   ├── login.spec.ts
│   └── product.spec.ts
│
├── pages/
│   └── LoginPage.ts
│
├── fixtures/
│   └── test-fixtures.ts
│
├── assertions/
│   ├── LoginAssertions.ts
│   └── ProductAssertions.ts
│
├── utils/
│
└── playwright.config.ts
```

### **Step 2: Create LoginAssertions.ts**

File: `assertions/LoginAssertions.ts`

```typescript
import { expect, Page } from '@playwright/test';

export class LoginAssertions {

  async verifySuccessfulLogin(page: Page) {

    await expect(page).toHaveURL(/dashboard/);

    await expect(
      page.getByText('Welcome')
    ).toBeVisible();

  }

  async verifyInvalidLogin(page: Page) {

    await expect(
      page.getByRole('alert')
    ).toBeVisible();

  }

  async verifyLoginButtonEnabled(page: Page) {

    await expect(
      page.getByRole('button', {
        name: 'Login'
      })
    ).toBeEnabled();

  }

}
```

### **Understand the implementation**

**1. Import expect and Page**

```typescript
import { expect, Page } from '@playwright/test';
```

- `expect`: Used for assertions.
- `Page`: TypeScript type representing the browser page.

**2. Create assertion class**

```typescript
export class LoginAssertions {
```

This class contains reusable login-related validation methods.

**3. Create assertion methods**

```typescript
async verifySuccessfulLogin(page: Page) {
  await expect(page).toHaveURL(/dashboard/);
}
```

We pass the page as a parameter and validate the expected result.

**Design tip:** Keep these methods focused on business-level validations rather than creating a separate wrapper for every single Playwright assertion.

## **4. Step 3: Use assertion utility in test cases**

File: `tests/login.spec.ts`

```typescript
import { test } from '../fixtures/test-fixtures';

import { LoginAssertions } from '../assertions/LoginAssertions';

test.describe('Login Tests', () => {

  test('Successful login', async ({ loginPage, page }) => {

    const loginAssertions = new LoginAssertions();

    await loginPage.navigateToLoginPage();

    await loginPage.login(
      'customer@test.com',
      'Password123'
    );

    await loginAssertions.verifySuccessfulLogin(page);

  });

  test('Invalid login', async ({ loginPage, page }) => {

    const loginAssertions = new LoginAssertions();

    await loginPage.navigateToLoginPage();

    await loginPage.login(
      'wrong@test.com',
      'WrongPassword'
    );

    await loginAssertions.verifyInvalidLogin(page);

  });

});
```

Notice the difference:

**Before:**

```typescript
await expect(page).toHaveURL(/dashboard/);
```

**After:**

```typescript
await loginAssertions.verifySuccessfulLogin(page);
```

The test is now more readable.

### **Alternative: Static assertion utility**

For stateless assertion methods, we can also use a static class.

```typescript
import { expect, Page } from '@playwright/test';

export class LoginAssertions {

  static async verifySuccessfulLogin(page: Page) {

    await expect(page).toHaveURL(/dashboard/);

    await expect(
      page.getByText('Welcome')
    ).toBeVisible();

  }

}
```

Usage:

```typescript
await LoginAssertions.verifySuccessfulLogin(page);
```

This avoids creating an object every time.

**Which approach should you use?**

For simple assertion helpers without stored state, static methods or standalone functions are perfectly reasonable. Use instance methods when the class needs injected dependencies or state.

## **5. Create ProductAssertions.ts**

Let's extend our assertion utility for product validation.

File: `assertions/ProductAssertions.ts`

```typescript
import { expect, Page } from '@playwright/test';

export class ProductAssertions {

  async verifyProductVisible(
    page: Page,
    productName: string
  ) {

    await expect(
      page.getByText(productName)
    ).toBeVisible();

  }

  async verifyProductPrice(
    page: Page,
    expectedPrice: string
  ) {

    await expect(
      page.getByTestId('product-price')
    ).toHaveText(expectedPrice);

  }

  async verifyAddToCartButtonEnabled(page: Page) {

    await expect(
      page.getByRole('button', {
        name: 'Add to cart'
      })
    ).toBeEnabled();

  }

}
```

Usage:

```typescript
const productAssertions = new ProductAssertions();

await productAssertions.verifyProductVisible(
  page,
  'Laptop'
);

await productAssertions.verifyProductPrice(
  page,
  '₹50,000'
);
```

The selectors and price are illustrative and should match your application's UI and test data.

## **6. What are utility functions?**

**Definition:** Utility functions are reusable helper functions that perform common operations across different parts of an automation framework.

For example:

- Generate random email addresses.
- Generate unique order IDs.
- Format dates.
- Read environment variables.
- Generate test data.
- Convert values.
- Perform common data transformations.

### **Assertion vs Utility**

| Assertion                     | Utility                            |
| ----------------------------- | ---------------------------------- |
| Validates expected behavior   | Performs reusable operations       |
| Checks actual vs expected     | Helps prepare or process data      |
| Usually works with `expect()` | May use JavaScript or Node.js APIs |
| Example: Verify login success | Example: Generate random email     |

### **Step 1: Create a utility function**

File: `utils/testData.ts`

```typescript
export function generateRandomEmail(): string {

  const uniqueId = Date.now();

  return `customer${uniqueId}@test.com`;

}
```

Usage:

```typescript
import { generateRandomEmail } from '../utils/testData';

const email = generateRandomEmail();

console.log(email);
```

Example output:

```plaintext
customer1790000000000@test.com
```

The exact value changes each time.

### **Step 2: Create date utility**

File: `utils/dateUtils.ts`

```typescript
export function getFutureDate(days: number): string {

  const date = new Date();

  date.setDate(date.getDate() + days);

  return date.toISOString().split('T')[0];

}
```

Usage:

```typescript
const deliveryDate = getFutureDate(5);

console.log(deliveryDate);
```

Example output:

```plaintext
2027-01-04
```

The output depends on the current date and timezone.

### **Step 3: Create reusable wait-free helper**

For example, normalize text before comparing values:

```typescript
export function normalizeText(value: string): string {

  return value.trim().replace(/\s+/g, ' ').toLowerCase();

}
```

Usage:

```typescript
const actual = normalizeText('  Laptop   Available  ');

console.log(actual);
```

Output:

```plaintext
laptop available
```

**Important:** Do not create utility functions that simply replace Playwright's built-in auto-waiting with fixed delays. For example, avoid making a generic `waitForFiveSeconds()` utility. Prefer condition-based waits and web-first assertions.

## **7. Test annotations in Playwright**

Annotations help us describe test behavior and manage test execution.

They are useful when:

- A test is temporarily skipped.
- A feature is not implemented yet.
- A test is expected to fail because of a known bug.
- A test needs additional execution time.
- We want to mark tests with useful metadata.

### **Important Playwright annotations**

| Annotation     | Purpose                         |
| -------------- | ------------------------------- |
| `test.skip()`  | Skip a test                     |
| `test.fixme()` | Mark a test as needing a fix    |
| `test.fail()`  | Mark a test as expected to fail |
| `test.slow()`  | Increase test timeout           |
| `test.only()`  | Run only selected tests         |

Let's understand each.

### **A. test.skip()**

Used when a test should not execute.

Example:

```typescript
test('Payment with wallet', async ({ page }) => {

  test.skip(
    true,
    'Wallet payment feature is unavailable'
  );

  await page.goto('/checkout');

});
```

The test is skipped.

We can also conditionally skip a test:

```typescript
test('Safari-specific feature', async ({ page, browserName }) => {

  test.skip(
    browserName !== 'webkit',
    'Only applicable to WebKit'
  );

  await page.goto('/products');

});
```

### **B. test.fixme()**

Used when a test is known to need fixing and should not run normally.

Example:

```typescript
test('Apply expired coupon', async ({ page }) => {

  test.fixme(
    true,
    'Known application defect - BUG-101'
  );

  await page.goto('/checkout');

});
```

**Difference between skip and fixme:**

- `skip`: Test is intentionally skipped.
- `fixme`: Test is known to be broken or needs implementation/fixing.

### **C. test.fail()**

Used when we expect a test to fail.

Example:

```typescript
test('Invalid coupon should be rejected', async ({ page }) => {

  test.fail(true, 'Known bug: invalid coupon is accepted');

  await page.goto('/checkout');

  await page.getByLabel('Coupon code').fill('INVALID');

  await page.getByRole('button', {
    name: 'Apply'
  }).click();

  await expect(
    page.getByText('Invalid coupon')
  ).toBeVisible();

});
```

If the test fails as expected, Playwright reports it as an expected failure.

If it unexpectedly passes, Playwright reports an unexpected pass.

This is useful for documenting known defects, but avoid leaving expected-failure annotations permanently without reviewing the defect.

### **D. test.slow()**

Used when a test legitimately requires more execution time.

```typescript
test('Complete checkout workflow', async ({ page }) => {

  test.slow();

  await page.goto('/checkout');

  // Checkout workflow

});
```

`test.slow()` triples the default test timeout.

It should not be used to hide slow or unreliable test design.

### **E. test.only()**

Used to run only a selected test or test group.

```typescript
test.only('Customer login', async ({ page }) => {

  await page.goto('/login');

});
```

**Important:** Never commit `test.only()` to the repository because it can cause other tests to be excluded from execution.

## **8. Test tags and annotations**

Playwright also supports custom annotations and tags.

### **Example: Tags**

```typescript
test('Customer login @smoke', async ({ page }) => {

  await page.goto('/login');

});
```

Run tests matching a tag:

```bash
npx playwright test --grep @smoke
```

Exclude a tag:

```bash
npx playwright test --grep-invert @slow
```

Tags help us categorize tests:

- `@smoke`
- `@regression`
- `@sanity`
- `@api`
- `@ui`

### **Example: Custom annotation**

```typescript
test('Payment workflow', async ({ page }) => {

  test.info().annotations.push({
    type: 'priority',
    description: 'High'
  });

  await page.goto('/checkout');

});
```

Annotations provide additional metadata that can be viewed in test results and reports.

### **Difference between tags and annotations**

| Tags                              | Annotations                             |
| --------------------------------- | --------------------------------------- |
| Commonly used to categorize tests | Add metadata or explain test status     |
| Can be used with `--grep`         | Visible in test information and reports |
| Example: `@smoke`                 | Example: priority = High                |
| Useful for test selection         | Useful for documentation and reporting  |

## **9. Recommended framework architecture**

After today's lesson, our framework structure becomes:

```plaintext
playwright-project/
│
├── tests/
│   ├── login.spec.ts
│   ├── product.spec.ts
│   └── checkout.spec.ts
│
├── pages/
│   ├── LoginPage.ts
│   ├── HomePage.ts
│   └── CartPage.ts
│
├── components/
│   └── HeaderComponent.ts
│
├── fixtures/
│   └── test-fixtures.ts
│
├── assertions/
│   ├── LoginAssertions.ts
│   └── ProductAssertions.ts
│
├── utils/
│   ├── testData.ts
│   └── dateUtils.ts
│
├── playwright/
│   └── .auth/
│
├── tests-data/
│
└── playwright.config.ts
```

### **Responsibilities of each folder**

| Folder             | Responsibility                |
| ------------------ | ----------------------------- |
| `tests`            | Test scenarios                |
| `pages`            | Page objects and page actions |
| `components`       | Reusable UI components        |
| `fixtures`         | Test dependencies and setup   |
| `assertions`       | Reusable business validations |
| `utils`            | Common helper functions       |
| `tests-data`       | Test data                     |
| `playwright/.auth` | Authentication state files    |

## **10. Real-world e-commerce scenario**

Imagine testing a checkout workflow.

```plaintext
Login
  |
  v
Search Product
  |
  v
Add to Cart
  |
  v
Checkout
  |
  v
Payment
  |
  v
Order Confirmation
```

We can organize the framework responsibilities like this:

| Workflow step                 | Framework component    |
| ----------------------------- | ---------------------- |
| Login                         | `LoginPage.ts`         |
| Search product                | `HomePage.ts`          |
| Add to cart                   | `ProductPage.ts`       |
| Checkout                      | `CheckoutPage.ts`      |
| Verify login                  | `LoginAssertions.ts`   |
| Verify product price          | `ProductAssertions.ts` |
| Generate email                | `testData.ts`          |
| Prepare browser session       | Fixtures               |
| Skip unsupported payment test | `test.skip()`          |

This separation makes the framework easier to maintain as the number of tests increases.

## **11. Common mistakes to avoid**

| Mistake                                                  | Better approach                                                     |
| -------------------------------------------------------- | ------------------------------------------------------------------- |
| Repeating the same assertions in many tests              | Create reusable business-level assertion methods                    |
| Putting every helper in one file                         | Organize utilities by responsibility                                |
| Using fixed waits                                        | Use Playwright auto-waiting and web-first assertions                |
| Using `test.only()` in committed code                    | Remove it before pushing                                            |
| Using `test.fail()` to hide defects                      | Link it to a known defect and review regularly                      |
| Making page objects responsible for all test validations | Keep scenario assertions in the test or assertion layer             |
| Generating random data without tracking it               | Store generated data when cleanup or later verification requires it |

## **12. Interview questions and answers**

### **Q1. What are reusable assertions?**

Reusable assertions are centralized validation methods that can be called from multiple tests. They reduce duplicate code and standardize business-level validation.

### **Q2. What is the difference between assertions and utilities?**

Assertions validate expected application behavior, while utilities perform reusable helper operations such as generating test data, formatting dates and processing values.

### **Q3. What are web-first assertions?**

Web-first assertions automatically retry until the expected UI condition is satisfied or the assertion timeout expires.

Example:

```typescript
await expect(page.getByText('Success')).toBeVisible();
```

### **Q4. What is the difference between test.skip and test.fixme?**

`test.skip()` skips a test, while `test.fixme()` marks a test as requiring a fix and skips its execution.

### **Q5. What is test.fail()?**

It marks a test as expected to fail. If it fails, the result is an expected failure. If it passes, it is reported as an unexpected pass.

### **Q6. What does test.slow() do?**

It marks a test as slow and triples its timeout.

### **Q7. What is test.only()?**

It runs only the selected test or test group. It is useful during local debugging but should not be committed.

### **Q8. How do you organize reusable assertions in a framework?**

I create separate assertion modules based on business functionality, such as login assertions, product assertions and checkout assertions. This keeps validation logic reusable and organized.

## **13. Today's coding assignment – Solved**

**Assignment:** Create a reusable assertion utility for login validation.

Requirements:

1. Create `assertions/LoginAssertions.ts`.
2. Add successful login validation.
3. Add invalid login validation.
4. Add login button validation.
5. Use the assertion class in login test cases.
6. Create a utility function for generating email addresses.
7. Add a skipped test and a tagged smoke test.

### **Solution summary**

| Requirement       | Implementation                    |
| ----------------- | --------------------------------- |
| Assertion class   | `LoginAssertions.ts`              |
| Successful login  | `verifySuccessfulLogin()`         |
| Invalid login     | `verifyInvalidLogin()`            |
| Button validation | `verifyLoginButtonEnabled()`      |
| Reuse in tests    | Import and call assertion methods |
| Generate email    | `generateRandomEmail()`           |
| Skip a test       | `test.skip()`                     |
| Smoke tag         | `@smoke`                          |

The complete implementations are provided in Sections 3, 4, 6 and 7.

### **Additional coding challenge**

Create a `CheckoutAssertions.ts` class with these methods:

```typescript
verifyOrderTotal(page, expectedTotal)

verifyPaymentSuccess(page)

verifyOrderConfirmation(page)
```

Suggested validations:

- Order total matches expected amount.
- Payment success message is visible.
- Order confirmation number is displayed.

Try to implement these methods using Playwright's web-first assertions.

## **14. Quick revision notes**

| Concept             | Remember                            |
| ------------------- | ----------------------------------- |
| Assertion           | Validates actual vs expected result |
| Web-first assertion | Automatically retries               |
| Reusable assertion  | Centralized validation method       |
| Utility function    | Reusable helper operation           |
| `test.skip()`       | Skip test                           |
| `test.fixme()`      | Test needs fixing                   |
| `test.fail()`       | Expected failure                    |
| `test.slow()`       | Triple timeout                      |
| `test.only()`       | Run selected test only              |
| `@smoke`            | Test tag                            |
| `test.info()`       | Access current test information     |

## **15. Mini assessment**

**Week 8 Day 4 quiz**

0/5 answered

**1. What is the primary purpose of an assertion?**

Generate test data

Verify actual behavior against expected behavior

Open a browser



**2. Which Playwright assertion automatically retries?**

expect(value).toBe()

expect(locator).toBeVisible()

console.log()



**3. Which annotation marks a test as expected to fail?**

test.skip()

test.fail()

test.slow()



**4. What does test.slow() do?**

Skips the test

Triples the test timeout

Runs only in Chromium



**5. Which command runs smoke-tagged tests?**

npx playwright test --grep @smoke

npx playwright test --only smoke

npx playwright test --skip smoke



Submit answers

## **16. Day 4 completion checklist**

- Understand Playwright assertions.
- Understand web-first assertions.
- Create `LoginAssertions.ts`.
- Create `ProductAssertions.ts`.
- Use assertion utilities in test cases.
- Understand utility functions.
- Create reusable test-data utilities.
- Understand `skip`, `fixme`, `fail`, `slow` and `only`.
- Understand tags and custom annotations.
- Complete the mini assessment.

**Interview preparation target:** Be able to explain how you organize assertions and utilities in your Playwright framework, demonstrate a reusable assertion class, and explain the difference between `test.skip()`, `test.fixme()` and `test.fail()`.

**Next lesson: Week 8 Day 5 – Reporter, Logging, Screenshots, Videos and Traces.** We'll configure Playwright reporting and debugging artifacts, then generate an HTML report for our automation framework.
