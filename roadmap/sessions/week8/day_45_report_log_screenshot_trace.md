# **Week 8 – Day 5: Reporter, Logging, Screenshots, Videos and Traces**



Playwright Framework Architecture

40 min theory + practical



**Today's goal:** Learn how to capture test execution results, investigate failures and generate useful reports in a real-world SDET automation framework.

## **1. Why do we need reporting and debugging?**

Imagine your e-commerce automation suite executes 500 tests in CI/CD.

The execution finishes, and you see:

```plaintext
500 tests executed
470 passed
20 failed
10 skipped
```

This tells you that 20 tests failed, but it doesn't explain:

- Which test failed?
- At which step did it fail?
- What was the actual error?
- What did the browser display?
- What API request failed?
- Can we reproduce the failure?

A good automation framework should capture this information.

**Reporting and debugging help us:**

1. Understand test execution results.
2. Identify failures quickly.
3. Investigate intermittent or flaky tests.
4. Share results with developers and stakeholders.
5. Maintain evidence of failures in CI/CD pipelines.

## **2. Playwright reporters**

A reporter converts test execution results into a readable format.

Playwright provides several built-in reporters.

| Reporter | Output                    | When to use               |
| -------- | ------------------------- | ------------------------- |
| `list`   | Detailed console output   | Local execution           |
| `line`   | Live progress in one line | Local execution           |
| `dot`    | Compact dots              | Large test suites         |
| `html`   | Interactive HTML report   | Debugging and sharing     |
| `json`   | Machine-readable JSON     | Integrations and analysis |
| `junit`  | XML report                | CI/CD tools               |
| `blob`   | Compressed test results   | Merging sharded results   |

### **2.1 List reporter**

```bash
npx playwright test --reporter=list
```

Example output:

```plaintext
Running 3 tests using 1 worker

✓ Login successfully
✓ Search product
✘ Add product to cart

3 tests: 2 passed, 1 failed
```

Useful when debugging tests locally.

### **2.2 Dot reporter**

```bash
npx playwright test --reporter=dot
```

Example:

```plaintext
··F·······
```

- `·` = passed
- `F` = failed

Useful when executing a large test suite.

### **2.3 HTML reporter**

HTML reporter generates an interactive report.

[Running and debugging tests | Playwright](https://images.openai.com/static-rsc-4/nPLM5TIPZLKcUPcP1oi4Q7PBOVKbpm9C58BxvvMhXMzsW0LQe2G_jlnDV62N5loXkYX8T-DD36gDpbSP5WjANt4mUsX7IhxPHuiss-aMrYdG6uz6UA20mixqX4MxIdZBZLjlf0MDxe5LnDB6-9rO0YZMX8AGVYAZYvrulzPZkF0?purpose=inline)

[playwright.dev](https://playwright.dev/docs/running-tests?utm_source=chatgpt.com)

It provides:

- Passed and failed tests.
- Test execution duration.
- Error messages.
- Test steps.
- Screenshots, videos and traces when available.
- Browser and project details.

Generate the HTML report:

```bash
npx playwright test --reporter=html
```

Open the report:

```bash
npx playwright show-report
```

By default, the report is generated in:

```plaintext
playwright-report/
```

**Important:** `show-report` opens an existing report. It does not execute your tests again.

### **2.4 JSON reporter**

JSON reporter generates structured test results.

```bash
npx playwright test --reporter=json
```

You can also specify an output file:

```bash
npx playwright test --reporter=json --output=test-results
```

For a more predictable output file, configure it in `playwright.config.ts`, as shown below.

### **2.5 JUnit reporter**

JUnit generates XML output, which many CI/CD platforms can consume.

```bash
npx playwright test --reporter=junit
```

Example:

```plaintext
test-results/
    results.xml
```

### **2.6 Multiple reporters together**

In a real framework, we may need console output, HTML reports and machine-readable results.

Configure multiple reporters together:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  reporter: [
    ['list'],
    ['html', { open: 'never' }],
    ['json', { outputFile: 'test-results/results.json' }],
    ['junit', { outputFile: 'test-results/results.xml' }]
  ]
});
```

Now a single test execution generates multiple report formats.

**Interview point:** We use HTML reports for human-readable analysis and JSON/JUnit reports for integrations and automated processing.

## **3. Logging in Playwright**

Logging means recording important information during test execution.

For example, while testing checkout:

```plaintext
Starting checkout test
Opening product page
Adding product to cart
Navigating to checkout
Validating order total
Checkout test completed
```

Logs help us understand how far a test progressed before failure.

### **3.1 Basic console logging**

```typescript
import { test, expect } from '@playwright/test';

