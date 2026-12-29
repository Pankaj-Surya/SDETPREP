# **Week 7 Day 2 – Frames and iframe Handling in Playwright**

Week 7 – Advanced Playwright UI

**Goal:** Understand frames and iframes, identify elements inside iframes, and automate iframe interactions using Playwright.

Today's schedule:

| Time        | Activity                       |
| ----------- | ------------------------------ |
| 11:00–11:10 | Frames and iframe fundamentals |
| 11:10–11:25 | Practical iframe automation    |
| 11:25–11:40 | SDET interview scenarios       |
| 11:40–12:00 | Coding practice and revision   |

## **Part 1 – Understanding frames and iframes**

### **1. What is a frame?**

A frame is a browser context embedded within another webpage. It allows a webpage to display another HTML document inside itself.

An iframe (inline frame) is an HTML element used to embed another webpage or document.

For example, consider an e-commerce application with:

- A payment gateway embedded inside the checkout page.
- A YouTube product demonstration video.
- A third-party address verification form.
- An embedded customer support widget.

These components may be implemented using iframes.

### **2. What does an iframe look like?**

Example HTML:

```html
<!DOCTYPE html>
<html>
<body>

  <h1>Checkout Page</h1>

  <iframe
    id="payment-frame"
    src="/payment.html">
  </iframe>

</body>
</html>
```

Here:

- The parent page displays the checkout page.
- The iframe loads another HTML document.
- The payment form exists inside the iframe.

### **3. How does the iframe structure work?**

```plaintext
              Parent Page
                   |
          Checkout Application
                   |
              iframe
                   |
           Payment Document
                   |
          +--------+--------+
          |        |        |
       Card No.  Expiry    CVV
```

**Important:** Elements inside an iframe belong to that frame's document, not the parent page's document.

That is why normal parent-page locators cannot directly locate iframe elements.

## **Part 2 – Frame vs iframe**

| Frame                                            | iframe                                            |
| ------------------------------------------------ | ------------------------------------------------- |
| General browser concept for an embedded document | HTML element used to embed a document             |
| Represents a separate browsing context           | Creates an embedded browsing context              |
| Playwright exposes it through the `Frame` API    | Playwright can locate it through `frameLocator()` |

For modern web development, you will mostly encounter iframes.

## **Part 3 – How Playwright handles iframes**

### **4. What is frameLocator()?**

Playwright provides `frameLocator()` to locate and interact with elements inside an iframe.

Syntax:

```typescript
page.frameLocator('iframe-selector')
```

After identifying the iframe, you can use normal locator methods inside it.

For example:

```typescript
page
  .frameLocator('#payment-frame')
  .getByLabel('Card Number');
```

This means:

1. Find the iframe using `#payment-frame`.
2. Search for the Card Number field inside it.
3. Interact with the field.

### **5. Practical example – Automate a payment iframe**

Suppose our checkout page contains this iframe:

```html
<iframe id="payment-frame">

  <input
    type="text"
    placeholder="Card Number">

  <input
    type="text"
    placeholder="Expiry Date">

  <input
    type="text"
    placeholder="CVV">

  <button>Pay Now</button>

</iframe>
```

We want to automate payment form entry.

**Playwright code:**

```typescript
import { test, expect } from '@playwright/test';

test('automate payment iframe', async ({ page }) => {

  await page.goto('https://your-ecommerce-app.com/checkout');

  const paymentFrame = page.frameLocator('#payment-frame');

  await paymentFrame
    .getByPlaceholder('Card Number')
    .fill('4111111111111111');

  await paymentFrame
    .getByPlaceholder('Expiry Date')
    .fill('12/28');

  await paymentFrame
    .getByPlaceholder('CVV')
    .fill('123');

  await paymentFrame
    .getByRole('button', { name: 'Pay Now' })
    .click();

  await expect(
    paymentFrame.getByText('Payment Successful')
  ).toBeVisible();

});
```

