# **Week 7 Day 1 – Multiple Tabs, Popups and Browser Contexts**

Week 7 – Advanced Playwright UI

**Goal:** Learn how to handle multiple browser tabs, popup windows and isolated browser sessions, and automate workflows that open new tabs or windows.

Today's lesson follows your 60-minute schedule:

| Time        | Activity                                   |
| ----------- | ------------------------------------------ |
| 11:00–11:10 | Multiple tabs, popups and browser contexts |
| 11:10–11:25 | Practical implementation                   |
| 11:25–11:40 | SDET interview scenarios                   |
| 11:40–12:00 | Coding assignments and revision            |

## **Part 1 – Multiple tabs in Playwright**

### **1. What is a browser tab?**

A browser tab is an individual page opened inside a browser context.

For example, in an e-commerce application:

1. User opens the homepage.
2. User clicks a product link.
3. Product details open in a new tab.
4. User switches between the homepage and product tab.

Playwright represents each tab using a `Page` object.

**Important concepts:**

| Concept         | Meaning                                                 |
| --------------- | ------------------------------------------------------- |
| Browser         | Browser instance, such as Chromium                      |
| Browser Context | Isolated browser session                                |
| Page            | Individual browser tab                                  |
| Popup           | A new page opened by an action, such as clicking a link |

### **2. How multiple tabs work**

```plaintext
                  Browser
                     |
              Browser Context
                     |
          +----------+----------+
          |          |          |
        Page 1     Page 2     Page 3
        Home       Product    Payment
```

All three pages belong to the same browser context.

They share context-level cookies and storage, but each page has its own page state.

### **3. Create multiple tabs manually**

Playwright provides `context.newPage()` to create another tab.

Example:

```typescript
import { test, expect } from '@playwright/test';

test('open multiple tabs', async ({ context }) => {

  // First browser tab
  const page1 = await context.newPage();

  await page1.goto('https://example.com');

  // Second browser tab
  const page2 = await context.newPage();

  await page2.goto('https://playwright.dev');

  // Verify first tab
  await expect(page1).toHaveTitle(/Example/);

  // Verify second tab
  await expect(page2).toHaveTitle(/Playwright/);

});
```

**Explanation:**

- `context.newPage()` creates a new tab.
- `page1` represents the first tab.
- `page2` represents the second tab.
- Both pages belong to the same browser context.

### **4. Switch between multiple tabs**

Unlike Selenium, Playwright does not require window handles to switch between tabs.

You simply use the corresponding `Page` object.

```typescript
import { test, expect } from '@playwright/test';

test('switch between tabs', async ({ context }) => {

  const page1 = await context.newPage();

  await page1.goto('https://example.com');

  const page2 = await context.newPage();

  await page2.goto('https://playwright.dev');

  // Work with second tab
  await expect(page2).toHaveTitle(/Playwright/);

  // Switch back to first tab
  await expect(page1).toHaveTitle(/Example/);

});
```

**Interview point:** Playwright maintains separate `Page` objects. We interact with the required page object instead of switching through window handles.

## **Part 2 – Handle new tabs and popup windows**

### **5. What is a popup in Playwright?**

A popup is a new browser page opened as a result of an action on an existing page.

For example:

- Clicking a product link opens product details in a new tab.
- Clicking a payment link opens a payment gateway.
- Clicking a login button opens an authentication window.
- Clicking a link with `target="_blank"` opens another tab.

**Important:** A popup is also a `Page` object in Playwright.

### **6. Handle a new tab using&#x20;**`context.waitForEvent('page')`

Suppose clicking a product link opens the product details in a new tab.

We need to capture that new page.

```typescript
import { test, expect } from '@playwright/test';

test('handle new product tab', async ({ page, context }) => {

  await page.goto('https://example.com');

  // Wait for the new tab and click the link
  const [newTab] = await Promise.all([
    context.waitForEvent('page'),

    page.getByRole('link', {
      name: 'View product details',
    }).click(),
  ]);

  // Wait for the new tab to load
  await newTab.waitForLoadState();

  // Verify new tab
  await expect(newTab).toHaveURL(/product/);

});
```

