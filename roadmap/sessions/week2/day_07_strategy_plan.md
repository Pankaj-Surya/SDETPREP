# **Week 2 – Day 1: Test Plan vs Test Strategy**



Week 2 started

Test Design & Documentation



**Today's goal:** Understand the difference between a Test Plan and a Test Strategy, learn their contents and ownership, and create a mini Test Strategy for an e-commerce checkout feature.

This follows your roadmap's Week 2, Day 1 topic and practical task: *Test Plan vs Test Strategy, contents and ownership; draft a mini test strategy.*&#x20;

Pasted text(1).txt



## **1. Why do we need a Test Plan and Test Strategy?**

Imagine your company is launching a new e-commerce checkout feature.

The business requirement is:

> Customers should be able to add products to the cart, enter delivery details, pay using a credit card, and receive an order confirmation.

Before testing begins, the QA team needs to answer two different sets of questions.

**Test Strategy – How will we approach testing?**

- What types of testing will we perform?
- Which areas need automation?
- What environments and tools will we use?
- What are the major risks?
- What is our overall approach to quality?

**Test Plan – How will we execute testing for this project?**

- What exactly is in scope?
- Who will test each feature?
- How much time is required?
- When will testing start and finish?
- What are the entry and exit criteria?
- What deliverables are expected?

The simplest way to remember:

- **Test Strategy = Overall testing approach.**
- **Test Plan = Specific testing execution plan.**

## **2. Test Strategy**

A Test Strategy is a high-level document that defines the overall approach the team will follow to achieve testing objectives.

It focuses on *how quality will be achieved*.

### **Example: E-commerce checkout Test Strategy**

Suppose we are testing the checkout functionality.

| Area                | Strategy / approach                                                        |
| ------------------- | -------------------------------------------------------------------------- |
| Functional testing  | Validate cart, address, checkout and payment                               |
| Integration testing | Validate communication between Cart, Order, Inventory and Payment services |
| Regression testing  | Verify existing purchase functionality after changes                       |
| Automation          | Automate critical UI and API flows using Playwright                        |
| API testing         | Validate checkout, payment and order APIs                                  |
| Performance testing | Check checkout response time under expected load                           |
| Security testing    | Verify users cannot access other customers' orders                         |
| Browsers            | Chrome, Firefox and Safari                                                 |
| Test data           | Use dedicated test accounts, products and payment data                     |
| Defect management   | Track defects with severity and priority                                   |

This document gives the team a common direction for testing.

### **Typical contents of a Test Strategy**

1. Testing objectives and scope at a high level.
2. Testing levels and types.
3. Test approach and techniques.
4. Automation strategy and tools.
5. Test environment approach.
6. Test data management approach.
7. Risk management.
8. Defect management approach.
9. Roles and responsibilities.
10. Quality metrics and reporting.

*Important:* There is no single mandatory format. Organizations may combine, rename or distribute these sections across different documents.

## **3. Test Plan**

A Test Plan is a project- or release-specific document that describes the testing activities, resources, schedule and execution details.

It focuses on *what will be tested, who will test it, and when*.

### **Example: Checkout Test Plan**

| Section          | Example                                                                        |
| ---------------- | ------------------------------------------------------------------------------ |
| Project          | E-commerce checkout                                                            |
| Objective        | Verify customers can complete purchases successfully                           |
| Scope            | Cart, address, checkout, payment, order confirmation                           |
| Out of scope     | Product recommendation engine                                                  |
| Test types       | Functional, integration, regression, smoke                                     |
| Test environment | QA environment                                                                 |
| Tools            | Playwright, Postman, Jira                                                      |
| Resources        | 2 QA engineers                                                                 |
| Schedule         | 5 working days                                                                 |
| Entry criteria   | Build deployed, requirements reviewed, test environment ready                  |
| Exit criteria    | Critical test cases passed, no open critical defects, agreed coverage achieved |
| Deliverables     | Test cases, execution report, defect report, test summary                      |

### **Typical contents of a Test Plan**

1. Test Plan ID and introduction.
2. Test objectives.
3. Scope – in scope and out of scope.
4. Test approach.
5. Testing types and levels.
6. Test environment and tools.
7. Test data requirements.
8. Roles and responsibilities.
9. Test schedule and estimates.
10. Entry and exit criteria.
11. Suspension and resumption criteria.
12. Risks and mitigation.
13. Deliverables.
14. Defect reporting process.

## **4. Test Plan vs Test Strategy – key differences**

