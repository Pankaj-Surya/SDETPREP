# **Week 2 – Day 3: Equivalence Partitioning (EP)**

QA – 40 minutes

Playwright UI – 20 minutes

**Today's goal:** Learn how to divide input data into groups and select representative test values instead of testing every possible input.

By the end of this lesson, you should be able to:

- Explain Equivalence Partitioning in an interview.
- Identify valid and invalid equivalence classes.
- Select representative test data from each class.
- Apply EP to real-world application scenarios.
- Write a basic Playwright UI test using representative values.

## **1. What is Equivalence Partitioning?**

Imagine an ecommerce application asks a user to enter their age.

The requirement says:

> A user must be between 18 and 60 years old (both inclusive) to register.

Possible inputs include:

`10, 15, 17, 18, 20, 25, 40, 60, 61, 70, 100`

Testing every possible age is unnecessary.

Why? Because we expect the application to handle certain groups of inputs in the same way.

For example:

- All ages below 18 should be rejected.
- All ages from 18 to 60 should be accepted.
- All ages above 60 should be rejected.

This technique is called **Equivalence Partitioning**.

**Interview definition:**

Equivalence Partitioning is a black-box test design technique in which we divide input data into groups (equivalence classes) that are expected to behave in the same way. We select one representative value from each group to reduce the number of test cases while maintaining useful coverage.

## **2. Understand valid and invalid partitions**

Using the age requirement:

**Age requirement: 18–60 inclusive**

**Invalid partition 1**

Rejected

Age below 18

# **17**

Representative test value

**Valid partition**

Accepted

Age from 18 to 60

# **30**

Representative test value

**Invalid partition 2**

Rejected

Age above 60

# **61**

Representative test value

| Equivalence class | Input range | Test value | Expected result |
| ----------------- | ----------- | ---------- | --------------- |
| Invalid 1         | Below 18    | 17         | Reject          |
| Valid             | 18–60       | 30         | Accept          |
| Invalid 2         | Above 60    | 61         | Reject          |

**Key point:** We test one representative from each partition because the inputs in that partition are expected to behave similarly.

This reduces the number of test cases significantly.

## **3. How to identify equivalence partitions**

Follow this simple process:

**Step 1: Understand the requirement**

Age must be between 18 and 60

**Step 2: Identify valid input range**

18–60

**Step 3: Identify invalid input ranges**

Below 18 and above 60

**Step 4: Select representative values**

17, 30, 61

**Step 5: Execute and verify**

Check accepted and rejected inputs

## **4. Real-world example: Password validation**

Suppose an ecommerce application has this password requirement:

- Minimum length: 8 characters.
- Maximum length: 16 characters.
- Any character is allowed for this example.

We can divide password inputs into three partitions:

| Partition | Password length | Example                        | Expected |
| --------- | --------------- | ------------------------------ | -------- |
| Invalid 1 | Below 8         | `Test123` (7 chars)            | Reject   |
| Valid     | 8–16            | `Test1234` (8 chars)           | Accept   |
| Invalid 2 | Above 16        | `Test1234567890123` (17 chars) | Reject   |

Representative test cases:

| Test case | Input         | Expected result   |
| --------- | ------------- | ----------------- |
| TC01      | 7 characters  | Validation error  |
| TC02      | 12 characters | Password accepted |
| TC03      | 17 characters | Validation error  |

**Important:** Empty and null values may need separate test cases if the requirement treats them differently. Similarly, if the password must contain uppercase, lowercase, numbers, and special characters, those rules create additional partitions.

## **5. Equivalence Partitioning vs Boundary Value Analysis**

These two techniques are commonly used together.

| Equivalence Partitioning      | Boundary Value Analysis                          |
| ----------------------------- | ------------------------------------------------ |
| Divides inputs into groups    | Focuses on the edges of valid and invalid ranges |
| Selects representative values | Selects values at and around boundaries          |
| Reduces test cases            | Finds boundary-related defects                   |
| Example: age 30               | Example: age 17, 18, 19, 59, 60, 61              |

