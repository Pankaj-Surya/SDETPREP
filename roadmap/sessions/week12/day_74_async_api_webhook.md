# **Week 12 – Day 4: Async APIs and Webhook Testing**

**Today's goal:** Learn how to test asynchronous APIs, eventual consistency, polling, webhooks, retries and duplicate event handling using Playwright and TypeScript.

In normal API testing, we often send a request and immediately validate the response.

But in real product-based applications, many operations take time to complete.

For example:

- Payment processing.
- Order confirmation.
- Sending emails.
- Generating reports.
- Processing refunds.
- Inventory updates.

These are common asynchronous workflows.

## **1. Synchronous vs Asynchronous APIs**

### **Synchronous API**

**Simple definition:** The client sends a request and waits for the operation to complete before receiving the final response.

Example:

```http
GET /api/products/101
```

Response:

```json
{
  "productId": 101,
  "name": "Laptop",
  "price": 50000
}
```

The API returns the requested product details immediately.

**Synchronous flow**

Client sends request

Server processes request

Server returns response

### **Asynchronous API**

**Simple definition:** The client submits a request, but the actual processing happens later. The client receives an acknowledgement or processing reference and checks the result separately.

Example: Payment processing.

```http
POST /api/payments
```

Initial response:

```json
{
  "paymentId": "PAY101",
  "status": "PROCESSING"
}
```

Later, the payment status becomes:

```json
{
  "paymentId": "PAY101",
  "status": "SUCCESS"
}
```

**Asynchronous flow**

Client submits payment request

Server returns payment ID + PROCESSING

Background worker processes payment

Payment becomes SUCCESS or FAILED

Client checks final status or receives webhook

**Interview difference:**

| Synchronous                   | Asynchronous                             |
| ----------------------------- | ---------------------------------------- |
| Waits for operation result    | Processing continues in background       |
| Often returns final result    | Often returns acknowledgement first      |
| Simpler request-response flow | Requires status tracking or notification |
| Example: Get product          | Example: Process payment                 |

## **2. Eventual Consistency**

**Simple definition:** Eventual consistency means that after a successful operation, different parts of the system may not show the updated data immediately, but they should become consistent after some time.

### **E-commerce example**

A customer places an order.

Initially:

```plaintext
Order Service: Order CREATED
Inventory Service: Stock not yet updated
Reporting Service: Old order count
```

After background processing:

```plaintext
Order Service: Order CONFIRMED
Inventory Service: Stock updated
Reporting Service: New order count
```

The data becomes consistent eventually.

**Why does this happen?**

Modern applications often use:

- Microservices.
- Message queues.
- Background workers.
- Event-driven architecture.
- Distributed databases.

### **What should an SDET test?**

1. Verify the initial operation is accepted.
2. Verify the final status becomes correct.
3. Verify dependent services receive the update.
4. Verify the update happens within the agreed time.
5. Verify failed processing is retried or reported correctly.

**Important:** Do not assert that every service updates immediately unless the system explicitly promises immediate consistency.

## **3. Polling**

**Simple definition:** Polling means repeatedly calling an API to check whether an asynchronous operation has completed.

Example:

```http
GET /api/payments/PAY101/status
```

Possible responses:

```json
{
  "status": "PROCESSING"
}
```

Later:

```json
{
  "status": "SUCCESS"
}
```

### **Types of polling**

| Type                   | Explanation                                               |
| ---------------------- | --------------------------------------------------------- |
| Fixed interval polling | Check status every few seconds                            |
| Long polling           | Server holds a request until an update or timeout         |
| Short polling          | Client makes regular requests and receives current status |

### **Playwright example: Poll until payment succeeds**

```typescript
import { test, expect } from '@playwright/test';

test('payment should eventually become successful', async ({ request }) => {
  const createResponse = await request.post('/api/payments', {
    data: {
      orderId: 'ORD101',
      amount: 2500
    }
  });

  expect(createResponse.ok()).toBeTruthy();

  const payment = await createResponse.json();
  const paymentId = payment.paymentId;

  let finalStatus = '';

  await expect.poll(
    async () => {
      const statusResponse = await request.get(
        `/api/payments/${paymentId}/status`
      );

      expect(statusResponse.ok()).toBeTruthy();

      const body = await statusResponse.json();
      finalStatus = body.status;

      return finalStatus;
    },
    {
      timeout: 30000,
      intervals: [1000, 2000, 3000]
    }
  ).toBe('SUCCESS');
});
```

**Why use&#x20;**`expect.poll()`**?**

- Automatically retries the assertion.
- Avoids hardcoded fixed sleeps.
- Stops when the expected condition is satisfied.
- Fails after the configured timeout.

**Interview point:** Prefer condition-based polling over `waitForTimeout()` because fixed sleeps make tests slower and more flaky.

