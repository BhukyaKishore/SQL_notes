# Module 2: SQL Command Types (DDL, DML, DQL, DCL, TCL)

##

 📚 Overview

SQL consists of **five major command categories**, each serving a distinct purpose. Understanding when and how to use each is fundamental to SQL mastery.

---

## 🏗️ 1. DDL - Data Definition Language

**Purpose:** Define and modify database structure (schema)

**Commands:** CREATE, ALTER, DROP, TRUNCATE, RENAME

**Key Characteristic:** DDL commands are **auto-committed** (changes are permanent immediately)

### **CREATE - Create Database Objects**

#### **Create Database**
```sql
CREATE DATABASE company_db
    WITH ENCODING 'UTF8'
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8';
```

#### **Create Table**
```sql
CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    hire_date DATE DEFAULT CURRENT_DATE,
    salary DECIMAL(10, 2) CHECK (salary > 0),
    department_id INTEGER,
    
    CONSTRAINT fk_department 
        FOREIGN KEY (department_id) 
        REFERENCES departments(department_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

#### **Create Index**
```sql
-- B-tree index (default)
CREATE INDEX idx_employees_last_name ON employees(last_name);

-- Unique index
CREATE UNIQUE INDEX idx_employees_email ON employees(email);

-- Composite index
CREATE INDEX idx_employees_dept_salary 
    ON employees(department_id, salary DESC);

-- Partial index (PostgreSQL)
CREATE INDEX idx_active_employees 
    ON employees(employee_id) 
    WHERE is_active = TRUE;

-- Full-text search index (PostgreSQL)
CREATE INDEX idx_products_search 
    ON products 
    USING GIN(to_tsvector('english', name || ' ' || description));
```

#### **Create View**
```sql
CREATE VIEW employee_summary AS
SELECT 
    e.employee_id,
    e.first_name || ' ' || e.last_name AS full_name,
    d.name AS department,
    e.salary
FROM employees e
LEFT JOIN departments d ON e.department_id = d.department_id;
```

#### **Create Materialized View** (🐘 PostgreSQL)
```sql
CREATE MATERIALIZED VIEW monthly_sales AS
SELECT 
    DATE_TRUNC('month', order_date) AS month,
    SUM(total_amount) AS total_sales,
    COUNT(*) AS order_count
FROM orders
GROUP BY DATE_TRUNC('month', order_date);

-- Refresh materialized view
REFRESH MATERIALIZED VIEW monthly_sales;
```

### **ALTER - Modify Existing Objects**

#### **Add Column**
```sql
ALTER TABLE employees 
ADD COLUMN phone VARCHAR(20);

-- Add column with default value
ALTER TABLE employees 
ADD COLUMN is_active BOOLEAN DEFAULT TRUE NOT NULL;
```

#### **Modify Column**
```sql
-- Change data type
ALTER TABLE employees 
ALTER COLUMN salary TYPE DECIMAL(12, 2);

-- Change default value
ALTER TABLE employees 
ALTER COLUMN hire_date SET DEFAULT CURRENT_DATE;

-- Add NOT NULL constraint
ALTER TABLE employees 
ALTER COLUMN phone SET NOT NULL;

-- Remove NOT NULL constraint
ALTER TABLE employees 
ALTER COLUMN phone DROP NOT NULL;
```

#### **Rename Column**
```sql
ALTER TABLE employees 
RENAME COLUMN phone TO phone_number;
```

#### **Drop Column**
```sql
ALTER TABLE employees 
DROP COLUMN middle_name;

-- Drop multiple columns
ALTER TABLE employees 
DROP COLUMN fax,
DROP COLUMN pager;
```

#### **Add Constraints**
```sql
-- Add primary key
ALTER TABLE employees 
ADD PRIMARY KEY (employee_id);

-- Add foreign key
ALTER TABLE employees 
ADD CONSTRAINT fk_manager 
    FOREIGN KEY (manager_id) 
    REFERENCES employees(employee_id);

-- Add check constraint
ALTER TABLE employees 
ADD CONSTRAINT check_salary_positive 
    CHECK (salary > 0);

-- Add unique constraint
ALTER TABLE employees 
ADD CONSTRAINT unique_email 
    UNIQUE (email);
