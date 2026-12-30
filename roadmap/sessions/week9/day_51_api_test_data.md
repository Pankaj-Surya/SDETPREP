# **Week 9 – Day 5: API-Based Test Data Creation and Cleanup**

**Today's goal:** Learn how to create test data through APIs before executing UI tests, use that data in Playwright, and clean it up after execution.

This is one of the most important practical skills for an SDET working in product-based companies.

Imagine you need to test an e-commerce checkout workflow.

Before testing checkout, you need:

- A registered user.
- A valid shipping address.
- Products available in inventory.
- A shopping cart with products.

Should you create all this data manually through the UI every time?

**No.** A better approach is to create the required data using APIs, then use the UI to test the actual business workflow.

## **1. Today's learning schedule**

| Time        | Topic                                             |
| ----------- | ------------------------------------------------- |
| 11:00–11:10 | API-based test data creation and cleanup          |
| 11:10–11:25 | Playwright API implementation                     |
| 11:25–11:40 | Real-world SDET scenarios and interview questions |
| 11:40–12:00 | Practical assignment and revision                 |

## **2. Why create test data through APIs?**

Consider this test scenario:

**Verify that a registered customer can successfully purchase a product.**

A traditional UI-based approach:

```plaintext
Open application
    |
    v
Register user
    |
    v
Login
    |
    v
Search product
    |
    v
Add product to cart
    |
    v
Enter shipping address
    |
    v
Checkout
    |
    v
Verify order
```

The problem is that most of the test execution time is spent creating prerequisite data.

But your actual test objective is to verify checkout.

A better approach:

```plaintext
        API
         |
         v
    Create User
         |
         v
    Create Cart
         |
         v
    Add Product
         |
         v
  Prepare Test Data
         |
         v
    Open Browser
         |
         v
   Login / Checkout
         |
         v
  Verify UI Behaviour
         |
         v
   API Cleanup
```

This is called **API-based test data setup**.

### **Benefits**

1. Faster test execution.
2. Less dependency on UI registration workflows.
3. Easier test-data preparation.
4. More reliable test setup.
5. Better separation between setup and actual test validation.
6. Easier preparation of complex scenarios.

**Important:** If registration itself is the feature under test, test registration through the UI or API as appropriate. Don't bypass the functionality you are supposed to validate.

## **3. What is Playwright APIRequestContext?**

Playwright provides an API testing capability through `APIRequestContext`.

It allows us to:

- Send GET requests.
- Send POST requests.
- Send PUT and PATCH requests.
- Send DELETE requests.
- Validate API responses.
- Create and delete test data.
- Interact with backend services without opening a browser.

Example:

```typescript
import { request, expect } from '@playwright/test';

const apiContext = await request.newContext();

const response = await apiContext.post(
  'https://api.example.com/users',
  {
    data: {
      name: 'Rahul',
      email: 'rahul@example.com'
    }
  }
);

expect(response.status()).toBe(201);

await apiContext.dispose();
```

Here:

| Method                 | Responsibility                 |
| ---------------------- | ------------------------------ |
| `request.newContext()` | Creates an API request context |
| `post()`               | Sends a POST request           |
| `data`                 | Sends the request body         |
| `status()`             | Reads HTTP status              |
| `dispose()`            | Releases API context resources |

The URL and response code are illustrative. Your application API may use different endpoints and status codes.

## **4. API test data creation flow**

Let's use our continuous e-commerce example.

We want to create a user through an API before opening the browser.

**Playwright test starts**

**POST /users**

Create a test user

**API returns user ID**

Store created resource identifier

**Execute UI test**

Use created account in browser

**DELETE /users/{id}**

Clean up created test data

## **5. Practical implementation – Create a user using API**

### **Step 1: Project structure**

```plaintext
automation-framework/
│
├── config/
│   └── env.ts
│
├── test-data/
│   └── user.factory.ts
│
├── services/
│   └── user-api.service.ts
│
├── tests/
│   └── checkout.spec.ts
│
├── playwright.config.ts
└── package.json
```

