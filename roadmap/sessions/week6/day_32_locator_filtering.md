# **Week 6 Day 3 – CSS, XPath, Locator Chaining and Filtering**

**Today's topics:** CSS selectors, XPath selectors, locator chaining and filtering\
**Practical:** Automate dynamic e-commerce product search.

**Learning objective:** Learn to identify complex web elements when simple locators such as `getByRole()` or `getByText()` are not sufficient.

## **1. Today's learning plan**

| Time        | Topic                                               |
| ----------- | --------------------------------------------------- |
| 11:00–11:10 | CSS selectors and XPath                             |
| 11:10–11:25 | Practical: dynamic product search                   |
| 11:25–11:40 | Locator chaining, filtering and interview scenarios |
| 11:40–12:00 | Coding and revision                                 |

# **Part 1 – Theory**

## **2. What are CSS selectors?**

CSS selectors are patterns used to identify HTML elements based on their attributes, IDs, classes, relationships and other properties.

Consider this e-commerce product card:

```html
<div class="product-card" id="product-101">
  <h2 class="product-name">iPhone 17</h2>
  <p class="price">₹79999</p>
  <button class="add-to-cart">
    Add to Cart
  </button>
</div>
```

We can identify its elements using CSS selectors.

### **2.1 Common CSS selectors**

| Selector         | Meaning                | Example                |
| ---------------- | ---------------------- | ---------------------- |
| `#id`            | Element by ID          | `#product-101`         |
| `.class`         | Element by class       | `.product-card`        |
| `tag`            | Element by tag         | `button`               |
| `[attribute]`    | Element with attribute | `[type="email"]`       |
| `tag.class`      | Tag with class         | `button.add-to-cart`   |
| `parent child`   | Descendant element     | `.product-card button` |
| `parent > child` | Direct child           | `.product-card > h2`   |

### **Example 1: Locate using ID**

```typescript
const product = page.locator('#product-101');
```

This finds the element with ID `product-101`.

### **Example 2: Locate using class**

```typescript
const productCards = page.locator('.product-card');
```

This finds elements with the class `product-card`.

### **Example 3: Locate using tag**

```typescript
const buttons = page.locator('button');
```

This finds all button elements matching the selector.

### **Example 4: Locate using attributes**

```typescript
const email = page.locator('input[type="email"]');
```

This identifies an email input field.

### **Example 5: Locate nested elements**

```typescript
const addToCart = page.locator(
  '.product-card button.add-to-cart'
);
```

This identifies an Add to Cart button inside a product card.

**Interview definition:**

CSS selectors identify HTML elements using their IDs, classes, attributes, tags and relationships.

## **3. What is XPath?**

XPath stands for XML Path Language.

It is used to navigate through an HTML or XML document and identify elements based on their structure, attributes and text.

Example HTML:

```html
<div class="product-card">
  <h2>iPhone 17</h2>
  <p>₹79999</p>
  <button>Add to Cart</button>
</div>
```

### **3.1 Common XPath expressions**

| XPath                                     | Meaning                                 |
| ----------------------------------------- | --------------------------------------- |
| `//button`                                | All button elements                     |
| `//input`                                 | All input elements                      |
| `//*[@id='email']`                        | Element with email ID                   |
| `//*[@class='product-card']`              | Element with exact class value          |
| `//button[text()='Add to Cart']`          | Button with matching text               |
| `//div[@class='product-card']//button`    | Button inside product card              |
| `//input[contains(@placeholder,'Email')]` | Input with placeholder containing Email |
| `//h2[contains(text(),'iPhone')]`         | Heading containing iPhone               |

### **3.2 XPath practical examples**

Find the Add to Cart button:

```typescript
page.locator("//button[text()='Add to Cart']");
```

Find an input using its placeholder:

```typescript
page.locator("//input[@placeholder='Enter email']");
```

Find a product card containing iPhone:

```typescript
page.locator(
  "//div[@class='product-card'][.//h2[text()='iPhone 17']]"
);
```

