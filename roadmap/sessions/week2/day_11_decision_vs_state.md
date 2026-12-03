# **Week 2 – Day 5: Decision Table Testing and State Transition Testing**

QA – 40 minutes

SQL / Git / Shell – 20 minutes

**Today's goal:** Learn how to test business rules involving multiple conditions and how to test application behavior when it moves from one state to another.

By the end of this lesson, you should be able to:

- Create a decision table from business requirements.
- Identify conditions, combinations, and expected actions.
- Understand state transition diagrams and tables.
- Test payment status changes in an ecommerce application.
- Explain both techniques in an SDET interview.

# **Part 1 – Decision Table Testing**

## **1. What is Decision Table Testing?**

Imagine an ecommerce application offers a discount coupon.

The business requirement says:

A customer can use the `SAVE10` coupon when:

1. The customer is logged in.
2. The cart amount is at least ₹1,000.

If both conditions are true, the customer receives a 10% discount. Otherwise, the coupon is rejected.

How many combinations should we test?

We have two conditions:

- Customer logged in? Yes / No
- Cart amount at least ₹1,000? Yes / No

We can create a table to cover all possible combinations.

This is called **Decision Table Testing**.

**Interview definition:**

Decision Table Testing is a black-box test design technique used to test combinations of input conditions and their corresponding actions or outcomes. It helps ensure that business rules are tested for all relevant combinations.

## **2. Understand the components of a decision table**

A decision table contains four important parts:

| Component              | Meaning                              |
| ---------------------- | ------------------------------------ |
| Conditions             | Business rules or input conditions   |
| Condition alternatives | Possible values such as Yes/No       |
| Actions                | Expected system behavior             |
| Rules                  | Different combinations of conditions |

Let's build our coupon example.

**Requirement:**

- Customer must be logged in.
- Cart amount must be ₹1,000 or more.
- If both are satisfied, apply a 10% discount.
- Otherwise, reject the coupon.

### **Step 1 – Identify conditions**

- C1: Is the customer logged in?
- C2: Is cart amount at least ₹1,000?

### **Step 2 – Identify possible combinations**

Two conditions, each with two possible values:

\\[ 2^2 = 4 \text{ combinations} \\]

### **Step 3 – Create the decision table**

**Coupon SAVE10 – Decision Table**

| **Conditions / Rules** | **R1** | **R2** | **R3** | **R4** |
| ---------------------- | ------ | ------ | ------ | ------ |
| Logged in?             | Yes    | Yes    | No     | No     |
| Cart ≥ ₹1,000?         | Yes    | No     | Yes    | No     |
| Apply 10% discount?    | Yes    | No     | No     | No     |
| Coupon accepted?       | Yes    | No     | No     | No     |

### **Step 4 – Convert rules into test cases**

| Test case | Login | Cart amount | Expected result               |
| --------- | ----- | ----------- | ----------------------------- |
| DT_TC_01  | Yes   | ₹1,500      | Coupon accepted; 10% discount |
| DT_TC_02  | Yes   | ₹500        | Coupon rejected               |
| DT_TC_03  | No    | ₹1,500      | Coupon rejected               |
| DT_TC_04  | No    | ₹500        | Coupon rejected               |

**Example calculation:**

If the cart amount is ₹1,500:

- Cart amount = ₹1,500
- Discount = 10% of ₹1,500 = ₹150
- Final amount before taxes and other charges = ₹1,350

## **3. Why is Decision Table Testing important?**

Consider a banking application.

A loan may be approved based on:

- Applicant's credit score.
- Monthly income.
- Existing loan obligations.

Testing each condition independently is not enough. We need to test combinations because the outcome depends on multiple conditions together.

Decision tables help:

- Identify missing business-rule combinations.
- Find conflicting or incomplete requirements.
- Reduce confusion in complex conditional logic.
- Create systematic test cases.
- Improve functional test coverage.

## **4. Another real-world example: Banking transaction**

**Requirement (illustrative):**

A bank allows a transaction only when:

- The account is active.
- The account has sufficient balance.
- The transaction amount is within the daily limit.

Three Yes/No conditions create:

\\[ 2^3 = 8 \text{ combinations} \\]

For example:

| Rule | Account active | Sufficient balance | Within daily limit | Expected |
| ---- | -------------- | ------------------ | ------------------ | -------- |
| R1   | Yes            | Yes                | Yes                | Approve  |
| R2   | Yes            | Yes                | No                 | Reject   |
| R3   | Yes            | No                 | Yes                | Reject   |
| R4   | Yes            | No                 | No                 | Reject   |
| R5   | No             | Yes                | Yes                | Reject   |
| R6   | No             | Yes                | No                 | Reject   |
| R7   | No             | No                 | Yes                | Reject   |
| R8   | No             | No                 | No                 | Reject   |

In a real banking system, we would also test transaction type, fraud checks, account restrictions, and other applicable rules.

**Important:** \\(2^n\\) gives the number of combinations when there are \\(n\\) independent binary conditions. If conditions have more than two possible values, the combination count is the product of the number of alternatives for each condition.

# **Part 2 – State Transition Testing**

## **5. What is State Transition Testing?**

Let's take an ecommerce payment example.

A customer places an order and starts payment.

Initially, the payment status is:

`Pending`

Depending on the payment gateway response, it can change to:

- `Success`
- `Failed`

If payment fails, the customer may retry. The payment can then move from `Failed` to `Pending`, followed by another result.

The application changes its behavior based on its current state and the event it receives.

Testing these changes is called **State Transition Testing**.

**Interview definition:**

State Transition Testing is a black-box test design technique used to verify how an application moves from one state to another based on events or actions. It checks valid transitions, invalid transitions, and the behavior associated with each state.

## **6. Understand states, events and transitions**

Three important terms:

| Term       | Meaning                            | Payment example         |
| ---------- | ---------------------------------- | ----------------------- |
| State      | Current condition of the system    | Pending                 |
| Event      | Something that happens             | Gateway returns success |
| Transition | Movement from one state to another | Pending → Success       |

### **Payment state flow**

**Ecommerce payment lifecycle**

**Order placed**

Payment initiated

**PENDING**

Waiting for payment gateway response

**Payment successful**

**SUCCESS**

Order confirmed

**Payment failed**

**FAILED**

Show failure message

Simplified payment flow. A retry can initiate a new payment attempt; it should not overwrite a previously successful payment.

## **7. Payment state transition table**

Let's define the allowed transitions for a simplified payment attempt.

| Current state | Event                            | Next state  | Expected behavior                    |
| ------------- | -------------------------------- | ----------- | ------------------------------------ |
| Pending       | Gateway success                  | Success     | Mark payment successful              |
| Pending       | Gateway failure                  | Failed      | Show failure message                 |
| Pending       | Gateway timeout                  | Pending     | Keep status pending; reconcile later |
| Failed        | Retry payment                    | Pending     | Start a new payment attempt          |
| Success       | Retry payment                    | Not allowed | Prevent duplicate charge             |
| Success       | Gateway failure for same attempt | Not allowed | Do not downgrade successful payment  |

This table is useful because it describes not just what the system should do, but also what it must not do.

**Important real-world distinction:** A timeout does not necessarily mean payment failed. The gateway might have processed the payment but the response was lost. The system should verify the payment status before allowing another charge.

## **8. Positive and negative state transition testing**

State transition testing includes both valid and invalid transitions.

**Positive scenarios:**

- Pending → Success
- Pending → Failed
- Failed → Pending (retry)
- Pending → Pending (timeout, while awaiting reconciliation)

**Negative scenarios:**

- Success → Failed
- Success → Pending for the same payment attempt
- Success → Success through an accidental duplicate charge
- Failed → Success without a new valid payment attempt or verified gateway update

The exact rules depend on the payment architecture and business requirements.

## **9. State transition coverage**

Two useful coverage ideas:

- **State coverage:** Have we visited every defined state?
- **Transition coverage:** Have we tested every defined valid transition?

For example, if the states are Pending, Success and Failed, visiting all three states gives state coverage. But it does not prove that every allowed transition has been tested.

A transition table helps us identify missing transitions and design test cases systematically.

# **Part 3 – Practical assignment: Payment status transitions (solved)**

The roadmap assignment is to create a payment-status transition table. Let's solve it as an interview-ready exercise.

## **10. Requirement**

An ecommerce application supports card payments.

1. When a customer initiates payment, status becomes Pending.
2. If the gateway confirms payment, status becomes Success.
3. If the gateway declines payment, status becomes Failed.
4. A failed payment can be retried.
5. A successful payment cannot be retried for the same payment attempt.
6. A gateway timeout leaves the payment Pending until status reconciliation.

