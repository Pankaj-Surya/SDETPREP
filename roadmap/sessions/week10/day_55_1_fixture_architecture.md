# Playwright Fixture Architecture: POM, Database Connections, Workers, Global Setup and CI Sharding

## 1. POM Fixtures: Test-Scoped or Worker-Scoped?

A common question when designing a Playwright framework is:

**If I inject POM objects such as LoginPage and CartPage through fixtures, should they also be worker-scoped instead of test-scoped?**

The answer is **No. POM objects should generally remain test-scoped.**

Different resources should have different fixture scopes depending on their lifecycle and isolation requirements.

### Recommended fixture scope

| Resource | Recommended scope | Reason |
|---|---|---|
| LoginPage | Test | Uses the current test's Page |
| CartPage | Test | Must remain isolated per test |
| Browser context | Test | Provides test isolation |
| Page | Test | Each test needs its own page |
| Database connection | Worker | Reused by tests within a worker |
| Worker-specific test account | Worker | Can be reused within a worker if safe |
| Test data | Test | Prevents shared-state conflicts |
| API request context | Depends on usage | Test or worker depending on isolation requirements |

**Important principle:**

- Test-scoped resources provide isolation.
- Worker-scoped resources provide reuse within a worker.
- Global setup handles one-time initialization for a Playwright invocation.

A test-scoped fixture can depend on a worker-scoped fixture.

For example, a test-scoped `CartPage` can use the test's `Page`, while a test-scoped data fixture can use a worker-scoped database connection.

---

## 2. Understanding Playwright Fixture Scopes

### A. Test-scoped fixture

A test-scoped fixture is created for each test that uses it and cleaned up after that test.

Example:

```ts
import { test as base } from '@playwright/test';

type TestFixtures = {
  testOrder: {
    orderId: number;
  };
};

export const test = base.extend<TestFixtures>({
  testOrder: async ({}, use) => {
    console.log('Creating test order');

    const order = {
      orderId: Math.floor(Math.random() * 100000)
    };

    await use(order);

    console.log('Cleaning up test order');
  }
});
```

If five tests use this fixture, it is initialized separately for each test.

**Use cases:**
- POM objects.
- Test-specific users or orders.
- Test-specific database records.
- Browser contexts and pages.
- Test-specific API request contexts.

### B. Worker-scoped fixture

A worker-scoped fixture is created once per worker process and reused by tests assigned to that worker.

Example:

```ts
import { test as base } from '@playwright/test';

type WorkerFixtures = {
  workerUser: {
    username: string;
    password: string;
  };
};

export const test = base.extend<{}, WorkerFixtures>({
  workerUser: [
    async ({}, use, workerInfo) => {
      const user = {
        username: `worker-${workerInfo.workerIndex}@example.com`,
        password: 'Test@123'
      };

      await use(user);
    },
    { scope: 'worker' }
  ]
});
```

**Use cases:**
- Worker-specific database connection.
- Worker-specific API client.
- Worker-specific account.
- Expensive reusable resources that are safe to share within a worker.

**Important:** A worker-scoped resource is not shared across different workers. Each worker has its own instance.

If a worker is restarted, its worker-scoped fixtures are initialized again.

---

## 3. Can Test-Scoped POM Fixtures Depend on Worker-Scoped Fixtures?

Yes.

This is a recommended architecture.

A test-scoped fixture can depend on a worker-scoped fixture. Playwright initializes the worker-scoped dependency first and reuses it for the dependent test fixtures in that worker.

### Example architecture

```text
                    Playwright
                        |
             -----------------------
             |                     |
          Worker 0               Worker 1
             |                     |
        DB Connection          DB Connection
             |                     |
       ----------------      ----------------
       |       |      |      |       |      |
      Test 1  Test 2 Test 3 Test 4  Test 5 Test 6
       |       |      |      |       |      |
     Login   Login  Login  Login   Login  Login
     Page    Page   Page   Page    Page   Page
       |       |      |      |       |      |
     Cart    Cart   Cart   Cart    Cart   Cart
     Page    Page   Page   Page    Page   Page
```

Each worker has its own database connection.

Each test gets its own POM instances, page and browser context.

---

## 4. Implementing POM Fixtures

### Project structure

