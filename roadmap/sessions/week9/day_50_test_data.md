# **Week 9 – Day 4: Test Data Factory, Builders, JSON and CSV Data**

**Today's goal:** Learn how to design reusable test data architecture so that test data creation is separate from test logic.

Yesterday, we learned how to generate dynamic test data using Faker.

Today, we'll take the next step. Instead of generating data directly inside every test, we'll create reusable **Data Factories, Builder patterns, and external test data files (JSON/CSV).**

This is an important skill when building maintainable Playwright frameworks for product-based companies.

## **1. Today's learning schedule**

| Time        | Topic                                           |
| ----------- | ----------------------------------------------- |
| 11:00–11:10 | Data Factory, Builder pattern and external data |
| 11:10–11:25 | Practical implementation                        |
| 11:25–11:40 | SDET scenarios and interview perspective        |
| 11:40–12:00 | Coding assignment and revision                  |

## **2. What problem are we solving?**

Imagine we have 50 e-commerce test cases.

Many tests require user data:

```typescript
const user = {
  name: 'Rahul Sharma',
  email: 'rahul@example.com',
  password: 'Test@123'
};
```

If we define this data separately in every test, we face problems:

- Duplicate code.
- Difficult maintenance.
- Inconsistent test data.
- Difficult changes when application requirements change.
- Harder test-data reuse.

**Solution:** Create a centralized test data management structure.

**Recommended test data architecture**

**Playwright test cases**

Login / Registration / Checkout / Payment

**Test data layer**

Factories / Builders / JSON / CSV

**Faker**

Dynamic data

**JSON**

Fixed data

**CSV**

Data sets

**Application under test**

## **3. What is a Test Data Factory?**

A **Test Data Factory** is a reusable function or class responsible for creating test data.

Instead of writing user details in every test, we create one reusable function.

### **Without a factory**

```typescript
test('Register user', async ({ page }) => {
  const user = {
    name: 'Rahul',
    email: 'rahul@example.com',
    password: 'Test@123'
  };

  // Registration steps
});
```

Another test:

```typescript
test('Update user profile', async ({ page }) => {
  const user = {
    name: 'Rahul',
    email: 'rahul@example.com',
    password: 'Test@123'
  };

  // Profile update steps
});
```

We are duplicating the same data structure.

### **With a factory**

Create `test-data/user.factory.ts`:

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

Now any test can reuse it:

```typescript
import { createUser } from '../test-data/user.factory';

test('Register user', async ({ page }) => {
  const user = createUser();

  console.log(user.name);
  console.log(user.email);
});
```

### **Benefits**

- Reusable data generation.
- Less duplicate code.
- Centralized maintenance.
- Consistent data structure.
- Easier to support multiple test scenarios.

**Interview definition:** A Test Data Factory is a reusable component that creates test data and separates data creation from test execution logic.

## **4. What is the Builder pattern?**

A Data Factory works well when we want to generate standard test data.

But sometimes we need more control.

Consider these test scenarios:

1. Register a normal customer.
2. Register a premium customer.
3. Register a customer from India.
4. Register a customer with an inactive account.
5. Register a customer with a specific email.

If we create separate factory functions for every combination, the factory can become difficult to maintain.

This is where the **Builder pattern** helps.

A Builder allows us to construct an object step by step and customize only the properties we need.

### **Example without Builder**

```typescript
const user1 = {
  name: 'Rahul',
  email: 'rahul@example.com',
  password: 'Test@123',
  role: 'customer',
  country: 'India',
  active: true
};

const user2 = {
  name: 'Amit',
  email: 'amit@example.com',
  password: 'Test@123',
  role: 'premium',
  country: 'India',
  active: true
};
```

This can become repetitive when many combinations are required.

### **Example with Builder**

Create `test-data/user.builder.ts`:

```typescript
import { faker } from '@faker-js/faker';

export interface User {
  name: string;
  email: string;
  password: string;
  role: 'customer' | 'premium';
  country: string;
  active: boolean;
}

export class UserBuilder {
  private user: User = {
    name: faker.person.fullName(),
    email: `user_${faker.string.uuid()}@example.com`,
    password: 'Test@12345',
    role: 'customer',
    country: 'India',
    active: true
  };

  withName(name: string): this {
    this.user.name = name;
    return this;
  }

  withEmail(email: string): this {
    this.user.email = email;
    return this;
  }

  withRole(role: 'customer' | 'premium'): this {
    this.user.role = role;
    return this;
  }

  withCountry(country: string): this {
    this.user.country = country;
    return this;
  }

  withActiveStatus(active: boolean): this {
    this.user.active = active;
    return this;
  }

  build(): User {
    return { ...this.user };
  }
}
```

### **How to use the Builder**

