# Module 4: Basic Queries and Filtering

## 📚 Overview

The SELECT statement is the foundation of SQL. Master this, and you've mastered 80% of SQL.

---

## 🎯 SELECT Statement Anatomy

```sql
SELECT [DISTINCT] column1, column2, ...
FROM table_name
WHERE condition
ORDER BY column [ASC|DESC]
LIMIT n OFFSET m;
```

---

## 📝 Basic SELECT

### **Select All Columns**
```sql
SELECT * FROM products;
```

**💡 Pro Tip:** Avoid `SELECT *` in production! Specify columns for:
- Better performance
- Clear intent
- Avoid breaking changes when schema changes

### **Select Specific Columns**
```sql
SELECT product_id, name, price 
FROM products;
```

### **Column Aliases**
```sql
SELECT 
    product_id AS id,
    name AS product_name,
    price AS current_price,
    price * 1.10 AS price_with_tax
FROM products;
```

### **Literals and Expressions**
```sql
SELECT 
    first_name,
    last_name,
    'Customer' AS type,  -- String literal
    2026 AS current_year,  -- Numeric literal
    first_name || ' ' || last_name AS full_name,  -- String concatenation
    salary * 12 AS annual_salary  -- Calculation
FROM employees;
```

---

## 🔍 WHERE Clause - Filtering Rows

### **Comparison Operators**
```sql
-- Equal
SELECT * FROM products WHERE price = 99.99;

-- Not equal
SELECT * FROM products WHERE price != 99.99;
SELECT * FROM products WHERE price <> 99.99;  -- Same as !=

-- Greater than / Less than
SELECT * FROM products WHERE price > 100;
SELECT * FROM products WHERE stock_quantity < 10;

-- Greater than or equal / Less than or equal
SELECT * FROM products WHERE price >= 50;
SELECT * FROM products WHERE created_at <= '2025-12-31';
```

### **Logical Operators**
```sql
-- AND - All conditions must be true
SELECT * FROM products 
WHERE price > 50 AND stock_quantity > 0;

-- OR - Any condition must be true
SELECT * FROM products 
WHERE category_id = 1 OR category_id = 2;

-- NOT - Negation
SELECT * FROM products 
WHERE NOT (price > 1000);
```

### **BETWEEN - Range**
```sql
-- Inclusive range
SELECT * FROM products 
WHERE price BETWEEN 50 AND 200;
-- Same as: price >= 50 AND price <= 200

-- Date range
SELECT * FROM orders 
WHERE order_date BETWEEN '2025-01-01' AND '2025-12-31';

-- NOT BETWEEN
SELECT * FROM products 
WHERE price NOT BETWEEN 100 AND 500;
```

### **IN - List of Values**
```sql
SELECT * FROM products 
WHERE category_id IN (1, 2, 3);
-- Same as: category_id = 1 OR category_id = 2 OR category_id = 3

-- String values
SELECT * FROM orders 
WHERE status IN ('pending', 'processing', 'shipped');

-- NOT IN
SELECT * FROM customers 
WHERE country NOT IN ('USA', 'Canada');

-- IN with subquery
SELECT * FROM products 
WHERE product_id IN (
    SELECT product_id FROM order_items WHERE quantity > 10
);
```

### **LIKE - Pattern Matching**
```sql
-- % = any sequence of characters
-- _ = any single character

-- Starts with 'A'
SELECT * FROM customers WHERE first_name LIKE 'A%';

-- Ends with 'son'
SELECT * FROM customers WHERE last_name LIKE '%son';

-- Contains 'tech'
SELECT * FROM products WHERE name LIKE '%tech%';

-- Second character is 'a'
SELECT * FROM products WHERE name LIKE '_a%';

-- Exactly 5 characters
SELECT * FROM products WHERE product_code LIKE '_____';

-- Case-insensitive (PostgreSQL)
SELECT * FROM customers WHERE first_name ILIKE 'john%';

-- NOT LIKE
SELECT * FROM products WHERE name NOT LIKE '%old%';
```

### **NULL Handling**
```sql
-- Check for NULL
SELECT * FROM employees WHERE manager_id IS NULL;

-- Check for NOT NULL
SELECT * FROM employees WHERE manager_id IS NOT NULL;

-- ❌ WRONG - Always returns 0 rows
SELECT * FROM employees WHERE manager_id = NULL;

-- COALESCE - Return first non-null value
SELECT 
    product_id,
    name,
    COALESCE(description, 'No description available') AS description
FROM products;

-- NULLIF - Return NULL if values are equal
SELECT 
    product_id,
    NULLIF(stock_quantity, 0) AS stock  -- Returns NULL if 0
FROM products;
```

