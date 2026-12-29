# **Week 8 – Day 1: Framework Architecture, Page Object Model (POM) and Component Objects**



Week 8 · Day 1

Playwright Framework Architecture



**Today's goal:** Understand how to design a maintainable Playwright automation framework and implement your first reusable `LoginPage` class.

By the end of today's lesson, you should be able to explain:

- What an automation framework is and why we need one.
- What Page Object Model (POM) is.
- How POM separates test logic from page-specific implementation.
- What component objects are and when to use them.
- How to create and use a reusable `LoginPage` class in TypeScript.

## **1. What is an automation framework?**

An automation framework is a structured collection of reusable code, utilities, conventions and configurations used to develop, execute and maintain automated tests.

Think of an e-commerce application with hundreds of test cases:

- Login
- Product search
- Add to cart
- Checkout
- Payment
- Order history
- User profile

If we write all browser interactions directly inside every test, the code becomes difficult to maintain.

### **Without a framework**

Imagine writing this login code in multiple test files:

```typescript
import { test, expect } from '@playwright/test';

test('Customer login', async ({ page }) => {
  await page.goto('https://example.com/login');

  await page.getByLabel('Email').fill('customer@test.com');
  await page.getByLabel('Password').fill('Password123');

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await expect(page).toHaveURL(/dashboard/);
});

test('Admin login', async ({ page }) => {
  await page.goto('https://example.com/login');

  await page.getByLabel('Email').fill('admin@test.com');
  await page.getByLabel('Password').fill('Admin123');

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await expect(page).toHaveURL(/dashboard/);
});
```

**Problems:**

1. Duplicate code across test cases.
2. If the login button locator changes, multiple tests need updates.
3. Test files become lengthy.
4. Reusability is poor.
5. Maintenance becomes difficult as the application grows.

### **With a framework**

We move login-related browser interactions into a reusable class.

```plaintext
                 Playwright Framework
                         |
          +--------------+--------------+
          |              |              |
       Test Files     Page Objects    Utilities
          |              |              |
      login.spec.ts   LoginPage.ts   Assertions
      cart.spec.ts    HomePage.ts    Test Data
      order.spec.ts   CartPage.ts    Helpers
          |              |
          +--------------+
                 |
             Playwright
                 |
          E-commerce App
```

Now tests call reusable methods instead of repeating locators and actions.

## **2. What is Page Object Model (POM)?**

**Definition:** Page Object Model is a design pattern in which each application page is represented by a separate class. That class contains the page's locators and methods representing user actions on that page.

For example:

| Application page | Page Object class |
| ---------------- | ----------------- |
| Login page       | `LoginPage.ts`    |
| Home page        | `HomePage.ts`     |
| Product page     | `ProductPage.ts`  |
| Cart page        | `CartPage.ts`     |
| Checkout page    | `CheckoutPage.ts` |

### **POM architecture**

**Test Layer**

login.spec.ts

Describes what needs to be tested

Calls reusable page methods

**Page Object Layer**

LoginPage.ts

Contains locators and login actions

Interacts with browser elements

**Browser / Application Layer**

Playwright Page API → Login UI

### **Why do we use POM?**

1. **Reusability:** One login method can be used by multiple test cases.
2. **Maintainability:** Change a locator in one place.
3. **Readability:** Test cases focus on business scenarios.
4. **Separation of concerns:** Test logic and UI implementation remain separate.
5. **Scalability:** Easier to add new pages and features.

### **Example: Without POM vs With POM**

Without POM:

```typescript
await page.getByLabel('Email').fill('customer@test.com');
await page.getByLabel('Password').fill('Password123');
await page.getByRole('button', { name: 'Login' }).click();
```

With POM:

```typescript
await loginPage.login(
  'customer@test.com',
  'Password123'
);
```

The test becomes cleaner and easier to understand.

## **3. Practical: Create LoginPage using POM**

Let's implement our first page object.

### **Step 1: Create folder structure**

Inside your Playwright project, create the following structure:

```plaintext
playwright-project/
│
├── tests/
│   └── login.spec.ts
│
├── pages/
│   └── LoginPage.ts
│
├── playwright.config.ts
└── package.json
```

