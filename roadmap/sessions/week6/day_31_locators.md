# **Week 6 Day 2 – Playwright Locators**

**Today's topics:** Role, Text, Label, Placeholder and Test ID\
**Practical:** Automate an e-commerce login page.

## **1. Today's learning plan**

| Time        | Topic                               |
| ----------- | ----------------------------------- |
| 11:00–11:10 | What are locators? Locator types    |
| 11:10–11:25 | Practical: automate login           |
| 11:25–11:40 | Interview perspective and scenarios |
| 11:40–12:00 | Coding assignments and revision     |

**Learning objective:** By the end of today, you should be able to identify web elements and interact with them using Playwright's recommended locator strategies.

## **Part 1 – Theory (10 minutes)**

### **2. What is a locator in Playwright?**

A locator is a way to identify an element on a web page so that Playwright can interact with it.

For example, consider an e-commerce login page:

**Welcome back!**

Login to your account

Email address

Enter your email

Password

Enter your password

**Login**

Forgot password?

Suppose you want to:

- Enter an email address.
- Enter a password.
- Click the Login button.
- Verify the success message.

Playwright needs to identify each element first. We use locators for this.

```typescript
await page.getByLabel('Email address').fill('user@example.com');

await page.getByLabel('Password').fill('Password123');

await page.getByRole('button', { name: 'Login' }).click();
```

**Interview definition:**

A locator is a mechanism in Playwright used to identify web elements and perform actions or assertions on them.

### **3. Five important locator strategies**

These are the five locator methods in today's lesson.

#### **3.1 getByRole()**

This identifies elements using their accessible role and accessible name.

Examples of roles:

| Element    | Accessible role |
| ---------- | --------------- |
| Button     | button          |
| Text input | textbox         |
| Checkbox   | checkbox        |
| Link       | link            |
| Heading    | heading         |
| Image      | img             |

Example:

```typescript
await page.getByRole('button', { name: 'Login' }).click();

await page.getByRole('link', { name: 'Forgot password?' }).click();

await page.getByRole('heading', { name: 'Welcome back!' }).isVisible();
```

**Why is it recommended?**

- It represents how users and assistive technologies understand the page.
- It makes tests readable.
- It encourages accessible application design.
- It is generally more resilient than selectors tied to implementation details.

Example:

```typescript
page.getByRole('button', { name: 'Login' });
```

This means: Find the button whose accessible name is Login.

#### **3.2 getByLabel()**

This identifies form elements using their associated label.

Example HTML:

```html
<label for="email">Email address</label>

<input id="email" type="email">
```

Playwright:

```typescript
await page.getByLabel('Email address').fill('user@example.com');
```

Why use it?

Because form fields should have meaningful labels, and this locator uses that relationship.

Common use cases:

- Login forms
- Registration forms
- Checkout forms
- Payment forms

#### **3.3 getByPlaceholder()**

This identifies input fields using their placeholder text.

Example HTML:

```html
<input
  type="email"
  placeholder="Enter your email"
/>
```

Playwright:

```typescript
await page.getByPlaceholder('Enter your email')
  .fill('user@example.com');
```

Use cases:

- Search boxes
- Email fields
- Password fields
- Product filters

**Important:** Placeholder text is not a replacement for an accessible label. Prefer `getByLabel()` when a proper label exists.

#### **3.4 getByText()**

This identifies elements based on their visible text.

Example HTML:

```html
<h1>Welcome back!</h1>

<p>Login to continue shopping</p>
```

Playwright:

```typescript
await expect(
  page.getByText('Welcome back!')
).toBeVisible();

await expect(
  page.getByText('Login to continue shopping')
).toBeVisible();
```

You can also use exact matching:

```typescript
page.getByText('Welcome back!', { exact: true });
```

Without `exact: true`, Playwright can match text containing the provided text.

Use cases:

- Success messages
- Error messages
- Product names
- Order confirmation messages

