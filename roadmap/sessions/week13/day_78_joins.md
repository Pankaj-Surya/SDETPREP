# **Week 13 – Day 4: SQL Joins – INNER, LEFT, RIGHT and CROSS JOIN**



Week 13 · Day 4

MySQL + Database Testing



**Today's goal:** Learn how to retrieve related data from multiple tables using SQL JOINs. Understand when to use each JOIN and how SDETs use joins for database validation.

We will continue with our e-commerce application.

## **1. Quick revision – Day 1 to Day 3**

| Day   | Topics covered                                  |
| ----- | ----------------------------------------------- |
| Day 1 | Relational DB, tables, Primary Key, Foreign Key |
| Day 2 | SELECT, WHERE, ORDER BY, LIMIT                  |
| Day 3 | INSERT, UPDATE, DELETE, constraints             |
| Day 4 | SQL JOINs                                       |

Today we will connect multiple tables and retrieve combined information.

## **2. Why do we need SQL JOINs?**

Imagine our e-commerce application has two tables.

**customers**

| customer_id | name  | city      |
| ----------- | ----- | --------- |
| 1           | Rahul | Mumbai    |
| 2           | Amit  | Pune      |
| 3           | Priya | Delhi     |
| 4           | Neha  | Bangalore |

**orders**

| order_id | customer_id | amount | status    |
| -------- | ----------- | ------ | --------- |
| 101      | 1           | 2000   | PLACED    |
| 102      | 2           | 3500   | SHIPPED   |
| 103      | 1           | 1500   | DELIVERED |
| 104      | 3           | 5000   | PLACED    |

Suppose the interviewer asks:

"How will you retrieve customer names along with their order amounts?"

The customer name is in the `customers` table, but the order amount is in the `orders` table.

We need to combine these tables.

This is where JOIN comes into the picture.

**Interview definition:**

A SQL JOIN is used to combine records from two or more tables based on a related column between them.

Our relationship:

- `customers.customer_id` → Primary Key
- `orders.customer_id` → Foreign Key

