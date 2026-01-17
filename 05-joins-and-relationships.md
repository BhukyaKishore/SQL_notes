# Module 5: Joins and Relationships

## 📚 Overview

JOINs are the heart of relational databases. Mastering joins is essential for combining data from multiple tables.

---

## 🎯 Sample Tables

```sql
-- customers table
customer_id | name       | email
------------|------------|----------------
1           | John Doe   | john@email.com
2           | Jane Smith | jane@email.com
3           | Bob Wilson | bob@email.com

-- orders table
order_id | customer_id | total_amount | order_date
---------|-------------|--------------|------------
101      | 1           | 150.00       | 2025-01-15
102      | 1           | 200.50       | 2025-01-20
103      | 2           | 75.00        | 2025-01-25
104      | NULL        | 50.00        | 2025-02-01

-- order_items table
item_id | order_id | product_id | quantity | price
--------|----------|------------|----------|-------
1       | 101      | 501        | 2        | 50.00
2       | 101      | 502        | 1        | 50.00
3       | 102      | 503        | 3        | 66.83
```

---

## 🔗 1. INNER JOIN

**Returns:** Only rows with matches in BOTH tables

```sql
SELECT 
    c.customer_id,
    c.name,
    o.order_id,
    o.total_amount
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;
```

**Result:**
```
customer_id | name       | order_id | total_amount
------------|------------|----------|-------------
1           | John Doe   | 101      | 150.00
1           | John Doe   | 102      | 200.50
2           | Jane Smith | 103      | 75.00
```

**Visual:**
```
Customers:  1, 2, 3
Orders:     1, 1, 2, NULL
Result:     1, 1, 2  (only matches)
```

### **Multiple JOINs**
```sql
SELECT 
    c.name AS customer_name,
    o.order_id,
    oi.product_id,
    oi.quantity,
    oi.price
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
ORDER BY c.name, o.order_id;
```

---

## ⬅️ 2. LEFT JOIN (LEFT OUTER JOIN)

**Returns:** ALL rows from left table, matching rows from right (NULL if no match)

```sql
SELECT 
    c.customer_id,
    c.name,
    o.order_id,
    o.total_amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id;
```

**Result:**
```
customer_id | name       | order_id | total_amount
------------|------------|----------|-------------
1           | John Doe   | 101      | 150.00
1           | John Doe   | 102      | 200.50
2           | Jane Smith | 103      | 75.00
3           | Bob Wilson | NULL     | NULL        -- No orders, still included!
```

### **Find Customers with NO Orders**
```sql
SELECT 
    c.customer_id,
    c.name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

**Result:**
```
customer_id | name
------------|------------
3           | Bob Wilson
```

---

## ➡️ 3. RIGHT JOIN (RIGHT OUTER JOIN)

**Returns:** ALL rows from right table, matching rows from left (NULL if no match)

```sql
SELECT 
    c.name,
    o.order_id,
    o.total_amount
FROM customers c
RIGHT JOIN orders o ON c.customer_id = o.customer_id;
```

**Result:**
```
name       | order_id | total_amount
-----------|----------|-------------
John Doe   | 101      | 150.00
John Doe   | 102      | 200.50
Jane Smith | 103      | 75.00
NULL       | 104      | 50.00        -- Order with no customer!
```

**💡 Pro Tip:** RIGHT JOIN is rarely used. You can always rewrite as LEFT JOIN:
```sql
-- These are equivalent:
SELECT * FROM orders o RIGHT JOIN customers c ON o.customer_id = c.customer_id;
SELECT * FROM customers c LEFT JOIN orders o ON c.customer_id = o.customer_id;
```

---

## ↔️ 4. FULL OUTER JOIN

**Returns:** ALL rows from both tables, with NULLs where no match

```sql
SELECT 
    c.customer_id,
    c.name,
    o.order_id,
    o.total_amount
FROM customers c
FULL OUTER JOIN orders o ON c.customer_id = o.customer_id;
```

**Result:**
```
customer_id | name       | order_id | total_amount
------------|------------|----------|-------------
1           | John Doe   | 101      | 150.00
1           | John Doe   | 102      | 200.50
2           | Jane Smith | 103      | 75.00
3           | Bob Wilson | NULL     | NULL        -- Customer with no orders
NULL        | NULL       | 104      | 50.00       -- Order with no customer
```

**Use Case:** Find all unmatched records (customers with no orders OR orders with no customer)
```sql
SELECT 
    c.customer_id,
    c.name,
    o.order_id
FROM customers c
FULL OUTER JOIN orders o ON c.customer_id = o.customer_id
WHERE c.customer_id IS NULL OR o.order_id IS NULL;
```

---

## ❌ 5. CROSS JOIN (Cartesian Product)

**Returns:** Every combination of rows from both tables

```sql
SELECT 
    c.name,
    p.product_name
FROM customers c
CROSS JOIN products p;
```

**If 3 customers and 100 products → 300 rows!**

### **Useful for Generating Combinations**
```sql
-- Generate all possible date/customer combinations for reporting
SELECT 
    d.date,
    c.customer_id
FROM 
    (SELECT generate_series('2025-01-01'::date, '2025-01-31'::date, '1 day')::date AS date) d
CROSS JOIN customers c;
```

---

## 🔄 6. SELF JOIN

**Join a table to itself** (useful for hierarchical data)

### **Example: Employee-Manager Relationship**
```sql
-- employees table
employee_id | name          | manager_id
------------|---------------|------------
1           | Alice (CEO)   | NULL
2           | Bob           | 1
3           | Charlie       | 1
4           | David         | 2
5           | Eve           | 2