```text
project/
│
├── pages/
│   ├── LoginPage.ts
│   └── CartPage.ts
│
├── fixtures/
│   └── fixtures.ts
│
├── tests/
│   └── login.spec.ts
│
├── db/
│   └── database.ts
│
└── playwright.config.ts
```

### LoginPage.ts

```ts
import { Page } from '@playwright/test';

export class LoginPage {
  constructor(private page: Page) {}

  async navigate() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.page.locator('#email').fill(email);
    await this.page.locator('#password').fill(password);
    await this.page.locator('#login').click();
  }
}
```

### CartPage.ts

```ts
import { Page } from '@playwright/test';

export class CartPage {
  constructor(private page: Page) {}

  async navigate() {
    await this.page.goto('/cart');
  }

  async getCartTitle() {
    return this.page.locator('h1').textContent();
  }
}
```

### Database connection example

```ts
// db/database.ts

import { Pool } from 'pg';

export function connectToDatabase() {
  const pool = new Pool({
    connectionString: process.env.DATABASE_URL
  });

  return pool;
}
```

This example uses PostgreSQL's `pg` package. Other databases will have different connection APIs.

### fixtures.ts

```ts
import {
  test as base
} from '@playwright/test';

import { LoginPage } from '../pages/LoginPage';
import { CartPage } from '../pages/CartPage';
import { connectToDatabase } from '../db/database';

type WorkerFixtures = {
  db: ReturnType<typeof connectToDatabase>;
};

type TestFixtures = {
  loginPage: LoginPage;
  cartPage: CartPage;
};

export const test = base.extend<TestFixtures, WorkerFixtures>({
  // Worker-scoped database connection
  db: [
    async ({}, use) => {
      const db = connectToDatabase();

      await db.query('SELECT 1');

      await use(db);

      await db.end();
    },
    { scope: 'worker' }
  ],

  // Test-scoped LoginPage
  loginPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);

    await use(loginPage);
  },

  // Test-scoped CartPage
  cartPage: async ({ page }, use) => {
    const cartPage = new CartPage(page);

    await use(cartPage);
  }
});

export { expect } from '@playwright/test';
```

### Using the fixtures in a test

```ts
import { test, expect } from '../fixtures/fixtures';

test('Login test', async ({ loginPage }) => {
  await loginPage.navigate();

  await loginPage.login(
    'test@example.com',
    'Test@123'
  );
});

test('Cart page test', async ({ cartPage }) => {
  await cartPage.navigate();

  await expect(
    cartPage.getCartTitle()
  ).resolves.toContain('Cart');
});
```

### Using the worker-scoped database connection in a test-scoped fixture

```ts
type TestFixtures = {
  testData: {
    userId: number;
  };
};

export const test = base.extend<TestFixtures, WorkerFixtures>({
  db: [
    async ({}, use) => {
      const db = connectToDatabase();

      await use(db);

      await db.end();
    },
    { scope: 'worker' }
  ],

  testData: async ({ db }, use) => {
    const result = await db.query(
      'SELECT id FROM users LIMIT 1'
    );

    await use({
      userId: result.rows[0].id
    });
  }
});
```

Here:

- `db` is created once per worker.
- `testData` is created separately for each test.
- Each test can query using the same worker's database connection pool.

**Important:** Use a connection pool that safely supports concurrent queries. Avoid sharing mutable transaction state between tests. Also, a test-specific data fixture should create or select data that is genuinely isolated for that test, rather than relying on an arbitrary first database record.

---

## 5. Global Setup vs Worker-Scoped Database Connection

Another important question:

**Can we use global setup once for the database connection and disconnection, then reuse that variable for querying instead of using a worker-scoped database connection fixture?**

The answer is: **Global setup is useful for initialization, but a live JavaScript database connection cannot simply be shared with Playwright workers.**

### Why?

Playwright workers run as separate processes.

Each process has its own memory space.

A JavaScript variable created in global setup is not automatically available inside those worker processes.

### Global setup is suitable for:

- Checking database connectivity.
- Preparing the test environment.
- Running database migrations.
- Seeding reference data.
- Creating common test prerequisites.
- Verifying application availability.

### Worker-scoped fixtures are suitable for:

- Creating database connections or pools.
- Reusing database connections across tests in the same worker.
- Executing queries.
- Cleaning up worker-specific resources.

### Recommended architecture

