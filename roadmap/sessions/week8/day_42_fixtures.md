# **Week 8 – Day 2: Fixtures, Built-in and Custom Fixtures in Playwright**



Week 8 · Day 2

Framework Architecture



**Today's goal:** Understand Playwright fixtures, learn how built-in fixtures work, and create a custom `LoginPage` fixture that can be reused across test cases.

By the end of this lesson, you should be able to:

1. Explain what fixtures are and why we use them.
2. Understand built-in Playwright fixtures.
3. Understand fixture setup and teardown.
4. Create custom fixtures using `test.extend()`.
5. Reuse your `LoginPage` through a custom fixture.
6. Explain fixtures confidently in SDET interviews.

## **1. What is a fixture?**

**Definition:** A fixture is a reusable setup mechanism that provides the required objects, resources or dependencies to a test.

For example, before executing an e-commerce test, we might need:

- A browser page.
- A logged-in user.
- A database connection.
- A product page object.
- Test data.

Instead of creating these dependencies manually in every test, we can use fixtures.

### **Real-world example**

Suppose we have 20 login-related test cases.

Without fixtures, we might repeatedly write:

```typescript
const loginPage = new LoginPage(page);
```

With a custom fixture, Playwright can provide `loginPage` automatically:

```typescript
test('Customer login', async ({ loginPage }) => {
  await loginPage.navigateToLoginPage();
});
```

The test does not need to know how the `LoginPage` object is created.

### **Fixture architecture**

**Test Case**

login.spec.ts

**Custom Fixture**

Provides LoginPage

**Built-in Fixtures**

page → context → browser

**Browser Application**

## **2. Why do we need fixtures?**

Consider this test:

```typescript
test('Login test', async ({ page }) => {
  const loginPage = new LoginPage(page);

  await loginPage.navigateToLoginPage();
  await loginPage.login('customer@test.com', 'Password123');
});
```

Now imagine we have 50 tests using `LoginPage`.

We repeatedly create the same page object.

A custom fixture helps centralize its creation.

### **Benefits of fixtures**

| Benefit                | Explanation                                       |
| ---------------------- | ------------------------------------------------- |
| Reusability            | Reuse setup logic across tests                    |
| Maintainability        | Update setup in one place                         |
| Separation of concerns | Tests focus on scenarios                          |
| Automatic cleanup      | Teardown runs when fixture scope ends             |
| Dependency management  | Fixtures can depend on other fixtures             |
| Isolation              | Test-scoped resources are separated between tests |

**Interview point:** Fixtures are one of the most important Playwright features for building a scalable automation framework.

## **3. Built-in Playwright fixtures**

Playwright Test provides several built-in fixtures.

You have already used some of them in previous lessons.

### **Important built-in fixtures**

| Fixture       | Purpose                              |
| ------------- | ------------------------------------ |
| `page`        | Provides a browser tab               |
| `context`     | Provides an isolated browser context |
| `browser`     | Provides the browser instance        |
| `browserName` | Identifies the browser project       |
| `request`     | Provides an API request context      |
| `baseURL`     | Provides configured base URL         |
| `playwright`  | Provides the Playwright object       |

### **Example 1: Using page fixture**

```typescript
import { test, expect } from '@playwright/test';

test('Open application', async ({ page }) => {
  await page.goto('/login');

  await expect(page).toHaveURL(/login/);
});
```

Here:

- Playwright creates a page for the test.
- We use the page to interact with the browser.
- Playwright manages its cleanup after the test.

### **Example 2: Using browser fixture**

```typescript
test('Browser information', async ({ browser }) => {
  const context = await browser.newContext();

  const page = await context.newPage();

  await page.goto('https://example.com');

  console.log(await page.title());

  await context.close();
});
```

Here, we manually create a context and page from the browser fixture.

### **Example 3: Using request fixture**

```typescript
test('Get products from API', async ({ request }) => {
  const response = await request.get('/api/products');

  expect(response.status()).toBe(200);
});
```

The `request` fixture provides an API request context.

It is useful for API testing and preparing test data.

**Important:** The `request` fixture is a test-scoped API request context. Its configuration can use the Playwright project configuration, including `baseURL`.

## **4. Fixture scope: Test-scoped vs Worker-scoped**

Fixtures can have different lifetimes.

Two important scopes are:

### **A. Test-scoped fixture**

- Created for an individual test when needed.
- Available only during that test.
- Cleaned up after that test finishes.
- Default scope for custom fixtures.

Example:

```typescript
const test = base.extend({
  myFixture: async ({ page }, use) => {
    console.log('Setup');

    await use(page);

    console.log('Teardown');
  }
});
```

### **B. Worker-scoped fixture**

- Created once per worker.
- Shared by tests running in that worker.
- Cleaned up when the worker finishes.

Example:

```typescript
import { test as base } from '@playwright/test';

type WorkerFixtures = {
  workerInfo: string;
};

export const test = base.extend<{}, WorkerFixtures>({
  workerInfo: [
    async ({}, use) => {
      console.log('Worker setup');

      await use('worker-resource');

      console.log('Worker teardown');
    },
    { scope: 'worker' }
  ]
});
```

### **Test scope vs Worker scope**

| Test scope                         | Worker scope                         |
| ---------------------------------- | ------------------------------------ |
| One instance per test that uses it | One instance per worker that uses it |
| Default scope                      | Explicitly configured                |
| Good for page objects              | Good for worker-level resources      |
| Cleanup after test                 | Cleanup after worker                 |

**Real-world SDET example:**

- `LoginPage`: Test-scoped.
- `page`: Test-scoped.
- A worker-specific test account or shared worker resource: Potentially worker-scoped, with careful isolation.

Be careful with worker-scoped shared accounts: parallel tests can interfere with each other if they change the same server-side data.

## **5. How does fixture setup and teardown work?**

One of the most important concepts is the `use()` function.

Consider:

```typescript
myFixture: async ({ page }, use) => {
  // Setup

  await use(page);

  // Teardown
}
```

The execution flow:

1. **Fixture setup**

   Create or prepare the required resource.
2. **Call&#x20;**`await use(resource)`

   Provide the resource to the test.
3. **Test executes**

   The test uses the fixture.
4. **Fixture teardown**

   Code after `use()` runs when the fixture is no longer needed.

Example:

```typescript
import { test as base } from '@playwright/test';

type MyFixtures = {
  testResource: string;
};

export const test = base.extend<MyFixtures>({
  testResource: async ({}, use) => {
    console.log('1. Setup');

    await use('Hello from fixture');

    console.log('3. Teardown');
  }
});
```

Test:

```typescript
import { test } from './fixtures';

test('Fixture example', async ({ testResource }) => {
  console.log('2. Test execution');

  console.log(testResource);
});
```

Expected console order:

```plaintext
1. Setup
2. Test execution
Hello from fixture
3. Teardown
```

**Remember:** `use()` is the point where the fixture hands control to the test. Once the test and dependent fixtures are finished, execution continues after `use()` for teardown.

## **6. Practical: Create a custom LoginPage fixture**

This is today's main coding exercise.

Yesterday, we created:

```plaintext
pages/
  LoginPage.ts
```

Today, we will provide this class through a custom fixture.

### **Step 1: Project structure**

Create a `fixtures` folder.

```plaintext
playwright-project/
│
├── tests/
│   └── login.spec.ts
│
├── pages/
│   └── LoginPage.ts
│
├── fixtures/
│   └── test-fixtures.ts
│
├── playwright.config.ts
└── package.json
```

### **Step 2: Keep LoginPage.ts**

File: `pages/LoginPage.ts`

```typescript
import { Page, Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;

    this.emailInput = page.getByLabel('Email');

    this.passwordInput = page.getByLabel('Password');

    this.loginButton = page.getByRole('button', {
      name: 'Login'
    });

    this.errorMessage = page.getByRole('alert');
  }

  async navigateToLoginPage() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);

    await this.passwordInput.fill(password);

    await this.loginButton.click();
  }
}
```

### **Step 3: Create custom fixture**

File: `fixtures/test-fixtures.ts`

```typescript
import { test as base } from '@playwright/test';

import { LoginPage } from '../pages/LoginPage';

type MyFixtures = {
  loginPage: LoginPage;
};

export const test = base.extend<MyFixtures>({
  loginPage: async ({ page }, use) => {

    const loginPage = new LoginPage(page);

    await use(loginPage);

  }
});

export { expect } from '@playwright/test';
```

Let's understand the important lines.

**1. Import the base test**

```typescript
import { test as base } from '@playwright/test';
```

We import Playwright's original test object and give it the alias `base`.

**2. Define the fixture type**

```typescript
type MyFixtures = {
  loginPage: LoginPage;
};
```

This tells TypeScript that our custom fixture provides a `loginPage` object of type `LoginPage`.

**3. Extend the base test**

```typescript
export const test = base.extend<MyFixtures>({
```