We are introducing a `services` folder.

**What is a service class?**

A service class contains reusable API operations related to a particular backend resource.

For example:

- `UserApiService`
- `ProductApiService`
- `OrderApiService`
- `PaymentApiService`

It separates API communication from test logic.

### **Step 2: Create test data**

`test-data/user.factory.ts`

```typescript
import { faker } from '@faker-js/faker';

export interface User {
  name: string;
  email: string;
  password: string;
}

export function createUser(): User {
  return {
    name: faker.person.fullName(),
    email: `user_${faker.string.uuid()}@example.com`,
    password: 'Test@12345'
  };
}
```

This generates unique user data for every test execution.

### **Step 3: Create the API service**

`services/user-api.service.ts`

```typescript
import {
  APIRequestContext,
  expect
} from '@playwright/test';

import { User } from '../test-data/user.factory';

interface CreatedUser {
  id: string;
  name: string;
  email: string;
}

export class UserApiService {
  constructor(
    private request: APIRequestContext
  ) {}

  async createUser(user: User): Promise<CreatedUser> {
    const response = await this.request.post('/users', {
      data: user
    });

    expect(
      response.status(),
      'User creation should return HTTP 201'
    ).toBe(201);

    const createdUser = await response.json() as CreatedUser;

    expect(createdUser.id).toBeTruthy();
    expect(createdUser.email).toBe(user.email);

    return createdUser;
  }

  async deleteUser(userId: string): Promise<void> {
    const response = await this.request.delete(
      `/users/${encodeURIComponent(userId)}`
    );

    expect(
      response.status(),
      'User deletion should succeed'
    ).toBe(204);
  }
}
```

**Understand the important parts:**

- Constructor receives the API request context.
- `createUser()` sends a POST request.
- Response status is validated.
- Created user ID is returned.
- `deleteUser()` removes the created user.
- `expect()` ensures that setup and cleanup failures are detected.

The endpoint paths and status codes are illustrative. Adjust them to your backend API contract.

### **Step 4: Configure the API base URL**

We can extend our existing `playwright.config.ts` from Week 9 Day 2.

```typescript
import 'dotenv/config';

import { defineConfig } from '@playwright/test';
import { getEnvironmentConfig } from './config/env';

const env = getEnvironmentConfig();

export default defineConfig({
  testDir: './tests',

  use: {
    baseURL: env.baseURL,
    trace: 'on-first-retry'
  },

  reporter: [
    ['list'],
    ['html', { open: 'never' }]
  ]
});
```

For API calls, we can use a separate request context with the API base URL.

### **Step 5: Write a test using API setup and UI validation**

`tests/checkout.spec.ts`

```typescript
import {
  test,
  expect,
  request
} from '@playwright/test';

import { getEnvironmentConfig } from '../config/env';
import { createUser } from '../test-data/user.factory';
import { UserApiService } from '../services/user-api.service';

test('Registered user can access checkout', async ({ page }) => {

  const env = getEnvironmentConfig();

  const apiContext = await request.newContext({
    baseURL: env.apiURL
  });

  const userApi = new UserApiService(apiContext);

  let userId: string | undefined;

  try {
    // 1. Generate unique test data
    const user = createUser();

    // 2. Create user through API
    const createdUser = await userApi.createUser(user);

    userId = createdUser.id;

    // 3. Open application
    await page.goto('/login');

    // 4. Login through UI
    await page.getByLabel('Email').fill(user.email);

    await page.getByLabel('Password').fill(user.password);

    await page.getByRole('button', {
      name: 'Login'
    }).click();

    // 5. Validate login
    await expect(page).toHaveURL(/dashboard/);

    // 6. Navigate to checkout
    await page.getByRole('link', {
      name: 'Checkout'
    }).click();

    await expect(
      page.getByRole('heading', { name: 'Checkout' })
    ).toBeVisible();

  } finally {

    // 7. Cleanup test data
    if (userId) {
      await userApi.deleteUser(userId);
    }

    // 8. Dispose API context
    await apiContext.dispose();
  }
});
```

