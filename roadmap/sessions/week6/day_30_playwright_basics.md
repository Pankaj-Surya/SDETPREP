# **Week 6 Day 1 – Playwright Architecture, Browser, Context, Page and Installation**



Week 6

Day 1 of 7



**Goal:** Understand Playwright architecture, learn how Browser, Browser Context and Page work together, set up a Playwright TypeScript project and create your first automation test.

**Today's practical deliverable:** Create a Playwright project and execute your first browser automation test.

## **1. Today's 60-minute schedule**

| Time        | Topic                                          |
| ----------- | ---------------------------------------------- |
| 11:00–11:10 | Playwright introduction and architecture       |
| 11:10–11:25 | Installation and project setup                 |
| 11:25–11:40 | Browser, Context, Page and interview scenarios |
| 11:40–12:00 | Create and execute first test                  |

# **Part 1 – Introduction to Playwright**

## **2. What is Playwright?**

**Definition:** Playwright is an open-source browser automation framework developed by Microsoft. It is used to automate web applications and perform end-to-end testing across different browsers.

In simple words:

Playwright allows us to write code that opens a browser, visits a website, clicks buttons, fills forms, interacts with elements and verifies application behavior.

### **Real-world example**

Imagine you are testing an e-commerce application.

A customer performs these steps:

1. Opens the website.
2. Enters email and password.
3. Clicks Login.
4. Searches for a laptop.
5. Opens the product.
6. Adds it to the cart.
7. Verifies the cart.

As an SDET, you can automate this entire journey using Playwright.