### **3.3 Absolute XPath vs Relative XPath**

**Absolute XPath**

Starts from the root of the document.

```xpath
/html/body/div/div[2]/div[1]/button
```

Problems:

- Depends heavily on page structure.
- Breaks when elements are added or moved.
- Difficult to maintain.

**Relative XPath**

Starts by searching for a matching element.

```xpath
//button[text()='Add to Cart']
```

Advantages:

- More flexible.
- Easier to understand.
- Less dependent on the full page hierarchy.



Recommendation

&#x20;Prefer relative XPath over absolute XPath when XPath is genuinely required.



## **4. CSS vs XPath**

This is a common SDET interview question.

| CSS                                                              | XPath                                                |
| ---------------------------------------------------------------- | ---------------------------------------------------- |
| Uses CSS selector syntax                                         | Uses XPath expressions                               |
| Supports IDs, classes and attributes                             | Supports attributes, text and document relationships |
| Good for common element selection                                | Useful for complex DOM relationships                 |
| Does not directly navigate to a parent using standard CSS syntax | Can navigate to parent and ancestor nodes            |
| Generally easier to read for simple selectors                    | Can become complex and difficult to maintain         |

**Example:**

CSS:

```typescript
page.locator('.product-card button');
```

XPath:

```typescript
page.locator('//div[@class="product-card"]//button');
```

### **Which one should I use?**

My preferred order:

1. `getByRole()`, `getByLabel()` and other user-facing locators.
2. CSS selectors for stable IDs, classes and attributes.
3. XPath when complex DOM relationships make it useful.

Do not use XPath everywhere just because it is available.

# **Part 2 – Locator chaining and filtering**

## **5. What is locator chaining?**

Locator chaining means finding an element inside another locator.

Consider this HTML:

```html
<div class="product-card">
  <h2>iPhone 17</h2>
  <p>₹79999</p>
  <button>Add to Cart</button>
</div>

<div class="product-card">
  <h2>Samsung S25</h2>
  <p>₹69999</p>
  <button>Add to Cart</button>
</div>
```

There are two product cards, and both have an Add to Cart button.

If we use:

```typescript
page.getByRole('button', { name: 'Add to Cart' });
```

It matches two buttons.

How do we click the button belonging to iPhone 17?

**Solution: Locator chaining**

```typescript
const iphoneCard = page.locator('.product-card')
  .filter({ hasText: 'iPhone 17' });

await iphoneCard.getByRole('button', {
  name: 'Add to Cart'
}).click();
```

Explanation:

1. Find all product cards.
2. Filter the cards containing iPhone 17.
3. Find the Add to Cart button inside the matching card.
4. Click that button.

### **Visual understanding**

**Product list**

**Product Card 1**\
iPhone 17

₹79,999

Add to Cart

**Product Card 2**\
Samsung S25

₹69,999

Add to Cart

**Filter: hasText('iPhone 17')**

**Matching card: iPhone 17**

Target Add to Cart button

This is extremely useful when automating repeated product cards, tables and shopping carts.

## **6. Important filtering methods**

Playwright provides several useful locator filtering methods.

### **6.1 filter()**

Find elements containing particular text.

```typescript
const iphoneCard = page.locator('.product-card')
  .filter({ hasText: 'iPhone 17' });
```

### **6.2 filter()**

Find elements that contain another matching locator.

```typescript
const iphoneCard = page.locator('.product-card')
  .filter({
    has: page.getByRole('heading', {
      name: 'iPhone 17'
    })
  });
```

This is useful when a card contains multiple elements and you want to identify it through a particular child element.

### **6.3 filter()**

Find elements that do not contain particular text.

```typescript
const availableProducts = page.locator('.product-card')
  .filter({ hasNotText: 'Out of Stock' });
```

### **6.4 filter()**

Find elements that do not contain a matching child locator.

```typescript
const availableProducts = page.locator('.product-card')
  .filter({
    hasNot: page.getByText('Out of Stock')
  });
```

These filters are useful for product availability scenarios.

