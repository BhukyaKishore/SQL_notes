# Module 9: Subqueries and Common Table Expressions (CTEs)

## 📚 Overview

**Subqueries** are queries nested inside another query.  
**CTEs** are temporary named result sets for better readability.

---

## 🎯 Types of Subqueries

### **1. Scalar Subquery - Returns Single Value**
```sql
-- Get products above average price
SELECT name, price
FROM products
WHERE price > (SELECT AVG(price) FROM products);
```

### **2. Row Subquery - Returns Single Row**
```sql
SELECT *
FROM employees
WHERE (salary, department_id) = (
    SELECT MAX(salary), department_id
    FROM employees
    WHERE department_id = 5
);
```

### **3. Table Subquery - Returns Multiple Rows/Columns**
```sql
SELECT name
FROM products
WHERE product_id IN (
    SELECT product_id
    FROM order_items
    WHERE quantity > 10
);
```

---

## 📝 Subquery Locations

### **In SELECT Clause**
```sql
SELECT 
    customer_id,
    name,
    (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.customer_id) AS order_count
FROM customers c;
```

### **In FROM Clause (Derived Table)**
```sql
SELECT 
    category,
    avg_price
FROM (
    SELECT 
        category_id,
        AVG(price) AS avg_price
    FROM products
    GROUP BY category_id
) AS category_avg
WHERE avg_price > 100;
```

### **In WHERE Clause**
```sql
-- WITH IN
SELECT * FROM customers
WHERE customer_id IN (SELECT customer_id FROM orders);

-- WITH EXISTS
SELECT * FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

-- WITH ANY/ALL
SELECT * FROM products
WHERE price > ANY (SELECT price FROM products WHERE category_id = 1);

SELECT * FROM products
WHERE price > ALL (SELECT price FROM products WHERE category_id = 1);
```

---

## 🔗 Correlated Subqueries

**References column from outer query**

```sql
-- Find customers who have spent more than average
SELECT 
    c.customer_id,
    c.name,
    (SELECT SUM(total_amount) FROM orders o WHERE o.customer_id = c.customer_id) AS total_spent
FROM customers c
WHERE (
    SELECT SUM(total_amount) FROM orders o WHERE o.customer_id = c.customer_id
) > (
    SELECT AVG(order_total) 
    FROM (SELECT SUM(total_amount) AS order_total FROM orders GROUP BY customer_id) sub
);
```

---

## 🏗️ Common Table Expressions (CTEs)

**WITH clause creates temporary result set**

### **Basic CTE**
```sql
WITH high_value_customers AS (
    SELECT 
        customer_id,
        SUM(total_amount) AS lifetime_value
    FROM orders
    GROUP BY customer_id
    HAVING SUM(total_amount) > 1000
)
SELECT 
    c.name,
    hvc.lifetime_value
FROM high_value_customers hvc
JOIN customers c ON hvc.customer_id = c.customer_id
ORDER BY hvc.lifetime_value DESC;
```

### **Multiple CTEs**
```sql
WITH 
    monthly_sales AS (
        SELECT 
            DATE_TRUNC('month', order_date) AS month,
            SUM(total_amount) AS total_sales
        FROM orders
        GROUP BY DATE_TRUNC('month', order_date)
    ),
    sales_with_growth AS (
        SELECT 
            month,
            total_sales,
            LAG(total_sales) OVER (ORDER BY month) AS previous_month,
            total_sales - LAG(total_sales) OVER (ORDER BY month) AS growth
        FROM monthly_sales
    )
SELECT * FROM sales_with_growth
WHERE growth > 0;
```

---

## 🔥 Real-World Examples

### **Example 1: Customer Segmentation**
```sql
WITH customer_metrics AS (
    SELECT 
        c.customer_id,
        c.name,
        COUNT(o.order_id) AS order_count,
        SUM(o.total_amount) AS total_spent,
        MAX(o.order_date) AS last_order_date
    FROM customers c
    LEFT JOIN orders o ON c.customer_id = o.customer_id
    GROUP BY c.customer_id, c.name
)
SELECT 
    *,
    CASE
        WHEN total_spent >= 5000 THEN 'VIP'
        WHEN total_spent >= 1000 THEN 'Gold'
        WHEN total_spent >= 100 THEN 'Silver'
        ELSE 'Bronze'
    END AS tier,
    CASE
        WHEN last_order_date >= CURRENT_DATE - INTERVAL '30 days' THEN 'Active'
        WHEN last_order_date >= CURRENT_DATE - INTERVAL '90 days' THEN 'At Risk'
        ELSE 'Inactive'
    END AS status
FROM customer_metrics
ORDER BY total_spent DESC;
```

### **Example 2: Product Performance Analysis**
```sql
WITH product_sales AS (
    SELECT 
        p.product_id,
        p.name,
        p.category_id,
        COUNT(oi.item_id) AS times_sold,
        SUM(oi.quantity) AS units_sold,
        SUM(oi.quantity * oi.price) AS revenue
    FROM products p
    LEFT JOIN order_items oi ON p.product_id = oi.product_id
    GROUP BY p.product_id, p.name, p.category_id
),
category_totals AS (
    SELECT 
        category_id,
        SUM(revenue) AS category_revenue
    FROM product_sales
    GROUP BY category_id
)
SELECT 
    ps.*,
    ct.category_revenue,
    ROUND(ps.revenue / NULLIF(ct.category_revenue, 0) * 100, 2) AS percent_of_category
FROM product_sales ps
JOIN category_totals ct ON ps.category_id = ct.category_id
ORDER BY ps.revenue DESC;
```

---

## 💼 Pro Tips

**Tip 1: CTE vs Subquery**
```sql
-- ❌ Hard to read - repeated subquery
SELECT 
    (SELECT AVG(price) FROM products) AS avg_price,
    COUNT(*) FILTER (WHERE price > (SELECT AVG(price) FROM products)) AS above_avg_count
FROM products;

-- ✅ Easier to read - CTE
WITH avg_price AS (
    SELECT AVG(price) AS avg FROM products
)
SELECT 
    ap.avg AS avg_price,
    COUNT(*) FILTER (WHERE p.price > ap.avg) AS above_avg_count
FROM products p, avg_price ap
GROUP BY ap.avg;
```

**Tip 2: EXISTS vs IN for large datasets**
```sql
-- ✅ Faster - stops at first match
SELECT * FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

-- ❌ Slower - evaluates all rows
SELECT * FROM customers
WHERE customer_id IN (SELECT customer_id FROM orders);
```

---

**Next Module:** [10-Recursive CTEs](10-recursive-ctes.md) →
