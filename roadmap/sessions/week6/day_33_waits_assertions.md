# **Week 6 Day 4 – Auto-Waiting, Actionability and Assertions**

**Today's topics:** Playwright auto-waiting, actionability checks and assertions\
**Practical:** Automate e-commerce form validation.

**Learning objective:** Understand how Playwright handles dynamic web pages, waits for elements to become ready and verifies application behavior reliably without unnecessary hardcoded waits.

## **1. Today's learning plan**

| Time        | Topic                              |
| ----------- | ---------------------------------- |
| 11:00–11:10 | Auto-waiting and actionability     |
| 11:10–11:25 | Practical: form validation         |
| 11:25–11:40 | Assertions and interview scenarios |
| 11:40–12:00 | Coding and revision                |

# **Part 1 – Auto-Waiting**

## **2. What is auto-waiting in Playwright?**

Modern web applications are dynamic.

For example, when a user clicks Login:

- The button might take time to become enabled.
- An API request might be running.
- A loading spinner might appear.
- The dashboard might load after receiving the response.

If automation tries to interact with an element before it is ready, the test may fail.

Playwright provides **auto-waiting** to handle many of these situations.

Before performing an action, Playwright automatically waits for the relevant actionability conditions to be satisfied.

### **Example without Playwright auto-waiting**

Imagine using a fixed delay:

```typescript
await page.waitForTimeout(5000);

await page.getByRole('button', {
  name: 'Login'
}).click();
```

Problems:

- If the button is ready in 1 second, we unnecessarily wait another 4 seconds.
- If the button takes 7 seconds, the test may still fail.
- The test becomes slower and less reliable.

### **Recommended approach**

```typescript
await page.getByRole('button', {
  name: 'Login'
}).click();
```

Playwright waits for the button's required actionability conditions before performing the click, subject to the configured timeout.



Best practice

&#x20;Prefer Playwright's built-in waiting over arbitrary `waitForTimeout()` calls.



## **3. What are actionability checks?**

Actionability checks are conditions Playwright verifies before performing an action on an element.

For example, before clicking a button, Playwright checks whether the button is ready to receive the click.

### **Important actionability checks**

| Check           | Meaning                                      | Example                      |
| --------------- | -------------------------------------------- | ---------------------------- |
| Visible         | Element is visible                           | Login button is displayed    |
| Stable          | Element is not changing its position or size | Animation has finished       |
| Receives Events | Element can receive pointer events           | No overlay blocks the button |
| Enabled         | Element is not disabled                      | Login button is enabled      |
| Editable        | Element can be edited                        | Email input accepts text     |

**Important:** Not every action uses every check. The checks depend on the action being performed.

### **3.1 Visible**

An element must be visible for actions such as clicking.

Example:

```typescript
await page.getByRole('button', {
  name: 'Login'
}).click();
```

If the button is hidden, Playwright waits for it to become visible until the action timeout expires.

### **3.2 Stable**

An element is stable when its bounding box remains unchanged for at least two consecutive animation frames.

Example:

Imagine a Login button moving because of a page animation.

Playwright waits until the button becomes stable before clicking.

### **3.3 Receives Events**

The element must be able to receive the intended pointer event.

Example:

Imagine a loading overlay covers the Login button.

Even if the button is visible, it cannot receive the click while the overlay blocks it.

Playwright waits for the overlay to stop blocking the button.

### **3.4 Enabled**

The element must be enabled for actions such as clicking.

Example HTML:

```html
<button disabled>
  Login
</button>
```

Playwright cannot normally click this disabled button.

```typescript
await page.getByRole('button', {
  name: 'Login'
}).click();
```

It waits until the button is enabled or the timeout is reached.

### **3.5 Editable**

An input must be editable before Playwright can fill it.

Example:

```typescript
await page.getByLabel('Email').fill('user@test.com');
```

If the field is disabled or read-only, Playwright cannot fill it normally.

## **4. Actionability checks by action**

This is important for interviews.