For age 18–60:

- EP representatives: `17, 30, 61`
- BVA values: `17, 18, 19, 59, 60, 61`

**Remember:** EP tells us which groups to test. BVA tells us which edge values to test. We will study BVA in detail on Day 4.

## **6. Practical assignment – Solved answers**

The roadmap asks us to create equivalence partitions for age and password. Let's solve both completely.

### **Assignment 1: Age validation**

**Requirement:** A user must be between 18 and 60 years old, inclusive.

**Step 1 – Identify partitions**

| Partition | Condition    | Valid/Invalid |
| --------- | ------------ | ------------- |
| EP1       | Age below 18 | Invalid       |
| EP2       | Age 18–60    | Valid         |
| EP3       | Age above 60 | Invalid       |

**Step 2 – Select representative values**

| Test case | Input | Expected result       |
| --------- | ----- | --------------------- |
| AGE_TC_01 | 17    | Registration rejected |
| AGE_TC_02 | 30    | Registration accepted |
| AGE_TC_03 | 61    | Registration rejected |

**Step 3 – Additional input checks**

If the requirement allows only whole-number ages, we should also consider:

| Input       | Expected result                          |
| ----------- | ---------------------------------------- |
| Empty value | Required field error                     |
| `abc`       | Invalid input error                      |
| `18.5`      | Reject if only whole numbers are allowed |
| `-5`        | Reject                                   |

These are additional input classes based on the assumed validation rules. Confirm the exact behavior with the requirement.

### **Assignment 2: Password validation**

**Requirement:**

- Minimum length: 8 characters.
- Maximum length: 16 characters.
- Any characters are allowed.

**Step 1 – Identify partitions**

| Partition | Condition       | Valid/Invalid |
| --------- | --------------- | ------------- |
| EP1       | Length below 8  | Invalid       |
| EP2       | Length 8–16     | Valid         |
| EP3       | Length above 16 | Invalid       |

**Step 2 – Select representative values**

| Test case | Password            | Length | Expected result |
| --------- | ------------------- | ------ | --------------- |
| PWD_TC_01 | `Test123`           | 7      | Reject          |
| PWD_TC_02 | `Test12345678`      | 12     | Accept          |
| PWD_TC_03 | `Test1234567890123` | 17     | Reject          |

**Step 3 – Additional input checks**

| Input                 | Expected result                                                |
| --------------------- | -------------------------------------------------------------- |
| Empty password        | Required field error                                           |
| `12345678`            | Accept under the stated rules                                  |
| `!!!!!!!!`            | Accept under the stated rules                                  |
| `        ` (8 spaces) | Accept under the stated rules, unless whitespace is prohibited |

The last three cases illustrate why we must not invent password rules. If the actual requirement includes complexity or whitespace restrictions, we need additional partitions.

## **7. Playwright UI coding – 20 minutes**

Let's automate the age equivalence partitions using Playwright and TypeScript.

**Example requirement:** Age must be between 18 and 60.

Assume the application has:

- Input field: `#age`
- Submit button: `#submit`
- Success message: `#success`
- Error message: `#error`

### **Test code**

```

import { test, expect } from '@playwright/test';

const ageTestCases = [
  {
    age: '17',
    expected: 'error'
  },
  {
    age: '30',
    expected: 'success'
  },
  {
    age: '61',
    expected: 'error'
  }
];

for (const testCase of ageTestCases) {
  test(`Age validation for ${testCase.age}`, async ({ page }) => {
    await page.goto('/register');

    await page.locator('#age').fill(testCase.age);
    await page.locator('#submit').click();

    if (testCase.expected === 'success') {
      await expect(page.locator('#success')).toBeVisible();
    } else {
      await expect(page.locator('#error')).toBeVisible();
    }
  });
}

```

**What is happening here?**

1. We identified three equivalence partitions.
2. We selected one representative value from each partition.
3. We stored the values in an array.
4. We reused one test structure for all three inputs.
5. We verified the expected result for each input.

