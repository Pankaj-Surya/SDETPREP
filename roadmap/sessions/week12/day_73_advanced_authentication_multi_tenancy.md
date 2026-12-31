# **Week 12 – Day 3: Advanced Authentication and Multi-tenancy Testing**

**Today's goal:** Understand how to test advanced authentication mechanisms and ensure that one customer's data is never accessible to another customer in a multi-tenant application.

We'll use our continuous e-commerce application example and Playwright with TypeScript.

## **1. Authentication vs Authorization**

First, understand the difference:

| Concept        | Meaning                                     | Example                                  |
| -------------- | ------------------------------------------- | ---------------------------------------- |
| Authentication | Verifies who you are                        | Login using email and password           |
| Authorization  | Verifies what you can access                | Customer can view their own orders       |
| Multi-tenancy  | Separates different customers/organizations | Company A cannot access Company B's data |

**Interview example:**

A user successfully logs in, so authentication is successful. But if that user tries to access another customer's order, authorization must prevent it.

## **2. OAuth 2.0**

**Simple definition:** OAuth 2.0 is an authorization framework that allows an application to access resources with limited permissions without sharing the user's password with that application.

Example:

You use your Google account to authorize another application to access certain Google resources.

OAuth 2.0 commonly involves:

- Resource Owner – the user.
- Client – the application requesting access.
- Authorization Server – issues access tokens.
- Resource Server – API that validates tokens and serves resources.

