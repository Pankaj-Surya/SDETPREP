# **Week 2 – Day 4: Boundary Value Analysis (BVA)**

QA – 40 minutes

Playwright UI – 20 minutes

**Today's goal:** Learn how to identify defects that occur at the minimum and maximum limits of input fields.

By the end of this lesson, you should be able to:

- Explain Boundary Value Analysis in an interview.
- Identify minimum and maximum boundaries.
- Select test values just below, at, and just above boundaries.
- Apply BVA to real-world ecommerce scenarios.
- Write Playwright tests for boundary conditions.

## **1. What is Boundary Value Analysis?**

Let's take a simple ecommerce example.

A shopping application allows customers to enter an order amount between ₹1 and ₹10,000.

**Requirement:**

- Minimum amount = ₹1
- Maximum amount = ₹10,000
- Both limits are inclusive.

A developer may accidentally introduce defects such as:

- Rejecting ₹1 even though it should be accepted.
- Accepting ₹0 even though it should be rejected.
- Rejecting ₹10,000 even though it should be accepted.
- Accepting ₹10,001 even though it should be rejected.

These defects commonly occur around the boundaries.

**Interview definition:**

Boundary Value Analysis is a black-box test design technique in which we test values at the boundaries of an input range and the values immediately below and above those boundaries.

## **2. Understand the boundary values**

Requirement: Amount must be between ₹1 and ₹10,000, inclusive.

For a basic three-value boundary approach, test:

- Minimum − 1
- Minimum
- Minimum + 1
- Maximum − 1
- Maximum
- Maximum + 1

**Minimum boundary**

# **₹0**

Below

# **₹1**

Minimum

# **₹2**

Above

**Maximum boundary**

## **₹9,999**

Below

## **₹10,000**

Maximum

## **₹10,001**

Above

Green = accepted; red = rejected.

| Test case | Input   | Expected result |
| --------- | ------- | --------------- |
| BVA_TC_01 | ₹0      | Reject          |
| BVA_TC_02 | ₹1      | Accept          |
| BVA_TC_03 | ₹2      | Accept          |
| BVA_TC_04 | ₹9,999  | Accept          |
| BVA_TC_05 | ₹10,000 | Accept          |
| BVA_TC_06 | ₹10,001 | Reject          |

**Why test these six values?**

Because boundary defects often occur when developers use incorrect comparison operators.

For example:

```
// Correct: both boundaries are inclusive
if (amount >= 1 && amount <= 10000) {
    return "Valid";
}

// Incorrect: excludes the minimum and maximum
if (amount > 1 && amount < 10000) {
    return "Valid";
}
```

A test using only ₹500 would not detect this boundary defect.

## **3. Two-value vs three-value BVA**

You may hear both approaches in interviews.

| Approach        | Values tested for a boundary                   |
| --------------- | ---------------------------------------------- |
| Two-value BVA   | Boundary and its immediate neighbour           |
| Three-value BVA | Boundary, one value below, and one value above |

For example, at the minimum boundary of ₹1:

- Two-value: ₹0, ₹1
- Three-value: ₹0, ₹1, ₹2

For the maximum boundary of ₹10,000:

- Two-value: ₹10,000, ₹10,001
- Three-value: ₹9,999, ₹10,000, ₹10,001

For today's exercises, we use the six-value three-point approach.

## **4. How to identify boundary values**

Follow this process:

**Step 1: Read the requirement**

Amount must be ₹1–₹10,000

**Step 2: Identify minimum and maximum**

Minimum = 1, Maximum = 10,000

**Step 3: Calculate boundary test values**

Min − 1, Min, Min + 1; Max − 1, Max, Max + 1

**Step 4: Execute and verify**

Check whether each value is accepted or rejected

## **5. Equivalence Partitioning vs Boundary Value Analysis**

Both techniques are important and are often used together.

Let's use the same amount requirement: ₹1–₹10,000.

| Equivalence Partitioning (EP)  | Boundary Value Analysis (BVA)  |
| ------------------------------ | ------------------------------ |
| Divides inputs into groups     | Focuses on input range edges   |
| Selects representative values  | Tests values around boundaries |
| Example: ₹500 from valid range | Examples: ₹0, ₹1, ₹2           |
| Reduces test cases             | Finds boundary-related defects |

**Visual comparison**

**EP – Representative values**

**Invalid**

