# **Week 9 – Day 2:&#x20;**`.env`**, dotenv, Secrets and Configuration Validation**

**Today's goal:** Learn how to manage environment-specific configuration and sensitive credentials safely, then run the same Playwright tests against different environments without changing the test code.

## **1. Today's learning schedule**

| Time        | Topic                                           |
| ----------- | ----------------------------------------------- |
| 11:00–11:10 | Environment variables, `.env` and dotenv        |
| 11:10–11:25 | Implement configuration and validation          |
| 11:25–11:40 | SDET interview scenarios and security practices |
| 11:40–12:00 | Coding assignment and revision                  |

## **2. Environment variables: What and why?**

An **environment variable** is a key-value pair provided to an application from outside its source code.

For example:

```plaintext
TEST_ENV=qa
BASE_URL=https://qa.shop.example.com
USERNAME=testuser
PASSWORD=secret123
```

Why do we use them?

Imagine you have the same Playwright test suite running in QA and Staging.

Without environment variables, you might hardcode URLs:

```typescript
await page.goto('https://qa.shop.example.com/login');
```

Then change the code manually for Staging:

```typescript
await page.goto('https://staging.shop.example.com/login');
```

This creates unnecessary code changes and maintenance.

**Better approach:** Keep environment-specific values outside the test code.

```typescript
await page.goto('/login');
```

Playwright gets the correct base URL from configuration.

### **How the configuration works**

**Environment variables /&#x20;**`.env`**&#x20;file**

TEST_ENV, BASE_URL, USERNAME, PASSWORD

**Configuration loader and validator**

dotenv + TypeScript validation

**Playwright configuration**

baseURL, credentials, timeouts, etc.

**Same automated test suite**

QA / Staging

## **3. What is a&#x20;**`.env`**&#x20;file?**

A `.env` file stores environment variables in a simple text format.

Example:

```dotenv
TEST_ENV=qa

QA_BASE_URL=https://qa.shop.example.com
STAGING_BASE_URL=https://staging.shop.example.com

QA_API_URL=https://qa-api.shop.example.com
STAGING_API_URL=https://staging-api.shop.example.com

QA_USERNAME=testuser
QA_PASSWORD=your-local-test-password
```

**Important points:**

- `.env` is commonly used for local development.
- It keeps configuration outside your test code.
- It can contain sensitive values, so it must not be committed to Git.
- Different environments can use different configuration values.
- Never put real production passwords or customer credentials in a local `.env` file.

### `.env`**&#x20;vs environment variables**

| Environment variables               | `.env` file                          |
| ----------------------------------- | ------------------------------------ |
| Provided by OS, shell or CI/CD      | Text file containing key-value pairs |
| Available through `process.env`     | Loaded into `process.env` by dotenv  |
| Can be configured directly in CI/CD | Commonly used for local development  |
| No file required                    | Requires a file                      |

## **4. What is dotenv?**

**dotenv** is a Node.js package that loads variables from a `.env` file into `process.env`.

Without dotenv, Node.js does not automatically load values from `.env`.

### **Step 1: Install dotenv**

```bash
npm install dotenv
```

For TypeScript projects, ensure Node.js types are installed:

```bash
npm install -D @types/node
```

Playwright projects often already include `@types/node`.

### **Step 2: Load dotenv**

You have two common approaches.

**Approach A – Import dotenv/config**

```typescript
import 'dotenv/config';

console.log(process.env.TEST_ENV);
```

**Approach B – Use dotenv.config()**

```typescript
import dotenv from 'dotenv';

dotenv.config();

console.log(process.env.TEST_ENV);
```

Both approaches load `.env` from the current working directory by default.



Important

&#x20;Load dotenv before accessing `process.env` values that depend on `.env`.



## **5. Protect secrets using&#x20;**`.gitignore`

Suppose your `.env` file contains:

```dotenv
QA_USERNAME=testuser
QA_PASSWORD=your-secret-password
```

If you push this file to GitHub, other people who can access the repository may see those credentials.

We should prevent this.

### **Add the following to&#x20;**`.gitignore`