[Playwright Automation Testing Tutorial - AutomationTestingHub](https://images.openai.com/static-rsc-4/DF9D8y2SIE-Q7J6j1QQYgbIIiPhQjF40rG3KfyUjRRzrry8aEgKgugexEtVlZDe2NiusffHi7TSr9GJRP5z4YpaEajNgaAPvPcoUPtFvcqHtFc3rwLuQIr0hKjMvUyyESB2wpr49JBCV08EM7Q_GNfIvuZvlh2rSn_8SnKRhpyg?purpose=inline)

[How To Start an Online Store in 2026 (Step-By-Step Guide) - Shopify](https://images.openai.com/static-rsc-4/k2JTkBU1S25nvifRZ72o5CfC6szMwhcjTen-1eXfrm9iOBtZHqjrqIX9nom_imPKLQuBcdbqaYPiB1Z9ViTwZgnR3fQBbtxlBEoZj0Fq7xRaiQmRSkJ5eQmEuNdA72NNA8sg2gXvWF4uz_1j2-5s0Cl4ln-UIJzafcTmPuNuhp4?purpose=inline)

[Playwright vs Cypress: E2E Testing in JavaScript](https://images.openai.com/static-rsc-4/vAhBNEJWQGMoR3XKJDskHysITy3gVYmyp9-4ic69zC-YMbuQ2VYs4uz6UpCgW4JjNy8xwn4zT45JNxf9rpGZx-E74Fxeu_A_pCH4Irvl5NdAu3QvsCz65fFJjOrWpVUPkvZ28DhNfWArwsj-MNRxTlS9_ORoacpRVsNExyOxyPM?purpose=inline)

7

### **Why do companies use Playwright?**

- Supports Chromium, Firefox and WebKit.
- Supports JavaScript, TypeScript, Python, Java and .NET.
- Provides automatic waiting.
- Supports parallel test execution.
- Supports browser contexts and isolated tests.
- Provides screenshots, videos and trace debugging.
- Supports UI and API automation.
- Integrates with CI/CD pipelines.

## **3. Playwright vs Selenium**

This is a common SDET interview question.

| Feature              | Playwright                                              | Selenium                                                      |
| -------------------- | ------------------------------------------------------- | ------------------------------------------------------------- |
| Browser support      | Chromium, Firefox, WebKit                               | Chrome, Firefox, Edge, Safari and others                      |
| Language support     | JS/TS, Python, Java, .NET                               | Multiple languages                                            |
| Auto-waiting         | Built-in actionability waiting                          | Often requires explicit or implicit waits                     |
| Browser isolation    | Browser contexts                                        | Usually separate sessions/windows                             |
| Parallel execution   | Supported by Playwright Test                            | Supported through test frameworks/Grid                        |
| Network interception | Built-in                                                | Available through browser-specific or additional integrations |
| Trace viewer         | Built-in                                                | Requires additional tooling                                   |
| Architecture         | Browser automation through Playwright drivers/protocols | WebDriver-based architecture                                  |

**Interview answer:**

Playwright is a modern browser automation framework that provides built-in auto-waiting, browser context isolation, parallel execution and debugging capabilities. Selenium is based on the WebDriver standard and supports a broad range of browsers and languages. I would choose based on project requirements, browser coverage, existing infrastructure and team expertise.

# **Part 2 – Playwright architecture**

## **4. Understand the architecture**

Before writing tests, understand how Playwright interacts with a browser.

When you execute a Playwright test:

1. Playwright Test runs your test code.
2. Playwright communicates with its browser automation layer.
3. The browser launches.
4. A browser context is created.
5. A page is opened.
6. Your automation commands interact with the website.
7. Assertions verify the expected result.

### **Architecture diagram**

**Your Test Script**

TypeScript + Playwright Test

**Playwright Test Runner**

Fixtures, assertions, hooks, workers

**Playwright Automation Layer**

Browser communication and automation commands

**Chromium**

**Firefox**

**WebKit**

**Important:** Playwright Test is the test runner. Playwright's browser automation APIs control the browser. These are related but different responsibilities.

# **Part 3 – Browser, Browser Context and Page**

These three concepts are extremely important for Playwright interviews.

## **5. What is Browser?**

**Definition:** Browser represents an instance of a browser application launched by Playwright.

Examples:

- Chromium browser
- Firefox browser
- WebKit browser

In simple words:

Browser is the actual browser instance in which your website runs.

Example:

```typescript
const browser = await chromium.launch();
```

This launches a Chromium browser.

## **6. What is Browser Context?**

**Definition:** Browser Context is an isolated browser session with its own cookies, local storage, session storage and other session-related state.

In simple words:

A browser context behaves like a separate browser profile.

Imagine two customers using the same e-commerce website:

- Customer A is logged in.
- Customer B is not logged in.

Their login sessions should remain separate.

We can create separate browser contexts for these customers.

```typescript
const context1 = await browser.newContext();
const context2 = await browser.newContext();
```

These contexts are isolated from each other.

### **Visual understanding**

**One Browser Instance**

**Context 1**

Customer A

Logged in

Page 1

Shopping cart

**Context 2**

Customer B

Not logged in

Page 2

Login page

Each context maintains its own isolated session state.

Example:

```typescript
const context = await browser.newContext();

const page = await context.newPage();
```

## **7. What is Page?**

**Definition:** Page represents a single browser tab or page within a browser context.

In simple words:

Page is where you interact with the website.

Examples:

- Navigate to a website.
- Click a button.
- Fill an input field.
- Read text.
- Take a screenshot.

```typescript
const page = await context.newPage();

await page.goto("https://example.com");
```

A context can have multiple pages (tabs).

```typescript
const page1 = await context.newPage();
const page2 = await context.newPage();
```

### **Browser vs Context vs Page**

| Concept         | Meaning                      | Example              |
| --------------- | ---------------------------- | -------------------- |
| Browser         | Browser application instance | Chromium             |
| Browser Context | Isolated browser session     | Customer A's session |
| Page            | Browser tab                  | Product page         |

### **Interview question: Why does Playwright use Browser Context?**

**Answer:**

Playwright uses browser contexts to provide isolated sessions. Each context has independent cookies and storage. This allows tests to run independently without sharing login sessions or other browser state. It is particularly useful for parallel testing and multi-user scenarios.

### **Important SDET scenario**

Suppose you want to test a banking application with two users:

- User A transfers ₹5,000.
- User B receives ₹5,000.

You can use two separate contexts to simulate two independent users interacting with the application.

# **Part 4 – Install Playwright**

## **8. Prerequisites**

Before installing Playwright, make sure you have:

1. Node.js installed.
2. npm installed.
3. Visual Studio Code or another code editor.
4. Basic TypeScript knowledge.

Check your installation:

```bash
node -v
npm -v
```

If these commands display version numbers, your environment is ready.

Official documentation: [Playwright Getting Started Guide](https://playwright.dev/docs/intro?utm_source=chatgpt.com).

## **9. Create a Playwright project**

Open your terminal and execute:

```bash
npm init playwright@latest
```

The installer will ask some questions.

Recommended choices for our learning project:

| Question                    | Selection  |
| --------------------------- | ---------- |
| Language                    | TypeScript |
| Tests folder                | tests      |
| Add GitHub Actions workflow | Yes        |
| Install Playwright browsers | Yes        |

The installer creates the project structure and installs the necessary dependencies.

### **Project folder structure**

**playwright-sdet-project/**

**tests/**

example.spec.ts

**tests-examples/**

**.github/**

**playwright.config.ts**

**package.json**

**package-lock.json**

**tsconfig.json**

### **Important files**

| File                   | Purpose                              |
| ---------------------- | ------------------------------------ |
| `package.json`         | Project dependencies and npm scripts |
| `playwright.config.ts` | Playwright configuration             |
| `tests/`               | Stores automation test files         |
| `tsconfig.json`        | TypeScript configuration             |
| `package-lock.json`    | Locks dependency versions            |

## **10. Understand package.json**

After installation, your `package.json` will contain dependencies similar to:

```json
{
  "devDependencies": {
    "@playwright/test": "installed-version"
  }
}
```

The actual version will depend on the version installed.

Important distinction:

- `@playwright/test` provides the Playwright test runner, fixtures and assertions.
- Browser binaries are installed separately.
- Node.js runs the TypeScript/JavaScript tooling.

If browser installation is needed separately:

```bash
npx playwright install
```

To install a specific browser:

```bash
npx playwright install chromium
```

# **Part 5 – Create your first Playwright test**

## **11. Understand the test structure**

Create a file:

`tests/first-test.spec.ts`

Write this code:

```typescript

import { test, expect } from "@playwright/test";

test("Verify homepage title", async ({ page }) => {

  await page.goto("https://example.com");

  await expect(page).toHaveTitle("Example Domain");

});

```

### **Explanation line by line**

**Line 1:**

```typescript
import { test, expect } from "@playwright/test";
```

- `test` defines a test case.
- `expect` performs assertions.

**Line 2:**

```typescript
test("Verify homepage title", async ({ page }) => {
```

- Defines a test case.
- `async` allows asynchronous operations.
- `{ page }` gets the Page fixture provided by Playwright Test.

**Line 3:**

```typescript
await page.goto("https://example.com");
```

- Opens the website.
- `await` waits for navigation to complete according to the navigation operation's completion criteria.

**Line 4:**

```typescript
await expect(page).toHaveTitle("Example Domain");
```

- Checks whether the page title matches the expected title.
- The Playwright web-first assertion automatically retries until it passes or times out.

## **12. Execute your first test**

Run:

```bash
npx playwright test tests/first-test.spec.ts
```

To execute all tests:

```bash
npx playwright test
```

To see the HTML report:

```bash
npx playwright show-report
```

### **Expected result**

**Example test passed**

# **1 passed**

Illustrative successful test-run output

```plaintext
Running 1 test using 1 worker

✓ Verify homepage title

1 passed
```

# **Part 6 – Understand Playwright fixtures**

## **13. What is a fixture?**

**Definition:** A fixture is a reusable setup mechanism that provides the resources required by a test.

In simple words:

Playwright automatically provides objects like `page`, `context` and `browser` to tests through fixtures.

Example:

```typescript
test("My first test", async ({ page }) => {
  await page.goto("https://example.com");
});
```

Where does `page` come from?

Playwright Test creates and manages the necessary browser resources and provides the `page` fixture to the test.

For the standard Playwright Test setup:

```plaintext
Browser fixture
      |
      v
Browser Context fixture
      |
      v
Page fixture
      |
      v
Your test
```

### **Common built-in fixtures**

| Fixture   | Purpose                              |
| --------- | ------------------------------------ |
| `page`    | Provides a browser tab               |
| `context` | Provides an isolated browser context |
| `browser` | Provides the browser instance        |
| `request` | Provides API request functionality   |

We will explore fixtures in more depth when building the automation framework.

# **Part 7 – Manual browser vs Playwright Test runner**

## **14. Two ways to launch a browser**

You can launch a browser manually using Playwright's browser API, or use Playwright Test's built-in fixtures.

### **Approach 1: Manual browser launch**

```typescript

import { chromium } from "playwright";

async function runTest() {

  const browser = await chromium.launch({
    headless: false
  });

  const context = await browser.newContext();

  const page = await context.newPage();

  await page.goto("https://example.com");

  console.log(await page.title());

  await browser.close();
}

runTest();

```

Here, you are manually managing:

- Browser launch.
- Context creation.
- Page creation.
- Browser cleanup.

### **Approach 2: Playwright Test runner**

```typescript

import { test, expect } from "@playwright/test";

test("Verify website title", async ({ page }) => {

  await page.goto("https://example.com");

  await expect(page).toHaveTitle("Example Domain");

});

```

Here, Playwright Test manages the browser lifecycle through fixtures.

**Which approach should an SDET prefer?**

For normal test automation projects, use the Playwright Test runner because it provides fixtures, assertions, retries, parallel execution, reporting and configuration.

Manual browser launch is useful for standalone scripts, custom automation utilities and learning the underlying browser lifecycle.

# **Part 8 – Practical assignments with solutions**

## **Assignment 1 – Open a website and print its title**

**Question:** Launch Chromium using Playwright Test, navigate to `https://example.com` and print the title.

**Solution:**

```typescript

import { test } from "@playwright/test";

test("Print website title", async ({ page }) => {

  await page.goto("https://example.com");

  const title = await page.title();

  console.log("Website title:", title);

});

```

**Expected output:**

```plaintext
Website title: Example Domain
```

## **Assignment 2 – Create two pages in one context**

**Question:** Create two pages inside the same browser context and navigate them to different websites.

**Solution:**

```typescript

import { test } from "@playwright/test";

test("Create two pages", async ({ browser }) => {

  const context = await browser.newContext();

  const page1 = await context.newPage();
  const page2 = await context.newPage();

  await page1.goto("https://example.com");
  await page2.goto("https://playwright.dev");

  console.log("Page 1:", await page1.title());
  console.log("Page 2:", await page2.title());

  await context.close();

});

```

**Expected output:**

```plaintext
Page 1: Example Domain
Page 2: Fast and reliable end-to-end testing
```

The exact Playwright documentation page title can change over time.

## **Assignment 3 – Create two isolated contexts**

**Question:** Create two separate contexts in the same browser and explain why they are isolated.

**Solution:**

```typescript

import { test } from "@playwright/test";

test("Create isolated browser contexts", async ({ browser }) => {

  const context1 = await browser.newContext();
  const context2 = await browser.newContext();

  const page1 = await context1.newPage();
  const page2 = await context2.newPage();

  await page1.goto("https://example.com");
  await page2.goto("https://example.com");

  console.log("Context 1 title:", await page1.title());
  console.log("Context 2 title:", await page2.title());

  await context1.close();
  await context2.close();

});

```

**Explanation:**

Both contexts have independent browser storage and session state. They can represent different users without sharing cookies or local storage.

## **Assignment 4 – Verify homepage title**

**Question:** Navigate to the website and verify its title using `expect`.

**Solution:**

```typescript

import { test, expect } from "@playwright/test";

test("Verify Example homepage", async ({ page }) => {

  await page.goto("https://example.com");

  await expect(page).toHaveTitle("Example Domain");

});

```

# **Part 9 – Interview questions and answers**

## **Q1. What is Playwright?**

Playwright is an open-source browser automation framework developed by Microsoft. It supports cross-browser automation and is used for end-to-end, UI and API testing.

## **Q2. What are the main components of Playwright architecture?**

The important concepts include the test runner, browser automation layer, browser, browser context and page. The test runner manages tests, fixtures, execution and reporting, while the automation layer controls browsers.

## **Q3. What is the difference between Browser, Browser Context and Page?**

- Browser: Actual browser instance.
- Browser Context: Isolated browser session.
- Page: Individual browser tab inside a context.

## **Q4. Can one browser have multiple contexts?**

Yes. One browser instance can have multiple isolated contexts, each with independent session state.

## **Q5. Can one context have multiple pages?**

Yes. A context can contain multiple pages, similar to multiple browser tabs.

## **Q6. Why is Browser Context important in automation?**

It provides test isolation. Different tests or users can have separate cookies, local storage and session state, reducing unwanted dependencies between tests.

## **Q7. What is Playwright Test?**

Playwright Test is the test runner provided by `@playwright/test`. It provides test definitions, fixtures, assertions, hooks, parallel execution and reporting.

## **Q8. What is a fixture?**

A fixture is a reusable setup mechanism that provides resources such as `page`, `context`, `browser` and `request` to tests.

## **Q9. What is the difference between Playwright and Playwright Test?**

Playwright provides browser automation APIs. Playwright Test adds the test runner, fixtures, assertions, retries, hooks and reporting.

## **Q10. What is headless execution?**

Headless execution means running browser automation without displaying the browser's graphical user interface.

We will explore headed and headless execution in Day 6.

# **Part 10 – Quick revision notes**

| Concept                | Remember this                    |
| ---------------------- | -------------------------------- |
| Playwright             | Browser automation framework     |
| Browser                | Browser instance                 |
| Context                | Isolated browser session         |
| Page                   | Browser tab                      |
| Test runner            | Executes and manages tests       |
| Fixture                | Provides reusable test resources |
| `test()`               | Defines a test case              |
| `expect()`             | Performs assertions              |
| `page.goto()`          | Navigates to a URL               |
| `page.title()`         | Returns page title               |
| `browser.newContext()` | Creates an isolated context      |
| `context.newPage()`    | Creates a new page               |

### **Most important architecture diagram**

```plaintext
Playwright Test
      |
      v
    Browser
      |
      v
 Browser Context
      |
      v
     Page
      |
      v
   Website
```

# **Part 11 – Knowledge assessment**

Try these questions before moving to Day 2.

**Week 6 Day 1 Quiz**

0/6 answered

**1. What is Playwright?**

Programming language

Browser automation framework

Database

Operating system

**2. What represents an isolated browser session?**

Browser

Page

Browser Context

Test

**3. Can one browser context have multiple pages?**

Yes

No

Only in Chromium

Only in headless mode

**4. Which package provides the Playwright Test runner?**

playwright-core

@playwright/test

typescript

npm

**5. What does the page fixture represent?**

A database connection

A browser tab

A test report

A browser executable

**6. What is the purpose of Browser Context isolation?**

Increase font size

Share cookies across all tests

Prevent unwanted session sharing between tests

Compile TypeScript

Submit answers

## **Week 6 Day 1 – Completion checklist**

- Understand Playwright and its architecture.
- Understand Browser, Browser Context and Page.
- Understand Playwright Test and fixtures.
- Install Playwright using TypeScript.
- Understand the project folder structure.
- Create your first Playwright test.
- Execute the test and view the report.
- Complete the coding assignments.
- Attempt the knowledge assessment.

## **Next lesson – Week 6 Day 2**

**Locators: Role, Text, Label, Placeholder and Test ID**

We will cover:

1. What are locators and why do we need them?
2. `getByRole()`
3. `getByText()`
4. `getByLabel()`
5. `getByPlaceholder()`
6. `getByTestId()`
7. Locator best practices for product-based companies.
8. Practical assignment: Automate an e-commerce login flow.

**Important:** We will prioritize user-facing locators such as role and label over fragile CSS/XPath selectors whenever possible.