| Action         | Visible | Stable | Receives Events | Enabled | Editable |
| -------------- | ------- | ------ | --------------- | ------- | -------- |
| `click()`      | Yes     | Yes    | Yes             | Yes     | No       |
| `dblclick()`   | Yes     | Yes    | Yes             | Yes     | No       |
| `fill()`       | Yes     | No     | No              | Yes     | Yes      |
| `check()`      | Yes     | Yes    | Yes             | Yes     | No       |
| `hover()`      | Yes     | Yes    | Yes             | No      | No       |
| `screenshot()` | Yes     | Yes    | No              | No      | No       |

These are the standard checks for the listed actions. Other actions have their own requirements.

**Remember:**

- `click()` checks whether the element is ready to receive a click.
- `fill()` checks whether the element can be edited.
- `hover()` does not require the element to be enabled.
- `screenshot()` does not require the element to be enabled or receive pointer events.

# **Part 2 – Different types of waiting**

## **5. What are the different waiting mechanisms in Playwright?**

Playwright provides several ways to wait for elements and page conditions.

### **5.1 Auto-waiting**

This happens automatically during supported locator actions.

```typescript
await page.getByRole('button', {
  name: 'Submit'
}).click();
```

No additional wait is needed for the click's actionability conditions.

### **5.2 Assertion auto-retrying**

Playwright's web-first assertions automatically retry until the expected condition becomes true or the assertion timeout is reached.

```typescript
await expect(
  page.getByText('Order placed successfully')
).toBeVisible();
```

Suppose the confirmation message appears after an API response.

Playwright keeps checking its visibility rather than checking only once.

### **5.3 Explicit waiting for a locator**

You can explicitly wait for a particular state.

```typescript
await page.getByText('Order placed successfully')
  .waitFor({ state: 'visible' });
```

Supported states include:

| State      | Meaning                       |
| ---------- | ----------------------------- |
| `attached` | Element exists in DOM         |
| `detached` | Element is removed from DOM   |
| `visible`  | Element is visible            |
| `hidden`   | Element is hidden or detached |

Example:

```typescript
await page.locator('.loading-spinner')
  .waitFor({ state: 'hidden' });
```

Useful when you need to wait for a specific UI transition.

### **5.4 waitForLoadState()**

Waits for a page load state.

```typescript
await page.goto('https://example.com');

await page.waitForLoadState('domcontentloaded');
```

Common load states:

| State              | Meaning                                            |
| ------------------ | -------------------------------------------------- |
| `commit`           | Response received and document loading has started |
| `domcontentloaded` | Initial HTML parsed and DOMContentLoaded fired     |
| `load`             | Load event fired                                   |
| `networkidle`      | No network connections for at least 500 ms         |

**Important interview point:** `networkidle` is not generally recommended as a default readiness signal for modern applications. Applications with polling, analytics or persistent connections may never become network-idle. Prefer waiting for a meaningful UI element or application-specific condition.

### **5.5 waitForTimeout()**

```typescript
await page.waitForTimeout(3000);
```

This waits for exactly 3 seconds.

Why should we avoid it?

- Makes tests slower.
- Does not guarantee the application is ready.
- Can create flaky tests if the application takes longer.

Use it only when a fixed delay is genuinely required, such as a controlled debugging experiment—not as a general synchronization strategy.

# **Part 3 – Assertions in Playwright**

## **6. What is an assertion?**

An assertion verifies whether the actual application behavior matches the expected result.

Example:

Expected: After successful login, the user should see the dashboard.

```typescript
await expect(
  page.getByRole('heading', { name: 'Dashboard' })
).toBeVisible();
```

If the dashboard appears, the assertion passes.

If it does not appear within the assertion timeout, the test fails.

**Interview definition:**

An assertion is a verification mechanism used to compare the actual application behavior with the expected result.

## **7. Types of assertions in Playwright**

Playwright provides different assertion types.

### **7.1 Web-first assertions**

These are used to verify UI elements and automatically retry.

