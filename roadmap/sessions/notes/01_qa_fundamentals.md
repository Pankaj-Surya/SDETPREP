# **QA Fundamentals – Interview Revision Notes (Week 1 & Week 2)**

These notes cover the important QA fundamentals in simple language, with practical ecommerce and banking examples. The goal is to help you **understand a concept and explain it confidently in an interview**, rather than memorize textbook definitions.

# **Week 1 – Software Testing Fundamentals**

## **1. Software Testing**

**Definition:** Software testing is the process of checking whether an application works as expected and identifying defects.

**Example:**

- In an ecommerce application, verify that a user can log in, add products to the cart, make payment and receive order confirmation.
- If payment succeeds but the order is not created, testing helps identify this defect.

**Interview answer:** Software testing helps ensure that an application meets business requirements, works correctly and provides a good user experience.

## **2. QA vs QC**

| QA – Quality Assurance              | QC – Quality Control            |
| ----------------------------------- | ------------------------------- |
| Focuses on improving processes      | Focuses on checking the product |
| Prevents defects                    | Identifies defects              |
| Process-oriented                    | Product-oriented                |
| Example: Defining a testing process | Example: Executing test cases   |

**Example:**

- QA: Define coding standards, review processes and testing practices to prevent defects.
- QC: Test the checkout page and identify incorrect price calculations.

**Interview answer:** QA focuses on preventing defects by improving processes, whereas QC focuses on identifying defects in the actual product.

## **3. Verification vs Validation**

- **Verification:** Are we building the product correctly?
  - Checks requirements, design documents and other work products.
  - Example: Reviewing the checkout requirement to confirm that tax calculation rules are clearly defined.
- **Validation:** Are we building the correct product?
  - Checks the actual application against user expectations.
  - Example: Testing whether the checkout page calculates the correct final amount.

**Interview answer:** Verification checks whether we are following the correct process and specifications, while validation checks whether the actual application meets user expectations.

## **4. Error, Defect and Failure**

- **Error:** A human mistake.
- **Defect/Bug:** A problem in the application caused by an error.
- **Failure:** When the application behaves incorrectly during execution.

**Example:**

- Developer writes an incorrect discount formula → Error.
- Incorrect formula exists in the application → Defect.
- Customer receives a 20% discount instead of 10% → Failure.

**Interview answer:** An error is a human mistake, a defect is a flaw in the software, and a failure occurs when that defect causes incorrect behaviour during execution.

## **5. Seven Principles of Software Testing**

| Principle                         | Simple definition                                        | Example                                                 |
| --------------------------------- | -------------------------------------------------------- | ------------------------------------------------------- |
| Testing shows presence of defects | Testing can find defects but cannot prove there are none | Passing all tests doesn't mean checkout is bug-free     |
| Exhaustive testing is impossible  | Testing every combination is not practical               | Cannot test every possible password                     |
| Early testing                     | Start testing as early as possible                       | Review requirements before development                  |
| Defect clustering                 | Most defects are often found in a few modules            | Payment module has many defects                         |
| Pesticide paradox                 | Repeating the same tests may stop finding new bugs       | Add new edge cases to regression tests                  |
| Context-dependent testing         | Testing approach depends on the application              | Banking needs strong transaction testing                |
| Absence-of-errors fallacy         | Bug-free software can still fail user needs              | App works but doesn't support a required payment method |

**Interview answer:** These principles help us test early, focus on risk, improve test cases and understand that testing cannot guarantee a completely defect-free application.

## **6. SDLC – Software Development Life Cycle**

**Definition:** SDLC is the complete process of developing and maintaining software.

**Main phases:**

1. Requirement gathering – Understand what the customer needs.
2. Planning – Estimate time, cost and resources.
3. Design – Prepare architecture and application design.
4. Development – Write application code.
5. Testing – Verify the application.
6. Deployment – Release the application.
7. Maintenance – Fix issues and improve the application.

**Example:** For an ecommerce application, SDLC starts with understanding shopping requirements and ends with releasing and maintaining the shopping platform.

