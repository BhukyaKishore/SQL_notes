# Module 13: Stored Procedures, Functions, and Triggers

## 📚 Overview

**Functions:** Return values, used in SELECT  
**Procedures:** Execute actions, called with CALL  
**Triggers:** Automatically execute on events  

---

## 🎯 FUNCTIONS (PostgreSQL)

### **Create Function**
```sql
CREATE OR REPLACE FUNCTION calculate_discount(
    price DECIMAL,
    discount_percent DECIMAL
) RETURNS DECIMAL AS $$
BEGIN
    RETURN price * (1 - discount_percent / 100);
END;
$$ LANGUAGE plpgsql;

-- Use function
SELECT 
    name,
    price,
    calculate_discount(price, 10) AS discounted_price
FROM products;
```

### **Function with Table Return**
```sql
CREATE OR REPLACE FUNCTION get_customer_orders(cust_id INT)
RETURNS TABLE(order_id INT, order_date TIMESTAMP, total DECIMAL) AS $$
BEGIN
    RETURN QUERY
    SELECT o.order_id, o.order_date, o.total_amount
    FROM orders o
    WHERE o.customer_id = cust_id
    ORDER BY o.order_date DESC;
END;
$$ LANGUAGE plpgsql;

-- Use it
SELECT * FROM get_customer_orders(1);
```

---

## 📦 STORED PROCEDURES

### **Create Procedure** (PostgreSQL 11+)
```sql
CREATE OR REPLACE PROCEDURE process_order(
    p_customer_id INT,
    p_product_id INT,
    p_quantity INT
) LANGUAGE plpgsql AS $$
DECLARE
    v_order_id INT;
    v_price DECIMAL;
BEGIN
    -- Get price
    SELECT price INTO v_price FROM products WHERE product_id = p_product_id;
    
    -- Create order
    INSERT INTO orders (customer_id, order_date, total_amount)
    VALUES (p_customer_id, CURRENT_TIMESTAMP, v_price * p_quantity)
    RETURNING order_id INTO v_order_id;
    
    -- Add order item
    INSERT INTO order_items (order_id, product_id, quantity, price)
    VALUES (v_order_id, p_product_id, p_quantity, v_price);
    
    -- Update stock
    UPDATE products SET stock_quantity = stock_quantity - p_quantity
    WHERE product_id = p_product_id;
    
    COMMIT;
END;
$$;

-- Call procedure
CALL process_order(1, 101, 5);
```

---

## ⚡ TRIGGERS

### **BEFORE Trigger**
```sql
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_timestamp
BEFORE UPDATE ON products
FOR EACH ROW
EXECUTE FUNCTION update_updated_at();
```

### **AFTER Trigger - Audit Log**
```sql
CREATE TABLE audit_log (
    log_id SERIAL PRIMARY KEY,
    table_name VARCHAR(50),
    action VARCHAR(10),
    old_data JSONB,
    new_data JSONB,
    changed_by VARCHAR(100),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE OR REPLACE FUNCTION log_price_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.price != NEW.price THEN
        INSERT INTO audit_log (table_name, action, old_data, new_data, changed_by)
        VALUES (
            TG_TABLE_NAME,
            TG_OP,
            jsonb_build_object('price', OLD.price),
            jsonb_build_object('price', NEW.price),
            CURRENT_USER
        );
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_audit_price_changes
AFTER UPDATE ON products
FOR EACH ROW
EXECUTE FUNCTION log_price_changes();
```

### **INSTEAD OF Trigger** (for views)
```sql
-- Make view updatable
CREATE OR REPLACE FUNCTION update_customer_view()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE customers
    SET 
        first_name = NEW.first_name,
        last_name = NEW.last_name
    WHERE customer_id = NEW.customer_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_customer_view
INSTEAD OF UPDATE ON customer_view
FOR EACH ROW
EXECUTE FUNCTION update_customer_view();
```

---

## 🔥 Real-World Example: Auto-Update Materialized View

```sql
CREATE OR REPLACE FUNCTION refresh_sales_summary()
RETURNS TRIGGER AS $$
BEGIN
    REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_sales_summary;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_refresh_sales
AFTER INSERT OR UPDATE OR DELETE ON orders
FOR EACH STATEMENT
EXECUTE FUNCTION refresh_sales_summary();
```

---

## 💼 Pro Tips

**Tip 1:** Use SECURITY DEFINER with Caution
```sql
-- Function runs with owner's privileges (like sudo)
CREATE FUNCTION sensitive_function()
RETURNS TEXT
SECURITY DEFINER  -- BE CAREFUL!
AS $$
    SELECT password FROM users;  -- Regular users can now access passwords!
$$ LANGUAGE SQL;
```

**Tip 2:** Drop Triggers/Functions
```sql
DROP TRIGGER IF EXISTS trigger_name ON table_name;
DROP FUNCTION IF EXISTS function_name(param_types);
```

---

**Next Module:** [14-Query Execution Order](14-query-execution-order.md) →
