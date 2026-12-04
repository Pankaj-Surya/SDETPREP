# **Week 2 – Day 6: RTM, Test Coverage, Bug Lifecycle, Severity vs Priority**

QA – 40 minutes

Revision – 20 minutes

**Today's goal:** Understand how to ensure every requirement is tested, measure testing completeness, report defects properly, and communicate their impact and urgency.

By the end of this lesson, you should be able to:

- Create a Requirement Traceability Matrix (RTM).
- Explain test coverage and identify coverage gaps.
- Understand the defect/bug lifecycle.
- Differentiate severity and priority.
- Prepare a professional bug report.
- Explain these topics confidently in an SDET interview.

# **Part 1 – Requirement Traceability Matrix (RTM)**

## **1. What is RTM?**

Imagine an ecommerce application has the following requirements:

1. Users should be able to log in.
2. Users should be able to add products to the cart.
3. Users should be able to apply coupons.
4. Users should be able to make payments.
5. Users should receive order confirmation.

The QA team creates test cases for these requirements.

But how do we know that every requirement has at least one test case?

How do we identify requirements that are not tested?

This is where RTM helps.

**Interview definition:**

A Requirement Traceability Matrix (RTM) is a document that maps requirements to their corresponding test cases. It helps ensure that all requirements are covered by testing and makes it easier to identify missing test coverage.

## **2. Why do we need RTM?**

RTM helps us:

- Ensure every requirement is tested.
- Identify requirements without test cases.
- Track test execution status against requirements.
- Identify the impact of requirement changes.
- Provide evidence of test coverage.
- Support audit and compliance activities.

**Real-world example:**

Suppose the Product Owner adds a new requirement:

> Users should be able to apply only one coupon per order.

The QA team can use RTM to identify which test cases need to be added or updated.

Without traceability, this requirement might be missed.

## **3. Understand RTM with an example**

Let's take an ecommerce checkout application.

**Requirements:**

| Requirement ID | Requirement                                 |
| -------------- | ------------------------------------------- |
| REQ_001        | User should be able to log in               |
| REQ_002        | User should be able to add products to cart |
| REQ_003        | User should be able to apply a valid coupon |
| REQ_004        | User should be able to complete payment     |
| REQ_005        | User should receive order confirmation      |

**Related test cases:**

| Test Case ID | Test scenario                       |
| ------------ | ----------------------------------- |
| TC_001       | Login with valid credentials        |
| TC_002       | Login with invalid password         |
| TC_003       | Add an available product to cart    |
| TC_004       | Add an out-of-stock product to cart |
| TC_005       | Apply a valid coupon                |
| TC_006       | Apply an expired coupon             |
| TC_007       | Complete payment successfully       |
| TC_008       | Handle payment failure              |
| TC_009       | Verify order confirmation           |

### **RTM table**

Requirement-to-test-case mapping

| Requirement ID | Test case IDs  | Coverage |
| -------------- | -------------- | -------- |
| REQ_001        | TC_001, TC_002 | Covered  |
| REQ_002        | TC_003, TC_004 | Covered  |
| REQ_003        | TC_005, TC_006 | Covered  |
| REQ_004        | TC_007, TC_008 | Covered  |
| REQ_005        | TC_009         | Covered  |

All 5 requirements mapped

Notice that one requirement can have multiple test cases.

For example, the login requirement has:

- Positive test case: valid credentials.
- Negative test case: invalid password.

### **RTM flow**

**Business requirements**

REQ_001, REQ_002, REQ_003...

**Test scenarios**

What needs to be tested?

**Test cases**

Detailed steps and expected results

**Test execution**

Pass / Fail / Blocked / Not Run

## **4. Types of traceability**

You may hear three types in interviews:

| Type                            | Meaning                   |
| ------------------------------- | ------------------------- |
| Forward traceability            | Requirements → Test cases |
| Backward (reverse) traceability | Test cases → Requirements |
| Bidirectional traceability      | Both directions           |

**Forward traceability:** Ensures every requirement has test coverage.

