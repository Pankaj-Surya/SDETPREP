# **Week 12 – Day 5: Contract Testing and API Compatibility**

**Today's goal:** Learn how to verify that an API follows an agreed contract and remains compatible with applications or services that consume it.

## **1. What is API contract testing?**

**Definition:** API contract testing verifies that an API request and response follow an agreed structure and format between the API provider and consumer.

**Example:** An e-commerce frontend expects the product API to return:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 50000
}
```

If the backend suddenly changes `price` to `productPrice`, the frontend may break.

Contract testing helps detect this mismatch.

## **2. What is an API contract?**

**Definition:** An API contract is an agreement that defines how an API should behave, including endpoints, request parameters, response structure, data types and status codes.

**Example:**

| Contract element | Expected value      |
| ---------------- | ------------------- |
| Endpoint         | `/api/products/101` |
| Method           | GET                 |
| Status code      | 200                 |
| `id`             | Number              |
| `name`           | String              |
| `price`          | Number              |

## **3. What is a consumer and provider?**

**Definition:** The consumer is the application that uses an API, while the provider is the application that exposes the API.

**Example:**

```plaintext
E-commerce Frontend
       |
       | API Request
       v
Product API (Backend)
       |
       | API Response
       v
E-commerce Frontend
```

- Consumer: E-commerce frontend.
- Provider: Product API.

## **4. What is API compatibility?**

**Definition:** API compatibility means that changes to an API should not unexpectedly break applications that depend on it.

**Example:**

Original response:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 50000
}
```

Adding an optional field:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 50000,
  "category": "Electronics"
}
```

This is generally backward-compatible if existing consumers can ignore the additional field.

But renaming `price` to `productPrice` can break existing consumers.

## **5. What are breaking and non-breaking API changes?**

**Definition:** A breaking change causes existing API consumers to fail, while a non-breaking change preserves existing consumer behaviour.

**Example:**

| Change                                  | Type                 |
| --------------------------------------- | -------------------- |
| Add optional response field             | Usually non-breaking |
| Add a new endpoint                      | Non-breaking         |
| Rename an existing field                | Breaking             |
| Remove an existing field                | Breaking             |
| Change a field's data type              | Breaking             |
| Change an existing endpoint's behaviour | Potentially breaking |

## **6. How to validate an API contract using Playwright?**

**Definition:** We can use Playwright assertions to verify that an API response matches the expected contract.

**Example:**

```typescript
import { test, expect } from '@playwright/test';

test('Validate product API contract', async ({ request }) => {
  const response = await request.get('/api/products/101');

  expect(response.status()).toBe(200);

  const body = await response.json();

  // Validate required fields
  expect(body).toHaveProperty('id');
  expect(body).toHaveProperty('name');
  expect(body).toHaveProperty('price');

  // Validate data types
  expect(typeof body.id).toBe('number');
  expect(typeof body.name).toBe('string');
  expect(typeof body.price).toBe('number');
});
```

For larger projects, we can use JSON Schema or tools such as Pact to validate contracts more systematically.

## **7. What is Pact?**

**Definition:** Pact is a contract-testing tool that verifies whether a provider API satisfies the expectations defined by its consumers.

**Example:** The frontend expects the product API to return a numeric `price`. Pact can verify that the backend fulfils this expectation.

## **8. Important SDET test scenarios**

| Scenario               | What to verify                 |
| ---------------------- | ------------------------------ |
| Required field removed | Contract validation fails      |
| Field renamed          | Consumer compatibility         |
| Data type changed      | Contract validation fails      |
| Optional field added   | Existing consumers still work  |
| Status code changed    | API contract remains valid     |
| Endpoint changed       | Consumer integration           |
| API version changed    | Old consumers remain supported |

## **9. Interview questions and answers**

**Q1. What is API contract testing?**

It verifies that an API follows the agreed request and response structure between its provider and consumer.

**Q2. What is an API contract?**

It defines endpoints, HTTP methods, request parameters, response fields, data types and expected status codes.

**Q3. What is the difference between contract testing and functional API testing?**

- Functional testing verifies whether API functionality works correctly.
- Contract testing verifies whether API communication follows the agreed specification.

**Q4. What is a breaking API change?**

A change that causes existing API consumers to stop working, such as removing or renaming an existing response field.

**Q5. What is Pact?**

Pact is a tool used for consumer-driven contract testing between API consumers and providers.

**Q6. Why is contract testing important in microservices?**

Because multiple services depend on each other's APIs. Contract testing helps detect incompatible changes before they break integrations.

## **10. Quick revision**

| Concept             | Remember                                |
| ------------------- | --------------------------------------- |
| API contract        | Agreement between consumer and provider |
| Consumer            | Uses the API                            |
| Provider            | Exposes the API                         |
| Contract testing    | Validates API agreement                 |
| Compatibility       | Prevents unexpected consumer breakage   |
| Breaking change     | Can break existing consumers            |
| Non-breaking change | Preserves existing behaviour            |
| Pact                | Contract-testing tool                   |

**Today's key takeaway:** Contract testing ensures that API providers and consumers follow the same agreement, helping prevent integration failures when APIs change.

**Next lesson: Week 12 Day 6 – API/UI Integration, Database Validation and Cleanup.**
