# **Week 13 – Day 5: GROUP BY, HAVING, Aggregate Functions and Subqueries**



Week 13 · Day 5

MySQL + Database Testing



**Today's goal:** Learn how to summarize database records, calculate totals, group data, filter grouped results, write subqueries and identify duplicate records.

These topics are particularly important for SDET and product-based company SQL interviews.

We will continue with our e-commerce database.

## **1. Quick revision – Day 1 to Day 4**

| Day   | Topics                                            |
| ----- | ------------------------------------------------- |
| Day 1 | Relational DB, tables, Primary Key, Foreign Key   |
| Day 2 | SELECT, WHERE, ORDER BY, LIMIT                    |
| Day 3 | INSERT, UPDATE, DELETE, constraints               |
| Day 4 | INNER, LEFT, RIGHT, CROSS JOIN                    |
| Day 5 | GROUP BY, HAVING, Aggregate Functions, Subqueries |

Today's focus is analyzing data rather than just retrieving individual records.

## **2. What are aggregate functions?**

Aggregate functions perform calculations on multiple rows and return a single result per group (or one result for the entire input).

MySQL provides several important aggregate functions.

| Function | Purpose            | Example              |
| -------- | ------------------ | -------------------- |
| COUNT()  | Counts records     | Number of orders     |
| SUM()    | Calculates total   | Total order amount   |
| AVG()    | Calculates average | Average order amount |
| MAX()    | Finds maximum      | Highest order amount |
| MIN()    | Finds minimum      | Lowest order amount  |

Let's understand each one.

### **2.1 COUNT()**

Counts the number of records.

Example: Find the total number of customers.

```sql
SELECT COUNT(*) AS total_customers
FROM customers;
```

Expected output:

| total_customers |
| --------------- |
| 4               |

Find the total number of orders:

```sql
SELECT COUNT(*) AS total_orders
FROM orders;
```

**Important difference:**

- `COUNT(*)` counts all rows.
- `COUNT(column_name)` counts non-NULL values in that column.
- `COUNT(DISTINCT column_name)` counts distinct non-NULL values.

Example:

```sql
SELECT COUNT(DISTINCT customer_id)
FROM orders;
```

This returns the number of different customers who have placed orders.

### **2.2 SUM()**

Calculates the sum of values.

Example: Find total revenue from orders.

```sql
SELECT SUM(order_amount) AS total_revenue
FROM orders;
```

Suppose the orders are:

| order_id | order_amount |
| -------- | ------------ |
| 101      | 2000         |
| 102      | 3500         |
| 103      | 1500         |
| 104      | 5000         |

Expected output:

TOTAL ORDER AMOUNT

# **₹12,000**

2000 + 3500 + 1500 + 5000

### **2.3 AVG()**

Calculates the average value.

```sql
SELECT AVG(order_amount) AS average_order_amount
FROM orders;
```

Expected output:

\\[ \frac{2000+3500+1500+5000}{4}=3000 \\]

Average order amount = ₹3,000.

### **2.4 MAX()**

Finds the maximum value.

```sql
SELECT MAX(order_amount) AS highest_order
FROM orders;
```

Expected output: ₹5,000.

### **2.5 MIN()**

Finds the minimum value.

```sql
SELECT MIN(order_amount) AS lowest_order
FROM orders;
```

Expected output: ₹1,500.

### **Quick revision**

| Requirement     | SQL               |
| --------------- | ----------------- |
| Total customers | COUNT(\*)         |
| Total revenue   | SUM(order_amount) |
| Average order   | AVG(order_amount) |
| Highest order   | MAX(order_amount) |
| Lowest order    | MIN(order_amount) |

## **3. What is GROUP BY?**

`GROUP BY` groups rows that have the same value in one or more columns.

It is commonly used with aggregate functions.

**Interview definition:**

GROUP BY is used to group records based on one or more columns so that aggregate functions can be applied to each group.

### **Example: Count orders for each customer**

Suppose our orders table contains:

| order_id | customer_id | order_amount |
| -------- | ----------- | ------------ |
| 101      | 1           | 2000         |
| 102      | 2           | 3500         |
| 103      | 1           | 1500         |
| 104      | 3           | 5000         |
| 105      | 2           | 2500         |

Query:

```sql
SELECT
    customer_id,
    COUNT(*) AS total_orders
FROM orders
GROUP BY customer_id;
```

Expected output:

| customer_id | total_orders |
| ----------- | ------------ |
| 1           | 2            |
| 2           | 2            |
| 3           | 1            |

Notice:

- Customer 1 has two orders.
- Customer 2 has two orders.
- Customer 3 has one order.

### **Example: Total order amount per customer**

```sql
SELECT
    customer_id,
    SUM(order_amount) AS total_amount
FROM orders
GROUP BY customer_id;
```

Expected output:

| customer_id | total_amount |
| ----------- | ------------ |
| 1           | 3500         |
| 2           | 6000         |
| 3           | 5000         |

### **Example: Average order amount per customer**

```sql
SELECT
    customer_id,
    AVG(order_amount) AS average_amount
FROM orders
GROUP BY customer_id;
```

### **Example: Count orders by status**

```sql
SELECT
    order_status,
    COUNT(*) AS total_orders
FROM orders
GROUP BY order_status;
```

This is useful when an e-commerce business wants to know how many orders are:

- PLACED
- SHIPPED
- DELIVERED
- CANCELLED

## **4. What is HAVING?**

`HAVING` filters grouped results.

This is one of the most frequently asked SQL interview topics.

**Interview definition:**

HAVING is used to filter groups after GROUP BY has been applied, generally using aggregate conditions.

### **Example: Find customers who placed more than one order**

```sql
SELECT
    customer_id,
    COUNT(*) AS total_orders
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

Expected output:

| customer_id | total_orders |
| ----------- | ------------ |
| 1           | 2            |
| 2           | 2            |

### **Another example: Customers with total order amount above ₹4,000**

```sql
SELECT
    customer_id,
    SUM(order_amount) AS total_amount
FROM orders
GROUP BY customer_id
HAVING SUM(order_amount) > 4000;
```

### **WHERE vs HAVING**

Very important interview question

| WHERE                                                            | HAVING                       |
| ---------------------------------------------------------------- | ---------------------------- |
| Filters individual rows                                          | Filters groups               |
| Applied before grouping                                          | Applied after grouping       |
| Normally used before GROUP BY                                    | Used after GROUP BY          |
| Cannot directly filter aggregate results at the same query level | Can filter aggregate results |

Example using WHERE:

```sql
SELECT *
FROM orders
WHERE order_amount > 2000;
```

Example using HAVING:

```sql
SELECT
    customer_id,
    COUNT(*) AS total_orders
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

### **Can we use WHERE and HAVING together?**

Yes.

Find customers who have placed orders above ₹1,000 and have more than one qualifying order.

```sql
SELECT
    customer_id,
    COUNT(*) AS total_orders
FROM orders
WHERE order_amount > 1000
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

## **5. SQL execution order**

Understand this logical processing order for interviews.

**FROM**

Identify source tables

**WHERE**

Filter individual rows

**GROUP BY**

Create groups

**HAVING**

Filter groups

**SELECT**

Choose output columns

**ORDER BY**

Sort results

**LIMIT**

Limit output

**Remember:** SQL's logical execution order is different from the order in which we write SQL statements.

## **6. What are Subqueries?**

A subquery is a query written inside another SQL query.

The inner query executes to provide a result used by the outer query.

**Interview definition:**

A subquery is a SQL query nested inside another query and used to provide data or conditions to the outer query.

### **Example 1: Find orders above the average order amount**

First, calculate the average amount:

```sql
SELECT AVG(order_amount)
FROM orders;
```

Now use that query inside another query:

```sql
SELECT *
FROM orders
WHERE order_amount > (
    SELECT AVG(order_amount)
    FROM orders
);
```

The inner query calculates the average.

The outer query retrieves orders above that average.

### **Example 2: Find customers who have placed orders**

```sql
SELECT *
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
);
```

This returns customers whose IDs appear in the orders table.

### **Example 3: Find customers who have never placed an order**

```sql
SELECT *
FROM customers
WHERE customer_id NOT IN (
    SELECT customer_id
    FROM orders
    WHERE customer_id IS NOT NULL
);
```

This is a common interview question.

An alternative is `NOT EXISTS`, which is often preferable when NULL values may be present in the subquery.

```sql
SELECT *
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

