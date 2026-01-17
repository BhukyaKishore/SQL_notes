# Module 1: Introduction to SQL and Relational Databases

## Welcome to SQL Mastery

Welcome! I'm your guide with 30+ years of SQL development experience. Let's build a rock-solid foundation that will serve you throughout your career.

---

## 📚 What is SQL?

**SQL (Structured Query Language)** is a standardized programming language designed for managing and manipulating relational databases.

### **Key Facts:**
- **Created:** 1970s at IBM (originally called SEQUEL)
- **Standardized:** ANSI/ISO standard since 1986
- **Purpose:** Query, insert, update, and delete data in relational databases
- **Paradigm:** Declarative (you specify WHAT you want, not HOW to get it)

### **SQL vs NoSQL**
| Aspect | SQL (Relational) | NoSQL |
|--------|----------|-------|
| **Structure** | Fixed schema, tables | Flexible schema, documents/key-value |
| **Scalability** | Vertical (bigger servers) | Horizontal (more servers) |
| **Transactions** | ACID compliance | Eventually consistent |
| **Use Case** | Structured data, complex queries | Unstructured data, simple queries |
| **Examples** | PostgreSQL, MySQL, Oracle | MongoDB, Cassandra, Redis |

---

## 🗄️ What is a Relational Database?

A **relational database** stores data in **tables** (relations) with **rows** (tuples) and **columns** (attributes).

### **Core Concepts:**

```
DATABASE: sql_mastery
│
├── TABLE: customers
│   ├── COLUMN: customer_id (Primary Key)
│   ├── COLUMN: name
│   ├── COLUMN: email
│   └── COLUMN: created_at
│
├── TABLE: orders
│   ├── COLUMN: order_id (Primary Key)
│   ├── COLUMN: customer_id (Foreign Key → customers.customer_id)
│   ├── COLUMN: order_date
│   └── COLUMN: total_amount
│
└── TABLE: order_items
    ├── COLUMN: item_id (Primary Key)
    ├── COLUMN: order_id (Foreign Key → orders.order_id)
    ├── COLUMN: product_id
    ├── COLUMN: quantity
    └── COLUMN: price
```

### **Relational Model Terminology:**

| Formal Term | Common Term | Example |
|-------------|-------------|---------|
| **Relation** | Table | `customers` |
| **Tuple** | Row/Record | One customer's data |
| **Attribute** | Column/Field | `customer_id`, `name` |
| **Domain** | Data Type | INTEGER, VARCHAR, DATE |
| **Degree** | Number of columns | 4 columns in `customers` |
| **Cardinality** | Number of rows | 1,000 customers |

---

## 🔑 Keys and Relationships

### **1. Primary Key**
- Uniquely identifies each row
- Cannot be NULL
- Only one per table
- Enforces entity integrity

```sql
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,  -- Auto-incrementing primary key
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL
);
```

### **2. Foreign Key**
- References a primary key in another table
- Enforces referential integrity
- Can be NULL (optional relationship)

```sql
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10, 2),
    
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
        ON DELETE CASCADE  -- Delete orders when customer is deleted
        ON UPDATE CASCADE  -- Update orders when customer_id changes
);
```

### **3. Composite Key**
- Primary key consisting of multiple columns
- Used when no single column uniquely identifies a row

```sql
CREATE TABLE order_items (
    order_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL,
    price DECIMAL(10, 2),
    
    PRIMARY KEY (order_id, product_id),  -- Composite key
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);
```

### **4. Candidate Key**
- Column(s) that could serve as primary key
- Example: Both `customer_id` and `email` could be primary keys

### **5. Surrogate Key vs Natural Key**

| Type | Description | Example | Pros | Cons |
|------|-------------|---------|------|------|
| **Surrogate** | Artificial identifier | `customer_id` (auto-increment) | Stable, never changes | No business meaning |
| **Natural** | Business identifier | `email`, `ssn` | Has meaning | May change, privacy concerns |

**💡 Pro Tip:** Always use surrogate keys as primary keys. Natural keys can be UNIQUE constraints.

---

## 🔗 Relationship Types

### **1. One-to-One (1:1)**
One record in Table A relates to one record in Table B.

```sql
-- Example: Employee and Employee Details
CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(255)
);

CREATE TABLE employee_details (
    employee_id INTEGER PRIMARY KEY,  -- Also a foreign key
    ssn CHAR(11),
    date_of_birth DATE,
    
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id)
);
```

### **2. One-to-Many (1:N)**
One record in Table A relates to many records in Table B.

```sql
-- Example: Customer and Orders
-- One customer can have many orders
-- Shown in earlier examples
```

### **3. Many-to-Many (M:N)**
Many records in Table A relate to many records in Table B.
Requires a **junction table** (associative entity).

```sql
-- Example: Students and Courses
CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE courses (
    course_id SERIAL PRIMARY KEY,
    title VARCHAR(200)
);

-- Junction table
CREATE TABLE enrollments (
    student_id INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    enrollment_date DATE DEFAULT CURRENT_DATE,
    grade VARCHAR(2),
    
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
```