| Assertion           | Purpose                                     |
| ------------------- | ------------------------------------------- |
| `toBeVisible()`     | Element is visible                          |
| `toBeHidden()`      | Element is hidden                           |
| `toBeEnabled()`     | Element is enabled                          |
| `toBeDisabled()`    | Element is disabled                         |
| `toBeChecked()`     | Checkbox or radio is checked                |
| `toBeEditable()`    | Input is editable                           |
| `toHaveText()`      | Element has expected text                   |
| `toContainText()`   | Element contains expected text              |
| `toHaveValue()`     | Input has expected value                    |
| `toHaveAttribute()` | Element has expected attribute              |
| `toHaveCount()`     | Locator matches expected number of elements |
| `toHaveClass()`     | Element has expected class                  |

Examples:

```typescript
await expect(
  page.getByRole('button', { name: 'Login' })
).toBeVisible();

await expect(
  page.getByRole('button', { name: 'Login' })
).toBeEnabled();

await expect(
  page.getByLabel('Email')
).toHaveValue('user@test.com');

await expect(
  page.getByText('Login successful')
).toContainText('successful');
```

### **7.2 toHaveText() vs toContainText()**

Suppose the element contains:

```html
<p>Order placed successfully!</p>
```

Exact text verification:

```typescript
await expect(page.locator('p'))
  .toHaveText('Order placed successfully!');
```

Partial text verification:

```typescript
await expect(page.locator('p'))
  .toContainText('successfully');
```

Difference:

- `toHaveText()` verifies the expected text.
- `toContainText()` verifies that the element contains the expected text.

### **7.3 toHaveValue() vs toHaveText()**

For an input field:

```html
<input value="user@test.com">
```

Use:

```typescript
await expect(page.getByLabel('Email'))
  .toHaveValue('user@test.com');
```

For a paragraph:

```html
<p>Welcome back</p>
```

Use:

```typescript
await expect(page.locator('p'))
  .toHaveText('Welcome back');
```

Remember:

- `toHaveValue()` is for form control values.
- `toHaveText()` is for element text content.

### **7.4 Generic assertions**

These are useful for JavaScript values and calculations.

```typescript
import { test, expect } from '@playwright/test';

test('Verify cart total', async () => {

  const price = 1000;
  const quantity = 2;

  const total = price * quantity;

  expect(total).toBe(2000);

});
```

Other common assertions:

```typescript
expect(10).toBe(10);

expect('iPhone').toContain('Phone');

expect([1, 2, 3]).toHaveLength(3);

expect(true).toBeTruthy();

expect(false).toBeFalsy();
```

**Important distinction:**

| Assertion type      | Auto-retry? | Typical usage                         |
| ------------------- | ----------- | ------------------------------------- |
| Web-first assertion | Yes         | `await expect(locator).toBeVisible()` |
| Generic assertion   | No          | `expect(total).toBe(2000)`            |

# **Part 4 – Practical implementation**

## **8. Scenario: E-commerce registration form validation**

Imagine a registration form with:

- Full name
- Email
- Password
- Confirm password
- Terms and conditions checkbox
- Register button

Expected behavior:

1. Empty form should show validation errors.
2. Invalid email should show an error.
3. Password mismatch should show an error.
4. Register button should be disabled until mandatory fields are valid.
5. Valid registration should show a success message.

### **Sample HTML**

```html
<form>
  <label for="name">Full Name</label>
  <input id="name" type="text" />

  <label for="email">Email</label>
  <input id="email" type="email" />

  <label for="password">Password</label>
  <input id="password" type="password" />

  <label for="confirmPassword">Confirm Password</label>
  <input id="confirmPassword" type="password" />

  <label>
    <input type="checkbox" id="terms" />
    Accept Terms and Conditions
  </label>

  <button type="submit" disabled>
    Register
  </button>
</form>
```

## **9. Complete Playwright test**

Create:

`tests/registration.spec.ts`

