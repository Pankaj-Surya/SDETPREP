# **Week 13 – Day 1: Relational Database, Tables, Primary Key and Foreign Key**



Week 13 · Day 1

MySQL + Database Testing



**Today's goal:** Understand how relational databases store data, how tables are connected, and how to create database tables using primary and foreign keys.

We will use our continuous **e-commerce application** example throughout this week.

## **1. What is a database?**

A database is an organized collection of data that can be stored, managed, retrieved and updated.

For example, an e-commerce application needs to store:

- Customer information
- Product information
- Orders
- Payments
- Shopping cart details

Instead of storing everything in one place, we organize the data into multiple tables.

**Interview definition:**

A database is an organized collection of related data that allows applications to efficiently store, retrieve, update and manage information.

## **2. What is a relational database (RDBMS)?**

RDBMS stands for Relational Database Management System.

It stores data in tables consisting of rows and columns. Different tables can be connected through relationships using keys.

Examples:

- MySQL
- PostgreSQL
- Oracle Database
- Microsoft SQL Server

**Example: E-commerce database**

[Data Modelling For Beginners - The Data School](https://images.openai.com/static-rsc-4/fvAbbHHCCbhE2Y5znmL1TGpgbQXNnmX_23KAVV5egBZxYki-i11m0cMkjA1dDxXXnskW1xu2ggwlWq23fY4CitrrjCZmN6iDHUqFEYw6Kyl40jUXS6r7xSlsnFNQUW3TUShR4GvzsmarCeVffnGUer3IfcsGDukJGgwsbWM9_mg?purpose=inline)

[thedataschool.co.uk](https://www.thedataschool.co.uk/rosh-khan/data-modelling-for-beginners/?utm_source=chatgpt.com)

Our database will have these tables:

| Table       | Purpose                             |
| ----------- | ----------------------------------- |
| customers   | Stores customer information         |
| products    | Stores product information          |
| orders      | Stores customer orders              |
| order_items | Stores products belonging to orders |
| payments    | Stores payment information          |

**Interview question: What is the difference between a database and a table?**

- Database: Collection of related tables.
- Table: Collection of related records organized into rows and columns.

## **3. Understanding tables, rows and columns**

Let's take a `customers` table.

| customer_id | name  | email            | city   |
| ----------- | ----- | ---------------- | ------ |
| 101         | Rahul | rahul\@gmail.com | Mumbai |
| 102         | Amit  | amit\@gmail.com  | Pune   |
| 103         | Priya | priya\@gmail.com | Delhi  |

- **Table:** Customers
- **Column:** customer_id, name, email, city
- **Row:** One complete customer record.
- **Cell:** One individual value, such as Rahul.

**Interview question: What is a record?**

A record is one complete row in a database table representing a single entity.

Example: Rahul's complete customer information is one record.

## **4. What is a Primary Key?**

A Primary Key uniquely identifies every record in a table.

For example:

| customer_id (PK) | name  | email            |
| ---------------- | ----- | ---------------- |
| 101              | Rahul | rahul\@gmail.com |
| 102              | Amit  | amit\@gmail.com  |
| 103              | Priya | priya\@gmail.com |

Here, `customer_id` is the Primary Key.

### **Primary Key rules**

1. Must contain unique values.
2. Cannot contain NULL values.
3. A table can have only one primary key constraint.
4. A primary key can consist of multiple columns (composite primary key).

**Example:**

Two customers cannot have the same customer_id.

```sql
customer_id | name
------------|------
101         | Rahul
102         | Amit
101         | Priya  -- Not allowed
```

**Interview definition:**

A primary key is a column or combination of columns that uniquely identifies each record in a database table and cannot contain NULL values.

## **5. What is a Foreign Key?**

A Foreign Key establishes a relationship between two tables.

It references a Primary Key or another eligible unique key in another table.

Consider two tables:

**Customers**

| customer_id (PK) | name  |
| ---------------- | ----- |
| 101              | Rahul |
| 102              | Amit  |
| 103              | Priya |

**Orders**

| order_id (PK) | customer_id (FK) | amount |
| ------------- | ---------------- | ------ |
| 501           | 101              | 2000   |
| 502           | 102              | 3500   |
| 503           | 101              | 1500   |

Here:

- `customers.customer_id` is the Primary Key.
- `orders.order_id` is the Primary Key.
- `orders.customer_id` is the Foreign Key.

Why?

Because `orders.customer_id` references `customers.customer_id`.

[Databases & Relational Models: The Foundation of SQL - Euron Daily | Euron Community](https://images.openai.com/static-rsc-4/RxDY06seGrsBwu9zX67SB7pksEmzxF6DePiZJk4tOHVJIjzqMwdRmHsRDlLRmmF8RtGinB_G2TcxhAPDXPmQWvpagXpdc_rWvRMOrGzixbP-IVW_YMPKBml1AU5oZNOOgQRFwArEj_Jk1US16GJ7JH7w3J-T7w-Dw8zRAQou1_Q?purpose=inline)

[euron.one](https://euron.one/community/posts/d487d8c2-3823-441d-9ca1-1ba2b24af611?utm_source=chatgpt.com)

### **Important Foreign Key rules**

1. A foreign key can contain duplicate values.
2. A foreign key can contain NULL values unless restricted by NOT NULL.
3. A foreign key maintains referential integrity.
4. A foreign key prevents referencing a non-existing parent record when the constraint is enforced.

**Example:**

Suppose customer 999 does not exist.

Trying to insert an order for customer 999 should fail because the referenced customer does not exist.

**Interview definition:**

A foreign key is a column or group of columns that establishes a relationship between tables by referencing a primary or eligible unique key in another table.

## **6. Primary Key vs Foreign Key**

| Primary Key                 | Foreign Key                       |
| --------------------------- | --------------------------------- |
| Uniquely identifies records | Establishes relationships         |
| Must be unique              | Duplicates are allowed            |
| Cannot be NULL              | Can be NULL unless restricted     |
| One PK constraint per table | Multiple FK constraints possible  |
| Identifies a record         | References a key in another table |

**Common interview question: Can a table have multiple foreign keys?**

Yes.

For example, an `orders` table can have:

- customer_id → customers table
- shipping_address_id → addresses table
- coupon_id → coupons table

## **7. Practical: Create sample MySQL tables**

Now let's implement this using MySQL.

We will create a small e-commerce database.

### **Step 1: Create a database**

```sql
CREATE DATABASE ecommerce_db;

USE ecommerce_db;
```

### **Step 2: Create customers table**

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    city VARCHAR(50)
);
```

Explanation:

- `INT`: Integer data type.
- `PRIMARY KEY`: Unique identifier.
- `AUTO_INCREMENT`: Automatically generates IDs.
- `VARCHAR(100)`: Stores text up to 100 characters.
- `NOT NULL`: Value is mandatory.
- `UNIQUE`: Prevents duplicate email values.

### **Step 3: Create orders table**

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_amount DECIMAL(10,2),
    order_status VARCHAR(30),

    FOREIGN KEY (customer_id)
    REFERENCES customers(customer_id)
);
```

Notice that `customer_id` connects the orders table to customers.

### **Step 4: Insert sample records**

```sql
INSERT INTO customers (name, email, city)
VALUES
('Rahul', 'rahul@gmail.com', 'Mumbai'),
('Amit', 'amit@gmail.com', 'Pune'),
('Priya', 'priya@gmail.com', 'Delhi');
```

Insert orders:

```sql
INSERT INTO orders
(customer_id, order_amount, order_status)
VALUES
(1, 2000.00, 'PLACED'),
(2, 3500.00, 'SHIPPED'),
(1, 1500.00, 'DELIVERED');
```

### **Step 5: Verify the tables**

```sql
SHOW TABLES;

DESCRIBE customers;

DESCRIBE orders;

SELECT * FROM customers;

SELECT * FROM orders;
```

Expected relationship:

**CUSTOMERS**

Parent table

`customer_id` — Primary Key

`name`

`email`

One customer can have multiple orders (1:N)

**ORDERS**

Child table

`order_id` — Primary Key

`customer_id` — Foreign Key

`order_amount`

## **8. SDET Interview Perspective: Database Testing**

Now let's understand why database knowledge matters for an SDET.

Imagine a customer places an order through an e-commerce application.

The application shows:

- Order ID: 501
- Customer ID: 101
- Amount: ₹2,000
- Status: PLACED

As an SDET, you should verify that the correct information is stored in the database.

### **Database testing scenarios**

| Scenario                                 | Expected result             |
| ---------------------------------------- | --------------------------- |
| Create order for existing customer       | Order inserted              |
| Create order for non-existing customer   | Foreign key violation       |
| Insert duplicate customer ID             | Primary key violation       |
| Insert NULL customer ID                  | NOT NULL violation          |
| Insert duplicate email                   | UNIQUE constraint violation |
| Create multiple orders for same customer | Allowed                     |

### **Practical SDET validation**

Suppose the API returns:

```json
{
  "orderId": 501,
  "customerId": 101,
  "amount": 2000,
  "status": "PLACED"
}
```

Run the following SQL query:

```sql
SELECT
    order_id,
    customer_id,
    order_amount,
    order_status
FROM orders
WHERE order_id = 501;
```

Verify:

1. Does the order exist?
2. Is customer_id correct?
3. Is the amount correct?
4. Is the order status correct?

This is an example of **API-to-database validation**.

## **9. Today's interview questions**

Try answering these without looking at the explanations.

1. What is a database?
2. What is an RDBMS?
3. What is the difference between a database and a table?
4. What are rows and columns?
5. What is a Primary Key?
6. What is a Foreign Key?
7. Can a Primary Key contain NULL?
8. Can a Foreign Key contain duplicate values?
9. What is referential integrity?
10. What is the difference between Primary Key and Unique Key?
11. Can one table have multiple foreign keys?
12. What happens if you insert a foreign key value that does not exist in the parent table?
13. What is a composite primary key?
14. Why do SDETs need database testing?
15. How would you validate that an API-created order is correctly stored in MySQL?

## **10. Your practical assignment**

Today's 20-minute coding task

Create these two tables independently:

**Table 1: employees**

| Column      | Data type    | Constraint                  |
| ----------- | ------------ | --------------------------- |
| employee_id | INT          | Primary Key, Auto Increment |
| name        | VARCHAR(100) | NOT NULL                    |
| email       | VARCHAR(150) | UNIQUE                      |
| department  | VARCHAR(50)  | —                           |

**Table 2: employee_projects**

| Column       | Data type    | Constraint                  |
| ------------ | ------------ | --------------------------- |
| project_id   | INT          | Primary Key, Auto Increment |
| employee_id  | INT          | Foreign Key                 |
| project_name | VARCHAR(100) | NOT NULL                    |

Your tasks:

- Create both tables.
- Insert 3 employees.
- Insert 4 employee-project records.
- Verify records using SELECT.
- Try inserting a project for a non-existing employee.
- Try inserting a duplicate employee email.
- Observe the database errors.

## **11. Quick revision notes**

| Concept               | Remember                                   |
| --------------------- | ------------------------------------------ |
| Database              | Collection of organized data               |
| RDBMS                 | Database system based on relational tables |
| Table                 | Rows + Columns                             |
| Row                   | One record                                 |
| Column                | One attribute                              |
| Primary Key           | Unique record identification               |
| Foreign Key           | Relationship between tables                |
| Referential Integrity | Maintains valid relationships              |
| UNIQUE                | Prevents duplicate values                  |
| NOT NULL              | Prevents missing values                    |

## **Today's completion checklist**

**Week 13 Day 1 progress**

### **0/7**

Understand relational databases and RDBMS

Understand tables, rows and columns

Understand Primary Key and Foreign Key

Understand one-to-many relationships

Create customers and orders tables

Practice database testing scenarios

Answer the 15 interview questions

**Next lesson: Week 13 Day 2 – SELECT, WHERE, ORDER BY, LIMIT and Filtering.**

We will write 10 practical SQL queries using our e-commerce database.
