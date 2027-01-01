# **Week 10 – Day 6: Test Tagging, Smoke Testing, Regression Testing and Selective Execution**



Week 10 · Day 6

40 + 20 minutes



**Today's goal:** Learn how to organize a large Playwright automation suite using tags and execute only the tests required for a particular situation.

In product-based companies, we may have thousands of automated tests. Running the complete regression suite after every small code change is expensive.

Instead, we categorize tests and execute selected groups based on the requirement.

## **Today's agenda**

| Time        | Topic                                 |
| ----------- | ------------------------------------- |
| 11:00–11:10 | Smoke, sanity and regression testing  |
| 11:10–11:25 | Test tagging in Playwright            |
| 11:25–11:40 | Selective execution and CI scenarios  |
| 11:40–12:00 | Practical implementation and revision |

## **1. Smoke Testing vs Sanity Testing vs Regression Testing**

These are common Manual QA and SDET interview topics.

### **A. Smoke testing**

Smoke testing verifies whether the critical functionalities of an application are working after a new build or deployment.

It answers:

**Is the application stable enough for further testing?**

E-commerce example:

- Application launches successfully.
- User can log in.
- Product listing loads.
- Product can be added to cart.
- Checkout page opens.
- Payment service is reachable.

If these basic functionalities fail, we may stop further testing and report the build as unstable.

### **B. Sanity testing**

Sanity testing is a focused verification of a particular functionality after a small change or bug fix.

It answers:

**Does the specific change or fix work correctly?**

Example:

A developer fixes an incorrect cart discount calculation.

Sanity testing focuses on:

- Apply a valid coupon.
- Verify discount calculation.
- Verify final cart total.
- Verify invalid coupon handling.

We don't necessarily execute the entire regression suite.

### **C. Regression testing**

Regression testing verifies that existing functionality continues to work after application changes.

It answers:

**Did the new change break something that was already working?**

Example:

A developer modifies the checkout module.

Regression testing may cover:

- Login.
- Product search.
- Product details.
- Cart.
- Coupon.
- Checkout.
- Payment.
- Order history.
- Refunds.

### **Comparison**

| Feature        | Smoke                           | Sanity                          | Regression                      |
| -------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| Purpose        | Build stability                 | Specific change                 | Existing functionality          |
| Scope          | Broad but shallow               | Narrow and focused              | Broad and deeper                |
| Trigger        | New build/deployment            | Bug fix or small change         | Code changes/releases           |
| Execution time | Usually short                   | Usually short                   | Can be long                     |
| Example        | Login and checkout availability | Verify fixed coupon calculation | Complete checkout-related tests |

**Interview definition:**

- Smoke testing: Checks whether critical application functionalities work in a new build.
- Sanity testing: Focuses on validating a specific change or bug fix.
- Regression testing: Ensures existing functionalities are not broken by new changes.

Note: Exact smoke and sanity scope can vary across organizations. Sanity testing is often treated as a focused subset of regression testing.

## **2. Why do we need test tagging?**

Imagine your e-commerce project has 1,000 automated tests.

**Example test suite**

# **1,000 tests**

Illustrative test distribution across categories.

0200400600800SmokeSanityRegressionAPIUI

Illustrative categories; tests can belong to multiple categories, so these counts are not necessarily mutually exclusive in a real framework.

Different situations require different test selections.

| Situation          | Tests to execute    |
| ------------------ | ------------------- |
| Every pull request | Smoke tests         |
| Coupon bug fix     | Coupon sanity tests |
| Nightly pipeline   | Full regression     |
| API changes        | API tests           |
| UI changes         | Relevant UI tests   |
| Payment changes    | Payment tests       |

Test tagging helps us organize tests and execute only the required ones.

## **3. Playwright test tagging**

Playwright supports test annotations and tags.

You can define a tag using the `tag` property.

### **Example 1: Smoke test**

```typescript
import { test, expect } from '@playwright/test';

test('User login @smoke', async ({ page }) => {
  await page.goto('/login');

  await expect(
    page.getByRole('heading', { name: 'Login' })
  ).toBeVisible();
});
```

A more structured approach is:

```typescript
test('User login', {
  tag: '@smoke'
}, async ({ page }) => {
  await page.goto('/login');

  await expect(
    page.getByRole('heading', { name: 'Login' })
  ).toBeVisible();
});
```

### **Example 2: Regression test**

```typescript
test('Apply coupon successfully', {
  tag: '@regression'
}, async ({ page }) => {
  await page.goto('/cart');

  await page.getByLabel('Coupon code').fill('SAVE10');

  await page.getByRole('button', {
    name: 'Apply'
  }).click();

  await expect(
    page.getByText('Coupon applied')
  ).toBeVisible();
});
```

### **Example 3: API test**