## **4. Webhooks**

**Simple definition:** A webhook is an HTTP callback through which one application automatically notifies another application when a particular event happens.

Instead of continuously asking whether something happened, the receiving application gets notified.

### **Real-world example: Payment webhook**

Suppose our e-commerce application uses an external payment gateway.

When payment succeeds, the payment gateway sends a notification to our application.

```http
POST /api/webhooks/payment
```

Request body:

```json
{
  "eventId": "EVT101",
  "eventType": "PAYMENT_SUCCESS",
  "paymentId": "PAY101",
  "orderId": "ORD101",
  "amount": 2500
}
```

Our application receives the event and updates the order status.

**Webhook flow**

**E-commerce application**

Creates payment request

**Payment gateway**

Processes payment

**Webhook notification**

PAYMENT_SUCCESS event sent to our API

**E-commerce webhook endpoint**

Validates event and updates order

### **Polling vs Webhooks**

| Polling                                         | Webhook                                           |
| ----------------------------------------------- | ------------------------------------------------- |
| Client repeatedly checks status                 | Server sends event notification                   |
| Client initiates each check                     | Event triggers notification                       |
| Can create unnecessary API calls                | Notification is sent when event occurs            |
| Example: Check payment status every few seconds | Example: Payment gateway notifies payment success |

**Interview answer:** Polling means repeatedly requesting an API to check the status of an operation. A webhook is an event-driven callback where the external system sends a notification when something happens.

## **5. How to test webhooks**

As an SDET, you need to validate both the incoming webhook and its business impact.

Consider this scenario:

Payment gateway sends `PAYMENT_SUCCESS`.

You should verify:

1. Correct webhook endpoint receives the event.
2. Event payload is valid.
3. Event signature is verified.
4. Correct payment and order are identified.
5. Order status is updated.
6. Duplicate events do not cause duplicate processing.
7. Invalid events are rejected.
8. Processing failures are handled safely.

### **Important webhook test scenarios**

| Scenario                   | Expected behavior                 |
| -------------------------- | --------------------------------- |
| Valid webhook              | Event processed                   |
| Invalid payload            | Rejected                          |
| Missing required fields    | Rejected                          |
| Invalid signature          | Rejected                          |
| Duplicate event            | Not processed twice               |
| Unknown event type         | Handled according to contract     |
| Payment failure event      | Order follows failure workflow    |
| Webhook processing failure | Retry or recovery mechanism works |
| Delayed webhook            | Correct state eventually reached  |
| Out-of-order events        | Final state remains correct       |

## **6. Webhook signature validation**

**Simple definition:** A webhook signature helps the receiving application verify that the event came from a trusted sender and that its contents have not been tampered with.

For example, a payment provider signs the webhook payload using a secret.

The receiver validates the signature before processing the event.

Example header:

```http
POST /api/webhooks/payment
Content-Type: application/json
X-Webhook-Signature: signature-value
```

### **What should an SDET test?**

- Valid signature is accepted.
- Invalid signature is rejected.
- Missing signature is rejected.
- Modified payload with the old signature is rejected.
- Expired or replayed timestamp is rejected if the provider uses timestamp-based replay protection.

**Interview point:** Never trust a webhook just because it reaches your endpoint. Verify its signature before performing business operations.

## **7. Duplicate webhook events and idempotency**

This is an important product-company interview topic.

**Problem:** Payment providers may deliver the same webhook more than once because of network failures, retries or missing acknowledgements.

Example:

```plaintext
Payment gateway sends EVT101
          |
          v
Application processes payment success
          |
          v
Network acknowledgement fails
          |
          v
Payment gateway retries EVT101
```

If our application processes the event twice, it could:

- Create duplicate orders.
- Update inventory twice.
- Issue duplicate refunds.
- Send duplicate confirmation messages.

**Solution: Idempotent webhook processing**

The application should maintain processed event IDs and avoid processing the same event more than once.

Example:

```plaintext
First event: EVT101 → Processed
Second event: EVT101 → Already processed
Third event: EVT101 → Already processed
```

### **Playwright example**

Assume our test environment provides a controlled endpoint that simulates receiving payment webhooks.

```typescript
import { test, expect } from '@playwright/test';

test('duplicate webhook should not process payment twice', async ({ request }) => {
  const event = {
    eventId: 'EVT101',
    eventType: 'PAYMENT_SUCCESS',
    paymentId: 'PAY101',
    orderId: 'ORD101',
    amount: 2500
  };

  const firstResponse = await request.post('/api/test/webhooks/payment', {
    data: event
  });

  const secondResponse = await request.post('/api/test/webhooks/payment', {
    data: event
  });

  expect(firstResponse.ok()).toBeTruthy();
  expect(secondResponse.ok()).toBeTruthy();

  const result = await request.get('/api/test/payments/PAY101/processing-count');

  const body = await result.json();

  expect(body.processingCount).toBe(1);
});
```