---

## 📐 Database Normalization

**Normalization** is the process of organizing data to reduce redundancy and improve data integrity.

### **Why Normalize?**
✅ Eliminate data redundancy  
✅ Ensure data consistency  
✅ Improve data integrity  
✅ Simplify queries (sometimes)  

❌ May require more JOINs  
❌ Can impact performance (denormalization may be needed)  

### **Normal Forms**

#### **1st Normal Form (1NF)**
- **Rule:** Each column contains atomic (indivisible) values
- **Rule:** Each row is unique (has primary key)
- **Rule:** No repeating groups

**❌ Violates 1NF:**
```sql
CREATE TABLE orders_bad (
    order_id INTEGER,
    customer_name VARCHAR(100),
    products VARCHAR(500)  -- "Apple, Banana, Orange" - NOT atomic!
);
```

**✅ Satisfies 1NF:**
```sql
CREATE TABLE orders (
    order_id INTEGER PRIMARY KEY,
    customer_name VARCHAR(100)
);

CREATE TABLE order_items (
    order_id INTEGER,
    product_name VARCHAR(100),
    PRIMARY KEY (order_id, product_name)
);
```

#### **2nd Normal Form (2NF)**
- **Rule:** Must be in 1NF
- **Rule:** All non-key columns fully depend on the primary key (no partial dependencies)

**❌ Violates 2NF:**
```sql
CREATE TABLE order_items (
    order_id INTEGER,
    product_id INTEGER,
    product_name VARCHAR(100),  -- Depends only on product_id, not full key
    quantity INTEGER,
    PRIMARY KEY (order_id, product_id)
);
```

**✅ Satisfies 2NF:**
```sql
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    product_name VARCHAR(100)
);

CREATE TABLE order_items (
    order_id INTEGER,
    product_id INTEGER,
    quantity INTEGER,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

#### **3rd Normal Form (3NF)**
- **Rule:** Must be in 2NF
- **Rule:** No transitive dependencies (non-key columns depend only on primary key)

**❌ Violates 3NF:**
```sql
CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    department_id INTEGER,
    department_name VARCHAR(100),  -- Depends on department_id, not employee_id
    department_location VARCHAR(100)  -- Transitive dependency
);
```

**✅ Satisfies 3NF:**
```sql
CREATE TABLE departments (
    department_id INTEGER PRIMARY KEY,
    department_name VARCHAR(100),
    location VARCHAR(100)
);

CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    department_id INTEGER,
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);
```

#### **Higher Normal Forms (Brief)**

- **BCNF (Boyce-Codd):** Stricter version of 3NF
- **4NF:** No multi-valued dependencies
- **5NF:** No join dependencies

**💡 Pro Tip:** For 99% of applications, 3NF is sufficient. Over-normalization can hurt performance.

---

## 🎯 ACID Properties

Relational databases guarantee **ACID** properties for transactions:

### **A - Atomicity**
- Transactions are "all or nothing"
- Either all operations succeed, or all fail

```sql
BEGIN TRANSACTION;
    UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
    UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;
COMMIT;  -- Both updates succeed together, or both fail
```

### **C - Consistency**
- Database moves from one valid state to another
- All constraints are enforced

```sql
-- Constraint: balance cannot be negative
ALTER TABLE accounts ADD CONSTRAINT check_balance CHECK (balance >= 0);

-- This transaction will fail if it violates the constraint
UPDATE accounts SET balance = balance - 1000 WHERE account_id = 1;
-- ERROR: constraint violation
```

### **I - Isolation**
- Concurrent transactions don't interfere with each other
- Controlled by isolation levels (covered in Module 12)

### **D - Durability**
- Once committed, changes are permanent (survive system crashes)
- Ensured by write-ahead logging (WAL)

---

## 🏗️ Sample Database Schema

Let's create a complete e-commerce database that we'll use throughout this course:

```sql
-- Create database
CREATE DATABASE ecommerce;

-- Connect to database
\c ecommerce;  -- PostgreSQL syntax

-- Categories table
CREATE TABLE categories (
    category_id SERIAL PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Products table
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    category_id INTEGER NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL CHECK (price >= 0),
    stock_quantity INTEGER DEFAULT 0 CHECK (stock_quantity >= 0),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

-- Customers table
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    phone VARCHAR(20),
    address TEXT,
    city VARCHAR(100),
    state VARCHAR(50),
    zip_code VARCHAR(10),
    country VARCHAR(50) DEFAULT 'USA',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Orders table
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20) DEFAULT 'pending' 
        CHECK (status IN ('pending', 'processing', 'shipped', 'delivered', 'cancelled')),
    total_amount DECIMAL(10, 2),
    shipping_address TEXT,
    
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- Order items table
CREATE TABLE order_items (
    order_item_id SERIAL PRIMARY KEY,
    order_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10, 2) NOT NULL,
    subtotal DECIMAL(10, 2) GENERATED ALWAYS AS (quantity * unit_price) STORED,
    
    FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