### **Example 4: Find the second-highest order amount**

```sql
SELECT MAX(order_amount) AS second_highest
FROM orders
WHERE order_amount < (
    SELECT MAX(order_amount)
    FROM orders
);
```

Suppose the amounts are:

5000, 3500, 2500, 2000.

Result: ₹3,500.

This returns the second-highest distinct amount.

## **7. How to find duplicate records?**

Frequently asked SDET interview question

Duplicate detection is important in database testing.

Imagine the customers table contains:

| customer_id | email            |
| ----------- | ---------------- |
| 1           | rahul\@gmail.com |
| 2           | amit\@gmail.com  |
| 3           | rahul\@gmail.com |
| 4           | priya\@gmail.com |
| 5           | amit\@gmail.com  |

We want to find duplicate emails.

### **Solution 1: GROUP BY + HAVING**

```sql
SELECT
    email,
    COUNT(*) AS duplicate_count
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

Expected output:

| email            | duplicate_count |
| ---------------- | --------------- |
| rahul\@gmail.com | 2               |
| amit\@gmail.com  | 2               |

### **Solution 2: Find complete duplicate records**

If you want all rows belonging to duplicate emails:

```sql
SELECT *
FROM customers
WHERE email IN (
    SELECT email
    FROM customers
    GROUP BY email
    HAVING COUNT(*) > 1
);
```

### **Solution 3: Find duplicate order IDs**

```sql
SELECT
    order_id,
    COUNT(*) AS total
FROM orders
GROUP BY order_id
HAVING COUNT(*) > 1;
```

If `order_id` has a Primary Key constraint, this query should return no records.

### **SDET scenario**

Suppose a customer clicks the Place Order button twice.

You need to verify that the application has not created two unintended orders.

```sql
SELECT
    customer_id,
    COUNT(*) AS total_orders
FROM orders
WHERE customer_id = 101
GROUP BY customer_id;
```

However, this only counts all orders for the customer. To identify duplicate order submissions, you should also check an appropriate business identifier, such as an idempotency key, checkout reference or payment transaction ID.

## **8. JOIN + GROUP BY – Real-world interview queries**

Product-based companies often combine multiple SQL concepts.

### **Example 1: Find the number of orders for each customer**

```sql
SELECT
    c.customer_id,
    c.name,
    COUNT(o.order_id) AS total_orders
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
GROUP BY
    c.customer_id,
    c.name;
```

Why LEFT JOIN?

Because we want customers who have zero orders to appear as well.

**Important:** Use `COUNT(o.order_id)`, not `COUNT(*)`, when counting matching orders with LEFT JOIN. Otherwise, customers without orders would incorrectly receive a count of 1.

### **Example 2: Find customers whose total purchase amount exceeds ₹5,000**

```sql
SELECT
    c.customer_id,
    c.name,
    SUM(o.order_amount) AS total_purchase
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id
GROUP BY
    c.customer_id,
    c.name
HAVING SUM(o.order_amount) > 5000;
```

### **Example 3: Find the highest order for each customer**

```sql
SELECT
    customer_id,
    MAX(order_amount) AS highest_order
FROM orders
GROUP BY customer_id;
```

### **Example 4: Find customers with more than two orders**

```sql
SELECT
    c.customer_id,
    c.name,
    COUNT(o.order_id) AS total_orders
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id
GROUP BY
    c.customer_id,
    c.name