**Backward traceability:** Ensures every test case is linked to a valid requirement and avoids unnecessary or unrelated testing.

**Bidirectional traceability:** Provides both types of mapping.

# **Part 2 – Test Coverage**

## **5. What is Test Coverage?**

Test coverage tells us how much of the defined testing scope has been covered by our test cases or test execution.

For example:

Suppose an application has 100 requirements.

The QA team has created test cases for 80 requirements.

Then requirement coverage is:

\\[ \text{Requirement Coverage} = \frac{\text{Requirements covered}}{\text{Total requirements}} \times 100 \\]

\\[ = \frac{80}{100}\times100 = 80\\% \\]

So requirement coverage is 80%.

**Interview definition:**

Test coverage is a measure of how much of the defined requirements, functionality, code, or test scope has been exercised by testing.

## **6. Common types of test coverage**

There are different ways to measure coverage.

| Coverage type                | What it measures             | Example                      |
| ---------------------------- | ---------------------------- | ---------------------------- |
| Requirement coverage         | Requirements mapped to tests | 80 of 100 requirements       |
| Test case execution coverage | Test cases executed          | 90 of 100 test cases         |
| Code coverage                | Code exercised by tests      | 80% of statements executed   |
| Functional coverage          | Features/scenarios tested    | Login, cart, payment         |
| Branch coverage              | Decision branches exercised  | Both true and false branches |

### **A. Requirement coverage**

Suppose:

- Total requirements = 20
- Requirements covered by test cases = 18

\\[ \frac{18}{20}\times100=90\\% \\]

Requirement coverage = 90%.

### **B. Test execution coverage**

Suppose:

- Total test cases = 100
- Executed = 80
- Not executed = 20

\\[ \frac{80}{100}\times100=80\\% \\]

Execution coverage = 80%.

Note: Passed test cases are not the same as executed test cases. A failed test is still executed.

### **C. Code coverage**

Suppose a developer writes a function:

```
function calculateDiscount(amount) {
    if (amount >= 1000) {
        return amount * 0.10;
    }

    return 0;
}
```

If our automated tests only use an amount of ₹1,500, we execute the true branch but not the false branch.

A test with ₹500 is needed to exercise the other branch.

**Important:** High code coverage does not guarantee good testing. A test can execute a line of code without verifying the correct result.

## **7. Coverage gaps**

A coverage gap means an important requirement, scenario, condition, or code path is not adequately tested.

Example:

| Requirement                  | Test case        | Status  |
| ---------------------------- | ---------------- | ------- |
| Valid payment                | Payment success  | Covered |
| Invalid payment              | Payment failure  | Covered |
| Payment timeout              | Timeout handling | Missing |
| Duplicate payment prevention | Retry behavior   | Missing |

Even if we have tested successful and failed payments, timeout and duplicate payment scenarios are missing.

**SDET interview perspective:**

"I use RTM to identify whether every requirement is mapped to test cases. I also review test execution and scenario coverage to identify gaps, especially around negative flows, edge cases, integrations, and critical business risks."

# **Part 3 – Bug / Defect Lifecycle**

## **8. What is a bug?**

A bug is a defect in the software that causes the application to behave differently from the expected behavior.

**Example:**

Requirement: When a customer applies a valid 10% coupon to a ₹1,000 cart, the discount should be ₹100.

Actual behavior: The application applies ₹200 discount.

This is a defect because the actual result does not match the expected result.

## **9. Understand the bug lifecycle**

A defect generally moves through different stages from discovery to closure.

The exact statuses can vary between organizations and tools such as Jira.

**Typical defect lifecycle**

**New / Open**

QA reports the defect

**Assigned**

Defect assigned to a developer

**In Progress**

Developer investigates and fixes it

**Fixed**

Developer provides a fix

**Ready for Retest**

Fix deployed to QA environment

**Retest / Verification**

QA verifies the fix

**Closed**

Fix verified

**Reopened**

Issue still exists

A reopened defect normally goes back to the developer for further investigation and fixing.

