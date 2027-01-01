# **Week 10 – Day 5: Merging Reports, Retries and Flaky Test Management**



Week 10 · Day 5

40 + 20 minutes



**Today's goal:** Learn how to handle test failures in a large Playwright automation framework, merge reports from multiple shards, configure retries, and identify flaky tests.

These are important SDET topics because product-based companies expect automation frameworks to provide reliable test results in CI/CD pipelines.

## **Today's agenda**

| Time        | Topic                                 |
| ----------- | ------------------------------------- |
| 11:00–11:10 | Playwright reports and report merging |
| 11:10–11:25 | Retries and retry strategies          |
| 11:25–11:40 | Flaky tests and debugging             |
| 11:40–12:00 | Practical implementation and revision |

## **1. Understanding test reports**

A test report provides information about automation execution.

It helps us understand:

- How many tests passed?
- How many tests failed?
- How many tests were skipped?
- Which tests were retried?
- What was the execution duration?
- What errors occurred?
- Which screenshots, videos or traces are available?

### **Example**

Suppose your e-commerce automation suite executes 500 tests.

**Playwright execution report**

# **450**

Passed

# **30**

Failed

# **20**

Skipped

Illustrative results: 500 total tests

### **Types of Playwright reporters**

Playwright provides several built-in reporters.

| Reporter | Purpose                                         |
| -------- | ----------------------------------------------- |
| List     | Shows test execution in readable list format    |
| Line     | Shows a compact execution progress line         |
| Dot      | Shows compact dots for test results             |
| HTML     | Interactive browser-based report                |
| JSON     | Machine-readable execution results              |
| JUnit    | XML format commonly consumed by CI tools        |
| Blob     | Stores reports that can be merged across shards |

**Interview definition:**

"A test reporter collects and presents automation execution results, including passed, failed, skipped and retried tests, along with debugging information."

## **2. Practical: Configure Playwright HTML Report**

In `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  reporter: [
    ['html', {
      outputFolder: 'playwright-report',
      open: 'never'
    }]
  ]
});
```

Execute:

```bash
npx playwright test
```

Open the report:

```bash
npx playwright show-report
```

The HTML report provides:

- Test status.
- Test duration.
- Failure details.
- Error messages.
- Attachments.
- Screenshots and traces when configured.

[Running and debugging tests | Playwright](https://images.openai.com/static-rsc-4/GoiOVfzhPplfBIh_0dsDdFKtr_gIqkoPJGNvRH8jD3J4wnjhMAAHqjT4E2PLzkwRdSZufvZTJrP85MunM1xtlwombNuvAAIUN9h0sL6eOg3dzjQW5_qAYvqBBlR_M28SEpfVETtVw3NqFjLmlbzHrcrjUzpKbR_tVZ_GylpUO4o?purpose=inline)

[playwright.dev](https://playwright.dev/docs/running-tests?utm_source=chatgpt.com)

## **3. Merging reports from multiple shards**

Let's connect today's topic with yesterday's sharding lesson.

Suppose you have four shards:

| Shard   | Tests | Result    |
| ------- | ----- | --------- |
| Shard 1 | 250   | Completed |
| Shard 2 | 250   | Completed |
| Shard 3 | 250   | Completed |
| Shard 4 | 250   | Completed |

Each shard generates an individual report.

But the QA team wants one consolidated report containing all 1,000 tests.

We use:

**Blob reporter + merge-reports**

### **Step 1: Configure blob reporter**

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  reporter: [
    ['blob']
  ],

  workers: 4
});
```

Each shard generates a separate blob report.

### **Step 2: Execute different shards**

```bash
npx playwright test --shard=1/4
npx playwright test --shard=2/4
npx playwright test --shard=3/4
npx playwright test --shard=4/4
```

### **Step 3: Collect reports**

In CI, upload each shard's blob report as a separate artifact.

For example:

```plaintext
blob-reports/
    shard-1/
    shard-2/
    shard-3/
    shard-4/
```

Download all four artifacts into a common directory in a report-merging job.

### **Step 4: Merge reports**

```bash
npx playwright merge-reports \
  --reporter html \
  ./all-blob-reports
