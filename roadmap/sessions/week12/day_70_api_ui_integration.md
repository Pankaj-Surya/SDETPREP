# **Week 12 – Day 6: API/UI Integration, Database Validation and Cleanup**

**Today's goal:** Learn how to create test data using APIs, verify it through the UI, validate database records and clean up test data.

## **1. What is API/UI integration testing?**

**Definition:** API/UI integration testing verifies that data created or modified through an API is correctly reflected in the application's user interface.

**Example:** In an e-commerce application:

1. Create a product using POST API.
2. Open the product page in a browser.
3. Verify that the product name and price appear correctly.

```plaintext
Create Product using API
          |
          v
Open Product Page using UI
          |
          v
Verify Product Details
```

## **2. Create test data using API**

**Definition:** API-based test data creation means using API requests to prepare test data instead of manually creating it through the UI.

**Example:** Create a product before starting a UI test.

```typescript
import { test, expect } from '@playwright/test';

test('Create product using API', async ({ request }) => {
  const response = await request.post('/api/products', {
    data: {
      name: 'Gaming Laptop',
      price: 75000,
      quantity: 5
    }
  });

  expect(response.status()).toBe(201);

  const product = await response.json();

  console.log(product.id);
});
```

## **3. Verify API-created data through UI**

**Definition:** This validates whether data created through an API is displayed correctly in the frontend.

**Example:** Create a product through API and verify it on the product page.

```typescript
import { test, expect } from '@playwright/test';

test('Verify API-created product in UI', async ({
  request,
  page
}) => {

  // Create product using API
  const response = await request.post('/api/products', {
    data: {
      name: 'Gaming Laptop',
      price: 75000,
      quantity: 5
    }
  });

  expect(response.status()).toBe(201);

  const product = await response.json();

  // Open product page
  await page.goto(`/products/${product.id}`);

  // Verify product details
  await expect(page.getByText('Gaming Laptop')).toBeVisible();
  await expect(page.getByText('75000')).toBeVisible();
});
```

*Note: This assumes the application displays the price as `75000` and supports the given product URL.*

## **4. What is database validation?**

**Definition:** Database validation means checking whether data stored in the database matches the expected application or API behaviour.

**Example:** After creating an order, verify that the order record exists in the database with the correct user ID and total amount.

```sql
SELECT *
FROM orders
WHERE order_id = 101;
```

We can validate:

- Order ID is correct.
- User ID is correct.
- Total amount is correct.
- Order status is correct.

## **5. How does an SDET perform database validation?**

**Definition:** An SDET can connect to a test database and execute SQL queries to verify backend data.

**Example:** Verify that an order has been created.

```sql
SELECT order_id, user_id, total_amount, status
FROM orders
WHERE user_id = 10;
```

**Expected result:**

| order_id | user_id | total_amount | status  |
| -------- | ------- | ------------ | ------- |
| 101      | 10      | 75000        | CREATED |

For automation, database connections can be managed through a reusable database utility.

## **6. What is test data cleanup?**

**Definition:** Test data cleanup means removing or resetting data created during automation so that it does not affect future test executions.

**Example:** If a test creates a product, delete that product after completing the test.

```typescript
test('Create and cleanup product', async ({ request }) => {

  const response = await request.post('/api/products', {
    data: {
      name: 'Test Laptop',
      price: 50000,
      quantity: 2
    }
  });

  expect(response.status()).toBe(201);

  const product = await response.json();

  // Cleanup
  const deleteResponse = await request.delete(
    `/api/products/${product.id}`
  );

  expect(deleteResponse.status()).toBe(204);
});
```

## **7. Why use try...finally for cleanup?**

**Definition:** `finally` ensures that cleanup code executes whether the test succeeds or fails.

**Example:**

```typescript
test('Create product and cleanup', async ({ request }) => {

  let productId: number | undefined;

  try {
    const response = await request.post('/api/products', {
      data: {
        name: 'Test Laptop',
        price: 50000,
        quantity: 2
      }
    });

    expect(response.status()).toBe(201);

    const product = await response.json();
    productId = product.id;

    expect(product.name).toBe('Test Laptop');

  } finally {
    if (productId !== undefined) {
      const deleteResponse = await request.delete(
        `/api/products/${productId}`
      );

      expect(deleteResponse.status()).toBe(204);
    }
  }
});
```

## **8. Complete API/UI/database testing flow**

**Definition:** This approach validates the same business transaction across the API, UI and database layers.

**Example:** E-commerce order creation.

```plaintext
1. Create Order using API
          |
          v
2. Verify API Response
          |
          v
3. Open Order Page using UI
          |
          v
4. Verify Order Details
          |
          v
5. Verify Database Record
          |
          v
6. Delete Test Data
```

## **9. Interview questions and answers**

**Q1. Why do we create test data using APIs instead of UI?**

API-based data creation is generally faster and avoids unnecessary UI steps during test setup.

**Q2. What is API/UI integration testing?**

It verifies that data created or modified through APIs is correctly reflected in the UI.

**Q3. What is database validation?**

It checks whether the expected data is correctly stored in the database.

**Q4. Why is test data cleanup important?**

It prevents old test data from affecting future test executions and keeps the test environment clean.

**Q5. Why do we use try...finally for cleanup?**

Because the `finally` block executes even when an assertion or operation inside the `try` block fails.

**Q6. Can Playwright perform database validation directly?**

Playwright does not provide a built-in SQL database client. We can use database libraries such as `mysql2` for MySQL validation.

## **10. Quick revision**

| Concept                | Remember                  |
| ---------------------- | ------------------------- |
| API/UI integration     | Verify API data in UI     |
| API test data creation | Prepare data using API    |
| Database validation    | Verify stored records     |
| SQL SELECT             | Retrieve database records |
| Test cleanup           | Remove test data          |
| `try...finally`        | Ensure cleanup execution  |
| `mysql2`               | Node.js MySQL client      |
| End-to-end validation  | API + UI + database       |

**Today's key takeaway:** A strong SDET framework can create test data through APIs, verify it through the UI, validate database records and clean up test data reliably.

**Next lesson: Week 12 Day 7 – Assessment: Complete E-commerce API Flow and Explain API Framework Architecture.**
