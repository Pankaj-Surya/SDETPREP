# **Week 9 – Day 3: Static vs Dynamic Test Data and Faker**

**Today's goal:** Learn how to manage test data and generate unique test data dynamically using Faker in Playwright automation.

In real product-based companies, test data management is important because automation tests frequently run in parallel, across multiple environments, and across different browsers.

For example, imagine your e-commerce application has a user registration test.

If you execute the same test repeatedly with the same email address, registration may fail because the email is already registered.

Today, we'll solve this problem.

## **1. Today's learning schedule**

| Time        | Topic                                             |
| ----------- | ------------------------------------------------- |
| 11:00–11:10 | Static vs dynamic test data                       |
| 11:10–11:25 | Faker installation and practical implementation   |
| 11:25–11:40 | Real-world SDET scenarios and interview questions |
| 11:40–12:00 | Coding assignment and revision                    |

## **2. What is test data?**

**Test data** is the information required to execute test cases and validate application behavior.

For an e-commerce application, test data could include:

| Test scenario     | Required test data                     |
| ----------------- | -------------------------------------- |
| User registration | Name, email, password                  |
| User login        | Email, password                        |
| Product search    | Product name, category                 |
| Add to cart       | Product ID, quantity                   |
| Checkout          | Address, postal code                   |
| Payment           | Test card details from payment sandbox |

Example:

```typescript
const user = {
  name: 'Rahul Sharma',
  email: 'rahul@example.com',
  password: 'Test@123'
};
```

This is test data because our automation test uses it to perform an operation.

## **3. Static test data**

**Static test data** means predefined data that remains the same across test executions unless someone changes it.

Example:

```typescript
const user = {
  name: 'Rahul Sharma',
  email: 'rahul@example.com',
  password: 'Test@123'
};
```

Every time we execute the test, the same user information is used.

### **Example: Login test**

```typescript
import { test, expect } from '@playwright/test';

test('User should login successfully', async ({ page }) => {
  await page.goto('/login');

  await page.getByLabel('Email').fill('rahul@example.com');

  await page.getByLabel('Password').fill('Test@123');

  await page.getByRole('button', { name: 'Login' }).click();

  await expect(page).toHaveURL(/dashboard/);
});
```

### **Advantages**

- Easy to understand.
- Simple to maintain for small test suites.
- Useful for predefined scenarios.
- Suitable for testing fixed business rules.

### **Disadvantages**

- Duplicate data can cause failures.
- Tests may depend on existing database records.
- Parallel execution can create data conflicts.
- Data may become outdated or modified.

## **4. Dynamic test data**

**Dynamic test data** means generating data during test execution rather than always using predefined values.

Example:

```typescript
const user = {
  name: `User${Date.now()}`,
  email: `user${Date.now()}@example.com`,
  password: 'Test@123'
};
```

Every execution generates a different email address.

Example outputs:

```plaintext
user1767001000000@example.com
user1767001001000@example.com
user1767001002000@example.com
```

### **Advantages**

- Reduces duplicate-data failures.
- Useful for registration and order creation.
- Supports parallel test execution.
- Helps create independent test data.

### **Disadvantages**

- Generated data may be difficult to debug without logging a safe identifier.
- Random data can create unpredictable test failures if not controlled.
- Dynamic records may require cleanup.
- Random data does not automatically satisfy business validation rules.

## **5. Static vs dynamic test data**

| Static data                     | Dynamic data                                       |
| ------------------------------- | -------------------------------------------------- |
| Predefined values               | Generated at runtime                               |
| Usually same for every run      | Usually different for every run                    |
| Easy to reproduce               | Requires recording or controlling generated values |
| Can cause duplicate-data issues | Helps avoid duplicate-data issues                  |
| Good for fixed test scenarios   | Good for registration and data creation            |
| Example: fixed login user       | Example: newly generated registration user         |

**Important interview point:** Static data is not bad. Dynamic data is not always better. We choose based on the test scenario.

For example:

- Login test: Static user is often appropriate.
- Registration test: Dynamic user is usually better.
- Product search: Static product data can be useful.
- Order creation: Dynamic order data can avoid collisions.

## **6. What is Faker?**

[@faker-js/faker Creating React Native Demo Data | by Codenova | Medium](https://images.openai.com/static-rsc-4/3cYVfa6d0FZzhpao48rFIryGn4Q0zOIZEL2fwDTv0S4MkOxr0bv3UPlCvM_9ScB-ZdYaVdGPDx6DAlXsJPaAqjSIRBFjdM5ip5z9XIyZllOv9wmAl8PzYMxX-I1XZHcQmm30-M1MbUK6-QBm0a7LqZbDn_G3MjX362q61U3sY9w?purpose=inline)

**Faker**

A JavaScript/TypeScript library for generating realistic fake data.

Website: [Faker documentation](https://fakerjs.dev/?utm_source=chatgpt.com)

Instead of manually creating names, email addresses, phone numbers and addresses, Faker generates them for us.

Example:

```typescript
import { faker } from '@faker-js/faker';

const name = faker.person.fullName();
const email = faker.internet.email();
const phone = faker.phone.number();
```

Possible output:

```plaintext
Name: Olivia Smith
Email: olivia.smith@example.com
Phone: 555-123-4567
```

The output is illustrative; actual generated values will vary.

### **Why use Faker?**

Imagine you have 100 registration test cases.

Without Faker, you might manually prepare 100 different users.

With Faker, you can generate realistic data programmatically.

This makes test automation easier to maintain.

## **7. Install Faker**

Run this command in your Playwright project:

```bash
npm install @faker-js/faker
```

Import Faker:

```typescript
import { faker } from '@faker-js/faker';
```

No additional TypeScript types package is required; Faker includes TypeScript definitions.

## **8. Common Faker methods**

| Method                         | Purpose               |
| ------------------------------ | --------------------- |
| `faker.person.fullName()`      | Generate full name    |
| `faker.person.firstName()`     | Generate first name   |
| `faker.person.lastName()`      | Generate last name    |
| `faker.internet.email()`       | Generate email        |
| `faker.internet.password()`    | Generate password     |
| `faker.location.city()`        | Generate city         |
| `faker.location.country()`     | Generate country      |
| `faker.location.zipCode()`     | Generate postal code  |
| `faker.phone.number()`         | Generate phone number |
| `faker.commerce.productName()` | Generate product name |
| `faker.number.int()`           | Generate integer      |
| `faker.string.uuid()`          | Generate UUID         |

Example:

```typescript
import { faker } from '@faker-js/faker';

console.log(faker.person.fullName());
console.log(faker.internet.email());
console.log(faker.location.city());
console.log(faker.commerce.productName());
console.log(faker.string.uuid());
```

## **9. Practical: Generate a unique user**

Let's create a reusable function for our e-commerce application.

### **Step 1: Create a test data folder**

```plaintext
automation-framework/
│
├── config/
├── test-data/
│   └── user.factory.ts
│
├── tests/
│   └── registration.spec.ts
│
├── playwright.config.ts
└── package.json
```

### **Step 2: Create&#x20;**`test-data/user.factory.ts`

```typescript
import { faker } from '@faker-js/faker';

export interface User {
  name: string;
  email: string;
  password: string;
  phone: string;
}

export function createUser(): User {
  return {
    name: faker.person.fullName(),

    email: `test_${faker.string.uuid()}@example.com`,

    password: 'Test@12345',

    phone: '9876543210'
  };
}
```

Why use UUID for the email?

Because it provides a practically unique identifier for each generated test user.

Example:

```plaintext
test_550e8400-e29b-41d4-a716-446655440000@example.com
```

Using a UUID is generally safer for uniqueness than relying only on the current timestamp.

Note that `example.com` is a reserved example domain; use an application-approved test email domain or email interception service in your real test environment.

### **Step 3: Create&#x20;**`tests/registration.spec.ts`

```typescript
import { test, expect } from '@playwright/test';
import { createUser } from '../test-data/user.factory';

test('User should register successfully', async ({ page }) => {

  const user = createUser();

  await page.goto('/register');

  await page.getByLabel('Full Name').fill(user.name);

  await page.getByLabel('Email').fill(user.email);

  await page.getByLabel('Password').fill(user.password);

  await page.getByLabel('Phone').fill(user.phone);

  await page.getByRole('button', {
    name: 'Register'
  }).click();

  await expect(
    page.getByText('Registration successful')
  ).toBeVisible();
});
```

### **Execution flow**

**Playwright registration test**

**createUser()**

Faker generates user data

**Unique test user**

Name + UUID email + password + phone

**Registration API / UI**

Application creates the user

**Validate registration success**

## **10. Deterministic vs random test data**

This is an important interview concept.

Suppose a test fails because Faker generated an unexpected name or value.

How can we reproduce the same data?

Faker supports seeded generation.

```typescript
import { faker } from '@faker-js/faker';

faker.seed(12345);

console.log(faker.person.fullName());
console.log(faker.internet.email());
```

Using the same seed and same sequence of Faker calls produces reproducible generated values, provided the Faker version and locale remain consistent.

### **Random vs seeded data**

| Random data                        | Seeded data                  |
| ---------------------------------- | ---------------------------- |
| Different values across runs       | Reproducible sequence        |
| Useful for exploring varied data   | Useful for debugging         |
| Harder to reproduce failures       | Easier to reproduce failures |
| Good for broad test-data variation | Good for controlled tests    |

**SDET recommendation:** Capture the seed or generated data identifier when a test fails. Avoid using one global seed indiscriminately across parallel workers because shared random state can make results dependent on execution order.

## **11. Real-world SDET scenarios**

### **Scenario 1: Registration test fails on the second run**

**Problem:** The test uses the same email address every time.

```typescript
email: 'rahul@example.com'
```

The first run succeeds. The second run fails because the email already exists.

**Solution:** Generate a unique email using Faker and UUID.

### **Scenario 2: 20 tests execute in parallel**

**Problem:** All tests try to create the same user.

**Solution:** Generate independent test data for each test execution.

### **Scenario 3: A random test failure occurs**

**Problem:** The test generated different data and the issue is difficult to reproduce.

**Solution:** Capture the seed or generated test data identifier and reproduce the same input.

### **Scenario 4: Login test requires an existing account**

**Problem:** Every login test creates a new user unnecessarily.

**Solution:** Use a controlled, pre-created test account with known credentials. Static data is appropriate here.

### **Scenario 5: Test data contains invalid business values**

**Problem:** Faker generates a phone number or address that doesn't meet the application's validation rules.

**Solution:** Use Faker for realistic values, but apply business constraints yourself. For example, generate a phone number matching the application's accepted format.

## **12. Interview questions and answers**

**Q1. What is test data management?**

Test data management is the process of creating, maintaining, controlling and cleaning the data required for software testing.

**Q2. What is the difference between static and dynamic test data?**

Static test data is predefined and generally remains the same across executions. Dynamic test data is generated during execution and can be different for every run.

**Q3. What is Faker?**

Faker is a JavaScript/TypeScript library used to generate realistic fake data such as names, emails, addresses, phone numbers and product details.

**Q4. Why do we use Faker in automation?**

We use Faker to generate realistic and varied test data, reduce manual data preparation, and avoid duplicate-data problems in scenarios such as user registration.

**Q5. How do you generate unique test data?**

I use Faker to generate realistic values and UUIDs to create unique identifiers such as email addresses.

**Q6. Is dynamic test data always better than static test data?**

No. It depends on the scenario. Dynamic data is useful for registration and order creation. Static data is often more appropriate for login, fixed product checks and predefined business scenarios.

**Q7. How do you debug a test failure caused by random test data?**

I capture the generated data identifier or Faker seed, then reproduce the same input. I also ensure that generated test data is available in failure diagnostics without exposing sensitive information.

**Q8. How do you prevent duplicate test data during parallel execution?**

I generate independent data for each test or worker, using unique identifiers such as UUIDs. I also ensure that shared test resources are not modified concurrently.

# **13. Practical assignment – Complete solution**

**Assignment:** Create a reusable Faker-based test data generator for an e-commerce registration test.

### **Requirements**

1. Generate a unique user.
2. Generate a full name.
3. Generate a unique email.
4. Generate a password.
5. Generate a city.
6. Generate a postal code.
7. Reuse the generated user in a Playwright registration test.

### **Solution**

`test-data/user.factory.ts`

```typescript
import { faker } from '@faker-js/faker';

export interface User {
  name: string;
  email: string;
  password: string;
  city: string;
  postalCode: string;
}

export function createUser(): User {
  return {
    name: faker.person.fullName(),

    email: `user_${faker.string.uuid()}@example.com`,

    password: 'Test@12345',

    city: faker.location.city(),

    postalCode: faker.location.zipCode()
  };
}
```

`tests/registration.spec.ts`

```typescript
import { test, expect } from '@playwright/test';
import { createUser } from '../test-data/user.factory';

test('Register a new e-commerce user', async ({ page }) => {
  const user = createUser();

  await page.goto('/register');

  await page.getByLabel('Full Name').fill(user.name);
  await page.getByLabel('Email').fill(user.email);
  await page.getByLabel('Password').fill(user.password);
  await page.getByLabel('City').fill(user.city);
  await page.getByLabel('Postal Code').fill(user.postalCode);

  await page.getByRole('button', {
    name: 'Register'
  }).click();

  await expect(
    page.getByText('Registration successful')
  ).toBeVisible();
});
```

**Expected result:**

Every test execution generates a new user, reducing the possibility of duplicate registration failures.

The application must accept the generated city and postal-code formats. Adjust the factory to your application's validation rules.

## **14. Quick revision notes**

| Topic                     | Key takeaway                                   |
| ------------------------- | ---------------------------------------------- |
| Test data                 | Information required to execute test cases     |
| Static data               | Predefined data                                |
| Dynamic data              | Generated during execution                     |
| Faker                     | Library for generating realistic fake data     |
| UUID                      | Unique identifier useful for test data         |
| Seed                      | Helps reproduce generated data                 |
| Data factory              | Reusable function/class that creates test data |
| Parallel execution        | Each test should have independent data         |
| Static login account      | Useful for controlled login tests              |
| Dynamic registration user | Useful for avoiding duplicate registrations    |

## **15. Knowledge assessment**

**Week 9 Day 3 Quiz**

0/5 answered

**1. Which type of data is generally suitable for a registration test?**

Static data reused forever

Dynamic unique data

No test data

**2. Which library are we using to generate fake data?**

dotenv

Faker

Express

**3. Why use UUID in a generated email?**

To make the email unique

To encrypt the password

To launch a browser

**4. Which approach is useful for reproducing Faker-generated values?**

Random browser selection

Seeded generation

Deleting Playwright config

**5. Should every login test create a new user?**

Yes, always

No, a controlled existing account is often better

Only in production

Submit answers

## **16. Day 3 completion checklist**

- Understand static and dynamic test data.
- Understand when to use each approach.
- Install and import Faker.
- Generate names, emails and addresses.
- Create a reusable user factory.
- Understand UUID and Faker seed.
- Use generated data in Playwright tests.
- Understand parallel test data conflicts.
- Complete the quiz.

**Interview takeaway:** I use static data for controlled, repeatable scenarios and dynamic data for operations that create new records. In Playwright, I prefer reusable data factories with Faker and UUIDs to generate realistic, independent test data.

**Next lesson: Week 9 Day 4 – Test Data Factory, Builders, JSON and CSV Data.** We'll learn how to design reusable test data architecture instead of generating data directly inside every test.
