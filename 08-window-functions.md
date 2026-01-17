# Module 8: Window Functions

## 📚 Overview

Window functions perform calculations across a set of table rows related to the current row.  
**Unlike GROUP BY**, they don't collapse rows.

---

## 🎯 Syntax

```sql
function_name([expression]) OVER (
    [PARTITION BY partition_expression]
    [ORDER BY sort_expression [ASC | DESC]]
    [ROWS or RANGE frame_clause]
)
```

---

## 🔢 ROW_NUMBER - Unique Sequential Number

```sql
SELECT 
    product_id,
    name,
    category_id,
    price,
    ROW_NUMBER() OVER (ORDER BY price DESC) AS row_num
FROM products;
```

**Partitioned:**
```sql
-- Row number within each category
SELECT  
    product_id,
    name,
    category_id,
    price,
    ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY price DESC) AS rank_in_category
FROM products;
```

---

## 🏆 RANK & DENSE_RANK - Ranking with Ties

```sql
SELECT 
    name,
    price,
    ROW_NUMBER() OVER (ORDER BY price DESC) AS row_num,
    RANK() OVER (ORDER BY price DESC) AS rank,
    DENSE_RANK() OVER (ORDER BY price DESC) AS dense_rank
FROM products;
```

**Example Results:**
```
name     | price | row_num | rank | dense_rank
---------|-------|---------|------|------------
Laptop   | 999   | 1       | 1    | 1
Monitor  | 500   | 2       | 2    | 2
Mouse    | 500   | 3       | 2    | 2  -- Same price as Monitor
Keyboard | 79    | 4       | 4    | 3  -- RANK skips 3, DENSE_RANK doesn't
```

---

## 📊 NTILE - Distribute into Buckets

```sql
-- Divide into 4 quartiles
SELECT 
    name,
    price,
    NTILE(4) OVER (ORDER BY price) AS price_quartile
FROM products;
```

---

## ⬆️⬇️ LAG & LEAD - Access Previous/Next Rows

### **LAG - Previous Row**
```sql
SELECT 
    order_date,
    total_amount,
    LAG(total_amount) OVER (ORDER BY order_date) AS previous_order_amount,
    total_amount - LAG(total_amount) OVER (ORDER BY order_date) AS difference
FROM orders;
```

### **LEAD - Next Row**
```sql
SELECT 
    order_date,
    total_amount,
    LEAD(total_amount) OVER (ORDER BY order_date) AS next_order_amount
FROM orders;
```

### **With Offset and Default**
```sql
SELECT 
    order_date,
    total_amount,
    LAG(total_amount, 2, 0) OVER (ORDER BY order_date) AS two_orders_ago
    -- Offset=2, Default=0 if no previous row
FROM orders;
```

---

## 🎯 FIRST_VALUE & LAST_VALUE

```sql
SELECT 
    order_id,
    order_date,
    total_amount,
    FIRST_VALUE(total_amount) OVER (ORDER BY order_date) AS first_order,
    LAST_VALUE(total_amount) OVER (
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS last_order
FROM orders;
```

---

## 📊 Aggregate Functions as Window Functions

```sql
SELECT 
    order_id,
    customer_id,
    total_amount,
    -- Running total
    SUM(total_amount) OVER (ORDER BY order_id) AS running_total,
    
    -- Average up to current row
    AVG(total_amount) OVER (ORDER BY order_id) AS running_avg,
    
    -- Count up to current row
    COUNT(*) OVER (ORDER BY order_id) AS running_count,
    
    -- Total by customer
    SUM(total_amount) OVER (PARTITION BY customer_id) AS customer_total
FROM orders;
```

---

## 🔥 Real-World Examples

### **Example 1: Top 3 Products per Category**
```sql
WITH ranked AS (
    SELECT 
        product_id,
        name,
        category_id,
        price,
        ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY price DESC) AS rank
    FROM products
)
SELECT * FROM ranked WHERE rank <= 3;
```

### **Example 2: Month-over-Month Growth**
```sql
WITH monthly_sales AS (
    SELECT 
        DATE_TRUNC('month', order_date) AS month,
        SUM(total_amount) AS total_sales
    FROM orders
    GROUP BY DATE_TRUNC('month', order_date)
)
SELECT 
    month,
    total_sales,
    LAG(total_sales) OVER (ORDER BY month) AS previous_month,
    ROUND(
        (total_sales - LAG(total_sales) OVER (ORDER BY month)) / 
        LAG(total_sales) OVER (ORDER BY month) * 100, 
        2
    ) AS growth_percent
FROM monthly_sales;
```

### **Example 3: Customer Lifetime Value Running Total**
```sql
SELECT 
    customer_id,
    order_date,
    total_amount,
    SUM(total_amount) OVER (
        PARTITION BY customer_id 
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS lifetime_value,
    ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date) AS order_number
FROM orders
ORDER BY customer_id, order_date;
```

---

## 📏 Frame Clauses

```sql
-- ROWS: Physical rows
-- RANGE: Logical range based on values

-- Current row only
ROWS BETWEEN CURRENT ROW AND CURRENT ROW

-- From start to current
ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW

-- From current to end
ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING

-- All rows
ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING

-- Moving average (3 rows)
ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
```

---

## 💼 Pro Tips

**Tip 1:** Use window functions instead of self-joins
```sql
-- ❌ Slow self-join
SELECT o1.*, o2.total_amount AS previous_amount
FROM orders o1
LEFT JOIN orders o2 ON o1.customer_id = o2.customer_id 
    AND o2.order_id = (
        SELECT MAX(order_id) FROM orders 
        WHERE customer_id = o1.customer_id AND order_id < o1.order_id
    );

-- ✅ Fast window function
SELECT 
    *,
    LAG(total_amount) OVER (PARTITION BY customer_id ORDER BY order_id) AS previous_amount
FROM orders;
```

---

**Next Module:** [09-Subqueries and CTEs](09-subqueries-and-ctes.md) →