### **Why do we use&#x20;**`try...finally`**?**

This is a very important concept.

Suppose the UI test fails during login.

Without proper cleanup, the user created through the API may remain in the database.

With `finally`, cleanup is attempted even when an earlier operation throws an error.

Important interview concept

**However:** If cleanup itself fails, it can also affect the test result. In production frameworks, we should capture cleanup failures clearly and avoid hiding the original test failure.

Also, the example assumes the API-created user can immediately log in through the UI. Some systems require email verification, account activation or a separate authentication setup. In that case, use an approved test-only API or setup mechanism.

## **6. API authentication – How to handle secured APIs?**

In real applications, APIs may require authentication.

For example:

```http
POST /api/users
Authorization: Bearer <access-token>
Content-Type: application/json
```

We can pass headers while creating the API context.

```typescript
const apiContext = await request.newContext({
  baseURL: env.apiURL,

  extraHTTPHeaders: {
    Authorization: `Bearer ${process.env.API_TOKEN}`
  }
});
```

The token should come from an environment variable or protected CI/CD secret.

Never hardcode actual tokens.

### **Important distinction**

Playwright has two common ways to create API request contexts:

| Approach                   | Description                                |
| -------------------------- | ------------------------------------------ |
| `request.newContext()`     | Creates an independent API request context |
| Built-in `request` fixture | Provides a test-scoped API request context |

The independent context is useful when we want separate API authentication or lifecycle management.

The built-in fixture is convenient when the test does not need a separately configured context.

## **7. Alternative: Use Playwright's built-in&#x20;**`request`**&#x20;fixture**

We can simplify the previous test by using the built-in fixture.

```typescript
import { test, expect } from '@playwright/test';
import { createUser } from '../test-data/user.factory';

test('Create user through API', async ({ request }) => {

  const user = createUser();

  const response = await request.post('/users', {
    data: user
  });

  expect(response.status()).toBe(201);

  const responseBody = await response.json();

  expect(responseBody.email).toBe(user.email);
});
```

If `baseURL` is configured in `playwright.config.ts`, relative API URLs can be used.

**Interview point:** I use the built-in request fixture for straightforward API tests and an independent `APIRequestContext` when I need separate configuration, authentication or lifecycle control.

## **8. API data cleanup strategies**

Creating test data is only half the job.

We must also consider what happens to the data after test execution.

Imagine running 1,000 order tests every day.

Without cleanup, your test database may contain thousands of unnecessary users and orders.

### **Common cleanup strategies**

| Strategy               | Explanation                            | Example                 |
| ---------------------- | -------------------------------------- | ----------------------- |
| API DELETE             | Delete data through an API             | Delete test user        |
| Database cleanup       | Remove test records directly from DB   | Delete test order       |
| Teardown fixture       | Automatically clean data after a test  | Playwright fixture      |
| Scheduled cleanup      | Remove old test records periodically   | Nightly cleanup job     |
| Disposable environment | Reset test environment after execution | Temporary test database |

### **Which strategy should we prefer?**

For most UI automation frameworks:

1. Prefer supported API cleanup.
2. Use database cleanup only when authorized and appropriately isolated.
3. Use fixtures to manage setup and teardown.
4. Use scheduled cleanup as a backup, not as a replacement for proper test cleanup.

Never run destructive cleanup against production or shared data without explicit controls.

## **9. Better framework design – Use fixtures for setup and cleanup**

In the previous example, we wrote setup and cleanup inside the test.

For a larger framework, we can move this responsibility into a custom fixture.

This is especially useful when many tests require a registered user.

### **Step 1: Create a fixture**

`fixtures/user.fixture.ts`