**Understand this code:**

1. `context.waitForEvent('page')` waits for a new page in the browser context.
2. `click()` triggers the action that opens the tab.
3. `Promise.all()` waits for both operations.
4. `newTab` stores the newly opened page.
5. We can now interact with `newTab`.

**Why use Promise.all()?**

Because we must start waiting for the new page before clicking the link. Otherwise, the new-page event could occur before the listener is registered.

This is an important interview concept.

### **7. Handle a popup using&#x20;**`page.waitForEvent('popup')`

There is another method: `page.waitForEvent('popup')`.

Use this when a popup is opened by a particular page.

Example:

```typescript
import { test, expect } from '@playwright/test';

test('handle popup window', async ({ page }) => {

  await page.goto('https://example.com');

  const [popup] = await Promise.all([
    page.waitForEvent('popup'),

    page.getByRole('link', {
      name: 'Open product',
    }).click(),
  ]);

  await popup.waitForLoadState();

  await expect(popup).toHaveURL(/product/);

});
```

### **8. Difference between&#x20;**`waitForEvent('page')`**&#x20;and&#x20;**`waitForEvent('popup')`

| Method                         | Purpose                                             |
| ------------------------------ | --------------------------------------------------- |
| `context.waitForEvent('page')` | Wait for a new page anywhere in the browser context |
| `page.waitForEvent('popup')`   | Wait for a popup opened by a particular page        |

**Interview answer:**

"I use `page.waitForEvent('popup')` when an action on a particular page opens a popup. I use `context.waitForEvent('page')` when I need to capture a newly created page at the browser-context level."

### **9. Access all open tabs using&#x20;**`context.pages()`

Sometimes we don't know how many tabs are open.

Playwright provides `context.pages()` to return all open pages in a context.

```typescript
import { test, expect } from '@playwright/test';

test('get all open tabs', async ({ context }) => {

  const page1 = await context.newPage();
  await page1.goto('https://example.com');

  const page2 = await context.newPage();
  await page2.goto('https://playwright.dev');

  const allPages = context.pages();

  console.log('Number of open tabs:', allPages.length);

  expect(allPages.length).toBe(2);

});
```

Expected output:

```plaintext
Number of open tabs: 2
```

### **10. Close a particular tab**

Use `page.close()` to close a tab.

```typescript
import { test, expect } from '@playwright/test';

test('close a browser tab', async ({ context }) => {

  const page1 = await context.newPage();
  const page2 = await context.newPage();

  await page1.goto('https://example.com');
  await page2.goto('https://playwright.dev');

  await page2.close();

  const allPages = context.pages();

  expect(allPages.length).toBe(1);

  await expect(page1).toHaveTitle(/Example/);

});
```

## **Part 3 – Browser contexts**

### **11. What is a browser context?**

A Browser Context represents an isolated browser session.

Think of it as two independent users using the same browser instance.

For example:

- User A logs into an e-commerce application.
- User B opens the same application.
- User A has items in their cart.
- User B has a separate cart.

Browser contexts help simulate these independent user sessions.

```plaintext
                    Browser
                       |
             +---------+---------+
             |                   |
         Context A            Context B
          User A               User B
             |                   |
        +----+----+         +----+----+
        |         |         |         |
      Page 1    Page 2    Page 1    Page 2
       Home     Cart      Home     Cart
```

**Key point:** Different contexts have isolated cookies, local storage and session storage.

Pages within the same context share context-level storage and cookies.

### **12. Create two independent browser contexts**

Example:

```typescript
import { test, expect } from '@playwright/test';

test('two independent users', async ({ browser }) => {

  // Create context for User A
  const userAContext = await browser.newContext();

  // Create context for User B
  const userBContext = await browser.newContext();

  // Create pages
  const userAPage = await userAContext.newPage();
  const userBPage = await userBContext.newPage();

  await userAPage.goto('https://www.saucedemo.com');
  await userBPage.goto('https://www.saucedemo.com');

  // Login User A
  await userAPage.getByPlaceholder('Username')
    .fill('standard_user');

  await userAPage.getByPlaceholder('Password')
    .fill('secret_sauce');

  await userAPage.getByRole('button', { name: 'Login' })
    .click();

  // User B remains on login page
  await expect(userBPage.getByPlaceholder('Username'))
    .toBeVisible();

  // Clean up manually created contexts
  await userAContext.close();
  await userBContext.close();

});
```