### **Step 2: Create LoginPage.ts**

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

  async enterEmail(email: string) {
    await this.emailInput.fill(email);
  }

  async enterPassword(password: string) {
    await this.passwordInput.fill(password);
  }

  async clickLogin() {
    await this.loginButton.click();
  }

  async login(email: string, password: string) {
    await this.enterEmail(email);
    await this.enterPassword(password);
    await this.clickLogin();
  }
}
```

### **Understand the code**

**1. Import Page and Locator**

```typescript
import { Page, Locator } from '@playwright/test';
```

- `Page`: Represents a browser tab.
- `Locator`: Represents a way to find an element on the page.

**2. Create a class**

```typescript
export class LoginPage {
```

We create a class representing the login page.

**3. Constructor**

```typescript
constructor(page: Page) {
  this.page = page;
}
```

The constructor receives the Playwright `Page` object and stores it for use by the class.

**4. Define locators**

```typescript
readonly emailInput: Locator;
readonly passwordInput: Locator;
```

We define the locators once and reuse them in our methods.

`readonly` prevents reassignment of the locator properties after initialization. It does not make the browser element itself immutable.

**5. Create reusable methods**

```typescript
async login(email: string, password: string) {
  await this.enterEmail(email);
  await this.enterPassword(password);
  await this.clickLogin();
}
```

This method combines three actions into one reusable login operation.

## **4. Step 3: Use LoginPage in a test**

File: `tests/login.spec.ts`

```typescript
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test.describe('Login Tests', () => {

  test('Successful customer login', async ({ page }) => {

    const loginPage = new LoginPage(page);

    await loginPage.navigateToLoginPage();

    await loginPage.login(
      'customer@test.com',
      'Password123'
    );

    await expect(page).toHaveURL(/dashboard/);
  });

  test('Invalid login should show error', async ({ page }) => {

    const loginPage = new LoginPage(page);

    await loginPage.navigateToLoginPage();

    await loginPage.login(
      'wrong@test.com',
      'WrongPassword'
    );

    await expect(loginPage.errorMessage).toBeVisible();
  });

});
```

**Important:** These selectors and URLs are illustrative. Your application must have matching accessible labels, button names and error alerts. The test credentials must be valid test-environment credentials.

Configure your base URL in `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    baseURL: 'https://your-test-application.com',
  },
});
```

Run:

```bash
npx playwright test tests/login.spec.ts
```

### **What happens when the test runs?**

```plaintext
login.spec.ts
     |
     | creates LoginPage(page)
     v
LoginPage.ts
     |
     | navigateToLoginPage()
     | login(email, password)
     v
Playwright Page API
     |
     v
Login UI
     |
     v
Assertion verifies result
```

Notice that the test does not need to know how the email field is located or how the login button is clicked. That responsibility belongs to `LoginPage`.

## **5. What are Component Objects?**

POM represents a complete application page. But modern applications often contain reusable UI components that appear on multiple pages.

Examples:

- Header
- Navigation bar
- Search box
- Shopping cart icon
- Footer
- Product card
- Sidebar
- Date picker

A **Component Object** is a reusable class that represents a specific UI component rather than an entire page.

### **Example: E-commerce header**

Imagine the same header appears on the home page, product page and cart page.

Instead of writing the header locator and actions in three page classes, create one component object.

File: `components/HeaderComponent.ts`

```typescript
import { Page, Locator } from '@playwright/test';

export class HeaderComponent {
  readonly page: Page;
  readonly searchInput: Locator;
  readonly cartButton: Locator;
  readonly accountButton: Locator;

  constructor(page: Page) {
    this.page = page;

    this.searchInput = page.getByPlaceholder(
      'Search products'
    );

    this.cartButton = page.getByRole('link', {
      name: /cart/i
    });

    this.accountButton = page.getByRole('button', {
      name: /account/i
    });
  }

  async searchProduct(productName: string) {
    await this.searchInput.fill(productName);
    await this.searchInput.press('Enter');
  }

  async openCart() {
    await this.cartButton.click();
  }

  async openAccount() {
    await this.accountButton.click();
  }
}
```

A page can use this component:

```typescript
import { Page } from '@playwright/test';
import { HeaderComponent } from '../components/HeaderComponent';

export class HomePage {
  readonly header: HeaderComponent;

  constructor(page: Page) {
    this.header = new HeaderComponent(page);
  }
}
```

Now a test can do:

```typescript
const homePage = new HomePage(page);

await homePage.header.searchProduct('Laptop');
await homePage.header.openCart();
```

### **POM vs Component Object**

| Page Object                    | Component Object                    |
| ------------------------------ | ----------------------------------- |
| Represents a complete page     | Represents a reusable UI section    |
| LoginPage                      | HeaderComponent                     |
| CartPage                       | ProductCardComponent                |
| CheckoutPage                   | AddressFormComponent                |
| Contains page-specific actions | Contains component-specific actions |

**Interview tip:** A component object is especially useful when the same UI element is shared across multiple pages.

## **6. Recommended folder structure**

As your framework grows, organize it into logical layers.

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
│   ├── ProductPage.ts
│   └── CartPage.ts
│
├── components/
│   ├── HeaderComponent.ts
│   ├── FooterComponent.ts
│   └── ProductCardComponent.ts
│
├── fixtures/
│
├── utils/
│
├── test-data/
│
├── playwright.config.ts
└── package.json
```

