# Module 10: Recursive CTEs and Hierarchical Queries

## 📚 Overview

**Recursive CTEs** allow you to query hierarchical or graph-like data structures.

---

## 🎯 Recursive CTE Syntax

```sql
WITH RECURSIVE cte_name AS (
    -- Base case (anchor member)
    SELECT ... 
    
    UNION [ALL]
    
    -- Recursive case (recursive member)
    SELECT ...
    FROM cte_name
    WHERE termination_condition
)
SELECT * FROM cte_name;
```

---

## 🌳 Example: EmployeeOrganization Chart

```sql
-- Sample data
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    manager_id INT
);

INSERT INTO employees VALUES
(1, 'Alice (CEO)', NULL),
(2, 'Bob', 1),
(3, 'Charlie', 1),
(4, 'David', 2),
(5, 'Eve', 2),
(6, 'Frank', 3);

-- Recursive query
WITH RECURSIVE org_chart AS (
    -- Base case: CEO (no manager)
    SELECT 
        employee_id,
        name,
        manager_id,
        1 AS level,
        name AS path
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive case: all subordinates
    SELECT 
        e.employee_id,
        e.name,
        e.manager_id,
        oc.level + 1,
        oc.path || ' > ' || e.name
    FROM employees e
    INNER JOIN org_chart oc ON e.manager_id = oc.employee_id
)
SELECT 
    REPEAT('  ', level - 1) || name AS org_chart,
    level,
    path
FROM org_chart
ORDER BY path;
```

**Output:**
```
org_chart           | level | path
--------------------|-------|-------------------------
Alice (CEO)         | 1     | Alice (CEO)
  Bob               | 2     | Alice (CEO) > Bob
    David           | 3     | Alice (CEO) > Bob > David
    Eve             | 3     | Alice (CEO) > Bob > Eve
  Charlie           | 2     | Alice (CEO) > Charlie
    Frank           | 3     | Alice (CEO) > Charlie > Frank
```

---

## 🔢 Example: Generate Number Series

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 
    FROM numbers 
    WHERE n < 10
)
SELECT * FROM numbers;
```

**Output:** 1, 2, 3, 4, 5, 6, 7, 8, 9, 10

---

## 📅 Example: Generate Date Series

```sql
WITH RECURSIVE dates AS (
    SELECT DATE '2026-01-01' AS date
    UNION ALL
    SELECT date + INTERVAL '1 day'
    FROM dates
    WHERE date < DATE '2026-01-31'
)
SELECT 
    date,
    EXTRACT(DOW FROM date) AS day_of_week,
    TO_CHAR(date, 'Day') AS day_name
FROM dates;
```

---

## 🗂️ Example: Category Hierarchy

```sql
CREATE TABLE categories (
    category_id INT PRIMARY KEY,
    name VARCHAR(100),
    parent_id INT
);

INSERT INTO categories VALUES
(1, 'Electronics', NULL),
(2, 'Computers', 1),
(3, 'Laptops', 2),
(4, 'Gaming Laptops', 3),
(5, 'Mobile', 1);

-- Find all descendants of "Electronics"
WITH RECURSIVE category_tree AS (
    SELECT 
        category_id,
        name,
        parent_id,
        0 AS depth,
        name AS full_path
    FROM categories
    WHERE category_id = 1  -- Electronics
    
    UNION ALL
    
    SELECT 
        c.category_id,
        c.name,
        c.parent_id,
        ct.depth + 1,
        ct.full_path || ' / ' || c.name
    FROM categories c
    INNER JOIN category_tree ct ON c.parent_id = ct.category_id
)
SELECT * FROM category_tree;
```

**Output:**
```
category_id | name           | depth | full_path
------------|----------------|-------|------------------------------
1           | Electronics    | 0     | Electronics
2           | Computers      | 1     | Electronics / Computers
3           | Laptops        | 2     | Electronics / Computers / Laptops
4           | Gaming Laptops | 3     | Electronics / Computers / Laptops / Gaming Laptops
5           | Mobile         | 1     | Electronics / Mobile
```

---

## 🔗 Example: Graph Traversal (Find All Connections)

```sql
CREATE TABLE connections (
    user_id INT,
    friend_id INT
);

-- Find all friends-of-friends
WITH RECURSIVE friend_network AS (
    SELECT 
        user_id,
        friend_id,
        1 AS degree
    FROM connections
    WHERE user_id = 1  -- Start with user 1
    
    UNION
    
    SELECT 
        fn.user_id,
        c.friend_id,
        fn.degree + 1
    FROM friend_network fn
    INNER JOIN connections c ON fn.friend_id = c.user_id
    WHERE fn.degree < 3  -- Limit depth to 3 degrees
)
SELECT DISTINCT friend_id, MIN(degree) AS closest_degree
FROM friend_network
GROUP BY friend_id
ORDER BY closest_degree;
```

---

## 📊 Example: Hierarchical Summaries

```sql
-- Sum sales up the category hierarchy
WITH RECURSIVE category_sales AS (
    -- Base case: leaf categories
    SELECT 
        c.category_id,
        c.name,
        c.parent_id,
        COALESCE(SUM(p.price), 0) AS direct_sales,
        0 AS total_sales_from_children
    FROM categories c
    LEFT JOIN products p ON c.category_id = p.category_id
    WHERE NOT EXISTS (SELECT 1 FROM categories WHERE parent_id = c.category_id)
    GROUP BY c.category_id, c.name, c.parent_id
    
    UNION ALL
    
    -- Recursive: parent categories
    SELECT 
        c.category_id,
        c.name,
        c.parent_id,
        COALESCE(SUM(p.price), 0) AS direct_sales,
        SUM(cs.direct_sales + cs.total_sales_from_children) AS total_sales_from_children
    FROM categories c
    LEFT JOIN products p ON c.category_id = p.category_id
    INNER JOIN category_sales cs ON cs.parent_id = c.category_id
    GROUP BY c.category_id, c.name, c.parent_id
)
SELECT 
    name,
    direct_sales,
    total_sales_from_children,
    direct_sales + total_sales_from_children AS total_sales
FROM category_sales
ORDER BY total_sales DESC;
```

---

## ⚠️ Infinite Recursion Protection

```sql
-- ❌ This will run forever!
WITH RECURSIVE infinite AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM infinite
)
SELECT * FROM infinite;

-- ✅ Always add termination condition
WITH RECURSIVE safe AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM safe WHERE n < 100
)
SELECT * FROM safe;
```

---

## 💼 Pro Tips

**Tip 1:** Use UNION ALL for better performance (avoids duplicate check)

**Tip 2:** Always include termination condition

**Tip 3:** Detect cycles in graphs:
```sql
WITH RECURSIVE path AS (
    SELECT 
        node_id,
        ARRAY[node_id] AS path,
        FALSE AS cycle
    FROM nodes
    WHERE node_id = 1
    
    UNION ALL
    
    SELECT 
        n.node_id,
        p.path || n.node_id,
        n.node_id = ANY(p.path) AS cycle  -- Detect if we've seen this node
    FROM nodes n
    INNER JOIN path p ON n.parent_id = p.node_id
    WHERE NOT p.cycle AND array_length(p.path, 1) < 10
)
SELECT * FROM path;
```

---

**Next Module:** [11-Views, Indexes, and Materialized Views](11-views-and-indexes.md) →