**What did we achieve?**

- User A logged in.
- User B remained logged out.
- Both users used the same browser instance.
- Their sessions remained isolated.

### **13. Difference between multiple pages and multiple contexts**

This is an important interview question.

| Feature          | Multiple Pages             | Multiple Contexts          |
| ---------------- | -------------------------- | -------------------------- |
| Browser instance | Same                       | Same                       |
| Session          | Same context               | Separate sessions          |
| Cookies          | Shared within context      | Isolated                   |
| Local storage    | Shared for the same origin | Isolated                   |
| Common use case  | Multiple tabs for one user | Multiple independent users |

**Remember:**

- Multiple tabs = multiple `Page` objects.
- Multiple users = multiple `BrowserContext` objects.

### **14. Real-world SDET scenario: E-commerce application**

Suppose we want to test an application where:

1. User A logs in.
2. User A adds a product to the cart.
3. User B opens the application.
4. User B should not see User A's authenticated session.

We can use two independent browser contexts.

This is useful for testing:

- User session isolation.
- Multi-user workflows.
- Role-based access.
- Independent shopping carts.
- Authentication behavior.

## **Part 4 – Practical implementation**

Let's combine today's concepts in one practical example.

### **Assignment 1: Open a new tab**

**Requirement:** Open a website in the first tab and another website in the second tab.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('open two browser tabs', async ({ context }) => {

  const firstTab = await context.newPage();

  await firstTab.goto('https://example.com');

  const secondTab = await context.newPage();

  await secondTab.goto('https://playwright.dev');

  await expect(firstTab).toHaveTitle(/Example/);

  await expect(secondTab).toHaveTitle(/Playwright/);

});
```

### **Assignment 2: Handle a popup**

**Requirement:** Click a link that opens a new tab and verify the new tab URL.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('handle new tab', async ({ page }) => {

  await page.goto('https://your-ecommerce-app.com');

  const [newTab] = await Promise.all([
    page.waitForEvent('popup'),

    page.getByRole('link', {
      name: 'View product details',
    }).click(),
  ]);

  await newTab.waitForLoadState();

  await expect(newTab).toHaveURL(/product/);

});
```

Replace the example URL and link name with the actual application's details.

### **Assignment 3: Verify multiple tabs**

**Requirement:** Open three pages and verify the number of open tabs.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('verify multiple tabs', async ({ context }) => {

  const page1 = await context.newPage();
  const page2 = await context.newPage();
  const page3 = await context.newPage();

  await page1.goto('https://example.com');
  await page2.goto('https://playwright.dev');
  await page3.goto('https://www.saucedemo.com');

  const pages = context.pages();

  expect(pages.length).toBe(3);

});
```

### **Assignment 4: Verify context isolation**

**Requirement:** Open two independent sessions and verify that logging into one does not log the other in.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('verify independent user sessions', async ({ browser }) => {

  const contextA = await browser.newContext();
  const contextB = await browser.newContext();

  try {
    const pageA = await contextA.newPage();
    const pageB = await contextB.newPage();

    await pageA.goto('https://www.saucedemo.com');
    await pageB.goto('https://www.saucedemo.com');

    await pageA.getByPlaceholder('Username')
      .fill('standard_user');

    await pageA.getByPlaceholder('Password')
      .fill('secret_sauce');

    await pageA.getByRole('button', { name: 'Login' })
      .click();

    await expect(pageA).toHaveURL(/inventory/);

    // User B is still logged out
    await expect(pageB.getByPlaceholder('Username'))
      .toBeVisible();

  } finally {
    await contextA.close();
    await contextB.close();
  }

});
```

Notice that we used `try/finally` to ensure manually created contexts are closed even if an assertion fails.

## **Part 5 – Interview questions and answers**