Today's focus is only on `pages` and `components`. We will add fixtures, utilities, reporting and other framework layers in the coming lessons.

## **7. Common POM mistakes to avoid**

| Mistake                                            | Better approach                                         |
| -------------------------------------------------- | ------------------------------------------------------- |
| Writing all locators in test files                 | Keep page-specific locators in page objects             |
| Repeating login steps everywhere                   | Create reusable login method                            |
| One enormous BasePage with every action            | Keep responsibilities focused                           |
| Putting test assertions everywhere in page objects | Keep business-result assertions in tests when practical |
| Creating a class for every tiny element            | Create component objects for genuinely reusable UI      |
| Hardcoding test data in page methods               | Pass data as method parameters                          |

**Important design principle:** Page objects should expose meaningful user actions, not simply become collections of generic click and fill wrappers. Keep test intent visible in the test layer.

## **8. Interview perspective**

### **Q1. What is an automation framework?**

An automation framework is a structured approach containing reusable components, utilities, configurations and coding standards to develop, execute and maintain automated tests efficiently.

### **Q2. What is Page Object Model?**

POM is a design pattern in which every application page is represented by a separate class containing its locators and reusable user actions. It improves readability, reusability and maintainability.

### **Q3. Why do we use POM in Playwright?**

We use POM to separate test scenarios from page implementation. If a locator changes, we can update it in the corresponding page object instead of modifying multiple test files.

### **Q4. What is the difference between POM and Component Object Model?**

POM represents a complete page, such as LoginPage or CartPage. Component objects represent reusable UI sections, such as Header, SearchBox or ProductCard, which can be shared across multiple pages.

### **Q5. Should assertions be written inside page objects?**

Generally, keep scenario-specific assertions in test files. Page objects should primarily expose actions and locators. However, reusable page-level validation methods can be useful when they represent meaningful page behavior.

### **Q6. Is POM a Playwright feature?**

No. POM is a software design pattern. Playwright provides APIs such as `Page` and `Locator` that help us implement it.

## **9. Today's coding assignment – Solved**

**Task:** Build a reusable login page object and use it in two test cases.

Requirements:

1. Create `LoginPage.ts`.
2. Add email, password and login button locators.
3. Create `navigateToLoginPage()`.
4. Create `login(email, password)`.
5. Write a successful login test.
6. Write an invalid login test.
7. Verify the expected result.

**Solution:** The complete `LoginPage.ts` and `login.spec.ts` implementations above satisfy all seven requirements.

### **Additional practice**

Try adding this method to `LoginPage`:

```typescript
async clearLoginForm() {
  await this.emailInput.clear();
  await this.passwordInput.clear();
}
```

Then add a test that enters credentials, clears the form and verifies both fields are empty:

```typescript
await expect(loginPage.emailInput).toHaveValue('');
await expect(loginPage.passwordInput).toHaveValue('');
```

## **10. Quick revision notes**

| Topic                | Remember                                   |
| -------------------- | ------------------------------------------ |
| Automation framework | Reusable structure for automation          |
| POM                  | One class representing an application page |
| Page Object          | Contains page locators and user actions    |
| Component Object     | Represents a reusable UI section           |
| Constructor          | Receives and stores the Playwright Page    |
| Locator              | Represents a way to locate an element      |
| Reusability          | Avoid duplicate UI interaction code        |
| Maintainability      | Update page implementation in one place    |

## **11. Mini assessment**

**Week 8 Day 1 quiz**

0/4 answered

**1. What does a Page Object class represent?**

A complete application page

A browser engine

A test report



**2. Where should reusable header interactions ideally live?**

Inside every test

In HeaderComponent

Inside playwright.config.ts



**3. What is the main benefit of POM?**

It removes the need for assertions

It separates page implementation from test scenarios

It makes every test run in parallel



**4. Is POM built into Playwright as a special framework feature?**

Yes

No, it is a design pattern

Only in JavaScript



Submit answers

## **12. Day 1 completion checklist**

- Understand automation framework architecture.
- Understand Page Object Model.
- Create `LoginPage.ts`.
- Use `LoginPage` inside `login.spec.ts`.
- Understand Component Objects.
- Explain POM benefits in an interview.
- Complete the mini assessment.

**Interview preparation target:** Be able to explain POM in 60–90 seconds and demonstrate how you would organize LoginPage, HomePage, CartPage and HeaderComponent in a real e-commerce automation framework.

**Next lesson: Week 8 Day 2 – Fixtures, Built-in and Custom Fixtures.** We'll learn how Playwright manages test dependencies and create a reusable custom page fixture.