### **Step 1 – Identify states**

- Pending
- Success
- Failed

### **Step 2 – Identify events**

- Initiate payment
- Gateway success
- Gateway failure
- Gateway timeout
- Retry payment
- Reconciliation confirms success
- Reconciliation confirms failure

### **Step 3 – Create the complete transition table**

| Current state | Event                            | Next state            | Valid?          |
| ------------- | -------------------------------- | --------------------- | --------------- |
| No payment    | Initiate payment                 | Pending               | Yes             |
| Pending       | Gateway success                  | Success               | Yes             |
| Pending       | Gateway failure                  | Failed                | Yes             |
| Pending       | Gateway timeout                  | Pending               | Yes             |
| Pending       | Reconciliation confirms success  | Success               | Yes             |
| Pending       | Reconciliation confirms failure  | Failed                | Yes             |
| Failed        | Retry payment                    | Pending (new attempt) | Yes             |
| Success       | Retry same payment               | Success               | No transition   |
| Success       | Gateway failure for same attempt | Success               | No transition   |
| Failed        | Duplicate failure notification   | Failed                | No state change |

### **Step 4 – Convert transitions into test cases**

| Test case | Scenario                                | Expected result                              |
| --------- | --------------------------------------- | -------------------------------------------- |
| ST_TC_01  | Initiate a new payment                  | Status becomes Pending                       |
| ST_TC_02  | Gateway returns success                 | Pending changes to Success                   |
| ST_TC_03  | Gateway declines payment                | Pending changes to Failed                    |
| ST_TC_04  | Gateway times out                       | Status remains Pending                       |
| ST_TC_05  | Reconciliation confirms payment         | Pending changes to Success                   |
| ST_TC_06  | Reconciliation confirms failure         | Pending changes to Failed                    |
| ST_TC_07  | Retry a failed payment                  | New attempt starts as Pending                |
| ST_TC_08  | Retry a successful payment              | No duplicate payment is created              |
| ST_TC_09  | Late failure notification after success | Successful payment remains Success           |
| ST_TC_10  | Duplicate failure notification          | No duplicate side effect or state corruption |

## **11. Important SDET scenario: Duplicate payment**

Consider this real-world situation:

1. Customer clicks Pay.
2. Payment gateway processes ₹2,000 successfully.
3. Gateway sends a success response.
4. The application does not receive the response due to a network timeout.
5. Customer clicks Pay again.

What should happen?

The system must avoid charging the customer twice.

Common mechanisms include:

- Idempotency keys for payment requests.
- Unique payment-attempt identifiers.
- Gateway status verification and reconciliation.
- Duplicate webhook/event handling.
- Database constraints and safe order-payment updates.

**Interview answer:**

"In payment testing, I verify valid and invalid state transitions, including timeouts, retries, duplicate callbacks and delayed gateway responses. I also check that the same payment attempt cannot be charged twice and that a successful payment is not incorrectly changed to Failed."

# **Part 4 – Playwright UI automation (20 minutes)**

Today's coding rotation is **Playwright UI automation**.

Let's automate a simple payment status flow through the user interface.

### **Example test cases**

Assume the application has:

- A Pay button.
- A payment status message.
- A Retry button shown after failure.

```

import { test, expect } from '@playwright/test';

test('Payment moves from Pending to Success', async ({ page }) => {
  await page.goto('/checkout');

  await page.getByRole('button', { name: 'Pay Now' }).click();

  await expect(page.getByText('Payment Pending')).toBeVisible();

  // Simulate gateway success through the test environment
  await page.route('**/api/payment', async route => {
    await route.fulfill({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify({ status: 'SUCCESS' })
    });
  });

  await expect(page.getByText('Payment Successful')).toBeVisible();
});

test('Failed payment can be retried', async ({ page }) => {
  await page.goto('/checkout');

  // Assume the test environment returns a payment failure
  await page.route('**/api/payment', async route => {
    await route.fulfill({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify({ status: 'FAILED' })
    });
  });

  await page.getByRole('button', { name: 'Pay Now' }).click();

  await expect(page.getByText('Payment Failed')).toBeVisible();

  await expect(
    page.getByRole('button', { name: 'Retry Payment' })
  ).toBeVisible();
});

```