### **Common defect statuses**

| Status             | Meaning                                      |
| ------------------ | -------------------------------------------- |
| New / Open         | QA has reported the defect                   |
| Assigned           | Defect assigned to a developer               |
| In Progress        | Developer is working on it                   |
| Fixed              | Developer has implemented a fix              |
| Ready for Retest   | Fix is available for QA verification         |
| Reopened           | Defect still exists after the fix            |
| Closed             | QA verified the fix                          |
| Rejected / Invalid | Reported behavior is not considered a defect |
| Duplicate          | Same issue has already been reported         |
| Deferred           | Fix postponed to a future release            |

Not every team uses every status.

## **10. Retesting vs Regression Testing**

These two terms are commonly asked in interviews.

| Retesting                                         | Regression Testing                                              |
| ------------------------------------------------- | --------------------------------------------------------------- |
| Verifies that a specific reported defect is fixed | Verifies that existing functionality still works after a change |
| Focuses on the failed test case                   | Covers impacted and related functionality                       |
| Example: Verify coupon now gives 10% discount     | Verify cart, payment and checkout still work after coupon fix   |

**Example:**

A developer fixes a coupon calculation defect.

- Retesting: Apply the coupon again and verify the discount is correct.
- Regression: Check that cart total, taxes, payment amount, and order summary are still correct.

A fix can resolve one defect but accidentally introduce another.

# **Part 4 – Severity vs Priority**

## **11. What is Severity?**

Severity describes how much impact a defect has on the application or its functionality.

In simple words:

**How badly does this bug affect the system?**

Examples:

- Payment processing is completely unavailable.
- Users cannot log in.
- A small icon is slightly misaligned.

## **12. What is Priority?**

Priority describes how urgently a defect needs to be fixed from a business or release perspective.

In simple words:

**How soon should we fix this bug?**

Examples:

- A payment defect must be fixed before release.
- A typo on the homepage may need immediate correction before a marketing campaign.
- A minor issue in a rarely used internal page can be scheduled later.

## **13. Severity vs Priority comparison**

| Severity                                 | Priority                                           |
| ---------------------------------------- | -------------------------------------------------- |
| Measures technical/functional impact     | Measures urgency of fixing                         |
| Focuses on application impact            | Focuses on business need                           |
| Usually assessed by QA with the team     | Usually decided with product/business stakeholders |
| Helps understand how serious a defect is | Helps decide when it should be fixed               |

Ownership can vary between organizations. QA, developers, product owners and project leads may all participate.

### **Common severity levels**

| Severity           | Meaning                                                | Example                                         |
| ------------------ | ------------------------------------------------------ | ----------------------------------------------- |
| Critical / Blocker | Core system unavailable or major business flow blocked | Payment service completely down                 |
| High               | Major functionality broken                             | Customer cannot complete checkout               |
| Medium             | Functionality partially affected                       | Coupon does not work for one supported category |
| Low                | Minor issue                                            | Small alignment issue                           |

### **Common priority levels**

| Priority    | Meaning                   |
| ----------- | ------------------------- |
| P0 / Urgent | Immediate action required |
| P1 / High   | Fix as soon as possible   |
| P2 / Medium | Fix in a planned release  |
| P3 / Low    | Fix when time permits     |

The naming and number of levels differ across teams.

## **14. Important interview concept: Severity and Priority can be different**

Let's understand this with real-world examples.

| Scenario                                                      | Severity | Priority | Reason                          |
| ------------------------------------------------------------- | -------- | -------- | ------------------------------- |
| Payment gateway unavailable                                   | Critical | High     | Customers cannot pay            |
| Homepage company logo slightly distorted before major launch  | Low      | High     | Important brand visibility      |
| Typo in an old internal report                                | Low      | Low      | Minimal business impact         |
| Rare crash in a core banking transaction flow                 | Critical | High     | Serious impact even if uncommon |
| Incorrect product description on a high-traffic campaign page | Medium   | High     | Business and customer impact    |