### **EXISTS - Check for Existence**
```sql
-- Find customers who have placed orders
SELECT * FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);

-- Find customers who have NOT placed orders
SELECT * FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);
```

---

## 📊 DISTINCT - Remove Duplicates

```sql
-- Get unique categories
SELECT DISTINCT category_id FROM products;

-- Get unique combinations
SELECT DISTINCT city, state FROM customers;

-- Count distinct values
SELECT COUNT(DISTINCT customer_id) AS unique_customers
FROM orders;
```

**💡 Pro Tip:** DISTINCT is expensive! Use GROUP BY when possible.

---

## 🔢 ORDER BY - Sort Results

### **Basic Sorting**
```sql
-- Ascending (default)
SELECT * FROM products ORDER BY price;
SELECT * FROM products ORDER BY price ASC;

-- Descending
SELECT * FROM products ORDER BY price DESC;

-- Multiple columns
SELECT * FROM products 
ORDER BY category_id ASC, price DESC;
```

### **Sort by Expression**
```sql
-- Sort by calculated column
SELECT 
    first_name,
    last_name,
    salary,
    salary * 12 AS annual_salary
FROM employees
ORDER BY salary * 12 DESC;

-- Sort by string length
SELECT name FROM products 
ORDER BY LENGTH(name) DESC;
```

### **NULL Sorting**
```sql
-- PostgreSQL: NULLS FIRST or NULLS LAST
SELECT * FROM employees 
ORDER BY manager_id NULLS FIRST;

SELECT * FROM employees 
ORDER BY manager_id DESC NULLS LAST;
```

### **Sort by Alias**
```sql
SELECT 
    product_id,
    name,
    price * 1.10 AS price_with_tax
FROM products
ORDER BY price_with_tax DESC;
```

### **Sort by Position**
```sql
-- Sort by 3rd column
SELECT product_id, name, price FROM products 
ORDER BY 3 DESC;

-- ❌ Not recommended - hard to read
```

---

## 📏 LIMIT and OFFSET - Pagination

### **LIMIT - Restrict Rows**
```sql
-- Get first 10 rows
SELECT * FROM products LIMIT 10;

-- Top 5 most expensive products
SELECT * FROM products 
ORDER BY price DESC 
LIMIT 5;
```

### **OFFSET - Skip Rows**
```sql
-- Skip first 10, return next 10 (page 2)
SELECT * FROM products 
ORDER BY product_id 
LIMIT 10 OFFSET 10;

-- Pagination formula
-- Page 1: LIMIT 10 OFFSET 0
-- Page 2: LIMIT 10 OFFSET 10
-- Page 3: LIMIT 10 OFFSET 20
-- Page N: LIMIT 10 OFFSET (N-1)*10
```

**SQL Server / MySQL Syntax:**
```sql
-- SQL Server
SELECT TOP 10 * FROM products ORDER BY price DESC;

SELECT * FROM products 
ORDER BY product_id 
OFFSET 10 ROWS FETCH NEXT 10 ROWS ONLY;

-- MySQL
SELECT * FROM products LIMIT 10, 10;  -- LIMIT offset, count
```

---

## 🎯 CASE - Conditional Logic

### **Simple CASE**
```sql
SELECT 
    product_id,
    name,
    stock_quantity,
    CASE stock_quantity
        WHEN 0 THEN 'Out of Stock'
        WHEN 1 THEN 'Low Stock'
        ELSE 'In Stock'
    END AS stock_status
FROM products;
```

### **Searched CASE**
```sql
SELECT 
    product_id,
    name,
    price,
    CASE
        WHEN price < 50 THEN 'Budget'
        WHEN price BETWEEN 50 AND 200 THEN 'Mid-Range'
        WHEN price > 200 THEN 'Premium'
        ELSE 'Uncategorized'
    END AS price_category
FROM products;
```

### **CASE in WHERE**
```sql
SELECT * FROM employees
WHERE 
    CASE 
        WHEN department_id = 1 THEN salary > 50000
        WHEN department_id = 2 THEN salary > 60000
        ELSE salary > 40000
    END;
```

### **CASE in ORDER BY**
```sql
-- Custom sort order
SELECT * FROM orders
ORDER BY 
    CASE status
        WHEN 'urgent' THEN 1
        WHEN 'pending' THEN 2
        WHEN 'processing' THEN 3
        ELSE 4
    END;
```

