# **Week 10 – Day 4: Sharding and Distributed Test Execution**

**Today's goal:** Learn how to distribute a large Playwright test suite across multiple CI machines/jobs to reduce execution time.

This is an important topic for SDET interviews at product-based companies because large automation suites often contain thousands of tests.



Week 10 · Day 4

40 + 20 minutes



## **1. Theory: What is sharding?**

Imagine your e-commerce application has 1,000 automated tests.

If you execute all 1,000 tests on one CI machine, execution may take a long time.

Instead, you divide the test suite into four groups and execute each group in a separate CI job.

This is called **sharding**.

[docs.currents.dev](https://docs.currents.dev/guides/parallelization-guide/playwright-sharding?utm_source=chatgpt.com)

Example:

| Shard     | Tests assigned |
| --------- | -------------- |
| Shard 1   | 250            |
| Shard 2   | 250            |
| Shard 3   | 250            |
| Shard 4   | 250            |
| **Total** | **1,000**      |

All four shards execute simultaneously.

### **Why do we need sharding?**

- Reduce total execution time.
- Distribute large test suites across multiple machines.
- Scale automation execution.
- Improve CI pipeline efficiency.
- Run regression suites faster.

**Interview definition:**

"Sharding is the process of splitting an automation test suite into multiple independent groups and executing those groups in parallel across different CI jobs or machines."

## **2. Workers vs Shards**

This is one of the most important interview questions.

Both workers and shards support parallel execution, but they work at different levels.

| Feature        | Workers                          | Shards                                 |
| -------------- | -------------------------------- | -------------------------------------- |
| Purpose        | Parallel execution               | Distribute test suite                  |
| Execution      | Within one Playwright invocation | Across multiple Playwright invocations |
| Infrastructure | Usually same CI machine          | Can be separate CI machines            |
| Configuration  | `workers`                        | `--shard`                              |
| Resource scope | Per worker                       | Independent workers per shard          |

### **Understand with an example**

Suppose we configure:

- 4 shards
- 4 workers per shard
- 1,000 tests

**Distributed execution architecture**

**CI Pipeline – 1,000 tests**

**Shard 1**

Approximately 250 tests

Worker 1

Worker 2

Worker 3

Worker 4

**Shard 2**

Approximately 250 tests

Worker 1

Worker 2

Worker 3

Worker 4

**Shard 3**

Approximately 250 tests

Worker 1

Worker 2

Worker 3

Worker 4

**Shard 4**

Approximately 250 tests

Worker 1

Worker 2

Worker 3

Worker 4

# **16 workers**

4 shards × 4 workers

Remember:

- Shard divides the test suite.
- Worker executes tests in parallel within a shard.
- Each worker has its own worker-scoped fixtures.
- Each shard runs its own global setup and teardown.

## **3. Practical: Implement Sharding in Playwright**

Playwright supports sharding through the `--shard` command-line option.

### **Step 1: Run the first shard**

```bash
npx playwright test --shard=1/4
```

### **Step 2: Run the second shard**

```bash
npx playwright test --shard=2/4
```

### **Step 3: Run the third shard**

```bash
npx playwright test --shard=3/4
```

### **Step 4: Run the fourth shard**

```bash
npx playwright test --shard=4/4
```

The format is:

```bash
npx playwright test --shard=currentShard/totalShards
```

For example:

```bash
npx playwright test --shard=2/4 --workers=4
```

This runs the second shard out of four, using four workers in that shard.

## **4. How does Playwright distribute tests?**

By default, Playwright uses test files as the sharding units.

For example:

```plaintext
tests/
│
├── login.spec.ts
├── cart.spec.ts
├── checkout.spec.ts
├── payment.spec.ts
├── search.spec.ts
├── product.spec.ts
├── order.spec.ts
└── profile.spec.ts
```

Playwright distributes these files across shards.

**Important:** If test files have different execution times, the distribution may not be perfectly balanced.

For finer-grained distribution, configure:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  fullyParallel: true,
  workers: 4
});
```

With `fullyParallel: true`, Playwright can distribute individual tests more flexibly instead of treating entire files as indivisible sharding units.

This requires tests to be independent and safe to execute concurrently.

## **5. Practical: GitHub Actions Sharding**

In a real product company, you typically implement sharding in CI rather than manually running four commands.

GitHub Actions supports matrix execution.

### **Example workflow**

```yaml
name: Playwright Sharded Tests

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
      - name: Checkout code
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

### **What happens?**

1. GitHub Actions creates four independent CI jobs.
2. Each job receives a different shard index.
3. Each job executes its assigned tests.
4. Each job uses four workers.
5. All jobs execute concurrently, subject to CI runner availability.

**Note:** This is the core sharding example. A production pipeline should also upload separate report artifacts and merge them after the shard jobs complete.

## **6. Important: Test Data Management in Sharding**

Consider this scenario:

Shard 1 and Shard 2 both execute checkout tests using the same user account.

Both tests update the same cart and create orders.

Possible problems:

- Incorrect cart quantity.
- Unexpected order total.
- Duplicate orders.
- Random test failures.
- Database race conditions.

### **Solution: Unique test data**

Create unique test data using identifiers such as:

- CI run ID.
- Shard index.
- Worker index.
- Test ID.

Example:

```typescript
const uniqueEmail =
  `test-${process.env.SHARD_INDEX}-${workerInfo.workerIndex}-${testId}@example.com`;
```

Here, `SHARD_INDEX` and `testId` must be supplied by your test-data strategy. Do not assume Playwright automatically defines `SHARD_INDEX`.

You can supply it in CI:

```yaml
env:
  SHARD_INDEX: ${{ matrix.shardIndex }}
```

**Remember:** Worker indexes are local to each shard. Combining shard index and worker index helps distinguish resources across the pipeline.

## **7. Important: Global Setup with Sharding**

Suppose you have four shards.

How many times does global setup execute?

Interview question

**Answer: Four times.**

Each shard is a separate Playwright invocation.

| Resource                 | Number of executions    |
| ------------------------ | ----------------------- |
| Global setup             | 4                       |
| Global teardown          | 4                       |
| Worker-scoped DB fixture | Up to 16 instances      |
| Test-scoped POM fixture  | Once per consuming test |

If initialization must happen only once for the entire CI pipeline, use a separate initialization job and make the shard jobs depend on it.

## **8. Report Management: Merge Reports from Shards**

Each shard produces its own report.

We need to merge them to get one consolidated execution report.

Playwright supports the blob reporter.

### **Configure reporter**

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  reporter: [
    ['blob']
  ],

  workers: 4
});
```

Each shard generates its own blob report.

Upload each report as a separate CI artifact.

After all shard jobs complete, download the artifacts into a common directory and execute:

```bash
npx playwright merge-reports ./all-blob-reports
```

To generate an HTML report:

```bash
npx playwright merge-reports \
  --reporter html \
  ./all-blob-reports
```

This combines the results from all shards into a consolidated report.

## **9. Common Interview Scenarios**

**Scenario 1: Your test suite contains 2,000 tests. How would you reduce execution time?**

Answer:

- Identify slow tests and bottlenecks.
- Enable parallel execution using workers.
- Implement sharding across CI jobs.
- Optimize test setup and test data.
- Monitor execution time per shard.
- Merge reports after execution.

**Scenario 2: Your tests pass locally but fail after sharding. What would you investigate?**

Answer:

- Shared test data.
- Duplicate user accounts.
- Tests depending on execution order.
- Database race conditions.
- Concurrent API requests.
- External service rate limits.
- Environment/resource contention.

**Scenario 3: You have four shards and four workers per shard. How many workers execute?**

Answer:

\\[ 4 \times 4 = 16 \\]

There can be 16 workers executing tests concurrently, assuming all four CI jobs are running.

**Scenario 4: Does sharding make every test execute faster?**

Answer:

No. Sharding reduces overall suite execution time by distributing tests. Individual test execution time generally remains the same, although resource contention can affect it.

## **10. Practical Assignment**

Today's hands-on task

Build a small Playwright project and implement sharding.

### **Assignment A: Basic sharding**

- Create at least 8 test files.
- Add independent tests for login, cart, checkout and products.
- Run all tests without sharding.
- Run `--shard=1/2`.
- Run `--shard=2/2`.
- Compare the execution time.

### **Assignment B: Sharding + workers**

- Run with two shards.
- Configure two workers per shard.
- Observe worker execution.
- Verify that tests remain independent.
- Check how global setup behaves.

### **Assignment C: CI implementation**

- Create a GitHub Actions matrix with four shards.
- Configure four workers per shard.
- Generate blob reports.
- Upload separate shard artifacts.
- Merge reports in a final job.

## **11. Quick Revision Notes**

| Topic           | Key point                                               |
| --------------- | ------------------------------------------------------- |
| Sharding        | Divides test suite across CI jobs                       |
| Worker          | Parallel execution within one shard                     |
| `--shard=1/4`   | First of four shards                                    |
| `--workers=4`   | Four workers in one shard                               |
| `fullyParallel` | Allows individual tests to be distributed more flexibly |
| Global setup    | Executes once per shard invocation                      |
| Worker fixture  | One instance per worker                                 |
| Test fixture    | One instance per consuming test                         |
| Test data       | Must be isolated                                        |
| Blob reporter   | Individual shard reports                                |
| Merge reports   | Consolidated report                                     |

## **12. Knowledge Check**

**Week 10 Day 4 assessment**

0/5 answered

**1. What is the primary purpose of sharding?**

Reuse browser contexts

Distribute tests across CI jobs

Reduce database connections

**2. Four shards with four workers each means how many workers?**

4

8

16

**3. How many times does global setup execute with four independent shards?**

Once

Twice

Four times

**4. Which Playwright reporter is useful for merging shard reports?**

List reporter

Blob reporter

Dot reporter

**5. What is the biggest test-data concern in sharding?**

Shared mutable data

Too many POM classes

Too many assertions

Submit answers

## **Today's Interview Answer**

" In Playwright, I use workers for parallel execution within a machine and sharding to distribute a large test suite across multiple CI jobs. For example, I can divide 1,000 tests into four shards and execute four workers per shard, giving up to 16 workers. I ensure test data is isolated across shards and workers, account for database connection limits, generate separate blob reports, and merge them into one consolidated report."

**Next lesson: Week 10 Day 5 – Merging Reports, Retries and Flaky Test Management.**