```text
             Playwright Global Setup
                       |
              Initialize Environment
                       |
              Verify DB Connectivity
                       |
              Prepare Common Data
                       |
                 Close DB Check
                       |
              -------------------
              |                 |
           Worker 0          Worker 1
              |                 |
         DB Connection     DB Connection
              |                 |
          Test 1, 2, 3       Test 4, 5, 6
              |                 |
          Close DB           Close DB
              |                 |
              -------------------
                       |
             Global Teardown
                       |
             Clean Global Resources
```

### Example: Global setup

```ts
// global-setup.ts

import { connectToDatabase } from './db/database';

async function globalSetup() {
  const db = connectToDatabase();

  try {
    await db.query('SELECT 1');

    console.log('Database is available');

    // Run required environment initialization here.
  } finally {
    await db.end();
  }
}

export default globalSetup;
```

### Example: Playwright configuration

```ts
// playwright.config.ts

import { defineConfig } from '@playwright/test';

export default defineConfig({
  globalSetup: './global-setup.ts',

  workers: 4,

  use: {
    baseURL: 'https://example.com'
  }
});
```

### Example: Worker-scoped connection

```ts
db: [
  async ({}, use) => {
    const db = connectToDatabase();

    try {
      await db.query('SELECT 1');

      await use(db);
    } finally {
      await db.end();
    }
  },
  { scope: 'worker' }
]
```

**Key difference:**

| Global setup | Worker-scoped fixture |
|---|---|
| Runs once per Playwright invocation | Runs once per worker |
| Initializes environment | Provides reusable worker resource |
| Does not share live JS variables with workers | Available to tests in that worker |
| Suitable for migrations and seed data | Suitable for database querying |
| Global teardown handles global cleanup | Fixture teardown closes worker resources |

---

## 6. How Does This Work with Parallel Execution?

Suppose you have 100 tests and configure four workers.

```ts
// playwright.config.ts

import { defineConfig } from '@playwright/test';

export default defineConfig({
  workers: 4
});
```

Playwright distributes tests across workers.

```text
                 Playwright
                     |
          -----------------------
          |      |      |       |
        W0      W1     W2      W3
          |      |      |       |
        DB0    DB1    DB2     DB3
          |      |      |       |
        Tests  Tests  Tests   Tests
```

Each worker:

1. Creates its own database connection.
2. Reuses the connection for its assigned tests.
3. Creates separate test-scoped fixtures for each test.
4. Closes its database connection when the worker shuts down.

### Important considerations

- More workers mean more database connections.
- The database must support concurrent connections.
- Tests should not depend on execution order.
- Avoid sharing mutable data between tests.
- Use unique users, orders and transactions.
- Handle worker restarts and fixture recreation correctly.

### Example connection calculation

If you have four workers and each worker creates one connection pool:

```text
4 workers × 1 pool per worker = 4 pools
```

If each pool permits up to 5 connections, the theoretical maximum is:

```text
4 × 5 = 20 database connections
```

A pool may create connections lazily, so the actual number can be lower.

---

## 7. Sharding in CI: Does It Affect Fixture Architecture?

**No. Sharding does not change the fixture lifecycle or make POM objects worker-scoped.**

Sharding divides the test suite across multiple independent CI jobs.

Workers execute tests in parallel inside each shard.

### Difference between workers and shards

| Workers | Shards |
|---|---|
| Parallel execution within one Playwright process | Splits tests across separate Playwright invocations |
| Usually runs on the same machine/CI job | Usually runs across separate CI jobs or machines |
| Each worker has its own worker-scoped fixtures | Each shard creates its own workers and fixtures |
| Controlled using `--workers` | Controlled using `--shard` |

### Example: Four shards with four workers each

Suppose you have 1,000 tests.

```text
                    CI Pipeline
                         |
        -------------------------------------
        |          |          |             |
      Shard 1    Shard 2    Shard 3       Shard 4
        |          |          |             |
      250 tests  250 tests  250 tests     250 tests
        |          |          |             |
      4 workers  4 workers  4 workers     4 workers
        |          |          |             |
      DB pools   DB pools   DB pools      DB pools
```

Total workers:

```text
4 shards × 4 workers = 16 workers
```

If each worker creates one database connection pool, there can be up to 16 pools across the pipeline.

### Important: Global setup runs once per shard

If there are four shards, there are four independent Playwright invocations.