---

## 🔥 Real-World Examples

### **Example 1: Product Catalog with Categories**
```sql
SELECT 
    p.product_id,
    p.name,
    p.price,
    ROUND(p.price * 0.9, 2) AS sale_price,
    p.stock_quantity,
    CASE
        WHEN p.stock_quantity = 0 THEN 'Out of Stock'
        WHEN p.stock_quantity < 10 THEN 'Low Stock'
        ELSE 'Available'
    END AS availability,
    CASE
        WHEN p.price < 50 THEN '💚 Budget'
        WHEN p.price BETWEEN 50 AND 200 THEN '💛 Mid-Range'
        ELSE '💎 Premium'
    END AS tier
FROM products p
WHERE p.is_active = TRUE
  AND p.price BETWEEN 10 AND 500
ORDER BY p.stock_quantity DESC, p.price ASC
LIMIT 20;
```

### **Example 2: Customer Search**
```sql
SELECT 
    customer_id,
    first_name || ' ' || last_name AS full_name,
    email,
    city || ', ' || state AS location,
    COALESCE(phone, 'No phone') AS contact_phone,
    created_at::DATE AS member_since
FROM customers
WHERE 
    (first_name ILIKE '%john%' OR last_name ILIKE '%john%')
    AND country IN ('USA', 'Canada')
    AND created_at >= CURRENT_DATE - INTERVAL '1 year'
ORDER BY created_at DESC;
```

### **Example 3: Sales Report**
```sql
SELECT 
    order_id,
    customer_id,
    order_date,
    total_amount,
    CASE
        WHEN total_amount >= 1000 THEN 'High Value'
        WHEN total_amount >= 500 THEN 'Medium Value'
        ELSE 'Low Value'
    END AS order_value_category,
    CASE status
        WHEN 'delivered' THEN '✅ Delivered'
        WHEN 'shipped' THEN '📦 Shipped'
        WHEN 'processing' THEN '⚙️ Processing'
        ELSE '⏳ Pending'
    END AS order_status
FROM orders
WHERE 
    order_date BETWEEN '2025-01-01' AND '2025-12-31'
    AND total_amount > 0
ORDER BY order_date DESC, total_amount DESC
LIMIT 100;
```

---

## 💼 Pro Tips from 30+ Years

### **Tip 1: Always Filter Early**
```sql
-- ❌ Slow - Sorts all rows then filters
SELECT * FROM orders
ORDER BY order_date DESC
LIMIT 10
WHERE status = 'pending';

-- ✅ Fast - Filters first then sorts
SELECT * FROM orders
WHERE status = 'pending'
ORDER BY order_date DESC
LIMIT 10;
```

### **Tip 2: Use Indexes for WHERE Columns**
```sql
-- Create index on frequently filtered columns
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_products_price ON products(price);
```

### **Tip 3: Avoid Functions in WHERE**
```sql
-- ❌ Slow - Function prevents index usage
SELECT * FROM customers
WHERE UPPER(first_name) = 'JOHN';

-- ✅ Fast - Index can be used
SELECT * FROM customers
WHERE first_name = 'John';

-- Or create functional index
CREATE INDEX idx_customers_upper_first_name 
ON customers(UPPER(first_name));
```

### **Tip 4: Use EXISTS Instead of IN for Subqueries**
```sql
-- ❌ Slower for large datasets
SELECT * FROM customers
WHERE customer_id IN (SELECT customer_id FROM orders);

-- ✅ Faster - stops at first match
SELECT * FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```

---

## 📝 Practice Exercises

**Exercise 1:** Find all products priced between $50-$200, in stock, from categories 1, 3, or 5, ordered by price.

**Exercise 2:** Get customers from California, Texas, or New York who joined in last 6 months, sorted by name.

**Exercise 3:** Find orders over $500 that are either 'pending' or 'processing', showing order value category.

---

## 📊 Summary

✅ SELECT with column aliases and expressions  
✅ WHERE with all comparison operators  
✅ BETWEEN, IN, LIKE for filtering  
✅ NULL handling with IS NULL, COALESCE  
✅ DISTINCT for uniqueness  
✅ ORDER BY for sorting  
✅ LIMIT/OFFSET for pagination  
✅ CASE for conditional logic  

---

**Next Module:** [05-Joins and Relationships](05-joins-and-relationships.md) →