| Comparison | Test Strategy                                | Test Plan                                              |
| ---------- | -------------------------------------------- | ------------------------------------------------------ |
| Meaning    | Overall testing approach                     | Detailed testing execution plan                        |
| Focus      | How we test                                  | What, who, when and where                              |
| Level      | Usually high-level                           | More detailed                                          |
| Scope      | May cover a product, program or organization | Usually a project, feature or release                  |
| Contents   | Approach, tools, techniques, risks           | Scope, resources, schedule, criteria                   |
| Changes    | Usually changes less frequently              | May change as project execution changes                |
| Ownership  | Often QA leadership / Test Manager           | Often Test Lead / Test Manager                         |
| Example    | Use Playwright for critical UI automation    | Two QA engineers execute checkout tests over five days |

**Important interview clarification:** Some organizations maintain a separate Test Strategy and Test Plan. Others include the strategy inside the Test Plan. Ownership also varies by organization and team structure.

## **5. Who prepares and approves these documents?**

**Test Strategy**

1. **Prepared by:** QA Manager, Test Manager or QA Architect.

   Defines the overall testing approach.
2. **Reviewed by:** Engineering Manager, Product Manager and relevant stakeholders.
3. **Approved by:** Relevant project or quality leadership, depending on company process.

**Test Plan**

1. **Prepared by:** QA Lead or Test Lead.

   Defines project-level execution details.
2. **Reviewed by:** QA engineers, developers and project stakeholders.
3. **Approved by:** Project Manager, QA Manager or designated stakeholders.

As an SDET, you may not own the complete documents, but you should contribute to test approach, automation coverage, environments, test data, risks and execution estimates.

## **6. Real-world scenario: checkout release**

Suppose the company plans to release checkout improvements next week.

The QA team first agrees on the strategy:

```
Checkout Test Strategy
       |
       +-- Functional testing
       +-- API and integration testing
       +-- UI automation using Playwright
       +-- Regression testing
       +-- Security and performance checks
       +-- Risk-based testing
```

Then the team creates a release-specific Test Plan:

```
Checkout Test Plan
       |
       +-- Scope: Cart to order confirmation
       +-- Environment: QA
       +-- Team: 2 QA engineers
       +-- Duration: 5 days
       +-- Test cases: 100
       +-- Entry / Exit criteria
       +-- Defect tracking and reporting
```

The strategy defines the direction; the plan turns that direction into executable work.

## **7. Practical assignment – Create a mini Test Strategy**

**Requirement**

An e-commerce application allows customers to:

1. Log in.
2. Search for products.
3. Add products to the cart.
4. Apply discount coupons.
5. Enter delivery details.
6. Pay using a credit card.
7. Receive order confirmation.

**Assignment:** Prepare a mini Test Strategy for this feature.

I have solved it below, including the reasoning behind the decisions.

### **Solution: E-commerce purchase workflow Test Strategy**

Solved assignment

**1. Testing objective**

Verify that customers can complete the purchase successfully and that product details, quantity, price, discount, payment and order information remain correct throughout the workflow.

**2. Scope**

In scope:

- Login and authentication.
- Product search and product details.
- Add to cart and quantity management.
- Coupon validation and discount calculation.
- Delivery address.
- Checkout and payment.
- Order creation and confirmation.

Out of scope:

- Product recommendation algorithms.
- Seller onboarding.
- Inventory management administration.

**3. Testing approach**

| Testing type  | What we will validate                                             |
| ------------- | ----------------------------------------------------------------- |
| Functional    | All purchase features work according to requirements              |
| Integration   | Cart, Inventory, Payment and Order services communicate correctly |
| Regression    | Existing purchase functionality remains unaffected by changes     |
| Smoke         | Critical pages and APIs work on a new build                       |
| Exploratory   | Unexpected user journeys and edge cases                           |
| Security      | Authentication, authorization and customer data protection        |
| Performance   | Checkout response time under expected load                        |
| Compatibility | Application works across supported browsers                       |

**4. Automation strategy**

- Use Playwright with TypeScript for UI automation.
- Use Playwright API testing for backend API validation.
- Automate critical purchase journeys.
- Automate regression scenarios.
- Keep reusable test methods and page objects.
- Execute automated tests in CI/CD pipelines.

Example critical automated flow:

```
Login
  |
Search Product
  |
Add to Cart
  |
Apply Coupon
  |
Verify Final Price
  |
Checkout
  |
Complete Payment
  |
Verify Order Confirmation
```

**5. Test environment**

- QA environment for functional and integration testing.
- Staging environment for pre-release validation.
- Supported browsers: Chrome, Firefox and Safari.
- Payment gateway sandbox for payment testing.

