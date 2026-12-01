# **Week 2 – Day 2: Test Scenarios vs Test Cases**



Week 2 · Day 2

Test Design & Documentation



**Today's goal:** Understand how to derive test scenarios from requirements, convert scenarios into detailed test cases, and identify positive and negative test conditions.

Today's roadmap task is to understand test scenarios vs test cases, positive and negative scenarios, and write 10 login scenarios. I'll solve the assignment with examples and answers.

## **1. What is a Test Scenario?**

A **Test Scenario** is a high-level condition or functionality that needs to be tested.

It answers:

> What should I test?

Example: Consider an e-commerce login page.

Possible test scenarios:

1. Verify login with valid credentials.
2. Verify login with invalid credentials.
3. Verify login with an empty username.
4. Verify login with an empty password.
5. Verify account behavior after multiple failed login attempts.

These describe what needs testing, but they do not yet explain the exact steps.

## **2. What is a Test Case?**

A **Test Case** is a detailed set of steps, test data, preconditions and expected results used to verify a particular behavior.

It answers:

> How will I test it?

### **Example: Convert one scenario into a test case**

**Test Scenario:** Verify login with valid credentials.

**Test Case ID:** LOGIN_TC_001

**Precondition:** User is registered and active.

**Test Data:**

- Email: `testuser@example.com`
- Password: `Test@123`

**Steps:**

1. Open the application.
2. Navigate to the Login page.
3. Enter valid email.
4. Enter valid password.
5. Click Login.

**Expected Result:** User should successfully log in and be redirected to the home page or intended landing page.

Notice the difference:

- Scenario: Verify login with valid credentials.
- Test case: Exact steps, data, preconditions and expected result.

## **3. Test Scenario vs Test Case**

| Comparison      | Test Scenario                | Test Case                            |
| --------------- | ---------------------------- | ------------------------------------ |
| Meaning         | High-level condition to test | Detailed instructions to test        |
| Focus           | What to test                 | How to test                          |
| Detail          | Less detailed                | More detailed                        |
| Steps           | Usually not included         | Included                             |
| Test data       | Usually not specified        | Specified                            |
| Expected result | High-level                   | Specific and measurable              |
| Example         | Verify login functionality   | Login using valid email and password |

**Interview answer:**

A test scenario represents a high-level functionality or condition that needs to be tested, whereas a test case provides detailed steps, test data, preconditions and expected results to validate that scenario.

One scenario can have multiple test cases.

## **4. Positive Testing**

Positive testing verifies that the application works correctly when valid inputs and expected conditions are provided.

In simple language:

> Give valid input and check whether the system behaves as expected.

Examples:

- Login using valid email and password.
- Add an available product to cart.
- Apply a valid coupon.
- Complete payment using valid card details.
- Place an order with a valid delivery address.

**Example:**

```
Email: testuser@example.com
Password: Test@123

Expected:
Login successful
User redirected to home page
```

## **5. Negative Testing**

Negative testing verifies how the application behaves when invalid, unexpected or missing inputs are provided.

In simple language:

> Give invalid input and check whether the system handles it correctly.

Examples:

- Login with an incorrect password.
- Login with an unregistered email.
- Submit login with empty fields.
- Apply an expired coupon.
- Pay using an invalid card number.
- Submit checkout without a delivery address.

**Example:**

```
Email: testuser@example.com
Password: WrongPassword

Expected:
Login should fail
Appropriate error message should appear
User should not be authenticated
```

## **6. Positive vs Negative Testing**

| Positive testing         | Negative testing             |
| ------------------------ | ---------------------------- |
| Valid inputs             | Invalid or unexpected inputs |
| Expected user behavior   | Error and exception handling |
| Verifies successful flow | Verifies safe failure        |
| Valid payment            | Invalid or expired card      |
| Valid coupon             | Expired or invalid coupon    |

Both are important. A system should not only work correctly for valid inputs; it should also handle invalid inputs safely and clearly.

## **7. Assignment: Write 10 login test scenarios**

**Requirement:** An application provides a login page with:

- Email address
- Password
- Login button
- Forgot Password link

The user should be able to log in using valid credentials.

Here are 10 test scenarios with expected results.

Assignment solved

| #  | Test scenario                                             | Type     | Expected result                        |
| -- | --------------------------------------------------------- | -------- | -------------------------------------- |
| 1  | Login using valid email and password                      | Positive | User logs in successfully              |
| 2  | Login using an incorrect password                         | Negative | Login fails with an appropriate error  |
| 3  | Login using an unregistered email                         | Negative | Login fails with an appropriate error  |
| 4  | Submit login with empty email                             | Negative | Required email validation appears      |
| 5  | Submit login with empty password                          | Negative | Required password validation appears   |
| 6  | Submit login with both fields empty                       | Negative | Required field validations appear      |
| 7  | Enter an invalid email format                             | Negative | Email format validation appears        |
| 8  | Verify password is masked while typing                    | Positive | Password characters are hidden         |
| 9  | Click Forgot Password                                     | Positive | User is navigated to password recovery |
| 10 | Verify login using valid credentials after password reset | Positive | User can log in with the new password  |

**Important:** These expected results assume the application has the described behavior. In a real project, confirm validation messages, account lockout rules and password-reset behavior from the requirements.

## **8. Convert scenarios into detailed test cases**

Let's convert three scenarios into actual test cases.

### **Test Case 1: Login with valid credentials**

| Field           | Details                                                           |
| --------------- | ----------------------------------------------------------------- |
| Test Case ID    | LOGIN_TC_001                                                      |
| Scenario        | Valid login                                                       |
| Type            | Positive                                                          |
| Preconditions   | Registered and active user exists                                 |
| Test Data       | Valid email and password                                          |
| Steps           | Open Login → Enter email → Enter password → Click Login           |
| Expected Result | User is authenticated and redirected to the expected landing page |