Therefore:

```text
4 shards = 4 global setup executions
```

Each shard has its own:

- Global setup.
- Worker processes.
- Worker-scoped fixtures.
- Test-scoped fixtures.
- Global teardown.

A global setup variable or database connection cannot be shared across shards.

If initialization must happen exactly once for the entire pipeline, create a separate CI initialization job and make the shard jobs depend on it.

---

## 8. Implementing Playwright Sharding

### Shard commands

```bash
npx playwright test --shard=1/4
```

```bash
npx playwright test --shard=2/4
```

```bash
npx playwright test --shard=3/4
```

```bash
npx playwright test --shard=4/4
```

Each command executes its assigned portion of the suite.

You can combine sharding with workers:

```bash
npx playwright test --shard=1/4 --workers=4
```

### GitHub Actions example

```yaml
name: Playwright Tests

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false

      matrix:
        shardIndex: [1, 2, 3, 4]

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Run Playwright tests
        run: >
          npx playwright test
          --shard=${{ matrix.shardIndex }}/4
          --workers=4
```

This example shows the sharding execution pattern. A production workflow should also upload each shard's report as an artifact and merge reports in a dependent job.

---

## 9. Handling Reports from Multiple Shards

Each shard generates its own test report.

You should not allow multiple shards to overwrite the same report output.

A recommended approach is to use Playwright's blob reporter.

### Playwright configuration

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  reporter: [
    ['blob']
  ],

  workers: 4
});
```

Each shard produces a blob report.

Upload each shard's report as a separate CI artifact.

After all shard jobs finish, download the reports into a common directory and merge them:

```bash
npx playwright merge-reports ./all-blob-reports
```

You can configure the merge job to generate an HTML report:

```bash
npx playwright merge-reports --reporter html ./all-blob-reports
```

This produces a consolidated report across all shards.

---

## 10. Test Data Isolation Across Workers and Shards

This is one of the most important concerns in a distributed Playwright framework.

Imagine two tests update the same shopping cart.

```text
Worker 1                  Worker 2
   |                         |
Update Cart A             Update Cart A
   |                         |
   -------- Conflict --------
```

Possible problems:

- Incorrect cart quantity.
- Unexpected order totals.
- Tests failing randomly.
- Database race conditions.
- Tests passing locally but failing in CI.

### Recommended solution: Unique test data

Use unique test data for each test.

For example:

```ts
const uniqueEmail =
  `test-${process.env.SHARD_INDEX}-${workerInfo.workerIndex}-${uniqueId}@example.com`;
```

Here, `uniqueId` must come from a reliable unique-ID generator.

You can also use a naming strategy based on:

- CI run ID.
- Shard index.
- Worker index.
- Test ID.

Do not assume that worker indexes are globally unique across shards. Worker indexes are local to a Playwright invocation.

### Test data strategy

| Data | Recommended strategy |
|---|---|
| User account | Unique per test or safely partitioned |
| Shopping cart | Unique per test |
| Order | Unique per test |
| Payment transaction | Unique per test |
| Reference product data | Shared only if read-only |
| Database connection | Worker-scoped |
| Database transaction | Usually test-scoped |

---

## 11. Important Pitfalls to Avoid

1. **Making all fixtures worker-scoped:** This can cause POM objects, pages and mutable test data to be shared incorrectly.

2. **Sharing live connections from global setup:** Workers are separate processes and cannot access the same in-memory JavaScript variable.

3. **Running global setup multiple times without considering side effects:** Each shard invokes it independently.

4. **Using the same test account across shards:** Concurrent modifications can cause data conflicts.

5. **Ignoring database connection limits:** Increasing workers and shards increases potential connection demand.

6. **Overwriting report artifacts:** Each shard should produce a separate report artifact.

7. **Assuming shard indexes are globally unique worker IDs:** Use both shard and worker identifiers when creating distributed test data.

8. **Sharing transaction state across tests:** A worker-scoped connection pool can be reused, but transactions and mutable state should remain isolated.

9. **Assuming sharding always distributes tests evenly:** Test durations can differ significantly. Use appropriate test granularity and monitor shard execution times.

---

## 12. Recommended Architecture for a Product-Based Company

```text
                    CI Pipeline
                         |
                 Environment Setup
                         |
               Database Initialization
                         |
                  Playwright Sharding
                         |
          --------------------------------
          |              |               |
        Shard 1        Shard 2         Shard 3
          |              |               |
       Workers        Workers         Workers
          |              |               |
     Worker DB       Worker DB       Worker DB
          |              |               |
     Test Fixtures   Test Fixtures   Test Fixtures
          |              |               |
     LoginPage       LoginPage       LoginPage
     CartPage        CartPage        CartPage
     Page/Context    Page/Context    Page/Context
          |              |               |
     Test Execution  Test Execution  Test Execution
          |              |               |
     Worker Cleanup  Worker Cleanup Worker Cleanup
          |              |               |
          --------------------------------
                         |
                  Merge Reports
                         |
                   CI Result
