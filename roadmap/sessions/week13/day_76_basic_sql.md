# **Week 13 – Day 2: SQL SELECT, WHERE, ORDER BY, LIMIT and Filtering**



Week 13 · Day 2

MySQL + Database Testing



**Today's goal:** Learn how to retrieve specific records from database tables, filter data based on conditions, sort results and limit the number of returned records.

We will continue using our **e-commerce database** created in Day 1.

## **1. Quick revision – Day 1**

We created two tables:

**customers**

| customer_id | name  | email            | city   |
| ----------- | ----- | ---------------- | ------ |
| 1           | Rahul | rahul\@gmail.com | Mumbai |
| 2           | Amit  | amit\@gmail.com  | Pune   |
| 3           | Priya | priya\@gmail.com | Delhi  |

**orders**

| order_id | customer_id | order_amount | order_status |
| -------- | ----------- | ------------ | ------------ |
| 1        | 1           | 2000         | PLACED       |
| 2        | 2           | 3500         | SHIPPED      |
| 3        | 1           | 1500         | DELIVERED    |

Remember:

- Database stores data.
- Table contains rows and columns.
- Primary Key uniquely identifies records.
- Foreign Key connects tables.

Today we will retrieve information from these tables.

## **2. What is SELECT?**

`SELECT` is used to retrieve data from a database table.

**Syntax:**

```sql
SELECT column_name
FROM table_name;
```

Example: Retrieve customer names.

```sql
SELECT name
FROM customers;
```

Expected output:

| name  |
| ----- |
| Rahul |
| Amit  |
| Priya |

### **Retrieve multiple columns**

```sql
SELECT customer_id, name, city
FROM customers;
```

### **Retrieve all columns**

```sql
SELECT *
FROM customers;
```

`*` means all columns.

**Interview definition:**

SELECT is a SQL command used to retrieve records from one or more database tables.

**SDET use case:**

After creating a customer through an API, use SELECT to verify whether the customer details were correctly stored in the database.

## **3. What is WHERE?**

`WHERE` filters records based on a specified condition.

**Syntax:**

```sql
SELECT column_name
FROM table_name
WHERE condition;
```

### **Example 1: Find a particular customer**

```sql
SELECT *
FROM customers
WHERE customer_id = 1;
```

Expected result:

| customer_id | name  | city   |
| ----------- | ----- | ------ |
| 1           | Rahul | Mumbai |

### **Example 2: Find customers from Mumbai**

```sql
SELECT *
FROM customers
WHERE city = 'Mumbai';
```

### **Example 3: Find orders greater than ₹2,000**

```sql
SELECT *
FROM orders
WHERE order_amount > 2000;
```

Expected result:

| order_id | customer_id | order_amount |
| -------- | ----------- | ------------ |
| 2        | 2           | 3500         |

### **Common comparison operators**

| Operator | Meaning               | Example        |
| -------- | --------------------- | -------------- |
| =        | Equal                 | amount = 2000  |
| !=       | Not equal             | amount != 2000 |
| >        | Greater than          | amount > 2000  |
| <        | Less than             | amount < 2000  |
| >=       | Greater than or equal | amount >= 2000 |

\|  1500\
AND order_status = 'PLACED';

````

### OR operator

At least one condition must be true.

