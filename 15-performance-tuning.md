# Module 15: Performance Tuning and Best Practices

## 📚 Overview

The ultimate guide to writing fast, efficient SQL queries.

---

## 🎯 Indexing Strategies

### **1. Index Foreign Keys**
```sql
-- ✅ ALWAYS index foreign keys
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);
```

### **2. Composite Indexes - Column Order Matters**
```sql
-- For: WHERE category_id = 1 AND price > 100
CREATE INDEX idx_products_cat_price ON products(category_id, price);

-- ✅ Can use index for:
--    WHERE category_id = 1
--    WHERE category_id = 1 AND price > 100
-- ❌ Cannot use for:
--    WHERE price > 100  (price is second column)
```

### **3. Covering Indexes**
```sql
-- Query: SELECT name, price FROM products WHERE category_id = 1
CREATE INDEX idx_products_covering 
ON products(category_id) INCLUDE (name, price);
-- All data in index, no table lookup needed!
```

### **4. Partial Indexes**
```sql
-- Only index active products
CREATE INDEX idx_active_products ON products(category_id) 
WHERE is_active = TRUE;
```

---

## 🚀 Query Optimization Techniques

### **1. SELECT Only Needed Columns**
```sql
-- ❌ Slow
SELECT * FROM products;

-- ✅ Fast
SELECT product_id, name, price FROM products;
```

### **2. Avoid Functions on Indexed Columns**
```sql
-- ❌ Slow - index not used
SELECT * FROM customers WHERE UPPER(email) = 'JOHN@EXAMPLE.COM';

-- ✅ Fast - index used
SELECT * FROM customers WHERE email = 'john@example.com';

-- Or create expression index:
CREATE INDEX idx_customers_email_upper ON customers(UPPER(email));
```

### **3. Use EXISTS Instead of IN for Subqueries**
```sql
-- ❌ Slower
SELECT * FROM customers c
WHERE c.customer_id IN (SELECT customer_id FROM orders);

-- ✅ Faster - stops at first match
SELECT * FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```

### **4. Use JOIN Instead of Subqueries (Sometimes)**
```sql
-- ❌ Subquery executed for each row
SELECT 
    p.name,
    (SELECT AVG(price) FROM products WHERE category_id = p.category_id) AS cat_avg
FROM products p;

-- ✅ Single join
SELECT 
    p.name,
    cat_avg.avg_price
FROM products p
JOIN (
    SELECT category_id, AVG(price) AS avg_price
    FROM products
    GROUP BY category_id
) cat_avg ON p.category_id = cat_avg.category_id;
```

### **5. Filter Early**
```sql
-- ❌ Slow - large dataset join then filter
SELECT c.name, o.total_amount
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_date >= '2025-01-01';

-- ✅ Fast - filter before join
SELECT c.name, o.total_amount
FROM customers c
JOIN (
    SELECT * FROM orders WHERE order_date >= '2025-01-01'
) o ON c.customer_id = o.customer_id;
```

### **6. Use LIMIT for Large Result Sets**
```sql
-- Don't fetch millions of rows if you only need 100
SELECT * FROM orders ORDER BY order_date DESC LIMIT 100;
```

---

## 📊 Database Configuration

### **1. Increase Work Memory**
```sql
-- PostgreSQL
SET work_mem = '256MB';  -- For sorting/hashing in queries

-- Check current setting
SHOW work_mem;
```

### **2. Update Statistics**
```sql
-- Analyze table to update statistics
ANALYZE products;

-- Analyze entire database
ANALYZE;

-- Vacuum and analyze (removes dead rows)
VACUUM ANALYZE products;
```

### **3. Connection Pooling**
Use connection poolers like PgBouncer to reduce connection overhead.

---

## 🔥 Common Anti-Patterns to Avoid

### **1. N+1 Query Problem**
```sql
-- ❌ BAD: 1 + N queries (1001 total for 1000 customers)
for customer in customers:
    orders = query("SELECT * FROM orders WHERE customer_id = ?", customer.id)

-- ✅ GOOD: 1 query
SELECT 
    c.*,
    o.*
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id;
```

### **2. SELECT * in Application Code**
```sql
-- ❌ BAD: Fetches all columns (wastes bandwidth)
SELECT * FROM products;

-- ✅ GOOD: Only needed columns
SELECT product_id, name, price FROM products;
```

### **3. Not Using Prepared Statements**
```sql
-- ❌ BAD: SQL injection risk + no query plan caching
query = f"SELECT * FROM users WHERE email = '{user_email}'"

-- ✅ GOOD: Safe + cached query plan
cursor.execute("SELECT * FROM users WHERE email = %s", (user_email,))
```

### **4. Implicit Type Conversion**
```sql
-- ❌ Slow - string to int conversion prevents index usage
WHERE customer_id = '123'  -- customer_id is INTEGER

-- ✅ Fast
WHERE customer_id = 123
```

---

## 📏 Monitoring & Profiling