**What are we validating?**

- Payment starts through the UI.
- The displayed status reflects the backend response.
- Failure displays an appropriate retry option.
- The user sees the correct state after an event.

*Note:* This is illustrative code. In a real test, configure network interception before the action that triggers the request. Use the application's actual route, selectors, and test-environment payment simulation.

# **Part 5 – Interview questions with answers**

**Q1. What is Decision Table Testing?**

It is a black-box test design technique used to test combinations of conditions and their expected outcomes. It is useful when business logic depends on multiple conditions.

**Q2. When do you use Decision Table Testing?**

When a feature has multiple conditions that determine the outcome, such as coupon eligibility, loan approval, discounts, or transaction authorization.

**Q3. How do you calculate the number of decision rules?**

For independent binary conditions, the number of combinations is \\(2^n\\), where n is the number of conditions.

For example, three binary conditions produce eight combinations.

**Q4. What is State Transition Testing?**

It verifies how a system moves from one state to another based on events or actions. It checks valid and invalid transitions.

**Q5. What is the difference between a state and a transition?**

A state represents the current condition of the application. A transition represents the movement from one state to another due to an event.

**Q6. What is state coverage?**

It measures whether all defined states have been visited during testing.

**Q7. What is transition coverage?**

It measures whether all defined transitions have been exercised during testing.

**Q8. Give an example of State Transition Testing in ecommerce.**

Payment moving from Pending to Success or Failed, and a failed payment moving to Pending when a retry is initiated.

**Q9. What is an invalid state transition?**

A transition that violates the defined business rules, such as allowing a successful payment attempt to be retried and charged again.

**Q10. How do you test payment timeout scenarios?**

I simulate delayed or missing gateway responses, verify that the payment remains Pending until reconciliation, and ensure retries cannot cause duplicate charges.

**Q11. What is the difference between EP, BVA and Decision Table Testing?**

- EP groups similar input values.
- BVA checks values around input boundaries.
- Decision Tables test combinations of business conditions.

**Q12. Can Decision Table Testing and State Transition Testing be used together?**

Yes. For example, a payment system may use a decision table to determine whether a transaction is allowed and state transition testing to verify how its status changes.

# **Part 6 – Today's quick revision notes**

**Decision Table Testing**

- Tests combinations of business conditions.
- Contains conditions, alternatives, rules and actions.
- Helps identify missing business-rule combinations.
- Binary conditions: number of combinations = \\(2^n\\).
- Example: Login + cart amount determine coupon eligibility.

**State Transition Testing**

- Tests movement between application states.
- State = current condition.
- Event = action or occurrence.
- Transition = movement between states.
- State coverage = all states visited.
- Transition coverage = all defined transitions tested.
- Example: Pending → Success / Failed.

**Remember**

Decision Table = What happens for each combination?

State Transition = What happens when the application changes state?

# **Part 7 – Today's study schedule**

| Duration  | Activity                         |
| --------- | -------------------------------- |
| 0–10 min  | Decision Table fundamentals      |
| 10–20 min | Coupon and banking examples      |
| 20–30 min | State Transition fundamentals    |
| 30–40 min | Payment transition assignment    |
| 40–50 min | Playwright UI automation         |
| 50–60 min | Interview questions and revision |

## **Self-assessment quiz**

**Day 5 quiz**

0/4 answered

**1. A coupon requires a logged-in user AND a cart amount of at least ₹1,000. How many combinations are there?**

2

3

4

**2. Which technique is best for testing Pending → Success and Pending → Failed?**

Equivalence Partitioning

State Transition Testing

Boundary Value Analysis

**3. What does transition coverage verify?**

Every input value

Every defined transition

Only successful states

**4. A payment times out, but the gateway may have processed it. What should the application do?**

Immediately mark it Failed

Charge again immediately

Keep it Pending and reconcile its status

Check answers

## **Next lesson – Week 2 Day 6**

**RTM, Test Coverage, Bug Lifecycle and Severity vs Priority**

We will cover:

1. Requirement Traceability Matrix (RTM).
2. How to map requirements to test cases.
3. Test coverage and how to identify gaps.
4. Bug/defect lifecycle and its states.
5. Severity vs Priority with ecommerce examples.
6. Solved assignment: Prepare an RTM and a complete bug report.

We'll also include practical examples from Playwright and Jira-style defect reporting.