```sql
SELECT *
FROM orders
WHERE order_status = 'PLACED'
OR order_status = 'SHIPPED';
````

### **NOT operator**

Reverses a condition.

```sql
SELECT *
FROM orders
WHERE NOT order_status = 'PLACED';
```

**Interview question: What is the difference between AND and OR?**

- AND: All conditions must be true.
- OR: At least one condition must be true.

## **4. IN operator**

`IN` checks whether a column value matches any value from a given list.

Instead of writing multiple OR conditions:

```sql
SELECT *
FROM orders
WHERE order_status = 'PLACED'
OR order_status = 'SHIPPED';
```

We can write:

```sql
SELECT *
FROM orders
WHERE order_status IN ('PLACED', 'SHIPPED');
```

**SDET scenario:** Verify orders belonging to specific statuses.

## **5. BETWEEN operator**

`BETWEEN` checks whether a value falls within a specified range.

Example: Find orders between ₹1,500 and ₹3,000.

```sql
SELECT *
FROM orders
WHERE order_amount BETWEEN 1500 AND 3000;
```

Important: BETWEEN includes both boundary values.

So ₹1,500 and ₹3,000 are included.

## **6. LIKE operator**

`LIKE` is used for pattern matching.

Two important wildcard characters:

- `%` – Matches zero or more characters.
- `_` – Matches exactly one character.

### **Example 1: Names starting with R**

```sql
SELECT *
FROM customers
WHERE name LIKE 'R%';
```

### **Example 2: Names ending with t**

```sql
SELECT *
FROM customers
WHERE name LIKE '%t';
```

### **Example 3: Names containing iy**

```sql
SELECT *
FROM customers
WHERE name LIKE '%iy%';
```

### **Example 4: Names with exactly four characters**

```sql
SELECT *
FROM customers
WHERE name LIKE '____';
```

**Interview question: Difference between LIKE and IN?**

- LIKE searches based on text patterns.
- IN checks whether a value matches one of several specified values.

## **7. IS NULL and IS NOT NULL**

Sometimes database columns contain NULL values.

NULL means a missing or unknown value. It is not the same as zero or an empty string.

Suppose we have:

| customer_id | name  | city   |
| ----------- | ----- | ------ |
| 1           | Rahul | Mumbai |
| 2           | Amit  | NULL   |
| 3           | Priya | Delhi  |

Find customers whose city is missing:

```sql
SELECT *
FROM customers
WHERE city IS NULL;
```

Find customers whose city is available:

```sql
SELECT *
FROM customers
WHERE city IS NOT NULL;
```

Important interview point

Never use `= NULL` to check NULL values.

Use `IS NULL` or `IS NOT NULL`.

## **8. ORDER BY**

`ORDER BY` sorts records in ascending or descending order.

Two options:

- ASC – Ascending order (default).
- DESC – Descending order.

### **Example 1: Sort orders by amount (ascending)**

```sql
SELECT *
FROM orders
ORDER BY order_amount ASC;
```

### **Example 2: Sort orders by amount (descending)**

```sql
SELECT *
FROM orders
ORDER BY order_amount DESC;
```

Expected output:

| order_id | order_amount |
| -------- | ------------ |
| 2        | 3500         |
| 1        | 2000         |
| 3        | 1500         |

### **Sort using multiple columns**

```sql
SELECT *
FROM orders
ORDER BY order_status ASC,
         order_amount DESC;
```

First sorts by status, then sorts amounts in descending order within each status.

**Interview definition:**

ORDER BY is used to sort query results based on one or more columns in ascending or descending order.

## **9. LIMIT**

`LIMIT` restricts the number of records returned by a query.

### **Example 1: Get first two orders**

```sql
SELECT *
FROM orders
LIMIT 2;
```

### **Example 2: Get the highest order amount**

```sql
SELECT *
FROM orders
ORDER BY order_amount DESC
LIMIT 1;
```

Expected output:

| order_id | order_amount |
| -------- | ------------ |
| 2        | 3500         |

### **Example 3: Get the second-highest distinct order amount**

```sql
SELECT DISTINCT order_amount
FROM orders
ORDER BY order_amount DESC
LIMIT 1 OFFSET 1;
```

Expected output: 2000.

Here:

- LIMIT 1: Return one record.
- OFFSET 1: Skip the first record.

**Interview question: How do you find the top 5 highest orders?**

```sql
SELECT *
FROM orders
ORDER BY order_amount DESC
LIMIT 5;
```

## **10. Combining SQL commands**

In real projects, we combine multiple SQL clauses.

Example: Find the top two highest orders having status PLACED or SHIPPED.

```sql
SELECT order_id,
       customer_id,
       order_amount,
       order_status