```typescript
import { test, expect } from '@playwright/test';

test.describe('Registration form validation', () => {

  test.beforeEach(async ({ page }) => {
    await page.goto('https://example.com/register');
  });

  test('Verify registration form fields', async ({ page }) => {

    await expect(
      page.getByLabel('Full Name')
    ).toBeVisible();

    await expect(
      page.getByLabel('Email')
    ).toBeVisible();

    await expect(
      page.getByLabel('Password')
    ).toBeVisible();

    await expect(
      page.getByLabel('Confirm Password')
    ).toBeVisible();

    await expect(
      page.getByLabel('Accept Terms and Conditions')
    ).toBeVisible();

  });

  test('Verify register button is initially disabled', async ({ page }) => {

    await expect(
      page.getByRole('button', { name: 'Register' })
    ).toBeDisabled();

  });

  test('Verify invalid email validation', async ({ page }) => {

    await page.getByLabel('Full Name').fill('John');

    await page.getByLabel('Email').fill('invalid-email');

    await page.getByLabel('Password').fill('Password123');

    await page.getByLabel('Confirm Password').fill('Password123');

    await expect(
      page.getByText('Please enter a valid email')
    ).toBeVisible();

  });

  test('Verify password mismatch', async ({ page }) => {

    await page.getByLabel('Full Name').fill('John');

    await page.getByLabel('Email').fill('john@example.com');

    await page.getByLabel('Password').fill('Password123');

    await page.getByLabel('Confirm Password').fill('Different123');

    await expect(
      page.getByText('Passwords do not match')
    ).toBeVisible();

  });

  test('Verify successful registration', async ({ page }) => {

    await page.getByLabel('Full Name').fill('John');

    await page.getByLabel('Email').fill('john@example.com');

    await page.getByLabel('Password').fill('Password123');

    await page.getByLabel('Confirm Password').fill('Password123');

    await page.getByLabel('Accept Terms and Conditions').check();

    await expect(
      page.getByRole('button', { name: 'Register' })
    ).toBeEnabled();

    await page.getByRole('button', { name: 'Register' }).click();

    await expect(
      page.getByText('Registration successful')
    ).toBeVisible();

  });

});
```

The test assumes the application implements these validation messages and behavior. The example URL and messages are placeholders; adapt them to the actual application.

### **Understand the important concepts**

**1. beforeEach()**

```typescript
test.beforeEach(async ({ page }) => {
  await page.goto('https://example.com/register');
});
```

This runs before every test in the describe block.

**2. toBeDisabled()**

```typescript
await expect(
  page.getByRole('button', { name: 'Register' })
).toBeDisabled();
```

Checks that the Register button is disabled.

**3. toBeEnabled()**

```typescript
await expect(
  page.getByRole('button', { name: 'Register' })
).toBeEnabled();
```

Checks that the Register button is enabled.

**4. check()**

```typescript
await page.getByLabel('Accept Terms and Conditions').check();
```

Checks a checkbox if it is not already checked.

**5. toBeVisible()**

```typescript
await expect(
  page.getByText('Registration successful')
).toBeVisible();
```

Waits for the success message to become visible.

# **Part 5 – Handling dynamic UI behavior**

## **10. Scenario: Loading spinner**

Suppose clicking Place Order starts an API request and displays a spinner.

HTML:

```html
<button>Place Order</button>

<div class="loading-spinner">
  Processing...
</div>
```

After the request completes, the application hides the spinner and displays:

```html
<p>Order placed successfully</p>
```

Playwright test:

```typescript
import { test, expect } from '@playwright/test';

test('Verify order processing', async ({ page }) => {

  await page.goto('https://example.com/checkout');

  await page.getByRole('button', {
    name: 'Place Order'
  }).click();

  await page.locator('.loading-spinner')
    .waitFor({ state: 'hidden' });

  await expect(
    page.getByText('Order placed successfully')
  ).toBeVisible();

});
```

Why is this useful?

Because the test waits for a meaningful application state instead of sleeping for an arbitrary number of seconds.