-- Departments table
CREATE TABLE departments (
    department_id SERIAL PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL,
    location VARCHAR(100),
    budget DECIMAL(12, 2)
);

-- Employees table
CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    department_id INTEGER,
    manager_id INTEGER,  -- Self-referencing foreign key (hierarchical)
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    hire_date DATE NOT NULL,
    salary DECIMAL(10, 2) CHECK (salary > 0),
    
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id)
);

-- Insert sample data (covered in Module 2)
```

---

## 🧠 Key Concepts to Remember

### **1. SQL is Declarative**
You specify **what** you want, not **how** to get it.

```sql
-- You say WHAT you want
SELECT name, price 
FROM products 
WHERE price > 100;

-- Database engine figures out HOW:
-- - Which index to use
-- - What order to filter
-- - How to access data
```

### **2. Sets, Not Loops**
SQL operates on **sets of data**, not individual rows.

```sql
-- ❌ Don't think like this (procedural)
-- FOR each product:
--     IF price > 100:
--         SELECT it

-- ✅ Think like this (set-based)
SELECT * FROM products WHERE price > 100;
```

### **3. NULL is Special**
- NULL means "unknown" or "missing"
- NULL ≠ 0, NULL ≠ empty string
- NULL in comparisons returns NULL (not true/false)

```sql
SELECT * FROM products WHERE price = NULL;   -- ❌ Returns nothing
SELECT * FROM products WHERE price IS NULL;  -- ✅ Correct
```

### **4. Referential Integrity**
Foreign keys maintain consistency between related tables.

```sql
-- This will fail because customer_id 9999 doesn't exist
INSERT INTO orders (customer_id, total_amount) 
VALUES (9999, 100.00);
-- ERROR: violates foreign key constraint
```

---

## 💼 Real-World Lessons (30+ Years of Experience)

### **Lesson 1: Design Before Coding**
> "I've seen projects fail because developers jumped into coding without proper database design."

- Spend 20% of project time on database design
- Draw ER diagrams
- Normalize, then selectively denormalize
- Define all constraints upfront

### **Lesson 2: Always Use Foreign Keys**
> "Every time I've seen data corruption, it's because someone skipped foreign keys."

```sql
-- ❌ Don't do this
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INTEGER  -- No foreign key = data corruption waiting to happen
);

-- ✅ Do this
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

### **Lesson 3: Use SERIAL/AUTO_INCREMENT for IDs**
> "Never, ever manually assign ID values in application code."

```sql
-- ✅ Let the database handle it
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,  -- Database assigns values
    name VARCHAR(200)
);

-- Insert without specifying product_id
INSERT INTO products (name) VALUES ('Widget');
```

### **Lesson 4: Plan for Growth**
> "Design for 100x your current data size."

- Add indexes from the start
- Use appropriate data types (don't use VARCHAR(max) for everything)
- Consider partitioning early for time-series data

---

## 🎯 Practice Exercises

### **Exercise 1: Design a Library Database**
Create tables for:
- Books (ISBN, title, author, publication year)
- Authors (can write multiple books)
- Members (library card number, name, address)
- Borrowing records (who borrowed what, when)

**Requirements:**
- Use appropriate primary and foreign keys
- Normalize to 3NF
- Add constraints (books can't be borrowed if not available)

### **Exercise 2: Identify Normal Form Violations**
Review the following table and identify which normal form(s) it violates:

```sql
CREATE TABLE student_courses (
    student_id INTEGER,
    student_name VARCHAR(100),
    course_id INTEGER,
    course_name VARCHAR(200),
    instructor_name VARCHAR(100),
    instructor_email VARCHAR(255),
    grade VARCHAR(2),
    PRIMARY KEY (student_id, course_id)
);
```

### **Exercise 3: Define Relationships**
For the e-commerce schema above, answer:
1. What type of relationship exists between customers and orders?
2. What type of relationship exists between orders and products?
3. Why is order_items table necessary?

---

## 📝 Summary

### **What We Covered:**
✅ SQL fundamentals and history  
✅ Relational database concepts  
✅ Keys (primary, foreign, composite, candidate)  
✅ Relationships (1:1, 1:N, M:N)  
✅ Normalization (1NF, 2NF, 3NF)  
✅ ACID properties  
✅ Sample e-commerce database schema  

### **Key Takeaways:**
1. SQL is a **declarative** language for relational databases
2. **Normalization** reduces redundancy but may require more JOINs
3. **Foreign keys** are non-negotiable for data integrity
4. **ACID** properties ensure reliable transactions
5. Good database design is 80% of success

### **Next Steps:**
Move to **[Module 2: SQL Command Types](02-sql-command-types.md)** to learn DDL, DML, DQL, DCL, and TCL in depth.

---

## 🔗 Resources

- [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [Database Normalization Explained](https://www.guru99.com/database-normalization.html)
- [SQL Standard Documentation](https://www.iso.org/standard/63555.html)

---

**Next Module:** [02-SQL Command Types](02-sql-command-types.md) →