**Interview answer:** SDLC defines the complete process of building software, from requirement gathering to deployment and maintenance.

## **7. Waterfall vs Agile**

| Waterfall                                  | Agile                        |
| ------------------------------------------ | ---------------------------- |
| Sequential development                     | Iterative development        |
| Requirements are generally defined upfront | Requirements can evolve      |
| Testing usually follows development        | Testing happens continuously |
| Changes can be costly                      | Supports frequent changes    |

**Example:**

- Waterfall: Complete the entire shopping application development before moving to the testing phase.
- Agile: Build login first, then cart, then checkout, testing each feature in iterations.

**Interview answer:** Waterfall follows a sequential approach, whereas Agile delivers software in small iterations with continuous feedback and testing.

## **8. Scrum**

**Definition:** Scrum is an Agile framework in which teams work in short development cycles called sprints.

**Roles:**

- Product Owner – Manages and prioritizes requirements.
- Scrum Master – Helps the team follow Scrum and removes impediments.
- Developers – Build and deliver the product increment.

**Events:**

- Sprint Planning – Decide what to deliver in the sprint.
- Daily Scrum – Discuss progress and blockers.
- Sprint Review – Demonstrate completed work.
- Sprint Retrospective – Discuss improvements for the next sprint.

**Artifacts:**

- Product Backlog
- Sprint Backlog
- Increment

**Example:** In a two-week sprint, a team develops and tests the login and registration features.

**Interview answer:** Scrum organizes Agile development into sprints, with defined roles, events and artifacts to help teams deliver working software incrementally.

## **9. V-Model**

**Definition:** V-Model is a software development model where every development phase has a corresponding testing phase.

| Development phase    | Corresponding testing |
| -------------------- | --------------------- |
| Requirement Analysis | Acceptance Testing    |
| System Design        | System Testing        |
| Architecture Design  | Integration Testing   |
| Module Design        | Unit Testing          |
| Coding               | Implementation point  |

**Example:** While requirements are being defined for a banking application, acceptance test planning can also begin.

**Interview answer:** The V-Model connects development and testing activities. It encourages early test planning and makes testing activities easier to trace to requirements.

## **10. STLC – Software Testing Life Cycle**

**Definition:** STLC is a step-by-step process followed by the testing team to perform testing systematically.

**Six phases:**

1. Requirement Analysis – Understand what needs to be tested.
2. Test Planning – Decide scope, resources, tools and timelines.
3. Test Case Development – Prepare test scenarios, test cases and test data.
4. Test Environment Setup – Prepare the application, browsers, servers and configurations.
5. Test Execution – Execute test cases and report defects.
6. Test Cycle Closure – Prepare test summary and identify improvements.

**Example:** For checkout testing:

- Understand checkout requirements.
- Plan testing activities.
- Write checkout test cases.
- Set up the test environment.
- Execute test cases.
- Prepare the test summary.

**Interview answer:** STLC defines the complete testing process, from understanding requirements to test closure.

## **11. Levels of Testing**

**Definition:** Testing levels define at which stage or scope the application is tested.

| Level               | Simple definition                                  | Example                                         |
| ------------------- | -------------------------------------------------- | ----------------------------------------------- |
| Unit Testing        | Tests individual functions or components           | Test discount calculation function              |
| Integration Testing | Tests communication between components             | Order service communicates with payment service |
| System Testing      | Tests the complete application                     | Login → Cart → Checkout → Payment               |
| Acceptance Testing  | Checks whether business requirements are satisfied | Business team validates the complete order flow |

**Interview answer:** The four common testing levels are unit, integration, system and acceptance testing. Each level validates the application at a different scope.

## **12. Types of Testing**

**Definition:** Testing types define what aspect of the application we want to verify.