### **6.5 Combining filters**

```typescript
const availableIphones = page.locator('.product-card')
  .filter({ hasText: 'iPhone' })
  .filter({ hasNotText: 'Out of Stock' });
```

This identifies product cards containing iPhone but not the Out of Stock text.

## **7. Other useful locator methods**

| Method       | Purpose                             | Example                     |
| ------------ | ----------------------------------- | --------------------------- |
| `first()`    | First matching element              | `locator.first()`           |
| `last()`     | Last matching element               | `locator.last()`            |
| `nth(index)` | Element at zero-based index         | `locator.nth(1)`            |
| `count()`    | Number of matching elements         | `await locator.count()`     |
| `filter()`   | Narrow matching elements            | `locator.filter(...)`       |
| `locator()`  | Find a descendant or use a selector | `locator.locator('button')` |

Example:

```typescript
const productCards = page.locator('.product-card');

console.log(await productCards.count());

await productCards.first().click();

await productCards.last().click();

await productCards.nth(1).click();
```

Remember: `nth(1)` means the second element because indexing starts at zero.

**SDET best practice:** Use `first()`, `last()` and `nth()` only when element order is intentional and stable. Prefer filtering by meaningful content.

# **Part 3 – Practical implementation**

## **8. Real-world scenario: Dynamic product search**

Imagine our e-commerce application displays products dynamically.

Requirements:

1. Open the product listing page.
2. Search for iPhone.
3. Find the iPhone product card.
4. Verify its price.
5. Click its Add to Cart button.
6. Verify the cart confirmation.

Sample HTML:

```html
<div class="product-list">

  <div class="product-card">
    <h2>iPhone 17</h2>
    <p class="price">₹79999</p>
    <button>Add to Cart</button>
  </div>

  <div class="product-card">
    <h2>Samsung S25</h2>
    <p class="price">₹69999</p>
    <button>Add to Cart</button>
  </div>

  <div class="product-card">
    <h2>Google Pixel 10</h2>
    <p class="price">₹64999</p>
    <button>Add to Cart</button>
  </div>

</div>
```

### **8.1 Complete Playwright test**

Create:

`tests/product-search.spec.ts`

```typescript
import { test, expect } from '@playwright/test';

test('Search and add iPhone to cart', async ({ page }) => {

  // Step 1: Open application
  await page.goto('https://example.com');

  // Step 2: Search product
  await page.getByPlaceholder('Search products')
    .fill('iPhone');

  await page.getByRole('button', { name: 'Search' })
    .click();

  // Step 3: Find matching product card
  const iphoneCard = page.locator('.product-card')
    .filter({
      has: page.getByRole('heading', {
        name: 'iPhone 17'
      })
    });

  // Step 4: Verify product is visible
  await expect(iphoneCard).toBeVisible();

  // Step 5: Verify price
  await expect(
    iphoneCard.locator('.price')
  ).toHaveText('₹79999');

  // Step 6: Click Add to Cart inside iPhone card
  await iphoneCard.getByRole('button', {
    name: 'Add to Cart'
  }).click();

  // Step 7: Verify confirmation
  await expect(
    page.getByText('Added to cart')
  ).toBeVisible();

});
```

Note: The URL, placeholders, product data and confirmation message are illustrative. Replace them with your application's actual values.

### **8.2 Understand the most important code**

```typescript
const iphoneCard = page.locator('.product-card')
  .filter({
    has: page.getByRole('heading', {
      name: 'iPhone 17'
    })
  });
```

What happens here?

- `.product-card` identifies all product cards.
- `filter()` narrows the cards.
- `has` checks whether a card contains the specified heading.
- The resulting locator identifies the correct product card.

Then:

```typescript
await iphoneCard.getByRole('button', {
  name: 'Add to Cart'
}).click();
```

Playwright searches for the button inside the matching card, not across the entire page.

This is a practical example of locator chaining.

# **Part 4 – More real-world SDET scenarios**

## **9. Scenario 1: Select a product that is in stock**