#### **3.5 getByTestId()**

This identifies an element using a test ID attribute.

Example HTML:

```html
<button data-testid="login-button">
  Login
</button>
```

Playwright:

```typescript
await page.getByTestId('login-button').click();
```

Why use it?

Sometimes an element does not have a stable accessible name or suitable visible text. A dedicated test ID provides a stable identifier.

Test IDs are especially useful for:

- Complex UI components
- Dynamic elements
- Elements without meaningful text
- Components where semantic locators are not practical

You can configure the test ID attribute in `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    testIdAttribute: 'data-testid',
  },
});
```

By default, Playwright uses `data-testid`.

## **Part 2 – Locator comparison**

| Locator              | Identifies element using | Example         |
| -------------------- | ------------------------ | --------------- |
| `getByRole()`        | Accessible role and name | Login button    |
| `getByLabel()`       | Associated label         | Email field     |
| `getByPlaceholder()` | Placeholder text         | Search input    |
| `getByText()`        | Visible text             | Success message |
| `getByTestId()`      | Test ID attribute        | Login button    |

### **Which locator should I use?**

My recommended priority:

1. `getByRole()` – for buttons, links, headings and other semantic elements.
2. `getByLabel()` – for form fields with associated labels.
3. `getByPlaceholder()` – when placeholder is the most useful identifier.
4. `getByText()` – for visible text and messages.
5. `getByTestId()` – when semantic locators are unsuitable and a stable test ID is available.

This is a guideline, not an absolute rule. Choose the locator that most accurately and reliably identifies the intended element.

## **Part 3 – Practical implementation (15 minutes)**

### **4. Understand the sample login page**

Imagine our e-commerce application has this HTML:

```html
<h1>Welcome back!</h1>

<form>
  <label for="email">Email address</label>
  <input
    id="email"
    type="email"
    placeholder="Enter your email"
  />

  <label for="password">Password</label>
  <input
    id="password"
    type="password"
    placeholder="Enter your password"
  />

  <button data-testid="login-button">
    Login
  </button>
</form>

<p>Login to continue shopping</p>
```

Let's automate this page.

### **5. Create your first login test**

Create a file:

`tests/login.spec.ts`

```typescript
import { test, expect } from '@playwright/test';

test('User should be able to login', async ({ page }) => {

  // Open login page
  await page.goto('https://example.com/login');

  // Verify page heading
  await expect(
    page.getByRole('heading', { name: 'Welcome back!' })
  ).toBeVisible();

  // Enter email
  await page.getByLabel('Email address')
    .fill('user@example.com');

  // Enter password
  await page.getByLabel('Password')
    .fill('Password123');

  // Click login
  await page.getByRole('button', { name: 'Login' }).click();

  // Verify login success message
  await expect(
    page.getByText('Login successful!', { exact: true })
  ).toBeVisible();

});
```



Example only

`https://example.com/login` is a placeholder. Replace it with the URL of your actual practice application. The success message must also match what that application displays.



### **6. Understand the code step by step**

| Code            | Purpose                               |
| --------------- | ------------------------------------- |
| `page.goto()`   | Opens the login page                  |
| `getByRole()`   | Finds elements using accessible roles |
| `getByLabel()`  | Finds form fields using labels        |
| `fill()`        | Enters text into an input             |
| `click()`       | Clicks an element                     |
| `getByText()`   | Finds text on the page                |
| `toBeVisible()` | Checks whether an element is visible  |

### **7. Automate invalid login**

A good SDET should not only test successful login but also negative scenarios.

```typescript
import { test, expect } from '@playwright/test';

test('Invalid login should show error message', async ({ page }) => {

  await page.goto('https://example.com/login');

  await page.getByLabel('Email address')
    .fill('wrong@example.com');

  await page.getByLabel('Password')
    .fill('WrongPassword123');

  await page.getByRole('button', { name: 'Login' }).click();

  await expect(
    page.getByText('Invalid email or password', { exact: true })
  ).toBeVisible();

});
```