```gitignore
# Environment secrets
.env
.env.*
!.env.example

# Playwright authentication state
playwright/.auth/

# Test artifacts
test-results/
playwright-report/
```

### **Create&#x20;**`.env.example`

This file acts as a template for other developers.

```dotenv
TEST_ENV=qa

QA_BASE_URL=https://qa.shop.example.com
STAGING_BASE_URL=https://staging.shop.example.com

QA_USERNAME=replace-with-test-username
QA_PASSWORD=replace-with-test-password
```

| File           | Commit to Git? |
| -------------- | -------------- |
| `.env`         | No             |
| `.env.example` | Yes            |
| `.gitignore`   | Yes            |

The `.env.example` file must contain placeholders, never actual secrets.

## **6. Configuration validation – Very important for SDETs**

Consider this situation:

Your automation suite starts, but `TEST_ENV` contains an invalid value:

```dotenv
TEST_ENV=stagging
```

The correct value should be `staging`.

Without validation, your test suite might use incorrect configuration or fail later with a confusing error.

**Configuration validation** means checking required values and their formats before executing tests.

We should validate:

1. Is the environment supported?
2. Is the base URL present?
3. Is the URL valid?
4. Are required credentials present?
5. Are secrets kept out of logs and error messages?

### **Step 1: Create the environment configuration**

Project structure:

```plaintext
automation-framework/
│
├── config/
│   └── env.ts
│
├── tests/
│   └── login.spec.ts
│
├── .env
├── .env.example
├── .gitignore
├── playwright.config.ts
└── package.json
```

### **Step 2: Create&#x20;**`config/env.ts`

This is a complete TypeScript example with validation.

```typescript
export type Environment = 'qa' | 'staging';

interface EnvironmentConfig {
  baseURL: string;
  apiURL: string;
  username: string;
  password: string;
}

function getRequiredValue(key: string): string {
  const value = process.env[key]?.trim();

  if (!value) {
    throw new Error(
      `Missing required environment variable: ${key}`
    );
  }

  return value;
}

function getValidUrl(key: string): string {
  const value = getRequiredValue(key);

  try {
    const url = new URL(value);

    if (!['http:', 'https:'].includes(url.protocol)) {
      throw new Error();
    }

    return url.toString().replace(/\/$/, '');
  } catch {
    throw new Error(
      `Invalid URL format in environment variable: ${key}`
    );
  }
}

export function getEnvironmentConfig(): EnvironmentConfig {
  const environment = process.env.TEST_ENV?.trim() || 'qa';

  if (environment !== 'qa' && environment !== 'staging') {
    throw new Error(
      'Invalid TEST_ENV. Supported values: qa, staging'
    );
  }

  const prefix = environment.toUpperCase();

  return {
    baseURL: getValidUrl(`${prefix}_BASE_URL`),
    apiURL: getValidUrl(`${prefix}_API_URL`),
    username: getRequiredValue(`${prefix}_USERNAME`),
    password: getRequiredValue(`${prefix}_PASSWORD`)
  };
}
```

**What is happening here?**

| Function                 | Responsibility                               |
| ------------------------ | -------------------------------------------- |
| `getRequiredValue()`     | Checks that a variable exists                |
| `getValidUrl()`          | Checks whether a URL is valid                |
| `getEnvironmentConfig()` | Selects and validates the environment        |
| `EnvironmentConfig`      | Defines the expected configuration structure |

Notice that we do not print credential values in errors.

## **7. Connect environment configuration to Playwright**

### `playwright.config.ts`

```typescript
import 'dotenv/config';

import { defineConfig } from '@playwright/test';
import { getEnvironmentConfig } from './config/env';

const env = getEnvironmentConfig();

export default defineConfig({
  testDir: './tests',

  use: {
    baseURL: env.baseURL,
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure'
  },

  reporter: [
    ['list'],
    ['html', { open: 'never' }]
  ]
});
```

The important line is:

```typescript
baseURL: env.baseURL
```

Playwright now knows which environment it should use.

### `tests/login.spec.ts`

