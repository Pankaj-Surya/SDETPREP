# **Week 12 – Day 4: Pagination, Sorting, Filtering and Rate Limits**

**Today's goal:** Learn how to test APIs that return large datasets, support sorting and filtering, and restrict excessive API requests.

## **1. What is pagination?**

**Definition:** Pagination means dividing a large API response into smaller pages instead of returning all records in one response.

**Example:** An e-commerce application has 100 products. Instead of returning all 100 products, the API returns 10 products per page.

```http
GET /api/products?page=1&limit=10
```

- Page 1 → Products 1–10
- Page 2 → Products 11–20
- Page 3 → Products 21–30

**Playwright example:**

```typescript
test('Validate pagination', async ({ request }) => {
  const response = await request.get(
    '/api/products?page=1&limit=10'
  );

  expect(response.status()).toBe(200);

  const body = await response.json();

  expect(body.data.length).toBeLessThanOrEqual(10);
});
```

*Assumption: The API returns product records inside a `data` array.*

## **2. What is sorting?**

**Definition:** Sorting means arranging API records in ascending or descending order based on a particular field.

**Example:** Sort e-commerce products by price.

```http
GET /api/products?sortBy=price&order=asc
```

- Ascending: Lowest price first.
- Descending: Highest price first.

**Playwright example:**

```typescript
test('Validate product sorting', async ({ request }) => {
  const response = await request.get(
    '/api/products?sortBy=price&order=asc'
  );

  expect(response.status()).toBe(200);

  const body = await response.json();

  for (let i = 1; i < body.data.length; i++) {
    expect(body.data[i].price)
      .toBeGreaterThanOrEqual(body.data[i - 1].price);
  }
});
```

## **3. What is filtering?**

**Definition:** Filtering means retrieving only records that match specific conditions.

**Example:** Retrieve products belonging to the electronics category.

```http
GET /api/products?category=electronics
```

**Playwright example:**

```typescript
test('Validate product filtering', async ({ request }) => {
  const response = await request.get(
    '/api/products?category=electronics'
  );

  expect(response.status()).toBe(200);

  const body = await response.json();

  for (const product of body.data) {
    expect(product.category).toBe('electronics');
  }
});
```

## **4. What are rate limits?**

**Definition:** Rate limiting restricts how many API requests a client can make within a specific time period.

**Example:** An API allows 100 requests per minute. If a client exceeds this limit, the server may return:

```http
429 Too Many Requests
```

Common rate-limit response headers include:

| Header                | Meaning                          |
| --------------------- | -------------------------------- |
| `RateLimit-Limit`     | Maximum allowed requests         |
| `RateLimit-Remaining` | Requests remaining               |
| `RateLimit-Reset`     | When the limit resets            |
| `Retry-After`         | How long to wait before retrying |

*Exact header names depend on the API implementation.*

## **5. How to test rate limiting using Playwright?**

**Definition:** Rate-limit testing sends repeated requests and verifies that the API enforces its configured request limit.

**Example:**

```typescript
test('Validate API rate limit', async ({ request }) => {
  let rateLimited = false;

  for (let i = 0; i < 150; i++) {
    const response = await request.get('/api/products');

    if (response.status() === 429) {
      rateLimited = true;
      break;
    }
  }

  expect(rateLimited).toBeTruthy();
});
```

*Note: This example assumes the API's configured limit is exceeded by these requests. Use a dedicated test environment and avoid sending uncontrolled traffic to production.*

## **6. Important SDET test scenarios**

| Feature     | Test scenario                             |
| ----------- | ----------------------------------------- |
| Pagination  | Verify correct number of records per page |
| Pagination  | Verify first, middle and last pages       |
| Pagination  | Test invalid page number                  |
| Sorting     | Verify ascending order                    |
| Sorting     | Verify descending order                   |
| Sorting     | Verify sorting with duplicate prices      |
| Filtering   | Verify matching category                  |
| Filtering   | Verify no matching records                |
| Filtering   | Test multiple filter conditions           |
| Rate limits | Verify 429 after exceeding limit          |
| Rate limits | Verify retry behaviour                    |
| Rate limits | Verify requests work after reset          |

## **7. Interview questions and answers**

**Q1. What is pagination in API testing?**

Pagination divides large datasets into smaller pages to improve response handling and performance.

**Q2. What is the difference between sorting and filtering?**

- Sorting arranges records in a particular order.
- Filtering returns only records matching specified conditions.

**Q3. What is rate limiting?**

Rate limiting restricts the number of requests a client can make within a specified time.

**Q4. What does HTTP 429 mean?**

429 means Too Many Requests. The client has exceeded the API's allowed request limit.

**Q5. How do you validate pagination?**

I validate page size, total records, page navigation, duplicate records and missing records across pages.

**Q6. How do you test sorting?**

I retrieve the response and compare adjacent values to verify ascending or descending order.

## **8. Quick revision**

| Concept       | Remember                  |
| ------------- | ------------------------- |
| Pagination    | Divide records into pages |
| Page          | Current page number       |
| Limit         | Records per page          |
| Sorting       | Arrange records           |
| Ascending     | Lowest to highest         |
| Descending    | Highest to lowest         |
| Filtering     | Retrieve matching records |
| Rate limiting | Restrict API requests     |
| HTTP 429      | Too Many Requests         |
| Retry-After   | Wait before retrying      |

**Today's key takeaway:** An SDET should validate not only API response data but also how APIs handle large datasets, sorting, filtering and excessive requests.

**Next lesson: Week 12 Day 5 – Contract Testing and API Compatibility.**
