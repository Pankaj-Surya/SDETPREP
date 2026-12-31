# **Week 11 – Day 5: PUT, PATCH, DELETE and CRUD API Automation**

**Today's goal:** Learn how to update and delete API resources using Playwright and automate complete CRUD operations.

## **1. What is CRUD?**

**Definition:** CRUD represents the four basic operations performed on data in an application.

| Operation | Meaning              | HTTP method | E-commerce example   |
| --------- | -------------------- | ----------- | -------------------- |
| Create    | Create new data      | POST        | Add a product        |
| Read      | Retrieve data        | GET         | Get product details  |
| Update    | Update existing data | PUT / PATCH | Update product price |
| Delete    | Remove data          | DELETE      | Delete a product     |

## **2. PUT method**

**Definition:** PUT is used to update an existing resource, generally by sending its complete representation.

**Example:** Update all product details.

```typescript
test('Update product using PUT', async ({ request }) => {
  const response = await request.put('/api/products/101', {
    data: {
      name: 'Gaming Laptop',
      price: 75000,
      quantity: 10
    }
  });

  expect(response.status()).toBe(200);
});
```

## **3. PATCH method**

**Definition:** PATCH is used to update only specific fields of an existing resource.

**Example:** Update only the product price.

```typescript
test('Update product price using PATCH', async ({ request }) => {
  const response = await request.patch('/api/products/101', {
    data: {
      price: 80000
    }
  });

  expect(response.status()).toBe(200);
});
```

**PUT vs PATCH**

| PUT                                            | PATCH                      |
| ---------------------------------------------- | -------------------------- |
| Generally replaces the resource representation | Updates selected fields    |
| Sends complete resource data                   | Sends only changed fields  |
| Example: Update all product details            | Example: Update only price |

*Note: Exact update behaviour depends on the API contract.*

## **4. DELETE method**

**Definition:** DELETE is used to remove an existing resource from the server.

**Example:** Delete a product.

```typescript
test('Delete product', async ({ request }) => {
  const response = await request.delete('/api/products/101');

  expect(response.status()).toBe(204);
});
```

`204 No Content` means the request succeeded and the server returned no response body. Some APIs return `200` instead.

## **5. What is CRUD API testing?**

**Definition:** CRUD API testing validates whether an API can correctly create, read, update and delete data.

**Example:** For an e-commerce product:

1. Create a product using POST.
2. Retrieve the product using GET.
3. Update its price using PATCH.
4. Delete the product using DELETE.

## **6. Complete CRUD automation using Playwright**

The following example performs all four operations on one product.

```typescript
import { test, expect } from '@playwright/test';

test('Complete Product CRUD API', async ({ request }) => {

  // 1. CREATE product
  const createResponse = await request.post('/api/products', {
    data: {
      name: 'Laptop',
      price: 50000,
      quantity: 5
    }
  });

  expect(createResponse.status()).toBe(201);

  const createdProduct = await createResponse.json();
  const productId = createdProduct.id;

  // 2. READ product
  const getResponse = await request.get(
    `/api/products/${productId}`
  );

  expect(getResponse.status()).toBe(200);

  const product = await getResponse.json();
  expect(product.name).toBe('Laptop');

  // 3. UPDATE product
  const updateResponse = await request.patch(
    `/api/products/${productId}`,
    {
      data: {
        price: 60000
      }
    }
  );

  expect(updateResponse.status()).toBe(200);

  const updatedProduct = await updateResponse.json();
  expect(updatedProduct.price).toBe(60000);

  // 4. DELETE product
  const deleteResponse = await request.delete(
    `/api/products/${productId}`
  );

  expect(deleteResponse.status()).toBe(204);
});
```

*Note: This assumes the API returns the created product's `id`, returns updated product data, and uses the stated status codes. Adjust assertions to match the actual API contract.*

## **7. Important API testing scenarios**

| Operation        | What should an SDET validate?           |
| ---------------- | --------------------------------------- |
| POST             | Product is created with correct details |
| GET              | Correct product details are returned    |
| PUT              | All intended product fields are updated |
| PATCH            | Only selected fields are updated        |
| DELETE           | Product is deleted successfully         |
| GET after DELETE | Deleted product is no longer available  |
| Invalid ID       | API returns the expected error          |
| Missing fields   | API validates required fields           |

## **8. Interview questions and answers**

**Q1. What is CRUD?**

CRUD stands for Create, Read, Update and Delete. These are the four basic operations used to manage application data.

**Q2. What is the difference between PUT and PATCH?**

PUT generally replaces the complete resource representation, whereas PATCH updates selected fields.

**Q3. How do you automate CRUD APIs in Playwright?**

I use `request.post()`, `request.get()`, `request.put()` or `request.patch()`, and `request.delete()`. I validate status codes and response data after each operation.

**Q4. Why should we perform GET after DELETE?**

To verify that the deleted resource is no longer available.

**Q5. What is the difference between POST and PUT?**

POST commonly creates a resource, whereas PUT generally replaces or updates a resource at a known URI.

## **9. Quick revision**

| Method | Purpose         | Playwright         |
| ------ | --------------- | ------------------ |
| POST   | Create          | `request.post()`   |
| GET    | Read            | `request.get()`    |
| PUT    | Complete update | `request.put()`    |
| PATCH  | Partial update  | `request.patch()`  |
| DELETE | Delete          | `request.delete()` |

**Today's key takeaway:** CRUD API automation verifies the complete data lifecycle, from creating a resource to retrieving, updating and deleting it.

**Next lesson: Week 11 Day 6 – Response Validation, JSON Schema and Negative Testing.**