This is an example of negative testing.

**Real-world e-commerce scenarios:**

- Valid email and valid password.
- Invalid email and valid password.
- Valid email and invalid password.
- Empty email and password.
- Invalid email format.
- Account locked after repeated failed login attempts.

## **Part 4 – Important locator concepts**

### **8. What happens when multiple elements match?**

Suppose a page has two Login buttons.

```html
<button>Login</button>
<button>Login</button>
```

This locator:

```typescript
page.getByRole('button', { name: 'Login' });
```

matches both buttons.

If you perform an action requiring a single target, Playwright normally throws a strictness error because it cannot determine which one you intended.

**Solution 1: Use a more specific locator**

```typescript
page.getByRole('button', {
  name: 'Login',
  exact: true
});
```

Note: `exact: true` helps with name matching, but does not distinguish two buttons with the same name.

**Solution 2: Use a meaningful container**

```typescript
const loginForm = page.locator('#login-form');

await loginForm.getByRole('button', {
  name: 'Login'
}).click();
```

**Solution 3: Use first() or nth() when the position is intentional**

```typescript
await page.getByRole('button', { name: 'Login' }).first().click();
```

Use positional selection only when the order is meaningful and stable. Prefer a unique, meaningful locator.

### **9. Locator vs ElementHandle**

This is a common interview question.

| Locator                                               | ElementHandle                                    |
| ----------------------------------------------------- | ------------------------------------------------ |
| Recommended approach                                  | Lower-level API                                  |
| Re-evaluates the element when needed                  | Represents a specific DOM element                |
| Supports auto-waiting and retrying actions/assertions | Does not provide the same locator retry behavior |
| Better for normal test automation                     | Useful for some lower-level DOM operations       |

Example:

```typescript
const loginButton = page.getByRole('button', {
  name: 'Login'
});

await loginButton.click();
```

Prefer Locators for normal Playwright test automation.

## **Part 5 – Interview perspective (15 minutes)**

### **10. Common interview questions**

**Q1. What is a locator in Playwright?**

A locator is used to identify elements on a web page and interact with them. Playwright provides methods like `getByRole`, `getByLabel`, `getByText`, `getByPlaceholder` and `getByTestId`.

**Q2. Which locator do you prefer in Playwright?**

I generally prefer `getByRole()` because it uses accessible roles and names. For form fields, I prefer `getByLabel()`. If semantic locators are not suitable, I use a stable test ID.

**Q3. What is the difference between getByText() and getByRole()?**

`getByText()` identifies an element using visible text, whereas `getByRole()` identifies an element using its accessible role and accessible name.

For example:

```typescript
page.getByText('Login');
```

```typescript
page.getByRole('button', { name: 'Login' });
```

The second specifically identifies a button.

**Q4. What is getByTestId()?**

It identifies an element using a dedicated test attribute, such as `data-testid`. It is useful when other semantic locators are not suitable.

**Q5. What happens if a locator matches multiple elements?**

Playwright uses strictness checks for actions that require a single element. If multiple elements match, it throws a strictness violation error. I would make the locator more specific rather than blindly selecting the first element.

**Q6. What is the difference between fill() and click()?**

- `fill()` enters text into an input field.
- `click()` performs a click action on an element.

**Q7. What is the difference between getByLabel() and getByPlaceholder()?**

`getByLabel()` identifies an input through its associated label, whereas `getByPlaceholder()` identifies it through placeholder text.

**Q8. Can we use CSS and XPath locators in Playwright?**

Yes. Playwright supports CSS and XPath selectors through `locator()`. However, I prefer user-facing semantic locators when possible because they are generally more maintainable.

## **Part 6 – Practical assignments with solutions**

### **Assignment 1: Search for a product**

Requirement:

- Open the e-commerce application.
- Find the search input using its placeholder.
- Search for Laptop.
- Click the Search button.