[Asterisk Update: A Technical Guide to Real-Time AI Integration | by Yusuf Avcı | Call Center Studio | Medium](https://images.openai.com/static-rsc-4/U0nc9Q3bm8Sds2OWIojoEhO2tjBzYgUj7Rm0dk4244RjID_ZlggXFEk0kpsNt57HzUTVPerXiZqAsXK5E8xac5y-wpFIqh1_tcPZ1uIKvTZh2thc7AC3dmSKPiyLysmKZ9Qj23Hr3a3whCJ_hd4-Z6Lna1ZbgIHsIv7eCSJ9_ak?purpose=inline)

[medium.com](https://medium.com/call-center-studio/asterisk-update-a-technical-guide-to-real-time-ai-integration-0ac8b5526158?utm_source=chatgpt.com)

### **Important OAuth 2.0 flows**

**A. Authorization Code Flow with PKCE**

Used commonly by browser-based and mobile applications.

Simple flow:

1. User opens the application.
2. Application redirects user to the authorization server.
3. User logs in and grants permission.
4. Application receives an authorization code.
5. Application exchanges the code and PKCE verifier for tokens.
6. Application uses the access token to call APIs.

**What is PKCE?**

PKCE stands for Proof Key for Code Exchange.

It protects the authorization code from being intercepted and misused by requiring a verifier when exchanging the code for tokens.

**B. Client Credentials Flow**

Used when one backend service communicates with another backend service without a user logging in.

Example:

```plaintext
Order Service
     |
     | Client ID + Client Secret
     v
Authorization Server
     |
     | Access Token
     v
Payment Service API
```

**Interview difference:**

| Authorization Code + PKCE     | Client Credentials                         |
| ----------------------------- | ------------------------------------------ |
| Usually involves a user       | No end-user login                          |
| User grants permission        | Service authenticates itself               |
| Common in browser/mobile apps | Common in backend-to-backend communication |

## **3. Access Token and Refresh Token**

Two important token types:

**Access Token**

- Used to access protected APIs.
- Usually short-lived.
- Sent in the Authorization header.

```http
Authorization: Bearer ACCESS_TOKEN
```

**Refresh Token**

- Used to obtain a new access token.
- Usually has a longer lifetime.
- Should be stored securely.
- Should not be sent to ordinary resource APIs.

### **Token refresh flow**

[OAuth 2.1 vs 2.0: What developers need to know](https://images.openai.com/static-rsc-4/gKL_qXCKO_b1p6vlTqxVik7eU2YpW8ONz8QvP38DlfSlwJEHJgtVE9R5pAz1aznfk-Tpb6jRsNDH4CW7Q15g0jeSYGdJGMpn1CF6auEi3iQlw6Y5JpxNRcRUhY3UWyyRh5EVcWhUd6nvtsqn7FvypKn7BZuV6rtVHja9Kps962o?purpose=inline)

[stytch.com](https://stytch.com/blog/oauth-2-1-vs-2-0/?utm_source=chatgpt.com)

Example:

1. User logs in.
2. Server returns access token and refresh token.
3. Access token expires.
4. Application sends refresh token to the token endpoint.
5. Server validates it and issues a new access token.

### **What should an SDET test?**

| Scenario                     | Expected behavior                     |
| ---------------------------- | ------------------------------------- |
| Valid access token           | API allows access                     |
| Expired access token         | API rejects access                    |
| Valid refresh token          | New access token issued               |
| Invalid refresh token        | Refresh rejected                      |
| Expired refresh token        | Refresh rejected                      |
| Revoked refresh token        | Refresh rejected                      |
| Reused rotated refresh token | Rejected according to rotation policy |

**Important: Refresh Token Rotation**

When a refresh token is used, the authorization server may issue a new refresh token and invalidate the old one.

Example:

```plaintext
Refresh Token A
      |
      v
Refresh API
      |
      v
New Access Token + Refresh Token B

Refresh Token A → Invalid
Refresh Token B → Valid
```

An important security test is to verify that the old refresh token cannot be reused after rotation.

## **4. Playwright: Testing token expiry and refresh**

Assume our test environment provides a login endpoint and a refresh endpoint.

```typescript
import { test, expect } from '@playwright/test';

test('expired access token should be rejected', async ({ request }) => {
  const response = await request.get('/api/orders', {
    headers: {
      Authorization: 'Bearer EXPIRED_ACCESS_TOKEN'
    }
  });

  expect(response.status()).toBe(401);
});
```

Test refresh token rotation:

```typescript
test('old refresh token should not be reused after rotation', async ({ request }) => {
  const firstRefresh = await request.post('/api/auth/refresh', {
    data: {
      refreshToken: 'VALID_REFRESH_TOKEN_A'
    }
  });

  expect(firstRefresh.ok()).toBeTruthy();

  const firstBody = await firstRefresh.json();

  expect(firstBody.accessToken).toBeTruthy();
  expect(firstBody.refreshToken).toBeTruthy();

  // Try using the old refresh token again.
  const secondRefresh = await request.post('/api/auth/refresh', {
    data: {
      refreshToken: 'VALID_REFRESH_TOKEN_A'
    }
  });

  expect([400, 401]).toContain(secondRefresh.status());
});
```

This example assumes the server rotates refresh tokens and invalidates the old token. The exact response status depends on the API contract.

**SDET point:** Never print real access tokens, refresh tokens, client secrets or passwords in test logs or reports. Use secure test configuration and dedicated test credentials.

## **5. API Keys**

**Simple definition:** An API key is a credential used to identify an application or API consumer.

Example:

A shipping service calls our e-commerce API using an API key.

```http
GET /api/shipping/status/ORD101
x-api-key: YOUR_API_KEY
```

### **What should an SDET test?**

| Scenario                 | Expected behavior                        |
| ------------------------ | ---------------------------------------- |
| Valid API key            | Request accepted                         |
| Missing API key          | Request rejected                         |
| Invalid API key          | Request rejected                         |
| Revoked API key          | Request rejected                         |
| Expired API key          | Request rejected, if expiry is supported |
| Insufficient permissions | Access denied                            |

Example:

```typescript
test('API should reject a missing API key', async ({ request }) => {
  const response = await request.get('/api/shipping/status/ORD101');

  expect([401, 403]).toContain(response.status());
});
```

**Important interview point:** An API key identifies the calling application. It does not automatically prove which end-user is making the request or what that user is authorized to access.

## **6. Multi-tenancy Testing**

This is one of the most important topics for product-based companies.

**Simple definition:** Multi-tenancy is an architecture where multiple customers or organizations use the same application, while their data and access remain logically isolated.

Example: An e-commerce SaaS platform supports two companies.

## **Multi-tenant e-commerce application**

**Shared application**

Same API and infrastructure

Tenant A

**ABC Store**

User: A101

Orders: A's orders

Customers: A's customers

Tenant B

**XYZ Store**

User: B201

Orders: B's orders

Customers: B's customers

Tenant data must remain isolated.

### **Example scenario**

Suppose:

- Tenant A = ABC Store.
- Tenant B = XYZ Store.
- User A101 belongs to ABC Store.
- User B201 belongs to XYZ Store.

Tenant A has this order:

```json
{
  "orderId": "ORD101",
  "tenantId": "TENANT_A",
  "amount": 2500
}
```

Tenant B has this order:

```json
{
  "orderId": "ORD202",
  "tenantId": "TENANT_B",
  "amount": 4000
}
```

User A101 should not be able to access order `ORD202`.

Even if User A101 changes the order ID or sends `tenantId: TENANT_B`, the server must enforce tenant isolation.

### **Important multi-tenancy test scenarios**

| Test scenario                              | Expected behavior           |
| ------------------------------------------ | --------------------------- |
| Tenant A accesses its own order            | Allowed                     |
| Tenant A accesses Tenant B's order         | Denied                      |
| Tenant A changes tenant ID in request body | Cannot access Tenant B data |
| Tenant A changes tenant ID in header       | Cannot access Tenant B data |
| Tenant A searches for Tenant B's customers | No Tenant B data returned   |
| Tenant A updates Tenant B's order          | Denied                      |
| Tenant A downloads Tenant B's invoice      | Denied                      |
| Tenant A exports customer data             | Only Tenant A data returned |

**Remember:** Tenant isolation must be checked across GET, POST, PUT, PATCH, DELETE, search, export and download operations—not only one GET endpoint.

## **7. Playwright: Multi-tenancy testing**

Let's create two test users belonging to different tenants.

Assume the test environment has already provided valid tokens for both users.

```typescript
import { test, expect } from '@playwright/test';

test('Tenant A should not access Tenant B order', async ({ request }) => {
  const tenantAResponse = await request.get('/api/orders/ORD202', {
    headers: {
      Authorization: 'Bearer TENANT_A_ACCESS_TOKEN'
    }
  });

  // The API contract may return either 403 or 404.
  expect([403, 404]).toContain(tenantAResponse.status());
});
```

### **Test tenant isolation when changing tenant ID**

```typescript
test('Tenant A should not access Tenant B data by changing tenant ID',
  async ({ request }) => {
    const response = await request.get('/api/orders', {
      headers: {
        Authorization: 'Bearer TENANT_A_ACCESS_TOKEN',
        'x-tenant-id': 'TENANT_B'
      }
    });

    expect([403, 404]).toContain(response.status());
  }
);
```

This test assumes the application uses an `x-tenant-id` header. Some applications derive tenant identity entirely from the authenticated user's token instead.

### **Test tenant isolation in search results**

```typescript
test('Tenant A should only receive its own orders', async ({ request }) => {
  const response = await request.get('/api/orders', {
    headers: {
      Authorization: 'Bearer TENANT_A_ACCESS_TOKEN'
    }
  });

  expect(response.ok()).toBeTruthy();

  const body = await response.json();

  for (const order of body.orders) {
    expect(order.tenantId).toBe('TENANT_A');
  }
});
```

This checks the returned records, not just the HTTP status.

**Important:** The strongest test uses known records from both tenants and verifies that no Tenant B records appear in Tenant A's results.

## **8. Advanced authentication scenarios worth knowing**

A few additional concepts are useful in senior SDET interviews.

| Concept                | Simple explanation                                     | What to test                                      |
| ---------------------- | ------------------------------------------------------ | ------------------------------------------------- |
| OAuth scopes           | Permissions granted to a token                         | Token with insufficient scope is rejected         |
| Token audience (`aud`) | Identifies the intended recipient of a token           | Token issued for another API is rejected          |
| Token issuer (`iss`)   | Identifies who issued the token                        | Untrusted issuer is rejected                      |
| Token revocation       | Invalidates a previously issued token                  | Revoked token cannot access protected resources   |
| mTLS                   | Both client and server authenticate using certificates | Missing or invalid client certificate is rejected |
| OpenID Connect (OIDC)  | Authentication layer built on OAuth 2.0                | Identity and ID token validation                  |

**Important distinction:**

- OAuth 2.0 primarily handles authorization.
- OpenID Connect adds an identity/authentication layer.
- JWT is a token format; it is not an authentication protocol by itself.

## **9. Real-world SDET test strategy**

Imagine you're testing a SaaS e-commerce platform with multiple organizations.

Your test setup should contain:

```plaintext
Tenant A
  ├── Admin A
  ├── Customer A1
  └── Order A101

Tenant B
  ├── Admin B
  ├── Customer B1
  └── Order B201
```

Test these areas:

1. Login and token generation for both tenants.
2. Access token expiry and refresh.
3. Refresh token rotation and revocation.
4. Different user roles and OAuth scopes.
5. Cross-tenant order access.
6. Cross-tenant customer search.
7. Cross-tenant update and delete attempts.
8. Cross-tenant invoice downloads and exports.
9. Tenant-specific configuration and permissions.
10. Verify no sensitive token or tenant data appears in logs.

### **Important interview question: How would you test a multi-tenant application?**

**Sample interview answer:**

"I would create at least two tenants with separate users and test data. First, I would verify that each tenant can access its own resources. Then I would attempt cross-tenant access by changing resource IDs, tenant IDs, request headers and query parameters. I would also test search, update, delete, export and download operations. Finally, I would verify that the backend enforces tenant isolation regardless of values supplied by the client."

## **10. Interview questions and answers**

**Q1. What is OAuth 2.0?**

OAuth 2.0 is an authorization framework that allows applications to access protected resources using limited permissions without sharing the user's password.

**Q2. What is PKCE?**

PKCE protects the OAuth authorization code flow by requiring a verifier during the token exchange.

**Q3. What is the difference between access and refresh tokens?**

An access token is used to call protected APIs. A refresh token is used to obtain a new access token when the existing one expires.

**Q4. What is refresh token rotation?**

The server issues a new refresh token when an existing one is used and invalidates the previous token, reducing the risk of token reuse.

**Q5. What is the Client Credentials flow?**

It allows backend services to authenticate with an authorization server and obtain access tokens without an end-user login.

**Q6. What is an API key?**

An API key identifies an application or API consumer. It does not automatically provide user-level authorization.

**Q7. What is multi-tenancy?**

Multi-tenancy allows multiple organizations to share an application while keeping their data and access logically isolated.

**Q8. How do you test tenant isolation?**

I create two tenants and verify that users from one tenant cannot read, update, delete, search or export another tenant's data.

**Q9. What happens if a user changes the tenant ID in the request?**

The backend must validate tenant access using trusted identity and authorization context. It must not blindly trust a tenant ID supplied by the client.

**Q10. What is the difference between OAuth 2.0 and JWT?**

OAuth 2.0 is an authorization framework. JWT is a format for representing claims that can be used in tokens.

## **11. Practical assignment**

Try these scenarios using our e-commerce application.

| No. | Scenario                                   | Your task                                   |
| --- | ------------------------------------------ | ------------------------------------------- |
| 1   | Access token has expired                   | Verify API rejects it                       |
| 2   | Refresh token is invalid                   | Verify refresh fails                        |
| 3   | Old refresh token is reused after rotation | Verify it is rejected                       |
| 4   | User token has insufficient scope          | Verify access is denied                     |
| 5   | Missing API key                            | Verify request is rejected                  |
| 6   | Tenant A accesses Tenant B order           | Verify access is denied                     |
| 7   | Tenant A changes `tenantId` to Tenant B    | Verify tenant isolation                     |
| 8   | Tenant A searches all customers            | Verify only Tenant A customers are returned |
| 9   | Tenant A attempts to delete Tenant B order | Verify deletion is denied                   |
| 10  | Tenant A downloads Tenant B invoice        | Verify access is denied                     |

## **12. Quick assessment**

**Day 3 assessment**

0/6 answered

**1. Which OAuth flow is commonly used with PKCE?**

Client Credentials

Authorization Code

Password Grant



**2. What is the primary purpose of a refresh token?**

Access database directly

Obtain a new access token

Identify a tenant



**3. What does an API key primarily identify?**

An API-consuming application

A database record

Always the end user



**4. Tenant A changes the tenant ID to Tenant B. What should happen?**

Return Tenant B data

Trust the request header

Backend denies unauthorized access



**5. What does OAuth 2.0 primarily provide?**

Authorization framework

Database encryption

UI automation



**6. Which test best verifies tenant isolation?**

Check only HTTP 200

Try cross-tenant read and write operations

Check page title



Submit answers

## **Day 3 – Final revision checklist**

- Understand OAuth 2.0 and its main flows.
- Understand Authorization Code with PKCE.
- Understand Client Credentials flow.
- Know access token vs refresh token.
- Understand refresh token rotation and revocation.
- Know API key testing scenarios.
- Understand multi-tenancy.
- Write cross-tenant access tests using Playwright.
- Explain tenant isolation confidently in an interview.

**Today's most important interview takeaway:** Authentication verifies identity, authorization controls permissions, and multi-tenancy ensures that one organization's data cannot leak to another organization.

**Next lesson – Day 4: Async APIs and Webhook Testing** (eventual consistency, polling, callbacks, webhook validation, retries and duplicate event handling).
