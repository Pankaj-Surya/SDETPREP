# **Week 12 – Day 2: Reusable API Clients and Service Abstraction**

**Today's goal:** Learn how to create reusable API methods so that we don't write the same API request code repeatedly.

## **1. What is a reusable API client?**

**Definition:** A reusable API client is a class that contains common API request methods, which can be reused across multiple test cases.

**Example:** Instead of writing `request.get()` separately in every test, we create one reusable method called `getProducts()`.

```typescript
async getProducts() {
  return await this.request.get('/api/products');
}
```

## **2. What is service abstraction?**

**Definition:** Service abstraction means hiding low-level API request details inside separate service classes and exposing simple methods to test cases.

**Example:**

Instead of writing the complete HTTP request in a test:

```typescript
await request.post('/api/users', {
  data: {
    name: 'Rahul',
    email: 'rahul@test.com'
  }
});
```

We simply call:

```typescript
await userService.createUser(userData);
```

The test becomes cleaner and easier to maintain.

## **3. Why do we need reusable API clients?**

**Definition:** Reusable API clients reduce duplicate code and make API automation easier to maintain.

**Example:**

Suppose 20 test cases need to create users.

Without reusable methods, we write the same POST request 20 times.

With a reusable API client, we create one `createUser()` method and reuse it in all 20 tests.

## **4. Recommended folder structure**

**Example:**

```plaintext
tests/
  api/
    users.spec.ts
    products.spec.ts
    orders.spec.ts

api/
  apiClient.ts
  userService.ts
  productService.ts
  orderService.ts

test-data/
  users.ts
```

- `apiClient.ts`: Common API configuration.
- `userService.ts`: User-related API methods.
- `productService.ts`: Product-related API methods.
- `orderService.ts`: Order-related API methods.
- `*.spec.ts`: Actual API test cases.

## **5. Build a reusable API client**

**Definition:** A base API client contains common functionality such as the request context and base API configuration.

**Example:&#x20;**`apiClient.ts`

```typescript
import { APIRequestContext } from '@playwright/test';

export class ApiClient {
  constructor(
    protected request: APIRequestContext
  ) {}

  async get(url: string) {
    return await this.request.get(url);
  }

  async post(url: string, data: object) {
    return await this.request.post(url, { data });
  }

  async put(url: string, data: object) {
    return await this.request.put(url, { data });
  }

  async patch(url: string, data: object) {
    return await this.request.patch(url, { data });
  }

  async delete(url: string) {
    return await this.request.delete(url);
  }
}
```

Now we have common GET, POST, PUT, PATCH and DELETE methods in one class.

## **6. Create a User Service**

**Definition:** A service class contains API methods related to a particular business resource.

**Example:&#x20;**`userService.ts`

```typescript
import { ApiClient } from './apiClient';

export class UserService extends ApiClient {

  async createUser(userData: object) {
    return await this.post('/api/users', userData);
  }

  async getUser(userId: number) {
    return await this.get(`/api/users/${userId}`);
  }

  async deleteUser(userId: number) {
    return await this.delete(`/api/users/${userId}`);
  }
}
```

Here, `UserService` reuses common methods from `ApiClient`.

## **7. Use the service in a Playwright test**

**Definition:** Test cases should call reusable service methods instead of directly implementing HTTP request logic.

**Example:&#x20;**`users.spec.ts`

```typescript
import { test, expect } from '@playwright/test';
import { UserService } from '../../api/userService';

test('Create user using reusable API client', async ({ request }) => {

  const userService = new UserService(request);

  const response = await userService.createUser({
    name: 'Rahul',
    email: 'rahul@test.com'
  });

  expect(response.status()).toBe(201);

  const body = await response.json();

  expect(body.name).toBe('Rahul');
});
```

## **8. Interview questions and answers**

**Q1. What is a reusable API client?**

It is a class that contains common HTTP request methods and can be reused across multiple API tests.

**Q2. What is service abstraction?**

It means hiding API implementation details inside service classes and exposing simple business-specific methods.

**Q3. Why do we create separate service classes?**

To organize API methods by business resources such as users, products and orders.

**Q4. What is the benefit of API framework architecture?**

It improves code reusability, maintainability, readability and scalability.

**Q5. What is the difference between API client and service class?**

- API client provides common HTTP methods.
- Service class provides business-specific API operations.

## **9. Quick revision**

| Concept             | Remember                     |
| ------------------- | ---------------------------- |
| Reusable API client | Common HTTP methods          |
| Service abstraction | Hides request implementation |
| ApiClient           | Base API functionality       |
| UserService         | User-related API methods     |
| ProductService      | Product-related API methods  |
| Test class          | Validates API behaviour      |
| Reusability         | Avoids duplicate code        |
| Maintainability     | Makes changes easier         |

**Today's key takeaway:** Keep common HTTP operations in an API client, business-specific operations in service classes, and validations in test files.

**Next lesson: Week 12 Day 3 – API Authentication Reuse and Token Expiry.**