FROM orders
WHERE order_status IN ('PLACED', 'SHIPPED')
ORDER BY order_amount DESC
LIMIT 2;
```

Typical SQL query execution flow:

**FROM**

Identify the table

**WHERE**

Filter records

**SELECT**

Choose columns

**ORDER BY**

Sort results

**LIMIT**

Restrict output

Note: This is a simplified logical explanation. SQL's actual logical processing order begins with FROM, followed by WHERE, SELECT, ORDER BY and LIMIT.

## **11. SDET Interview Perspective – Database Testing**

Let's understand how these queries help in real-world testing.

Imagine an e-commerce application has an API:

`GET /api/orders`

The API supports filters:

- `status=PLACED`
- `minAmount=1000`
- `sort=amount_desc`
- `limit=5`

As an SDET, you need to verify that the API returns correct records.

### **Example testing scenario**

API request:

```http
GET /api/orders?status=PLACED&minAmount=1000
```

Database validation:

```sql
SELECT *
FROM orders
WHERE order_status = 'PLACED'
AND order_amount >= 1000;
```

Now compare:

| Validation                     | Expected |
| ------------------------------ | -------- |
| API returns only PLACED orders | Pass     |
| Every amount is >= 1000        | Pass     |
| No eligible order is missing   | Pass     |
| Returned order IDs match DB    | Pass     |

### **More practical database testing scenarios**

| Test scenario                | SQL concept        |
| ---------------------------- | ------------------ |
| Verify customer exists       | WHERE              |
| Find orders above ₹5,000     | WHERE + comparison |
| Find pending orders          | IN                 |
| Find customers without city  | IS NULL            |
| Find orders in a price range | BETWEEN            |
| Search customer by name      | LIKE               |
| Find highest-value order     | ORDER BY + LIMIT   |
| Find latest 5 orders         | ORDER BY + LIMIT   |

For latest orders, use:

```sql
SELECT *
FROM orders
ORDER BY order_id DESC
LIMIT 5;
```

In a real application, prefer an actual `created_at` timestamp for chronological ordering.

# **12. Today's practical assignment – 10 SQL queries**

20-minute coding and revision

Use our e-commerce database and solve the following independently.

**SQL practice questions**

0/10 solved

**Q1. Retrieve all records from customers.**

Show answer

**Q2. Retrieve only customer names and emails.**

Show answer

**Q3. Find customers from Mumbai.**

Show answer

**Q4. Find orders greater than ₹2,000.**

Show answer

**Q5. Find orders with status PLACED or SHIPPED.**

Show answer

**Q6. Find orders between ₹1,000 and ₹3,000.**

Show answer

**Q7. Find customers whose names start with A.**

Show answer

**Q8. Sort orders by amount from highest to lowest.**

Show answer

**Q9. Retrieve the three highest-value orders.**

Show answer

**Q10. Find all orders that are not DELIVERED.**

Show answer

## **13. Important interview questions**

Revise these questions:

1. What is SELECT in SQL?
2. What is the difference between SELECT and SELECT DISTINCT?
3. What is WHERE?
4. What is the difference between WHERE and HAVING?
5. What is the difference between AND and OR?
6. What is the purpose of IN?
7. What is the difference between IN and BETWEEN?
8. What is LIKE in SQL?
9. What is the difference between `%` and `_` in LIKE?
10. How do you check NULL values?
11. What is ORDER BY?
12. What is the difference between ASC and DESC?
13. What is LIMIT?
14. How do you find the highest order amount?
15. How do you find the second-highest distinct order amount?
16. How would you validate API response data against database records?
17. How do you find duplicate records? (We will cover this in Day 5.)
18. Does WHERE filter rows before or after grouping?

## **14. Quick revision notes**

| SQL command | Purpose                     |
| ----------- | --------------------------- |
| SELECT      | Retrieve records            |
| DISTINCT    | Remove duplicate results    |
| WHERE       | Filter records              |
| AND         | Both conditions true        |
| OR          | At least one condition true |
| IN          | Match values from a list    |
| BETWEEN     | Match a range               |
| LIKE        | Pattern matching            |
| IS NULL     | Find missing values         |
| ORDER BY    | Sort records                |
| LIMIT       | Restrict returned records   |
| OFFSET      | Skip records                |

## **Day 2 completion checklist**

**Your progress**

### **0/9**

Understand SELECT and DISTINCT

Understand WHERE and comparison operators

Practice AND, OR and NOT

Understand IN and BETWEEN

Understand LIKE and wildcards

Understand IS NULL and IS NOT NULL

Practice ORDER BY and LIMIT

Complete all 10 SQL queries

Understand API-to-database validation

**Next lesson: Week 13 Day 3 – INSERT, UPDATE, DELETE and Constraints.**

We will learn CRUD operations, database constraints and practical SQL queries for modifying e-commerce data.