```typescript
test('Create order API', {
  tag: ['@api', '@regression']
}, async ({ request }) => {
  const response = await request.post('/api/orders', {
    data: {
      productId: 101,
      quantity: 1
    }
  });

  expect(response.status()).toBe(201);
});
```

### **Example 4: Payment test**

```typescript
test('Successful payment', {
  tag: ['@payment', '@regression']
}, async ({ page }) => {
  await page.goto('/checkout');

  // Complete payment flow.
});
```

A test can have multiple tags.

For example, a payment regression test can belong to both `@payment` and `@regression`.

## **4. Execute tests using tags**

Now that tests are tagged, we can execute selected tests.

### **Run only smoke tests**

```bash
npx playwright test --grep "@smoke"
```

### **Run only regression tests**

```bash
npx playwright test --grep "@regression"
```

### **Run only API tests**

```bash
npx playwright test --grep "@api"
```

### **Run only payment tests**

```bash
npx playwright test --grep "@payment"
```

### **Exclude smoke tests**

```bash
npx playwright test --grep-invert "@smoke"
```

This executes tests that do not match the smoke tag.

### **Execute multiple categories**

Suppose you want smoke and API tests.

```bash
npx playwright test --grep "@smoke|@api"
```

This uses regular-expression OR matching.

### **Execute tests with both tags**

Suppose you want payment regression tests only.

```bash
npx playwright test --grep "(?=.*@payment)(?=.*@regression)"
```

This uses a regular expression with positive lookaheads to require both tags.

**Important:** `--grep` filters test titles and tag annotations. Use consistent, unique tag names so that an ordinary test title does not accidentally match a tag filter.

## **5. Organizing tags in a real e-commerce project**

A practical tagging strategy might look like this:

| Tag           | Purpose                   |
| ------------- | ------------------------- |
| `@smoke`      | Critical build validation |
| `@sanity`     | Focused verification      |
| `@regression` | Existing functionality    |
| `@api`        | API automation            |
| `@ui`         | Browser automation        |
| `@payment`    | Payment scenarios         |
| `@checkout`   | Checkout scenarios        |
| `@slow`       | Long-running tests        |
| `@critical`   | Business-critical tests   |
| `@negative`   | Negative scenarios        |

Example:

```typescript
test('Payment declined', {
  tag: ['@api', '@payment', '@negative', '@regression']
}, async ({ request }) => {
  const response = await request.post('/api/payments', {
    data: {
      orderId: 1001,
      paymentMethod: 'invalid'
    }
  });

  expect(response.status()).toBe(400);
});
```

This test can be selected through different categories:

```bash
npx playwright test --grep "@payment"
```

```bash
npx playwright test --grep "@negative"
```

```bash
npx playwright test --grep "@regression"
```

One test can participate in multiple execution strategies.

## **6. Selective execution in CI/CD**

This is where tagging becomes especially useful.

Imagine your development team follows this workflow:

**Typical CI/CD execution strategy**

**Pull Request**

Smoke tests

Fast feedback before merging code.

**Bug fix / targeted change**

Sanity tests

Validate the affected functionality.

**Nightly pipeline**

Full regression

Validate broader application behavior.

**Release validation**

Critical + regression

Verify business-critical workflows before release.

### **Example: GitHub Actions commands**

For pull requests:

```yaml
- name: Run smoke tests
  run: npx playwright test --grep "@smoke"
```

For nightly regression:

```yaml
- name: Run regression tests
  run: npx playwright test --grep "@regression"
```

For payment tests:

```yaml
- name: Run payment tests
  run: npx playwright test --grep "@payment"
```

These commands can be placed in separate jobs or workflows depending on your CI design.

## **7. Combining tagging with sharding**

Let's connect this with Week 10 Day 4.

Suppose you want to execute regression tests across four shards.

```bash
npx playwright test \
  --grep "@regression" \
  --shard=1/4
```

The second shard:

```bash
npx playwright test \
  --grep "@regression" \
  --shard=2/4
```

You can combine this with workers:

```bash
npx playwright test \
  --grep "@regression" \
  --shard=1/4 \
  --workers=4
```

Execution flow:

```plaintext
          1,000 Total Tests
                  |
          Filter @regression
                  |
             650 Tests
                  |
          Divide into 4 Shards
                  |
       -------------------------
       |       |       |       |
     Shard 1 Shard 2 Shard 3 Shard 4
       |       |       |       |
     Workers Workers Workers Workers
```

**Important:** Sharding distributes the filtered test suite, not the entire original suite. If you select 650 regression tests, those are the tests distributed across the four shards.

## **8. Test tagging best practices**

In a product-based company, a tagging strategy should be consistent.

### **Recommended practices**

1. Use standard tag names across the project.
2. Keep tags meaningful and business-oriented.
3. Allow a test to have multiple tags.
4. Avoid creating too many unnecessary tags.
5. Separate smoke, sanity and regression execution.
6. Use tags with sharding for large test suites.
7. Keep smoke tests fast and stable.
8. Review tag assignments as application features evolve.