test('Add product to cart', async ({ page }) => {
  console.log('Opening application');

  await page.goto('/products');

  console.log('Searching product');

  await page.getByRole('button', {
    name: 'Add to cart'
  }).click();

  console.log('Validating cart');

  await expect(
    page.getByText('Product added')
  ).toBeVisible();
});
```

This is simple and useful for local debugging.

However, avoid excessive logs because they make failures harder to investigate.

### **3.2 Using test.step()**

`test.step()` groups test actions into meaningful steps.

```typescript
import { test, expect } from '@playwright/test';

test('Complete login workflow', async ({ page }) => {

  await test.step('Open login page', async () => {
    await page.goto('/login');
  });

  await test.step('Enter credentials', async () => {
    await page.getByLabel('Email').fill('user@example.com');
    await page.getByLabel('Password').fill('Password123');
  });

  await test.step('Submit login form', async () => {
    await page.getByRole('button', {
      name: 'Login'
    }).click();
  });

  await test.step('Verify successful login', async () => {
    await expect(page).toHaveURL(/dashboard/);
  });

});
```

**Why is this useful?**

Instead of seeing one large test, we can understand the workflow step by step in the report and trace.

### **3.3 Create a reusable logger utility**

In our framework, we can create a reusable logger.

File: `utils/Logger.ts`

```typescript
export class Logger {

  static info(message: string): void {
    console.log(`[INFO] ${message}`);
  }

  static error(message: string): void {
    console.error(`[ERROR] ${message}`);
  }

  static warn(message: string): void {
    console.warn(`[WARN] ${message}`);
  }

}
```

Use it in a test:

```typescript
import { test, expect } from '@playwright/test';
import { Logger } from '../utils/Logger';

test('Login test', async ({ page }) => {

  Logger.info('Opening login page');

  await page.goto('/login');

  Logger.info('Entering credentials');

  await page.getByLabel('Email').fill('user@example.com');
  await page.getByLabel('Password').fill('Password123');

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await expect(page).toHaveURL(/dashboard/);

  Logger.info('Login successful');
});
```

This makes logging consistent across the framework.

**Real-world SDET tip:** Never log passwords, access tokens, session cookies, payment details or other sensitive test data.

## **4. Screenshots in Playwright**

A screenshot captures the browser's current visual state.

It is particularly useful when a test fails due to:

- Incorrect UI rendering.
- Missing elements.
- Broken layouts.
- Unexpected error messages.
- Responsive design issues.

### **4.1 Capture a screenshot manually**

```typescript
import { test } from '@playwright/test';

test('Capture product page screenshot', async ({ page }) => {

  await page.goto('/products');

  await page.screenshot({
    path: 'screenshots/products.png',
    fullPage: true
  });

});
```

Options:

| Option            | Purpose                          |
| ----------------- | -------------------------------- |
| `path`            | Location to save screenshot      |
| `fullPage`        | Capture the full scrollable page |
| `fullPage: false` | Capture the current viewport     |
| `type`            | `png` or `jpeg`                  |

### **4.2 Screenshot only when a test fails**

In a real automation framework, we generally don't need screenshots for every passing test.

We can configure:

```typescript
use: {
  screenshot: 'only-on-failure'
}
```

Available options:

| Value             | Meaning                            |
| ----------------- | ---------------------------------- |
| `off`             | No automatic screenshots           |
| `on`              | Capture screenshots for every test |
| `only-on-failure` | Capture screenshot when test fails |

Example configuration:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    screenshot: 'only-on-failure'
  }
});
```

Playwright Test automatically captures and attaches the screenshot for failed tests.

### **4.3 Visual assertions**

Playwright also supports screenshot comparison.

```typescript
import { test, expect } from '@playwright/test';

test('Verify homepage visual appearance', async ({ page }) => {

  await page.goto('/');

  await expect(page).toHaveScreenshot('homepage.png');

});
```

This compares the current screenshot with a stored baseline.

If the UI changes unexpectedly, the assertion can fail.

**Important:** Visual comparisons can be affected by browser version, fonts, animations, operating system and rendering differences. Keep the test environment consistent.

## **5. Video recording in Playwright**

Screenshots show one moment. Videos show the sequence of actions leading to a failure.

For example:

- User opens product page.
- Adds product to cart.
- Changes quantity.
- Proceeds to checkout.
- Checkout fails.

A video can help us understand the complete sequence.

### **5.1 Enable video recording**

In `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    video: 'retain-on-failure'
  }
});
```

Playwright supports these options:

| Option              | Meaning                                            |
| ------------------- | -------------------------------------------------- |
| `off`               | No video                                           |
| `on`                | Record all tests                                   |
| `retain-on-failure` | Keep videos for failed tests                       |
| `on-first-retry`    | Record when the test is retried for the first time |

### **5.2 Video configuration example**

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    video: 'on'
  }
});
```

Now Playwright records videos for all tests.

**Important:** Videos are finalized when the browser context closes. Playwright Test manages this lifecycle automatically when using its built-in fixtures.

Videos are generally stored in the test output directory, such as:

```plaintext
test-results/
    login-test/
        video.webm
```

The exact generated folder and filename can vary.

**SDET recommendation:** In CI/CD, `retain-on-failure` is a useful choice because it reduces unnecessary video storage.

## **6. Traces in Playwright**

Important interview topic

Trace Viewer is one of the most useful Playwright debugging tools.

A trace records detailed information about test execution.

It can include:

- Actions performed by the test.
- DOM snapshots.
- Screenshots during actions.
- Network activity.
- Console information.
- Errors.
- Execution timing.

[Trace Viewer | Playwright](https://images.openai.com/static-rsc-4/80zspibbbcni_pFX3foZERvOBv_qYiWad6HwFZtQac8hOE3lwqdUC82seI_OwBBU--ZEHvA5exoAQN8H56pjvqEDj-wD7tQlhduY-6gr72JgqAvlr9-GnNWpKM1UJNMdr37qIoouyAeVilwrLmgLpeuqJ2WM8efHt4xtj1NrxwI?purpose=inline)

[cuketest.com](https://www.cuketest.com/playwright/docs/trace-viewer/?utm_source=chatgpt.com)

### **6.1 Enable trace recording**

In `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    trace: 'on-first-retry'
  }
});
```

Available options:

| Option                    | Meaning                                                  |
| ------------------------- | -------------------------------------------------------- |
| `off`                     | No trace                                                 |
| `on`                      | Record every test                                        |
| `retain-on-failure`       | Keep trace for failed tests                              |
| `on-first-retry`          | Record on the first retry                                |
| `retain-on-first-failure` | Record initially and retain only the first failure trace |

For CI/CD, `on-first-retry` is a common practical choice.

### **6.2 Open a trace**

If you have a trace file:

```bash
npx playwright show-trace trace.zip
```

You can also open it through the Trace Viewer interface.

### **6.3 What can we investigate in Trace Viewer?**

Imagine your checkout test failed.

The trace can help you investigate:

| Trace information | What we investigate                |
| ----------------- | ---------------------------------- |
| Actions           | Which action failed?               |
| DOM snapshots     | What did the page look like?       |
| Screenshots       | What was visually displayed?       |
| Network           | Did an API request fail?           |
| Console           | Were there browser console errors? |
| Timing            | How long did an operation take?    |

### **6.4 Screenshot vs Video vs Trace**

| Feature         | Screenshot          | Video                   | Trace                   |
| --------------- | ------------------- | ----------------------- | ----------------------- |
| Captures        | Single visual state | Sequence of actions     | Detailed execution data |
| DOM snapshot    | No                  | No                      | Yes                     |
| Network details | No                  | No                      | Yes                     |
| Action timeline | No                  | Visual only             | Yes                     |
| Best for        | UI evidence         | Reproducing visual flow | Deep debugging          |

**Interview answer:** A screenshot captures the browser state at a particular moment, a video records the execution visually, and a trace provides detailed debugging information including actions, DOM snapshots and network activity.

## **7. Complete Playwright configuration**

Now let's combine reporting, logging-related execution settings, screenshots, videos and traces into one configuration.

File: `playwright.config.ts`

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({

  testDir: './tests',

  timeout: 30000,

  retries: process.env.CI ? 2 : 0,

  reporter: [
    ['list'],
    ['html', { open: 'never' }],
    ['json', {
      outputFile: 'test-results/results.json'
    }],
    ['junit', {
      outputFile: 'test-results/results.xml'
    }]
  ],

  use: {
    baseURL: 'https://www.saucedemo.com',

    headless: true,

    screenshot: 'only-on-failure',

    video: 'retain-on-failure',

    trace: 'on-first-retry'
  },

  projects: [
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome']
      }
    }
  ]

});
```

### **What happens when this configuration runs?**

1. Tests execute in Chromium.
2. List output appears in the terminal.
3. HTML report is generated.
4. JSON and JUnit reports are generated.
5. Screenshots are captured for failures.
6. Videos are retained for failures.
7. Traces are recorded on the first retry.