HTML:

```html
<div class="product-card">
  <h2>iPhone 17</h2>
  <p>In Stock</p>
  <button>Add to Cart</button>
</div>

<div class="product-card">
  <h2>Samsung S25</h2>
  <p>Out of Stock</p>
  <button disabled>Add to Cart</button>
</div>
```

Playwright:

```typescript
const inStockProduct = page.locator('.product-card')
  .filter({ hasText: 'In Stock' })
  .filter({ hasNotText: 'Out of Stock' });

await expect(
  inStockProduct.getByRole('button', { name: 'Add to Cart' })
).toBeEnabled();
```

Why use `hasNotText`?

Because a product card could contain both the words "In Stock" and "Out of Stock" in different parts of its content. Excluding the latter helps avoid an accidental match.

## **10. Scenario 2: Select a particular product by heading**

```typescript
const product = page.locator('.product-card')
  .filter({
    has: page.getByRole('heading', {
      name: 'Samsung S25'
    })
  });

await expect(product).toBeVisible();
```

This is more meaningful than selecting the second product using `nth(1)`.

## **11. Scenario 3: Verify all product cards**

```typescript
const products = page.locator('.product-card');

const count = await products.count();

console.log('Total products:', count);

await expect(products).toHaveCount(3);
```

This verifies that exactly three product cards are displayed.

# **Part 5 – Interview perspective**

## **12. Common interview questions**

**Q1. What is the difference between CSS and XPath?**

CSS uses selectors such as IDs, classes and attributes to identify elements. XPath uses path expressions and supports navigating through DOM relationships, including parent and ancestor relationships.

**Q2. Which is better: CSS or XPath?**

Neither is universally better. I prefer semantic Playwright locators first. For complex DOM relationships, XPath can be useful. CSS is convenient for stable IDs, classes and attributes.

**Q3. What is locator chaining?**

Locator chaining means finding an element inside another locator. For example, I can first identify an iPhone product card and then locate its Add to Cart button within that card.

**Q4. What is the difference between filter() and filter()?**

- `hasText` filters based on text contained in an element.
- `has` filters based on whether an element contains a matching child locator.

**Q5. What is the difference between first(), last() and nth()?**

- `first()` returns the first matching element.
- `last()` returns the last matching element.
- `nth(index)` returns an element at the specified zero-based index.

**Q6. How do you handle multiple Add to Cart buttons?**

I identify the product card using a unique product name or heading and then locate the Add to Cart button inside that card using locator chaining.

**Q7. How do you handle dynamic elements?**

I prefer stable semantic locators, test IDs or attributes and use locator filtering to narrow down matching elements. I avoid brittle absolute XPath and unnecessary positional selectors.

**Q8. What is the difference between locator() and getByRole()?**

`locator()` accepts CSS or XPath selectors and other supported selector syntax. `getByRole()` identifies elements by accessible role and name, making it a semantic, user-oriented locator.

# **Part 6 – Assignments with solutions**

## **Assignment 1: Find a product using CSS**

Requirement:

- Find all product cards.
- Verify that three cards are displayed.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify product cards', async ({ page }) => {

  await page.goto('https://example.com/products');

  const products = page.locator('.product-card');

  await expect(products).toHaveCount(3);

});
```

## **Assignment 2: Find a product using XPath**

Requirement:

- Locate the button whose text is Add to Cart.
- Verify that it is visible.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify Add to Cart button', async ({ page }) => {

  await page.goto('https://example.com/products');

  const button = page.locator(
    "//button[text()='Add to Cart']"
  );

  await expect(button.first()).toBeVisible();

});
```

Here we use `first()` because the page may contain multiple Add to Cart buttons. This assignment checks only the first one; it does not prove that all matching buttons are visible.

## **Assignment 3: Use locator chaining**

Requirement:

- Find the Samsung S25 card.
- Click its Add to Cart button.

**Solution:**