Illustrative example only. Use test payment credentials and a payment sandbox in real automation.

### **Understand the code**

```typescript
const paymentFrame = page.frameLocator('#payment-frame');
```

Identifies the iframe.

```typescript
await paymentFrame
  .getByPlaceholder('Card Number')
  .fill('4111111111111111');
```

Finds the card field inside the iframe and enters a value.

```typescript
await paymentFrame
  .getByRole('button', { name: 'Pay Now' })
  .click();
```

Finds and clicks the payment button inside the iframe.

**Key point:** You can use `getByRole()`, `getByText()`, `getByLabel()`, `getByPlaceholder()` and other locator methods inside `frameLocator()`.

## **Part 4 – Working with nested iframes**

### **6. What is a nested iframe?**

Sometimes an iframe contains another iframe.

Example:

```plaintext
              Parent Page
                   |
                iframe 1
                   |
                iframe 2
                   |
              Payment Form
                   |
              Submit Button
```

This is called a nested iframe.

Playwright allows you to chain frame locators.

Example HTML:

```html
<iframe id="outer-frame">
  <iframe id="inner-frame">
    <button>Submit Payment</button>
  </iframe>
</iframe>
```

Playwright code:

```typescript
const paymentButton = page
  .frameLocator('#outer-frame')
  .frameLocator('#inner-frame')
  .getByRole('button', { name: 'Submit Payment' });

await paymentButton.click();
```

**Interview point:** We can use chained `frameLocator()` calls to access elements inside nested iframes.

## **Part 5 – Frame API vs FrameLocator API**

### **7. What is the difference?**

Playwright provides two approaches:

1. `frameLocator()`
2. `frame()`

Both are useful, but they serve slightly different purposes.

**A. FrameLocator API**

Used to locate and interact with elements inside an iframe.

```typescript
const frame = page.frameLocator('#payment-frame');

await frame.getByLabel('Card Number').fill('4111111111111111');
```

**B. Frame API**

Used when you need to work directly with a Frame object.

```typescript
const paymentFrame = page.frame({
  name: 'payment-frame',
});
```

You can then interact with the frame:

```typescript
await paymentFrame?.locator('#card-number')
  .fill('4111111111111111');
```

Note: `page.frame()` can return `null` if the requested frame is not found. The optional chaining above prevents an error but skips the action; in production tests, explicitly assert that the frame exists.

A safer version:

```typescript
import { test, expect } from '@playwright/test';

test('access frame using frame API', async ({ page }) => {

  await page.goto('https://your-ecommerce-app.com/checkout');

  const paymentFrame = page.frame({
    name: 'payment-frame',
  });

  expect(paymentFrame).not.toBeNull();

  await paymentFrame!.locator('#card-number')
    .fill('4111111111111111');

});
```

### **8. FrameLocator vs Frame API comparison**

| Feature          | FrameLocator                  | Frame API                       |
| ---------------- | ----------------------------- | ------------------------------- |
| Purpose          | Locate elements inside frames | Work directly with Frame object |
| Returns          | FrameLocator                  | Frame or null                   |
| Locator chaining | Yes                           | Yes, through frame.locator()    |
| Auto-waiting     | Supported through locators    | Supported through locators      |
| Recommended for  | Most iframe UI automation     | Direct frame operations         |

**My recommendation:** Prefer `frameLocator()` for normal UI automation because it provides a clean locator-based approach.

## **Part 6 – Handling multiple iframes**

### **9. What if a page contains multiple iframes?**

Example:

```html
<iframe id="login-frame"></iframe>

<iframe id="payment-frame"></iframe>

<iframe id="address-frame"></iframe>
```

You can locate each iframe separately.

```typescript
const loginFrame = page.frameLocator('#login-frame');

const paymentFrame = page.frameLocator('#payment-frame');

const addressFrame = page.frameLocator('#address-frame');
```

Interact with each frame independently:

```typescript
await loginFrame.getByLabel('Username').fill('testuser');

await paymentFrame.getByLabel('Card Number')
  .fill('4111111111111111');

await addressFrame.getByLabel('Postal Code').fill('400001');
```

**Real-world scenario:** An e-commerce checkout may use different third-party components for payment, address verification and authentication.

## **Part 7 – Common iframe automation problems**

### **10. Why does an iframe locator fail?**

| Problem             | Possible reason               | Solution                                        |
| ------------------- | ----------------------------- | ----------------------------------------------- |
| Element not found   | Wrong iframe selector         | Inspect iframe HTML                             |
| Locator timeout     | Element not yet available     | Use locator auto-waiting and verify frame state |
| Multiple matches    | More than one matching iframe | Scope locator more precisely                    |
| Frame returns null  | Frame name or URL incorrect   | Verify frame identification                     |
| Nested iframe issue | Inner frame not located       | Chain frame locators                            |
| Element not visible | Hidden or blocked element     | Check visibility and page state                 |

### **11. How to identify frames on a page?**

You can inspect all frames using `page.frames()`.

```typescript
import { test } from '@playwright/test';

test('inspect page frames', async ({ page }) => {

  await page.goto('https://your-ecommerce-app.com');

  const allFrames = page.frames();

  console.log('Total frames:', allFrames.length);

  for (const frame of allFrames) {
    console.log('Frame URL:', frame.url());
    console.log('Frame name:', frame.name());
  }

});
```

Useful methods:

| Method                | Purpose                        |
| --------------------- | ------------------------------ |
| `page.frames()`       | Get all frames on a page       |
| `page.mainFrame()`    | Get the main frame             |
| `frame.url()`         | Get frame URL                  |
| `frame.name()`        | Get frame name                 |
| `frame.locator()`     | Locate elements inside a frame |
| `page.frameLocator()` | Create a frame locator         |

Remember: `page.frames()` includes the main frame as well as child frames.

## **Part 8 – Practical assignments with solutions**

### **Assignment 1: Automate an iframe text field**

**Requirement:** Locate a payment iframe and enter a card number.

**Solution:**

```typescript
import { test } from '@playwright/test';

test('enter card number in iframe', async ({ page }) => {

  await page.goto('https://your-ecommerce-app.com/checkout');

  await page.frameLocator('#payment-frame')
    .getByPlaceholder('Card Number')
    .fill('4111111111111111');

});
```

### **Assignment 2: Click a button inside an iframe**

**Requirement:** Click the Submit button inside an iframe.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('submit iframe form', async ({ page }) => {

  await page.goto('https://your-ecommerce-app.com/checkout');

  const paymentFrame = page.frameLocator('#payment-frame');

  await paymentFrame.getByRole('button', {
    name: 'Submit',
  }).click();

  await expect(
    paymentFrame.getByText('Payment Successful')
  ).toBeVisible();

});
```

### **Assignment 3: Handle nested iframes**

**Requirement:** Click a button inside the inner iframe.

**Solution:**

```typescript
import { test } from '@playwright/test';

test('nested iframe automation', async ({ page }) => {

  await page.goto('https://your-ecommerce-app.com');

  const submitButton = page
    .frameLocator('#outer-frame')
    .frameLocator('#inner-frame')
    .getByRole('button', { name: 'Submit' });

  await submitButton.click();

});
```

### **Assignment 4: Print all iframe URLs**

**Requirement:** Print all frame URLs available on the page.

**Solution:**

```typescript
import { test } from '@playwright/test';

