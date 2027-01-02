# **Week 13 – Day 6: Transactions, ACID, Indexes, CTEs and Window Functions**

Week 13

Day 6

Advanced SQL

**Today's goal:** Understand how databases maintain data consistency, improve query performance, and handle advanced data analysis.

By the end of this lesson, you should be able to:

- Explain database transactions and ACID properties.
- Write `COMMIT`, `ROLLBACK` and `SAVEPOINT` queries.
- Understand indexes and use `EXPLAIN`.
- Write queries using CTEs.
- Use window functions such as `ROW_NUMBER()`, `RANK()` and `DENSE_RANK()`.
- Apply these concepts to real-world SDET database testing.

## **1. Transactions in SQL**

### **What is a transaction?**

A **transaction** is a group of database operations treated as one logical unit of work.

Either all required operations succeed, or the transaction is rolled back so that partial changes are not retained.

**Real-world example: E-commerce order placement**

Imagine a customer places an order:

1. Create an order.
2. Add products to the order.
3. Deduct product inventory.
4. Save payment information.

What happens if the order is created successfully but inventory deduction fails?

We should not leave the database in an inconsistent state.

This is where transactions help.

### **Transaction commands**

| Command                 | Purpose                         |
| ----------------------- | ------------------------------- |
| `START TRANSACTION`     | Starts a transaction            |
| `COMMIT`                | Permanently saves changes       |
| `ROLLBACK`              | Reverts uncommitted changes     |
| `SAVEPOINT`             | Creates a rollback checkpoint   |
| `ROLLBACK TO SAVEPOINT` | Reverts changes to a checkpoint |

### **Example 1: COMMIT**

```sql
START TRANSACTION;

INSERT INTO orders
(customer_id, order_amount, order_status)
VALUES
(1, 2500.00, 'PLACED');

UPDATE products
SET stock_quantity = stock_quantity - 1
WHERE product_id = 101
AND stock_quantity >= 1;

COMMIT;
```

**Explanation:**

- Start a transaction.
- Insert an order.
- Deduct product inventory if stock is available.
- Commit the changes.

Important: This example needs application-level or stored-procedure logic to check whether the `UPDATE` actually affected one row. If stock is unavailable, the application should roll back instead of committing the order.

### **Example 2: ROLLBACK**

Suppose payment processing fails after creating an order.

```sql
START TRANSACTION;

INSERT INTO orders
(customer_id, order_amount, order_status)
VALUES
(1, 2500.00, 'PLACED');

UPDATE products
SET stock_quantity = stock_quantity - 1
WHERE product_id = 101;

-- Payment operation fails.

ROLLBACK;
```

**Expected result:**

- The inserted order is reverted.
- The inventory update is reverted.
- The database returns to its state before the transaction.

### **Example 3: SAVEPOINT**

A savepoint allows us to roll back part of a transaction without rolling back everything.

```sql
START TRANSACTION;

INSERT INTO orders
(customer_id, order_amount, order_status)
VALUES
(1, 2500.00, 'PLACED');

SAVEPOINT order_created;

UPDATE products
SET stock_quantity = stock_quantity - 1
WHERE product_id = 101;

-- Suppose inventory update needs to be reverted.

ROLLBACK TO SAVEPOINT order_created;

COMMIT;
```

Here, the order insert remains, but the inventory update is reverted.

**Important:** A savepoint is not a separate committed transaction. The final `COMMIT` still commits the remaining transaction.

### **SDET interview scenario**

**Question:** How would you test rollback functionality?

**Answer:**

I would simulate a failure during an order transaction and verify:

1. The order is not partially saved.
2. Inventory is not incorrectly deducted.
3. Payment records are not left in an invalid state.
4. The database remains consistent.
5. Retrying the request does not create duplicate orders or payments.

## **2. ACID properties**

ACID defines four important properties that help ensure reliable database transactions.

# **A**

**Atomicity**

All operations in a transaction succeed together, or the transaction is rolled back.

*Example:* An order should not be saved if a required inventory update fails.

# **C**

**Consistency**

A transaction must preserve database rules and constraints.

*Example:* Stock quantity should not become negative if the business rule prohibits negative stock.

# **I**

**Isolation**

Concurrent transactions should not interfere in ways that violate the database's isolation guarantees.

*Example:* Two customers trying to purchase the last available product should not both successfully reduce stock below zero.

# **D**

**Durability**

Once a transaction is committed, its changes should survive a database crash, subject to the database's durability configuration.

*Example:* Once an order is successfully committed, it should remain saved even if the application restarts.

### **ACID interview example**

**Question:** Explain ACID using an e-commerce application.

**Answer:**

When a customer places an order:

- Atomicity ensures the required order operations succeed or roll back together.
- Consistency ensures database constraints and business rules remain valid.
- Isolation prevents concurrent purchases from creating inconsistent inventory.
- Durability ensures committed order data is persisted.

### **Transaction isolation levels**

MySQL InnoDB supports four standard isolation levels.

| Isolation level  | Meaning                                                           |
| ---------------- | ----------------------------------------------------------------- |
| READ UNCOMMITTED | Transactions may read uncommitted changes.                        |
| READ COMMITTED   | Reads only committed data.                                        |
| REPEATABLE READ  | Repeated reads within a transaction return a consistent snapshot. |
| SERIALIZABLE     | Strongest isolation; concurrent transactions are more restricted. |

**MySQL InnoDB default:** `REPEATABLE READ`.

Three important concurrency problems:

- **Dirty read:** Reading another transaction's uncommitted changes.
- **Non-repeatable read:** Reading the same row twice and getting different committed values.
- **Phantom read:** Repeating a range query and seeing additional or missing matching rows.

You should understand these terms for interviews, even if you do not configure isolation levels daily.

To check the current isolation level:

```sql
SELECT @@transaction_isolation;
```

To change it for the current session:

```sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

## **3. SQL Indexes**

### **What is an index?**

An **index** is a database structure that helps the database find rows faster without scanning the entire table in many cases.

Think of an index in a book.

Without an index, you may need to scan every page to find a topic.

With an index, you can quickly locate the relevant page.

The same idea applies to database tables.

### **Example without an index**

Suppose we have a `customers` table with one million records.

```sql
SELECT *
FROM customers
WHERE email = 'rahul@gmail.com';
```

Without a suitable index, the database may need to scan many rows to find the matching email.

### **Create an index**

```sql
CREATE INDEX idx_customer_email
ON customers(email);
```

Now the database can use this index to locate matching email records more efficiently.

Check indexes:

```sql
SHOW INDEX FROM customers;
```

### **Common types of indexes**

| Index               | Explanation                                                |
| ------------------- | ---------------------------------------------------------- |
| Primary key index   | Index associated with the primary key                      |
| Unique index        | Prevents duplicate indexed key values                      |
| Single-column index | Index on one column                                        |
| Composite index     | Index involving multiple columns                           |
| Secondary index     | An index other than the InnoDB primary-key clustered index |

### **Composite index**

Suppose we frequently search orders using customer ID and order status.

```sql
CREATE INDEX idx_customer_status
ON orders(customer_id, order_status);
```

This is a composite index.

It is especially useful for queries that filter using the first column, or the first column together with subsequent columns.

```sql
-- Can use the leftmost prefix
SELECT *
FROM orders
WHERE customer_id = 1;

-- Can use both indexed columns
SELECT *
FROM orders
WHERE customer_id = 1
AND order_status = 'PLACED';
```

But this query does not generally benefit from the composite index in the same way:

```sql
SELECT *
FROM orders
WHERE order_status = 'PLACED';
```

**Interview concept: Leftmost-prefix rule**

For an index on `(customer_id, order_status)`, the database can generally use the index for:

- `customer_id`
- `customer_id, order_status`

But not efficiently for a lookup using only `order_status`.

### **How to check whether an index is used?**

Use `EXPLAIN`.

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1;
```

It provides information about the query execution plan, including possible indexes and the access method selected by the optimizer.

### **Advantages and disadvantages**

| Advantages                                 | Disadvantages                                                  |
| ------------------------------------------ | -------------------------------------------------------------- |
| Faster data retrieval for suitable queries | Requires additional storage                                    |
| Helps filtering and joins                  | Adds overhead to INSERT                                        |
| Can improve sorting and lookup operations  | Adds overhead to UPDATE and DELETE when indexed columns change |

**SDET interview perspective**

If a test suite takes a long time because its database queries are slow, I would:

1. Identify the slow query.
2. Run `EXPLAIN`.
3. Check whether suitable indexes exist.
4. Review the query filters and joins.
5. Avoid adding unnecessary indexes because indexes also affect write performance.

## **4. CTE – Common Table Expression**

### **What is a CTE?**

A **CTE** is a temporary named result set that exists for the duration of a single SQL statement.

It helps make complex queries easier to read and maintain.

CTEs are supported in MySQL 8.0 and later.

### **Syntax**

```sql
WITH cte_name AS (
    SELECT ...
)
SELECT *
FROM cte_name;
```

### **Example: Find customers whose total order amount exceeds ₹5,000**

Without a CTE, we might write a nested query.

With a CTE:

```sql
WITH customer_totals AS (
    SELECT
        customer_id,
        SUM(order_amount) AS total_amount
    FROM orders
    GROUP BY customer_id
)
SELECT *
FROM customer_totals
WHERE total_amount > 5000;
```