This example assumes a test-only endpoint and processing-count API. In a real system, verify the actual business effect, such as one payment record, one inventory deduction and one order confirmation—not merely the HTTP response.

**Important distinction:**

- Idempotency key: usually identifies a request to prevent duplicate operations.
- Webhook event ID: identifies an event to prevent duplicate event processing.

Both help prevent duplicate business effects.

## **8. Webhook retries and failure handling**

What happens if our application is temporarily unavailable when a payment provider sends a webhook?

A reliable provider may retry delivery.

Example:

```plaintext
Attempt 1 → HTTP 500
Attempt 2 → HTTP 500
Attempt 3 → HTTP 200
```

The provider may use exponential backoff, where the delay between retries increases.

### **What should an SDET test?**

| Scenario                  | Expected behavior                                 |
| ------------------------- | ------------------------------------------------- |
| Receiver returns 500      | Provider retries according to policy              |
| Receiver returns 200      | Event acknowledged                                |
| Temporary network failure | Event is retried                                  |
| Repeated delivery         | No duplicate business processing                  |
| Maximum retries exhausted | Event is recoverable or moved to failure handling |
| Delayed retry             | Event is still processed safely                   |

**Important:** HTTP status codes and retry policies depend on the webhook provider. Some providers retry on specific 4xx/5xx responses, while others use different rules.

## **9. Out-of-order events**

**Simple definition:** Out-of-order events occur when events are received or processed in a different order from the order in which they were generated.

Example:

Payment gateway generates:

```plaintext
1. PAYMENT_PROCESSING
2. PAYMENT_SUCCESS
```

But our application receives:

```plaintext
1. PAYMENT_SUCCESS
2. PAYMENT_PROCESSING
```

If the application blindly updates the order status for every event, the final status could incorrectly become `PROCESSING`.

**What should an SDET test?**

- Send events in the correct order.
- Send events in reverse order.
- Send delayed events.
- Send duplicate events.
- Verify the final business state remains correct.

**Expected result:** A stale event must not incorrectly overwrite a newer valid state.

The application can handle this using event versions, timestamps, state-transition rules or other ordering mechanisms.

## **10. Dead Letter Queue (DLQ)**

**Simple definition:** A Dead Letter Queue stores messages that could not be successfully processed after the configured retry attempts.

Example:

```plaintext
Payment Event
     |
     v
Background Worker
     |
     v
Processing fails
     |
     v
Retry 1 → Failed
     |
     v
Retry 2 → Failed
     |
     v
Retry limit reached
     |
     v
Dead Letter Queue
```

Why is this important?

Without a recovery mechanism, failed events could be lost or remain stuck indefinitely.

**What should an SDET test?**

- Failed messages are retried according to policy.
- Messages move to DLQ after the retry limit.
- DLQ messages can be inspected and recovered.
- Reprocessing a DLQ message does not create duplicate business effects.
- Alerts are generated when appropriate.

**Interview answer:** A Dead Letter Queue stores messages that repeatedly fail processing. I would test retry limits, DLQ movement, recovery and duplicate processing protection.

## **11. Complete Playwright example: Async payment workflow**

Let's combine the concepts we learned.

Our scenario:

1. Create an order.
2. Initiate payment.
3. Receive a payment ID.
4. Poll until payment completes.
5. Verify the final order status.

```typescript
import { test, expect } from '@playwright/test';

test('order should be confirmed after asynchronous payment', async ({ request }) => {

  // Step 1: Create order
  const orderResponse = await request.post('/api/orders', {
    data: {
      productId: 'PROD101',
      quantity: 1
    }
  });

  expect(orderResponse.status()).toBe(201);

  const order = await orderResponse.json();

  // Step 2: Initiate payment
  const paymentResponse = await request.post('/api/payments', {
    data: {
      orderId: order.orderId,
      amount: 2500
    }
  });

  expect(paymentResponse.status()).toBe(202);

  const payment = await paymentResponse.json();

  expect(payment.status).toBe('PROCESSING');

  // Step 3: Poll for payment completion
  await expect.poll(async () => {
    const response = await request.get(
      `/api/payments/${payment.paymentId}/status`
    );

    expect(response.ok()).toBeTruthy();

    const body = await response.json();

    return body.status;
  }, {
    timeout: 30000,
    intervals: [1000, 2000, 3000]
  }).toBe('SUCCESS');

  // Step 4: Verify order status
  const finalOrderResponse = await request.get(
    `/api/orders/${order.orderId}`
  );

  expect(finalOrderResponse.ok()).toBeTruthy();

  const finalOrder = await finalOrderResponse.json();

  expect(finalOrder.status).toBe('CONFIRMED');
});
```

