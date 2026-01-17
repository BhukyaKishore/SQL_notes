# Module 11: Views, Indexes, and Materialized Views

## 📚 Overview

**Views:** Virtual tables based on queries  
**Indexes:** Data structures for fast lookups  
**Materialized Views:** Cached query results

---

## 👁️ VIEWS

### **Create View**
```sql
CREATE VIEW customer_orders AS
SELECT 
    c.customer_id,
    c.name,
    COUNT(o.order_id) AS order_count,
    SUM(o.total_amount) AS total_spent
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name;

-- Use view like a table
SELECT * FROM customer_orders WHERE total_spent > 1000;
```

### **Update/Replace View**
```sql
CREATE OR REPLACE VIEW customer_orders AS
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS name,
    COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name;
```

### **Drop View**
```sql
DROP VIEW IF EXISTS customer_orders;
```

### **Benefits**
- ✅ Simplify complex queries
- ✅ Security (hide columns)
- ✅ Abstraction layer
- ❌ No performance benefit
- ❌ Can't always UPDATE/INSERT

---

## 🗂️ INDEXES

### **B-Tree Index (Default)**
```sql
-- Single column
CREATE INDEX idx_products_category ON products(category_id);

-- Composite index
CREATE INDEX idx_products_cat_price ON products(category_id, price DESC);

-- Unique index
CREATE UNIQUE INDEX idx_customers_email ON customers(email);
```

### **Partial Index**
```sql
-- Index only active products
CREATE INDEX idx_active_products 
ON products(category_id) 
WHERE is_active = TRUE;
```

### **Expression Index**
```sql
-- Index on function result
CREATE INDEX idx_customers_lower_email 
ON customers(LOWER(email));

-- Now this query can use the index:
SELECT * FROM customers WHERE LOWER(email) = 'john@example.com';
```

### **Full-Text Search Index (PostgreSQL)**
```sql
-- Add tsvector column
ALTER TABLE products ADD COLUMN search_vector tsvector;

UPDATE products 
SET search_vector = to_tsvector('english', name || ' ' || COALESCE(description, ''));

-- Create GIN index
CREATE INDEX idx_products_search ON products USING GIN(search_vector);

-- Search
SELECT * FROM products 
WHERE search_vector @@ to_tsquery('english', 'laptop & gaming');
```

### **When to Create Indexes**
✅ Foreign key columns  
✅ Columns in WHERE clauses  
✅ Columns in JOIN conditions  
✅ Columns in ORDER BY  
❌ Small tables (<1000 rows)  
❌ Columns with low cardinality (e.g., boolean)  
❌ Frequently updated columns  

### **View Indexes**
```sql
-- PostgreSQL
SELECT * FROM pg_indexes WHERE tablename = 'products';

-- Check if index is used
EXPLAIN SELECT * FROM products WHERE category_id = 1;
```

### **Drop Index**
```sql
DROP INDEX IF EXISTS idx_products_category;
```

---

## 💾 MATERIALIZED VIEWS (PostgreSQL)

**Stores query results physically**

### **Create Materialized View**
```sql
CREATE MATERIALIZED VIEW monthly_sales_summary AS
SELECT 
    DATE_TRUNC('month', order_date) AS month,
    COUNT(*) AS order_count,
   SUM(total_amount) AS total_sales,
    AVG(total_amount) AS avg_order_value
FROM orders
GROUP BY DATE_TRUNC('month', order_date);

-- Create index on materialized view
CREATE INDEX idx_monthly_sales_month ON monthly_sales_summary(month);
```

### **Refresh Materialized View**
```sql
-- Full refresh (blocks reads)
REFRESH MATERIALIZED VIEW monthly_sales_summary;

-- Concurrent refresh (allows reads)
REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_sales_summary;
```

### **Auto-Refresh with Trigger**
```sql
-- Create function to refresh
CREATE OR REPLACE FUNCTION refresh_monthly_sales()
RETURNS TRIGGER AS $$
BEGIN
    REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_sales_summary;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Create trigger
CREATE TRIGGER trigger_refresh_monthly_sales
AFTER INSERT OR UPDATE OR DELETE ON orders
FOR EACH STATEMENT
EXECUTE FUNCTION refresh_monthly_sales();
```

---

## 🔥 Real-World Examples

### **Example 1: Security View**
```sql
-- Hide sensitive columns
CREATE VIEW employee_public AS
SELECT 
    employee_id,
    first_name,
    last_name,
    department_id,
    hire_date
FROM employees;
-- Salary and SSN hidden!

-- Grant access to view, not base table
GRANT SELECT ON employee_public TO app_user;
```

### **Example 2: Complex Reporting View**
```sql
CREATE VIEW order_details_full AS
SELECT 
    o.order_id,
    o.order_date,
    c.name AS customer_name,
    c.email,
    p.name AS product_name,
    oi.quantity,
    oi.price,
    oi.quantity * oi.price AS line_total,
    o.status
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id;

-- Simple query for users
SELECT * FROM order_details_full 
WHERE customer_name = 'John Doe';
```

---

## 💼 Pro Tips

**Tip 1:** Index Selectivity Matters
```sql
-- ✅ Good: High selectivity (many unique values)
CREATE INDEX idx_customers_email ON customers(email);

-- ❌ Bad: Low selectivity (few unique values)
CREATE INDEX idx_customers_gender ON customers(gender);  -- Only M/F
```

**Tip 2:** Covering Indexes
```sql
-- Include columns to avoid table lookup
CREATE INDEX idx_products_covering 
ON products(category_id) 
INCLUDE (name, price);

-- This query can be answered by index alone!
SELECT name, price FROM products WHERE category_id = 1;
```

**Tip 3:** Maintain Indexes
```sql
-- Check index bloat
SELECT * FROM pg_stat_user_indexes WHERE schemaname = 'public';

-- Rebuild index
REINDEX INDEX idx_products_category;
REINDEX TABLE products;
```

---

**Next Module:** [12-Transactions and Concurrency Control](12-transactions.md) →
