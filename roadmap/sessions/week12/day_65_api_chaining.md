# **Week 12 – Day 1: API Chaining and Dependent APIs**

**Today's goal:** Learn how to connect multiple API requests where the response of one API is used in the next API.

## **1. What is API chaining?**

**Definition:** API chaining means executing multiple API requests in sequence, where the output of one API is used as the input for another API.

**Example:** In an e-commerce application:

1. Create a user.
2. Login using the created user's credentials.
3. Get the authentication token.
4. Create an order using that token.

```plaintext

Create User API
      |
      v
Login API
      |
      v
Get Authentication Token
      |
      v
Create Order API
      |
      v
Order Created Successfully

```

## **2. What are dependent APIs?**

**Definition:** Dependent APIs are APIs where one request depends on data returned by another API.

**Example:**

- Create User API returns `userId`.
- Login API returns `accessToken`.
- Create Order API needs the `userId` and access token.

Without the required user or token, the next API request may fail.

## **3. How to perform API chaining in Playwright?**

**Definition:** In Playwright, we can store values from one API response in variables and pass them to subsequent API requests.

**Example: Create User → Login → Create Order**

```typescript
import { test, expect } from '@playwright/test';

test('Complete e-commerce API flow', async ({ request }) => {

  // 1. Create user
  const userResponse = await request.post('/api/users', {
    data: {
      name: 'Rahul',
      email: 'rahul@test.com',
      password: 'Test@123'
    }
  });

  expect(userResponse.status()).toBe(201);

  const user = await userResponse.json();
  const userId = user.id;

  // 2. Login user
  const loginResponse = await request.post('/api/login', {
    data: {
      email: 'rahul@test.com',
      password: 'Test@123'
    }
  });

  expect(loginResponse.status()).toBe(200);

  const loginData = await loginResponse.json();
  const token = loginData.accessToken;

  // 3. Create order using userId and token
  const orderResponse = await request.post('/api/orders', {
    headers: {
      Authorization: `Bearer ${token}`
    },
    data: {
      userId: userId,
      productId: 101,
      quantity: 2
    }
  });

  expect(orderResponse.status()).toBe(201);

  const order = await orderResponse.json();

  expect(order.userId).toBe(userId);
});
```

*Note: This example assumes the APIs return the shown fields and accept these payloads. Actual endpoints and response formats depend on the application.*

## **4. Why is API chaining important for SDETs?**

**Definition:** API chaining helps test complete business workflows instead of testing individual endpoints separately.

**Example:** For an e-commerce application, we can validate the complete customer journey:

| Step | API          | Validation            |
| ---- | ------------ | --------------------- |
| 1    | Create user  | User created          |
| 2    | Login        | Token generated       |
| 3    | Get products | Products retrieved    |
| 4    | Create order | Order created         |
| 5    | Get order    | Correct order details |
| 6    | Cancel order | Order cancelled       |

## **5. What happens if one API fails?**

**Definition:** In a dependent API flow, a failure in an earlier request can prevent later requests from executing correctly.

**Example:**

If the login API returns `401`, the order API should not execute using an invalid or missing token.

```typescript
const loginResponse = await request.post('/api/login', {
  data: {
    email: 'rahul@test.com',
    password: 'WrongPassword'
  }
});

expect(loginResponse.status()).toBe(401);

// Do not continue to create an order.
```

## **6. Important interview questions**

**Q1. What is API chaining?**

API chaining means executing multiple dependent API requests and passing response data from one request to another.

**Q2. Give a real-world example of API chaining.**

Create a user, login, get an access token and use that token to create an order.

**Q3. How do you pass data between APIs in Playwright?**

I extract values from the response using `response.json()` and store them in variables. Then I pass those variables into subsequent API requests.

**Q4. Why do we use API chaining in automation?**

It helps validate complete business workflows and interactions between multiple APIs.

**Q5. What should happen if an API in the chain fails?**

We should validate the failure and stop dependent operations rather than continue with invalid data.

## **7. Quick revision**

| Concept              | Remember                             |
| -------------------- | ------------------------------------ |
| API chaining         | Connecting multiple API requests     |
| Dependent API        | API that needs data from another API |
| `response.json()`    | Extract response data                |
| `userId`             | Example of data passed between APIs  |
| Access token         | Used for authenticated requests      |
| Bearer token         | Token sent in Authorization header   |
| Sequential execution | Execute dependent requests in order  |

**Today's key takeaway:** API chaining allows us to automate complete business workflows by passing data such as user IDs, tokens and order IDs between API requests.

**Next lesson: Week 12 Day 2 – Reusable API Clients and Service Abstraction.**