**Note:** The `202 Accepted` response is an example contract for an asynchronous operation. Your actual API may use another successful response status. Also, the example verifies the payment and order through APIs; webhook delivery itself needs a controlled receiver or integration test.

## **12. Interview questions and answers**

**Q1. What is an asynchronous API?**

An asynchronous API accepts a request and processes the operation in the background. The client can check the status later or receive a notification when processing completes.

**Q2. What is eventual consistency?**

Eventual consistency means that different services may temporarily show different data, but they should become consistent after some time.

**Q3. What is polling?**

Polling is repeatedly calling an API to check whether an operation has completed.

**Q4. What is a webhook?**

A webhook is an HTTP callback that notifies another application when a particular event occurs.

**Q5. What is the difference between polling and webhook?**

Polling requires the client to repeatedly check for updates. A webhook automatically sends a notification when an event occurs.

**Q6. Why do webhook providers retry events?**

They retry when delivery fails, for example because of network problems or server errors.

**Q7. How do you prevent duplicate webhook processing?**

I use the event ID to identify duplicate events and verify that the application processes each event only once.

**Q8. How do you test webhook security?**

I verify signature validation, reject invalid signatures, test replay protection and ensure untrusted events cannot trigger business operations.

**Q9. What is a Dead Letter Queue?**

A DLQ stores messages that could not be processed successfully after the configured retry attempts.

**Q10. How do you test eventual consistency?**

I trigger an operation and use condition-based polling to verify that dependent services eventually reflect the expected state within the agreed time.

**Q11. What is an out-of-order event?**

An event that is processed in a different order from the order in which it was generated. I verify that stale events do not overwrite newer business states.

## **13. Practical assignment**

Use our e-commerce application and write test scenarios for these cases.

| No. | Scenario                                    | What to validate         |
| --- | ------------------------------------------- | ------------------------ |
| 1   | Payment request returns PROCESSING          | Initial acknowledgement  |
| 2   | Payment eventually becomes SUCCESS          | Polling                  |
| 3   | Payment eventually becomes FAILED           | Failure handling         |
| 4   | Payment webhook arrives                     | Correct order update     |
| 5   | Webhook has an invalid signature            | Security validation      |
| 6   | Same webhook arrives twice                  | No duplicate processing  |
| 7   | Webhook delivery fails                      | Retry mechanism          |
| 8   | Webhook arrives late                        | Eventual consistency     |
| 9   | SUCCESS arrives before PROCESSING           | Out-of-order handling    |
| 10  | Event fails after maximum retries           | DLQ handling             |
| 11  | Payment succeeds but inventory update fails | Recovery and consistency |
| 12  | Webhook contains an unknown event type      | Safe handling            |

### **Think like an SDET**

Suppose the payment gateway sends the same `PAYMENT_SUCCESS` webhook three times.

Answer these questions:

1. Should the application create three orders?
2. Should the inventory be reduced three times?
3. Should the customer receive three confirmation emails?
4. How would you verify the final business state?

Expected understanding: The event should be processed idempotently. There should be only one intended business effect.

## **14. Quick assessment**

**Day 4 assessment**

0/8 answered

**1. An API accepts a payment request and returns PROCESSING. What type of API workflow is this?**

Synchronous

Asynchronous

Static



**2. What is eventual consistency?**

All services update instantly

Services become consistent after some time

Data is never updated



**3. What is polling?**

Repeatedly checking an API for status

Sending a webhook

Deleting an event



**4. Who initiates a webhook notification?**

The receiving client repeatedly

The event-producing system

The database tester



**5. Why should webhook event IDs be tracked?**

To improve UI design

To prevent duplicate event processing

To increase API response size



**6. What is a DLQ?**

A database query language

A queue for messages that repeatedly fail processing

An authentication token



**7. What is an out-of-order event?**

An event received in a different order from generation

An invalid JSON response

An expired access token



**8. What is preferable to a fixed sleep in Playwright async tests?**

A longer fixed sleep

Condition-based polling

Disabling assertions



Submit answers

## **Day 4 – Final revision checklist**

- Synchronous vs asynchronous APIs.
- Eventual consistency.
- Short polling vs long polling.
- Playwright `expect.poll()`.
- Webhook architecture and workflow.
- Webhook signature validation.
- Duplicate webhook handling.
- Webhook retry mechanisms.
- Out-of-order event handling.
- Dead Letter Queue.
- End-to-end asynchronous payment testing.

**Most important interview takeaway:** For asynchronous API testing, don't validate only the initial HTTP response. Validate the final business outcome, including retries, duplicate events, event ordering and consistency across dependent services.

**Next lesson – Day 5: API Performance Testing** (response time, throughput, latency, concurrency, load testing, stress testing and performance bottlenecks).