| Testing type  | Simple definition                                         | Example                                                       |
| ------------- | --------------------------------------------------------- | ------------------------------------------------------------- |
| Functional    | Checks application functionality                          | Verify login                                                  |
| Regression    | Checks existing features after changes                    | Verify cart after checkout code change                        |
| Retesting     | Checks whether a reported defect is fixed                 | Verify corrected discount calculation                         |
| Smoke         | Basic checks to confirm build stability                   | Verify login and checkout pages load                          |
| Sanity        | Focused testing of a specific change                      | Verify updated coupon functionality                           |
| Exploratory   | Explore and test without relying only on predefined cases | Try unusual checkout combinations                             |
| Performance   | Checks speed and responsiveness                           | Measure checkout response time                                |
| Load          | Checks behaviour under expected user load                 | 1,000 concurrent users                                        |
| Stress        | Checks behaviour beyond normal capacity                   | Increase traffic beyond expected load                         |
| Security      | Checks vulnerabilities                                    | Verify unauthorized users cannot access another user's orders |
| Usability     | Checks ease of use                                        | Verify checkout is easy to understand                         |
| Compatibility | Checks across browsers and devices                        | Chrome, Firefox and mobile                                    |
| Reliability   | Checks consistent operation over time                     | Verify repeated transactions work correctly                   |
| Scalability   | Checks ability to handle growing workloads                | Increase users and transaction volume                         |

**Interview answer:** Testing types help validate different aspects of an application, including functionality, performance, security, usability and compatibility.

# **Week 2 – Test Design Techniques and Documentation**

## **13. Test Scenario vs Test Case**

- **Test Scenario:** A high-level condition describing what needs to be tested.
- **Test Case:** Detailed steps, test data and expected results used to verify a scenario.

**Example:**

Scenario: Verify login functionality.

Test cases:

- Login using valid credentials.
- Login using invalid password.
- Login with empty email.
- Login with empty password.
- Verify account behaviour after multiple failed attempts, if that rule exists.

**Important test case fields:**

- Test Case ID
- Test Scenario/Title
- Preconditions
- Test Data
- Steps
- Expected Result
- Actual Result
- Status

**Positive testing:** Verify application behaviour with valid inputs.

**Negative testing:** Verify application behaviour with invalid or unexpected inputs.

**Interview answer:** A test scenario describes what to test, whereas a test case explains how to test it with detailed steps and expected results.

## **14. Test Plan vs Test Strategy**

- **Test Strategy:** Defines the overall approach to testing.
  - What testing types will be performed?
  - Which tools will be used?
  - What is the overall testing approach?
- **Test Plan:** Defines how testing will be executed for a particular project or feature.
  - What will be tested?
  - Who will test?
  - When will testing happen?
  - What resources are needed?

**Example:**

- Strategy: Use functional, regression, API and performance testing.
- Plan: Execute checkout test cases using Playwright during the current release.

**Interview answer:** Test strategy defines the overall testing approach, while test plan explains the execution details for a particular project or release.

## **15. Equivalence Partitioning (EP)**

**Definition:** Equivalence Partitioning divides input data into groups where values are expected to behave similarly. We select representative values from each group.

**Example:** Suppose an application accepts age from 18 to 60.

| Partition | Input | Expected result |
| --------- | ----- | --------------- |
| Below 18  | 17    | Invalid         |
| 18 to 60  | 30    | Valid           |
| Above 60  | 61    | Invalid         |

**Why do we use it?**

- Reduces unnecessary test cases.
- Covers valid and invalid input groups.
- Helps identify missing validation rules.

**Interview answer:** Equivalence Partitioning divides input data into valid and invalid groups and tests representative values from each group instead of testing every possible value.

## **16. Boundary Value Analysis (BVA)**

**Definition:** Boundary Value Analysis tests values at the minimum and maximum limits and their immediate neighbours.

**Example:** Suppose the allowed transaction amount is ₹1 to ₹10,000.

| Input   | Expected result |
| ------- | --------------- |
| ₹0      | Invalid         |
| ₹1      | Valid           |
| ₹2      | Valid           |
| ₹9,999  | Valid           |
| ₹10,000 | Valid           |
| ₹10,001 | Invalid         |

**Why do we use it?**