Note: `process.env.CI` is a Node.js environment variable check. In CI, retries are enabled; locally, they are disabled.

## **8. Complete practical example – E-commerce checkout test**

Let's combine logging and meaningful test steps.

File: `tests/checkout.spec.ts`

```typescript
import { test, expect } from '@playwright/test';
import { Logger } from '../utils/Logger';

test('Customer can add product to cart', async ({ page }) => {

  await test.step('Open application', async () => {

    Logger.info('Opening SauceDemo application');

    await page.goto('/');

  });

  await test.step('Login to application', async () => {

    Logger.info('Entering customer credentials');

    await page.getByPlaceholder('Username')
      .fill('standard_user');

    await page.getByPlaceholder('Password')
      .fill('secret_sauce');

    await page.getByRole('button', {
      name: 'Login'
    }).click();

    await expect(page).toHaveURL(/inventory/);

  });

  await test.step('Add product to cart', async () => {

    Logger.info('Adding backpack to cart');

    await page.getByRole('button', {
      name: 'Add to cart'
    }).first().click();

    await expect(
      page.locator('.shopping_cart_badge')
    ).toHaveText('1');

  });

  await test.step('Verify cart', async () => {

    Logger.info('Opening cart');

    await page.locator('.shopping_cart_link').click();

    await expect(
      page.getByText('Sauce Labs Backpack')
    ).toBeVisible();

    Logger.info('Product successfully added to cart');

  });

});
```

This test demonstrates:

- Structured test steps.
- Reusable logging.
- Web-first assertions.
- Automatic screenshot/video/trace configuration from the Playwright config.

The example uses SauceDemo's publicly provided demo credentials. Use dedicated test credentials for your own applications.

## **9. Framework folder structure after today's lesson**

Our framework is gradually becoming more organized.

```plaintext
playwright-framework/
│
├── tests/
│   ├── login.spec.ts
│   ├── product.spec.ts
│   └── checkout.spec.ts
│
├── pages/
│   ├── LoginPage.ts
│   ├── HomePage.ts
│   └── CheckoutPage.ts
│
├── components/
│   ├── HeaderComponent.ts
│   └── ProductComponent.ts
│
├── fixtures/
│   └── test-fixtures.ts
│
├── assertions/
│   ├── LoginAssertions.ts
│   └── ProductAssertions.ts
│
├── utils/
│   ├── Logger.ts
│   └── TestData.ts
│
├── playwright.config.ts
│
├── playwright-report/
│
└── test-results/
```

**Important:** `playwright-report` and `test-results` are generated output folders. Normally, we should not commit these generated artifacts to Git.

# **10. Coding and revision – Generate HTML report**

Today's 20-minute practical

### **Assignment**

Create a simple Playwright test suite with:

1. One login test.
2. One product test.
3. List and HTML reporters.
4. Screenshot on failure.
5. Video on failure.
6. Trace on first retry.
7. Generate and open the HTML report.

### **Solution**

**Step 1: Configure reporter and artifacts**

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({

  testDir: './tests',

  reporter: [
    ['list'],
    ['html', { open: 'never' }]
  ],

  use: {
    baseURL: 'https://www.saucedemo.com',

    screenshot: 'only-on-failure',

    video: 'retain-on-failure',

    trace: 'on-first-retry'
  }

});
```

**Step 2: Create login test**

File: `tests/login.spec.ts`

```typescript
import { test, expect } from '@playwright/test';

test('Successful login', async ({ page }) => {

  await page.goto('/');

  await page.getByPlaceholder('Username')
    .fill('standard_user');

  await page.getByPlaceholder('Password')
    .fill('secret_sauce');

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await expect(page).toHaveURL(/inventory/);

});
```

**Step 3: Create product test**

File: `tests/product.spec.ts`

```typescript
import { test, expect } from '@playwright/test';

test('Product should be visible', async ({ page }) => {

  await page.goto('/');

  await page.getByPlaceholder('Username')
    .fill('standard_user');

  await page.getByPlaceholder('Password')
    .fill('secret_sauce');

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await expect(
    page.getByText('Sauce Labs Backpack')
  ).toBeVisible();

});
```

**Step 4: Execute tests**

```bash
npx playwright test
```

**Step 5: Open HTML report**

```bash
npx playwright show-report
```

[Running and debugging tests | Playwright](https://images.openai.com/static-rsc-4/27yOs4y-epOXjlnqp5no5UvknyYWvq8BYgTY2jZ3R1dApkujyF6V8LfLMJ631wHiLfbotQ0v3Hx0akauxy1HOGK_rayWqoS_Xa_dsq1Tp9vBuzSh5OGRInU5nhlR-1biJItzNlJ2kTEEfPNMyOA2ccm_HLnBgjSKy0P9EAIB3LY?purpose=inline)

[playwright.dev](https://playwright.dev/docs/running-tests?utm_source=chatgpt.com)

### **Expected result**

If both tests pass:

```plaintext
Running 2 tests using 1 worker