**6. Test data strategy**

Prepare:

- Valid and invalid customer accounts.
- Available and out-of-stock products.
- Valid and expired coupons.
- Valid and invalid payment test data.
- Different delivery addresses.

Use independent test data to avoid conflicts between parallel tests.

**7. Risk analysis**

| Risk                           | Mitigation                                        |
| ------------------------------ | ------------------------------------------------- |
| Payment gateway unavailable    | Use sandbox or controlled mocks where appropriate |
| Incorrect discount calculation | Validate boundary and calculation scenarios       |
| Duplicate payment              | Test repeated requests and idempotency            |
| Order created without payment  | Validate payment and order integration            |
| Shared test data conflicts     | Use unique test data per test                     |

**8. Defect management**

- Log defects in Jira.
- Include steps to reproduce, expected result, actual result, screenshots/logs and environment.
- Assign severity and priority.
- Retest fixes and execute relevant regression tests.

**9. Quality metrics**

Track:

- Test case execution percentage.
- Pass/fail/blocked percentage.
- Defect count by severity.
- Automation coverage.
- Defect leakage.
- Regression execution results.

**10. Completion criteria**

Testing can be recommended for completion when:

- All planned critical test cases have been executed.
- Critical purchase flows pass.
- No open critical defects remain, according to agreed release criteria.
- Known risks and outstanding defects are communicated.
- Test execution summary is shared.

*Note:* These are illustrative criteria. Actual release gates should be agreed with the project stakeholders.

## **8. Interview questions with expected answers**

**Q1. What is a Test Strategy?**

A Test Strategy is a high-level document that defines the overall testing approach, including testing types, tools, automation approach, environments and risk management.

**Q2. What is a Test Plan?**

A Test Plan is a detailed document describing testing scope, resources, schedule, responsibilities, environment, entry criteria, exit criteria and deliverables.

**Q3. What is the difference between Test Plan and Test Strategy?**

Test Strategy defines how testing will be approached, whereas Test Plan defines how testing activities will be executed for a particular project or release.

**Q4. Who prepares the Test Strategy?**

Usually a QA Manager, Test Manager or QA Architect, depending on the organization.

**Q5. Who prepares the Test Plan?**

Usually a QA Lead or Test Lead.

**Q6. Can a Test Plan exist without a separate Test Strategy document?**

Yes. Some organizations include the testing strategy within the Test Plan instead of maintaining separate documents.

**Q7. What are entry and exit criteria?**

- Entry criteria define the conditions that must be satisfied before testing starts.
- Exit criteria define the conditions that must be satisfied before testing is considered complete.

**Q8. What would you do if requirements changed during testing?**

I would analyze the impact, identify affected test scenarios and test cases, update the test documentation and RTM, review estimates and risks, and execute the required regression tests.

**Q9. What is risk-based testing?**

Risk-based testing prioritizes testing based on the likelihood and impact of failure. For example, payment and order creation deserve higher priority because failures can directly affect customers and revenue.

**Q10. As an SDET, how would you contribute to a Test Strategy?**

I would recommend automation candidates, define UI/API automation coverage, identify integration risks, suggest tools, plan CI execution and reporting, and help improve test reliability.

## **9. Today's 60-minute study schedule**

| Duration  | Activity                              |
| --------- | ------------------------------------- |
| 0–10 min  | Understand Test Strategy              |
| 10–20 min | Understand Test Plan                  |
| 20–30 min | Compare contents and ownership        |
| 30–40 min | Review the solved e-commerce strategy |
| 40–50 min | Coding/revision rotation              |
| 50–60 min | Revise interview questions            |

**20-minute coding/revision task:** Today's rotation includes JavaScript/TypeScript coding. Practise creating an object representing a test configuration:

```
const testConfig = {
  environment: "QA",
  browser: "Chrome",
  testTypes: [
    "functional",
    "integration",
    "regression"
  ],
  automationTool: "Playwright"
};

console.log(testConfig.environment);
console.log(testConfig.testTypes);
```

## **10. Quick revision notes**

**Remember these five points**

1. Test Strategy = Overall testing approach.
2. Test Plan = Detailed execution plan.
3. Strategy focuses on how we test.
4. Plan focuses on what, who, when and where.
5. SDET contributes to automation, tools, coverage, environments and risk analysis.

**Next lesson – Week 2, Day 2:** Test Scenarios vs Test Cases, Positive and Negative Scenarios. We will write 10 login scenarios and understand how to convert them into test cases.