This is called data-driven testing: the same test logic runs with different test data.

*Note:* The selectors and URL are illustrative. Replace them with the actual application's selectors and route.

### **Interview perspective: Why automate these tests?**

A good answer:

"I use equivalence partitioning to identify representative test data and avoid unnecessary duplicate test cases. I can then automate these representative scenarios using Playwright data-driven tests. This gives us reusable tests and helps validate important input conditions during regression execution."

## **8. Interview questions with answers**

**Q1. What is Equivalence Partitioning?**

It is a black-box testing technique where we divide input data into groups expected to behave similarly and select representative values from each group.

**Q2. Why do we use Equivalence Partitioning?**

To reduce the number of test cases while maintaining meaningful input coverage.

**Q3. What are valid and invalid equivalence classes?**

- Valid class: Inputs accepted by the application.
- Invalid class: Inputs rejected by the application.

**Q4. Can one requirement have multiple equivalence classes?**

Yes. For example, age 18–60 has three classes: below 18, 18–60, and above 60.

**Q5. How do you select test data using EP?**

I identify the valid and invalid input ranges, divide them into classes, and choose one representative value from each class.

**Q6. Is Equivalence Partitioning enough to test all input conditions?**

No. It reduces test cases but may miss defects around boundaries. We combine it with Boundary Value Analysis and other relevant techniques.

**Q7. What is the difference between EP and BVA?**

EP divides input data into groups. BVA focuses on values at and around the edges of those groups.

**Q8. Is EP applicable only to numeric fields?**

No. It can be applied to numeric values, text, dates, file types, dropdown values, and other input conditions.

**Q9. Can an invalid partition have multiple classes?**

Yes. For example, for an age requirement of 18–60, below 18 and above 60 are separate invalid classes because they represent different input ranges.

**Q10. How do you apply EP in real projects?**

I review the requirement, identify valid and invalid input classes, select representative test data, create test cases, and automate suitable scenarios.

## **9. Today's revision notes**

**Equivalence Partitioning – Quick Revision**

- EP is a black-box test design technique.
- Divide input data into equivalence classes.
- Classes are expected to behave similarly.
- Each class has representative test values.
- Classes can be valid or invalid.
- EP reduces the number of test cases.
- Combine EP with BVA for better coverage.

**Age example: 18–60**

| Class    | Representative |
| -------- | -------------- |
| Below 18 | 17             |
| 18–60    | 30             |
| Above 60 | 61             |

**Password example: 8–16 characters**

| Class    | Representative |
| -------- | -------------- |
| Below 8  | 7 characters   |
| 8–16     | 12 characters  |
| Above 16 | 17 characters  |

## **10. Today's 60-minute study schedule**

| Duration  | Activity                             |
| --------- | ------------------------------------ |
| 0–10 min  | Understand EP fundamentals           |
| 10–20 min | Age equivalence partitions           |
| 20–30 min | Password equivalence partitions      |
| 30–40 min | Interview questions and revision     |
| 40–50 min | Playwright UI data-driven test       |
| 50–60 min | Explain EP aloud and review examples |

## **11. Self-assessment**

Use these questions to check your understanding.

**Day 3 quiz**

0/4 answered

**1. A field accepts values from 100 to 500. How many basic equivalence partitions are there?**

2

3

4

**2. For a password length of 8–16, which is a valid representative value?**

6 characters

12 characters

18 characters

**3. What is the main purpose of EP?**

Test every possible input

Reduce test cases using representative values

Test only boundary values

**4. Which technique focuses on values around the edges of input ranges?**

Equivalence Partitioning

Boundary Value Analysis

Exploratory Testing

Check answers

**Next lesson – Week 2 Day 4: Boundary Value Analysis (BVA)**

We will learn how to identify boundary-related defects and solve the amount validation example from the roadmap: minimum amount ₹1 and maximum amount ₹10,000. We'll also write Playwright tests for those boundary values.