## **₹0**

**Valid**

## **₹500**

**Invalid**

## **₹10,001**

**BVA – Values around the boundaries**

**₹0**

**₹1**

**₹2**

**₹9,999**

**₹10,000**

**₹10,001**

**Interview tip:** EP tests representative values from each class. BVA tests the edges of those classes, where defects are more likely.

## **6. Practical assignment – Solved answers**

### **Assignment 1: Amount validation**

**Requirement:** The order amount must be between ₹1 and ₹10,000, inclusive.

**Step 1 – Identify boundaries**

- Minimum = ₹1
- Maximum = ₹10,000

**Step 2 – Calculate test values**

| Test case | Calculation | Input   | Expected |
| --------- | ----------- | ------- | -------- |
| BVA_TC_01 | Min − 1     | ₹0      | Reject   |
| BVA_TC_02 | Min         | ₹1      | Accept   |
| BVA_TC_03 | Min + 1     | ₹2      | Accept   |
| BVA_TC_04 | Max − 1     | ₹9,999  | Accept   |
| BVA_TC_05 | Max         | ₹10,000 | Accept   |
| BVA_TC_06 | Max + 1     | ₹10,001 | Reject   |

**Step 3 – Test case details**

| Test case | Steps                    | Expected result         |
| --------- | ------------------------ | ----------------------- |
| BVA_TC_01 | Enter ₹0 and submit      | Amount validation error |
| BVA_TC_02 | Enter ₹1 and submit      | Amount accepted         |
| BVA_TC_03 | Enter ₹2 and submit      | Amount accepted         |
| BVA_TC_04 | Enter ₹9,999 and submit  | Amount accepted         |
| BVA_TC_05 | Enter ₹10,000 and submit | Amount accepted         |
| BVA_TC_06 | Enter ₹10,001 and submit | Amount validation error |

### **Assignment 2: Additional test conditions**

The six tests above assume the amount is a whole number and the requirement only defines a minimum and maximum.

In a real application, I would also clarify and test:

| Input                      | What to verify                                   |
| -------------------------- | ------------------------------------------------ |
| Empty amount               | Required field validation                        |
| Negative amount, e.g. −1   | Rejected                                         |
| Decimal amount, e.g. ₹1.50 | Accepted or rejected according to currency rules |
| Text, e.g. `abc`           | Numeric validation                               |
| Very large number          | Validation and safe handling                     |
| Zero                       | Rejected                                         |

**Important:** Don't assume decimal amounts are invalid. For a payment application, ₹1.50 may be perfectly valid. The requirement must define the permitted precision and currency rules.

### **Assignment 3: Password length boundary values**

Let's also apply BVA to the password rule from Day 3.

**Requirement:** Password length must be 8–16 characters, inclusive.

| Test case  | Length | Expected |
| ---------- | ------ | -------- |
| PWD_BVA_01 | 7      | Reject   |
| PWD_BVA_02 | 8      | Accept   |
| PWD_BVA_03 | 9      | Accept   |
| PWD_BVA_04 | 15     | Accept   |
| PWD_BVA_05 | 16     | Accept   |
| PWD_BVA_06 | 17     | Reject   |

This is a good example of using EP and BVA together:

- EP identifies below 8, 8–16, and above 16.
- BVA selects values around the limits.

## **7. Playwright API automation – 20 minutes**

Today's coding rotation is API automation.

Let's assume an API validates an order amount:

`POST /api/orders/validate`

Request body:

```
{
  "amount": 1
}
```

Assumed API contract:

- HTTP 200 for a valid amount.
- HTTP 400 for an invalid amount.
- Valid range is ₹1–₹10,000, inclusive.

### **Playwright API test**

```

import { test, expect } from '@playwright/test';

const amountTestCases = [
  { amount: 0, expectedStatus: 400 },
  { amount: 1, expectedStatus: 200 },
  { amount: 2, expectedStatus: 200 },
  { amount: 9999, expectedStatus: 200 },
  { amount: 10000, expectedStatus: 200 },
  { amount: 10001, expectedStatus: 400 }
];

for (const testCase of amountTestCases) {
  test(`Validate order amount: ${testCase.amount}`, async ({ request }) => {
    const response = await request.post('/api/orders/validate', {
      data: {
        amount: testCase.amount
      }
    });

    expect(response.status()).toBe(testCase.expectedStatus);
  });
}

```