```

This creates a consolidated HTML report.

**Report merging architecture**

**Shard 1**

Blob report 1

**Shard 2**

Blob report 2

**Shard 3**

Blob report 3

**Shard 4**

Blob report 4

**Download artifacts**

**merge-reports**

Consolidate shard results

Single HTML report

**Interview point:** Do not overwrite shard reports. Every shard should upload its own report artifact before the merge job collects them.

## **4. Understanding retries in Playwright**

What happens when a test fails because of a temporary network issue?

Should we immediately mark the entire automation pipeline as failed?

Playwright supports retries.

**Retry definition:**

A retry is the mechanism of executing a failed test again to determine whether the failure was temporary or reproducible.

### **Example**

Suppose your checkout test fails because the payment API responds slowly.

First attempt:

```plaintext
Checkout test → Failed
```

Retry:

```plaintext
Checkout test → Passed
```

The test is now classified as flaky for that run.

### **Configure retries**

In `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  retries: 2,

  workers: 4
});
```

Here:

- Initial execution = 1 attempt.
- Retry count = 2.
- Maximum attempts = 3.

### **Configure retries only in CI**

A common approach is to enable retries in CI but not local development.

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  retries: process.env.CI ? 2 : 0,

  workers: process.env.CI ? 4 : undefined
});
```

This gives:

| Environment | Retries |
| ----------- | ------- |
| Local       | 0       |
| CI          | 2       |

### **Configure retries for a specific test**

```typescript
import { test, expect } from '@playwright/test';

test('Checkout test', async ({ page }) => {
  test.setTimeout(30000);

  await page.goto('/checkout');

  await expect(
    page.locator('h1')
  ).toHaveText('Checkout');
});
```

To set retry count for a specific group:

```typescript
test.describe('Payment tests', () => {
  test.describe.configure({
    retries: 2
  });

  test('Payment success', async ({ page }) => {
    await page.goto('/payment');
  });
});
```

## **5. Understanding flaky tests**

A flaky test is a test that sometimes passes and sometimes fails without a relevant change in the application or test code.

Example:

You execute a login test five times.

| Execution | Result |
| --------- | ------ |
| Run 1     | Passed |
| Run 2     | Failed |
| Run 3     | Passed |
| Run 4     | Passed |
| Run 5     | Failed |

This indicates inconsistent test behavior.

Important interview topic

### **Common causes of flaky tests**

| Cause                   | E-commerce example                                   |
| ----------------------- | ---------------------------------------------------- |
| Timing issue            | Cart total not updated before assertion              |
| Network issue           | Product API responds slowly                          |
| Shared test data        | Two tests modify the same cart                       |
| Race condition          | Order created while payment status is still updating |
| Unstable locator        | Selecting an element using dynamic CSS classes       |
| Test dependency         | Checkout test depends on login test                  |
| Environment instability | Database temporarily unavailable                     |
| Third-party dependency  | Payment gateway intermittently times out             |

### **How to fix flaky tests**

**1. Use auto-waiting and web-first assertions**

Avoid unnecessary fixed waits.

Bad:

```typescript
await page.waitForTimeout(5000);

await expect(
  page.locator('.cart-total')
).toBeVisible();
```

Better:

```typescript
await expect(
  page.locator('.cart-total')
).toBeVisible();
```

**2. Use reliable locators**

Bad:

```typescript
await page.locator('.btn-primary-123').click();
```

Better:

```typescript
await page.getByRole('button', {
  name: 'Add to cart'
}).click();
```

**3. Isolate test data**

Avoid using the same cart, account or order in parallel tests.

**4. Avoid test dependencies**

Every test should be independently executable.

**5. Handle asynchronous operations correctly**

Wait for the relevant response or UI state instead of guessing a fixed delay.

**6. Use traces and screenshots**

Investigate what happened during the failure rather than simply increasing retries.

## **6. Playwright Retry Status: Passed, Failed and Flaky**

Playwright provides `testInfo.retry` to identify the current retry attempt.

Example:

```typescript
import { test, expect } from '@playwright/test';

test('Checkout test', async ({ page }, testInfo) => {
  console.log('Retry attempt:', testInfo.retry);

  await page.goto('/checkout');

  await expect(
    page.locator('h1')
  ).toHaveText('Checkout');
});
```

The retry index starts at zero.

| `testInfo.retry` | Meaning         |
| ---------------- | --------------- |
| 0                | Initial attempt |
| 1                | First retry     |
| 2                | Second retry    |

### **Identify flaky tests using test status**

Playwright exposes:

- `testInfo.status`: Actual final test status.
- `testInfo.expectedStatus`: Expected status.

Example:

```typescript
import { test } from '@playwright/test';

test('Checkout test', async ({ page }, testInfo) => {
  await page.goto('/checkout');

  if (
    testInfo.status !== testInfo.expectedStatus
  ) {
    console.log('Unexpected test result');
  }
});
```

