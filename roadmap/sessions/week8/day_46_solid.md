# **Week 8 – Day 6: Folder Structure, SOLID Principles and Dependency Injection**



Playwright Framework Architecture

40 min theory + 20 min coding



**Today's goal:** Understand how to design a scalable Playwright automation framework using clean folder structure, SOLID principles and dependency injection.

In previous lessons, we created:

- Page Objects (POM).
- Component Objects.
- Custom fixtures.
- Reusable assertions.
- Utility classes.
- Logging.
- Reporting and debugging configuration.

Today, we will connect these pieces and understand how to design a framework that can be maintained by a large SDET team.

## **1. Why do we need a proper framework architecture?**

Imagine you are automating an e-commerce application.

Initially, you write everything inside one test file:

```typescript
import { test, expect } from '@playwright/test';

test('Complete purchase', async ({ page }) => {

  // Login
  await page.goto('/login');

  await page.getByLabel('Email').fill('user@test.com');
  await page.getByLabel('Password').fill('password123');

  await page.getByRole('button', { name: 'Login' }).click();

  // Search product
  await page.getByPlaceholder('Search').fill('Laptop');

  // Add to cart
  await page.getByRole('button', {
    name: 'Add to cart'
  }).click();

  // Checkout
  await page.getByRole('button', {
    name: 'Checkout'
  }).click();

  // Assertions
  await expect(page.getByText('Order successful')).toBeVisible();

});
```

This works initially, but imagine writing 100 or 500 tests.

### **Problems with this approach**

1. Login logic gets duplicated across tests.
2. If the login locator changes, multiple tests need updates.
3. Tests become lengthy and difficult to understand.
4. Reusable logic is mixed with test scenarios.
5. Debugging becomes difficult.
6. Adding new features becomes expensive.

**Solution:** Separate responsibilities using framework architecture.

## **2. Recommended Playwright framework architecture**

A scalable framework separates tests, pages, components, fixtures, assertions and utilities.

