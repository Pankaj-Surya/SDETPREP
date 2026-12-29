# **Week 6 Day 6 – Browser Selection, Headed/Headless Execution and Debugging**

Week 6 – Day 6

**Goal:** Learn how to execute Playwright tests across different browsers, understand headed/headless execution, and debug test failures.

Today's lesson follows your finalized schedule:

| Time        | Topic                                       |
| ----------- | ------------------------------------------- |
| 11:00–11:10 | Browser selection, headed/headless concepts |
| 11:10–11:25 | Practical: Configure Chromium and Firefox   |
| 11:25–11:40 | Debugging and interview scenarios           |
| 11:40–12:00 | Coding and revision                         |

## **Part 1 – Browser selection in Playwright**

### **1. What browsers does Playwright support?**

Playwright supports three major browser engines.

[What is Google Chrome Enhanced Safe Browsing? | Android Central](https://images.openai.com/static-rsc-4/Dj6XDhVFIzNFBXCagGmdNwJbgYjO215X1fQuIHBz1uSK9oPOFnnkkrrpNZix-QiZ-G7h-6wq-AK2GPXyM6HAKAWBS88rdyCo7vmrfrOVOCCP9YokugTDswz_ztuLdiUQaI62i-PGrMSQGAnOiqYT-YdQF58I-A0YDBDYvYu3rk0?purpose=inline)

**Chromium**

- Browser engine used by Chrome and Edge.
- Commonly used for UI automation.

[File:Firefox logo, 2017.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/Q6m4oq8PORqNjQULp8P5YbEsscRfKzE8yJB4oM7PuZCpKbof2TSbZuXTExUPAz7IIebXYs_U7CRzvifhrBYnIR3js9l3TMSQV3lJM9COMvZEcDW8Xs02JhBJTFjVLY1M6vK2eRg6QJOiIcIKBS5q3dwBwNZKyjEvNHifBDRzJmk?purpose=inline)

**Firefox**

- Uses the Gecko engine.
- Helps identify Firefox-specific compatibility issues.

[Safari: alles over de webbrowser van Apple](https://images.openai.com/static-rsc-4/acXCIDWnjxoQU3EQD-Xn2Jbp3eJb2zxsFMoNc8YEvGomJCnw1LMejyvfCFMrTt0aoOaDoZrH2ngY6cyJlYvgtADYq8BY0EajKP1ZZuOKOJFZQrNcmLtX2hd8yXKyVPf0ywPQbqPiOysKX027TtWIK2zR69QaeOtfhKpkNvCxvtA?purpose=inline)

**WebKit**

- Browser engine used by Safari.
- Helps test Safari-like browser compatibility.

**Interview point:** WebKit and Safari are not exactly the same. Playwright runs its own WebKit browser build, not the actual Safari application.

### **2. What is cross-browser testing?**

Cross-browser testing means testing the same application across multiple browsers to verify that its functionality and user experience work consistently.

**E-commerce example:**

Suppose we have an e-commerce application.

- Login works in Chrome.
- Login button alignment is incorrect in Firefox.
- Product page layout breaks in Safari.

If we test only in Chrome, we might miss these problems.

```plaintext
              E-commerce Application
                       |
                Playwright Tests
                       |
          +------------+------------+
          |            |            |
       Chromium      Firefox       WebKit
          |            |            |
        Tests        Tests         Tests
          |            |            |
          +------------+------------+
                       |
                  Test Results
```

**Why is it important?**

- Identify browser-specific bugs.
- Verify consistent application behavior.
- Improve compatibility.
- Reduce production issues.

## **Part 2 – Configure multiple browsers**

### **3. What is a Playwright project?**

A Playwright project is a configuration that allows the same tests to run with different settings.

For example:

- Chromium project.
- Firefox project.
- WebKit project.
- Desktop Chrome project.
- Mobile device project.

Open `playwright.config.ts`.

Configure it as follows:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests',

  reporter: 'html',

  use: {
    headless: true,
    trace: 'retain-on-failure',
  },

  projects: [
    {
      name: 'chromium',
      use: {
        browserName: 'chromium',
      },
    },

    {
      name: 'firefox',
      use: {
        browserName: 'firefox',
      },
    },

    {
      name: 'webkit',
      use: {
        browserName: 'webkit',
      },
    },
  ],
});
```

### **4. Run tests in different browsers**

| Command                                  | Purpose                              |
| ---------------------------------------- | ------------------------------------ |
| `npx playwright test`                    | Run tests in all configured projects |
| `npx playwright test --project=chromium` | Run only Chromium tests              |
| `npx playwright test --project=firefox`  | Run only Firefox tests               |
| `npx playwright test --project=webkit`   | Run only WebKit tests                |
| `npx playwright test --list`             | List tests without executing them    |

**Run a particular test file in Firefox:**

```bash
npx playwright test tests/login.spec.ts --project=firefox
```

### **5. Practical: Run the same login test in Chromium and Firefox**

Create `tests/login.spec.ts`:

```typescript
import { test, expect } from '@playwright/test';