✓ Successful login
✓ Product should be visible

2 passed
```

The HTML report will be generated in:

```plaintext
playwright-report/
```

If a test fails, the configured screenshot and video are retained. A trace is available when the test is retried for the first time.

# **11. Interview questions and answers**

### **Q1. What is a reporter in Playwright?**

A reporter captures and presents test execution results. Playwright supports reporters such as List, Dot, HTML, JSON, JUnit and Blob.

### **Q2. Which reporter do you use in your framework?**

I generally use HTML for interactive debugging and JUnit or JSON when results need to be consumed by CI/CD tools.

### **Q3. How do you capture screenshots when a test fails?**

I configure:

```typescript
use: {
  screenshot: 'only-on-failure'
}
```

Playwright automatically captures screenshots for failed tests.

### **Q4. How do you record videos?**

I configure:

```typescript
use: {
  video: 'retain-on-failure'
}
```

This retains videos for failed tests.

### **Q5. What is Trace Viewer?**

Trace Viewer is a Playwright debugging tool that provides detailed execution information, including actions, DOM snapshots, screenshots, network activity and timing.

### **Q6. How do you open a trace?**

```bash
npx playwright show-trace trace.zip
```

### **Q7. What is the difference between screenshot and trace?**

A screenshot captures one visual state, whereas a trace provides detailed information about the complete test execution and helps identify the root cause of failures.

### **Q8. How do you debug flaky tests in CI/CD?**

I investigate the failed test's error message, screenshot, video and trace. I check timing, locator stability, network responses, test data and environment differences. I avoid blindly increasing timeouts or adding fixed waits.

### **Q9. What is the purpose of&#x20;**`test.step()`**?**

It divides a test into meaningful execution steps, improving readability and making reports easier to understand.

### **Q10. How do you configure multiple reporters?**

```typescript
reporter: [
  ['list'],
  ['html', { open: 'never' }],
  ['junit', { outputFile: 'test-results/results.xml' }]
]
```

# **12. Quick revision notes**

| Concept       | Remember                        |
| ------------- | ------------------------------- |
| Reporter      | Displays test execution results |
| HTML          | Interactive test report         |
| JSON          | Structured test results         |
| JUnit         | CI/CD integration               |
| Logger        | Records execution information   |
| `test.step()` | Groups test actions             |
| Screenshot    | Captures visual state           |
| Video         | Records browser execution       |
| Trace         | Detailed debugging information  |
| `show-report` | Opens existing HTML report      |
| `show-trace`  | Opens trace file                |

### **Important commands**

```bash
# Execute tests
npx playwright test

# Generate HTML report
npx playwright test --reporter=html

# Open HTML report
npx playwright show-report

# Open trace
npx playwright show-trace trace.zip

# Execute with list reporter
npx playwright test --reporter=list

# Execute with dot reporter
npx playwright test --reporter=dot
```

# **13. Mini assessment**

**Week 8 Day 5 quiz**

0/5 answered

**1. Which reporter generates an interactive browser-based report?**

List

HTML

Dot

Line

**2. Which setting retains screenshots only when tests fail?**

screenshot: 'on'

screenshot: 'off'

screenshot: 'only-on-failure'

screenshot: 'on-first-retry'

**3. Which tool provides DOM snapshots and network activity?**

Screenshot

Video

Trace Viewer

List reporter

**4. Which command opens an existing HTML report?**

npx playwright test

npx playwright show-report

npx playwright show-trace

npx playwright report

**5. What does test.step() do?**

Retries a test

Groups test actions into steps

Captures a video

Starts a browser

Submit answers

## **14. Day 5 completion checklist**

- Understand Playwright reporters.
- Configure multiple reporters.
- Generate and open HTML reports.
- Understand logging and `test.step()`.
- Capture screenshots on failure.
- Configure video recording.
- Understand Trace Viewer.
- Know how to debug a failed CI/CD test.
- Complete the HTML report assignment.

## **What comes next?**

**Week 8 Day 6 – Folder Structure, SOLID Principles and Dependency Injection**

We will take the framework we have built so far and refactor it into a maintainable, scalable automation framework using SOLID principles and dependency injection.