[Defining a framework in Playwright with Typescript for UI Automation](https://images.openai.com/static-rsc-4/ySUtvilzwl-pWTvQmIB0WdfWn-6ZM5UUdwUuOECqidpGSN_Uo2Sn-3qMjDk0k2uSAtmlA3DZ5lvTAlWAQzidhrOWr_bFBb0tTgXA-emJS5aV--O-U-JvFr4IZNyh2BrSIBZHwA1UWcAnaHXf6IlOkeKyHSngYajDnW6i1Pvm-90?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/defining-framework-playwright-typescript-ui-automation-nitin-joshi-agfte?utm_source=chatgpt.com)

### **Framework architecture diagram**

```plaintext
                  PLAYWRIGHT FRAMEWORK
                           |
             +-------------+-------------+
             |                           |
         TEST LAYER                 CONFIGURATION
             |                           |
      Test Scenarios              playwright.config.ts
             |
      Custom Fixtures
             |
      +------+-------+
      |              |
  Page Objects   Assertions
      |
  Components
      |
  Utilities / Services
      |
  Playwright API
      |
  Browser
      |
  Application Under Test
```

### **Responsibilities of each layer**

| Layer        | Responsibility                              |
| ------------ | ------------------------------------------- |
| Tests        | Define test scenarios and validations       |
| Page Objects | Represent application pages                 |
| Components   | Represent reusable UI components            |
| Fixtures     | Create and inject dependencies              |
| Assertions   | Reusable business-level validations         |
| Utilities    | Common helper functions                     |
| Services     | API or business operations                  |
| Config       | Browser, environment and execution settings |
| Reports      | Test execution evidence and results         |

**Important:** This is a logical architecture, not a mandatory fixed structure. A small project may not need every layer.

# **3. SOLID principles in automation framework**

SOLID is a set of five object-oriented design principles.

These principles help us write code that is:

- Maintainable.
- Reusable.
- Flexible.
- Testable.
- Easy to extend.

SOLID stands for:

| Letter | Principle             | Meaning                                                         |
| ------ | --------------------- | --------------------------------------------------------------- |
| S      | Single Responsibility | One class should have one primary responsibility                |
| O      | Open/Closed           | Open for extension, closed for modification                     |
| L      | Liskov Substitution   | Child types should be usable wherever parent types are expected |
| I      | Interface Segregation | Prefer small, focused interfaces                                |
| D      | Dependency Inversion  | Depend on abstractions, not concrete implementations            |

Let's understand each using Playwright and e-commerce examples.

## **3.1 S – Single Responsibility Principle (SRP)**

**Definition:** A class should have one primary responsibility and one reason to change.

### **Bad example – Multiple responsibilities**

Imagine a `LoginPage` class that:

- Opens the login page.
- Enters credentials.
- Clicks login.
- Validates login.
- Generates random email.
- Writes logs.
- Creates test reports.

```typescript
import { Page, expect } from '@playwright/test';

export class LoginPage {

  constructor(private page: Page) {}

  async login(email: string, password: string) {

    await this.page.goto('/login');

    await this.page.getByLabel('Email').fill(email);

    await this.page.getByLabel('Password').fill(password);

    await this.page.getByRole('button', {
      name: 'Login'
    }).click();

    await expect(this.page).toHaveURL(/dashboard/);

    console.log('Login successful');

  }

  generateRandomEmail() {
    return `user${Date.now()}@test.com`;
  }

}
```

**Problem:** The class is handling several unrelated responsibilities.

If we change logging or test-data generation, we need to modify the login page class.

### **Better design**

Separate responsibilities.

**LoginPage.ts**

```typescript
import { Page, Locator } from '@playwright/test';

export class LoginPage {

  private emailInput: Locator;
  private passwordInput: Locator;
  private loginButton: Locator;

  constructor(private page: Page) {

    this.emailInput = page.getByLabel('Email');

    this.passwordInput = page.getByLabel('Password');

    this.loginButton = page.getByRole('button', {
      name: 'Login'
    });

  }

  async navigate() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {

    await this.emailInput.fill(email);

    await this.passwordInput.fill(password);

    await this.loginButton.click();

  }

}
```

**LoginAssertions.ts**

```typescript
import { expect, Page } from '@playwright/test';

export class LoginAssertions {

  constructor(private page: Page) {}

  async verifySuccessfulLogin() {
    await expect(this.page).toHaveURL(/dashboard/);
  }

}
```

**TestData.ts**

```typescript
export class TestData {

  static generateEmail(): string {
    return `user${Date.now()}@test.com`;
  }

}
```

Now each class has a focused responsibility.

```plaintext
LoginPage
   |
   +-- Login interactions

LoginAssertions
   |
   +-- Login validations

TestData
   |
   +-- Test data generation
```

**Interview answer:** SRP means a class should have one primary responsibility. In my Playwright framework, I keep page interactions in page objects, reusable validations in assertion classes and test-data generation in utility classes.

## **3.2 O – Open/Closed Principle (OCP)**

**Definition:** Software entities should be open for extension but closed for modification.

In simple words:

We should be able to add new functionality without repeatedly changing existing stable code.

### **Example – Payment methods**

Imagine our e-commerce application supports:

- Credit card.
- UPI.
- PayPal.

### **Bad design**

```typescript
class PaymentService {

  async pay(method: string, amount: number) {

    if (method === 'card') {
      console.log(`Paying ${amount} using card`);
    }

    else if (method === 'upi') {
      console.log(`Paying ${amount} using UPI`);
    }

    else if (method === 'paypal') {
      console.log(`Paying ${amount} using PayPal`);
    }

  }

}
```

**Problem:**

Whenever we introduce a new payment method, we must modify the existing class.

As payment methods increase, the conditional logic grows.

### **Better design – Use an interface**

**PaymentMethod.ts**

```typescript
export interface PaymentMethod {
  pay(amount: number): Promise<void>;
}
```

**CardPayment.ts**

```typescript
import { PaymentMethod } from './PaymentMethod';

export class CardPayment implements PaymentMethod {

  async pay(amount: number): Promise<void> {
    console.log(`Paying ${amount} using credit card`);
  }

}
```

**UPIPayment.ts**

```typescript
import { PaymentMethod } from './PaymentMethod';

export class UPIPayment implements PaymentMethod {

  async pay(amount: number): Promise<void> {
    console.log(`Paying ${amount} using UPI`);
  }

}
```

**PayPalPayment.ts**

```typescript
import { PaymentMethod } from './PaymentMethod';

export class PayPalPayment implements PaymentMethod {

  async pay(amount: number): Promise<void> {
    console.log(`Paying ${amount} using PayPal`);
  }

}
```

**PaymentService.ts**

```typescript
import { PaymentMethod } from './PaymentMethod';

export class PaymentService {

  constructor(private paymentMethod: PaymentMethod) {}

  async makePayment(amount: number) {
    await this.paymentMethod.pay(amount);
  }

}
```

Usage:

```typescript
import { PaymentService } from './PaymentService';
import { CardPayment } from './CardPayment';

const payment = new PaymentService(new CardPayment());

await payment.makePayment(5000);
```

To add another payment method, create another class implementing `PaymentMethod`.

No need to modify `PaymentService`.

**Interview answer:** OCP means we should extend functionality without modifying existing stable code. For example, I use a common payment interface and implement separate payment classes for card, UPI and PayPal.

## **3.3 L – Liskov Substitution Principle (LSP)**

**Definition:** An object of a child class should be usable wherever its parent type is expected without breaking expected behavior.

Let's understand this with a payment example.

Suppose all payment methods implement:

```typescript
interface PaymentMethod {
  pay(amount: number): Promise<void>;
}
```

Every implementation should honor the contract:

- Accept the payment amount.
- Process or report payment failure appropriately.
- Not silently skip the payment.
- Not unexpectedly violate the method's expected behavior.

### **Bad example**

```typescript
interface PaymentMethod {
  pay(amount: number): Promise<void>;
}

class CardPayment implements PaymentMethod {

  async pay(amount: number) {
    console.log(`Card payment: ${amount}`);
  }

}

class UnsupportedPayment implements PaymentMethod {

  async pay(amount: number) {
    throw new Error('Payment is not supported');
  }

}
```

The second class technically implements the interface, but it cannot perform the payment.

If the application treats it as a supported payment method, it violates the expected contract.

### **Better design**

If a method is not supported, don't register it as an available payment implementation.

Alternatively, model support explicitly:

```typescript
interface PaymentMethod {
  pay(amount: number): Promise<void>;
}

class UpiPayment implements PaymentMethod {

  async pay(amount: number): Promise<void> {
    console.log(`UPI payment: ${amount}`);
  }

}

class CardPayment implements PaymentMethod {

  async pay(amount: number): Promise<void> {
    console.log(`Card payment: ${amount}`);
  }

}
```

Both classes honor the same contract.

### **Playwright framework example**

Suppose you have different page objects that implement a common contract:

```typescript
interface NavigablePage {
  navigate(): Promise<void>;
}
```

```typescript
class LoginPage implements NavigablePage {

  async navigate() {
    // Navigate to login page
  }

}

class CheckoutPage implements NavigablePage {

  async navigate() {
    // Navigate to checkout page
  }

}
```

Both can be used wherever a `NavigablePage` is expected.

**Interview answer:** LSP means derived implementations should honor the behavior expected from their base contract. In automation, different page objects or service implementations should be interchangeable without breaking tests that depend on their common interface.

## **3.4 I – Interface Segregation Principle (ISP)**

**Definition:** A class should not be forced to implement methods it does not need.

In simple words:

Prefer smaller, focused interfaces instead of one large interface.

### **Bad example**

Imagine one interface for all application pages:

```typescript
interface ApplicationPage {

  login(): Promise<void>;

  searchProduct(): Promise<void>;

  addToCart(): Promise<void>;

  makePayment(): Promise<void>;

  downloadInvoice(): Promise<void>;

}
```

Now imagine a `LoginPage` class.

It only needs login functionality, but the interface forces it to implement payment, cart and invoice methods too.

This creates unnecessary dependencies.

### **Better design**

Split the interface:

```typescript
interface LoginActions {
  login(email: string, password: string): Promise<void>;
}

interface SearchActions {
  searchProduct(product: string): Promise<void>;
}

interface CartActions {
  addToCart(): Promise<void>;
}

interface PaymentActions {
  makePayment(amount: number): Promise<void>;
}
```

Now classes implement only what they need.

```typescript
class LoginPage implements LoginActions {

  async login(email: string, password: string) {
    console.log('Login:', email);
  }

}

class CheckoutPage implements PaymentActions {

  async makePayment(amount: number) {
    console.log('Payment:', amount);
  }

}
```

**Interview answer:** ISP means we should create smaller and focused interfaces. In my framework, I avoid one large interface containing unrelated page or service methods. Each class implements only the behavior it requires.

## **3.5 D – Dependency Inversion Principle (DIP)**

Very important

**Definition:** High-level modules should not depend directly on low-level modules. Both should depend on abstractions.

In simple words:

Instead of tightly coupling a class to a particular implementation, depend on an interface or abstraction.

### **Bad example**

```typescript
class CardPayment {
  async pay(amount: number) {
    console.log(`Card payment: ${amount}`);
  }
}

class CheckoutService {

  private payment = new CardPayment();

  async checkout(amount: number) {
    await this.payment.pay(amount);
  }

}
```

**Problem:**

`CheckoutService` directly creates and depends on `CardPayment`.

If we want UPI payment, we need to change `CheckoutService`.

### **Better design**

```typescript
interface PaymentMethod {
  pay(amount: number): Promise<void>;
}

class CardPayment implements PaymentMethod {

  async pay(amount: number) {
    console.log(`Card payment: ${amount}`);
  }

}

class UPIPayment implements PaymentMethod {

  async pay(amount: number) {
    console.log(`UPI payment: ${amount}`);
  }

}

class CheckoutService {

  constructor(private payment: PaymentMethod) {}

  async checkout(amount: number) {
    await this.payment.pay(amount);
  }

}
```

Now we inject the payment dependency:

```typescript
const cardCheckout = new CheckoutService(new CardPayment());

await cardCheckout.checkout(5000);

const upiCheckout = new CheckoutService(new UPIPayment());

await upiCheckout.checkout(5000);
```

Expected output:

```plaintext
Card payment: 5000
UPI payment: 5000
```

The `CheckoutService` doesn't need to know which payment implementation is being used.

**Interview answer:** DIP means high-level business logic should depend on abstractions rather than concrete implementations. We can inject the required dependency instead of creating it directly inside the class.

# **4. Dependency Injection in Playwright**

Now let's connect DIP to our actual Playwright framework.

### **What is dependency injection?**

Dependency Injection (DI) is a technique in which an object receives the dependencies it needs from outside instead of creating those dependencies itself.

Consider this example:

```typescript
import { Page } from '@playwright/test';

class LoginPage {

  constructor(private page: Page) {}

}
```

Here, `LoginPage` needs a Playwright `Page` object.

We inject that dependency through the constructor.

```typescript
const loginPage = new LoginPage(page);
```

The `LoginPage` class does not create its own browser or page.

### **Without dependency injection**

```typescript
import { chromium, Page } from '@playwright/test';

class LoginPage {

  private page!: Page;

  async initialize() {

    const browser = await chromium.launch();

    const context = await browser.newContext();

    this.page = await context.newPage();

  }

}
```

Problems:

- Page object controls browser creation.
- Difficult to reuse the existing test page.
- More complex cleanup.
- Difficult to inject different test environments.
- Harder to isolate tests.

### **With dependency injection**

```typescript
import { Page } from '@playwright/test';

export class LoginPage {

  constructor(private page: Page) {}

  async navigate() {
    await this.page.goto('/login');
  }

}
```

The test or fixture provides the `Page`.

```typescript
test('Login test', async ({ page }) => {

  const loginPage = new LoginPage(page);

  await loginPage.navigate();

});
```

Playwright manages the lifecycle of its built-in `page` fixture.

**Key takeaway:** The page object uses the injected `Page`; it doesn't create or own the browser lifecycle.

# **5. Custom fixtures as Dependency Injection**

Playwright fixtures provide a convenient dependency injection mechanism.

Let's create a fixture that injects our page objects into tests.

### **Step 1: Create LoginPage**

File: `pages/LoginPage.ts`

```typescript
import { Page, Locator } from '@playwright/test';

export class LoginPage {

  private emailInput: Locator;
  private passwordInput: Locator;
  private loginButton: Locator;

  constructor(private page: Page) {

    this.emailInput = page.getByLabel('Email');

    this.passwordInput = page.getByLabel('Password');

    this.loginButton = page.getByRole('button', {
      name: 'Login'
    });

  }

  async navigate() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {

    await this.emailInput.fill(email);

    await this.passwordInput.fill(password);

    await this.loginButton.click();

  }

}
```

### **Step 2: Create HomePage**

File: `pages/HomePage.ts`

```typescript
import { Page, Locator } from '@playwright/test';

export class HomePage {

  private heading: Locator;

  constructor(private page: Page) {

    this.heading = page.getByRole('heading', {
      name: 'Dashboard'
    });

  }

  async getHeading() {
    return this.heading;
  }

}
```

### **Step 3: Create custom fixture**

File: `fixtures/test-fixtures.ts`

```typescript
import { test as base } from '@playwright/test';

import { LoginPage } from '../pages/LoginPage';

import { HomePage } from '../pages/HomePage';

type Fixtures = {
  loginPage: LoginPage;
  homePage: HomePage;
};

export const test = base.extend<Fixtures>({

  loginPage: async ({ page }, use) => {

    const loginPage = new LoginPage(page);

    await use(loginPage);

  },

  homePage: async ({ page }, use) => {

    const homePage = new HomePage(page);

    await use(homePage);

  }

});

export { expect } from '@playwright/test';
```

### **Step 4: Use the fixtures in the test**

File: `tests/login.spec.ts`

```typescript
import { test, expect } from '../fixtures/test-fixtures';

test('User should login successfully', async ({
  loginPage,
  homePage
}) => {

  await loginPage.navigate();

  await loginPage.login(
    'user@example.com',
    'Password123'
  );

  await expect(
    await homePage.getHeading()
  ).toBeVisible();

});
```

### **What happens internally?**

```plaintext
             Playwright Test Runner
                      |
                      |
               Creates Page
                      |
                      |
              Custom Fixture
                      |
             +--------+--------+
             |                 |
          LoginPage         HomePage
             |                 |
             +--------+--------+
                      |
                 Test Method
                      |
                Test Execution
```

The fixture:

1. Receives the built-in `page`.
2. Creates the required page objects.
3. Injects them into the test.
4. Makes their lifecycle available through the test.

**Important:** Fixtures are lazy. Playwright initializes only the fixtures required by a test and their dependencies.

# **6. Refactoring a test using SOLID and DI**

Let's compare a poorly structured test with a clean framework test.

### **Before refactoring**

```typescript
test('Purchase product', async ({ page }) => {

  await page.goto('/login');

  await page.getByLabel('Email').fill('user@test.com');

  await page.getByLabel('Password').fill('password123');

  await page.getByRole('button', { name: 'Login' }).click();

  await page.getByPlaceholder('Search').fill('Laptop');

  await page.getByRole('button', {
    name: 'Search'
  }).click();

  await page.getByRole('button', {
    name: 'Add to cart'
  }).click();

  await page.getByRole('button', {
    name: 'Checkout'
  }).click();

  await expect(
    page.getByText('Order successful')
  ).toBeVisible();

});
```

### **After refactoring**

We organize the responsibilities:

```plaintext
tests/
   checkout.spec.ts

pages/
   LoginPage.ts
   SearchPage.ts
   CartPage.ts

fixtures/
   test-fixtures.ts

assertions/
   CheckoutAssertions.ts

utils/
   Logger.ts
   TestData.ts
```

Test file:

```typescript
import { test } from '../fixtures/test-fixtures';

test('Purchase product', async ({
  loginPage,
  searchPage,
  cartPage,
  checkoutAssertions
}) => {

  await loginPage.navigate();

  await loginPage.login(
    'user@test.com',
    'password123'
  );

  await searchPage.searchProduct('Laptop');

  await searchPage.addFirstProductToCart();

  await cartPage.openCart();

  await cartPage.checkout();

  await checkoutAssertions.verifyOrderSuccessful();

});
```

*Note:* The additional fixtures and page objects in this final example represent the next natural extensions of the fixture pattern. They must be implemented and registered in your project before this exact test can run.

### **Why is this better?**

| Before                | After                       |
| --------------------- | --------------------------- |
| All logic in test     | Responsibilities separated  |
| Repeated locators     | Centralized in page objects |
| Difficult maintenance | Easier maintenance          |
| Hard to reuse         | Reusable methods            |
| Difficult to extend   | Easier to extend            |
| Direct dependencies   | Injected dependencies       |

# **7. Final recommended framework folder structure**

After Week 8, this is the structure I recommend for our learning e-commerce project.

```plaintext
playwright-framework/
│
├── tests/
│   ├── login.spec.ts
│   ├── product.spec.ts
│   ├── cart.spec.ts
│   └── checkout.spec.ts
│
├── pages/
│   ├── LoginPage.ts
│   ├── HomePage.ts
│   ├── SearchPage.ts
│   ├── CartPage.ts
│   └── CheckoutPage.ts
│
├── components/
│   ├── HeaderComponent.ts
│   ├── ProductCardComponent.ts
│   └── NavigationComponent.ts
│
├── fixtures/
│   └── test-fixtures.ts
│
├── assertions/
│   ├── LoginAssertions.ts
│   ├── CartAssertions.ts
│   └── CheckoutAssertions.ts
│
├── utils/
│   ├── Logger.ts
│   ├── TestData.ts
│   └── DateUtils.ts
│
├── services/
│   ├── UserService.ts
│   └── ProductService.ts
│
├── test-data/
│   ├── users.json
│   └── products.json
│
├── playwright/
│   └── .auth/
│
├── playwright.config.ts
│
├── package.json
│
└── tsconfig.json
```

### **Folder responsibilities**

| Folder             | Purpose                          |
| ------------------ | -------------------------------- |
| `tests`            | Test scenarios                   |
| `pages`            | Page interactions                |
| `components`       | Reusable UI components           |
| `fixtures`         | Dependency injection and setup   |
| `assertions`       | Reusable business validations    |
| `utils`            | Common helper methods            |
| `services`         | API and service-layer operations |
| `test-data`        | Test data                        |
| `playwright/.auth` | Authentication state files       |

You do not need to create every folder immediately. Add layers when the project has a genuine need for them.

# **8. Interview questions and answers**

### **Q1. What is SOLID?**

SOLID is a set of five object-oriented design principles that help us create maintainable, flexible and reusable software.

### **Q2. Explain SRP with a Playwright example.**

SRP means a class should have one primary responsibility. In my framework, page objects handle UI interactions, assertion classes handle reusable validations and utility classes handle common operations.

### **Q3. What is the Open/Closed Principle?**

It means software should be open for extension but closed for modification. For example, I can introduce a new payment implementation by implementing an existing payment interface instead of modifying the payment service.

### **Q4. What is LSP?**

LSP means implementations should be interchangeable wherever their base contract is expected without breaking the expected behavior.

### **Q5. What is ISP?**

ISP means classes should not be forced to implement methods they do not need. We should create smaller and focused interfaces.

### **Q6. What is DIP?**

DIP means high-level modules should depend on abstractions rather than concrete implementations.

### **Q7. What is dependency injection?**

Dependency injection is a design technique in which required dependencies are provided externally instead of being created inside a class.

### **Q8. How does Playwright support dependency injection?**

Playwright provides built-in and custom fixtures. Fixtures inject objects such as `page`, `context`, API request clients and custom page objects into tests.

### **Q9. What is the difference between POM and fixtures?**

| POM                                 | Fixtures                                       |
| ----------------------------------- | ---------------------------------------------- |
| Organizes page interactions         | Provides dependencies                          |
| Contains locators and page methods  | Creates and supplies page objects              |
| Improves page-level maintainability | Improves setup, reuse and lifecycle management |

### **Q10. How do you design a scalable Playwright framework?**

I separate test scenarios, page objects, reusable components, fixtures, assertions, utilities and service classes. I use TypeScript for type safety, dependency injection for loose coupling, SOLID principles for maintainability and CI/CD reporting for execution visibility.

# **9. Coding and revision – Refactor test code**

Today's 20-minute practical

### **Assignment**

Consider this code:

```typescript
import { test, expect } from '@playwright/test';

test('Login and verify dashboard', async ({ page }) => {

  await page.goto('/login');

  await page.getByLabel('Email').fill('admin@test.com');

  await page.getByLabel('Password').fill('Admin123');

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await expect(page).toHaveURL(/dashboard/);

  console.log('Login successful');

});
```

Refactor this code using:

1. Page Object Model.
2. Separate assertion class.
3. Logger utility.
4. Custom fixture.
5. Dependency injection.

### **Complete solution**

**Step 1 – LoginPage.ts**

```typescript
import { Page, Locator } from '@playwright/test';

export class LoginPage {

  private email: Locator;
  private password: Locator;
  private loginButton: Locator;

  constructor(private page: Page) {

    this.email = page.getByLabel('Email');

    this.password = page.getByLabel('Password');

    this.loginButton = page.getByRole('button', {
      name: 'Login'
    });

  }

  async navigate() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {

    await this.email.fill(email);

    await this.password.fill(password);

    await this.loginButton.click();

  }

}
```

**Step 2 – LoginAssertions.ts**

```typescript
import { Page, expect } from '@playwright/test';

export class LoginAssertions {

  constructor(private page: Page) {}

  async verifyDashboard() {

    await expect(this.page).toHaveURL(/dashboard/);

  }

}
```

**Step 3 – Logger.ts**

```typescript
export class Logger {

  static info(message: string) {

    console.log(`[INFO] ${message}`);

  }

  static error(message: string) {

    console.error(`[ERROR] ${message}`);

  }

}
```

**Step 4 – test-fixtures.ts**

```typescript
import { test as base } from '@playwright/test';

import { LoginPage } from '../pages/LoginPage';

import { LoginAssertions } from '../assertions/LoginAssertions';

type Fixtures = {
  loginPage: LoginPage;
  loginAssertions: LoginAssertions;
};

export const test = base.extend<Fixtures>({

  loginPage: async ({ page }, use) => {

    await use(new LoginPage(page));

  },

  loginAssertions: async ({ page }, use) => {

    await use(new LoginAssertions(page));

  }

});

export { expect } from '@playwright/test';
```

**Step 5 – login.spec.ts**

```typescript
import { test } from '../fixtures/test-fixtures';

import { Logger } from '../utils/Logger';

test('Login and verify dashboard', async ({
  loginPage,
  loginAssertions
}) => {

  Logger.info('Starting login test');

  await loginPage.navigate();

  await loginPage.login(
    'admin@test.com',
    'Admin123'
  );

  await loginAssertions.verifyDashboard();

  Logger.info('Login test completed successfully');

});
```

### **What did we achieve?**

Refactoring complete

- Removed UI locators from the test.
- Created a reusable LoginPage.
- Separated assertions.
- Centralized logging.
- Used fixtures to inject dependencies.
- Made the test easier to read and maintain.

The application must expose the specified login and dashboard behavior for this example to pass; these are illustrative selectors and test credentials.

# **10. Quick revision notes**

| Principle | Simple meaning                       | Example                                  |
| --------- | ------------------------------------ | ---------------------------------------- |
| SRP       | One primary responsibility           | LoginPage handles login interactions     |
| OCP       | Extend without changing stable code  | Add UPI payment implementation           |
| LSP       | Implementations honor their contract | Card and UPI both satisfy PaymentMethod  |
| ISP       | Small, focused interfaces            | Separate LoginActions and PaymentActions |
| DIP       | Depend on abstractions               | CheckoutService depends on PaymentMethod |
| DI        | Inject dependencies externally       | Pass Page into LoginPage                 |
| POM       | Page interactions in page classes    | LoginPage, CartPage                      |
| Fixtures  | Setup and dependency management      | Inject LoginPage into tests              |

### **Remember these distinctions**

- **SOLID** = principles for designing maintainable code.
- **POM** = design pattern for organizing UI interactions.
- **Dependency Injection** = technique for supplying dependencies.
- **Fixtures** = Playwright mechanism for setup, teardown and dependency injection.

# **11. Mini assessment**

**Week 8 Day 6 quiz**

0/5 answered

**1. Which SOLID principle says a class should have one primary responsibility?**

OCP

SRP

DIP

LSP

**2. Which principle helps add a new payment method without modifying the existing payment service?**

ISP

LSP

OCP

SRP

**3. What does dependency injection mean?**

Creating dependencies inside every class

Providing dependencies from outside

Removing all dependencies

Using only static methods

**4. What is the main purpose of Playwright fixtures?**

Only to generate reports

Only to locate elements

Setup, teardown and dependency provision

Only to run browsers

**5. Where should login UI locators generally live in a POM framework?**

Test file

Logger

LoginPage

playwright.config.ts

Submit answers

## **12. Day 6 completion checklist**

- Understand the recommended framework architecture.
- Understand all five SOLID principles.
- Explain SRP, OCP, LSP, ISP and DIP with examples.
- Understand dependency injection.
- Understand how Playwright fixtures support DI.
- Refactor a test using POM.
- Separate page interactions, assertions and utilities.
- Explain the framework architecture in an interview.

## **What comes next?**

**Week 8 Day 7 – Assessment: Framework Architecture Review and Interview Explanation**

We will review the complete framework built during Week 8, assess its architecture, identify design improvements and practise explaining the framework confidently in an SDET interview.
