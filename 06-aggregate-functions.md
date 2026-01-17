# Module 6: Aggregate Functions and GROUP BY

## 📚 Overview

Aggregate functions perform calculations on sets of rows and return a single value.

---

## 🔢 Core Aggregate Functions

### **COUNT - Count Rows**
```sql
-- Count all rows
SELECT COUNT(*) AS total_products FROM products;

-- Count non-NULL values
SELECT COUNT(description) FROM products;

-- Count distinct values
SELECT COUNT(DISTINCT category_id) AS unique_categories FROM products;

-- Count with condition
SELECT COUNT(*) FILTER (WHERE price > 100) AS expensive_products FROM products;
```

### **SUM - Total**
```sql
SELECT SUM(total_amount) AS total_sales FROM orders;

SELECT SUM(quantity * price) AS order_total 
FROM order_items 
WHERE order_id = 101;
```

### **AVG - Average**
```sql
SELECT AVG(price) AS avg_price FROM products;

-- Rounding average
SELECT ROUND(AVG(price), 2) AS avg_price FROM products;

-- Average excluding NULLs (default behavior)
SELECT AVG(rating) FROM products;  -- NULL values ignored
```

### **MIN / MAX - Minimum / Maximum**
```sql
SELECT 
    MIN(price) AS cheapest,
    MAX(price) AS most_expensive
FROM products;

-- With dates
SELECT 
    MIN(order_date) AS first_order,
    MAX(order_date) AS latest_order
FROM orders;
```

### **STRING_AGG / GROUP_CONCAT - Concatenate Strings**
```sql
-- PostgreSQL
SELECT STRING_AGG(name, ', ' ORDER BY name) AS product_list
FROM products
WHERE category_id = 1;

-- MySQL
SELECT GROUP_CONCAT(name ORDER BY name SEPARATOR ', ') AS product_list
FROM products  
WHERE category_id = 1;

-- Result: "Keyboard, Laptop, Mouse"
```

---

## 📊 GROUP BY - Grouping Rows

### **Basic Grouping**
```sql
-- Count products per category
SELECT 
    category_id,
    COUNT(*) AS product_count
FROM products
GROUP BY category_id;
```

### **Multiple Columns**
```sql
SELECT 
    category_id,
    is_active,
    COUNT(*) AS count,
    AVG(price) AS avg_price
FROM products
GROUP BY category_id, is_active
ORDER BY category_id, is_active;
```

### **GROUP BY with Expressions**
```sql
-- Sales by month
SELECT 
    DATE_TRUNC('month', order_date) AS month,
    COUNT(*) AS order_count,
    SUM(total_amount) AS monthly_sales
FROM orders
GROUP BY DATE_TRUNC('month', order_date)
ORDER BY month DESC;
```

---

## 🎯 HAVING - Filter Groups

**WHERE filters rows BEFORE grouping**  
**HAVING filters groups AFTER aggregation**

```sql
-- Find categories with average price > $100
SELECT 
    category_id,
    COUNT(*) AS product_count,
    AVG(price) AS avg_price
FROM products
GROUP BY category_id
HAVING AVG(price) > 100;
```

### **WHERE vs HAVING**
```sql
SELECT 
    category_id,
    COUNT(*) AS product_count
FROM products
WHERE is_active = TRUE          -- Filter before grouping
GROUP BY category_id
HAVING COUNT(*) > 5;            -- Filter after grouping
```

---

## 🔥 Real-World Examples

### **Example 1: Customer Purchase Analysis**
```sql
SELECT 
    c.customer_id,
    c.name,
    COUNT(o.order_id) AS total_orders,
    SUM(o.total_amount) AS lifetime_value,
    AVG(o.total_amount) AS avg_order_value,
    MIN(o.order_date) AS first_purchase,
    MAX(o.order_date) AS last_purchase
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
HAVING COUNT(o.order_id) > 0
ORDER BY lifetime_value DESC
LIMIT 10;
```

### **Example 2: Sales Summary by Category**
```sql
SELECT 
    cat.name AS category,
    COUNT(DISTINCT p.product_id) AS total_products,
    COUNT(oi.item_id) AS times_sold,
    SUM(oi.quantity) AS total_quantity_sold,
    ROUND(SUM(oi.quantity * oi.price), 2) AS total_revenue,
    ROUND(AVG(oi.price), 2) AS avg_selling_price
FROM categories cat
LEFT JOIN products p ON cat.category_id = p.category_id
LEFT JOIN order_items oi ON p.product_id = oi.product_id
GROUP BY cat.category_id, cat.name
ORDER BY total_revenue DESC NULLS LAST;
```

---

## 💼 Pro Tips

**Tip 1:** Always include non-aggregated columns in GROUP BY
```sql
-- ❌ ERROR
SELECT category_id, name, COUNT(*) FROM products GROUP BY category_id;

-- ✅ CORRECT
SELECT category_id, name, COUNT(*) FROM products GROUP BY category_id, name;
```

**Tip 2:** Use FILTER for conditional aggregates
```sql
SELECT 
    category_id,
    COUNT(*) AS total,
    COUNT(*) FILTER (WHERE price > 100) AS expensive_count,
    COUNT(*) FILTER (WHERE price <= 100) AS affordable_count
FROM products
GROUP BY category_id;
```

---

**Next Module:** [07-All SQL Functions](07-all-functions.md) →