- Many defects occur at minimum and maximum limits.
- Helps identify incorrect comparison operators and off-by-one errors.
- Useful for amounts, age, quantity and password length.

**EP vs BVA:**

- EP selects representative values from input groups.
- BVA tests values around boundaries.

**Interview answer:** BVA focuses on testing the minimum and maximum values and their immediate neighbours because boundary-related defects are common.

## **17. Decision Table Testing**

**Definition:** Decision Table Testing verifies application behaviour when multiple conditions determine an outcome.

**Example:** An ecommerce coupon can be applied only when:

- User is logged in.
- Cart amount is at least ₹1,000.

| Logged in? | Cart ≥ ₹1,000? | Expected result |
| ---------- | -------------- | --------------- |
| Yes        | Yes            | Apply coupon    |
| Yes        | No             | Reject coupon   |
| No         | Yes            | Reject coupon   |
| No         | No             | Reject coupon   |

**Why do we use it?**

- Covers combinations of business conditions.
- Helps identify missing rules.
- Useful for discounts, payment eligibility and banking transactions.

**Interview answer:** Decision Table Testing helps validate combinations of conditions and their expected actions. It is especially useful when business rules depend on multiple inputs.

## **18. State Transition Testing**

**Definition:** State Transition Testing verifies how an application moves from one state to another when an event occurs.

- **State:** Current condition of an application or object.
- **Event:** Action that triggers a change.
- **Transition:** Movement from one state to another.

**Example: Payment lifecycle**

```
       Payment Initiated
               |
               v
            Pending
           /       \
          v         v
       Success     Failed
                     |
                     v
                  Retry
                     |
                     v
                  Pending
```

Important scenarios:

- Pending → Success.
- Pending → Failed.
- Failed → Pending after retry.
- Duplicate payment notifications should not create duplicate orders.
- A successful payment should not be downgraded by a late failure notification.

**State Coverage:** Verifies all relevant states.

**Transition Coverage:** Verifies all relevant transitions between states.

**Interview answer:** State Transition Testing verifies whether the application moves correctly between different states based on user actions or system events.

## **19. Requirement Traceability Matrix (RTM)**

**Definition:** RTM is a document that maps requirements to their corresponding test cases.

**Example:**

| Requirement ID | Requirement         | Test Case IDs  |
| -------------- | ------------------- | -------------- |
| REQ_001        | User login          | TC_001, TC_002 |
| REQ_002        | Add product to cart | TC_003, TC_004 |
| REQ_003        | Apply coupon        | TC_005, TC_006 |
| REQ_004        | Complete payment    | TC_007, TC_008 |

**Types of traceability:**

- Forward: Requirement → Test Case.
- Backward: Test Case → Requirement.
- Bidirectional: Both directions.

**Why do we use RTM?**

- Ensures requirements are covered.
- Identifies missing test cases.
- Helps track requirement changes.
- Supports impact analysis.

**Interview answer:** RTM helps maintain traceability between requirements and test cases, ensuring that all requirements are covered by testing.

## **20. Test Coverage**

**Definition:** Test coverage measures how much of the planned testing scope has been tested.

**Important metrics:**

\- **Requirement Coverage:** Percentage of requirements covered by test cases.

\\[ \frac{Covered\ Requirements}{Total\ Requirements}\times100 \\]

\- **Execution Coverage:** Percentage of planned test cases executed.

\\[ \frac{Executed\ Test\ Cases}{Total\ Test\ Cases}\times100 \\]

\- **Pass Rate:** Percentage of executed test cases that passed.

\\[ \frac{Passed\ Test\ Cases}{Executed\ Test\ Cases}\times100 \\]

**Example:**

- Total requirements = 20.
- Covered requirements = 18.
- Requirement coverage = 90%.
- Total test cases = 100.
- Executed = 80.
- Passed = 72.
- Execution coverage = 80%.
- Pass rate = 90%.

**Important:** 100% test coverage does not mean the application is defect-free.

**Interview answer:** Test coverage helps measure how much of the application or requirements have been tested. It helps identify gaps, but high coverage alone does not guarantee quality.

