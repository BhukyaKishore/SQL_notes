# Module 14: Query Execution Order and Query Plans

## 📚 Overview

Understanding how SQL executes queries is critical for writing efficient SQL.

---

## 🔢 Logical Query Execution Order

**Written Order (what you write):**
```sql
SELECT column, aggregate
FROM table
JOIN other_table
WHERE condition
GROUP BY column
HAVING aggregate_condition
ORDER BY column
LIMIT n
```

**Execution Order (how database processes):**
```
1. FROM & JOIN     - Determine datasets
2. WHERE           - Filter rows
3. GROUP BY        - Group rows
4. HAVING          - Filter groups
5. SELECT          - Evaluate expressions
6. DISTINCT        - Remove duplicates
7. ORDER BY        - Sort results
8. LIMIT/OFFSET    - Paginate results
```

---

## 🎯 Why Order Matters

### **Example 1: Aliases in WHERE**
```sql
-- ❌ ERROR: Cannot use alias in WHERE
SELECT 
    first_name || ' ' || last_name AS full_name
FROM employees
WHERE full_name LIKE 'John%';  -- Error! full_name not defined yet

-- ✅ CORRECT
SELECT *
FROM (
    SELECT first_name || ' ' || last_name AS full_name
    FROM employees
) sub
WHERE full_name LIKE 'John%';

-- Or use HAVING (if grouped)
SELECT 
    first_name || ' ' || last_name AS full_name
FROM employees
GROUP BY first_name, last_name
HAVING first_name || ' ' || last_name LIKE 'John%';
```

### **Example 2: Filtering Before vs After Grouping**
```sql
-- Filter BEFORE grouping (faster)
SELECT category_id, COUNT(*) AS product_count
FROM products
WHERE is_active = TRUE  -- Reduces rows before grouping
GROUP BY category_id;

-- vs

-- Filter AFTER grouping (slower)
SELECT category_id, COUNT(*) AS product_count
FROM products
GROUP BY category_id, is_active
HAVING is_active = TRUE;  -- Groups all, then filters
```

---

## 🔍 EXPLAIN - Query Execution Plans

### **Basic EXPLAIN**
```sql
EXPLAIN SELECT * FROM products WHERE price > 100;
```

**Output:**
```
Seq Scan on products  (cost=0.00..35.50 rows=850 width=194)
  Filter: (price > 100::numeric)
```

### **EXPLAIN ANALYZE - Actual Execution**
```sql
EXPLAIN ANALYZE SELECT * FROM products WHERE price > 100;
```

**Output:**
```
Seq Scan on products  (cost=0.00..35.50 rows=850 width=194) 
                      (actual time=0.015..0.234 rows=423 loops=1)
  Filter: (price > 100::numeric)
  Rows Removed by Filter: 577
Planning Time: 0.123 ms
Execution Time: 0.567 ms
```

---

## 📊 Query Plan Operations

### **Seq Scan - Table Scan**
```
Seq Scan on products
```
- Reads every row
- Slow for large tables
- **Fix:** Add index

### **Index Scan**
```
Index Scan using idx_products_price on products
```
- Uses index to find rows
- Fast for selective queries

### **Index Only Scan**
```
Index Only Scan using idx_products_covering on products
```
- Data retrieved from index alone
- Fastest option
- Requires covering index

### **Bitmap Index Scan**
```
Bitmap Index Scan on idx_products_category
```
- Uses multiple indexes
- PostgreSQL-specific optimization

### **Nested Loop**
```
Nested Loop
  -> Seq Scan on customers
  -> Index Scan on  orders
```
- Good for small datasets
- O(N*M) complexity

### **Hash Join**
```
Hash Join
  -> Seq Scan on customers
  -> Hash
    -> Seq Scan on orders
```
- Best for large equi-joins
- Requires memory

### **Merge Join**
```
Merge Join
  -> Sort
    -> Seq Scan on customers
  -> Sort
    -> Seq Scan on orders
```
- Good when data already sorted
- Used when both datasets large

---

## 🎯 Reading Execution Plans

### **Key Metrics**
- **cost:** Estimated effort (not time)
- **rows:** Estimated rows returned
- **width:** Average row size (bytes)
- **actual time:** Real execution time (ms)
- **loops:** Number of times executed

### **Example Plan Analysis**
```sql
EXPLAIN ANALYZE
SELECT c.name, COUNT(o.order_id)
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name;
```

**Output:**
```
Finalize GroupAggregate  (cost=1295.00..1450.25 rows=1000 width=40)
                         (actual time=45.123..67.890 rows=1000 loops=1)
  Group Key: c.customer_id
  -> Gather Merge  (cost=1295.00..1420.25 rows=2000 width=40)
                   (actual time=45.100..65.234 rows=3000 loops=1)
    Workers Planned: 2
    Workers Launched: 2
    -> Sort  (cost=295.00..300.00 rows=1000 width=40)
             (actual time=42.123..43.456 rows=1000 loops=3)
      Sort Key: c.customer_id
      Sort Method: quicksort  Memory: 89kB
      -> Hash Right Join  (cost=45.00..245.00 rows=1000 width=40)
                          (actual time=5.678..35.123 rows=1000 loops=3)
        Hash Cond: (o.customer_id = c.customer_id)
        -> Parallel Seq Scan on orders o  (cost=0.00..180.00 rows=4167 width=4)
                                          (actual time=0.012..15.234 rows=3333 loops=3)
        -> Hash  (cost=20.00..20.00 rows=1000 width=36)
                 (actual time=5.456..5.457 rows=1000 loops=3)
          Buckets: 1024  Batches: 1  Memory Usage: 65kB
          -> Seq Scan on customers c  (cost=0.00..20.00 rows=1000 width=36)
                                      (actual time=0.008..2.345 rows=1000 loops=3)
Planning Time: 1.234 ms
Execution Time: 68.456 ms
```

**Analysis:**
1. Seq Scan on customers (1000 rows) - 2.345ms
2. Hash created (65kB memory)
3. Parallel Seq Scan on orders (3 workers)
4. Hash Join
5. Sort by customer_id (quicksort, 89kB)
6. GroupAggregate
7. **Total: 68.456ms**

---

## 🔥 Optimization Tips

### **1. Add Missing Indexes**
```sql
-- Slow query
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 1;
-- Shows: Seq Scan

-- Add index
CREATE INDEX idx_orders_customer ON orders(customer_id);

-- Now fast
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 1;
-- Shows: Index Scan
```

### **2. Rewrite to Avoid Function Calls**
```sql
-- ❌ Slow: Function on column prevents index usage
WHERE EXTRACT(YEAR FROM order_date) = 2025

-- ✅ Fast: Index can be used
WHERE order_date >= '2025-01-01' AND order_date < '2026-01-01'
```

### **3. Use LIMIT When Possible**
```sql
-- Stops after finding 10 rows
SELECT * FROM products ORDER BY price DESC LIMIT 10;
```

---

## 💼 Pro Tips

**Tip 1:** Check statistics are up-to-date
```sql
ANALYZE products;  -- Update table statistics
```

**Tip 2:** Use EXPLAIN (FORMAT JSON) for tools
```sql
EXPLAIN (ANALYZE, FORMAT JSON) SELECT ...;
```

---

**Next Module:** [15-Performance Tuning and Best Practices](15-performance-tuning.md) →