`extend()` allows us to add custom fixtures to the existing Playwright test object.

**4. Create the fixture**

```typescript
loginPage: async ({ page }, use) => {
  const loginPage = new LoginPage(page);

  await use(loginPage);
}
```

- `{ page }`: Uses the built-in page fixture.
- `new LoginPage(page)`: Creates the page object.
- `use(loginPage)`: Provides it to the test.

This is dependency injection: the test receives an already-created object instead of constructing it itself.

## **7. Step 4: Use custom fixture inside test**

File: `tests/login.spec.ts`

```typescript
import { test, expect } from '../fixtures/test-fixtures';

test.describe('Login Tests', () => {

  test('Successful customer login', async ({ loginPage, page }) => {

    await loginPage.navigateToLoginPage();

    await loginPage.login(
      'customer@test.com',
      'Password123'
    );

    await expect(page).toHaveURL(/dashboard/);
  });

  test('Invalid customer login', async ({ loginPage }) => {

    await loginPage.navigateToLoginPage();

    await loginPage.login(
      'wrong@test.com',
      'WrongPassword'
    );

    await expect(loginPage.errorMessage).toBeVisible();
  });

});
```

### **What changed?**

**Before custom fixture:**

```typescript
const loginPage = new LoginPage(page);
```

**After custom fixture:**

```typescript
async ({ loginPage }) => {
```

Playwright automatically creates and injects the `loginPage` fixture when the test requests it.

The test does not need to create the object manually.

## **8. Can we create multiple custom fixtures?**

Yes. In a real framework, we may have several page objects.

For example:

- `loginPage`
- `homePage`
- `productPage`
- `cartPage`

We can provide all of them through one fixture file.

Example:

```typescript
import { test as base } from '@playwright/test';

import { LoginPage } from '../pages/LoginPage';
import { HomePage } from '../pages/HomePage';
import { CartPage } from '../pages/CartPage';

type MyFixtures = {
  loginPage: LoginPage;
  homePage: HomePage;
  cartPage: CartPage;
};

export const test = base.extend<MyFixtures>({

  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },

  homePage: async ({ page }, use) => {
    await use(new HomePage(page));
  },

  cartPage: async ({ page }, use) => {
    await use(new CartPage(page));
  }

});

export { expect } from '@playwright/test';
```

Now a test can request the fixtures it needs:

```typescript
test('Open shopping cart', async ({ homePage, cartPage }) => {
  // Use the provided page objects here.
});
```

**Important:** This example assumes the corresponding `HomePage.ts` and `CartPage.ts` classes exist and accept a `Page` in their constructors. Fixtures are lazy: Playwright sets up the fixtures required by the test and their dependencies, rather than eagerly creating every fixture in the file.

## **9. Auto fixtures vs Regular fixtures**

Playwright also supports automatic fixtures.

A regular fixture is initialized when a test requests it directly or through another fixture.

An automatic fixture is initialized for each applicable test even if the test does not explicitly request it.

Example:

```typescript
import { test as base } from '@playwright/test';

type MyFixtures = {
  logger: void;
};

export const test = base.extend<MyFixtures>({
  logger: [
    async ({}, use, testInfo) => {

      console.log(`Starting: ${testInfo.title}`);

      await use();

      console.log(`Finished: ${testInfo.title}`);

    },
    { auto: true }
  ]
});
```

**When is&#x20;**`auto: true`**&#x20;useful?**

- Automatic logging.
- Capturing additional test diagnostics.
- Common setup or cleanup that should run for every applicable test.

Do not make every fixture automatic. Use it only when the behavior genuinely needs to apply to all tests in that test scope.

## **10. Common fixture mistakes**

| Mistake                                                                  | Correct approach                        |
| ------------------------------------------------------------------------ | --------------------------------------- |
| Importing default Playwright `test` in a test that needs custom fixtures | Import the extended `test`              |
| Forgetting to call `use()`                                               | Call `await use(resource)`              |
| Creating the same page object in every test                              | Provide it through a custom fixture     |
| Sharing one mutable page across parallel tests                           | Use test-scoped page resources          |
| Using worker scope for every fixture                                     | Choose scope based on resource lifetime |
| Putting all application logic inside fixtures                            | Keep page behavior in page objects      |
| Making every fixture automatic                                           | Use auto fixtures selectively           |

## **11. Interview questions and answers**

### **Q1. What are fixtures in Playwright?**