**Remember:** High severity does not always mean highest priority, and a low-severity issue can still have high priority.

### **Interview answer**

"Severity tells us how seriously a defect impacts the application, whereas priority tells us how urgently the defect should be fixed. Severity is based on impact, while priority is based on business urgency. Both are evaluated with the relevant stakeholders."

# **Part 5 – Practical Assignment: Solved Answers**

The roadmap assignment asks us to prepare an RTM and one complete bug report.

## **15. Assignment 1: Create an RTM**

**Application:** Ecommerce checkout

**Requirements:**

1. User should be able to log in.
2. User should be able to add an available product to the cart.
3. User should be able to apply a valid coupon.
4. User should be able to make payment.
5. User should receive order confirmation.

### **Solved RTM**

| Requirement ID | Requirement         | Test Case IDs  | Execution Status |
| -------------- | ------------------- | -------------- | ---------------- |
| REQ_001        | Login               | TC_001, TC_002 | Pass             |
| REQ_002        | Add product to cart | TC_003, TC_004 | Pass             |
| REQ_003        | Apply valid coupon  | TC_005, TC_006 | Fail             |
| REQ_004        | Complete payment    | TC_007, TC_008 | Not Run          |
| REQ_005        | Order confirmation  | TC_009         | Not Run          |

**Test case details:**

| Test case ID | Test scenario                | Expected result          |
| ------------ | ---------------------------- | ------------------------ |
| TC_001       | Login with valid credentials | Login successful         |
| TC_002       | Login with invalid password  | Error displayed          |
| TC_003       | Add available product        | Product added to cart    |
| TC_004       | Add out-of-stock product     | Product cannot be added  |
| TC_005       | Apply valid coupon           | Correct discount applied |
| TC_006       | Apply expired coupon         | Coupon rejected          |
| TC_007       | Complete successful payment  | Payment successful       |
| TC_008       | Payment failure              | Payment failure handled  |
| TC_009       | Verify order confirmation    | Confirmation displayed   |

For this example, TC_006 failed because the application incorrectly accepted an expired coupon.

### **What did we learn from this RTM?**

- All five requirements have test cases mapped.
- Coupon testing has a failure.
- Payment and order confirmation tests have not been executed.
- We should not say the feature is fully tested just because every requirement has a test case.

**Important distinction:**

- Requirement coverage: Are requirements mapped to tests?
- Execution coverage: Have the test cases been executed?
- Pass rate: How many executed tests passed?

These are different measurements.

## **16. Assignment 2: Calculate coverage**

Given:

- Total requirements = 20
- Requirements covered by test cases = 18
- Total test cases = 100
- Executed test cases = 80
- Passed test cases = 72
- Failed test cases = 8

**A. Requirement coverage**

\\[ \frac{18}{20}\times100 = 90\\% \\]

**Answer: 90%**

**B. Test execution coverage**

\\[ \frac{80}{100}\times100 = 80\\% \\]

**Answer: 80%**

**C. Test pass rate**

\\[ \frac{72}{80}\times100 = 90\\% \\]

**Answer: 90%**

**D. Test failure rate**

\\[ \frac{8}{80}\times100 = 10\\% \\]

**Answer: 10%**

Summary:

| Metric               | Result |
| -------------------- | ------ |
| Requirement coverage | 90%    |
| Execution coverage   | 80%    |
| Pass rate            | 90%    |
| Failure rate         | 10%    |

Note: These are illustrative metrics. Teams may define coverage denominators differently, especially when test cases are blocked, not applicable, or excluded.

## **17. Assignment 3: Prepare a complete bug report**

Let's create a professional bug report using an ecommerce coupon defect.

**Requirement:** A valid 10% coupon should apply a 10% discount to the cart amount.

**Actual behavior:** The application applies a 20% discount.

**BUG_101 – Incorrect coupon discount**

Failed

**Title**

Application applies 20% discount instead of 10% when SAVE10 coupon is applied.

**Environment**

- Environment: QA
- Browser: Chrome
- Application: Ecommerce web application
- Build: 1.0.0