test('user should login successfully', async ({ page }) => {
  await page.goto('https://www.saucedemo.com');

  await page.getByPlaceholder('Username').fill('standard_user');

  await page.getByPlaceholder('Password').fill('secret_sauce');

  await page.getByRole('button', {
    name: 'Login',
  }).click();

  await expect(page).toHaveURL(/inventory/);

  await expect(
    page.getByText('Products')
  ).toBeVisible();
});
```

Run in Chromium:

```bash
npx playwright test tests/login.spec.ts --project=chromium
```

Run in Firefox:

```bash
npx playwright test tests/login.spec.ts --project=firefox
```

Because we configured both projects, the same test can execute against both browsers without changing the test code.

## **Part 3 – Headed vs Headless execution**

### **6. What is headless mode?**

Headless mode means the browser runs without displaying a visible browser window.

It is the default mode in Playwright Test.

```bash
npx playwright test
```

**Common use cases:**

- CI/CD pipelines.
- Automated regression execution.
- Running tests on servers.
- Large test suites.

### **7. What is headed mode?**

Headed mode means the browser window is visible while the test executes.

```bash
npx playwright test --headed
```

To run only Chromium in headed mode:

```bash
npx playwright test --headed --project=chromium
```

[Creating testable React applications with Playwright | Refine](https://images.openai.com/static-rsc-4/aOf1UwtKHZKYyccy8P_MsZzw92lBEA5nL013DGpkagwvlNOOlaGYdn9zR8nwLpTwzUH2-Y_GWJzYArjApOJ1-RBHbJfUO0srd52R7EfcIE3XnzjCZVLhlzpf306HsKbs567hur7v77eAduSkhyhAeXP-ya3D0S3Iq-sw1MnFens?purpose=inline)

[refine.dev](https://refine.dev/blog/playwright-react/?utm_source=chatgpt.com)

You can observe:

- Browser navigation.
- Button clicks.
- Form submission.
- Page transitions.
- Application behavior.

### **8. Headed vs Headless comparison**

| Feature            | Headed    | Headless             |
| ------------------ | --------- | -------------------- |
| Browser window     | Visible   | Not visible          |
| Main purpose       | Debugging | Automated execution  |
| CI/CD              | Possible  | Common               |
| Visual observation | Easy      | Not directly visible |
| Default            | No        | Yes                  |

**Interview answer:**

"Headless execution runs browser tests without displaying a browser window and is commonly used in CI/CD. Headed execution displays the browser window, which is useful when I need to observe browser interactions and debug failures."

## **Part 4 – Debugging in Playwright**

### **9. What is debugging?**

Debugging means identifying the root cause of a test failure and correcting it.

For an SDET, writing automation is only one part of the job. We must also investigate why tests fail.

### **10. Playwright Inspector**

Playwright Inspector is an interactive debugging tool.

Run:

```bash
npx playwright test --debug
```

[Debugging Tests | Playwright](https://images.openai.com/static-rsc-4/e1ulXuAiI5Tu9p8Qx3pgKnQdjGKt3ZsxIYKw82tj8ThItpBu53hs2dzHNmYmjf44fmZZJnwENkzWoB7oM8LWNnRe4iUhHl-tDWQneujg8Rjphg4L-yhgyP110qeHpdbtzSwfjJfkIm3gZ7NDRHQmAqCED7V-IN1IrOdhEtAyYRo?purpose=inline)

[playwright.dev](https://playwright.dev/docs/debug?utm_source=chatgpt.com)

It helps us:

- Execute tests step by step.
- Pause and resume execution.
- Inspect locators.
- Check whether an element is found.
- Investigate failed actions.

Example:

```typescript
import { test, expect } from '@playwright/test';

test('login test', async ({ page }) => {
  await page.goto('https://www.saucedemo.com');

  await page.getByPlaceholder('Username').fill('standard_user');

  await page.getByPlaceholder('Password').fill('secret_sauce');

  await page.getByRole('button', {
    name: 'Login',
  }).click();

  await expect(page).toHaveURL(/inventory/);
});
```

Run it using:

```bash
npx playwright test --debug
```

You can now step through the test and inspect the browser state.

### **11. Debug using page.pause()**

Sometimes we want to pause execution at a specific line.

Example:

```typescript
import { test } from '@playwright/test';