Fixtures are reusable setup mechanisms that provide dependencies and resources to tests. Examples include built-in fixtures such as `page`, `context` and `browser`, as well as custom fixtures created using `test.extend()`.

### **Q2. What is the difference between built-in and custom fixtures?**

Built-in fixtures are provided by Playwright, such as `page`, `browser` and `request`.

Custom fixtures are created by us to provide application-specific resources such as `LoginPage`, `HomePage` or test data.

### **Q3. How do you create a custom fixture?**

We use `test.extend()`.

```typescript
const test = base.extend({
  myFixture: async ({ page }, use) => {
    await use(new LoginPage(page));
  }
});
```

### **Q4. What is the purpose of&#x20;**`use()`**?**

`use()` passes the prepared fixture value to the test. Code before `use()` is setup, and code after `use()` is teardown.

### **Q5. What is the difference between test-scoped and worker-scoped fixtures?**

Test-scoped fixtures are created separately for each test that uses them. Worker-scoped fixtures are created once per worker and reused by tests in that worker.

### **Q6. What is dependency injection in Playwright fixtures?**

Dependency injection means providing an object or resource to a test instead of requiring the test to create it.

For example, Playwright injects the `page` fixture, and our custom fixture uses that page to create `LoginPage`.

### **Q7. Can one fixture depend on another fixture?**

Yes. For example, a `loginPage` fixture can depend on the built-in `page` fixture. Playwright resolves the dependency and manages the setup and teardown order.

## **12. Today's assignment – Solved**

**Assignment:** Create a custom fixture for `LoginPage` and use it in two tests.

| Requirement                 | Solution                    |
| --------------------------- | --------------------------- |
| Create a fixtures folder    | `fixtures/`                 |
| Import Playwright base test | `test as base`              |
| Define fixture type         | `MyFixtures`                |
| Extend Playwright test      | `base.extend<MyFixtures>()` |
| Create LoginPage object     | `new LoginPage(page)`       |
| Inject object into test     | `({ loginPage })`           |
| Test valid credentials      | Successful login test       |
| Test invalid credentials    | Error message assertion     |

The complete working implementation is provided in Sections 6 and 7.

### **Additional challenge**

Create a custom `HomePage` fixture that:

1. Receives the built-in `page` fixture.
2. Creates a `HomePage` object.
3. Provides it using `use()`.
4. Is imported into `home.spec.ts`.
5. Is used to search for a product named `Laptop`.

Try implementing it without copying the `LoginPage` fixture line by line.

## **13. Quick revision notes**

| Concept              | One-line explanation                                         |
| -------------------- | ------------------------------------------------------------ |
| Fixture              | Reusable setup and dependency mechanism                      |
| Built-in fixture     | Provided by Playwright                                       |
| Custom fixture       | Created using `test.extend()`                                |
| `page`               | Browser tab                                                  |
| `context`            | Isolated browser session                                     |
| `browser`            | Browser instance                                             |
| `request`            | API request context                                          |
| `use()`              | Provides fixture value to the test                           |
| Setup                | Code before `use()`                                          |
| Teardown             | Code after `use()`                                           |
| Test scope           | One fixture instance per test                                |
| Worker scope         | One fixture instance per worker                              |
| Auto fixture         | Runs automatically for applicable tests                      |
| Dependency injection | Providing dependencies rather than creating them in the test |

## **14. Mini assessment**

**Test your understanding**

0/5 answered

**1. Which method is used to create custom fixtures?**

test.describe()

test.extend()

test.use()



**2. What does await use(loginPage) do?**

Closes the browser

Provides the fixture to the test

Starts a new worker



**3. What is the default scope for a custom fixture?**

Worker

Test

Global



**4. When does a worker-scoped fixture get reused?**

Across tests in the same worker

Across all machines

Across every Playwright project



**5. Which fixture provides an API request context?**

page

browser

request



Submit answers

## **15. Day 2 completion checklist**

- Understand what fixtures are.
- Understand built-in fixtures.
- Understand test scope and worker scope.
- Understand setup and teardown using `use()`.
- Create `test-fixtures.ts`.
- Create a custom `LoginPage` fixture.
- Use the custom fixture in login tests.
- Understand dependency injection.
- Complete the mini assessment.

**Interview preparation target:** Be able to explain how you use `test.extend()` to inject reusable page objects into test cases, and how Playwright manages fixture setup and teardown.

**Next lesson: Week 8 Day 3 – Hooks, Setup and Teardown, Global Setup.** We'll implement authentication setup and understand how to prepare reusable authenticated test sessions.