**Preconditions**

- User is logged in.
- Product is available.
- Cart contains products worth ₹1,000.
- Coupon SAVE10 is valid.

**Test data**

- Cart amount: ₹1,000
- Coupon: SAVE10
- Expected discount: ₹100

**Steps to reproduce**

1. Log in to the application.
2. Add a product worth ₹1,000 to the cart.
3. Navigate to the cart.
4. Enter coupon SAVE10.
5. Click Apply.
6. Verify the discount amount.

**Expected result**

Application should apply a 10% discount (₹100).

**Actual result**

Application applies a 20% discount (₹200).

**Severity**

Medium

**Priority**

High

**Status:** New / Open

**Attachments:** Screenshot, browser console logs, network response and relevant test execution evidence.

### **Why Medium severity and High priority?**

- Severity is Medium because the coupon calculation is incorrect, but the checkout flow is still available.
- Priority is High because incorrect discounts can cause financial loss and affect customers.

The final classification should follow the team's severity and priority guidelines.

### **What makes a good bug report?**

A good bug report should be:

- Clear and easy to understand.
- Reproducible with exact steps.
- Supported by actual and expected results.
- Provided with relevant test data and environment details.
- Supported by screenshots, logs or network evidence where useful.
- Free from assumptions about the root cause.

**SDET tip:** When investigating an API-related defect, capture the request payload, response body, HTTP status, correlation ID and relevant logs where available. This makes debugging easier for developers.

# **Part 6 – More practical scenarios: Severity vs Priority**

Let's classify five interview-style scenarios.

| Scenario                                            | Suggested severity | Suggested priority |
| --------------------------------------------------- | ------------------ | ------------------ |
| All customers are unable to complete payment        | Critical           | High               |
| Product image is slightly misaligned                | Low                | Low                |
| Wrong discount applied during a major sale          | High               | High               |
| Typo in the homepage banner before a major campaign | Low                | High               |
| User cannot download an optional old invoice        | Medium             | Low                |

These are suggested classifications, not universal rules. Business impact, affected users, workarounds and release timelines can change the priority.

# **Part 7 – Interview questions with answers**

**Q1. What is RTM?**

RTM is a document that maps requirements to test cases. It helps ensure that requirements are covered and identifies missing test cases.

**Q2. Why is RTM important?**

It helps track requirement coverage, manage requirement changes, identify testing gaps and provide traceability.

**Q3. What are the types of traceability?**

Forward, backward (reverse), and bidirectional traceability.

**Q4. What is test coverage?**

It measures how much of the defined requirement, functionality, code or testing scope has been exercised.

**Q5. Is 100% test coverage enough to guarantee a defect-free application?**

No. Coverage only indicates what has been covered according to a particular metric. The quality of test cases, expected results, test data and risk coverage also matter.

**Q6. What is a defect lifecycle?**

It is the sequence of statuses a defect passes through, from reporting and assignment to fixing, retesting and closure.

**Q7. What is the difference between retesting and regression testing?**

Retesting verifies that a particular defect has been fixed. Regression testing checks that existing functionality has not broken because of the change.

**Q8. What is severity?**

Severity measures the impact of a defect on the application or its functionality.

**Q9. What is priority?**

Priority indicates how urgently a defect should be fixed from a business or release perspective.

**Q10. Can a low-severity bug have high priority?**

Yes. For example, a small typo on a major campaign page may have low technical impact but high business urgency.

**Q11. What information should a bug report contain?**

Bug ID, title, environment, preconditions, steps to reproduce, test data, expected result, actual result, severity, priority, status and attachments.

**Q12. What will you do if a developer rejects your bug?**

I will review the requirement, reproduce the issue, provide clear evidence and discuss the expected behavior with the developer or Product Owner. If the behavior is as designed, I will update the defect accordingly.

**Q13. What will you do if requirements change during testing?**

I will review the changed requirement, identify impacted test scenarios and test cases using RTM, update the test cases and automation where needed, and execute relevant regression tests.