### **Common mistake**

Do not classify every test as smoke.

Smoke tests should represent a small set of critical business workflows.

For example:

- Login.
- Product listing.
- Add to cart.
- Checkout availability.
- Payment service availability.

Detailed coupon combinations, invalid payment scenarios and extensive edge cases generally belong in broader regression or targeted suites.

## **9. Practical assignment – 20 minutes**

Use your existing e-commerce Playwright project.

### **Assignment A: Create tags**

Create at least 10 tests and classify them.

| Test              | Tags                       |
| ----------------- | -------------------------- |
| Login successful  | `@smoke`, `@ui`            |
| Product listing   | `@smoke`, `@ui`            |
| Add to cart       | `@smoke`, `@ui`            |
| Invalid login     | `@negative`, `@regression` |
| Coupon validation | `@sanity`, `@regression`   |
| Payment success   | `@payment`, `@regression`  |
| Payment failure   | `@payment`, `@negative`    |
| Create order API  | `@api`, `@regression`      |
| Search API        | `@api`, `@regression`      |
| Order history     | `@regression`, `@ui`       |

### **Assignment B: Execute selected tests**

Run:

```bash
npx playwright test --grep "@smoke"
```

```bash
npx playwright test --grep "@sanity"
```

```bash
npx playwright test --grep "@regression"
```

```bash
npx playwright test --grep "@payment"
```

```bash
npx playwright test --grep "@api"
```

### **Assignment C: Combine with sharding**

```bash
npx playwright test \
  --grep "@regression" \
  --shard=1/2 \
  --workers=2
```

Verify that only regression tests are selected and that the filtered suite is distributed across the two shards.

## **10. Interview questions and answers**

**Q1. What is smoke testing?**

Smoke testing verifies the critical functionality of a new build to determine whether it is stable enough for further testing.

**Q2. What is sanity testing?**

Sanity testing is focused testing performed to verify a specific change or bug fix.

**Q3. What is regression testing?**

Regression testing ensures that existing functionality continues to work after code changes.

**Q4. How do you categorize tests in Playwright?**

I use Playwright tags such as `@smoke`, `@sanity`, `@regression`, `@api`, `@ui` and `@payment`, then select tests using `--grep` and `--grep-invert`.

**Q5. How would you execute only smoke tests in CI?**

```bash
npx playwright test --grep "@smoke"
```

**Q6. Can a test have multiple tags?**

Yes. For example, a payment failure test can have `@payment`, `@negative` and `@regression`.

**Q7. Can we combine tagging and sharding?**

Yes. First Playwright filters the tests based on the tag expression, then distributes the selected tests across shards.

**Q8. How would you design a test execution strategy for a large e-commerce application?**

I would run a small smoke suite on pull requests, targeted sanity tests for specific fixes, and broader regression suites in nightly or release pipelines. For large suites, I would combine tagging, workers and sharding to optimize execution time.

## **11. Quick revision notes**

| Topic              | Remember                                  |
| ------------------ | ----------------------------------------- |
| Smoke testing      | Critical build validation                 |
| Sanity testing     | Focused change verification               |
| Regression testing | Existing functionality validation         |
| Test tags          | Categorize automation tests               |
| `@smoke`           | Critical tests                            |
| `@sanity`          | Focused verification                      |
| `@regression`      | Broader regression suite                  |
| `--grep`           | Include matching tests                    |
| `--grep-invert`    | Exclude matching tests                    |
| Multiple tags      | One test can belong to several categories |
| Tag + sharding     | Filter first, distribute selected tests   |

## **12. Knowledge check**

**Week 10 Day 6 assessment**

0/5 answered

**1. What is the primary purpose of smoke testing?**

Validate every edge case

Check critical functionality of a new build

Test only database queries

**2. A developer fixes a coupon calculation bug. Which testing is most directly relevant?**

Sanity testing

Only performance testing

Only security testing

**3. Which command executes only smoke tests?**

npx playwright test --grep-invert @smoke

npx playwright test --grep @smoke

npx playwright test --workers=smoke

**4. Can one test have both @api and @regression tags?**

Yes

No

Only with global setup

**5. What happens when you combine @regression with --shard=1/4?**

All tests run on one worker

Only regression tests are selected and distributed among four shards

Only the first test runs

Submit answers

## **Today's most important interview answer**

"In my Playwright framework, I organize test cases using tags such as smoke, sanity, regression, API, UI and payment. I use `--grep` to execute selected categories and `--grep-invert` to exclude categories. In CI, I run smoke tests for quick pull-request feedback, targeted sanity tests for specific changes, and broader regression tests during scheduled or release pipelines. For large suites, I combine tagging with workers and sharding to optimize execution time."

**Next lesson: Week 10 Day 7 – Assessment: Optimize a 1,000-Test Playwright Automation Suite.**