## **11. Scenario: Wait for a button to become enabled**

Imagine the Place Order button becomes enabled after the payment details are validated.

```typescript
await page.getByLabel('Card number')
  .fill('4111111111111111');

await expect(
  page.getByRole('button', { name: 'Place Order' })
).toBeEnabled();

await page.getByRole('button', {
  name: 'Place Order'
}).click();
```

The assertion automatically retries until the button becomes enabled or the timeout expires.

# **Part 6 – Important interview concepts**

## **12. Auto-waiting vs explicit waiting vs hard wait**

| Feature         | Auto-waiting                                | Explicit waiting             | Hard wait           |
| --------------- | ------------------------------------------- | ---------------------------- | ------------------- |
| Meaning         | Happens automatically for supported actions | Wait for a defined condition | Wait fixed duration |
| Example         | `click()`                                   | `locator.waitFor()`          | `waitForTimeout()`  |
| Condition-based | Yes                                         | Yes                          | No                  |
| Recommended     | Yes                                         | When necessary               | Generally avoid     |

### **Interview answer**

Playwright has built-in auto-waiting that waits for actionability conditions before performing actions. It also provides explicit waits for specific conditions such as an element becoming visible or a loading spinner disappearing. I avoid fixed waits because they make tests slower and less reliable.

## **13. What is the difference between actionability and assertion?**

| Actionability                                    | Assertion                                     |
| ------------------------------------------------ | --------------------------------------------- |
| Checks whether an element is ready for an action | Verifies expected application behavior        |
| Happens before supported actions                 | Happens when we explicitly write an assertion |
| Example: button is enabled and receives events   | Example: success message is visible           |
| Helps make interactions reliable                 | Helps verify functionality                    |

Example:

```typescript
// Action: Playwright checks actionability before clicking.
await page.getByRole('button', { name: 'Login' }).click();

// Assertion: Verify the expected result.
await expect(
  page.getByRole('heading', { name: 'Dashboard' })
).toBeVisible();
```

## **14. Common SDET interview scenarios**

**Scenario 1: Your test fails because an element is not visible. What would you do?**

- Check whether the element is present in the DOM.
- Check whether it is hidden by application behavior.
- Check whether a loading process is still running.
- Wait for the meaningful expected UI state.
- Verify whether the locator identifies the correct element.

**Scenario 2: Your button is visible but the click fails. Why?**

Possible reasons:

- An overlay blocks the button.
- The button is disabled.
- An animation is moving the button.
- The element is not receiving pointer events.

I would inspect the Playwright error and correct the underlying issue rather than immediately using `force: true`.

**Scenario 3: Your application takes different amounts of time to respond. How do you handle it?**

I use auto-waiting and web-first assertions. For specific application states, I use condition-based explicit waits. I avoid fixed sleeps.

**Scenario 4: What happens if an assertion fails?**

The test fails, and Playwright reports the assertion error along with useful debugging information. Other tests can continue according to the configured test execution behavior.

**Scenario 5: How do you verify a dynamic success message?**

```typescript
await expect(
  page.getByText('Order placed successfully')
).toBeVisible();
```

This assertion retries until the message appears or times out.

# **Part 7 – Assignments with solutions**

## **Assignment 1: Verify login button state**

Requirement:

- Open login page.
- Verify Login button is visible.
- Verify Login button is enabled.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify login button', async ({ page }) => {

  await page.goto('https://example.com/login');

  const loginButton = page.getByRole('button', {
    name: 'Login'
  });

  await expect(loginButton).toBeVisible();

  await expect(loginButton).toBeEnabled();

});
```

## **Assignment 2: Verify checkbox behavior**

Requirement:

- Open checkout page.
- Check the Terms checkbox.
- Verify that it is checked.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify terms checkbox', async ({ page }) => {

  await page.goto('https://example.com/checkout');

  const terms = page.getByLabel('Accept Terms and Conditions');

  await terms.check();

  await expect(terms).toBeChecked();

});
```

