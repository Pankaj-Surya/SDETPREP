# **API Testing – Additional Preparation**

## **Day 2: API Security and OWASP API Top 10**

Advanced API Testing

Playwright + TypeScript

Interview Preparation

**Today's goal:** Understand common API security vulnerabilities and learn how to test APIs to ensure unauthorized users cannot access or modify sensitive data.

We will use simple e-commerce and banking examples.

## **1. What is API Security Testing?**

**Simple definition:**

API security testing verifies that APIs protect data and allow only authorized users to perform permitted operations.

For example:

- Customer A should access their own orders.
- Customer A should not access Customer B's orders.
- Normal users should not access admin APIs.
- Users should not modify restricted fields such as account balance or role.

**Interview answer:**

API security testing ensures authentication, authorization, data protection and access control are working correctly.

## **2. What is OWASP API Security Top 10?**

OWASP publishes a list of common API security risks.

The following is the **OWASP API Security Top 10 – 2023**.

| No.   | Vulnerability                                   | Simple meaning                                               |
| ----- | ----------------------------------------------- | ------------------------------------------------------------ |
| API1  | Broken Object Level Authorization (BOLA)        | Accessing another user's data                                |
| API2  | Broken Authentication                           | Weak authentication mechanisms                               |
| API3  | Broken Object Property Level Authorization      | Accessing or modifying restricted fields                     |
| API4  | Unrestricted Resource Consumption               | Excessive requests consuming resources                       |
| API5  | Broken Function Level Authorization             | Accessing functions without permission                       |
| API6  | Unrestricted Access to Sensitive Business Flows | Abusing important business operations                        |
| API7  | Server-Side Request Forgery (SSRF)              | Tricking the server into making unintended requests          |
| API8  | Security Misconfiguration                       | Incorrect security settings                                  |
| API9  | Improper Inventory Management                   | Old or undocumented APIs remain exposed                      |
| API10 | Unsafe Consumption of APIs                      | Trusting third-party API responses without proper validation |

Let's understand the most important ones for SDET interviews.

## **3. BOLA – Broken Object Level Authorization**

Very important interview topic

**Simple definition:**

BOLA happens when a user can access another user's resource by changing an object ID without proper authorization checks.

Example:

Suppose we have two customers:

- Customer A → User ID 101
- Customer B → User ID 102

Customer A requests:

```http
GET /api/users/101/orders
```

Expected: Customer A gets their orders.

But Customer A changes the URL:

```http
GET /api/users/102/orders
```

If the API returns Customer B's orders, we have a BOLA vulnerability.

