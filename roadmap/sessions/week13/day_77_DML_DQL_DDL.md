# **Week 13 – Day 3: INSERT, UPDATE, DELETE and Database Constraints**



Week 13 · Day 3

MySQL + Database Testing



**Today's goal:** Learn how to insert, update and delete database records, understand important SQL constraints, and validate CRUD operations from an SDET perspective.

We will continue with our e-commerce database.

## **1. Quick revision – Day 1 and Day 2**

So far, we have learned:

| Day   | Topics                                          |
| ----- | ----------------------------------------------- |
| Day 1 | Relational DB, tables, Primary Key, Foreign Key |
| Day 2 | SELECT, WHERE, ORDER BY, LIMIT, filtering       |
| Day 3 | INSERT, UPDATE, DELETE, constraints             |

Remember:

- `SELECT` – Retrieve data.
- `WHERE` – Filter data.
- `ORDER BY` – Sort data.
- `LIMIT` – Restrict returned records.

Today we will learn how to modify database records.

## **2. What is CRUD?**

CRUD represents the four basic operations performed on database records.

| Operation  | SQL command | Purpose                 |
| ---------- | ----------- | ----------------------- |
| C – Create | INSERT      | Add new records         |
| R – Read   | SELECT      | Retrieve records        |
| U – Update | UPDATE      | Modify existing records |
| D – Delete | DELETE      | Remove records          |

## **CRUD operations**

**CREATE**

INSERT new customer

**READ**

SELECT customer details

**UPDATE**

Update customer city

**DELETE**

Delete customer record

**Interview definition:**

CRUD refers to Create, Read, Update and Delete operations, which represent the fundamental ways applications interact with database records.

## **3. INSERT – Add new records**

`INSERT` is used to add new records into a database table.

**Syntax:**

```sql
INSERT INTO table_name (column1, column2)
VALUES (value1, value2);
```

### **Example 1: Insert a customer**

```sql
INSERT INTO customers
(name, email, city)
VALUES
('Suresh', 'suresh@gmail.com', 'Mumbai');
```

Since `customer_id` uses AUTO_INCREMENT, MySQL generates it automatically.

### **Example 2: Insert multiple customers**

```sql
INSERT INTO customers
(name, email, city)
VALUES
('Neha', 'neha@gmail.com', 'Pune'),
('Rohit', 'rohit@gmail.com', 'Delhi'),
('Sneha', 'sneha@gmail.com', 'Bangalore');
```

### **Example 3: Insert an order**

```sql
INSERT INTO orders
(customer_id, order_amount, order_status)
VALUES
(1, 4500.00, 'PLACED');
```

### **Verify inserted records**

```sql
SELECT *
FROM customers
WHERE email = 'suresh@gmail.com';
```

**SDET perspective:**

Suppose the API creates a customer successfully.

You should verify:

1. API returns successful status.
2. Customer ID is generated.
3. Customer record exists in the database.
4. Name, email and city are correct.
5. No duplicate customer is created unexpectedly.

## **4. UPDATE – Modify existing records**

`UPDATE` modifies existing records in a database table.

**Syntax:**

```sql
UPDATE table_name
SET column_name = value
WHERE condition;
```

### **Example 1: Update customer city**

```sql
UPDATE customers
SET city = 'Hyderabad'
WHERE customer_id = 1;
```

### **Example 2: Update multiple columns**

```sql
UPDATE customers
SET city = 'Bangalore',
    email = 'rahul_new@gmail.com'
WHERE customer_id = 1;
```

### **Example 3: Update order status**

Imagine an order has been shipped.

```sql
UPDATE orders
SET order_status = 'SHIPPED'
WHERE order_id = 1;
```

### **Important: UPDATE without WHERE**

Consider:

```sql
UPDATE customers
SET city = 'Mumbai';
```

Danger

This updates the city of **every customer** in the table.

Always verify the WHERE condition before executing UPDATE statements.

**SDET interview question: How do you validate an UPDATE API?**

Example API:

```http
PUT /api/customers/101
```

Expected database validation:

```sql
SELECT *
FROM customers
WHERE customer_id = 101;
```

Verify that the updated fields match the API request and response.

Also verify that unrelated fields remain unchanged.

## **5. DELETE – Remove records**

`DELETE` removes records from a table.

**Syntax:**

```sql
DELETE FROM table_name
WHERE condition;
```

### **Example 1: Delete a customer**

```sql
DELETE FROM customers
WHERE customer_id = 5;
```

### **Example 2: Delete a particular order**