```typescript
import {
  test as base,
  expect,
  request
} from '@playwright/test';

import { getEnvironmentConfig } from '../config/env';
import { createUser, User } from '../test-data/user.factory';
import { UserApiService } from '../services/user-api.service';

interface UserFixtures {
  registeredUser: User;
}

export const test = base.extend<UserFixtures>({
  registeredUser: async ({}, use) => {

    const env = getEnvironmentConfig();

    const apiContext = await request.newContext({
      baseURL: env.apiURL
    });

    const userApi = new UserApiService(apiContext);

    const user = createUser();

    let userId: string | undefined;

    try {
      const createdUser = await userApi.createUser(user);

      userId = createdUser.id;

      await use(user);

    } finally {

      if (userId) {
        await userApi.deleteUser(userId);
      }

      await apiContext.dispose();
    }
  }
});

export { expect };
```

### **Step 2: Use the fixture in the test**

`tests/checkout.spec.ts`

```typescript
import { test, expect } from '../fixtures/user.fixture';

test('Registered user can access checkout', async ({
  page,
  registeredUser
}) => {

  await page.goto('/login');

  await page.getByLabel('Email').fill(registeredUser.email);

  await page.getByLabel('Password').fill(registeredUser.password);

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await expect(page).toHaveURL(/dashboard/);
});
```

Notice what has changed:

- Test doesn't know how the user is created.
- Test doesn't know how the user is deleted.
- Test only uses the required user data.
- Setup and teardown are managed by the fixture.

This is an example of **separation of concerns and dependency injection**.

### **Fixture execution flow**

**Test requests registeredUser**

**Fixture setup**

Generate user + API creation

**await use(user)**

Test receives user data and executes

**Fixture teardown**

Delete user + dispose API context

**Important:** Playwright fixtures are lazy. This fixture runs only when a test requests `registeredUser` (or another fixture depends on it).

## **10. Real-world SDET scenarios**

### **Scenario 1: Checkout tests take 5 minutes because they register users through the UI.**

**Problem:** Every checkout test repeats the registration workflow.

**Solution:** Create users through an API before executing the UI test.

### **Scenario 2: Tests leave thousands of records in the database.**

**Problem:** Test data accumulates and may affect future tests.

**Solution:** Use API DELETE operations or fixture teardown to clean up created records.

### **Scenario 3: Test fails, but test data remains in the database.**

**Problem:** Cleanup is not guaranteed after a failure.

**Solution:** Use `try...finally` or fixture teardown.

### **Scenario 4: Two tests create users simultaneously.**

**Problem:** Both tests use the same email address.

**Solution:** Generate independent emails using Faker and UUID.

### **Scenario 5: API creates a user, but UI login fails.**

**Possible reasons:**

- Account is not activated.
- API and UI use different environments.
- Password was not initialized as expected.
- The API requires an additional verification step.
- The application has eventual consistency.

**SDET approach:** Validate the API response, check the created account state, verify environment configuration and inspect the authentication flow.

# **11. Interview questions and answers**

**Q1. Why do we create test data through APIs instead of the UI?**

Creating test data through APIs is generally faster and more reliable. It reduces unnecessary UI interactions and allows us to focus UI tests on the functionality under test.

**Q2. What is APIRequestContext in Playwright?**

APIRequestContext is a Playwright API used to send HTTP requests such as GET, POST, PUT, PATCH and DELETE without opening a browser.

**Q3. How do you create test data before a UI test?**

I use Playwright's API request functionality to call the required setup endpoint, validate the response, store the created resource ID and then use the data in my UI test.

**Q4. How do you clean up test data after execution?**

I use API DELETE operations or database cleanup mechanisms, preferably through Playwright fixture teardown or `try...finally`, to ensure cleanup is attempted even when tests fail.

**Q5. What is the advantage of using custom fixtures for test data?**

Custom fixtures centralize setup and teardown. They improve reusability and keep test cases focused on business validation.

**Q6. What happens if a test fails before cleanup?**