## **21. Bug/Defect Lifecycle**

**Definition:** Bug lifecycle describes the different stages a defect goes through from reporting to closure.

**Typical flow:**

```
New
 |
 v
Assigned
 |
 v
In Progress
 |
 v
Fixed
 |
 v
Ready for Retest
 |
 v
Retest
 |         \
 v          v
Closed    Reopened
```

Other possible statuses:

- Rejected – Reported issue is not accepted as a valid defect.
- Duplicate – Same issue has already been reported.
- Deferred – Fix is postponed.
- Not a Bug – Behaviour is as designed.

**Example:**

- Tester finds incorrect discount calculation.
- Reports a bug.
- Developer fixes the calculation.
- Tester retests the fix.
- If correct, close the bug.
- If the issue still exists, reopen it.

**Interview answer:** The defect lifecycle tracks a bug from identification and assignment through fixing, retesting and closure. If the issue still exists, it is reopened.

## **22. Severity vs Priority**

**Severity:** Defines how much impact a defect has on the application.

**Priority:** Defines how urgently a defect should be fixed.

| Example                                    | Severity | Priority |
| ------------------------------------------ | -------- | -------- |
| Payment not working                        | Critical | High     |
| Logo alignment issue before major campaign | Low      | High     |
| Typo on an internal report                 | Low      | Low      |
| Critical banking transaction failure       | High     | High     |

**Common severity levels:**

- Critical
- High
- Medium
- Low

**Common priority levels:**

- P0 – Urgent
- P1 – High
- P2 – Medium
- P3 – Low

*Exact classifications depend on the organization.*

**Interview answer:** Severity tells us the impact of a defect on the application, whereas priority tells us how urgently the defect needs to be fixed.

# **Most Important Interview Differences**

| Comparison                            | Remember this                                    |
| ------------------------------------- | ------------------------------------------------ |
| QA vs QC                              | Prevent defects vs identify defects              |
| Verification vs Validation            | Check specifications vs check actual application |
| SDLC vs STLC                          | Software development process vs testing process  |
| Waterfall vs Agile                    | Sequential vs iterative                          |
| Smoke vs Sanity                       | Basic build check vs focused change check        |
| Retesting vs Regression               | Verify a fix vs verify existing features         |
| Test Scenario vs Test Case            | What to test vs how to test                      |
| Test Strategy vs Test Plan            | Overall approach vs execution details            |
| EP vs BVA                             | Input groups vs boundary values                  |
| Decision Table vs State Transition    | Condition combinations vs state changes          |
| State Coverage vs Transition Coverage | States vs movement between states                |
| Severity vs Priority                  | Impact vs urgency                                |

# **How to Answer QA Questions in an Interview**

Use this simple structure whenever an interviewer asks about a testing concept:

1. **Definition:** Explain the concept in one or two sentences.
2. **Purpose:** Explain why we use it.
3. **Example:** Give an ecommerce or banking example.
4. **Practical application:** Explain how you would apply it in testing.

**Example – Interviewer asks: What is Boundary Value Analysis?**

You can answer:

"Boundary Value Analysis is a test design technique where we test values around the minimum and maximum limits of an input field. We use it because defects commonly occur at boundaries. For example, if an application accepts transaction amounts between ₹1 and ₹10,000, I would test ₹0, ₹1, ₹2, ₹9,999, ₹10,000 and ₹10,001. This helps identify boundary-related validation defects."

## **Final revision priority**



Must know

&#x20;Be confident explaining these first:



1. QA vs QC and Verification vs Validation.
2. SDLC and STLC.
3. Testing levels and types.
4. Smoke vs Sanity vs Regression vs Retesting.
5. Test Scenario vs Test Case.
6. EP and BVA.
7. Decision Table and State Transition.
8. RTM and Test Coverage.
9. Bug Lifecycle.
10. Severity vs Priority.

**Interview tip:** Try to explain every topic in 30–60 seconds without reading the notes. The examples are more important than memorizing the exact definitions.