```

#### **Drop Constraints**
```sql
ALTER TABLE employees 
DROP CONSTRAINT check_salary_positive;
```

### **DROP - Delete Database Objects**

```sql
-- Drop table
DROP TABLE IF EXISTS employees;

-- Drop table and all dependent objects
DROP TABLE employees CASCADE;

-- Drop database
DROP DATABASE IF EXISTS old_database;

-- Drop index
DROP INDEX idx_employees_last_name;

-- Drop view
DROP VIEW IF EXISTS employee_summary;
```

### **TRUNCATE - Remove All Rows**

```sql
-- Faster than DELETE (doesn't log individual row deletions)
TRUNCATE TABLE employees;

-- Truncate and reset auto-increment
TRUNCATE TABLE employees RESTART IDENTITY;

-- Truncate with cascading to dependent tables
TRUNCATE TABLE customers CASCADE;
```

**💡 TRUNCATE vs DELETE:**
| Aspect | TRUNCATE | DELETE |
|--------|----------|--------|
| Speed | Very fast | Slower (logs each row) |
| WHERE clause | Not allowed | Allowed |
| Triggers | Doesn't fire | Fires |
| Rollback | Cannot rollback (in some DBs) | Can rollback |
| Auto-increment | Resets (optional) | Doesn't reset |

---

## 📝 2. DML - Data Manipulation Language

**Purpose:** Manipulate data within tables

**Commands:** INSERT, UPDATE, DELETE, MERGE (UPSERT)

**Key Characteristic:** DML commands can be **rolled back** (within transactions)

### **INSERT - Add Data**

#### **Single Row Insert**
```sql
INSERT INTO customers (first_name, last_name, email, phone)
VALUES ('John', 'Doe', 'john.doe@email.com', '555-1234');
```

#### **Multiple Rows Insert**
```sql
INSERT INTO products (name, price, category_id, stock_quantity)
VALUES 
    ('Laptop', 999.99, 1, 50),
    ('Mouse', 29.99, 2, 200),
    ('Keyboard', 79.99, 2, 150);
```

#### **Insert from SELECT**
```sql
-- Copy data from another table
INSERT INTO archived_orders (order_id, customer_id, order_date, total_amount)
SELECT order_id, customer_id, order_date, total_amount
FROM orders
WHERE order_date < '2023-01-01';
```

#### **Insert with RETURNING** (🐘 PostgreSQL)
```sql
INSERT INTO customers (first_name, last_name, email)
VALUES ('Jane', 'Smith', 'jane@email.com')
RETURNING customer_id, created_at;
-- Returns: customer_id | created_at
--          1001        | 2026-01-17 10:30:00
```

#### **Insert ON CONFLICT (UPSERT)** (🐘 PostgreSQL)
```sql
-- Insert or update if exists
INSERT INTO products (product_id, name, price, stock_quantity)
VALUES (101, 'Laptop', 999.99, 50)
ON CONFLICT (product_id) 
DO UPDATE SET 
    price = EXCLUDED.price,
    stock_quantity = EXCLUDED.stock_quantity,
    updated_at = CURRENT_TIMESTAMP;
```

### **UPDATE - Modify Data**

#### **Basic Update**
```sql
UPDATE products
SET price = 899.99
WHERE product_id = 101;
```

#### **Update Multiple Columns**
```sql
UPDATE employees
SET 
    salary = salary * 1.10,  -- 10% raise
    updated_at = CURRENT_TIMESTAMP
WHERE department_id = 3;
```

#### **Update with Calculations**
```sql
-- Update based on other columns
UPDATE order_items
SET subtotal = quantity * unit_price;
```

#### **Update from JOIN** (PostgreSQL)
```sql
UPDATE products p
SET stock_quantity = stock_quantity - oi.quantity
FROM order_items oi
WHERE p.product_id = oi.product_id
  AND oi.order_id = 12345;
```

#### **Update with CASE**
```sql
UPDATE employees
SET salary = CASE
    WHEN department_id = 1 THEN salary * 1.15  -- 15% raise for dept 1
    WHEN department_id = 2 THEN salary * 1.10  -- 10% raise for dept 2
    ELSE salary * 1.05                          -- 5% for others
END
WHERE hire_date < '2020-01-01';
```

#### **Update with RETURNING** (🐘 PostgreSQL)
```sql
UPDATE products
SET price = price * 0.9  -- 10% discount
WHERE category_id = 5
RETURNING product_id, name, price;
```

### **DELETE - Remove Data**

#### **Basic Delete**
```sql
DELETE FROM customers
WHERE customer_id = 1001;
```

#### **Delete with Subquery**
```sql
-- Delete customers with no orders
DELETE FROM customers
WHERE customer_id NOT IN (
    SELECT DISTINCT customer_id FROM orders
);
```

#### **Delete with JOIN** (PostgreSQL)
```sql
DELETE FROM order_items oi
USING orders o
WHERE oi.order_id = o.order_id
  AND o.order_date < '2020-01-01';
```

#### **Delete with RETURNING** (🐘 PostgreSQL)
```sql
DELETE FROM products
WHERE stock_quantity = 0
RETURNING product_id, name;
```

### **MERGE / UPSERT - Insert or Update**

#### **PostgreSQL (INSERT ... ON CONFLICT)**
```sql
INSERT INTO inventory (product_id, quantity, last_updated)
VALUES (101, 50, CURRENT_TIMESTAMP)
ON CONFLICT (product_id)
DO UPDATE SET 
    quantity = inventory.quantity + EXCLUDED.quantity,
    last_updated = CURRENT_TIMESTAMP;
```

#### **MySQL (INSERT ... ON DUPLICATE KEY UPDATE)**
```sql
INSERT INTO inventory (product_id, quantity, last_updated)
VALUES (101, 50, NOW())
ON DUPLICATE KEY UPDATE 
    quantity = quantity + VALUES(quantity),
    last_updated = NOW();
```

#### **SQL Server (MERGE)**
```sql
MERGE INTO inventory AS target
USING (SELECT 101 AS product_id, 50 AS quantity) AS source
ON target.product_id = source.product_id
WHEN MATCHED THEN
    UPDATE SET quantity = target.quantity + source.quantity
WHEN NOT MATCHED THEN
    INSERT (product_id, quantity) VALUES (source.product_id, source.quantity);
```

---

## 🔍 3. DQL - Data Query Language

**Purpose:** Query and retrieve data

**Command:** SELECT (and all its clauses)

**Note:** Some classify SELECT as part of DML, but it's functionally distinct.

### **Basic SELECT**
```sql
SELECT * FROM products;

SELECT product_id, name, price FROM products;
```

### **SELECT with Expressions**
```sql
SELECT 
    product_id,
    name,
    price,
    price * 0.9 AS discounted_price,
    ROUND(price * 1.10, 2) AS price_with_tax,
    'Category: ' || category_id AS category_label
FROM products;
```

### **Complete SELECT Syntax**
```sql
SELECT DISTINCT
    column1,
    column2,
    aggregate_function(column3) AS alias
FROM table1
JOIN table2 ON table1.id = table2.foreign_id
WHERE condition
GROUP BY column1, column2
HAVING aggregate_condition
ORDER BY column1 DESC, column2 ASC
LIMIT 10 OFFSET 20;
```

**We'll cover DQL in depth in Modules 4-10.**

---

## 🔐 4. DCL - Data Control Language

**Purpose:** Control access to data

**Commands:** GRANT, REVOKE

### **GRANT - Give Permissions**

#### **Grant Table Privileges**
```sql
-- Grant SELECT permission
GRANT SELECT ON products TO user_readonly;

-- Grant multiple permissions
GRANT SELECT, INSERT, UPDATE ON customers TO user_sales;

-- Grant all permissions
GRANT ALL PRIVILEGES ON orders TO user_admin;

-- Grant on all tables in schema
GRANT SELECT ON ALL TABLES IN SCHEMA public TO user_analyst;
```

#### **Grant Database Privileges**
```sql
GRANT CONNECT ON DATABASE company_db TO user_app;
GRANT CREATE ON DATABASE company_db TO user_developer;
```

#### **Grant with GRANT OPTION**
```sql
-- Allow user to grant permissions to others
GRANT SELECT ON products TO user_manager WITH GRANT OPTION;
```

#### **Grant Execute on Functions/Procedures**
```sql
GRANT EXECUTE ON FUNCTION calculate_discount(DECIMAL) TO user_app;
```

### **REVOKE - Remove Permissions**

```sql
-- Revoke specific permission
REVOKE INSERT ON products FROM user_readonly;

-- Revoke all permissions
REVOKE ALL PRIVILEGES ON customers FROM user_temp;

-- Revoke GRANT OPTION
REVOKE GRANT OPTION FOR SELECT ON products FROM user_manager;
```

### **Roles (Best Practice)**
```sql
-- Create role
CREATE ROLE role_readonly;

-- Grant permissions to role
GRANT SELECT ON ALL TABLES IN SCHEMA public TO role_readonly;

-- Assign role to user
GRANT role_readonly TO user_analyst;

-- Revoke role from user
REVOKE role_readonly FROM user_analyst;
```

---

## 🔄 5. TCL - Transaction Control Language

**Purpose:** Manage transactions (groups of operations)

**Commands:** BEGIN/START TRANSACTION, COMMIT, ROLLBACK, SAVEPOINT

### **BEGIN TRANSACTION**

```sql
-- PostgreSQL
BEGIN;
-- or
START TRANSACTION;

-- MySQL
START TRANSACTION;
-- or
BEGIN;

-- SQL Server
BEGIN TRANSACTION;
```

### **COMMIT - Save Changes**

```sql
BEGIN;
    INSERT INTO accounts (account_id, balance) VALUES (1, 1000);
    INSERT INTO accounts (account_id, balance) VALUES (2, 500);
COMMIT;  -- Changes are now permanent
```

### **ROLLBACK - Undo Changes**

```sql
BEGIN;
    UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;
    
    -- Oops, something went wrong
    ROLLBACK;  -- All changes undone, back to state before BEGIN
```

### **SAVEPOINT - Partial Rollback**

```sql
BEGIN;
    INSERT INTO orders (customer_id, total_amount) VALUES (1, 100);
    
    SAVEPOINT sp1;
    
    INSERT INTO order_items (order_id, product_id, quantity) VALUES (1, 101, 5);
    
    SAVEPOINT sp2;
    
    INSERT INTO order_items (order_id, product_id, quantity) VALUES (1, 102, 3);
    
    -- Rollback to sp2 (undo last insert only)
    ROLLBACK TO SAVEPOINT sp2;
    
    -- Rollback to sp1 (undo all order_items inserts)
    ROLLBACK TO SAVEPOINT sp1;
    
COMMIT;  -- Only the order insert is committed
```

### **Transaction Isolation Levels**

```sql
-- Set isolation level
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

BEGIN;
    -- Your queries
COMMIT;
```

**Isolation Levels:**
| Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|-------|------------|---------------------|--------------|
| **READ UNCOMMITTED** | ✅ Possible | ✅ Possible | ✅ Possible |
| **READ COMMITTED** | ❌ Prevented | ✅ Possible | ✅ Possible |
| **REPEATABLE READ** | ❌ Prevented | ❌ Prevented | ✅ Possible |
| **SERIALIZABLE** | ❌ Prevented | ❌ Prevented | ❌ Prevented |

**💡 Default:** READ COMMITTED (PostgreSQL, SQL Server), REPEATABLE READ (MySQL)

### **Autocommit Mode**

```sql
-- Check autocommit (PostgreSQL)
SHOW autocommit;

-- Disable autocommit
SET autocommit = OFF;

-- Enable autocommit (default in most systems)
SET autocommit = ON;
```

---

## 🎯 Real-World Examples

### **Example 1: Safe Money Transfer**
```sql
BEGIN;
    -- Deduct from source account
    UPDATE accounts 
    SET balance = balance - 500 
    WHERE account_id = 1;
    
    -- Check if balance is sufficient
    IF (SELECT balance FROM accounts WHERE account_id = 1) < 0 THEN
        ROLLBACK;
        RAISE EXCEPTION 'Insufficient funds';
    END IF;
    
    -- Add to destination account
    UPDATE accounts 
    SET balance = balance + 500 
    WHERE account_id = 2;
    
COMMIT;
```

### **Example 2: Bulk Data Migration**
```sql
BEGIN;
    -- Create backup
    CREATE TABLE customers_backup AS 
    SELECT * FROM customers;
    
    -- Truncate original
    TRUNCATE TABLE customers;
    
    -- Import new data
    COPY customers FROM '/path/to/new_data.csv' CSV HEADER;
    
    -- Validate
    IF (SELECT COUNT(*) FROM customers) < 1000 THEN
        ROLLBACK;  -- Restore from backup
        RAISE EXCEPTION 'Data validation failed';
    END IF;
    
    -- Drop backup
    DROP TABLE customers_backup;
    
COMMIT;
```

### **Example 3: Create User with Permissions**
```sql
-- Create user
CREATE USER app_user WITH PASSWORD 'secure_password';

-- Grant connection
GRANT CONNECT ON DATABASE ecommerce TO app_user;

-- Grant schema usage
GRANT USAGE ON SCHEMA public TO app_user;

-- Grant table permissions
GRANT SELECT, INSERT, UPDATE ON customers, orders, order_items TO app_user;
GRANT SELECT ON products, categories TO app_user;

-- Grant sequence permissions (for SERIAL columns)
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO app_user;
```

---

## 💼 Pro Tips (30+ Years Experience)

### **Tip 1: Always Use Transactions for DML**
```sql
-- ❌ Don't do this in production
UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;
-- If second update fails, money is lost!

-- ✅ Do this
BEGIN;
    UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;
COMMIT;
```

### **Tip 2: Use RETURNING for Audit Logs**
```sql
INSERT INTO audit_log (table_name, action, old_value, new_value, timestamp)
SELECT 
    'products' AS table_name,
    'UPDATE' AS action,
    old_price AS old_value,
    new_price AS new_value,
    CURRENT_TIMESTAMP
FROM (
    UPDATE products
    SET price = price * 0.9
    WHERE category_id = 5
    RETURNING product_id, 
              LAG(price) OVER () AS old_price, 
              price AS new_price
) AS changes;
```

### **Tip 3: Use CHECK Constraints to Prevent Bad Data**
```sql
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    order_date DATE NOT NULL DEFAULT CURRENT_DATE,
    ship_date DATE,
    total_amount DECIMAL(10, 2) NOT NULL,
    
    -- Constraint: ship_date cannot be before order_date
    CONSTRAINT check_ship_after_order 
        CHECK (ship_date IS NULL OR ship_date >= order_date),
    
    -- Constraint: total_amount must be positive
    CONSTRAINT check_positive_total 
        CHECK (total_amount > 0)
);
```

### **Tip 4: Always Use IF EXISTS / IF NOT EXISTS**
```sql
-- ❌ Can fail if table exists
CREATE TABLE employees (...);