**What are we doing?**

1. Created six boundary test values.
2. Stored them in an array.
3. Reused the same API request for every value.
4. Compared actual HTTP status with expected status.

**Real-world SDET consideration:** Don't verify only the status code. Also validate the response body, error code, validation message, and whether an invalid amount created an order or triggered a payment.

For example, if the API returns a successful response, we might additionally verify:

```
const body = await response.json();

expect(body.valid).toBe(true);
```

The endpoint, status codes, and response fields are illustrative; use the actual API contract in a project.

## **8. Interview questions with answers**

**Q1. What is Boundary Value Analysis?**

BVA is a black-box testing technique where we test values at the boundaries of an input range and immediately around those boundaries.

**Q2. Why do we use BVA?**

Because defects frequently occur at minimum and maximum limits due to incorrect conditions, calculations, or validation logic.

**Q3. What is the difference between two-value and three-value BVA?**

Two-value BVA checks the boundary and one adjacent value. Three-value BVA checks the boundary, the value immediately below it, and the value immediately above it.

**Q4. For a field accepting 1–100, what are the six three-value BVA test values?**

`0, 1, 2, 99, 100, 101`

**Q5. Is BVA applicable only to numeric fields?**

No. It also applies to string lengths, date ranges, file sizes, number of items, and other inputs with defined limits.

**Q6. What is the difference between EP and BVA?**

EP divides inputs into classes and selects representative values. BVA focuses on values at and around class boundaries.

**Q7. Can BVA be applied to password validation?**

Yes. For a password length of 8–16 characters, test lengths 7, 8, 9, 15, 16, and 17.

**Q8. How do you apply BVA in automation?**

I identify the boundaries, generate values around them, parameterize the test data, and execute the same automated test against each value.

**Q9. Is BVA enough for complete testing?**

No. It is one test design technique. I combine it with EP, decision tables, state transition testing, and other techniques depending on the requirement.

**Q10. What if the requirement does not specify whether the limits are inclusive?**

I clarify the requirement with the Product Owner or Business Analyst before finalizing expected results. I don't make assumptions about acceptance criteria.

## **9. Today's revision notes**

**Boundary Value Analysis – Quick Revision**

- BVA is a black-box test design technique.
- Focuses on minimum and maximum boundaries.
- Tests values just below, at, and just above boundaries.
- Helps detect boundary-related defects.
- Can be applied to numbers, dates, strings, and file sizes.
- Often used together with Equivalence Partitioning.

**Formula – Three-value BVA**

Minimum boundary:

- Min − 1
- Min
- Min + 1

Maximum boundary:

- Max − 1
- Max
- Max + 1

**Example: Amount ₹1–₹10,000**

`₹0, ₹1, ₹2, ₹9,999, ₹10,000, ₹10,001`

## **10. Today's 60-minute study schedule**

| Duration  | Activity                           |
| --------- | ---------------------------------- |
| 0–10 min  | BVA fundamentals                   |
| 10–20 min | Minimum and maximum boundaries     |
| 20–30 min | Solve amount and password examples |
| 30–40 min | EP vs BVA and interview questions  |
| 40–50 min | Playwright API automation          |
| 50–60 min | Revision and self-assessment       |

## **11. Self-assessment quiz**

Try these four questions to check your understanding.

**Day 4 quiz**

0/4 answered

**1. A field accepts values from 10 to 50, inclusive. What are the three-value BVA test values?**

10, 20, 50

9, 10, 11, 49, 50, 51

9, 11, 49, 51

**2. For a password length of 8–16, which value is just above the maximum boundary?**

15

16

17

**3. Which technique divides input data into groups?**

Boundary Value Analysis

Equivalence Partitioning

Regression Testing

**4. Why is testing only ₹500 insufficient for an amount range of ₹1–₹10,000?**

It is a valid value

It does not check the minimum and maximum boundaries

It tests too many values

Check answers

## **12. What comes next?**

**Week 2 – Day 5: Decision Table Testing and State Transition Testing**

We will cover two important techniques:

1. **Decision Table Testing:** How to test combinations of conditions and business rules. Example: coupon eligibility based on order amount and customer type.
2. **State Transition Testing:** How to test changes between states. Example: payment moving from Pending → Success or Pending → Failed.

We will also solve the payment-status transition table assignment ourselves, with practical examples and interview questions.