**Scenario 1: Normal customer**

```typescript
const user = new UserBuilder().build();
```

**Scenario 2: Premium customer**

```typescript
const premiumUser = new UserBuilder()
  .withRole('premium')
  .build();
```

**Scenario 3: Customer from the USA**

```typescript
const usaUser = new UserBuilder()
  .withCountry('USA')
  .build();
```

**Scenario 4: Inactive customer**

```typescript
const inactiveUser = new UserBuilder()
  .withActiveStatus(false)
  .build();
```

**Scenario 5: Specific user**

```typescript
const customUser = new UserBuilder()
  .withName('Rahul Sharma')
  .withEmail('rahul@example.com')
  .withRole('premium')
  .withCountry('India')
  .build();
```

### **Builder execution flow**

**new UserBuilder()**

Default user properties

**Customize properties**

withRole() / withCountry() / withName()

**build()**

Returns final User object

**Use in Playwright test**

**Important:** Our `build()` method returns a shallow copy. That is fine for this example because the properties are primitive values. If your test data contains nested objects or arrays, consider cloning those too.

### **Factory vs Builder**

| Factory                                  | Builder                                                  |
| ---------------------------------------- | -------------------------------------------------------- |
| Creates an object using predefined logic | Constructs an object step by step                        |
| Simple creation                          | Customizable creation                                    |
| Good for standard test data              | Good for complex combinations                            |
| Example: `createUser()`                  | Example: `new UserBuilder().withRole('premium').build()` |

**Interview tip:** Use a Factory when object creation is straightforward. Use a Builder when the object has many optional properties or combinations.

## **5. What is JSON test data?**

JSON stands for **JavaScript Object Notation**.

It is a lightweight format used to store structured data.

In automation, JSON is useful when we want to separate predefined test data from test logic.

For example, we may want to test login with:

- Valid credentials.
- Invalid password.
- Invalid email.
- Empty credentials.

Instead of hardcoding these values in the test, we can store them in a JSON file.

### **Step 1: Create a JSON file**

Project structure:

```plaintext
automation-framework/
│
├── test-data/
│   ├── users.json
│   ├── user.factory.ts
│   └── user.builder.ts
│
└── tests/
    └── login.spec.ts
```

`test-data/users.json`

```json
{
  "validUser": {
    "email": "customer@example.com",
    "password": "Test@12345"
  },
  "invalidPasswordUser": {
    "email": "customer@example.com",
    "password": "WrongPassword"
  },
  "invalidEmailUser": {
    "email": "invalid-email",
    "password": "Test@12345"
  }
}
```

These are illustrative credentials. In a real framework, use approved test accounts and keep sensitive credentials outside committed JSON files.

### **Step 2: Import JSON into TypeScript**

```typescript
import users from '../test-data/users.json';
```

In a typical Playwright TypeScript project, JSON imports are supported through the TypeScript configuration.

### **Step 3: Use JSON data in the test**

```typescript
import { test, expect } from '@playwright/test';
import users from '../test-data/users.json';

test('Login with valid credentials', async ({ page }) => {
  await page.goto('/login');

  await page.getByLabel('Email').fill(users.validUser.email);

  await page.getByLabel('Password').fill(users.validUser.password);

  await page.getByRole('button', { name: 'Login' }).click();

  await expect(page).toHaveURL(/dashboard/);
});

test('Login with invalid password', async ({ page }) => {
  await page.goto('/login');

  await page.getByLabel('Email').fill(users.invalidPasswordUser.email);

  await page.getByLabel('Password').fill(users.invalidPasswordUser.password);

  await page.getByRole('button', { name: 'Login' }).click();

  await expect(page.getByText('Invalid credentials')).toBeVisible();
});
```

### **Advantages of JSON**

- Easy to read and maintain.
- Supports nested data.
- Good for fixed test scenarios.
- Separates test data from test logic.
- Works naturally with JavaScript and TypeScript.

### **When should we use JSON?**

Use JSON when:

- Test data has multiple related fields.
- Data is hierarchical or nested.
- You need fixed test scenarios.
- You want to reuse data across multiple tests.

## **6. What is CSV test data?**

CSV stands for **Comma-Separated Values**.

It is a simple file format used to store tabular data.

Example:

`test-data/login-users.csv`

```csv
email,password,expectedResult
customer1@example.com,Test@12345,success
customer2@example.com,WrongPassword,failure
invalid-email,Test@12345,failure
```

CSV is useful when you have many rows of similar test data.

For example, testing login functionality with 100 different combinations.

### **Reading CSV using Node.js**

We can use a package called `csv-parse`.

Install it:

```bash
npm install csv-parse
```

Create `test-data/csv-reader.ts`:

```typescript
import fs from 'node:fs';
import { parse } from 'csv-parse/sync';

export interface LoginData {
  email: string;
  password: string;
  expectedResult: string;
}

export function readLoginData(): LoginData[] {
  const fileContent = fs.readFileSync(
    'test-data/login-users.csv',
    'utf-8'
  );

  return parse(fileContent, {
    columns: true,
    skip_empty_lines: true,
    trim: true
  }) as LoginData[];
}
```

### **Use CSV data in Playwright**

`tests/login-data-driven.spec.ts`

```typescript
import { test, expect } from '@playwright/test';
import { readLoginData } from '../test-data/csv-reader';

const loginUsers = readLoginData();

for (const user of loginUsers) {
  test(`Login test: ${user.expectedResult}`, async ({ page }) => {
    await page.goto('/login');

    await page.getByLabel('Email').fill(user.email);

    await page.getByLabel('Password').fill(user.password);

    await page.getByRole('button', { name: 'Login' }).click();

    if (user.expectedResult === 'success') {
      await expect(page).toHaveURL(/dashboard/);
    } else {
      await expect(page.getByText('Invalid credentials')).toBeVisible();
    }
  });
}
```

This is called **data-driven testing**: the same test logic executes with different sets of input data.

One important detail: Playwright discovers tests before executing them. Therefore, load CSV data during test-file evaluation, not from inside a test that is already running.

Also, the example assumes that the application displays the same error message for all invalid login inputs.

## **7. JSON vs CSV vs Factory vs Builder**

| Approach | Best use case                  | Example                     |
| -------- | ------------------------------ | --------------------------- |
| JSON     | Fixed, structured test data    | Login scenarios             |
| CSV      | Many rows of similar data      | Multiple login combinations |
| Factory  | Reusable dynamic data          | Generate unique users       |
| Builder  | Customized object combinations | Premium/inactive customers  |

### **Which approach should an SDET choose?**

Consider an e-commerce automation framework:

| Scenario                            | Recommended approach           |
| ----------------------------------- | ------------------------------ |
| Login with known account            | JSON or controlled static data |
| Register a new user                 | Factory + Faker                |
| Create premium customer             | Builder                        |
| Test 100 login combinations         | CSV                            |
| Create different checkout addresses | Factory or Builder             |
| Test invalid product quantities     | JSON                           |

There is no rule that every framework must use all four approaches. Choose the simplest one that fits the requirement.

# **8. Practical framework architecture**

Let's organize the test data layer properly.

```plaintext
automation-framework/
│
├── config/
│   └── env.ts
│
├── test-data/
│   ├── static/
│   │   └── users.json
│   │
│   ├── csv/
│   │   └── login-users.csv
│   │
│   ├── factories/
│   │   └── user.factory.ts
│   │
│   ├── builders/
│   │   └── user.builder.ts
│   │
│   └── readers/
│       └── csv-reader.ts
│
├── pages/
├── fixtures/
├── tests/
│   ├── login.spec.ts
│   └── registration.spec.ts
│
├── playwright.config.ts
└── package.json
```

**Why this structure?**

- Static data is stored separately.
- Dynamic data generation is centralized.
- Complex data creation uses Builders.
- CSV reading logic is reusable.
- Tests focus on test scenarios rather than data preparation.

This is a clean separation of responsibilities.

# **9. Real-world SDET interview scenarios**

### **Scenario 1: Same user data is repeated in 30 test cases.**

**Problem:** Data duplication makes maintenance difficult.

**Solution:** Create a centralized User Factory or JSON data file depending on whether the data is dynamic or static.

### **Scenario 2: You need to test 10 different customer types.**

**Problem:** Each customer has different combinations of role, status and country.

**Solution:** Use the Builder pattern to customize the user object.

### **Scenario 3: Business team provides 500 login test records in Excel.**

**Problem:** We need to execute the same test against all records.

**Solution:** Convert the spreadsheet into CSV or JSON and implement data-driven tests.

### **Scenario 4: Registration test fails because the user already exists.**

**Problem:** The test reuses static email data.

**Solution:** Use a factory with Faker and UUID to generate unique user records.

### **Scenario 5: A test requires both valid and invalid product details.**

**Solution:** Use static JSON for known boundary and negative test scenarios, and a Factory for dynamically generated product data where appropriate.

# **10. Interview questions and answers**

**Q1. What is a Test Data Factory?**

A Test Data Factory is a reusable component that creates test data. It separates data generation from test logic and improves maintainability.

**Q2. What is the Builder pattern?**

The Builder pattern is a creational design pattern that constructs complex objects step by step. It allows us to customize selected properties while keeping default values for the remaining properties.

**Q3. What is the difference between Factory and Builder?**