```sql
DELETE FROM orders
WHERE order_id = 10;
```

### **Important: DELETE without WHERE**

```sql
DELETE FROM customers;
```

This deletes all records from the customers table.

The table structure remains.

Interview important

**DELETE vs TRUNCATE vs DROP**

| DELETE                            | TRUNCATE                   | DROP                    |
| --------------------------------- | -------------------------- | ----------------------- |
| Deletes selected rows or all rows | Removes all rows           | Removes entire table    |
| Supports WHERE                    | Does not support WHERE     | Not applicable          |
| Table structure remains           | Table structure remains    | Table structure removed |
| DML                               | DDL (MySQL classification) | DDL                     |

Examples:

```sql
-- Delete selected records
DELETE FROM customers
WHERE customer_id = 101;

-- Remove all records
TRUNCATE TABLE customers;

-- Remove the table itself
DROP TABLE customers;
```

**Important:** Foreign key relationships may prevent DELETE or TRUNCATE depending on constraints and database configuration. TRUNCATE is also not interchangeable with DELETE inside a transaction in MySQL.

# **6. Database Constraints**

Constraints are rules applied to table columns to maintain data accuracy and integrity.

Let's understand the most important constraints.

## **6.1 PRIMARY KEY**

Uniquely identifies each record.

```sql
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100)
);
```

Rules:

- Unique values.
- Cannot contain NULL.
- One primary key constraint per table.

## **6.2 FOREIGN KEY**

Establishes relationships between tables.

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,

    FOREIGN KEY (customer_id)
    REFERENCES customers(customer_id)
);
```

It prevents invalid references to non-existing parent records.

## **6.3 NOT NULL**

Ensures that a column cannot contain NULL.

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL
);
```

The employee name is mandatory.

## **6.4 UNIQUE**

Prevents duplicate values in a column or combination of columns.

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    email VARCHAR(150) UNIQUE
);
```

Two users cannot have the same non-NULL email.

Note: MySQL UNIQUE constraints allow multiple NULL values.

## **6.5 DEFAULT**

Provides a default value when no value is supplied for the column.

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    order_status VARCHAR(30) DEFAULT 'PENDING'
);
```

If an order is inserted without specifying its status, the default is PENDING.

## **6.6 CHECK**

Ensures that values satisfy a specified condition.

```sql
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    price DECIMAL(10,2),
    CHECK (price > 0)
);
```

This prevents prices that are zero or negative.

MySQL enforces CHECK constraints in modern MySQL versions (8.0.16 and later).

## **6.7 AUTO_INCREMENT**

Automatically generates numeric values for a column.

```sql
CREATE TABLE categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(100)
);
```

When a record is inserted, MySQL generates the category ID.

## **7. Summary of SQL constraints**

| Constraint     | Purpose                      | Example               |
| -------------- | ---------------------------- | --------------------- |
| PRIMARY KEY    | Unique record identification | customer_id           |
| FOREIGN KEY    | Establish relationship       | customer_id in orders |
| NOT NULL       | Prevent NULL values          | name                  |
| UNIQUE         | Prevent duplicate values     | email                 |
| DEFAULT        | Assign default value         | PENDING               |
| CHECK          | Validate a condition         | price > 0             |
| AUTO_INCREMENT | Generate automatic IDs       | order_id              |

**Interview question: What is the difference between PRIMARY KEY and UNIQUE?**

| Primary Key                 | Unique                               |
| --------------------------- | ------------------------------------ |
| Unique values               | Unique non-NULL values               |
| Cannot be NULL              | Can allow NULL                       |
| One PK constraint per table | Multiple UNIQUE constraints possible |
| Main record identifier      | Enforces uniqueness                  |

# **8. Practical E-commerce database testing**

Now let's combine today's concepts.

Imagine an e-commerce application supports these operations:

1. Create customer.
2. Update customer details.
3. Place an order.
4. Cancel an order.
5. Delete a customer.

As an SDET, you should validate both the API behaviour and the database state.

### **Scenario 1: Customer creation**

API:

```http
POST /api/customers
```

Request:

```json
{
  "name": "Ankit",
  "email": "ankit@gmail.com",
  "city": "Mumbai"
}
```

Database validation:

```sql
SELECT *
FROM customers
WHERE email = 'ankit@gmail.com';
```

Expected: Exactly one matching customer.

### **Scenario 2: Update customer**

API:

```http
PUT /api/customers/101
```

Database validation:

```sql
SELECT name, email, city
FROM customers
WHERE customer_id = 101;
```