### **1. Find Slow Queries (PostgreSQL)**
```sql
-- Enable pg_stat_statements extension
CREATE EXTENSION pg_stat_statements;

-- Find slowest queries
SELECT 
    calls,
    mean_exec_time,
    total_exec_time,
    query
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

### **2. Check Index Usage**
```sql
-- Find unused indexes
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan AS index_scans
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

### **3. Monitor Table Bloat**
```sql
-- Check table size
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

---

## 🏆 Best Practices Checklist

### **Schema Design**
- ✅ Normalize to 3NF (then selectively denormalize)
- ✅ Use appropriate data types (smallest possible)
- ✅ Always use foreign keys
- ✅ Add NOT NULL where applicable
- ✅ Use SERIAL/AUTO_INCREMENT for IDs

### **Indexing**
- ✅ Index all foreign keys
- ✅ Index columns in WHERE clauses
- ✅ Index columns in JOIN conditions
- ✅ Use covering indexes for frequent queries
- ❌ Don't over-index (slows INSERT/UPDATE)

### **Query Writing**
- ✅ SELECT only needed columns
- ✅ Use WHERE to filter early
- ✅ Use LIMIT for large results
- ✅ Use prepared statements
- ✅ Use transactions for multi-step operations
- ❌ Avoid SELECT *
- ❌ Avoid functions on indexed columns in WHERE

### **Maintenance**
- ✅ Run ANALYZE regularly
- ✅ Run VACUUM (PostgreSQL)
- ✅ Monitor slow queries
- ✅ Remove unused indexes
- ✅ Update statistics after bulk operations

---

## 🎯 Performance Tuning Workflow

1. **Identify Slow Query**
   - Check pg_stat_statements
   - Monitor application logs

2. **Run EXPLAIN ANALYZE**
   ```sql
   EXPLAIN ANALYZE SELECT ...;
   ```

3. **Identify Bottleneck**
   - Seq Scan on large table → Add index
   - Hash Join out of memory → Increase work_mem
   - Nested Loop on large tables → Force Hash Join

4. **Apply Fix**
   - Add missing index
   - Rewrite query
   - Adjust configuration

5. **Verify Improvement**
   - Run EXPLAIN ANALYZE again
   - Compare execution time

6. **Monitor in Production**
   - Track query performance over time
   - Watch for regressions

---

## 💼 Real-World Optimization Examples

### **Example 1: Optimize Product Search**
```sql
-- ❌ SLOW (Seq Scan)
SELECT * FROM products 
WHERE name LIKE '%laptop%';

-- ✅ FAST (Full-text search)
-- Step 1: Add tsvector column
ALTER TABLE products ADD COLUMN search_vector tsvector;

-- Step 2: Populate it
UPDATE products 
SET search_vector = to_tsvector('english', name || ' ' || COALESCE(description, ''));

-- Step 3: Add GIN index
CREATE INDEX idx_products_search ON products USING GIN(search_vector);

-- Step 4: Use full-text search
SELECT * FROM products 
WHERE search_vector @@ to_tsquery('english', 'laptop');
```

### **Example 2: Optimize Aggregation**
```sql
-- ❌ SLOW: Aggregates on large table every time
SELECT 
    category_id,
    COUNT(*) AS product_count,
    AVG(price) AS avg_price
FROM products
GROUP BY category_id;

-- ✅ FAST: Use materialized view
CREATE MATERIALIZED VIEW category_stats AS
SELECT 
    category_id,
    COUNT(*) AS product_count,
    AVG(price) AS avg_price
FROM products
GROUP BY category_id;

CREATE INDEX idx_category_stats_cat ON category_stats(category_id);

-- Refresh periodically
REFRESH MATERIALIZED VIEW CONCURRENTLY category_stats;
```

---

## 📝 Summary

**Key Takeaways:**
1. **Index wisely** - Foreign keys, WHERE columns, JOIN columns
2. **Write efficient queries** - SELECT specific columns, filter early
3. **Use EXPLAIN** - Always check execution plans
4. **Monitor performance** - Track slow queries, index usage
5. **Maintain database** - ANALYZE, VACUUM regularly

**Golden Rules:**
- ✅ Measure before optimizing (use EXPLAIN ANALYZE)
- ✅ Optimize the 20% of queries that take 80% of time
- ✅ Simple queries are usually faster
- ❌ Don't optimize prematurely

---

## 🎓 Congratulations!

You've completed the **SQL Mastery Guide**! You now have deep knowledge of:

✅ Relational database fundamentals  
✅ All SQL command types (DDL, DML, DQL, DCL, TCL)  
✅ Data types and constraints  
✅ Basic and advanced queries  
✅ All join types  
✅ 100+ SQL functions  
✅ Window functions and analytics  
✅ Subqueries and CTEs (including recursive)  
✅ Views, indexes, and materialized views  
✅ Transactions and concurrency  
✅ Stored procedures, functions, triggers  
✅ Query execution order  
✅ Performance tuning and optimization  

**Keep practicing, keep learning, and happy querying!** 🚀

---

**Course Complete!** Return to [README](README.md) for additional resources and next steps.