-- Find employee and their manager
SELECT 
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;
```

**Result:**
```
employee     | manager
-------------|----------
Alice (CEO)  | NULL
Bob          | Alice
Charlie      | Alice
David        | Bob
Eve          | Bob
```

### **Find Employees in Same Department**
```sql
SELECT 
    e1.name AS employee1,
    e2.name AS employee2,
    e1.department_id
FROM employees e1
INNER JOIN employees e2 
    ON e1.department_id = e2.department_id 
    AND e1.employee_id < e2.employee_id  -- Avoid duplicates
ORDER BY e1.department_id;
```

---

## 🆚 7. LATERAL JOIN (PostgreSQL, Oracle, SQL Server 2017+)

**Allows subquery to reference columns from preceding tables**

```sql
-- Get top 3 orders for each customer
SELECT 
    c.customer_id,
    c.name,
    o.order_id,
    o.total_amount
FROM customers c
CROSS JOIN LATERAL (
    SELECT order_id, total_amount
    FROM orders
    WHERE customer_id = c.customer_id  -- Reference c.customer_id!
    ORDER BY total_amount DESC
    LIMIT 3
) o
ORDER BY c.customer_id, o.total_amount DESC;
```

**Before LATERAL, you'd need a complex subquery or window function.**

---

## 🎯 JOIN Conditions

### **Simple Equality**
```sql
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
```

### **Multiple Conditions**
```sql
FROM order_items oi
INNER JOIN products p 
    ON oi.product_id = p.product_id 
    AND p.is_active = TRUE
```

### **Inequality Joins**
```sql
-- Find products in same price range
FROM products p1
INNER JOIN products p2 
    ON ABS(p1.price - p2.price) < 10
    AND p1.product_id != p2.product_id
```

### **Range Joins**
```sql
-- Find orders within customer's preferred price range
FROM customers c
INNER JOIN orders o 
    ON o.customer_id = c.customer_id
    AND o.total_amount BETWEEN c.min_budget AND c.max_budget
```

---

## 🔥 Real-World Examples

### **Example 1: Complete Order Details**
```sql
SELECT 
    o.order_id,
    c.name AS customer_name,
    c.email,
    o.order_date,
    o.status,
    p.name AS product_name,
    oi.quantity,
    oi.price,
    oi.quantity * oi.price AS item_total
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
INNER JOIN products p ON oi.product_id = p.product_id
WHERE o.order_date >= CURRENT_DATE - INTERVAL '30 days'
ORDER BY o.order_date DESC, o.order_id, p.name;
```

### **Example 2: Customer Order Summary**
```sql
SELECT 
    c.customer_id,
    c.name,
    c.email,
    COUNT(o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS lifetime_value,
    MAX(o.order_date) AS last_order_date
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name, c.email
ORDER BY lifetime_value DESC;
```

### **Example 3: Product Performance**
```sql
SELECT 
    p.product_id,
    p.name,
    cat.name AS category,
    COUNT(oi.item_id) AS times_ordered,
    SUM(oi.quantity) AS total_quantity_sold,
    ROUND(AVG(oi.price), 2) AS avg_selling_price
FROM products p
LEFT JOIN categories cat ON p.category_id = cat.category_id
LEFT JOIN order_items oi ON p.product_id = oi.product_id
GROUP BY p.product_id, p.name, cat.name
ORDER BY total_quantity_sold DESC NULLS LAST
LIMIT 20;
```

### **Example 4: Employee Org Chart (Self Join)**
```sql
WITH RECURSIVE org_chart AS (
    -- CEO (no manager)
    SELECT 
        employee_id,
        name,
        manager_id,
        name AS org_path,
        0 AS level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- All subordinates
    SELECT 
        e.employee_id,
        e.name,
        e.manager_id,
        oc.org_path || ' > ' || e.name,
        oc.level + 1
    FROM employees e
    INNER JOIN org_chart oc ON e.manager_id = oc.employee_id
)
SELECT 
    REPEAT('  ', level) || name AS org_chart,
    level
FROM org_chart
ORDER BY org_path;
```

---

## 💼 Pro Tips

### **Tip 1: Use Table Aliases**
```sql
-- ❌ Hard to read
SELECT customers.name, orders.order_id
FROM customers
INNER JOIN orders ON customers.customer_id = orders.customer_id;

-- ✅ Much better
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;
```

### **Tip 2: Filter in JOIN vs WHERE**
```sql
-- These are DIFFERENT for LEFT JOIN:

-- Filter in JOIN (keeps all left rows, filters right)
SELECT * FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id AND o.status = 'delivered';

-- Filter in WHERE (filters final result)
SELECT * FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.status = 'delivered';  -- Excludes customers with no delivered orders!
```

### **Tip 3: JOIN Order Matters for Performance**
```sql
-- Start with smallest table, filter early
SELECT *
FROM small_filtered_table sft  -- 100 rows
INNER JOIN large_table lt ON sft.id = lt.id  -- 1M rows
WHERE sft.date = CURRENT_DATE;  -- Reduces to 100 rows first
```

### **Tip 4: Use EXISTS Instead of JOIN for Existence Checks**
```sql
-- ❌ Slower - JOINs then DISTINCTs
SELECT DISTINCT c.*
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;

-- ✅ Faster - Stops at first match
SELECT c.*
FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```

---

## 📝 Summary

| JOIN Type | Returns | Use Case |
|-----------|---------|----------|
| **INNER** | Only matches | Standard joins |
| **LEFT** | All left + matches | "Include all X" |
| **RIGHT** | All right + matches | (Avoid, use LEFT instead) |
| **FULL OUTER** | All from both | Find unmatched records |
| **CROSS** | Cartesian product | Generate combinations |
| **SELF** | Table to itself | Hierarchical data |

---

**Next Module:** [06-Aggregate Functions and GROUP BY](06-aggregate-functions.md) →