[Databases & Relational Models: The Foundation of SQL - Euron Daily | Euron Community](https://images.openai.com/static-rsc-4/RxDY06seGrsBwu9zX67SB7pksEmzxF6DePiZJk4tOHVJIjzqMwdRmHsRDlLRmmF8RtGinB_G2TcxhAPDXPmQWvpagXpdc_rWvRMOrGzixbP-IVW_YMPKBml1AU5oZNOOgQRFwArEj_Jk1US16GJ7JH7w3J-T7w-Dw8zRAQou1_Q?purpose=inline)

[euron.one](https://euron.one/community/posts/d487d8c2-3823-441d-9ca1-1ba2b24af611?utm_source=chatgpt.com)

# **3. INNER JOIN**

Most commonly used

INNER JOIN returns only the records that have matching values in both tables.

### **Visual understanding**

[INNER JOIN : le type de JOIN le plus important - IONOS](https://images.openai.com/static-rsc-4/30cfv-NXUWQq4nGLcm2-1lO-MFwoseTRGLtSo6Ps0lsu4rjNmykL6oI7sPDRMe9bQkWCkfEsoiIUC6L3XBar9ZZ3zd8kHcdBp6_teqSeDkDc2I4sR7nrUoSH9sl5a8vReNxnNUSh2DMqN7XOGMe4rw6oeMM2uj8fr7N-u_-uVqA?purpose=inline)

[ionos.fr](https://www.ionos.fr/digitalguide/hebergement/aspects-techniques/sql-inner-join/?utm_source=chatgpt.com)

Only the matching portion is returned.

### **Syntax**

```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### **Example**

Retrieve customer names and their order amounts.

```sql
SELECT
    customers.customer_id,
    customers.name,
    orders.order_id,
    orders.amount
FROM customers
INNER JOIN orders
ON customers.customer_id = orders.customer_id;
```

Expected output:

| customer_id | name  | order_id | amount |
| ----------- | ----- | -------- | ------ |
| 1           | Rahul | 101      | 2000   |
| 2           | Amit  | 102      | 3500   |
| 1           | Rahul | 103      | 1500   |
| 3           | Priya | 104      | 5000   |

Notice:

- Rahul appears twice because he has two orders.
- Neha does not appear because she has no orders.
- Only customers having matching orders are returned.

### **Important interview question**

**What happens if one customer has multiple orders?**

INNER JOIN returns multiple rows for that customer, one for each matching order.

### **SDET scenario**

Suppose an API returns an order ID and customer name.

You can use INNER JOIN to verify whether the order belongs to the correct customer.

# **4. LEFT JOIN (LEFT OUTER JOIN)**

LEFT JOIN returns:

1. All records from the left table.
2. Matching records from the right table.
3. NULL for right-table columns when there is no match.

### **Visual understanding**

[Understanding Joins in PostgreSQL | by Megha Muraleedharan | Medium](https://images.openai.com/static-rsc-4/i_xK0zznOGDsw7dQvtQRuXxh4PXBIJCvOoJDxHHzTsvK-wmf-DTUm4J1zBi9KEwZQW59Dt9LhlgTpIegsx_Z1i8KW7EinVFaM85nMKBVbJexET3uiIVBBNtRlE8a3A8Wt4KK3DhKT-UF5IHeX7Obz-78CRSFn1JJLHDPsyqIhSQ?purpose=inline)

[medium.com](https://medium.com/%40megsatish15/understanding-joins-in-postgresql-d246683b0243?utm_source=chatgpt.com)

### **Syntax**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```

### **Example**

Retrieve all customers, including those who have not placed any orders.

```sql
SELECT
    customers.customer_id,
    customers.name,
    orders.order_id,
    orders.amount
FROM customers
LEFT JOIN orders
ON customers.customer_id = orders.customer_id;
```

Expected output:

| customer_id | name  | order_id | amount |
| ----------- | ----- | -------- | ------ |
| 1           | Rahul | 101      | 2000   |
| 1           | Rahul | 103      | 1500   |
| 2           | Amit  | 102      | 3500   |
| 3           | Priya | 104      | 5000   |
| 4           | Neha  | NULL     | NULL   |

Notice Neha appears even though she has not placed an order.

### **Important interview question**

**How do you find customers who have never placed an order?**

This is a very common interview question.

```sql
SELECT
    customers.customer_id,
    customers.name
FROM customers
LEFT JOIN orders
ON customers.customer_id = orders.customer_id
WHERE orders.order_id IS NULL;
```

Expected output:

| customer_id | name |
| ----------- | ---- |
| 4           | Neha |

**SDET scenario:**

Verify that newly registered customers are stored correctly even if they have not placed any orders.

# **5. RIGHT JOIN (RIGHT OUTER JOIN)**

RIGHT JOIN returns:

1. All records from the right table.
2. Matching records from the left table.
3. NULL for left-table columns when there is no match.

### **Visual understanding**

[What Is a PostgreSQL Left Join? And a Right Join? | Tiger Data](https://images.openai.com/static-rsc-4/VVJNo4NUftrV0INcLmRwdOB4Xvc9Dj2phzVHYt9D0h5dW8Lq_0wiWw93nhltJJNr8fSNbHnROOSu88QZH6EYWSNRdYb0ynp5HDHGoeBns8xF0nySe-UQ74IJQE1ZhainUAbYVzb-aT_HospvJ4ekZw-I1gkUMt9FYZ3N9ar1TmU?purpose=inline)

[tigerdata.com](https://www.tigerdata.com/learn/what-is-a-sql-left-join-and-a-sql-right-join?utm_source=chatgpt.com)

### **Syntax**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

### **Example**

```sql
SELECT
    customers.name,
    orders.order_id,
    orders.amount
FROM customers
RIGHT JOIN orders
ON customers.customer_id = orders.customer_id;
```

Expected output:

| name  | order_id | amount |
| ----- | -------- | ------ |
| Rahul | 101      | 2000   |
| Amit  | 102      | 3500   |
| Rahul | 103      | 1500   |
| Priya | 104      | 5000   |

All orders are returned, even if an order has no matching customer record.

Under our enforced foreign key constraint, an orphan order normally cannot exist. But RIGHT JOIN is still useful when working with other data sources or relationships.

**Interview question: Is RIGHT JOIN necessary if we already have LEFT JOIN?**

Not necessarily. We can generally rewrite a RIGHT JOIN as a LEFT JOIN by reversing the order of the tables.

Example:

```sql
SELECT
    customers.name,
    orders.order_id,
    orders.amount
FROM orders
LEFT JOIN customers
ON orders.customer_id = customers.customer_id;
```

This is equivalent to the previous RIGHT JOIN for this query.

# **6. CROSS JOIN**

CROSS JOIN returns every possible combination of rows from two tables.

It is also called a Cartesian product.

### **Example**

Suppose we have two tables.

**colors**

| color |
| ----- |
| Red   |
| Blue  |

**sizes**

| size   |
| ------ |
| Small  |
| Medium |
| Large  |

Query:

```sql
SELECT
    colors.color,
    sizes.size
FROM colors
CROSS JOIN sizes;
```

Expected output:

| color | size   |
| ----- | ------ |
| Red   | Small  |
| Red   | Medium |
| Red   | Large  |
| Blue  | Small  |
| Blue  | Medium |
| Blue  | Large  |

Total combinations:

\\[ 2 \times 3 = 6 \\]

### **Visual understanding**

[New to Google SecOps: Don't You (Forget To Join Me) - Using Cross Joins in Multi-Stage Search | Community](https://images.openai.com/static-rsc-4/nIhQ9i1x-hpTYo1PUj0s1J9hIPsKjih-SyiILcXa0TkRCjbqEAtQxL43pPquxtyj5YeZvISHeuKfb32CjGC7Ew5aeOO39UAxseReO8oLghLtxYGu9L0LnxFWiUPabvNm9cjXLMCqJ6ewctsyZEHEl_w5iSxqwpmbntueZMdJSlM?purpose=inline)

[security.googlecloudcommunity.com](https://security.googlecloudcommunity.com/community-blog-42/new-to-google-secops-don-t-you-forget-to-join-me-using-cross-joins-in-multi-stage-search-7238?utm_source=chatgpt.com)

**Interview definition:**

CROSS JOIN returns the Cartesian product of two tables, producing every possible combination of their rows.

**SDET scenario:**

Suppose an e-commerce application supports multiple product sizes and colors.

CROSS JOIN can help generate combinations for test data preparation.

# **7. Comparison of all four JOINs**

This is one of the most important interview revision tables.

| JOIN       | What it returns                           |
| ---------- | ----------------------------------------- |
| INNER JOIN | Matching records from both tables         |
| LEFT JOIN  | All left records + matching right records |
| RIGHT JOIN | All right records + matching left records |
| CROSS JOIN | Every possible combination                |

[SQL INNER JOIN - Scaler Topics](https://images.openai.com/static-rsc-4/xwmOPvmdy7Y9e_rZWOLrQjLg-NOD92q1tKENuJHGAcOoZ7j4Ow7E58lg2BV8Yjlz4bTug5PvYtBX1O62yzIQXGXXPcO9puJm3SzXMvf4i9PjHVH3dzjoQxhiYA6v9jQJXnLL-POkvALyGkjlCJ7n0bX7qh6Lv6L2irOBkBEs-Qw?purpose=inline)

[Relational databases: types of joins | by Software Sisterz | Medium](https://images.openai.com/static-rsc-4/raR2MBuQAiq_aCX9WXIp5VK8XqgJKOOCWgp3W2D5nkCRjvKmjDszk5Ii-RHZjXKQhcBtqAD_g_5C3zkQt9DcgSxJkpSRv6mFcvL0K1LH9k7Ojim-JqNYsyulNf-5T33CcAmHLOZ7n_dz3Xrw1T2ihLSX5VMcueafNDWqCH97W9o?purpose=inline)

[SQL JOINS (INNER, LEFT, RIGHT, and FULL Join) - Scaler Topics](https://images.openai.com/static-rsc-4/A6cDBw80cx_jOKjypwUQu5utOvpC2TPCGHTWtKxSbjrTlGrkR6N49rjXfcEL2X3rGr5IM37S6Ij83t-rvZeofyS1zIPIiwnVgwM8g9RKWqytIbP0GVBPHXHaUFKXjquxoxsN07lO8bDSaCu0vF9W3PGjoTMxmGX9wYintvPLybo?purpose=inline)

6

### **Easy way to remember**

- INNER = Only matching.
- LEFT = Everything from left.
- RIGHT = Everything from right.
- CROSS = Every combination.

# **8. Practical SQL JOIN exercises**

Let's use our e-commerce database.

### **Exercise 1: Customer names with their orders**

```sql
SELECT
    c.name,
    o.order_id,
    o.order_amount,
    o.order_status
FROM customers c
INNER JOIN orders o
ON c.customer_id = o.customer_id;
```

Here:

- `c` is an alias for customers.
- `o` is an alias for orders.

Aliases make queries shorter and easier to read.

### **Exercise 2: Find all customers, including customers without orders**

```sql
SELECT
    c.customer_id,
    c.name,
    o.order_id
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id;
```

### **Exercise 3: Find customers who have never ordered**

```sql
SELECT
    c.customer_id,
    c.name
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

### **Exercise 4: Find all orders placed by Rahul**

```sql
SELECT
    c.name,
    o.order_id,
    o.order_amount
FROM customers c
INNER JOIN orders o
ON c.customer_id = o.customer_id
WHERE c.name = 'Rahul';
```

### **Exercise 5: Find orders above ₹2,000 with customer details**

```sql
SELECT
    c.name,
    o.order_id,
    o.order_amount
FROM customers c
INNER JOIN orders o
ON c.customer_id = o.customer_id
WHERE o.order_amount > 2000
ORDER BY o.order_amount DESC;
```

# **9. Advanced interview concept: Multiple table JOINs**

Product-based company interviews often ask you to join three or more tables.

Let's consider three tables.

**customers**

`customer_id (PK)`

`name`

**orders**

`order_id (PK)`

`customer_id (FK)`

`order_amount`

**order_items**

`item_id (PK)`

`order_id (FK)`

`product_id (FK)`

`quantity`

Suppose we want:

- Customer name
- Order ID
- Product ID
- Quantity

Query:

```sql
SELECT
    c.name,
    o.order_id,
    oi.product_id,
    oi.quantity
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id
INNER JOIN order_items oi
    ON o.order_id = oi.order_id;
```

This joins three tables using their relationships.

**Interview tip:** Always understand the relationship between tables before writing JOIN queries.

# **10. SDET perspective: Real-world database validation**

Imagine a customer places an order containing three products.

The API response contains:

```json
{
  "orderId": 501,
  "customerId": 101,
  "customerName": "Rahul",
  "items": [
    {
      "productId": 201,
      "quantity": 2
    },
    {
      "productId": 202,
      "quantity": 1
    }
  ]
}
```

As an SDET, you need to verify that the correct customer and products are associated with the order.

Example query:

```sql
SELECT
    c.customer_id,
    c.name,
    o.order_id,
    oi.product_id,
    oi.quantity
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id
INNER JOIN order_items oi
    ON o.order_id = oi.order_id
WHERE o.order_id = 501;
```

### **What should you validate?**

| Validation            | Expected    |
| --------------------- | ----------- |
| Customer ID           | 101         |
| Customer name         | Rahul       |
| Order ID              | 501         |
| Product ID            | 201 and 202 |
| Product 201 quantity  | 2           |
| Product 202 quantity  | 1           |
| Number of order items | 2           |

This is an example of multi-table database validation.

### **Common SDET interview scenario**

**Question:** An order API returns the correct order ID, but the customer name is incorrect. How will you investigate?

Suggested answer:

"I would query the orders and customers tables using an INNER JOIN on customer_id. I would verify whether the order references the correct customer record. I would also check the API's response mapping and the underlying database records to identify whether the issue is in data persistence or response generation."

# **11. Today's practical assignment – JOIN exercises**

20-minute coding practice

Try these questions independently.

**SQL JOIN practice**

0/10 completed

**Q1. Retrieve customer names and their order IDs using INNER JOIN.**

Show solution

**Q2. Retrieve all customers, including customers without orders.**

Show solution

**Q3. Find customers who have never placed an order.**

Show solution

**Q4. Retrieve all orders and their customer names using LEFT JOIN.**

Show solution

**Q5. Find orders above ₹2,000 with customer names.**

Show solution

**Q6. Find all orders belonging to Rahul.**

Show solution

**Q7. Retrieve customer names and order amounts sorted highest first.**

Show solution

**Q8. Create every possible combination of product colors and sizes.**

Show solution

**Q9. Find the total number of orders for each customer (preview for Day 5).**

Show solution

**Q10. Join customers, orders and order_items to retrieve customer name, order ID, product ID and quantity.**

Show solution

Note: Exercises 9 and 10 introduce `GROUP BY` and `order_items`, which we will explore further in upcoming lessons. Create the relevant `order_items` table before running Exercise 10.

# **12. Important SDET interview questions**

1. What is a SQL JOIN?
2. Why do we need JOINs?
3. What is the difference between INNER JOIN and LEFT JOIN?
4. What is the difference between LEFT JOIN and RIGHT JOIN?
5. What is CROSS JOIN?
6. What is a Cartesian product?
7. What happens when there is no matching record in a LEFT JOIN?
8. How do you find customers who have never placed an order?
9. Can we join more than two tables?
10. What is a table alias?
11. What is the difference between INNER JOIN and OUTER JOIN?
12. Can JOINs be performed without a Foreign Key constraint?
13. What happens when one customer has multiple orders?
14. How would you validate order details using multiple tables?
15. How would you find orders that do not have matching customer records?

# **13. Quick revision notes**

| JOIN       | Remember                   |
| ---------- | -------------------------- |
| INNER JOIN | Matching records only      |
| LEFT JOIN  | All left + matching right  |
| RIGHT JOIN | All right + matching left  |
| CROSS JOIN | Every possible combination |

**Most important interview queries to remember:**

Find customers without orders:

```sql
SELECT c.*
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

Find customer orders:

```sql
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o
ON c.customer_id = o.customer_id;
```

## **14. Day 4 completion checklist**

**Your progress**

### **0/10**

Understand why SQL JOINs are needed

Understand INNER JOIN

Understand LEFT JOIN

Understand RIGHT JOIN

Understand CROSS JOIN

Understand table aliases

Practice joining two tables

Understand joining three tables

Practice finding customers without orders

Complete 10 JOIN exercises

**Next lesson: Week 13 Day 5 – GROUP BY, HAVING, Aggregate Functions and Subqueries.**

We will cover COUNT, SUM, AVG, MIN, MAX, duplicate-record detection and SQL interview problems frequently asked in product-based companies.
