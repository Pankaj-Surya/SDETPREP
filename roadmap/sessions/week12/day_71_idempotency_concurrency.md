# **API Testing – Additional Preparation**

## **Day 1: API Idempotency and Concurrency Testing**

Advanced API Testing

Playwright + TypeScript

Interview Preparation

**Today's goal:** Understand how to prevent duplicate transactions and test APIs when multiple requests happen simultaneously.

We will use a simple e-commerce and banking example.

## **1. What is Idempotency?**

**Simple definition:**

Idempotency means sending the same API request multiple times should produce the same final result as sending it once.

In simple words: Repeating a request should not create duplicate operations.

**Real-world example: Payment API**

Imagine a customer clicks the Pay button to pay ₹1,000.

- First request: Payment successful.
- Network issue: Customer doesn't receive the response.
- Customer retries the payment.
- Without idempotency: Customer might be charged twice.
- With idempotency: Customer is charged only once.

[NPCI's New UPI Chargeback Rules: How They Impact You - Outlook Money](https://images.openai.com/static-rsc-4/9uuJJo07O8D5-Cqrlxw0K2VheKMxDq0BxOGoVshzU3z-Z-y6GjNvLuQoIWcEbfeF7gcoe-O_8oCF580ds0n3eIaP4iUYqhm1XApNO0ng9bWQlsbS4dFeN1XWkGa3Yq1SwZLEXc_a2jJdaFcTpzthOY9dVC2Gfv-ikIhbW6TOaEE?purpose=inline)

[outlookmoney.com](https://www.outlookmoney.com/banking/npcis-new-upi-chargeback-rules-what-they-mean-for-you?utm_source=chatgpt.com)

## **2. What is an Idempotency Key?**

An idempotency key is a unique identifier sent with an API request to prevent duplicate processing.

Example:

```http
POST /api/payments
Content-Type: application/json
Authorization: Bearer token
Idempotency-Key: payment-12345
```

Request body:

```json
{
  "orderId": "ORD101",
  "amount": 1000,
  "currency": "INR"
}
```

Suppose we send the same request twice with the same key.

| Request        | Idempotency key | Expected result           |
| -------------- | --------------- | ------------------------- |
| First request  | payment-12345   | Payment created           |
| Second request | payment-12345   | Existing payment returned |
| Third request  | payment-12345   | Existing payment returned |

**Important:** The server should not create another payment for the same key. The exact response status and replay behaviour depend on the API contract.

## **3. How do we test Idempotency?**

As an SDET, we should test these scenarios:

| Scenario                              | Expected result                                |
| ------------------------------------- | ---------------------------------------------- |
| Send request once                     | Payment created                                |
| Send same request twice with same key | No duplicate payment                           |
| Send same request three times         | Only one payment                               |
| Send request with a new key           | New payment created                            |
| Send same key with different payload  | Follow documented conflict/rejection behaviour |
| Retry after network timeout           | No duplicate payment                           |
| Retry after server error              | Follow documented retry behaviour              |

**Interview point:** Always verify the actual payment records or transaction count, not just the HTTP response.

## **4. Practical: Playwright API Testing**

Let's automate the idempotency scenario using Playwright and TypeScript.

**Scenario:** Create a payment and retry the same request with the same idempotency key.

```typescript
import { test, expect } from '@playwright/test';

test('should prevent duplicate payments', async ({ request }) => {

  const idempotencyKey = 'payment-12345';

  const payload = {
    orderId: 'ORD101',
    amount: 1000,
    currency: 'INR'
  };

  // First payment request
  const response1 = await request.post('/api/payments', {
    data: payload,
    headers: {
      'Idempotency-Key': idempotencyKey
    }
  });

  expect(response1.status()).toBe(201);

  const payment1 = await response1.json();

  // Retry the same request
  const response2 = await request.post('/api/payments', {
    data: payload,
    headers: {
      'Idempotency-Key': idempotencyKey
    }
  });

  expect(response2.status()).toBe(201);

  const payment2 = await response2.json();

  // Both requests should return the same payment
  expect(payment2.id).toBe(payment1.id);
});
```

*Note:* This example assumes the API returns 201 and the same payment ID for a replay. Adjust assertions according to the actual API contract.

## **5. What is Concurrency Testing?**

**Simple definition:**

Concurrency testing checks how an application behaves when multiple requests access or modify the same resource at the same time.

In simple words: What happens when multiple users perform the same operation simultaneously?

**Real-world banking example**

Suppose a bank account has ₹5,000.

Two withdrawal requests arrive simultaneously:

- Request A: Withdraw ₹4,000.
- Request B: Withdraw ₹4,000.

Expected result:

Only one withdrawal should succeed because the account doesn't have enough balance for both.

[APIPORTAL](https://images.openai.com/static-rsc-4/keaBJYr-ifRcBn7bt_98PMu5aGfp44g-p5Dx6dheeqxOiRlZdAoInUYhOLP-f9QfNhzoV0rOMyxl8U8DKk1Zbir060azUUHy44qDyY5MVOb42vCF_mLgRKbz7LxWILIArU6AFPJlvxeLyQDfyNsfMal3KnPmMlUzGU0l5l0pQtQ?purpose=inline)

[apiportal.vakifbank.com.tr](https://apiportal.vakifbank.com.tr/?utm_source=chatgpt.com)

| Request       | Amount | Expected result |
| ------------- | ------ | --------------- |
| Request A     | ₹4,000 | Success         |
| Request B     | ₹4,000 | Rejected        |
| Final balance | ₹1,000 | Correct         |

If both requests succeed, the system has a concurrency issue.

## **6. How do we test Concurrency using Playwright?**

Playwright provides `Promise.all()` to execute multiple API requests concurrently.

```typescript
import { test, expect } from '@playwright/test';

test('should prevent concurrent withdrawals', async ({ request }) => {

  const payload = {
    amount: 4000,
    accountId: 'ACC101'
  };

  const [response1, response2] = await Promise.all([

    request.post('/api/withdraw', {
      data: payload
    }),

    request.post('/api/withdraw', {
      data: payload
    })

  ]);

  const statuses = [
    response1.status(),
    response2.status()
  ];

  // Only one withdrawal should succeed
  expect(statuses.filter(status => status === 200).length).toBe(1);

  // The other withdrawal should be rejected
  expect(statuses.filter(status => status === 409).length).toBe(1);

});
```

*Note:* This assumes the API uses HTTP 200 for success and 409 for insufficient balance or transaction conflict. Use the actual contract's status codes. The test also requires a controlled account balance and isolated test data.

## **7. Idempotency vs Concurrency**

This is a common interview comparison.

| Idempotency                   | Concurrency                                              |
| ----------------------------- | -------------------------------------------------------- |
| Prevents duplicate operations | Handles simultaneous operations                          |
| Same request repeated         | Multiple requests at the same time                       |
| Uses idempotency keys         | Uses transaction isolation, locking or atomic operations |
| Example: Duplicate payment    | Example: Two simultaneous withdrawals                    |

**Remember:**

- Idempotency = Same request repeated.
- Concurrency = Multiple requests executed together.

## **8. Interview Questions and Answers**

**Q1. What is idempotency in API testing?**

Idempotency ensures that repeating the same API request does not create duplicate operations. For example, retrying a payment request should not charge the customer twice.

**Q2. How do you test duplicate payment scenarios?**

I send the same payment request multiple times with the same idempotency key and verify that only one payment record is created.

**Q3. What is concurrency testing?**

Concurrency testing verifies application behaviour when multiple requests access or modify the same resource simultaneously.

**Q4. How would you test two users withdrawing money simultaneously?**

I would create an account with a controlled balance, send two withdrawal requests concurrently and verify that the final balance is correct and no overdraft occurs.

**Q5. What is a race condition?**

A race condition occurs when the result of an operation depends on the timing or execution order of concurrent requests.

**Q6. How can developers prevent concurrency issues?**

Using database transactions, atomic operations, appropriate locking and transaction isolation.

## **9. Today's Practical Assignment**

Use an e-commerce payment API.

Try to write test cases for these scenarios:

1. Send the same payment request three times with the same idempotency key.
2. Send the same payment request with two different idempotency keys.
3. Send the same key with a different payment amount.
4. Two users try to purchase the last available product simultaneously.
5. Two withdrawal requests execute simultaneously when the account has insufficient balance for both.

## **10. Today's Revision**

**Key points to remember**

- Idempotency prevents duplicate operations.
- Idempotency keys uniquely identify a logical operation.
- Retrying a payment should not charge twice.
- Concurrency testing checks simultaneous requests.
- Race conditions can cause incorrect balances or inventory.
- Promise.all() helps execute concurrent API requests in Playwright.
- Always verify database state and business outcomes.

## **Quick Assessment**

**4 interview-level questions**

0/4 answered

**1. What prevents duplicate payment processing during retries?**

Promise.all()

Idempotency key

HTTP GET



**2. Two users purchase the last product simultaneously. Which testing type is relevant?**

Concurrency testing

Schema testing

UI testing



**3. Which Playwright/JavaScript method can execute requests concurrently?**

Promise.all()

JSON.parse()

Array.sort()



**4. What should you verify after retrying a payment?**

Only HTTP status

Only response time

One payment record and no duplicate charge



Submit answers

**Next lesson: Day 2 – API Security and OWASP API Top 10.** We will cover BOLA, IDOR, SQL injection, mass assignment and practical security testing using Playwright.