If cleanup is implemented inside `finally` or fixture teardown, Playwright attempts to execute it even when the test fails. We should also monitor cleanup failures and have a safe fallback strategy.

**Q7. Can we use API calls and UI automation in the same Playwright test?**

Yes. We can use API calls to create preconditions and then use browser interactions to validate UI behavior.

**Q8. Should we create all test data through APIs?**

No. If the feature being tested is registration, product creation or another specific workflow, we should test that functionality directly. API setup is best for preparing prerequisites unrelated to the main test objective.

# **12. Practical assignment – Complete solution**

**Assignment:** Build an API-based test data setup for an e-commerce application.

### **Requirements**

1. Generate a unique user using Faker.
2. Create that user through a POST API.
3. Capture the created user ID.
4. Use the user in a Playwright UI test.
5. Delete the user after test execution.
6. Ensure cleanup happens even if the test fails.

### **Recommended files**

```plaintext
automation-framework/
│
├── test-data/
│   └── user.factory.ts
│
├── services/
│   └── user-api.service.ts
│
├── fixtures/
│   └── user.fixture.ts
│
├── tests/
│   └── checkout.spec.ts
│
└── playwright.config.ts
```

### **Solution**

Use the implementations from Sections 5 and 9:

- `user.factory.ts` generates a unique user.
- `user-api.service.ts` creates and deletes users.
- `user.fixture.ts` manages setup and teardown.
- `checkout.spec.ts` uses the generated user to execute the UI workflow.

The test should not contain API creation or deletion logic directly once the fixture is implemented.

### **Assignment success criteria**

- API successfully creates the test user.
- Response status and user ID are validated.
- UI test uses the generated user.
- Test does not depend on a hardcoded email.
- Cleanup is attempted after success and failure.
- API context is disposed.
- Tests can run independently.

# **13. Quick revision notes**

| Topic                | Key takeaway                              |
| -------------------- | ----------------------------------------- |
| API-based test data  | Prepare data using backend APIs           |
| APIRequestContext    | Playwright API request capability         |
| POST                 | Create test data                          |
| GET                  | Retrieve test data                        |
| DELETE               | Clean up test data                        |
| Service class        | Centralizes API operations                |
| `try...finally`      | Attempts cleanup even after failure       |
| Custom fixture       | Reusable setup and teardown               |
| `await use()`        | Passes fixture data to the test           |
| Dependency injection | Provides required dependencies externally |

## **14. Knowledge assessment**

**Week 9 Day 5 Quiz**

0/5 answered

**1. Why do we create test data through APIs?**

To avoid testing the UI entirely

To prepare prerequisites faster and focus UI tests on the target functionality

To remove assertions

**2. Which HTTP method is commonly used to create a user?**

GET

POST

DELETE

**3. Which Playwright API allows HTTP requests?**

APIRequestContext

BrowserContext only

Locator

**4. Why use finally for cleanup?**

To retry all tests

To attempt cleanup even if earlier code fails

To skip assertions

**5. What is a major advantage of custom fixtures?**

Centralized setup and teardown

Automatic production data deletion

No need for test assertions

Submit answers

## **15. Day 5 completion checklist**

- Understand API-based test data creation.
- Understand Playwright APIRequestContext.
- Create test data using POST.
- Validate API responses.
- Capture resource IDs.
- Delete test data using DELETE.
- Understand `try...finally`.
- Create reusable API service classes.
- Understand custom fixture setup and teardown.
- Combine API setup with UI validation.
- Complete the quiz.

**Interview takeaway:** In my Playwright framework, I use API-based setup to create prerequisite test data, custom fixtures to manage its lifecycle, and API cleanup to keep tests independent and repeatable. This makes the automation suite faster and more maintainable.

**Next lesson: Week 9 Day 6 – Data Isolation, Test Independence and Worker-Specific Data.**

We'll learn how to prevent parallel tests from interfering with each other, generate independent data for workers, and handle shared test resources safely.