## **Assignment 3: Verify loading spinner disappears**

Requirement:

- Click Place Order.
- Wait until the spinner disappears.
- Verify order confirmation.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify order confirmation', async ({ page }) => {

  await page.goto('https://example.com/checkout');

  await page.getByRole('button', {
    name: 'Place Order'
  }).click();

  await page.locator('.loading-spinner')
    .waitFor({ state: 'hidden' });

  await expect(
    page.getByText('Order placed successfully')
  ).toBeVisible();

});
```

## **Assignment 4: Verify input value**

Requirement:

- Enter an email address.
- Verify that the field contains the entered email.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify email value', async ({ page }) => {

  await page.goto('https://example.com/login');

  const email = page.getByLabel('Email');

  await email.fill('user@example.com');

  await expect(email).toHaveValue('user@example.com');

});
```

## **Assignment 5: Verify cart quantity**

Requirement:

- Open cart.
- Verify that quantity is 2.
- Verify that the total is ₹2000.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify cart quantity and total', async ({ page }) => {

  await page.goto('https://example.com/cart');

  await expect(
    page.getByLabel('Quantity')
  ).toHaveValue('2');

  await expect(
    page.getByTestId('cart-total')
  ).toHaveText('₹2000');

});
```

# **Part 8 – Quick revision notes**

## **15. Important Playwright methods**

| Method               | Purpose                       |
| -------------------- | ----------------------------- |
| `click()`            | Click element                 |
| `fill()`             | Enter text                    |
| `check()`            | Check checkbox                |
| `uncheck()`          | Uncheck checkbox              |
| `waitFor()`          | Wait for locator state        |
| `waitForLoadState()` | Wait for page load state      |
| `waitForTimeout()`   | Fixed duration wait           |
| `toBeVisible()`      | Verify visibility             |
| `toBeHidden()`       | Verify hidden state           |
| `toBeEnabled()`      | Verify enabled state          |
| `toBeDisabled()`     | Verify disabled state         |
| `toHaveText()`       | Verify text                   |
| `toHaveValue()`      | Verify input value            |
| `toBeChecked()`      | Verify checkbox state         |
| `toHaveCount()`      | Verify matching element count |

## **16. Five important points to remember**

1. Auto-waiting makes Playwright interactions more reliable.
2. Actionability checks happen before supported actions.
3. Different actions have different actionability requirements.
4. Web-first assertions automatically retry.
5. Avoid hardcoded waits when a condition-based wait is possible.

# **Part 9 – Knowledge assessment**

Try these questions to check your understanding.

**Week 6 Day 4 Quiz**

0/5 answered

**1. What does Playwright auto-waiting do?**

Always waits 5 seconds

Waits for relevant actionability conditions before supported actions

Disables all timeouts

**2. Which condition checks that an overlay is not blocking a click?**

Visible

Receives Events

Editable

**3. Which assertion automatically retries until the element becomes visible?**

expect(locator).toBeVisible()

expect(true).toBeTruthy()

expect(10).toBe(10)

**4. Which method waits until a spinner is hidden?**

locator.waitFor({ state: 'hidden' })

page.waitForTimeout(5000)

locator.click()

**5. Why should hard waits generally be avoided?**

They are always incorrect

They wait for a fixed duration regardless of readiness

They disable assertions

Submit answers

## **Day 4 completion checklist**

- Understand auto-waiting.
- Understand actionability checks.
- Know the difference between visible, stable, enabled and receives events.
- Understand explicit waits.
- Understand why hard waits should be avoided.
- Know web-first assertions.
- Understand `toHaveText()` vs `toContainText()`.
- Understand `toHaveValue()` vs `toHaveText()`.
- Automate registration form validation.
- Explain auto-waiting in an SDET interview.

**Next lesson – Week 6 Day 5: Hooks, test.describe, test.step and Test Annotations**

We'll learn how to structure Playwright test suites, reuse setup and teardown logic, organize test steps, and use annotations such as skip, only, fixme and slow.