**How it works:**

1. The CTE calculates total order amount for each customer.
2. It gives the result a name: `customer_totals`.
3. The outer query filters customers whose total exceeds 5,000.

### **Multiple CTEs**

```sql
WITH customer_totals AS (
    SELECT
        customer_id,
        SUM(order_amount) AS total_amount
    FROM orders
    GROUP BY customer_id
),
high_value_customers AS (
    SELECT *
    FROM customer_totals
    WHERE total_amount > 5000
)
SELECT *
FROM high_value_customers;
```

This makes complex SQL easier to divide into logical steps.

**Interview question: CTE vs subquery?**

| CTE                                             | Subquery                          |
| ----------------------------------------------- | --------------------------------- |
| Defined using `WITH`                            | Written inside another query      |
| Gives a named intermediate result               | Usually embedded directly         |
| Can improve readability                         | Can be concise for simple queries |
| Can be referenced multiple times in a statement | Usually repeated if needed again  |

A CTE is not necessarily faster than a subquery. The optimizer determines how the query is executed.

## **5. Window Functions**

This is an important SQL interview topic.

### **What is a window function?**

A **window function** performs calculations across a set of related rows while keeping individual rows in the result.

The most important difference:

- `GROUP BY` combines rows into groups.
- Window functions calculate values across rows but preserve individual rows.

### **Example: GROUP BY vs window function**

**Using GROUP BY**

```sql
SELECT
    customer_id,
    SUM(order_amount) AS total_amount
FROM orders
GROUP BY customer_id;
```

This returns one row per customer.

**Using a window function**

```sql
SELECT
    order_id,
    customer_id,
    order_amount,
    SUM(order_amount) OVER (
        PARTITION BY customer_id
    ) AS customer_total
FROM orders;
```

This returns every order row, along with that customer's total order amount.

### **Understand PARTITION BY**

`PARTITION BY` divides rows into logical groups for the window calculation.

For example:

```sql
SUM(order_amount) OVER (
    PARTITION BY customer_id
)
```

It calculates the total separately for each customer.

### **ROW_NUMBER()**

Assigns a unique sequential number to each row within a partition.

```sql
SELECT
    order_id,
    customer_id,
    order_amount,
    ROW_NUMBER() OVER (
        PARTITION BY customer_id
        ORDER BY order_amount DESC
    ) AS row_num
FROM orders;
```

**Use case:** Find each customer's highest-value order.

```sql
WITH ranked_orders AS (
    SELECT
        order_id,
        customer_id,
        order_amount,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY order_amount DESC, order_id
        ) AS row_num
    FROM orders
)
SELECT *
FROM ranked_orders
WHERE row_num = 1;
```

The `order_id` tie-breaker makes the selection deterministic when amounts are equal.

### **RANK() vs DENSE_RANK() vs ROW_NUMBER()**

Suppose order amounts are:

| Order | Amount |
| ----- | ------ |
| A     | 5000   |
| B     | 5000   |
| C     | 3000   |
| D     | 2000   |

Let's compare the results.

**Window function comparison**

| **Amount** | **ROW_NUMBER** | **RANK** | **DENSE_RANK** |
| ---------- | -------------- | -------- | -------------- |
| 5000       | 1              | 1        | 1              |
| 5000       | 2              | 1        | 1              |
| 3000       | 3              | 3        | 2              |
| 2000       | 4              | 4        | 3              |

**Remember:**

- `ROW_NUMBER()` gives each row a unique number.
- `RANK()` gives equal values the same rank, leaving gaps.
- `DENSE_RANK()` gives equal values the same rank, without gaps.

### **Find the second-highest distinct order amount**

This is a common SQL interview question.

```sql
WITH ranked_orders AS (
    SELECT
        order_id,
        order_amount,
        DENSE_RANK() OVER (
            ORDER BY order_amount DESC
        ) AS amount_rank
    FROM orders
)
SELECT *
FROM ranked_orders
WHERE amount_rank = 2;
```

Why `DENSE_RANK()`?

Because we want the second-highest **distinct** amount, even if multiple orders have the highest amount.

### **LAG() function**

`LAG()` helps access a previous row's value without joining the table to itself.

Example: Compare the current order amount with the previous order for the same customer.

```sql
SELECT
    customer_id,
    order_id,
    order_amount,
    LAG(order_amount) OVER (
        PARTITION BY customer_id
        ORDER BY order_id
    ) AS previous_order_amount
FROM orders;
```

This is useful for comparing historical records and identifying changes over time.

## **6. How SDETs use these concepts in real projects**

