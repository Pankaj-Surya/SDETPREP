# **Week 7 – Day 6: Cookies, localStorage, sessionStorage and Authentication**



40 min Theory + Practical

20 min Coding + Revision



**Goal:** Understand browser storage, authentication mechanisms and how to save and reuse login state in Playwright.

This is a very important SDET topic because most real-world applications require authentication. We should avoid repeating the login process unnecessarily in every test.

By the end of this lesson, you will know how to:

- Understand cookies, localStorage and sessionStorage.
- Read, add and clear cookies using Playwright.
- Work with browser storage.
- Understand authentication tokens.
- Save authenticated browser state.
- Reuse login state across tests.
- Handle multiple users with separate authentication states.

# **1. Understanding Browser Storage**

When a user logs into an application, the browser needs to maintain information about the user's authentication.

For example, consider an e-commerce application.

```plaintext
User enters email and password
             |
             v
      Login API request
             |
             v
       Backend validates
             |
             v
       Login successful
             |
             v
  Browser receives authentication
             |
             v
       User visits dashboard
```

The browser may maintain authentication information using:

1. Cookies
2. localStorage
3. sessionStorage

[Cookies vs LocalStorage Vs SessionStorage - DEV Community](https://images.openai.com/static-rsc-4/rRM9RlRaf1NcSmf5t0ed6U6DnEnA6yNbYgUnwVU2MpsqYbk4Zhrvdm7QNAk2M2Lqoz-2vSVDEkp4uJznR4hrk-Rm5-Foaz_BZzAG4XcN1vjJPjRIBvXURqQfilIAv6ZZdliJ-L541w2OAh5HBxAitBGxwNSvOgtH1ddA8dHPr3w?purpose=inline)

[dev.to](https://dev.to/gaurbprajapati/cookies-vs-localstorage-vs-sessionstorage-4p6l?utm_source=chatgpt.com)

## **2. Cookies**

A cookie is a small piece of data stored by the browser.

Cookies are commonly used for:

- User authentication.
- Session management.
- Remembering user preferences.
- Tracking and analytics.

Example cookie:

```plaintext
sessionId = abc123xyz
```

When a browser makes a request to a matching website, the browser can automatically send applicable cookies with that request.

### **How cookies work**

```plaintext
       User logs in
            |
            v
      Backend validates
            |
            v
   Server sends Set-Cookie
            |
            v
     Browser stores cookie
            |
            v
    User requests dashboard
            |
            v
    Browser sends Cookie
            |
            v
    Server validates session
            |
            v
     Dashboard is returned
```

### **Important cookie attributes**

| Attribute  | Purpose                             |
| ---------- | ----------------------------------- |
| `name`     | Cookie name                         |
| `value`    | Cookie value                        |
| `domain`   | Domain associated with cookie       |
| `path`     | URL path scope                      |
| `expires`  | Expiration timestamp                |
| `httpOnly` | Prevents JavaScript access          |
| `secure`   | Sends cookie over HTTPS             |
| `sameSite` | Controls cross-site cookie behavior |

### **What is an HttpOnly cookie?**

An HttpOnly cookie cannot be accessed using JavaScript through `document.cookie`.

However, Playwright can inspect cookies through the browser context API.

This is useful when authentication is implemented using secure session cookies.

# **3. Handling Cookies in Playwright**

Playwright provides cookie methods through `browserContext`.

Remember:

```plaintext
Browser
   |
   v
Browser Context
   |
   v
Page
```

Cookies belong to the browser context, not an individual page.

### **3.1 Get all cookies**

```typescript
import { test, expect } from '@playwright/test';

test('Get browser cookies', async ({ page, context }) => {

  await page.goto('https://example.com');

  const cookies = await context.cookies();

  console.log(cookies);

});
```

`context.cookies()` returns cookies available to the context.

### **3.2 Get cookies for a specific URL**

```typescript
const cookies = await context.cookies([
  'https://example.com'
]);

console.log(cookies);
```

### **3.3 Add a cookie**

```typescript
test('Add browser cookie', async ({ page, context }) => {

  await page.goto('https://example.com');

  await context.addCookies([
    {
      name: 'sessionId',
      value: 'test-session-123',
      domain: 'example.com',
      path: '/',
      httpOnly: true,
      secure: true,
      sameSite: 'Lax'
    }
  ]);

  const cookies = await context.cookies();

  expect(
    cookies.some(cookie => cookie.name === 'sessionId')
  ).toBeTruthy();

});
```

**Important:** The cookie domain, path and security attributes must match the application's requirements. Use test-only values; never hardcode production authentication tokens in test code.

### **3.4 Delete cookies**

```typescript
await context.clearCookies();
```

This clears cookies in the current browser context.

You can also delete selected cookies:

```typescript
await context.clearCookies({
  name: 'sessionId'
});
```

### **Interview point**

`context.cookies()`, `context.addCookies()` and `context.clearCookies()` are useful when testing applications that use cookie-based authentication.

# **4. localStorage**

`localStorage` is browser storage used to save key-value data.

Example:

```javascript
localStorage.setItem('username', 'testuser');

localStorage.setItem('theme', 'dark');
```

Read data:

```javascript
const username = localStorage.getItem('username');
```

Remove data:

```javascript
localStorage.removeItem('username');
```

Clear all data:

```javascript
localStorage.clear();
```

### **Characteristics of localStorage**

- Data persists across browser page reloads.
- Data normally remains available after closing and reopening the browser.
- Data is associated with an origin (scheme, host and port).
- It is accessible through JavaScript, unlike HttpOnly cookies.
- It is not automatically sent with HTTP requests.

### **How to access localStorage in Playwright**

Playwright allows JavaScript execution in the browser using `page.evaluate()`.

Read a value:

```typescript
const username = await page.evaluate(() => {
  return localStorage.getItem('username');
});

console.log(username);
```

Set a value:

```typescript
await page.evaluate(() => {
  localStorage.setItem('username', 'testuser');
});
```

Remove a value:

```typescript
await page.evaluate(() => {
  localStorage.removeItem('username');
});
```

Clear localStorage:

```typescript
await page.evaluate(() => {
  localStorage.clear();
});
```

**Important:** `localStorage` is origin-specific. Navigate to the correct origin before reading or writing it.

# **5. sessionStorage**

`sessionStorage` is another browser storage mechanism.

Example:

```javascript
sessionStorage.setItem('cartId', 'CART101');

const cartId = sessionStorage.getItem('cartId');
```

Remove:

```javascript
sessionStorage.removeItem('cartId');
```

Clear:

```javascript
sessionStorage.clear();
```

### **Characteristics of sessionStorage**

- Data is associated with a particular origin and page session.
- It survives page reloads.
- It is generally cleared when the relevant tab or page session ends.
- Separate tabs generally have separate sessionStorage areas.
- It is not automatically sent with HTTP requests.

### **Access sessionStorage in Playwright**

```typescript
const cartId = await page.evaluate(() => {
  return sessionStorage.getItem('cartId');
});

console.log(cartId);
```

Set a value:

```typescript
await page.evaluate(() => {
  sessionStorage.setItem('cartId', 'CART101');
});
```

# **6. Difference Between Cookies, localStorage and sessionStorage**

This is a frequently asked interview question.

| Feature                      | Cookies                 | localStorage                       | sessionStorage     |
| ---------------------------- | ----------------------- | ---------------------------------- | ------------------ |
| Storage location             | Browser                 | Browser                            | Browser            |
| Data format                  | Name-value pairs        | Key-value strings                  | Key-value strings  |
| Expiration                   | Configurable            | Generally persistent until cleared | Page session       |
| Automatically sent to server | Yes, when applicable    | No                                 | No                 |
| JavaScript access            | Depends on HttpOnly     | Yes                                | Yes                |
| Typical usage                | Sessions/authentication | Preferences, app data              | Temporary tab data |
| Playwright API               | `context.cookies()`     | `page.evaluate()`                  | `page.evaluate()`  |

### **Easy way to remember**

```plaintext
Cookies
   |
   +---- Can be sent automatically with requests
   |
localStorage
   |
   +---- Persists across browser sessions
   |
sessionStorage
   |
   +---- Scoped to a page session
```

**SDET interview answer:**

Cookies are commonly used for session management and can be sent automatically with HTTP requests. localStorage persists data across browser sessions, whereas sessionStorage stores data for a particular page session. Both Web Storage APIs are accessed through JavaScript and are not automatically sent with HTTP requests.

# **7. Understanding Authentication in Web Applications**

Let's understand a typical login process.

Suppose a user logs into an e-commerce application.

**Step 1:** User enters credentials.

```plaintext
Email: user@test.com
Password: ********
```

**Step 2:** Browser sends login request.

```http
POST /api/login
```

**Step 3:** Backend validates credentials.

**Step 4:** Backend returns authentication information.

Depending on the application's architecture, this might be:

- A session cookie.
- An access token.
- An access token and refresh token.
- Other authentication credentials.

**Step 5:** Browser accesses protected pages.

```plaintext
Login
  |
  v
Backend validates credentials
  |
  v
Authentication established
  |
  v
Browser stores authentication state
  |
  v
User accesses protected dashboard
```

### **Common authentication approaches**

| Approach                   | Description                                                        |
| -------------------------- | ------------------------------------------------------------------ |
| Session-based              | Server maintains session; browser holds session identifier         |
| Token-based                | Client sends an access token to authenticate requests              |
| JWT-based                  | A common token format that can carry claims                        |
| OAuth 2.0 / OpenID Connect | Protocols/frameworks used for delegated authorization and identity |

**Important:** JWT is a token format, not an authentication protocol by itself. Also, applications can store tokens in different places; do not assume every token is in localStorage.

# **8. What Is&#x20;**`storageState()`**&#x20;in Playwright?**

Now we reach the most important practical concept of today's lesson.

Imagine you have 50 test cases.

Every test needs an authenticated user.

Without reusing authentication:

```plaintext
Test 1 -> Login -> Test
Test 2 -> Login -> Test
Test 3 -> Login -> Test
Test 4 -> Login -> Test
...
Test 50 -> Login -> Test
```

This creates unnecessary execution time and repeated login operations.

Playwright provides `storageState()` to save and reuse browser authentication state.

It can save:

- Cookies.
- localStorage for the relevant origins.
- IndexedDB when explicitly requested.

It does not save sessionStorage by default.

### **How storageState works**

```plaintext
          Login once
              |
              v
       Authenticated browser
              |
              v
      Save storageState.json
              |
              v
       Reuse saved state
              |
        +-----+-----+
        |     |     |
        v     v     v
      Test1 Test2 Test3
        |     |     |
        v     v     v
     Logged-in Logged-in Logged-in
```

Important interview concept

# **9. Save Authentication State**

Let's use an example e-commerce login page.

We want to:

1. Open the login page.
2. Enter credentials.
3. Log in.
4. Save authentication state.

### **Step 1: Create&#x20;**`auth.setup.ts`

Suggested project structure:

```plaintext
playwright-project/
│
├── tests/
│   ├── auth.setup.ts
│   ├── dashboard.spec.ts
│   └── orders.spec.ts
│
├── playwright/.auth/
│
├── playwright.config.ts
└── package.json
```

### **Step 2: Write login setup**

```typescript
import { test as setup, expect } from '@playwright/test';
import path from 'node:path';

const authFile = path.join(
  process.cwd(),
  'playwright',
  '.auth',
  'user.json'
);

setup('Authenticate user', async ({ page }) => {

  await page.goto('/login');

  await page.getByLabel('Email').fill(
    process.env.E2E_USER_EMAIL!
  );

  await page.getByLabel('Password').fill(
    process.env.E2E_USER_PASSWORD!
  );

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await expect(
    page.getByRole('heading', { name: 'Dashboard' })
  ).toBeVisible();

  await page.context().storageState({
    path: authFile
  });

});
```

### **Understand the code**

| Code             | Purpose                              |
| ---------------- | ------------------------------------ |
| `setup`          | Creates an authentication setup test |
| `authFile`       | Path to saved authentication state   |
| `page.goto()`    | Opens login page                     |
| `fill()`         | Enters credentials                   |
| `click()`        | Performs login                       |
| `expect()`       | Verifies successful login            |
| `storageState()` | Saves browser authentication state   |

**Important:** Create the `playwright/.auth` directory before saving the state file. Also configure credentials through environment variables or a secure secrets manager.

# **10. Reuse Authentication State**

Now suppose we want to run dashboard and orders tests without logging in again.

In `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({

  testDir: './tests',

  projects: [

    {
      name: 'setup',
      testMatch: /auth\.setup\.ts/
    },

    {
      name: 'chromium',
      use: {
        browserName: 'chromium',
        storageState: 'playwright/.auth/user.json'
      },
      dependencies: ['setup'],
      testIgnore: /auth\.setup\.ts/
    }

  ]

});
```

### **Dashboard test**

```typescript
import { test, expect } from '@playwright/test';

test('Open authenticated dashboard', async ({ page }) => {

  await page.goto('/dashboard');

  await expect(
    page.getByRole('heading', { name: 'Dashboard' })
  ).toBeVisible();

});
```

### **Orders test**

```typescript
import { test, expect } from '@playwright/test';

test('Open order history', async ({ page }) => {

  await page.goto('/orders');

  await expect(
    page.getByRole('heading', { name: 'My Orders' })
  ).toBeVisible();

});
```

Both tests reuse the saved authentication state.

**Important:** Each Playwright test still gets its own isolated context by default. The saved state initializes that new context with the authentication data.

# **11. Important Security Practice: Protect Authentication Files**

The saved state file may contain sensitive cookies and tokens.

For example:

```json
{
  "cookies": [
    {
      "name": "sessionId",
      "value": "sensitive-session-value"
    }
  ],
  "origins": []
}
```

Never commit real authentication state to Git.

Add this to `.gitignore`:

```gitignore
playwright/.auth/
```

Also:

- Use dedicated test accounts.
- Never use production credentials in automation.
- Avoid printing tokens and cookies in logs.
- Keep credentials in environment variables or a secrets manager.
- Refresh authentication state when it expires.

# **12. Handle sessionStorage with Playwright**

A common interview question:

**Does Playwright's&#x20;**`storageState()`**&#x20;save sessionStorage?**

No. By default, `storageState()` saves cookies, localStorage and optionally IndexedDB, but not sessionStorage.

If your application stores authentication data in sessionStorage, you need an additional approach.

One option is to initialize sessionStorage using `addInitScript()`.

Example:

```typescript
import { test, expect } from '@playwright/test';

test('Initialize session storage', async ({ page }) => {

  await page.addInitScript(() => {

    sessionStorage.setItem(
      'userRole',
      'customer'
    );

  });

  await page.goto('/dashboard');

  const role = await page.evaluate(() => {
    return sessionStorage.getItem('userRole');
  });

  expect(role).toBe('customer');

});
```

### **Why use&#x20;**`addInitScript()`**?**

It executes the supplied script when a document is created, before the page's own scripts execute.

This is useful when the application reads sessionStorage during startup.

**Important:** This example initializes test data; it does not establish a valid authenticated session unless the application specifically trusts that value. Prefer real authentication setup for security-sensitive flows.

# **13. Multiple Users and Authentication States**

Real-world applications often have different user roles.

For example:

- Customer
- Admin
- Seller

Each user may have different permissions.

We can save separate authentication states.

```plaintext
playwright/.auth/
│
├── customer.json
├── admin.json
└── seller.json
```

### **Example: Admin authentication**

```typescript
await page.context().storageState({
  path: 'playwright/.auth/admin.json'
});
```

### **Example: Customer authentication**

```typescript
await page.context().storageState({
  path: 'playwright/.auth/customer.json'
});
```

Use the appropriate saved state when creating a browser context.

```typescript
const adminContext = await browser.newContext({
  storageState: 'playwright/.auth/admin.json'
});

const customerContext = await browser.newContext({
  storageState: 'playwright/.auth/customer.json'
});
```

Now we can test role-based access.

### **Example scenario**

| User     | Expected access           |
| -------- | ------------------------- |
| Customer | View products and orders  |
| Admin    | Manage products and users |
| Seller   | Manage own products       |

**SDET scenario:** Verify that a customer cannot access the admin dashboard even when manually navigating to its URL.

# **14. Complete Practical Assignment: Reuse Login State**

### **Requirement**

Automate the following workflow:

1. Log in as a customer.
2. Save authentication state.
3. Open the dashboard without logging in again.
4. Open order history.
5. Verify the customer is authenticated.
6. Verify the user can access orders.

### **Solution**

**File 1:&#x20;**`auth.setup.ts`

```typescript
import { test as setup, expect } from '@playwright/test';
import path from 'node:path';
import fs from 'node:fs';

const authDir = path.join(
  process.cwd(),
  'playwright',
  '.auth'
);

const authFile = path.join(authDir, 'customer.json');

setup('Customer login setup', async ({ page }) => {

  fs.mkdirSync(authDir, { recursive: true });

  await page.goto('/login');

  await page.getByLabel('Email').fill(
    process.env.E2E_USER_EMAIL!
  );

  await page.getByLabel('Password').fill(
    process.env.E2E_USER_PASSWORD!
  );

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await expect(page).toHaveURL(/dashboard/);

  await page.context().storageState({
    path: authFile
  });

});
```

**File 2:&#x20;**`customer.spec.ts`

```typescript
import { test, expect } from '@playwright/test';

test('Customer can access dashboard', async ({ page }) => {

  await page.goto('/dashboard');

  await expect(
    page.getByRole('heading', { name: 'Dashboard' })
  ).toBeVisible();

});

test('Customer can access order history', async ({ page }) => {

  await page.goto('/orders');

  await expect(
    page.getByRole('heading', { name: 'My Orders' })
  ).toBeVisible();

});
```

**File 3:&#x20;**`playwright.config.ts`

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({

  testDir: './tests',

  use: {
    baseURL: 'https://your-test-application.com'
  },

  projects: [

    {
      name: 'setup',
      testMatch: /auth\.setup\.ts/
    },

    {
      name: 'chromium',
      use: {
        browserName: 'chromium',
        storageState: 'playwright/.auth/customer.json'
      },
      dependencies: ['setup'],
      testIgnore: /auth\.setup\.ts/
    }

  ]

});
```

Replace the example base URL and credentials with your application's test environment values.

### **Execution**

```bash
npx playwright test
```

### **Expected execution flow**

```plaintext
        Start Test Execution
                |
                v
         Run Auth Setup
                |
                v
          Login Customer
                |
                v
       Verify Login Success
                |
                v
        Save Storage State
                |
                v
        Run Dashboard Test
                |
                v
        Run Orders Test
                |
                v
        Both Tests Reuse
        Authentication State
                |
                v
           Test Complete
```

# **15. Common Mistakes to Avoid**

| Mistake                                                   | Correct approach                                    |
| --------------------------------------------------------- | --------------------------------------------------- |
| Logging in separately in every test                       | Reuse saved storage state when appropriate          |
| Assuming sessionStorage is saved                          | Handle it separately                                |
| Saving state before login completes                       | Verify successful login first                       |
| Committing auth JSON files                                | Add auth directory to `.gitignore`                  |
| Reusing expired authentication                            | Refresh setup state                                 |
| Sharing one mutable context between tests                 | Use isolated contexts                               |
| Assuming localStorage is sent automatically to the server | Only cookies are automatically sent when applicable |
| Using storage state to bypass actual login testing        | Keep separate login-flow tests                      |

# **16. Interview Questions and Answers**

**Q1. What is the difference between cookies, localStorage and sessionStorage?**

Cookies can be automatically sent with applicable HTTP requests and are commonly used for authentication. localStorage persists across browser sessions, while sessionStorage is generally limited to a particular page session.

**Q2. What is storageState in Playwright?**

`storageState()` saves browser authentication-related state, including cookies and localStorage for relevant origins. It allows us to reuse authentication across tests without repeating the login process.

**Q3. Does storageState save sessionStorage?**

No. Playwright does not save sessionStorage by default. We can initialize it separately using `addInitScript()` or another suitable setup mechanism.

**Q4. What is the benefit of reusing authentication state?**

It reduces repeated login operations, improves execution efficiency and makes tests easier to maintain.

**Q5. How do you handle multiple user roles?**

I create separate authentication states for each user role, such as customer, admin and seller. Then I use the relevant state in separate browser contexts or Playwright projects.

**Q6. How do you handle HttpOnly cookies?**

I can use Playwright's browser context cookie APIs, such as `context.cookies()`, to inspect them. Although JavaScript cannot read HttpOnly cookies, Playwright's browser context API can.

**Q7. Why should authentication state files not be committed to Git?**

They may contain session cookies or authentication tokens. If exposed, someone could potentially use them to access the test account.

**Q8. How would you test role-based access control?**

I would authenticate different user roles separately, verify that each role can access permitted pages and confirm that unauthorized roles are denied access.

**Q9. Does every test share the same browser context when using storageState?**

No. Playwright Test normally creates an isolated context for each test. The saved storage state is used to initialize those contexts.

**Q10. Should we remove login tests when using storageState?**

No. We should retain dedicated tests for login functionality. Storage state is an optimization for tests that need an already authenticated user.

# **17. Quick Revision Notes**

| Concept                      | Playwright API           |
| ---------------------------- | ------------------------ |
| Get cookies                  | `context.cookies()`      |
| Add cookies                  | `context.addCookies()`   |
| Clear cookies                | `context.clearCookies()` |
| Read localStorage            | `page.evaluate()`        |
| Set localStorage             | `page.evaluate()`        |
| Read sessionStorage          | `page.evaluate()`        |
| Set sessionStorage           | `page.evaluate()`        |
| Save authentication          | `context.storageState()` |
| Reuse authentication         | `use.storageState`       |
| Initialize sessionStorage    | `page.addInitScript()`   |
| Create separate user context | `browser.newContext()`   |

## **18. Day 6 Assessment**

Test your understanding.

**5-question quiz**

0/5 answered

**1. Which Playwright API is used to get browser cookies?**

page.evaluate()

context.cookies()

page.route()

**2. Which storage mechanism is automatically sent with applicable HTTP requests?**

localStorage

sessionStorage

Cookies

**3. Does storageState save sessionStorage by default?**

Yes

No

Only in Firefox

**4. Which method saves authentication state?**

context.storageState()

context.clearCookies()

page.reload()

**5. Why should authentication state files be added to .gitignore?**

They make tests slow

They may contain sensitive authentication information

They contain browser screenshots

Submit answers

## **19. Practical Completion Checklist**

**Day 6 progress**

## **0/9**

I understand cookies and their attributes.

I can read, add and clear cookies.

I can read and write localStorage.

I can read and write sessionStorage.

I understand session-based and token-based authentication.

I can save authentication using storageState().

I can reuse authentication across tests.

I understand how to maintain separate authentication states for different users.

I know how to protect authentication state files.

## **Week 7 Progress**

| Day   | Topic                                              | Status    |
| ----- | -------------------------------------------------- | --------- |
| Day 1 | Multiple Tabs, Popups and Browser Contexts         | Completed |
| Day 2 | Frames and iframe Handling                         | Completed |
| Day 3 | Dialogs, Alerts, Dropdowns and Calendars           | Completed |
| Day 4 | Uploads, Downloads and File Chooser                | Completed |
| Day 5 | Network Requests, Responses and Route Interception | Completed |
| Day 6 | Cookies, Storage and Authentication                | Completed |
| Day 7 | Assessment: Complete Product Purchase Workflow     | Next      |

**Today's key interview takeaway:** `storageState()` is one of the most useful Playwright features for authentication reuse. Understand what it saves, how to reuse it, how to isolate user roles and how to protect sensitive authentication files.

**Next lesson – Week 7 Day 7:** Weekly Assessment – Automate a Complete Product Purchase Workflow and Debug a Failing Test.