**Q14. How do you decide what to test first when time is limited?**

I prioritize critical business flows, high-risk functionality, frequently used features, integrations and areas with a history of defects. I communicate any remaining testing gaps and risks.

# **Part 8 – Today's revision notes**

**1. RTM**

- Maps requirements to test cases.
- Forward: Requirements → Test cases.
- Backward: Test cases → Requirements.
- Bidirectional: Both directions.
- Helps identify missing coverage.

**2. Test Coverage**

- Requirement coverage = Requirements covered / Total requirements × 100.
- Execution coverage = Executed tests / Total planned tests × 100.
- Pass rate = Passed tests / Executed tests × 100.
- Code coverage measures code exercised by tests.

**3. Bug Lifecycle**

New → Assigned → In Progress → Fixed → Retest → Closed

If the defect still exists: Reopened.

**4. Severity vs Priority**

- Severity = How badly does it impact the application?
- Priority = How urgently should it be fixed?

**5. Retesting vs Regression**

- Retesting = Verify the specific fix.
- Regression = Verify existing functionality still works.

# **Part 9 – Today's 60-minute study schedule**

| Duration  | Activity                             |
| --------- | ------------------------------------ |
| 0–10 min  | RTM and traceability                 |
| 10–20 min | Test coverage and calculations       |
| 20–30 min | Bug lifecycle                        |
| 30–40 min | Severity, priority and bug report    |
| 40–50 min | SQL revision                         |
| 50–60 min | Git revision and interview questions |

### **20-minute coding/revision task: SQL + Git**

**SQL – 10 minutes**

Suppose we have a `test_execution` table:

| test_case_id | status  |
| ------------ | ------- |
| TC_001       | PASS    |
| TC_002       | PASS    |
| TC_003       | FAIL    |
| TC_004       | BLOCKED |
| TC_005       | PASS    |

Write a query to count test cases by status.

```

SELECT
    status,
    COUNT(*) AS total_tests
FROM test_execution
GROUP BY status;

```

Expected result:

| status  | total_tests |
| ------- | ----------- |
| PASS    | 3           |
| FAIL    | 1           |
| BLOCKED | 1           |

**Git – 10 minutes**

Revise these commands:

| Command                        | Purpose                            |
| ------------------------------ | ---------------------------------- |
| `git status`                   | Check working tree status          |
| `git add .`                    | Stage changes                      |
| `git commit -m "message"`      | Commit staged changes              |
| `git log`                      | View commit history                |
| `git pull`                     | Fetch and integrate remote changes |
| `git push`                     | Push local commits                 |
| `git branch`                   | List branches                      |
| `git checkout -b feature/test` | Create and switch to a branch      |

# **Part 10 – Self-assessment quiz**

**Day 6 quiz**

0/6 answered

**1. What is the main purpose of RTM?**

Track developer productivity

Map requirements to test cases

Measure application response time

**2. 80 test cases are executed out of 100. What is execution coverage?**

80%

20%

100%

**3. A developer fixes a coupon defect. What do you do first to verify the fix?**

Run all regression tests immediately

Retest the failed coupon scenario

Close the bug without testing

**4. What does severity measure?**

Urgency to fix

Impact of the defect

Number of test cases

**5. Can a low-severity defect have high priority?**

Yes

No

**6. A defect still exists after a developer marks it Fixed. What should QA do?**

Close it

Reopen it with evidence

Delete the defect

Check answers

## **Next lesson – Week 2 Day 7: Weekly Assessment**

We will bring together everything learned in Week 2:

1. Test Plan vs Test Strategy.
2. Test Scenarios vs Test Cases.
3. Equivalence Partitioning.
4. Boundary Value Analysis.
5. Decision Table Testing.
6. State Transition Testing.
7. RTM, test coverage, bug lifecycle, severity and priority.

**Practical assessment:** Test an ecommerce login and checkout feature from requirements to test design. We'll create scenarios, test cases, partitions, boundary values, a decision table, state transitions, RTM and a sample bug report—with worked answers and interview-style explanations.