| Concept          | Practical SDET use case                                          |
| ---------------- | ---------------------------------------------------------------- |
| Transactions     | Verify that failed checkout does not leave partial data          |
| ACID             | Validate order and inventory consistency                         |
| Isolation        | Test simultaneous purchases of the last available item           |
| Indexes          | Investigate slow database queries                                |
| CTE              | Prepare readable queries for complex test-data validation        |
| Window functions | Find latest orders, duplicate records and ranking-related issues |

### **Practical API-to-database validation example**

Imagine the following API:

```http
POST /api/orders
```

Request:

```json
{
  "customerId": 1,
  "productId": 101,
  "quantity": 2
}
```

Expected response:

```json
{
  "orderId": 501,
  "status": "PLACED",
  "totalAmount": 2000
}
```

As an SDET, you should validate the database records too.

```sql
SELECT
    o.order_id,
    o.customer_id,
    o.order_status,
    o.order_amount,
    oi.product_id,
    oi.quantity
FROM orders o
JOIN order_items oi
    ON o.order_id = oi.order_id
WHERE o.order_id = 501;
```

Expected validations:

- Order ID matches API response.
- Customer ID is correct.
- Order status is `PLACED`.
- Order amount is correct.
- Product ID is correct.
- Quantity is 2.

For a failed checkout, validate that no unintended partial order, payment or inventory update remains.

## **7. Practical assignment – SQL interview exercises**

Try these yourself before revealing the solutions.

**10 practice questions**

0/10 revealed

**Q1. Start a transaction, insert an order for customer 1 with amount 1500, and commit it.**

Reveal answer

**Q2. Insert an order and roll back the transaction.**

Reveal answer

**Q3. Create an index on the order_status column.**

Reveal answer

**Q4. Display the execution plan for orders belonging to customer 1.**

Reveal answer

**Q5. Use a CTE to calculate total order amount per customer.**

Reveal answer

**Q6. Use ROW_NUMBER to number each customer's orders from newest to oldest.**

Reveal answer

**Q7. Find the second-highest distinct order amount.**

Reveal answer

**Q8. Compare each order amount with the previous order amount for that customer.**

Reveal answer

**Q9. Explain how you would test inventory rollback when checkout fails.**

Reveal answer

**Q10. Explain the difference between GROUP BY and a window function.**

Reveal answer

## **8. Important SQL interview questions**

1. What is a database transaction?
2. Explain ACID properties with an e-commerce example.
3. What is the difference between COMMIT and ROLLBACK?
4. What is a SAVEPOINT?
5. What are the four transaction isolation levels?
6. What is a dirty read?
7. What is a database index?
8. What are the advantages and disadvantages of indexes?
9. What is a composite index?
10. Explain the leftmost-prefix rule.
11. What is the purpose of EXPLAIN?
12. What is a CTE?
13. What is the difference between a CTE and a subquery?
14. What is a window function?
15. What is the difference between GROUP BY and PARTITION BY?
16. Explain ROW_NUMBER, RANK and DENSE_RANK.
17. How would you find the second-highest distinct salary or order amount?
18. How would you test transaction rollback in an e-commerce application?

## **9. Quick revision notes**

| Topic           | Key takeaway                                           |
| --------------- | ------------------------------------------------------ |
| Transaction     | Group of operations treated as one unit                |
| COMMIT          | Save transaction changes                               |
| ROLLBACK        | Revert uncommitted changes                             |
| ACID            | Atomicity, Consistency, Isolation, Durability          |
| Index           | Improves suitable data lookups                         |
| Composite index | Index involving multiple columns                       |
| EXPLAIN         | Shows the query execution plan                         |
| CTE             | Named intermediate result using `WITH`                 |
| Window function | Calculates across related rows without collapsing them |
| ROW_NUMBER      | Unique sequential numbering                            |
| RANK            | Ties share rank; gaps follow                           |
| DENSE_RANK      | Ties share rank; no gaps                               |
| LAG             | Access a previous row's value                          |

## **10. Today's completion checklist**

**Week 13 Day 6 progress**

## **0%**

Understand transactions and COMMIT / ROLLBACK

Understand ACID properties

Understand transaction isolation levels

Create and inspect indexes

Understand composite index and leftmost-prefix rule

Use EXPLAIN

Write queries using CTE

Understand ROW_NUMBER, RANK and DENSE_RANK

Practice LAG and second-highest distinct amount

Complete the practical SQL exercises

## **Next lesson: Week 13 Day 7 – SQL Assessment: E-commerce Database Testing**

We will bring together everything from Week 13:

- Validate API-created orders directly in MySQL.
- Verify customer, order and order-item relationships.
- Validate order amount and quantity calculations.
- Find duplicate records.
- Verify failed checkout and rollback.
- Write SQL queries based on real SDET interview scenarios.

**Day 7 will be a practical assessment**, not another theory-heavy lesson.