```typescript
import { test, expect } from '@playwright/test';
import { getEnvironmentConfig } from '../config/env';

const env = getEnvironmentConfig();

test('User should login successfully', async ({ page }) => {
  await page.goto('/login');

  await page.getByLabel('Email').fill(env.username);

  await page.getByLabel('Password').fill(env.password);

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await expect(page).toHaveURL(/dashboard/);
});
```

This is the key benefit: **the test code does not need to change when switching environments.**

The labels and URL in this example are illustrative; adapt them to your application's actual UI.

## **8. Run the same test in different environments**

### **QA environment**

```bash
TEST_ENV=qa npx playwright test
```

### **Staging environment**

```bash
TEST_ENV=staging npx playwright test
```

### **Windows PowerShell**

QA:

```powershell
$env:TEST_ENV="qa"
npx playwright test
```

Staging:

```powershell
$env:TEST_ENV="staging"
npx playwright test
```

**What happens when you switch environments?**

**QA**

QA URL + QA credentials

TEST_ENV=qa

**Staging**

Staging URL + staging credentials

TEST_ENV=staging

Same test code. No manual code changes.

## **9. How do we manage secrets in CI/CD?**

In real product companies, automation tests run through pipelines such as GitHub Actions, Jenkins or GitLab CI.

We should not commit credentials into source code or pipeline YAML files.

Instead, use the CI/CD platform's protected secret storage.

For example, in GitHub Actions:

```yaml
- name: Run Playwright tests
  run: npx playwright test
  env:
    TEST_ENV: qa
    QA_USERNAME: ${{ secrets.QA_USERNAME }}
    QA_PASSWORD: ${{ secrets.QA_PASSWORD }}
    QA_BASE_URL: ${{ vars.QA_BASE_URL }}
    QA_API_URL: ${{ vars.QA_API_URL }}
```

Here:

- `secrets.QA_USERNAME` stores a sensitive username.
- `secrets.QA_PASSWORD` stores a sensitive password.
- `vars.QA_BASE_URL` stores a non-sensitive configuration value.
- CI/CD injects these values into the test process.

**Interview point:** Local `.env` files are useful for development. CI/CD environments should inject secrets through protected secret-management facilities.

Never print credentials in logs, screenshots, reports, traces or debugging output. Restrict access to test artifacts as well.

## **10. Important SDET scenario**

**Interviewer:** Your automation suite runs successfully on your local machine but fails in the QA pipeline. How would you investigate?

A good troubleshooting approach:

1. Verify that `TEST_ENV` is set correctly.
2. Check whether the expected variables are available in the pipeline.
3. Verify that dotenv is loaded before configuration is read.
4. Check that the QA URL is correct and reachable.
5. Validate that test credentials are configured and not expired.
6. Check whether the pipeline can access the application and API.
7. Check whether the test account or data has been changed by another execution.
8. Inspect Playwright reports and traces without exposing secrets.

**Important:** Never solve a pipeline configuration problem by hardcoding credentials into the test.

# **11. Practical assignment – Complete solution**

**Assignment:** Configure Playwright to run the same login test in QA and Staging.

### **Files to create**

```plaintext

automation-framework/
├── config/
│   └── env.ts
├── tests/
│   └── login.spec.ts
├── .env
├── .env.example
├── .gitignore
└── playwright.config.ts

```

### `.env`

```dotenv
TEST_ENV=qa

QA_BASE_URL=https://qa.shop.example.com
QA_API_URL=https://qa-api.shop.example.com
QA_USERNAME=testuser
QA_PASSWORD=local-test-password

STAGING_BASE_URL=https://staging.shop.example.com
STAGING_API_URL=https://staging-api.shop.example.com
STAGING_USERNAME=staginguser
STAGING_PASSWORD=staging-test-password
```

These are illustrative values. Use approved test environments and credentials.

### `.env.example`

```dotenv
TEST_ENV=qa

QA_BASE_URL=
QA_API_URL=
QA_USERNAME=
QA_PASSWORD=

STAGING_BASE_URL=
STAGING_API_URL=
STAGING_USERNAME=
STAGING_PASSWORD=
```

### `.gitignore`

```gitignore
.env
.env.*
!.env.example

playwright/.auth/
test-results/
playwright-report/
```