-- ✅ Safe
CREATE TABLE IF NOT EXISTS employees (...);

-- ❌ Can fail if table doesn't exist
DROP TABLE old_table;

-- ✅ Safe
DROP TABLE IF EXISTS old_table;
```

---

## 📝 Summary

### **Command Categories:**

| Category | Purpose | Commands | Rollback? |
|----------|---------|----------|-----------|
| **DDL** | Define structure | CREATE, ALTER, DROP, TRUNCATE | ❌ No (auto-commit) |
| **DML** | Manipulate data | INSERT, UPDATE, DELETE, MERGE | ✅ Yes (in transaction) |
| **DQL** | Query data | SELECT | N/A (read-only) |
| **DCL** | Control access | GRANT, REVOKE | ❌ No |
| **TCL** | Control transactions | BEGIN, COMMIT, ROLLBACK, SAVEPOINT | N/A (controls rollback) |

### **Key Takeaways:**
1. **DDL changes are immediate** - be careful!
2. **Always use transactions** for critical DML operations
3. **TRUNCATE is faster than DELETE** but cannot be filtered
4. **Use UPSERT** (INSERT ... ON CONFLICT) for idempotent operations
5. **Isolation levels** balance consistency vs performance

---

**Next Module:** [03-Data Types and Constraints](03-data-types-and-constraints.md) →