### **Test Case 2: Login with incorrect password**

| Field           | Details                                                                   |
| --------------- | ------------------------------------------------------------------------- |
| Test Case ID    | LOGIN_TC_002                                                              |
| Scenario        | Invalid password                                                          |
| Type            | Negative                                                                  |
| Preconditions   | Registered and active user exists                                         |
| Test Data       | Valid email, incorrect password                                           |
| Steps           | Open Login → Enter valid email → Enter wrong password → Click Login       |
| Expected Result | Login fails, appropriate error is displayed, user remains unauthenticated |

### **Test Case 3: Submit login with empty email**

| Field           | Details                                                       |
| --------------- | ------------------------------------------------------------- |
| Test Case ID    | LOGIN_TC_003                                                  |
| Scenario        | Empty email                                                   |
| Type            | Negative                                                      |
| Preconditions   | Login page is accessible                                      |
| Test Data       | Email = empty, Password = valid                               |
| Steps           | Open Login → Leave email empty → Enter password → Click Login |
| Expected Result | Email validation appears and login is not successful          |

## **9. How does a QA engineer derive test scenarios from requirements?**

This is an important interview topic.

Let's take the requirement:

> A registered customer should be able to log in using a valid email and password.

Think step by step:

**Requirement**

Registered customer should log in using valid credentials.

**Identify conditions**

- Valid email
- Invalid email
- Valid password
- Invalid password
- Empty fields

  **Derive test scenarios**
- Valid login
- Invalid login
- Empty field validation
- Email format validation

  **Create detailed test cases**
- Preconditions
- Test data
- Steps
- Expected results

  **Execute and report**

  Pass / Fail / Blocked + defect reporting

A good QA engineer also thinks about:

- Boundary conditions.
- Security.
- Usability.
- Browser compatibility.
- Session handling.
- Error handling.

For example, repeated incorrect login attempts may require account lockout or rate limiting. These should be tested when defined by the requirements or security policy.

## **10. Playwright example: Automating a login test**

Now let's see how an SDET can automate a positive and negative login scenario.

Illustrative Playwright TypeScript example. Replace the URL and selectors with your application's actual values.

```
import { test, expect } from '@playwright/test';

test('login with valid credentials', async ({ page }) => {
  await page.goto('/login');

  await page.getByLabel('Email').fill('testuser@example.com');
  await page.getByLabel('Password').fill('Test@123');

  await page.getByRole('button', { name: 'Login' }).click();

  await expect(page).toHaveURL(/dashboard/);
});

test('login with invalid password', async ({ page }) => {
  await page.goto('/login');

  await page.getByLabel('Email').fill('testuser@example.com');
  await page.getByLabel('Password').fill('WrongPassword');

  await page.getByRole('button', { name: 'Login' }).click();

  await expect(page.getByText('Invalid credentials')).toBeVisible();
});
```

**Interview point:** We can create multiple test cases from one login scenario and automate them using data-driven testing when the steps are similar but test data differs.

## **11. Common interview questions and answers**

**Q1. What is a test scenario?**

A high-level condition or functionality that needs to be tested. It tells us what to test.

**Q2. What is a test case?**

A detailed set of preconditions, test data, steps and expected results used to validate a particular behavior.

**Q3. Can one test scenario have multiple test cases?**

Yes. For example, the login scenario can have test cases for valid credentials, invalid password, empty email and invalid email format.

**Q4. What is positive testing?**

Testing the application with valid inputs to verify that expected functionality works correctly.

**Q5. What is negative testing?**

Testing the application with invalid or unexpected inputs to verify that it handles errors correctly.

**Q6. How do you derive test cases from requirements?**

I understand the requirement, identify possible conditions, derive positive and negative scenarios, consider boundaries and edge cases, prepare test data, and document steps and expected results.

**Q7. What is the difference between a test scenario and a test condition?**

A test condition is an aspect or item that can be verified. A test scenario is a high-level situation or flow describing what needs to be tested. In practice, teams sometimes use these terms interchangeably, so follow the terminology used in the project.

**Q8. What makes a good test case?**

A good test case should be clear, independent where possible, repeatable, traceable to a requirement, and have specific expected results.

**Q9. Can we automate all test cases?**

No. Some tests, such as usability and exploratory testing, require human judgment. We should prioritize automation based on repeatability, business criticality, stability and return on investment.

**Q10. What would you do if a requirement is unclear?**

I would discuss it with the Product Owner or Business Analyst, clarify expected behavior, document the decision and then derive test scenarios.

## **12. Today's 60-minute study schedule**

| Duration  | Activity                                          |
| --------- | ------------------------------------------------- |
| 0–10 min  | Test scenario fundamentals                        |
| 10–20 min | Test case structure                               |
| 20–30 min | Positive vs negative testing                      |
| 30–40 min | Review 10 solved login scenarios                  |
| 40–50 min | DSA revision: array basics and frequency counting |
| 50–60 min | Revise interview questions and Playwright example |

## **13. Quick revision notes**

**Remember these six points**

- Test Scenario = What to test?
- Test Case = How to test?
- One scenario can have multiple test cases.
- Positive testing = Valid input.
- Negative testing = Invalid or unexpected input.
- A good test case includes preconditions, test data, steps and expected results.

**Interview-ready explanation**

"First, I understand the requirement and identify different test conditions. Then I derive high-level test scenarios covering positive and negative flows. After that, I convert each scenario into detailed test cases with preconditions, test data, execution steps and expected results."

**Next lesson – Week 2, Day 3:** Equivalence Partitioning. We'll learn how to divide input data into valid and invalid groups and reduce the number of test cases without losing meaningful coverage.