test('debug product search', async ({ page }) => {
  await page.goto('https://example.com');

  await page.getByPlaceholder('Search products').fill('iPhone');

  await page.pause();

  await page.getByRole('button', {
    name: 'Search',
  }).click();
});
```

When execution reaches `page.pause()`, Playwright pauses and opens the Inspector.

Run in headed mode:

```bash
npx playwright test --headed
```

**Remember:** `page.pause()` is for debugging. Remove it before committing normal test code.

### **12. Playwright UI Mode**

Run:

```bash
npx playwright test --ui
```

[UI Mode | Playwright](https://images.openai.com/static-rsc-4/T__MxcU5eJhRM25OtfKi73qPZdvmA9qageF3rSXcn6DQs9ZJmI1UEdW1IwymyXBGFQDZLeMAX27L-0bMYBTCMusAxwzUcv6krD-iD8wNyfdyVg-oHdfeI7JJYMi1Fjylq0wOoTSf3QZa0Sw_GJH0viO-SSVsE_5q47c0Fad3HZw?purpose=inline)

[playwright.dev](https://playwright.dev/docs/test-ui-mode?utm_source=chatgpt.com)

UI Mode helps you:

- Select individual tests.
- Run and rerun tests.
- Observe test execution.
- Inspect test steps.
- Review failures and traces.

### **13. Trace Viewer**

Trace Viewer is one of the most useful debugging tools in Playwright.

It records test execution details so we can investigate failures.

Configure it in `playwright.config.ts`:

```typescript
use: {
  trace: 'retain-on-failure',
}
```

Useful trace options:

| Option              | Meaning                         |
| ------------------- | ------------------------------- |
| `on`                | Record every test               |
| `off`               | Disable tracing                 |
| `on-first-retry`    | Record trace on the first retry |
| `retain-on-failure` | Retain trace for failed tests   |

Open a trace:

```bash
npx playwright show-trace trace.zip
```

[Trace Viewer | Playwright](https://images.openai.com/static-rsc-4/80zspibbbcni_pFX3foZERvOBv_qYiWad6HwFZtQac8hOE3lwqdUC82seI_OwBBU--ZEHvA5exoAQN8H56pjvqEDj-wD7tQlhduY-6gr72JgqAvlr9-GnNWpKM1UJNMdr37qIoouyAeVilwrLmgLpeuqJ2WM8efHt4xtj1NrxwI?purpose=inline)

[cuketest.com](https://www.cuketest.com/playwright/docs/trace-viewer/?utm_source=chatgpt.com)

Trace Viewer helps inspect:

- Actions performed.
- DOM snapshots.
- Screenshots.
- Console logs.
- Network requests.
- Errors and timing.

**Real-world SDET scenario:**

Your Add to Cart test passes locally but fails in CI/CD.

The error says:

```plaintext
TimeoutError: locator.click: Timeout exceeded
```

Instead of immediately increasing the timeout, inspect the trace:

1. Was the product card visible?
2. Was the Add to Cart button enabled?
3. Was an overlay blocking the button?
4. Did the product page finish rendering?
5. Did the locator identify the correct button?

This helps identify the actual root cause.

### **14. Capture screenshots**

Capture a full-page screenshot:

```typescript
await page.screenshot({
  path: 'screenshots/product-page.png',
  fullPage: true,
});
```

Capture a particular element:

```typescript
await page.getByRole('heading', {
  name: 'Products',
}).screenshot({
  path: 'screenshots/products-heading.png',
});
```

You can also attach a screenshot to a test report:

```typescript
import { test, expect } from '@playwright/test';