**Solution:**

```typescript
import { test } from '@playwright/test';

test('Search for laptop', async ({ page }) => {

  await page.goto('https://example.com');

  await page.getByPlaceholder('Search products')
    .fill('Laptop');

  await page.getByRole('button', { name: 'Search' })
    .click();

});
```

### **Assignment 2: Verify product availability**

Requirement:

- Search for iPhone.
- Verify that the product name is visible.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify product is displayed', async ({ page }) => {

  await page.goto('https://example.com');

  await page.getByPlaceholder('Search products')
    .fill('iPhone');

  await page.getByRole('button', { name: 'Search' })
    .click();

  await expect(
    page.getByText('iPhone', { exact: true })
  ).toBeVisible();

});
```

### **Assignment 3: Use Test ID**

Requirement:

- Locate the Add to Cart button using its test ID.
- Click it.
- Verify the cart confirmation message.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Add product to cart', async ({ page }) => {

  await page.goto('https://example.com/products/iphone');

  await page.getByTestId('add-to-cart').click();

  await expect(
    page.getByText('Added to cart')
  ).toBeVisible();

});
```

### **Assignment 4: Verify login form fields**

Requirement:

- Verify that Email and Password fields are visible.
- Verify that Login button is visible.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify login form elements', async ({ page }) => {

  await page.goto('https://example.com/login');

  await expect(
    page.getByLabel('Email address')
  ).toBeVisible();

  await expect(
    page.getByLabel('Password')
  ).toBeVisible();

  await expect(
    page.getByRole('button', { name: 'Login' })
  ).toBeVisible();

});
```

## **Part 7 – Quick revision notes**

### **Locator cheat sheet**

```typescript
// Role
page.getByRole('button', { name: 'Login' });

// Label
page.getByLabel('Email address');

// Placeholder
page.getByPlaceholder('Enter email');

// Text
page.getByText('Login successful');

// Exact text
page.getByText('Login successful', { exact: true });

// Test ID
page.getByTestId('login-button');

// Fill input
await page.getByLabel('Email address').fill('user@test.com');

// Click button
await page.getByRole('button', { name: 'Login' }).click();

// Verify visibility
await expect(page.getByText('Welcome')).toBeVisible();
```

### **What should you remember for interviews?**

1. Locators identify elements on a webpage.
2. Prefer semantic locators such as `getByRole()`.
3. Use `getByLabel()` for properly labelled form fields.
4. Use `getByPlaceholder()` for placeholder-based identification.
5. Use `getByText()` for visible text and messages.
6. Use `getByTestId()` when semantic locators are not suitable.
7. Multiple matching elements can cause strictness errors.
8. Prefer specific and stable locators over positional selectors.

## **Part 8 – Knowledge assessment**

Try these questions to check your understanding.

**Week 6 Day 2 Quiz**

0/5 answered

**1. Which locator is generally preferred for identifying a Login button?**

getByText()

getByRole()

getByPlaceholder()

**2. Which locator is best suited to a properly labelled Email input?**

getByLabel()

getByText()

getByTestId()

**3. Which locator identifies an element using data-testid?**

getByRole()

getByText()

getByTestId()

**4. What happens when a click locator matches two buttons?**

Playwright always clicks both

A strictness error is normally thrown

Playwright picks a random button

**5. Which method enters text into an input?**

click()

fill()

isVisible()

Submit answers

## **Day 2 completion checklist**

- Understand what a locator is.
- Understand `getByRole()`.
- Understand `getByLabel()`.
- Understand `getByPlaceholder()`.
- Understand `getByText()`.
- Understand `getByTestId()`.
- Write an e-commerce login test.
- Understand strictness errors.
- Practise explaining locator strategy in an interview.

**Next lesson – Week 6 Day 3: CSS, XPath, Locator Chaining and Filtering**

We'll learn how to locate complex and dynamic elements, narrow down matching elements, and automate dynamic product search scenarios.