For reliable classification, you can also use the reporter API to inspect each test's complete result history.

Typical outcomes:

| First attempt | Retry        | Final result         |
| ------------- | ------------ | -------------------- |
| Passed        | Not required | Passed               |
| Failed        | Failed       | Failed               |
| Failed        | Passed       | Flaky                |
| Failed        | Failed       | Failed after retries |

**Important:** Retries are a diagnostic and recovery mechanism, not a solution to flaky tests. A test that passes only after retry should still be investigated.

## **7. Capture screenshots, videos and traces**

These artifacts help debug failed tests.

Configure:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  retries: process.env.CI ? 2 : 0,

  use: {
    screenshot: 'only-on-failure',

    video: 'retain-on-failure',

    trace: 'on-first-retry'
  }
});
```

### **What do these options mean?**

| Option                          | Purpose                               |
| ------------------------------- | ------------------------------------- |
| `screenshot: 'only-on-failure'` | Captures screenshot when a test fails |
| `video: 'retain-on-failure'`    | Retains video for failed tests        |
| `trace: 'on-first-retry'`       | Records trace on the first retry      |

### **Trace viewer**

Run:

```bash
npx playwright show-trace trace.zip
```

Trace Viewer helps inspect:

- Actions executed.
- Locator information.
- Network requests.
- Console messages.
- Screenshots.
- DOM snapshots.
- Timing information.

[How to Debug Test in Playwright – 5 Ways](https://images.openai.com/static-rsc-4/PLE2bAHe0jEoJF0lyViqldS7xbLuX-HBkOKJ0Hzsb_Y4_HjMXMCAzKEokvHV48S9EM2HqAHjBpKtVevjNoMUDaokiOoHCwV76dV5V-xaNZ_pz-bZwOqUqLynuFXfXDvA9t_ri_2yH51cZI052V49FsZQ_sTSGKSqywmUfxpFOZg?purpose=inline)

[software-testing-tutorials-automation.com](https://software-testing-tutorials-automation.com/2025/08/debug-test-in-playwright.html?utm_source=chatgpt.com)

## **8. Real-world SDET scenario: Checkout test fails intermittently**

Suppose a checkout test fails randomly in CI.

The failure message:

```plaintext
Expected order confirmation
Received: Payment processing
```

### **How would you investigate?**

**Step 1: Check the report**

Identify the failed test and error message.

**Step 2: Check retry history**

Determine whether it failed consistently or passed on retry.

**Step 3: Inspect the trace**

Check whether the payment API was slow or the UI assertion happened too early.

**Step 4: Check backend/API response**

Verify the payment status and order status.

**Step 5: Check test data**

Confirm whether another test modified the same order or user.

**Step 6: Fix the actual cause**

For example, wait for the expected order status instead of waiting for an arbitrary number of seconds.

```typescript
await expect(
  page.getByText('Order confirmed')
).toBeVisible({
  timeout: 15000
});
```

**Step 7: Re-run the test**

Verify that it passes consistently without relying on retries.

### **Interview answer**

"When a test fails intermittently, I first inspect the report, retry history and trace. Then I investigate timing, network calls, test data conflicts, locators and environment instability. I fix the underlying cause instead of increasing retry counts to hide the failure."

## **9. Practical: Complete CI configuration**

Here is an example configuration combining the concepts from today's lesson and yesterday's sharding lesson.

### **playwright.config.ts**

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  fullyParallel: true,

  workers: process.env.CI ? 4 : undefined,

  retries: process.env.CI ? 2 : 0,

  reporter: [
    ['blob']
  ],

  use: {
    baseURL: process.env.BASE_URL,

    screenshot: 'only-on-failure',

    video: 'retain-on-failure',

    trace: 'on-first-retry'
  }
});
```

### **GitHub Actions workflow**

This illustrates the test-shard and report-merge jobs. It assumes your project has the necessary dependencies and a valid test environment.

```yaml
name: Playwright CI

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false

      matrix:
        shardIndex: [1, 2, 3, 4]

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm ci

      - run: npx playwright install --with-deps

      - name: Run tests
        run: >
          npx playwright test
          --shard=${{ matrix.shardIndex }}/4
          --workers=4
        env:
          CI: true
          SHARD_INDEX: ${{ matrix.shardIndex }}
          BASE_URL: ${{ vars.BASE_URL }}

      - name: Upload blob report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: blob-report-${{ matrix.shardIndex }}
          path: blob-report/
          retention-days: 7

  merge-reports:
    if: always()
    needs: [test]
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm ci

      - name: Download blob reports
        uses: actions/download-artifact@v4
        with:
          path: all-blob-reports
          pattern: blob-report-*
          merge-multiple: true

      - name: Merge reports
        run: >
          npx playwright merge-reports
          --reporter html
          ./all-blob-reports

      - name: Upload HTML report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-html-report
          path: playwright-report/
```

