# **Week 12 – Day 3: API Authentication Reuse and Token Expiry**

**Today's goal:** Learn how to reuse authentication tokens across API requests and handle expired access tokens using Playwright.

## **1. What is API authentication reuse?**

**Definition:** API authentication reuse means generating an authentication token once and reusing it for multiple API requests instead of logging in before every request.

**Example:** In an e-commerce application:

1. Login using username and password.
2. Receive an access token.
3. Use the same token to get products.
4. Reuse the token to create an order.
5. Reuse the token to view order details.

## **2. What is an access token?**

**Definition:** An access token is a credential used to access protected API endpoints.

**Example:**

```http
GET /api/orders

Authorization: Bearer abc123token
```

The server validates the token before returning order details.

## **3. What is token expiry?**

**Definition:** Token expiry means an access token becomes invalid after a specific period.

**Example:** An access token expires after 15 minutes. If we send it after expiry, the API may return `401 Unauthorized`.

## **4. What is a refresh token?**

**Definition:** A refresh token is used to obtain a new access token when the current access token expires.

**Example:**

```plaintext
Login
  |
  v
Access Token
  |
  v
Access Token Expires
  |
  v
Use Refresh Token
  |
  v
New Access Token
  |
  v
Continue API Requests
```

## **5. What is a Token Manager?**

**Definition:** A Token Manager is a reusable class responsible for generating, storing and refreshing authentication tokens.

**Example:** Instead of writing login logic in every test, we create one `TokenManager` class.

### **Token Manager implementation**

```typescript
import { APIRequestContext } from '@playwright/test';

export class TokenManager {
  private accessToken = '';

  constructor(private request: APIRequestContext) {}

  async login() {
    const response = await this.request.post('/api/login', {
      data: {
        email: 'rahul@test.com',
        password: 'Test@123'
      }
    });

    if (!response.ok()) {
      throw new Error('Login failed');
    }

    const body = await response.json();
    this.accessToken = body.accessToken;

    return this.accessToken;
  }

  getToken() {
    return this.accessToken;
  }
}
```

## **6. Reuse the token in API requests**

**Definition:** We can pass the generated token through the `Authorization` header for subsequent protected API requests.

**Example:**

```typescript
import { test, expect } from '@playwright/test';
import { TokenManager } from './TokenManager';

test('Reuse authentication token', async ({ request }) => {

  const tokenManager = new TokenManager(request);

  const token = await tokenManager.login();

  const response = await request.get('/api/orders', {
    headers: {
      Authorization: `Bearer ${token}`
    }
  });

  expect(response.status()).toBe(200);
});
```

## **7. Handle token expiry and refresh**

**Definition:** When an access token expires, the automation framework should use the refresh token to request a new access token.

**Example:**

```typescript
async refreshToken(refreshToken: string) {
  const response = await this.request.post('/api/refresh-token', {
    data: { refreshToken }
  });

  if (!response.ok()) {
    throw new Error('Token refresh failed');
  }

  const body = await response.json();

  this.accessToken = body.accessToken;

  return this.accessToken;
}
```

*Note: The refresh endpoint and token response format depend on the application's authentication design. A complete implementation should also store and rotate the new refresh token when the server returns one.*

## **8. Important SDET test scenarios**

| Scenario                | Expected result                 |
| ----------------------- | ------------------------------- |
| Valid access token      | API returns successful response |
| Missing token           | 401 Unauthorized                |
| Invalid token           | 401 Unauthorized                |
| Expired token           | 401 Unauthorized                |
| Valid refresh token     | New access token generated      |
| Invalid refresh token   | Refresh request rejected        |
| Reuse refreshed token   | Protected API works             |
| Insufficient permission | 403 Forbidden                   |

## **9. Interview questions and answers**

**Q1. Why do we reuse authentication tokens?**

To avoid repeated login requests and make API automation more efficient.

**Q2. What happens when an access token expires?**

The protected API may return `401 Unauthorized`. We can use a valid refresh token to obtain a new access token.

**Q3. What is a Token Manager?**

It is a reusable component that manages token generation, storage and refresh.

**Q4. What is the difference between access token and refresh token?**

- Access token: Used to access protected APIs.
- Refresh token: Used to obtain a new access token.

**Q5. What is the difference between 401 and 403?**

- 401: Authentication is missing or invalid.
- 403: The user is authenticated but does not have permission.

## **10. Quick revision**

| Concept              | Remember                      |
| -------------------- | ----------------------------- |
| Authentication reuse | Reuse token across requests   |
| Access token         | Access protected APIs         |
| Refresh token        | Generate a new access token   |
| Token expiry         | Token becomes invalid         |
| Token Manager        | Manages authentication tokens |
| 401                  | Unauthorized                  |
| 403                  | Forbidden                     |

**Today's key takeaway:** A good API automation framework should generate authentication tokens efficiently, reuse them across requests and handle token expiry using refresh tokens.

**Next lesson: Week 12 Day 4 – Pagination, Sorting, Filtering and Rate Limits.**