### `config/env.ts`

Use the validated implementation from Section 6.

### `playwright.config.ts`

Use the Playwright configuration from Section 7.

### `tests/login.spec.ts`

Use the login test from Section 7.

### **Expected execution**

| Command                                | Expected environment |
| -------------------------------------- | -------------------- |
| `TEST_ENV=qa npx playwright test`      | QA                   |
| `TEST_ENV=staging npx playwright test` | Staging              |

**Assignment success criteria:**

- Same test runs in both environments.
- No URLs are hardcoded in test files.
- No passwords are committed to Git.
- Invalid environment names fail early.
- Missing credentials produce clear errors without revealing secret values.

# **12. Interview questions and answers**

**Q1. What is an environment variable?**

An environment variable is a key-value pair provided externally to an application. It helps configure applications without hardcoding environment-specific values.

**Q2. What is dotenv?**

dotenv is a Node.js package that reads values from a `.env` file and loads them into `process.env`.

**Q3. Why should we not commit&#x20;**`.env`**&#x20;files?**

They may contain sensitive information such as usernames, passwords, API keys and tokens. Committing them can expose secrets.

**Q4. What is the difference between&#x20;**`.env`**&#x20;and&#x20;**`.env.example`**?**

`.env` contains actual local configuration and possibly secrets. `.env.example` contains placeholder values and acts as a template for developers.

**Q5. How do you execute the same Playwright suite in QA and Staging?**

I maintain a centralized environment configuration, read the environment from `process.env`, and configure Playwright's `baseURL`. I then execute the suite with the appropriate `TEST_ENV` value.

**Q6. How do you manage credentials in CI/CD?**

I use protected pipeline secrets or an approved secret manager. Credentials are injected at runtime rather than stored in source code.

**Q7. What is fail-fast configuration validation?**

It means validating required configuration before test execution so missing or invalid values produce an immediate, meaningful error rather than causing confusing failures later.

**Q8. Can dotenv manage production secrets securely?**

dotenv can load local environment values, but it is not itself a secure secret-management system. For production pipelines, I use protected CI/CD secrets or a dedicated secret manager.

# **13. Quick revision notes**

| Concept                  | Remember                                    |
| ------------------------ | ------------------------------------------- |
| Environment variable     | External key-value configuration            |
| `.env`                   | Local environment configuration file        |
| dotenv                   | Loads `.env` into `process.env`             |
| `process.env`            | Access environment variables in Node.js     |
| `.gitignore`             | Prevents local secrets from being committed |
| `.env.example`           | Safe configuration template                 |
| Configuration validation | Checks required values before execution     |
| CI/CD secrets            | Protected credentials injected at runtime   |
| Fail fast                | Detect configuration problems early         |

## **14. Knowledge assessment**

**Week 9 Day 2 Quiz**

0/5 answered

**1. What does dotenv do?**

Runs Playwright tests

Loads .env values into process.env

Creates browser contexts

**2. Which file should normally not be committed to Git?**

.env

playwright.config.ts

.env.example

**3. Where should CI/CD passwords be stored?**

Inside test files

In committed YAML text

In protected CI/CD secrets

**4. What is the benefit of configuration validation?**

Makes tests execute faster automatically

Detects missing or invalid configuration before tests run

Removes the need for assertions

**5. How do you select the staging environment in Bash?**

TEST_ENV=staging npx playwright test

npx playwright test --staging

dotenv staging

Submit answers

## **15. Day 2 completion checklist**

- Understand environment variables and `.env`.
- Understand dotenv and `process.env`.
- Create `.env` and `.env.example`.
- Configure `.gitignore`.
- Implement TypeScript environment validation.
- Connect configuration to Playwright.
- Run the same test in QA and Staging.
- Understand CI/CD secret management.
- Complete the quiz.

**Interview takeaway:** A good SDET framework should separate test logic from environment configuration, validate configuration before execution, and protect sensitive credentials.

**Next lesson: Week 9 Day 3 – Static vs Dynamic Test Data and Faker.** We'll learn how to generate unique test users and avoid duplicate-data failures in automation.