[Privileged Access | SOFTwarfare](https://images.openai.com/static-rsc-4/29RVwDl-o9ZgwM6EjrW4qKLHGKHqPE93TmQFDg6hs_4iBZQYG-9n0ejKid-CT8p8X0H6inWJubDKsbmE8x-tpyth3PYzYIYs6ScieZn5I_9r2Xkuqp1HrY9cVKw_DCdr2NspTzpuc63bMYgeYOT_SyEGk9Oucht2idak2WeYF8o?purpose=inline)

[softwarfare.com](https://www.softwarfare.com/privileged-access?utm_source=chatgpt.com)

**How to test using Playwright:**

```typescript
import { test, expect } from '@playwright/test';

test('user cannot access another users orders', async ({ request }) => {

  const response = await request.get('/api/users/102/orders', {
    headers: {
      Authorization: `Bearer ${userAToken}`
    }
  });

  expect([403, 404]).toContain(response.status());

});
```

Here, `userAToken` belongs to Customer A.

Expected result: API should return 403 or 404 according to the security contract.

**Interview answer:**

I create two users, authenticate as User A and attempt to access User B's resources by modifying object IDs. I verify that the API denies unauthorized access.

## **4. Broken Authentication**

**Simple definition:**

Broken authentication occurs when an API does not properly verify a user's identity.

Examples:

- API accepts an expired token.
- API accepts an invalid token.
- API accepts a modified JWT.
- API allows requests without authentication.
- Token validation is incorrectly implemented.

**Test scenarios:**

| Scenario      | Expected result                |
| ------------- | ------------------------------ |
| No token      | 401                            |
| Invalid token | 401                            |
| Expired token | 401                            |
| Modified JWT  | 401                            |
| Valid token   | Successful response            |
| Revoked token | Rejected according to contract |

**Playwright example:**

```typescript
test('API should reject invalid token', async ({ request }) => {

  const response = await request.get('/api/profile', {
    headers: {
      Authorization: 'Bearer invalid-token'
    }
  });

  expect(response.status()).toBe(401);

});
```

## **5. Broken Object Property Level Authorization**

**Simple definition:**

This vulnerability occurs when users can access or modify fields that they are not authorized to access or modify.

Example:

An e-commerce user can update their profile.

Allowed fields:

- Name
- Email
- Phone number

Restricted fields:

- Role
- Account status
- Admin permission

Suppose a user sends:

```json
{
  "name": "John",
  "role": "ADMIN",
  "isAdmin": true
}
```

If the API accepts the restricted fields and promotes the customer to an administrator, it is a security vulnerability.

This is commonly associated with mass assignment.

**Playwright example:**

```typescript
test('user cannot change their role to admin', async ({ request }) => {

  const response = await request.patch('/api/profile', {
    data: {
      name: 'John',
      role: 'ADMIN',
      isAdmin: true
    },
    headers: {
      Authorization: `Bearer ${userToken}`
    }
  });

  // Verify restricted fields were not changed
  const profile = await request.get('/api/profile', {
    headers: {
      Authorization: `Bearer ${userToken}`
    }
  });

  const body = await profile.json();

  expect(body.role).not.toBe('ADMIN');
  expect(body.isAdmin).toBe(false);

});
```

Note: This example assumes the API ignores restricted fields and returns a successful update. Some APIs may reject the entire request instead. Verify the actual API contract.

## **6. Broken Function Level Authorization**

**Simple definition:**

A user can access a function or endpoint that should only be available to a different role.

Example:

| User          | Permission                     |
| ------------- | ------------------------------ |
| Customer      | View own orders                |
| Support agent | View permitted customer orders |
| Admin         | Manage users                   |

Suppose a normal customer calls:

```http
DELETE /api/admin/users/102
```

If the customer can delete another user, we have a Broken Function Level Authorization vulnerability.

**Playwright example:**

```typescript
test('normal user cannot access admin API', async ({ request }) => {

  const response = await request.delete('/api/admin/users/102', {
    headers: {
      Authorization: `Bearer ${userToken}`
    }
  });

  expect([403, 404]).toContain(response.status());

});
```

## **7. Other important OWASP vulnerabilities**

You don't need to memorize every technical detail today. Understand these concepts and their testing scenarios.

| Vulnerability             | Example                                           | What should we test?                        |
| ------------------------- | ------------------------------------------------- | ------------------------------------------- |
| Resource consumption      | Sending thousands of requests                     | Rate limits and request limits              |
| Sensitive business flow   | Abusing coupon or refund APIs                     | Prevent repeated or unauthorized operations |
| SSRF                      | Server fetches an unintended internal URL         | Validate allowed destination URLs           |
| Security misconfiguration | Debug errors expose internal details              | Check headers and error responses           |
| Improper inventory        | Old API version remains accessible                | Identify and secure deprecated endpoints    |
| Unsafe API consumption    | Third-party API returns malicious or invalid data | Validate external responses                 |

For injection vulnerabilities, also test inputs containing SQL/NoSQL injection patterns and verify that they are treated as data, not executable commands.

For example:

```json
{
  "email": "' OR '1'='1"
}
```

The API should validate the input safely and must not expose database information or bypass authentication.

## **8. Important API Security Test Checklist**

This is a practical checklist you can use when testing any API.

| No. | Test scenario                           |
| --- | --------------------------------------- |
| 1   | Request without authentication          |
| 2   | Request with invalid token              |
| 3   | Request with expired token              |
| 4   | User A accessing User B's data          |
| 5   | Normal user accessing admin endpoint    |
| 6   | User modifying restricted fields        |
| 7   | SQL/NoSQL injection inputs              |
| 8   | Excessive requests and rate limiting    |
| 9   | Sensitive information in API responses  |
| 10  | Sensitive information in error messages |
| 11  | Access to deprecated API versions       |
| 12  | Third-party API response validation     |

## **9. Real-world E-commerce Scenario**

Imagine we are testing an e-commerce application.

It has these APIs:

```plaintext
POST   /api/login
GET    /api/users/{id}/profile
GET    /api/orders/{id}
PATCH  /api/profile
DELETE /api/admin/users/{id}
POST   /api/payments
POST   /api/coupons/apply
```

As an SDET, I would consider:

- Can an unauthenticated user access an order?
- Can Customer A access Customer B's order?
- Can a normal user change their role to ADMIN?
- Can a normal user delete another customer?
- Can a coupon be applied repeatedly beyond its allowed usage?
- Can a payment API expose sensitive payment information?
- Can excessive requests overwhelm the API?

This is how we convert OWASP concepts into practical test scenarios.

## **10. Interview Questions and Answers**

**Q1. What is OWASP API Security Top 10?**

It is a list published by OWASP describing the most important security risks affecting APIs. It helps development and testing teams identify and prevent common API vulnerabilities.

**Q2. What is BOLA?**

BOLA occurs when an API fails to verify whether a user has permission to access a particular object. For example, Customer A accessing Customer B's order by changing the order ID.

**Q3. Difference between authentication and authorization?**

- Authentication: Who are you?
- Authorization: What are you allowed to access?

**Q4. Difference between BOLA and Broken Function Level Authorization?**

- BOLA: Accessing another user's resource.
- Broken Function Level Authorization: Accessing a function that your role is not permitted to use.

**Q5. What is mass assignment?**

Mass assignment occurs when an API automatically accepts fields from a request without properly restricting which fields users can modify.

**Q6. How do you test API security?**

I test authentication, authorization, object-level access, restricted fields, input validation, rate limiting and sensitive data exposure. I also verify that unauthorized requests are rejected.

**Q7. What is IDOR?**

Insecure Direct Object Reference occurs when an application exposes an object identifier and fails to verify whether the requesting user has permission to access that object. It is a common example of BOLA.

## **11. Today's Practical Assignment**

Use the same e-commerce application and write test scenarios for:

1. Customer A tries to access Customer B's profile.
2. Customer A tries to access Customer B's order.
3. Normal user tries to access an admin API.
4. User tries to change their role to ADMIN.
5. API receives an expired JWT.
6. API receives a request without a token.
7. User tries to apply the same coupon multiple times.
8. API receives malicious SQL input.

For each scenario, write:

- Test scenario
- Request method and endpoint
- Expected status code
- Expected result

## **12. Today's Revision**

**Remember these five important concepts**

1. BOLA – Accessing another user's data.
2. Broken Authentication – Improper identity verification.
3. Broken Property Level Authorization – Accessing or modifying restricted fields.
4. Broken Function Level Authorization – Accessing restricted functionality.
5. Injection – Sending malicious input to exploit the application.

**Most important interview point:** Always test authorization using multiple users and different roles, not just a valid authentication token.

# **Day 2 – API Security: Remaining OWASP API Security Top 10**

We have already covered these topics in detail:

1. **API1 – Broken Object Level Authorization (BOLA)**
2. **API2 – Broken Authentication**
3. **API3 – Broken Object Property Level Authorization**
4. **API5 – Broken Function Level Authorization**

Now let's cover the remaining six OWASP API Security risks with simple definitions, e-commerce examples, and Playwright testing ideas.

## **1. API4 – Unrestricted Resource Consumption**

**Simple definition:** An API allows users to consume excessive server resources without proper limits.

**Example:**

An e-commerce application provides this endpoint:

```http
GET /api/products?limit=1000000
```

A user requests one million products in a single API call.

Potential problems:

- High server memory usage.
- Slow API response.
- Database overload.
- Denial of Service (DoS).

**What should an SDET test?**

- Maximum pagination limit.
- Rate limiting.
- Large request payloads.
- Excessive repeated requests.
- Expensive search operations.

Example:

```typescript
import { test, expect } from '@playwright/test';

test('API should restrict excessive pagination', async ({ request }) => {
  const response = await request.get('/api/products?limit=1000000');

  expect([400, 422]).toContain(response.status());
});
```

The expected status depends on the API contract. The important thing is that the API should enforce a reasonable limit.

**Interview answer:** Unrestricted Resource Consumption happens when APIs do not properly limit resource usage. I test pagination limits, rate limits, large payloads and repeated requests to ensure the API cannot be easily overloaded.

## **2. API6 – Unrestricted Access to Sensitive Business Flows**

**Simple definition:** An API allows users to abuse important business operations by automating them or performing them excessively.

**Example:**

An e-commerce website offers a limited-time discount coupon.

```http
POST /api/coupons/apply
```

A user repeatedly applies the coupon to exploit the discount.

Other examples:

- Buying all available limited-stock products using automation.
- Creating unlimited free trial accounts.
- Abusing referral bonuses.
- Repeatedly booking and cancelling tickets.

**What should an SDET test?**

- Coupon usage limits.
- One-time promotion restrictions.
- Purchase limits per customer.
- Referral bonus restrictions.
- Business workflow restrictions.

Example:

```typescript
test('Coupon should not be applied beyond its allowed usage', async ({ request }) => {
  const firstResponse = await request.post('/api/coupons/apply', {
    data: { couponCode: 'WELCOME100' }
  });

  const secondResponse = await request.post('/api/coupons/apply', {
    data: { couponCode: 'WELCOME100' }
  });

  expect(firstResponse.ok()).toBeTruthy();

  // Expected rejection depends on coupon rules.
  expect([400, 409, 422]).toContain(secondResponse.status());
});
```

**Interview answer:** I test sensitive business flows to ensure users cannot exploit legitimate business operations through automation or repeated API requests. For example, I verify that a one-time coupon cannot be reused beyond its allowed limit.

## **3. API7 – Server-Side Request Forgery (SSRF)**

**Simple definition:** An attacker tricks the server into making requests to unintended internal or external resources.

**Example:**

An application provides an API to download an image from a URL.

```http
POST /api/image/download
```

Request:

```json
{
  "imageUrl": "https://example.com/product.png"
}
```

An attacker may try to provide a URL pointing to an internal server instead of a legitimate image.

Potential risks:

- Access to internal services.
- Exposure of sensitive server information.
- Unauthorized access to internal resources.

**What should an SDET test?**

- Only allow approved URL schemes.
- Reject URLs pointing to restricted internal resources.
- Validate external URLs.
- Test redirects and URL validation.
- Verify that internal server information is not exposed.

**Interview answer:** SSRF occurs when an API accepts a URL and the backend makes an unsafe request using that URL. I test URL validation, restricted destinations and redirects to ensure the server cannot be tricked into accessing internal resources.

## **4. API8 – Security Misconfiguration**

**Simple definition:** APIs have insecure configurations that expose sensitive information or create security weaknesses.

**Examples:**

- Debug mode enabled in production.
- Detailed stack traces returned in API responses.
- Missing security headers.
- Default credentials.
- Unnecessary HTTP methods enabled.
- Sensitive server information exposed.

Example of a bad API response:

```json
{
  "error": "Database connection failed",
  "database": "production-db",
  "username": "admin",
  "internalServer": "10.0.0.10"
}
```

This response exposes internal information.

**What should an SDET test?**

- Error responses should not expose stack traces.
- Sensitive information should not appear in responses.
- Security headers should be configured correctly.
- Production APIs should not expose debug details.
- Unnecessary HTTP methods should be restricted.

Example:

```typescript
test('API should not expose internal server information', async ({ request }) => {
  const response = await request.get('/api/invalid-endpoint');

  const body = await response.text();

  expect(body).not.toContain('production-db');
  expect(body).not.toContain('stack trace');
  expect(body).not.toContain('password');
});
```

**Interview answer:** Security misconfiguration means insecure server or API settings expose vulnerabilities. I validate error handling, security headers, debug settings and information leakage.

## **5. API9 – Improper Inventory Management**

**Simple definition:** Organizations fail to properly track and manage their APIs, including old, deprecated or undocumented versions.

**Example:**

An e-commerce application has two API versions:

```http
GET /api/v1/users
GET /api/v2/users
```

The company has migrated to V2, but V1 is still accessible and may contain old security weaknesses.

Potential problems:

- Deprecated APIs remain exposed.
- Old endpoints lack security controls.
- Test or staging APIs are publicly accessible.
- Documentation does not match deployed APIs.

**What should an SDET test?**

- Identify active API versions.
- Verify deprecated endpoints are handled correctly.
- Check that old versions follow required security rules.
- Validate API documentation against actual behavior.
- Check that test/debug endpoints are not exposed in production.

Example:

```typescript
test('Deprecated API should follow the retirement policy', async ({ request }) => {
  const response = await request.get('/api/v1/users');

  // Depending on the retirement policy:
  expect([200, 301, 404, 410]).toContain(response.status());
});
```

A `200` response may still be acceptable during a planned migration period, provided the old API remains secured and supported.

**Interview answer:** Improper Inventory Management happens when organizations do not maintain proper visibility of their APIs and versions. I test deprecated endpoints, undocumented APIs and version-specific security controls.

## **6. API10 – Unsafe Consumption of APIs**

**Simple definition:** An application trusts data received from third-party or external APIs without properly validating it.

**Example:**

An e-commerce application integrates with a third-party payment provider.

The payment provider returns:

```json
{
  "paymentStatus": "SUCCESS",
  "amount": 1000
}
```

But the application does not validate the response properly.

An unexpected or manipulated response could cause incorrect payment processing.

**What should an SDET test?**

- Invalid third-party responses.
- Missing required fields.
- Unexpected data types.
- Invalid status values.
- Malformed JSON.
- External API timeouts.
- Unexpected HTTP status codes.

Example:

```typescript
test('Application should handle invalid payment provider response', async ({ request }) => {
  // Assumes a controlled test endpoint that simulates
  // an invalid payment-provider response.
  const response = await request.post('/api/test/payment-provider', {
    data: {
      paymentStatus: 'UNKNOWN',
      amount: 'INVALID'
    }
  });

  expect([400, 422]).toContain(response.status());
});
```

**Interview answer:** Unsafe Consumption of APIs occurs when an application blindly trusts external API responses. I test malformed responses, unexpected fields, invalid values and third-party service failures.

## **Complete OWASP API Security Top 10 – Revision**

| OWASP | Vulnerability                                   | Simple meaning                                     |
| ----- | ----------------------------------------------- | -------------------------------------------------- |
| API1  | BOLA                                            | Accessing another user's data                      |
| API2  | Broken Authentication                           | Weak authentication controls                       |
| API3  | Broken Object Property Level Authorization      | Accessing or modifying restricted fields           |
| API4  | Unrestricted Resource Consumption               | Consuming excessive server resources               |
| API5  | Broken Function Level Authorization             | Accessing restricted functions                     |
| API6  | Unrestricted Access to Sensitive Business Flows | Abusing important business operations              |
| API7  | SSRF                                            | Tricking the server into making unsafe requests    |
| API8  | Security Misconfiguration                       | Insecure API/server configuration                  |
| API9  | Improper Inventory Management                   | Poor management of APIs and versions               |
| API10 | Unsafe Consumption of APIs                      | Trusting external API responses without validation |

## **Interview: Important differences**

| Comparison    | Difference                                                                                                        |
| ------------- | ----------------------------------------------------------------------------------------------------------------- |
| BOLA vs BFLA  | BOLA is unauthorized access to another user's object; BFLA is unauthorized access to a restricted function.       |
| API4 vs API6  | API4 focuses on resource consumption; API6 focuses on abusing business operations.                                |
| API7 vs API10 | API7 tricks your server into making unsafe requests; API10 involves trusting unsafe responses from external APIs. |
| API8 vs API9  | API8 is insecure configuration; API9 is poor API inventory and version management.                                |

## **Practical assignment**

Try to answer these scenarios as an SDET.

1. A user requests one million products in a single API request. Which OWASP risk?
2. A customer repeatedly applies a one-time coupon. Which OWASP risk?
3. An API accepts an image URL that points to an internal server. Which OWASP risk?
4. An API error exposes database credentials. Which OWASP risk?
5. An old API version remains accessible without proper security controls. Which OWASP risk?
6. An application trusts an invalid response from a third-party payment provider. Which OWASP risk?

**Quick OWASP assessment**

**1. A user requests one million products in one API call.**

API4 – Unrestricted Resource Consumption

API6 – Sensitive Business Flows

API8 – Security Misconfiguration



**2. A customer repeatedly uses a one-time coupon.**

API7 – SSRF

API6 – Sensitive Business Flows

API9 – Inventory Management



**3. An API downloads a URL that points to an internal server.**

API7 – SSRF

API10 – Unsafe Consumption

API4 – Resource Consumption



**4. An error response exposes database credentials.**

API9 – Inventory Management

API8 – Security Misconfiguration

API2 – Broken Authentication



**5. An old API version remains exposed without proper security controls.**

API5 – BFLA

API9 – Improper Inventory Management

API3 – Property Authorization



**6. The application trusts malformed data from a payment provider.**

API10 – Unsafe Consumption of APIs

API1 – BOLA

API6 – Sensitive Business Flows



Submit answers

**Day 2 takeaway:** An SDET should not only verify whether an API returns the correct response. They should also verify whether it protects user data, restricts access, handles abuse, protects business operations and safely integrates with external services.

Next lesson: **Day 3 – Advanced Authentication and Multi-tenancy Testing.**
