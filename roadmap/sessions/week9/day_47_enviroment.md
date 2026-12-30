# **Week 9 – Day 1: Environment Management – Local, QA, Staging and Production**



Environment & Test Data Management

40 min theory + 20 min coding



**Today's goal:** Learn how to configure a Playwright framework to execute the same automation tests against different environments without changing test code.

This is a critical real-world SDET topic because product-based companies usually maintain multiple environments, and automation must work reliably across them.

## **1. What is an environment?**

An environment is a separate setup where an application runs for a specific purpose.

For example, an e-commerce application may have:

- Local environment.
- Development environment.
- QA environment.
- Staging environment.
- Production environment.

Each environment can have a different URL, database, API endpoint, configuration and test data.

### **Real-world example**

Imagine we are testing an e-commerce application.

## **E-commerce application environments**

**Local**

Developer

[http://localhost:3000](http://localhost:3000?utm_source=chatgpt.com)

Developers run and test the application on their machines.

**Development**

DEV

[https://dev.shop.example.com](https://dev.shop.example.com?utm_source=chatgpt.com)

Developers integrate and validate new features.

**QA**

QA

[https://qa.shop.example.com](https://qa.shop.example.com?utm_source=chatgpt.com)

QA and SDET teams execute functional and automation tests.

**Staging**

Pre-production

[https://staging.shop.example.com](https://staging.shop.example.com?utm_source=chatgpt.com)

The team validates release readiness in a production-like setup.

**Production**

Live application

[https://shop.example.com](https://shop.example.com?utm_source=chatgpt.com)

Real customers use the application.

*The domains above are illustrative.*

## **2. Why do companies maintain multiple environments?**

Imagine a developer introduces a new checkout feature.

Should we immediately deploy it to the live application?

No. We generally validate changes in controlled environments before releasing them to customers.

A typical flow:

```plaintext
        Developer writes code
                 |
                 v
          Local Environment
                 |
                 v
        Development Environment
                 |
                 v
            QA Environment
                 |
          Automation Testing
                 |
                 v
          Staging Environment
                 |
       Regression / UAT / Release
                 |
                 v
         Production Environment
                 |
           Real Customers
```

### **Purpose of each environment**

| Environment | Purpose                                | Who primarily uses it?   |
| ----------- | -------------------------------------- | ------------------------ |
| Local       | Development and initial validation     | Developers               |
| Development | Integration and feature testing        | Developers               |
| QA          | Functional, API and automation testing | QA/SDET                  |
| Staging     | Production-like release validation     | QA, Product, DevOps      |
| Production  | Live application                       | Customers and operations |

**Important:** The exact environment names and deployment sequence vary between organizations. Some companies combine DEV and QA or have separate integration, performance and UAT environments.

## **3. Differences between environments**

Let's understand what can change between environments.

| Configuration   | QA                 | Staging                        | Production            |
| --------------- | ------------------ | ------------------------------ | --------------------- |
| Application URL | QA URL             | Staging URL                    | Live URL              |
| Database        | QA database        | Staging database               | Production database   |
| Test users      | Dedicated QA users | Controlled test users          | Real users            |
| Payment gateway | Sandbox            | Sandbox or controlled setup    | Live gateway          |
| Logging         | Detailed           | Controlled                     | Production monitoring |
| Data            | Test data          | Production-like or masked data | Real business data    |

### **Important SDET perspective**

The same test scenario should ideally run across multiple environments.

For example:

```plaintext
Test: Customer can login successfully

QA:
https://qa.shop.example.com/login

Staging:
https://staging.shop.example.com/login
```

The test logic should remain the same. Only the environment configuration should change.

This is one of the most important goals of environment management.

# **4. What is environment management in an automation framework?**

Environment management means maintaining environment-specific configuration separately from test logic.

Consider this bad approach:

```typescript
test('Login test', async ({ page }) => {

  await page.goto('https://qa.shop.example.com/login');

});
```

**Problem:** The URL is hardcoded.

If you want to run the same test in staging, you must change the code.

That creates unnecessary maintenance and can lead to mistakes.

### **Better approach**

Keep the environment URL in a separate configuration file.

```plaintext
playwright-framework/
│
├── config/
│   └── environments.ts
│
├── tests/
│   └── login.spec.ts
│
└── playwright.config.ts
```

Now the test can read the URL from configuration.

# **5. Create environment configuration using TypeScript**

Today's practical: We will create a configuration that supports Local, QA, Staging and Production.

### **Step 1 – Create&#x20;**`config/environments.ts`

```typescript
export type Environment = 'local' | 'qa' | 'staging' | 'prod';

type EnvironmentConfig = {
  baseURL: string;
  apiURL: string;
};

const environments: Record<Environment, EnvironmentConfig> = {

  local: {
    baseURL: 'http://localhost:3000',
    apiURL: 'http://localhost:3000/api'
  },

  qa: {
    baseURL: 'https://qa.shop.example.com',
    apiURL: 'https://qa-api.shop.example.com'
  },

  staging: {
    baseURL: 'https://staging.shop.example.com',
    apiURL: 'https://staging-api.shop.example.com'
  },

  prod: {
    baseURL: 'https://shop.example.com',
    apiURL: 'https://api.shop.example.com'
  }

};

export function getEnvironmentConfig(): EnvironmentConfig {

  const environment = (process.env.TEST_ENV || 'qa') as Environment;

  const config = environments[environment];

  if (!config) {
    throw new Error(
      `Invalid TEST_ENV: ${environment}. Valid values: local, qa, staging, prod`
    );
  }

  return config;

}
```

### **Understand the code**

**1. Environment type**

```typescript
export type Environment = 'local' | 'qa' | 'staging' | 'prod';
```

This restricts supported environment names.

**2. Environment configuration**

```typescript
const environments: Record<Environment, EnvironmentConfig>
```

This ensures every supported environment has the expected configuration properties.

**3. Read environment variable**

```typescript
process.env.TEST_ENV
```

This reads the environment selected when executing the tests.

**4. Default environment**

```typescript
process.env.TEST_ENV || 'qa'
```

If no environment is supplied, QA is selected.

**5. Validation**

If an unsupported environment is supplied, we throw an error rather than silently using an incorrect configuration.

## **6. Connect environment configuration with Playwright**

Now let's use the environment configuration in `playwright.config.ts`.

```typescript
import { defineConfig } from '@playwright/test';

import { getEnvironmentConfig } from './config/environments';

const envConfig = getEnvironmentConfig();

export default defineConfig({

  testDir: './tests',

  use: {
    baseURL: envConfig.baseURL,
    headless: true
  }

});
```

Now Playwright gets its base URL dynamically.

### **Use baseURL in tests**

File: `tests/login.spec.ts`

```typescript
import { test, expect } from '@playwright/test';

test('Login page should load', async ({ page }) => {

  await page.goto('/login');

  await expect(page).toHaveURL(/login/);

});
```

Notice something important:

We don't mention QA, staging or production in this test.

The test simply uses:

```typescript
await page.goto('/login');
```

Playwright resolves this relative URL against the configured `baseURL`.

This is what makes the test reusable.

# **7. How to execute tests in different environments**

We can select the environment at execution time.

### **Local environment**

```bash
TEST_ENV=local npx playwright test
```

### **QA environment**

```bash
TEST_ENV=qa npx playwright test
```

### **Staging environment**

```bash
TEST_ENV=staging npx playwright test
```

### **Production environment**

```bash
TEST_ENV=prod npx playwright test
```

For Windows PowerShell, use:

```powershell
$env:TEST_ENV="qa"
npx playwright test
```

For staging:

```powershell
$env:TEST_ENV="staging"
npx playwright test
```

For production:

```powershell
$env:TEST_ENV="prod"
npx playwright test
```

**How environment selection works**

```plaintext
TEST_ENV=staging
        |
        v
environments.ts
        |
        v
Staging configuration
        |
        v
playwright.config.ts
        |
        v
baseURL = staging URL
        |
        v
Same Playwright tests execute
```

# **8. Real-world SDET scenario – Same test, multiple environments**

Suppose we have a login test.

We want to execute it in QA and Staging.

| Test scenario               | QA      | Staging |
| --------------------------- | ------- | ------- |
| Login with valid user       | Execute | Execute |
| Login with invalid password | Execute | Execute |
| Locked user login           | Execute | Execute |
| Login page validation       | Execute | Execute |

We should not create separate test files like:

```plaintext
login-qa.spec.ts
login-staging.spec.ts
```

Instead, use one test file and change the environment configuration.

### **Why?**

1. No duplicated test code.
2. Easier maintenance.
3. Consistent test coverage.
4. Easier CI/CD integration.
5. Less risk of environment-specific code differences.

### **Important production safety**

Production automation needs special care.

- Never run destructive tests against production.
- Do not create or delete real customer accounts.
- Do not submit real payments.
- Use approved test accounts and controlled test scenarios.
- Restrict production test execution through CI/CD permissions.
- Prefer read-only smoke tests unless explicitly authorized.

In many companies, the complete regression suite runs in QA or staging, while production receives only carefully controlled smoke checks.

# **9. Environment configuration vs test data**

These two concepts are related but different.

| Environment configuration          | Test data                        |
| ---------------------------------- | -------------------------------- |
| Defines where the application runs | Defines which data the test uses |
| Base URL                           | Email address                    |
| API URL                            | Password                         |
| Environment name                   | Product details                  |
| Database connection settings       | Customer account                 |
| Payment gateway endpoint           | Cart contents                    |

Example:

```plaintext
Environment:
QA

Application URL:
https://qa.shop.example.com

Test data:
Email: qa-user@example.com
Product: Laptop
Quantity: 2
```

**Remember:** Environment tells us where to execute. Test data tells us what data to use.

We will study test data management in detail from Day 3 onward.

# **10. Coding and revision – Create environment config**

Today's 20-minute practical

### **Assignment**

Create a Playwright framework that supports:

1. Local environment.
2. QA environment.
3. Staging environment.
4. Production environment.
5. Dynamic environment selection.
6. Invalid environment validation.
7. One login test that runs without environment-specific code.

### **Complete solution**

**Project structure**

```plaintext
playwright-framework/
│
├── config/
│   └── environments.ts
│
├── tests/
│   └── login.spec.ts
│
├── playwright.config.ts
│
└── package.json
```

**File 1:&#x20;**`config/environments.ts`

```typescript
type Environment = 'local' | 'qa' | 'staging' | 'prod';

type EnvironmentConfig = {
  baseURL: string;
};

const environments: Record<Environment, EnvironmentConfig> = {

  local: {
    baseURL: 'http://localhost:3000'
  },

  qa: {
    baseURL: 'https://qa.shop.example.com'
  },

  staging: {
    baseURL: 'https://staging.shop.example.com'
  },

  prod: {
    baseURL: 'https://shop.example.com'
  }

};

export function getEnvironmentConfig(): EnvironmentConfig {

  const environment = process.env.TEST_ENV || 'qa';

  if (!(environment in environments)) {
    throw new Error(`Unsupported environment: ${environment}`);
  }

  return environments[environment as Environment];

}
```

**File 2:&#x20;**`playwright.config.ts`

```typescript
import { defineConfig } from '@playwright/test';

import { getEnvironmentConfig } from './config/environments';

const environmentConfig = getEnvironmentConfig();

export default defineConfig({

  testDir: './tests',

  use: {
    baseURL: environmentConfig.baseURL,
    headless: true
  }

});
```

**File 3:&#x20;**`tests/login.spec.ts`

```typescript
import { test, expect } from '@playwright/test';

test('Login page should open', async ({ page }) => {

  await page.goto('/login');

  await expect(page).toHaveURL(/login/);

});
```

### **Execution**

```bash
# QA
TEST_ENV=qa npx playwright test

# Staging
TEST_ENV=staging npx playwright test

# Local
TEST_ENV=local npx playwright test
```

### **Expected behavior**

| Command            | Selected base URL                  |
| ------------------ | ---------------------------------- |
| `TEST_ENV=local`   | `http://localhost:3000`            |
| `TEST_ENV=qa`      | `https://qa.shop.example.com`      |
| `TEST_ENV=staging` | `https://staging.shop.example.com` |
| `TEST_ENV=prod`    | `https://shop.example.com`         |

If you pass an unsupported environment:

```bash
TEST_ENV=uat npx playwright test
```

The configuration throws an error before test execution.

# **11. Interview questions and answers**

### **Q1. What is environment management in automation testing?**

Environment management is the process of maintaining environment-specific configurations such as application URLs, API endpoints, credentials and other settings separately from test logic.

### **Q2. Why do we need multiple environments?**

Different environments allow teams to develop, integrate, test and validate releases before deploying changes to production.

### **Q3. How do you run the same Playwright test in QA and Staging?**

I maintain environment-specific configuration in a separate TypeScript configuration file and select the environment using an environment variable such as `TEST_ENV`. Playwright reads the selected base URL from the configuration.

### **Q4. Why should we avoid hardcoding URLs in tests?**

Hardcoding URLs creates duplication and makes tests difficult to maintain. Centralized configuration allows the same test to execute against different environments without changing test code.

### **Q5. What is the difference between QA and Staging?**

QA is primarily used for functional and automation testing. Staging is generally a production-like environment used for final release validation and regression testing.

### **Q6. Should we execute automation tests in production?**

Only approved and carefully controlled tests should run in production. Typically, we execute read-only smoke tests and avoid destructive operations, real payments and changes to customer data.

### **Q7. What is the difference between environment configuration and test data?**

Environment configuration defines where the application runs, whereas test data defines the information used by the test, such as user accounts, products and orders.

### **Q8. How would you manage multiple environments in a Playwright framework?**

I would maintain centralized environment configuration, select the target environment through environment variables, validate the selected configuration and use Playwright's `baseURL` so test files remain environment-independent.

# **12. Quick revision notes**

| Topic                  | Key takeaway                         |
| ---------------------- | ------------------------------------ |
| Environment            | Separate application setup           |
| Local                  | Developer's machine                  |
| DEV                    | Feature development and integration  |
| QA                     | Functional and automation testing    |
| Staging                | Production-like release validation   |
| Production             | Live application                     |
| Environment management | Centralized configuration            |
| `baseURL`              | Base address for relative navigation |
| `process.env`          | Reads environment variables          |
| `TEST_ENV`             | Selects target environment           |
| Hardcoded URL          | Avoid inside test files              |

### **Important interview explanation**

**"How do you design environment management in your Playwright framework?"**

I maintain a centralized environment configuration file that contains environment-specific application and API URLs. I use environment variables to select Local, QA, Staging or Production. The selected configuration is loaded in `playwright.config.ts` and assigned to Playwright's `baseURL`. This allows the same automation tests to run across multiple environments without changing test code. I also validate environment names and apply additional execution safeguards for production.

# **13. Mini assessment**

**Week 9 Day 1 quiz**

0/5 answered

**1. What is the primary purpose of environment management?**

Generate random users

Manage application configurations across environments

Create screenshots

Manage locators

**2. Which Playwright setting is used for the base application URL?**

baseURL

testDir

timeout

reporter

**3. Which environment is generally used for final release validation?**

Local

Development

Staging

Production only

**4. What does process.env.TEST_ENV read?**

Browser name

Environment variable

Test result

Page locator

**5. Which practice is safest for production automation?**

Run all destructive tests

Use real customer payment details

Run controlled, approved smoke tests

Delete customer accounts

Submit answers

## **14. Day 1 completion checklist**

- Understand Local, DEV, QA, Staging and Production.
- Understand why companies maintain multiple environments.
- Create centralized environment configuration.
- Configure Playwright `baseURL`.
- Read environment variables using `process.env`.
- Run the same test against QA and Staging.
- Understand production automation safety.
- Explain environment management in an interview.

## **Next lesson**

**Week 9 Day 2 –&#x20;**`.env`**, dotenv, Secrets and Configuration Validation**

We will learn how to securely manage environment variables, application credentials, API keys and secrets, and execute the same Playwright tests against multiple environments without exposing sensitive information.
