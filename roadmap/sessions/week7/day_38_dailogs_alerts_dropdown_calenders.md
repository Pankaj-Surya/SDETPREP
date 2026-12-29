# **Week 7 – Day 3: Dialogs, Alerts, Dropdowns and Calendars**



40 min Theory + Practical

20 min Coding + Revision



**Goal:** Learn to automate JavaScript dialogs, native and custom dropdowns, and date pickers using Playwright. Build an end-to-end test for a complex e-commerce form.

## **1. JavaScript Dialogs in Playwright**

JavaScript dialogs are browser-level popup messages created using JavaScript.

There are four common types:

| Dialog         | Purpose                         | Example                          |
| -------------- | ------------------------------- | -------------------------------- |
| `alert()`      | Displays an information message | Product deleted                  |
| `confirm()`    | Asks user to confirm an action  | Are you sure you want to delete? |
| `prompt()`     | Accepts text input              | Enter discount code              |
| `beforeunload` | Warns before leaving a page     | Unsaved changes                  |

[Handle pop-ups, permissions, and notifications in Selenium tests | BrowserStack Docs](https://images.openai.com/static-rsc-4/7rE-lDO7qo8ABuCHjRy0Xd4ULzNCl1nk2cUgUH3Euvjhc_UuU_-B4Wagg1LeDX0xEhNG8Se-A_tl8DZ_eY5CSK0IdgziwcQqouqejBc1cy6yGIwEoOzZ_OG4GTHpp2_T0SDSDcHKsgZU8UHP9RT-2lsTMjGauExqkWEiSSBEGvo?purpose=inline)

[browserstack.com](https://www.browserstack.com/docs/automate/selenium/handle-permission-pop-ups?utm_source=chatgpt.com)

### **1.1 Handle an alert**

Suppose an application displays an alert after a successful action:

```javascript
alert('Product added successfully');
```

Playwright code:

```typescript
import { test, expect } from '@playwright/test';

test('Handle alert dialog', async ({ page }) => {
  await page.goto('https://example.com');

  page.once('dialog', async dialog => {
    console.log(dialog.message());

    expect(dialog.type()).toBe('alert');
    expect(dialog.message()).toBe('Product added successfully');

    await dialog.accept();
  });

  await page.getByRole('button', { name: 'Add Product' }).click();
});
```

**Important methods:**

| Method                  | Purpose                      |
| ----------------------- | ---------------------------- |
| `dialog.type()`         | Returns dialog type          |
| `dialog.message()`      | Returns dialog message       |
| `dialog.accept()`       | Accepts dialog               |
| `dialog.dismiss()`      | Dismisses dialog             |
| `dialog.defaultValue()` | Returns default prompt value |

### **1.2 Handle a confirmation dialog**

Suppose a user clicks Delete Product.

Application JavaScript:

```javascript
if (confirm('Are you sure you want to delete this product?')) {
  console.log('Product deleted');
}
```

Playwright test:

```typescript
test('Accept delete confirmation', async ({ page }) => {
  await page.goto('/cart');

  page.once('dialog', async dialog => {
    expect(dialog.type()).toBe('confirm');
    expect(dialog.message()).toContain('delete');

    await dialog.accept();
  });

  await page.getByRole('button', { name: 'Delete' }).click();

  await expect(
    page.getByText('Product removed')
  ).toBeVisible();
});
```

**What if we want to cancel the deletion?**

Use `dismiss()` instead:

```typescript
page.once('dialog', async dialog => {
  await dialog.dismiss();
});

await page.getByRole('button', { name: 'Delete' }).click();
```

This simulates clicking Cancel.

### **1.3 Handle a prompt dialog**

Suppose the application asks the user to enter a discount code.

Application JavaScript:

```javascript
const code = prompt('Enter your discount code');
```

Playwright:

```typescript
test('Handle prompt dialog', async ({ page }) => {
  await page.goto('/checkout');

  page.once('dialog', async dialog => {
    expect(dialog.type()).toBe('prompt');

    await dialog.accept('SAVE20');
  });

  await page.getByRole('button', {
    name: 'Enter Discount'
  }).click();
});
```

To cancel the prompt:

```typescript
await dialog.dismiss();
```

### **Important interview concept: Register dialog handler before the action**

Correct:

```typescript
page.once('dialog', async dialog => {
  await dialog.accept();
});

await page.getByRole('button', { name: 'Delete' }).click();
```

Incorrect approach:

```typescript
await page.getByRole('button', { name: 'Delete' }).click();

// Registering after the action may be too late.
page.once('dialog', async dialog => {
  await dialog.accept();
});
```

**Why?** A JavaScript dialog can block the page until it is accepted or dismissed. Register the handler before triggering it.

Also remember: when you register a dialog listener, you must handle the dialog. Otherwise, the action can remain blocked.

## **2. Native HTML Dropdowns**

A native dropdown is created using the HTML `select` element.

Example:

```html
<label for="country">Country</label>

<select id="country">
  <option value="">Select Country</option>
  <option value="IN">India</option>
  <option value="US">United States</option>
  <option value="UK">United Kingdom</option>
</select>
```

[Ada Computer Science](https://images.openai.com/static-rsc-4/j0v6fn4GXAjqTfE1UVNNoapjgfhZ3j1ucYujMHzkODFKQgqtfGp7xudLKW7Eb4HYC4lFraEgThCbhm4qbrJC8TvQmK3GqBzb2kDv3IGCfTiQwVGcA0g3364Z9Nb6ZYlxCt1SN4srFdYPXPghOhDu5P7EtRmWUwah6qYTKCe2bm4?purpose=inline)

[adacomputerscience.org](https://adacomputerscience.org/concepts/webtech_html?utm_source=chatgpt.com)

### **2.1 Select option by label**

```typescript
await page.locator('#country').selectOption({
  label: 'India'
});
```

### **2.2 Select option by value**

```typescript
await page.locator('#country').selectOption({
  value: 'IN'
});
```

### **2.3 Select option directly**

```typescript
await page.locator('#country').selectOption('IN');
```

### **2.4 Verify selected option**

```typescript
await expect(
  page.locator('#country')
).toHaveValue('IN');
```

### **2.5 Select multiple options**

For a multiple-select element:

```html
<select id="categories" multiple>
  <option value="electronics">Electronics</option>
  <option value="fashion">Fashion</option>
  <option value="books">Books</option>
</select>
```

Playwright:

```typescript
await page.locator('#categories').selectOption([
  'electronics',
  'books'
]);
```

**Remember:** `selectOption()` is specifically for native HTML `select` elements.

## **3. Custom Dropdowns**

Modern applications frequently use custom dropdowns built with `div`, `button`, React components, or other elements.

Example:

```html
<button aria-label="Select country">
  Choose Country
</button>

<div role="listbox">
  <div role="option">India</div>
  <div role="option">United States</div>
  <div role="option">United Kingdom</div>
</div>
```

[A Country Picker/dropdown for React](https://images.openai.com/static-rsc-4/uZYwK8k4G3VWxilERA7GdiNvGWZM0QpXmb9cjXx-g7uuOtC-WS9PF35Carg6JhAW3ZDm6FvllJr-ATE9FcrZhTJqMdKRMOo-s-gsu8xunafTMCUJ9V-UhCQmz6LvWc19KMs470uhkVXV7AKl614gh5uAQICyAZ3cIJcLRRhDNes?purpose=inline)

[reactjsexample.com](https://reactjsexample.com/a-country-picker-dropdown-for-react/?utm_source=chatgpt.com)

Here, `selectOption()` will not work because this is not a native HTML `select`.

### **Automate a custom dropdown**

Step 1: Click the dropdown.

```typescript
await page.getByRole('button', {
  name: 'Select country'
}).click();
```

Step 2: Select the option.

```typescript
await page.getByRole('option', {
  name: 'India'
}).click();
```

Step 3: Verify the selection.

```typescript
await expect(
  page.getByRole('button', { name: 'India' })
).toBeVisible();
```

The final assertion depends on how the application's dropdown updates its accessible name and UI.

### **Native vs Custom Dropdown**

| Feature        | Native dropdown       | Custom dropdown           |
| -------------- | --------------------- | ------------------------- |
| HTML element   | `select`              | Usually `div` or `button` |
| Selection      | `selectOption()`      | Click and select option   |
| Locator        | `locator('#country')` | Role, text, label         |
| Automation     | Relatively simple     | Depends on implementation |
| Common example | Basic HTML form       | React-based application   |

**Interview tip:** First inspect the HTML to identify whether the dropdown is a native `select` or a custom component. Choose the Playwright method accordingly.

## **4. Date Pickers and Calendars**

Date pickers are common in e-commerce, banking, travel and appointment applications.

There are two common types:

1. Native HTML date input.
2. Custom calendar component.

### **4.1 Native HTML date input**

Example:

```html
<label for="deliveryDate">Delivery Date</label>

<input
  type="date"
  id="deliveryDate"
/>
```

Playwright:

```typescript
await page.locator('#deliveryDate').fill('2026-12-30');

await expect(
  page.locator('#deliveryDate')
).toHaveValue('2026-12-30');
```

**Important:** The standard date input value format is `YYYY-MM-DD`, regardless of how the browser displays the date to the user.

### **4.2 Custom date picker**

A custom calendar may look like this:

[Experiencias inolvidables para regalar o regalarte | Bigbox](https://images.openai.com/static-rsc-4/flvL5Awn4IIN8QjvDbp0JZMELLpjZYro5mlHGPJ1p_wuMFAxp1Z8X5D2evMl7xAZPjjuCK43E_MzuuEfZdytG5QYjKKxuehjpRM3H_j0ja0i5MUVC7qmOV0Fnb4emkS-Y5DQLNqh02xcs4NWpiGaTxJv7YRVbhQcBqUcOacjK9M?purpose=inline)

[bigbox.com.uy](https://www.bigbox.com.uy/buscador/experiencias/?utm_source=chatgpt.com)

Imagine the user needs to select December 30, 2026.

Example HTML structure:

```html
<button aria-label="Choose delivery date">
  Select Date
</button>

<div role="dialog" aria-label="Choose delivery date">
  <button aria-label="Next month">Next</button>

  <button aria-label="December 30, 2026">
    30
  </button>
</div>
```

Playwright:

```typescript
await page.getByRole('button', {
  name: 'Choose delivery date'
}).click();

await page.getByRole('button', {
  name: 'December 30, 2026'
}).click();
```

### **What if the target month is not visible?**

Navigate month by month:

```typescript
await page.getByRole('button', {
  name: 'Next month'
}).click();
```

Then select the desired date.

For a real application, check the currently displayed month and year before navigating. Avoid blindly clicking Next a fixed number of times.

### **Date picker test scenarios**

| Scenario                             | Expected result                                 |
| ------------------------------------ | ----------------------------------------------- |
| Select a valid future date           | Date is selected                                |
| Select a past date                   | Past date is disabled or rejected, as specified |
| Select today's date                  | Accepted if allowed                             |
| Select a date outside delivery range | Rejected                                        |
| Change month                         | Calendar updates                                |
| Select a leap-year date              | Valid date is accepted                          |
| Select an unavailable delivery date  | Date cannot be selected                         |

**SDET perspective:** Date testing must consider date formats, timezone differences, past/future restrictions, month boundaries and leap years.

## **5. Practical: Automate an E-commerce Checkout Form**

Now let's combine what we learned.

### **Scenario**

A customer is purchasing a product and must:

1. Select a country from a native dropdown.
2. Select a delivery date.
3. Select a delivery method from a custom dropdown.
4. Confirm an order using a JavaScript confirmation dialog.
5. Verify the order confirmation message.

### **Example application HTML**

This is a simplified example of the application's UI:

```html
<h2>Checkout</h2>

<label for="country">Country</label>
<select id="country">
  <option value="">Select Country</option>
  <option value="IN">India</option>
  <option value="US">United States</option>
</select>

<label for="deliveryDate">Delivery Date</label>
<input type="date" id="deliveryDate" />

<button aria-label="Select delivery method">
  Standard Delivery
</button>

<div role="listbox">
  <div role="option">Standard Delivery</div>
  <div role="option">Express Delivery</div>
</div>

<button id="placeOrder">Place Order</button>

<p id="successMessage" hidden>
  Order placed successfully
</p>

<script>
  document.getElementById('placeOrder')
    .addEventListener('click', () => {
      if (confirm('Confirm your order?')) {
        document.getElementById('successMessage').hidden = false;
      }
    });
</script>
```

### **Complete Playwright test**

```typescript
import { test, expect } from '@playwright/test';

test('Complete e-commerce checkout form', async ({ page }) => {

  await page.goto('/checkout');

  // 1. Select country from native dropdown
  await page.locator('#country').selectOption('IN');

  await expect(
    page.locator('#country')
  ).toHaveValue('IN');

  // 2. Select delivery date
  await page.locator('#deliveryDate').fill('2026-12-30');

  await expect(
    page.locator('#deliveryDate')
  ).toHaveValue('2026-12-30');

  // 3. Select delivery method from custom dropdown
  await page.getByRole('button', {
    name: 'Select delivery method'
  }).click();

  await page.getByRole('option', {
    name: 'Express Delivery'
  }).click();

  // 4. Handle confirmation dialog
  page.once('dialog', async dialog => {
    expect(dialog.type()).toBe('confirm');
    expect(dialog.message()).toBe('Confirm your order?');

    await dialog.accept();
  });

  await page.getByRole('button', {
    name: 'Place Order'
  }).click();

  // 5. Verify successful order
  await expect(
    page.getByText('Order placed successfully')
  ).toBeVisible();
});
```

Practical concept covered

**Note:** This is an illustrative application. In a real project, verify the actual accessible names and HTML structure. Also, the sample date is hardcoded for teaching; production tests should use a controlled test date or dynamically choose an allowed date.

## **6. Negative Testing Scenarios**

A good SDET should not test only the happy path.

| Test scenario                      | Expected result               |
| ---------------------------------- | ----------------------------- |
| Country not selected               | Validation message appears    |
| Delivery date not selected         | Validation message appears    |
| Invalid delivery date              | Date is rejected              |
| User dismisses confirmation        | Order is not placed           |
| User selects Standard Delivery     | Correct method is displayed   |
| User selects Express Delivery      | Correct method is displayed   |
| User clicks Place Order twice      | No duplicate order is created |
| Dialog contains unexpected message | Test fails                    |

### **Test cancellation of order confirmation**

```typescript
test('Do not place order when user cancels', async ({ page }) => {
  await page.goto('/checkout');

  page.once('dialog', async dialog => {
    await dialog.dismiss();
  });

  await page.getByRole('button', {
    name: 'Place Order'
  }).click();

  await expect(
    page.getByText('Order placed successfully')
  ).not.toBeVisible();
});
```

This test verifies that the application does not place an order when the user cancels the confirmation.

## **7. Common Mistakes to Avoid**

| Mistake                                               | Correct approach                                       |
| ----------------------------------------------------- | ------------------------------------------------------ |
| Using `selectOption()` on a custom dropdown           | Click the dropdown and select its option               |
| Registering dialog handler after clicking             | Register before the action                             |
| Forgetting to accept/dismiss a dialog                 | Always handle the dialog                               |
| Selecting calendar dates using brittle `nth()`        | Use accessible names or stable test IDs                |
| Assuming every date input has the same display format | Use ISO format for native date input values            |
| Testing only successful selections                    | Include invalid, boundary and cancellation scenarios   |
| Using fixed waits for calendar rendering              | Use Playwright's auto-waiting and web-first assertions |

# **8. Interview Questions and Answers**

**Q1. How do you handle JavaScript alerts in Playwright?**

I use the `page.on('dialog')` or `page.once('dialog')` event listener. I can inspect the dialog message and accept or dismiss it using the dialog methods.

**Q2. What is the difference between&#x20;**`accept()`**&#x20;and&#x20;**`dismiss()`**?**

- `accept()` confirms the dialog.
- `dismiss()` cancels the dialog.

**Q3. How do you handle a prompt dialog?**

I use `dialog.accept('text')` to enter a value into the prompt and accept it.

**Q4. How do you automate a dropdown in Playwright?**

It depends on the dropdown type. For native HTML dropdowns, I use `selectOption()`. For custom dropdowns, I click the dropdown and select the required option using appropriate locators.

**Q5. What is the difference between native and custom dropdowns?**

Native dropdowns use the HTML `select` element, whereas custom dropdowns are usually built using buttons, divs or JavaScript components. Their automation approaches are different.

**Q6. How do you select a date in Playwright?**

For a native date input, I use `fill()` with a `YYYY-MM-DD` value. For a custom date picker, I open the calendar, navigate to the required month and select the date using an appropriate locator.

**Q7. What happens if a dialog handler is not registered before clicking the button?**

The dialog can appear before the handler is registered and block the page action. That's why I register the listener before triggering the action.

**Q8. How would you test a checkout date picker?**

I would test valid dates, past dates, unavailable dates, month navigation, leap years, date format and timezone-related issues.

# **9. Quick Revision Notes**

| Topic                 | Important Playwright API       |
| --------------------- | ------------------------------ |
| Handle alert          | `page.once('dialog', handler)` |
| Accept dialog         | `dialog.accept()`              |
| Dismiss dialog        | `dialog.dismiss()`             |
| Read dialog message   | `dialog.message()`             |
| Check dialog type     | `dialog.type()`                |
| Native dropdown       | `selectOption()`               |
| Verify selected value | `toHaveValue()`                |
| Custom dropdown       | `click()` + option locator     |
| Native date input     | `fill('YYYY-MM-DD')`           |
| Custom calendar       | Navigate + select date         |

## **10. Day 3 Assessment**

Try these questions without looking at the answers above.

**5-question quiz**

0/5 answered

**1. Which Playwright method selects an option in a native HTML select element?**

click()

selectOption()

fill()

**2. How do you cancel a JavaScript confirm dialog?**

dialog.accept()

dialog.dismiss()

dialog.close()

**3. What should you do before clicking a button that opens a JavaScript dialog?**

Register the dialog handler

Wait for 5 seconds

Take a screenshot

**4. Which value format should you use for a native HTML date input?**

30/12/2026

December 30, 2026

2026-12-30

**5. How do you automate a custom dropdown?**

Always use selectOption()

Click the dropdown and select an option

Use page.goto()

Submit answers

## **11. Practical Completion Checklist**

**Day 3 progress**

## **0/7**

I can handle alert, confirm and prompt dialogs.

I understand accept() and dismiss().

I can automate native HTML dropdowns.

I can automate custom dropdowns.

I can select dates using native date inputs.

I can automate a custom calendar.

I can write a checkout test with positive and negative scenarios.

**Today's key interview takeaway:** In Playwright, first identify the UI element type, then choose the correct interaction strategy. Native elements, custom components and browser-level dialogs require different handling.

**Next lesson – Week 7 Day 4:** File Uploads, Downloads and File Chooser – Automate File Upload.