HAVING COUNT(o.order_id) > 2;
```

# **9. SDET perspective – Database testing scenarios**

Let's understand how today's SQL concepts are used in real projects.

Imagine our e-commerce application has these requirements.

| Business requirement                | Database validation     |
| ----------------------------------- | ----------------------- |
| Calculate total revenue             | SUM()                   |
| Find average order value            | AVG()                   |
| Count orders per customer           | GROUP BY + COUNT()      |
| Find customers with multiple orders | GROUP BY + HAVING       |
| Detect duplicate customers          | GROUP BY + HAVING       |
| Find highest order                  | MAX()                   |
| Find customers without orders       | LEFT JOIN or NOT EXISTS |
| Verify orders above average         | Subquery                |

### **Real-world scenario: Duplicate order creation**

Suppose a user submits an order twice because of a slow API response.

You want to check whether duplicate orders were created for the same checkout request.

Assume the `orders` table has a `checkout_reference` column.

```sql
SELECT
    checkout_reference,
    COUNT(*) AS total_orders
FROM orders
GROUP BY checkout_reference
HAVING COUNT(*) > 1;
```

Expected: No duplicate checkout references if the business requirement guarantees one order per checkout reference.

### **Real-world scenario: Revenue validation**

The dashboard displays total order revenue of ₹50,000.

Validate the database:

```sql
SELECT SUM(order_amount) AS total_revenue
FROM orders
WHERE order_status IN ('PLACED', 'SHIPPED', 'DELIVERED');
```

Important: The exact statuses included in revenue must follow the application's business rules. For example, cancelled and refunded orders may need separate treatment.

# **10. Today's practical assignment – 10 SQL problems**

20-minute coding and revision

Try solving these without looking at the answers.

**SQL interview practice**

0/10 completed

**Q1. Find the total number of customers.**

Show answer

**Q2. Find the total revenue from all orders.**

Show answer

**Q3. Find the average order amount.**

Show answer

**Q4. Find the highest and lowest order amounts.**

Show answer

**Q5. Count the number of orders placed by each customer.**

Show answer

**Q6. Find customers who have placed more than one order.**

Show answer

**Q7. Find customers whose total order amount is greater than ₹5,000.**

Show answer

**Q8. Find orders whose amount is greater than the average order amount.**

Show answer

**Q9. Find duplicate emails in the customers table.**

Show answer

**Q10. Find the second-highest distinct order amount.**

Show answer

# **11. Important interview questions**

Prepare these questions for product-based SDET interviews.

1. What are aggregate functions?
2. What is the difference between COUNT(\*) and COUNT(column)?
3. What is the difference between COUNT and DISTINCT?
4. What is GROUP BY?
5. What is HAVING?
6. What is the difference between WHERE and HAVING?
7. Can we use WHERE and HAVING together?
8. Can we use aggregate functions without GROUP BY?
9. What is a subquery?
10. What is the difference between IN and EXISTS?
11. How do you find duplicate records?
12. How do you find the second-highest salary?
13. How do you find customers who have never placed an order?
14. How do you count orders per customer?
15. How do you find customers with more than five orders?
16. How do you calculate total revenue?
17. How would you identify duplicate orders?
18. How would you validate dashboard revenue against database records?

## **12. Quick revision notes**

| Concept             | Remember                        |
| ------------------- | ------------------------------- |
| COUNT()             | Count records/non-NULL values   |
| SUM()               | Total of values                 |
| AVG()               | Average                         |
| MAX()               | Highest value                   |
| MIN()               | Lowest value                    |
| GROUP BY            | Group records                   |
| HAVING              | Filter grouped results          |
| WHERE               | Filter individual rows          |
| Subquery            | Query inside another query      |
| Duplicate detection | GROUP BY + HAVING COUNT(\*) > 1 |

## **13. Day 5 completion checklist**

**Your progress**

### **0/10**

Understand COUNT, SUM, AVG, MAX and MIN

Practice GROUP BY

Understand HAVING

Understand WHERE vs HAVING

Understand SQL logical execution order

Understand subqueries

Find second-highest distinct amount

Find duplicate records

Practice JOIN + GROUP BY

Complete all 10 SQL problems

**Next lesson: Week 13 Day 6 – Transactions, ACID, Indexes, CTEs and Window Functions.**

We will cover important advanced SQL concepts and frequently asked database interview problems before the Week 13 assessment.