```

### Final recommended scope

| Component | Scope |
|---|---|
| Environment initialization | Global setup / separate CI initialization job |
| Database connection pool | Worker |
| Worker-specific account | Worker, if safely reusable |
| LoginPage | Test |
| CartPage | Test |
| Browser context | Test |
| Page | Test |
| Test order/cart/user | Test |
| Database transaction | Test |
| Worker cleanup | Worker fixture teardown |
| Global cleanup | Global teardown / CI cleanup job |

---

## 13. Interview Questions and Answers

### Q1. Should POM fixtures be worker-scoped or test-scoped?

**Interview answer**

POM fixtures should generally be test-scoped because they depend on the Page object, which is isolated per test. This ensures each test has its own page and POM instances. Worker-scoped fixtures are more suitable for reusable resources such as database connections or worker-specific accounts.

### Q2. Can a test-scoped fixture depend on a worker-scoped fixture?

**Interview answer**

Yes. Playwright supports fixture dependencies across scopes. A test-scoped fixture can depend on a worker-scoped fixture. The worker resource is initialized once per worker and reused by the test fixtures running in that worker.

### Q3. Why not create the database connection in global setup and reuse it?

**Interview answer**

Playwright workers run in separate processes with separate memory spaces. A live JavaScript connection created in global setup cannot simply be shared with workers. I use global setup for environment initialization and worker-scoped fixtures for database connections.

### Q4. What happens to worker-scoped fixtures when using four workers?

**Interview answer**

Each worker gets its own instance of a worker-scoped fixture. If four workers execute tests, the database connection fixture is initialized independently in each worker and reused by the tests assigned to that worker.

### Q5. What happens to fixtures when using four shards and four workers per shard?

**Interview answer**

Each shard is an independent Playwright invocation. Each shard creates four workers, and each worker initializes its own worker-scoped fixtures. Therefore, there can be 16 worker-scoped database connection pools across the pipeline.

### Q6. Does global setup execute once when using sharding?

**Interview answer**

No. Global setup executes once per Playwright invocation. If the pipeline launches four independent shard commands, global setup executes four times. If initialization must happen once for the entire pipeline, I use a separate CI initialization job.

### Q7. How do you prevent test data conflicts in parallel execution?

**Interview answer**

I create unique test data for each test using identifiers such as CI run ID, shard index, worker index and test ID. I avoid shared mutable data, ensure cleanup, and use isolated database transactions where appropriate.

### Q8. How do you merge Playwright reports from different shards?

**Interview answer**

I use Playwright's blob reporter to generate a separate report for each shard. I upload the reports as CI artifacts, download them in a dependent merge job, and use `playwright merge-reports` to generate a consolidated report.

---

## 14. Quick Revision Notes

| Concept | Remember |
|---|---|
| Test scope | One instance per consuming test |
| Worker scope | One instance per worker |
| POM fixture | Generally test-scoped |
| Page and context | Test-scoped |
| Database connection pool | Worker-scoped |
| Global setup | Once per Playwright invocation |
| Global teardown | Once per Playwright invocation |
| Worker | Parallel execution within a shard |
| Shard | Distribution across CI jobs |
| Four shards × four workers | 16 workers |
| Test data | Isolate across tests, workers and shards |
| Blob reporter | Generate individual shard reports |
| Merge reports | Consolidate reports after execution |

### Most important takeaway

**Keep POMs and browser resources test-scoped, expensive reusable resources worker-scoped, environment initialization in global setup, and distribute tests across CI jobs using sharding.**

This architecture provides test isolation, resource reuse, parallel execution and scalable CI execution.