test('print all frame URLs', async ({ page }) => {

  await page.goto('https://your-ecommerce-app.com');

  const frames = page.frames();

  for (const frame of frames) {
    console.log(frame.url());
  }

});
```

### **Assignment 5: Explain iframe handling in an interview**

**Question:** How would you automate a payment form embedded inside an iframe?

**Solution – Interview answer:**

"I first identify the iframe using its ID, name or another reliable selector. Then I use Playwright's `frameLocator()` method to locate elements inside it. Once I have the frame locator, I can interact with fields and buttons using regular locator methods such as `getByLabel()`, `getByPlaceholder()` and `getByRole()`. For nested iframes, I chain frame locators."

## **Part 9 – Interview questions and answers**

**Q1. What is an iframe?**

An iframe is an HTML element used to embed another HTML document inside the current webpage.

**Q2. Why can't we directly use a parent-page locator for an iframe element?**

Because the iframe has a separate document and browsing context. We need to access the iframe first.

**Q3. How do you handle iframes in Playwright?**

I use `page.frameLocator()` to identify the iframe and then interact with elements inside it using regular Playwright locators.

**Q4. What is the difference between&#x20;**`frameLocator()`**&#x20;and&#x20;**`frame()`**?**

`frameLocator()` provides a locator-based way to access elements inside an iframe. `frame()` returns a Frame object that provides direct access to frame operations.

**Q5. How do you handle nested iframes?**

I chain `frameLocator()` calls to access the inner iframe.

**Q6. How do you identify all frames on a page?**

I use `page.frames()` to retrieve all frames, including the main frame, and inspect their URLs or names.

**Q7. Can Playwright handle cross-origin iframes?**

Yes. Playwright can interact with cross-origin iframes through its frame APIs and locators, subject to browser and application restrictions on what the page itself can access.

**Q8. Which approach do you prefer for iframe automation?**

I generally prefer `frameLocator()` because it provides readable, maintainable and auto-waiting locator-based interactions.

## **Part 10 – Quick revision notes**

| Topic               | Remember                                   |
| ------------------- | ------------------------------------------ |
| iframe              | Embeds another HTML document               |
| Parent page         | Main webpage                               |
| Child frame         | Embedded document                          |
| `frameLocator()`    | Locate iframe elements                     |
| `frame()`           | Get Frame object                           |
| `page.frames()`     | Get all frames                             |
| `page.mainFrame()`  | Get main frame                             |
| `frame.url()`       | Get frame URL                              |
| Nested iframe       | Chain `frameLocator()`                     |
| Cross-origin iframe | Playwright can interact through frame APIs |

**Most important code pattern:**

```typescript
const paymentFrame = page.frameLocator('#payment-frame');

await paymentFrame.getByLabel('Card Number')
  .fill('4111111111111111');

await paymentFrame.getByRole('button', {
  name: 'Pay Now',
}).click();
```

## **Part 11 – Day 2 assessment**

**Test your understanding**

0/5 answered

**1. Which method is recommended for locating elements inside an iframe?**

page.locator() directly

page.frameLocator()

browser.newContext()

**2. Which method returns all frames on a page?**

page.frames()

page.context()

context.pages()

**3. How do you handle nested iframes?**

Use first() only

Chain frameLocator() calls

Create another browser

**4. What does page.frame() return?**

A Frame object or null

A Browser object

A Page array

**5. Why can't a parent-page locator directly find an element inside an iframe?**

The iframe has a separate document

The browser is headless

The element is always hidden

Submit answers

## **Completion checklist**

- Understand frames and iframes.
- Understand parent and child frames.
- Use `frameLocator()`.
- Use the Frame API.
- Automate a payment iframe.
- Handle nested iframes.
- Handle multiple iframes.
- Inspect frames using `page.frames()`.
- Explain iframe automation in an SDET interview.

## **Week 7 progress**

**Advanced Playwright UI**

# **2/7**

Day 1 – Multiple tabs, popups and contexts

Day 2 – Frames and iframe handling

Day 3 – Dialogs, alerts, dropdowns and calendars

Day 4 – Uploads, downloads and file chooser

Day 5 – Network requests, responses and route interception

Day 6 – Cookies, storage and authentication

Day 7 – Complete product purchase assessment

**Next lesson – Week 7 Day 3:** Dialogs, alerts, dropdowns and calendars – automate JavaScript alerts, confirmation dialogs, dropdown selections and date-picker workflows.