**Q1. How do you handle multiple tabs in Playwright?**

I use `context.newPage()` to create new tabs. Each tab is represented by a separate Page object, and I interact with the required page object.

**Q2. How do you handle a popup window?**

I use `page.waitForEvent('popup')` before performing the action that opens the popup. I capture the new page and then perform actions on it.

**Q3. What is the difference between a popup and a new page?**

A popup is a new page created through an action from an existing page, such as clicking a link. A new page can also be created programmatically using `context.newPage()`.

**Q4. What is the difference between&#x20;**`page.waitForEvent('popup')`**&#x20;and&#x20;**`context.waitForEvent('page')`**?**

`page.waitForEvent('popup')` listens for a popup created by a specific page. `context.waitForEvent('page')` listens for a new page created anywhere within that browser context.

**Q5. What is a Browser Context?**

A Browser Context represents an isolated browser session. It maintains separate cookies and storage, allowing us to simulate independent users.

**Q6. Can multiple pages belong to the same browser context?**

Yes. Multiple tabs can belong to the same context and share context-level cookies and storage.

**Q7. How would you test two users simultaneously?**

I would create two independent browser contexts using `browser.newContext()`. Then I would create a separate page for each user and execute their workflows independently.

**Q8. Does Playwright use Selenium-style window handles?**

No. Playwright represents each tab or popup as a Page object. We capture the required page using page or context events and interact with that object.

**Q9. How do you count open tabs?**

I use:

```typescript
const pages = context.pages();

console.log(pages.length);
```

**Q10. How do you close a browser tab?**

I use `page.close()` to close an individual page. For a manually created browser context, I use `context.close()` to close its pages and release its resources.

## **Part 6 – Quick revision notes**

| Topic                      | Important method               |
| -------------------------- | ------------------------------ |
| Create new tab             | `context.newPage()`            |
| Handle popup               | `page.waitForEvent('popup')`   |
| Handle new page            | `context.waitForEvent('page')` |
| Get all open tabs          | `context.pages()`              |
| Close tab                  | `page.close()`                 |
| Create independent session | `browser.newContext()`         |
| Close context              | `context.close()`              |
| Switch between tabs        | Use the respective Page object |

### **Most important code pattern to remember**

```typescript
const [newTab] = await Promise.all([
  page.waitForEvent('popup'),
  page.getByRole('link', { name: 'Open product' }).click(),
]);

await newTab.waitForLoadState();

await expect(newTab).toHaveURL(/product/);
```

This pattern is particularly important for SDET interviews.

## **Part 7 – Day 1 assessment**

**Test your understanding**

0/5 answered

**1. Which method creates a new tab in an existing browser context?**

browser.newContext()

context.newPage()

page.newPage()

**2. Which event should you use to capture a popup opened by a particular page?**

page

popup

load

**3. Which method returns all currently open pages in a context?**

context.pages()

browser.pages()

page.tabs()

**4. How do you simulate two independent users?**

Two pages in one context

Two independent browser contexts

Two locators

**5. What is the recommended way to wait for a popup while clicking a link?**

Click first, then wait

Use Promise.all with the event listener and click

Use waitForTimeout

Submit answers

## **Completion checklist**

- Understand Browser, Context and Page.
- Create multiple tabs using `context.newPage()`.
- Understand popup handling.
- Use `page.waitForEvent('popup')`.
- Use `context.waitForEvent('page')`.
- Retrieve all open tabs using `context.pages()`.
- Close individual pages.
- Create independent browser contexts.
- Automate a two-user session scenario.

## **Week 7 progress**

**Advanced Playwright UI**

# **1/7**

Day 1 – Multiple tabs, popups and contexts

Day 2 – Frames and iframe handling

Day 3 – Dialogs, alerts, dropdowns and calendars

Day 4 – Uploads, downloads and file chooser

Day 5 – Network requests, responses and route interception

Day 6 – Cookies, storage and authentication

Day 7 – Complete product purchase assessment

**Next lesson – Week 7 Day 2:** Frames and iframe handling – learn how to identify frames, switch into iframes using Playwright frame locators, and automate iframe interactions.