A Factory creates objects using predefined creation logic, whereas a Builder provides step-by-step customization when an object has multiple optional properties or combinations.

**Q4. Why do we use JSON in automation?**

JSON stores structured test data separately from test logic. It is useful for fixed scenarios and nested test data.

**Q5. When would you use CSV?**

CSV is useful when we have many rows of similar test data, such as multiple login combinations or data-driven test scenarios.

**Q6. What is data-driven testing?**

Data-driven testing is an approach where the same test logic executes multiple times using different input data sets.

**Q7. Where should test data generation logic reside in a Playwright framework?**

I keep test data generation in a dedicated test-data layer, such as factories, builders and readers. This keeps the test files clean and focused on validation.

**Q8. Should we store passwords in JSON or CSV?**

We should avoid storing actual sensitive credentials in committed JSON or CSV files. Use protected environment variables or a secret manager for credentials.

# **11. Practical assignment – Complete solution**

**Assignment:** Design a reusable test data architecture for an e-commerce application.

### **Requirements**

1. Create a user factory using Faker.
2. Create a User Builder with default values.
3. Store predefined login data in JSON.
4. Store multiple login combinations in CSV.
5. Read CSV data using `csv-parse`.
6. Use the data in Playwright tests.

### **Solution overview**

| File                        | Responsibility                 |
| --------------------------- | ------------------------------ |
| `user.factory.ts`           | Generates unique users         |
| `user.builder.ts`           | Builds customized users        |
| `users.json`                | Stores fixed login data        |
| `login-users.csv`           | Stores multiple login cases    |
| `csv-reader.ts`             | Reads CSV data                 |
| `registration.spec.ts`      | Tests registration             |
| `login-data-driven.spec.ts` | Executes login tests using CSV |

The implementations above provide the complete code for each component.

### **Example usage combining Factory and Builder**

```typescript
import { test, expect } from '@playwright/test';
import { createUser } from '../test-data/factories/user.factory';
import { UserBuilder } from '../test-data/builders/user.builder';

test('Register a dynamically generated customer', async ({ page }) => {
  const user = createUser();

  await page.goto('/register');

  await page.getByLabel('Full Name').fill(user.name);
  await page.getByLabel('Email').fill(user.email);
  await page.getByLabel('Password').fill(user.password);

  await page.getByRole('button', { name: 'Register' }).click();

  await expect(page.getByText('Registration successful')).toBeVisible();
});

test('Create a premium customer data object', async () => {
  const premiumCustomer = new UserBuilder()
    .withRole('premium')
    .withCountry('India')
    .build();

  expect(premiumCustomer.role).toBe('premium');
  expect(premiumCustomer.country).toBe('India');
});
```

Note: The second test demonstrates data construction and validation. In a real registration workflow, you would also submit that user to the application and assert the resulting state.

# **12. Quick revision notes**

| Concept             | Interview explanation                   |
| ------------------- | --------------------------------------- |
| Test Data Factory   | Reusable test data creation component   |
| Builder pattern     | Constructs complex objects step by step |
| JSON                | Structured, fixed test data             |
| CSV                 | Tabular test data with multiple records |
| Data-driven testing | Same test logic with multiple inputs    |
| Faker               | Generates realistic dynamic test data   |
| UUID                | Helps create unique identifiers         |
| Data layer          | Separates test data from test logic     |

## **13. Knowledge assessment**

**Week 9 Day 4 Quiz**

0/5 answered

**1. What is the primary responsibility of a Test Data Factory?**

Execute browser actions

Create reusable test data

Generate HTML reports

**2. When is the Builder pattern most useful?**

For objects with many optional properties

Only for reading CSV files

For launching browsers

**3. Which format is most suitable for tabular test records?**

CSV

PNG

HTML

**4. What is data-driven testing?**

Testing without test data

Running the same test logic with multiple data sets

Testing only database tables

**5. Where should reusable dynamic data generation logic live?**

Inside every test

Inside a dedicated factory/data layer

Inside the HTML report

Submit answers

## **14. Day 4 completion checklist**

- Understand Test Data Factory.
- Understand Builder pattern.
- Know the difference between Factory and Builder.
- Create a reusable User Factory.
- Create a User Builder.
- Read static data from JSON.
- Read multiple records from CSV.
- Understand data-driven testing.
- Organize the test data folder.
- Complete the quiz.

**Interview takeaway:** I maintain a separate test data layer in my Playwright framework. I use factories for reusable dynamic data generation, builders for complex customized objects, JSON for structured static data and CSV for tabular data-driven scenarios.

**Next lesson: Week 9 Day 5 – API-Based Test Data Creation and Cleanup.**

We'll learn how to create users through APIs before UI tests, reuse them in browser tests, and delete test data after execution. This is an especially important real-world SDET framework skill.