test('product page', async ({ page }, testInfo) => {
  await page.goto('https://example.com');

  const screenshot = await page.screenshot({
    fullPage: true,
  });

  await testInfo.attach('product-page', {
    body: screenshot,
    contentType: 'image/png',
  });

  await expect(page).toHaveTitle(/Example/);
});
```

## **Part 5 – Important debugging commands**

| Command                                 | Purpose                  |
| --------------------------------------- | ------------------------ |
| `npx playwright test --debug`           | Open Inspector           |
| `npx playwright test --headed`          | Run with visible browser |
| `npx playwright test --ui`              | Open UI Mode             |
| `npx playwright show-report`            | Open HTML report         |
| `npx playwright show-trace trace.zip`   | Open Trace Viewer        |
| `npx playwright test --list`            | List tests               |
| `npx playwright test --project=firefox` | Run Firefox tests        |

## **Part 6 – Coding assignments with solutions**

### **Assignment 1: Configure Chromium and Firefox**

**Solution:** Add these projects to `playwright.config.ts`:

```typescript
projects: [
  {
    name: 'chromium',
    use: { browserName: 'chromium' },
  },
  {
    name: 'firefox',
    use: { browserName: 'firefox' },
  },
],
```

### **Assignment 2: Run tests in Chromium**

```bash
npx playwright test --project=chromium
```

### **Assignment 3: Run tests in Firefox**

```bash
npx playwright test --project=firefox
```

### **Assignment 4: Run tests in headed mode**

```bash
npx playwright test --headed
```

### **Assignment 5: Debug an incorrect locator**

Intentionally use an incorrect placeholder:

```typescript
await page.getByPlaceholder('User Name').fill('standard_user');
```

Run:

```bash
npx playwright test --debug
```

Investigate why the locator fails.

Correct version:

```typescript
await page.getByPlaceholder('Username').fill('standard_user');
```

### **Assignment 6: Enable trace debugging**

Add:

```typescript
use: {
  trace: 'retain-on-failure',
}
```

Run your test and inspect the trace if it fails.

## **Part 7 – Interview questions and answers**

**Q1. Which browsers does Playwright support?**

Playwright supports Chromium, Firefox and WebKit browser engines.

**Q2. What is cross-browser testing?**

Cross-browser testing verifies that an application works consistently across different browsers.

**Q3. What is the difference between Chromium and Chrome?**

Chromium is an open-source browser project. Google Chrome is built on Chromium and includes additional Google-specific features and services.

**Q4. What is the difference between headed and headless execution?**

Headed mode displays the browser window, while headless mode runs without displaying it.

**Q5. How do you execute tests in multiple browsers?**

I configure multiple projects in `playwright.config.ts`, each with a different `browserName`. Playwright then runs the same test suite across the configured browsers.

**Q6. How do you debug a failing Playwright test?**

I first inspect the error message and failed assertion. Then I reproduce the failure using headed mode or Inspector. I use screenshots and Trace Viewer to investigate the browser state, locator behavior and network activity.

**Q7. What is Playwright Inspector?**

It is an interactive debugging tool that lets us pause execution, inspect locators and execute tests step by step.

**Q8. What is Trace Viewer?**

Trace Viewer helps investigate recorded test execution, including actions, DOM snapshots, screenshots, network activity and errors.

**Q9. What is the difference between UI Mode and Debug Mode?**

- UI Mode (`--ui`) provides an interactive interface to run and inspect tests.
- Debug Mode (`--debug`) starts an interactive debugging session using Playwright Inspector.

**Q10. Why is cross-browser testing important for an SDET?**

Different browser engines can behave differently. Cross-browser testing helps identify compatibility issues before they reach production.

## **Part 8 – Quick revision**

| Concept               | Remember                              |
| --------------------- | ------------------------------------- |
| Chromium              | Chrome and Edge foundation            |
| Firefox               | Gecko engine                          |
| WebKit                | Safari engine                         |
| Cross-browser testing | Test across multiple browsers         |
| Projects              | Configure different test environments |
| Headless              | Browser window hidden                 |
| Headed                | Browser window visible                |
| `--debug`             | Inspector debugging                   |
| `page.pause()`        | Pause at a specific line              |
| `--ui`                | Interactive test runner               |
| Trace Viewer          | Inspect recorded execution            |
| Screenshot            | Capture browser or element state      |

## **Day 6 assessment**

**Test your understanding**

0/5 answered

**1. Which browser engine is used by Playwright to test Safari-like behavior?**

Chromium

Gecko

WebKit

V8



**2. Which command runs tests only in Firefox when the project is named firefox?**

npx playwright test --firefox

npx playwright test --project=firefox

npx playwright test firefox



**3. What is the default Playwright Test execution mode?**

Headed

Headless

Debug



**4. Which tool helps inspect actions, DOM snapshots and network activity?**

Trace Viewer

TypeScript compiler

npm



**5. What does page.pause() do?**

Closes the browser

Pauses execution for debugging

Retries the test



Submit answers

## **Week 6 completion checklist**

- Understand Chromium, Firefox and WebKit.
- Understand cross-browser testing.
- Configure Chromium and Firefox projects.
- Run tests in a specific browser.
- Understand headed and headless execution.
- Debug using Playwright Inspector.
- Use `page.pause()` appropriately.
- Understand UI Mode and Trace Viewer.
- Run the same login test in Chromium and Firefox.

**Next lesson – Week 6 Day 7: Assessment.**

We will build a practical login and product-search automation exercise and explain the locator strategy from an SDET interview perspective.
