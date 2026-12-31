# **Week 11 – Day 4: Playwright APIRequestContext and Request Fixture**

**Today's goal:** Learn how to send API requests using Playwright and automate GET and POST API testing.

## **1. What is APIRequestContext?**

**Definition:** `APIRequestContext` is a Playwright class that allows us to send HTTP requests directly to an API without opening a browser.

**Example:** Instead of opening the e-commerce website and navigating to the products page, we can directly call the products API to retrieve product details.

```typescript
const response = await request.get('/api/products');
```

## **2. What is the Playwright request fixture?**

**Definition:** `request` is a built-in Playwright fixture that provides an API request context for sending HTTP requests inside tests.

**Example:**

```typescript
import { test, expect } from '@playwright/test';

test('Get products', async ({ request }) => {
  const response = await request.get('/api/products');

  expect(response.status()).toBe(200);
});
```

Here:

- `request` is the built-in fixture.
- `get()` sends a GET request.
- `response` stores the API response.
- `status()` returns the HTTP status code.

## **3. Configure baseURL**

**Definition:** `baseURL` is the common API or application URL. It allows us to use relative URLs in our requests.

**Example:**

In `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    baseURL: 'https://api.example.com',
  },
});
```

Now we can write:

```typescript
await request.get('/api/products');
```

Instead of:

```typescript
await request.get('https://api.example.com/api/products');
```

## **4. GET API request**

**Definition:** GET is used to retrieve data from the server.

**Example:** Fetch all products from an e-commerce application.

```typescript
import { test, expect } from '@playwright/test';

test('Get all products', async ({ request }) => {
  const response = await request.get('/api/products');

  expect(response.status()).toBe(200);

  const responseBody = await response.json();

  console.log(responseBody);
});
```

**Important methods:**

| Method               | Purpose                                  |
| -------------------- | ---------------------------------------- |
| `request.get()`      | Send GET request                         |
| `response.status()`  | Get status code                          |
| `response.json()`    | Read JSON response                       |
| `response.ok()`      | Check whether status is in 200–299 range |
| `response.headers()` | Get response headers                     |

## **5. POST API request**

**Definition:** POST is used to send data to the server, commonly to create a new resource.

**Example:** Create a new product in an e-commerce application.

```typescript
import { test, expect } from '@playwright/test';

test('Create a product', async ({ request }) => {
  const response = await request.post('/api/products', {
    data: {
      name: 'Laptop',
      price: 50000,
      quantity: 5
    }
  });

  expect(response.status()).toBe(201);

  const responseBody = await response.json();

  expect(responseBody.name).toBe('Laptop');
});
```

Here:

- `post()` sends a POST request.
- `data` contains the request body.
- `201` indicates successful resource creation.
- `response.json()` reads the created product details.

*Note: These examples assume the API supports the shown endpoints and response structure.*

## **6. GET vs POST in Playwright**

| GET                         | POST                        |
| --------------------------- | --------------------------- |
| Retrieves data              | Sends data to the server    |
| Usually has no request body | Commonly has a request body |
| `request.get()`             | `request.post()`            |
| Example: Get products       | Example: Create product     |

## **7. Using APIRequestContext directly**

**Definition:** We can also create an API request context manually using `request.newContext()` instead of using the built-in fixture.

**Example:**

```typescript
import { test, expect, request } from '@playwright/test';

test('Create API context manually', async () => {
  const apiContext = await request.newContext({
    baseURL: 'https://api.example.com'
  });

  const response = await apiContext.get('/api/products');

  expect(response.status()).toBe(200);

  await apiContext.dispose();
});
```

**Interview point:** The built-in `request` fixture is convenient for normal tests. A manually created context is useful when we need separate API configurations or lifecycle control.

## **8. Interview questions and answers**

**Q1. What is APIRequestContext?**

It is a Playwright API that allows us to send HTTP requests directly without launching a browser.

**Q2. What is the request fixture?**

It is a built-in Playwright fixture that provides an API request context inside a test.

**Q3. How do you perform GET API testing in Playwright?**

We use `request.get()` and validate the response status and response body.

**Q4. How do you perform POST API testing?**

We use `request.post()` and pass the request payload using the `data` option.

**Q5. What is the difference between UI testing and API testing?**

UI testing validates application behaviour through the browser, whereas API testing validates backend endpoints directly.

**Q6. Do we need to launch a browser for API testing in Playwright?**

No. API tests can run without launching a browser.

## **9. Quick revision**

| Concept                | Remember                         |
| ---------------------- | -------------------------------- |
| APIRequestContext      | Sends API requests               |
| `request` fixture      | Built-in API fixture             |
| `baseURL`              | Common API URL                   |
| `request.get()`        | Retrieve data                    |
| `request.post()`       | Send/create data                 |
| `response.status()`    | Check status code                |
| `response.json()`      | Read response body               |
| `request.newContext()` | Create API context manually      |
| `dispose()`            | Release manually created context |

**Today's key takeaway:** Playwright supports API testing directly through `APIRequestContext`. We can use the built-in `request` fixture to automate GET and POST API requests without opening a browser.

**Next lesson: Week 11 Day 5 – PUT, PATCH, DELETE and CRUD API Automation.**