```typescript
import { test } from '@playwright/test';

test('Add Samsung to cart', async ({ page }) => {

  await page.goto('https://example.com/products');

  const samsungCard = page.locator('.product-card')
    .filter({
      has: page.getByRole('heading', {
        name: 'Samsung S25'
      })
    });

  await samsungCard.getByRole('button', {
    name: 'Add to Cart'
  }).click();

});
```

## **Assignment 4: Find only available products**

Requirement:

- Identify products that are not Out of Stock.
- Verify that at least one available product exists.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify available products', async ({ page }) => {

  await page.goto('https://example.com/products');

  const availableProducts = page.locator('.product-card')
    .filter({ hasNotText: 'Out of Stock' });

  expect(await availableProducts.count()).toBeGreaterThan(0);

});
```

## **Assignment 5: Verify the price of a particular product**

Requirement:

- Find iPhone 17.
- Verify its price is ₹79999.

**Solution:**

```typescript
import { test, expect } from '@playwright/test';

test('Verify iPhone price', async ({ page }) => {

  await page.goto('https://example.com/products');

  const iphone = page.locator('.product-card')
    .filter({
      has: page.getByRole('heading', {
        name: 'iPhone 17'
      })
    });

  await expect(
    iphone.locator('.price')
  ).toHaveText('₹79999');

});
```

# **Part 7 – Quick revision notes**

## **13. Locator cheat sheet**

| Requirement           | Playwright code                           |
| --------------------- | ----------------------------------------- |
| Find by ID            | `page.locator('#email')`                  |
| Find by class         | `page.locator('.product-card')`           |
| Find by attribute     | `page.locator('[type="email"]')`          |
| Find by CSS hierarchy | `page.locator('.card button')`            |
| Find by XPath         | `page.locator('//button')`                |
| Filter by text        | `.filter({ hasText: 'iPhone' })`          |
| Filter by child       | `.filter({ has: heading })`               |
| Exclude text          | `.filter({ hasNotText: 'Out of Stock' })` |
| First match           | `.first()`                                |
| Last match            | `.last()`                                 |
| Specific index        | `.nth(1)`                                 |
| Count elements        | `await locator.count()`                   |
| Verify count          | `await expect(locator).toHaveCount(3)`    |

## **14. Important interview takeaways**

1. CSS selectors identify elements using IDs, classes, tags and attributes.
2. XPath identifies elements using DOM paths and relationships.
3. Prefer relative XPath over absolute XPath.
4. Prefer semantic Playwright locators whenever possible.
5. Locator chaining helps identify nested elements.
6. `hasText` filters by contained text.
7. `has` filters by a matching child locator.
8. `hasNotText` excludes elements containing specified text.
9. `first()`, `last()` and `nth()` help select among multiple matches.
10. Use meaningful locators rather than relying unnecessarily on element positions.

## **Part 8 – Knowledge assessment**

**Week 6 Day 3 Quiz**

0/5 answered

**1. Which CSS selector identifies an element with ID email?**

.email

\#email

email

**2. Which XPath selects all buttons?**

//button

/button

\#button

**3. What does filter({ hasText: 'iPhone' }) do?**

Clicks iPhone

Filters elements containing iPhone text

Removes iPhone elements

**4. What does nth(1) select?**

First element

Second element

Third element

**5. How would you click Add to Cart for a specific product card?**

Click the first Add to Cart button on the page

Find the product card, then find its button

Use a fixed sleep

Submit answers

## **Day 3 completion checklist**

- Understand CSS selectors.
- Understand XPath and relative XPath.
- Know the difference between CSS and XPath.
- Understand locator chaining.
- Understand `filter({ hasText })` and `filter({ has })`.
- Know how to use `first()`, `last()` and `nth()`.
- Automate dynamic product search.
- Explain how to handle multiple Add to Cart buttons.

**Next lesson – Week 6 Day 4: Auto-Waiting, Actionability and Assertions**

We'll learn how Playwright waits for elements, checks whether they are ready for interaction, handles dynamic loading and verifies UI behavior without unnecessary hardcoded waits.
