# **Week 11 – Day 6: Response Validation, JSON Schema and Negative Testing**

**Today's goal:** Learn how to validate API responses, verify JSON structure and test invalid API requests using Playwright.

## **1. What is API response validation?**

**Definition:** API response validation checks whether an API returns the expected status code, headers and response data.

**Example:** When we request product details, we expect the product name, price and quantity to be correct.

```typescript
test('Validate product response', async ({ request }) => {
  const response = await request.get('/api/products/101');

  expect(response.status()).toBe(200);

  const body = await response.json();

  expect(body.name).toBe('Laptop');
  expect(body.price).toBe(50000);
  expect(body.quantity).toBe(5);
});
```

## **2. What should we validate in an API response?**

**Definition:** API validation checks different parts of the response to ensure the API behaves as expected.

| Validation       | Example                                           |
| ---------------- | ------------------------------------------------- |
| Status code      | Expect 200                                        |
| Response body    | Product name is Laptop                            |
| Data type        | Price should be a number                          |
| Response headers | Content-Type is application/json                  |
| Response time    | Response should meet the agreed performance limit |
| Business logic   | Product price should not be negative              |

**Example:**

```typescript
const response = await request.get('/api/products/101');

expect(response.status()).toBe(200);

const body = await response.json();

expect(typeof body.name).toBe('string');
expect(typeof body.price).toBe('number');
expect(body.price).toBeGreaterThan(0);
```

## **3. What is JSON Schema validation?**

**Definition:** JSON Schema is used to validate the structure, data types and required fields of a JSON response.

**Example:** An e-commerce product response should contain:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 50000,
  "quantity": 5
}
```

Expected schema:

```json
{
  "type": "object",
  "required": ["id", "name", "price", "quantity"],
  "properties": {
    "id": { "type": "number" },
    "name": { "type": "string" },
    "price": { "type": "number" },
    "quantity": { "type": "number" }
  }
}
```

This ensures that required fields exist and have the correct data types.

## **4. How to validate JSON Schema using Playwright?**

**Definition:** Playwright provides API response data, while a schema validation library can validate its JSON structure.

**Example:** Using the `ajv` library.

Install:

```bash
npm install ajv
```

Test:

```typescript
import { test, expect } from '@playwright/test';
import Ajv from 'ajv';

const ajv = new Ajv();

const productSchema = {
  type: 'object',
  required: ['id', 'name', 'price', 'quantity'],
  properties: {
    id: { type: 'number' },
    name: { type: 'string' },
    price: { type: 'number' },
    quantity: { type: 'number' }
  }
};

test('Validate product JSON schema', async ({ request }) => {
  const response = await request.get('/api/products/101');

  expect(response.status()).toBe(200);

  const body = await response.json();

  const validate = ajv.compile(productSchema);

  expect(validate(body)).toBe(true);
});
```

## **5. What is negative API testing?**

**Definition:** Negative API testing checks how an API behaves when it receives invalid, missing or unexpected input.

**Example:** Trying to create a product without providing its name.

```typescript
test('Create product without name', async ({ request }) => {
  const response = await request.post('/api/products', {
    data: {
      price: 50000,
      quantity: 5
    }
  });

  expect(response.status()).toBe(400);
});
```

The expected status code depends on the API contract. Some APIs use `422 Unprocessable Content` for validation errors.

## **6. Important negative API test scenarios**

**Definition:** Negative test scenarios verify that an API handles incorrect requests safely and returns meaningful errors.

| Scenario               | Example                                    |
| ---------------------- | ------------------------------------------ |
| Missing required field | Create product without name                |
| Invalid data type      | Send price as text                         |
| Invalid ID             | Get product with ID `99999`                |
| Unauthorized request   | Call API without token                     |
| Invalid token          | Send expired or incorrect token            |
| Duplicate data         | Create product with an existing unique SKU |
| Invalid value          | Send negative product price                |
| Invalid request format | Send malformed JSON                        |

## **7. Validate error response**

**Definition:** Error response validation checks whether the API returns the expected error status and meaningful error details.

**Example:**

```typescript
test('Validate invalid product request', async ({ request }) => {
  const response = await request.post('/api/products', {
    data: {
      price: -100
    }
  });

  expect(response.status()).toBe(400);

  const body = await response.json();

  expect(body.message).toBeTruthy();
});
```

This verifies that the API rejects invalid product data and returns an error message.

## **8. Interview questions and answers**

**Q1. What is API response validation?**

It checks whether the API returns the expected status code, response body, headers and data.

**Q2. What is JSON Schema?**

JSON Schema defines the expected structure, required fields and data types of a JSON response.

**Q3. Does Playwright provide built-in JSON Schema validation?**

No. We can use external libraries such as AJV to validate JSON responses.

**Q4. What is negative API testing?**

It verifies API behaviour when invalid data, missing fields or unauthorized requests are sent.

**Q5. What is the difference between positive and negative API testing?**

- Positive testing checks valid requests and expected successful behaviour.
- Negative testing checks invalid requests and expected error behaviour.

## **9. Quick revision**

| Concept             | Remember                       |
| ------------------- | ------------------------------ |
| Response validation | Validate API response          |
| Status validation   | Check HTTP status code         |
| Body validation     | Check response data            |
| Header validation   | Check response headers         |
| JSON Schema         | Validate JSON structure        |
| AJV                 | JSON Schema validation library |
| Negative testing    | Test invalid requests          |
| 400                 | Bad Request                    |
| 401                 | Unauthorized                   |
| 403                 | Forbidden                      |
| 404                 | Not Found                      |
| 422                 | Validation/semantic error      |

**Today's key takeaway:** A good SDET validates both successful and unsuccessful API responses, including status codes, response data, data types and JSON structure.

**Next lesson: Week 11 Day 7 – Assessment: Automate User CRUD APIs and Explain API Test Strategy.**