Expected: Updated customer information should match the API request.

### **Scenario 3: Delete customer**

API:

```http
DELETE /api/customers/101
```

Database validation:

```sql
SELECT *
FROM customers
WHERE customer_id = 101;
```

Expected: No matching record, assuming the application uses hard deletion.

Some applications use soft deletion instead. In that case, verify a field such as `is_deleted = 1`.

### **Scenario 4: Duplicate email validation**

Try creating two customers with the same email.

Expected:

- First request succeeds.
- Second request is rejected according to application rules.
- Database should not contain duplicate active customer emails.

### **Scenario 5: Foreign key validation**

Try creating an order for a non-existing customer.

```sql
INSERT INTO orders
(customer_id, order_amount, order_status)
VALUES
(99999, 5000, 'PLACED');
```

Expected: Foreign key constraint violation, assuming customer 99999 does not exist.

# **9. Common mistakes SDETs should avoid**

| Mistake                               | Correct approach               |
| ------------------------------------- | ------------------------------ |
| UPDATE without WHERE                  | Use a specific condition       |
| DELETE without WHERE                  | Confirm intended records first |
| Inserting duplicate email             | Validate UNIQUE constraint     |
| Inserting invalid customer ID         | Validate FOREIGN KEY           |
| Assuming API success means DB success | Verify persisted data          |
| Assuming DELETE always removes a row  | Check soft-delete behaviour    |
| Ignoring transaction rollback         | Verify final database state    |

**Real-world interview scenario:**

Interviewer asks:

"An API returns 200 OK after updating an order. How will you verify that the update actually happened?"

Suggested answer:

"I would first validate the API response and then query the database using the order ID. I would compare the updated fields against the request and expected business rules. I would also verify that unrelated fields have not changed and that the update has been persisted correctly."

# **10. Today's coding assignment – CRUD queries**

20-minute practical exercise

Use the existing `customers` and `orders` tables.

Try these 10 exercises.

**Practice questions**

0/10 completed

**Q1. Insert a customer named Karan from Mumbai.**

Show solution

**Q2. Insert two customers in one INSERT statement.**

Show solution

**Q3. Update customer 1's city to Bangalore.**

Show solution

**Q4. Update order 2 status to DELIVERED.**

Show solution

**Q5. Increase order 3 amount by ₹500.**

Show solution

**Q6. Delete order 3.**

Show solution

**Q7. Create a products table with product_id as primary key and product_name as NOT NULL.**

Show solution

**Q8. Add a UNIQUE constraint to the product email? Instead, create a users table with unique email.**

Show solution

**Q9. Create an orders table with a default PENDING status.**

Show solution

**Q10. Create a products table with a CHECK constraint requiring positive prices.**

Show solution

Note: Exercises 7–10 use separate demo table names so that you don't accidentally recreate or overwrite tables from previous exercises. Exercise 8 creates a `users` table independently.

# **11. Important interview questions**

Prepare answers for these:

1. What is CRUD?
2. What is the difference between INSERT and UPDATE?
3. What happens when UPDATE is executed without WHERE?
4. What is the difference between DELETE, TRUNCATE and DROP?
5. What are database constraints?
6. What is the difference between PRIMARY KEY and UNIQUE?
7. What is the purpose of NOT NULL?
8. What is the purpose of DEFAULT?
9. What is the purpose of CHECK?
10. What is AUTO_INCREMENT?
11. What happens when a duplicate primary key is inserted?
12. What happens when a duplicate unique email is inserted?
13. What happens when an invalid foreign key is inserted?
14. How do you validate an INSERT API using SQL?
15. How do you validate an UPDATE API using SQL?
16. How do you validate a DELETE API using SQL?
17. What is the difference between hard delete and soft delete?
18. Why should SDETs validate database constraints?

## **12. Day 3 completion checklist**

**Your progress**

### **0/10**

Understand CRUD operations

Practice INSERT single and multiple records

Practice UPDATE with WHERE

Understand DELETE

Understand DELETE vs TRUNCATE vs DROP

Understand PRIMARY KEY and FOREIGN KEY constraints

Understand NOT NULL and UNIQUE

Understand DEFAULT and CHECK

Practice API-to-database validation

Complete 10 CRUD exercises

**Next lesson: Week 13 Day 4 – SQL Joins: INNER JOIN, LEFT JOIN, RIGHT JOIN and CROSS JOIN.**

We will learn how to retrieve related data from multiple tables, using practical customer-orders and product-orders examples.