**Production considerations:**

- A failed test job may still produce a report artifact; `if: always()` helps upload it.
- The merge job uses `needs` so it runs after all shard jobs complete.
- `fail-fast: false` allows other shards to finish even if one shard fails.
- In a production workflow, ensure the merge job handles missing artifacts and preserves the original test-job failure status.
- If you need application startup or database initialization, add the appropriate setup steps or a shared CI environment.

## **10. Common Interview Questions**

**Q1. What is a flaky test?**

A test that produces inconsistent results under apparently unchanged conditions, sometimes passing and sometimes failing.

**Q2. How do you handle flaky tests in Playwright?**

I use retries for diagnosis, inspect traces and screenshots, investigate timing, locators, network issues and shared test data, and fix the root cause.

**Q3. What is the difference between retry and flaky test management?**

Retry executes a failed test again. Flaky test management identifies, tracks, investigates and fixes inconsistent tests.

**Q4. What is the purpose of the blob reporter?**

It generates reports that can be collected from multiple shards and merged into a consolidated report.

**Q5. How do you debug a failure that happens only in CI?**

I inspect the CI report, retry history, trace, screenshots, environment configuration, network behavior and test data isolation.

**Q6. Should we increase retries whenever tests fail?**

No. Excessive retries can hide real defects and make CI results unreliable. Retries should be limited and used alongside root-cause analysis.

**Q7. What is the difference between failed and flaky tests?**

A failed test remains unsuccessful after its allowed attempts. A flaky test fails on an attempt but succeeds on a later retry in the same run.

## **11. Quick Revision Notes**

| Concept          | Remember                        |
| ---------------- | ------------------------------- |
| HTML reporter    | Interactive test report         |
| JSON reporter    | Machine-readable results        |
| JUnit reporter   | CI-compatible XML               |
| Blob reporter    | Supports report merging         |
| `merge-reports`  | Combines shard reports          |
| Retry            | Re-executes failed test         |
| `retries: 2`     | Maximum three attempts          |
| Flaky test       | Inconsistent pass/fail behavior |
| `testInfo.retry` | Current retry index             |
| Trace Viewer     | Debugging actions and network   |
| Screenshot       | Captures failure state          |
| Video            | Records browser execution       |

## **12. Practical Assignment – 20 Minutes**

Use your existing e-commerce Playwright project.

**Assignment A: Reporting**

- Configure HTML reporter.
- Execute your test suite.
- Open the HTML report.
- Configure blob reporter.
- Generate reports from two shards.
- Merge both reports.

**Assignment B: Retry**

- Configure two retries in CI.
- Keep retries disabled locally.
- Inspect `testInfo.retry`.
- Understand how passed, failed and flaky results are classified.

**Assignment C: Debugging**

Create an intentionally unreliable test in a controlled local environment.

- Capture screenshot on failure.
- Capture video on failure.
- Enable trace on first retry.
- Open the trace.
- Identify the failure reason.
- Fix the issue rather than increasing retries.

## **13. Knowledge Check**

**Day 5 assessment**

0/5 answered

**1. What does retries: 2 mean?**

Two total attempts

One initial attempt plus two retries

Four total attempts

**2. Which reporter supports merging reports across shards?**

Dot

Blob

Line

**3. A test fails initially but passes on retry. What is it classified as?**

Passed normally

Flaky

Skipped

**4. Which trace setting captures a trace on the first retry?**

on-first-retry

only-on-failure

retain-on-failure

**5. What is the best way to handle flaky tests?**

Keep increasing retries

Ignore intermittent failures

Investigate and fix the root cause

Submit answers

## **Today's most important interview answer**

"In a large Playwright framework, I use reporters to capture test execution results and the blob reporter to merge results from multiple shards. I configure limited retries in CI to handle transient failures, and use screenshots, videos and traces to debug failures. I classify tests that fail initially but pass on retry as flaky and investigate their root causes, such as timing issues, unstable locators, network failures and shared test data. I never rely on retries as a permanent solution."

**Next lesson: Week 10 Day 6 – Test Tagging, Smoke Testing, Regression Testing and Selective Execution.**
