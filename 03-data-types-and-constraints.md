# Module 3: Data Types and Constraints

## 📚 Overview

Choosing the right data type is crucial for:
- **Storage efficiency** - Smaller types save space
- **Performance** - Appropriate types speed up queries
- **Data integrity** - Constraints prevent bad data

---

## 🔢 Numeric Data Types

### **Integer Types**

| Type | Storage | Range | Use Case |
|------|---------|-------|----------|
| **SMALLINT** | 2 bytes | -32,768 to 32,767 | Age, quantity |
| **INTEGER/INT** | 4 bytes | -2.1B to 2.1B | Most IDs, counts |
| **BIGINT** | 8 bytes | -9.2 quintillion to 9.2 quintillion | Large IDs, timestamps |
| **SERIAL** | 4 bytes | Auto-increment integer | Primary keys |
| **BIGSERIAL** | 8 bytes | Auto-increment bigint | Large table PKs |

```sql
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    category_id SMALLINT NOT NULL,
    stock_quantity INTEGER DEFAULT 0,
    views_count BIGINT DEFAULT 0
);
```

### **Decimal/Numeric Types**

| Type | Storage | Precision | Use Case |
|------|---------|-----------|----------|
| **DECIMAL(p,s)** | Variable | Exact | Money, precise calculations |
| **NUMERIC(p,s)** | Variable | Exact | Same as DECIMAL |
| **REAL** | 4 bytes | 6 decimal digits | Scientific data |
| **DOUBLE PRECISION** | 8 bytes | 15 decimal digits | Scientific data |

```sql
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    total_amount DECIMAL(10, 2),  -- Up to 99,999,999.99
    tax_rate DECIMAL(5, 4),       -- Up to 9.9999 (99.99%)
    discount_percentage REAL       -- Approximate is OK
);
```

**💡 Pro Tip:** Always use DECIMAL for money, never REAL/DOUBLE!

```sql
-- ❌ DON'T do this for money
CREATE TABLE bad_orders (
    total REAL  -- Can have rounding errors!
);

-- ✅ DO this
CREATE TABLE orders (
    total DECIMAL(10, 2)  -- Exact precision
);
```

---

## 📝 Character/String Data Types

| Type | Max Length | Storage | Use Case |
|------|------------|---------|----------|
| **CHAR(n)** | Fixed n | n bytes (padded) | Fixed-length codes (e.g., country codes) |
| **VARCHAR(n)** | Variable, max n | Actual length + overhead | Names, emails, descriptions |
| **TEXT** | Unlimited | Actual length + overhead | Long articles, comments |

```sql
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    country_code CHAR(2),           -- 'US', 'UK' (always 2 chars)
    email VARCHAR(255) NOT NULL,    -- Variable length
    first_name VARCHAR(50),
    biography TEXT                   -- Unlimited length
);
```

**Storage Comparison:**
```sql
-- CHAR(10) storing 'Hello'
-- Storage: 'Hello     ' (10 bytes, padded)

-- VARCHAR(10) storing 'Hello'
-- Storage: 'Hello' (5 bytes + overhead)
```

**💡 Pro Tip:** Use VARCHAR unless you need fixed-length (rare).

---

## 📅 Date and Time Types

| Type | Storage | Range | Precision | Example |
|------|---------|-------|-----------|---------|
| **DATE** | 4 bytes | 4713 BC to 5874897 AD | Day | 2026-01-17 |
| **TIME** | 8 bytes | 00:00:00 to 24:00:00 | Microsecond | 14:30:00 |
| **TIME WITH TIME ZONE** | 12 bytes | Same | Microsecond | 14:30:00+05:30 |
| **TIMESTAMP** | 8 bytes | 4713 BC to 294276 AD | Microsecond | 2026-01-17 14:30:00 |
| **TIMESTAMP WITH TIME ZONE** | 8 bytes | Same | Microsecond | 2026-01-17 14:30:00+05:30 |
| **INTERVAL** | 16 bytes | -178M years to 178M years | Microsecond | 5 days 3 hours |

```sql
CREATE TABLE events (
    event_id SERIAL PRIMARY KEY,
    event_name VARCHAR(200) NOT NULL,
    event_date DATE NOT NULL,
    start_time TIME NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    scheduled_at TIMESTAMP WITH TIME ZONE,
    duration INTERVAL
);

-- Insert examples
INSERT INTO events (event_name, event_date, start_time, duration)
VALUES ('Conference', '2026-03-15', '09:00:00', '8 hours');
```

**💡 Pro Tip:** Always use TIMESTAMP WITH TIME ZONE for user-facing timestamps!

---

## ✅ Boolean Type

```sql
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    name VARCHAR(200),
    is_active BOOLEAN DEFAULT TRUE,
    is_featured BOOLEAN DEFAULT FALSE
);

-- Query
SELECT * FROM products WHERE is_active = TRUE;
SELECT * FROM products WHERE is_active;  -- Same as above
SELECT * FROM products WHERE NOT is_active;  -- FALSE or NULL
```

---

## 📦 Binary Data Types

| Type | Max Size | Use Case |
|------|----------|----------|
| **BYTEA** (PostgreSQL) | 1 GB | Images, files, encrypted data |
| **BLOB** (MySQL) | 65,535 bytes | Small files |
| **MEDIUMBLOB** (MySQL) | 16 MB | Images |
| **LONGBLOB** (MySQL) | 4 GB | Large files |

```sql
CREATE TABLE documents (
    document_id SERIAL PRIMARY KEY,
    filename VARCHAR(255) NOT NULL,
    file_data BYTEA NOT NULL,
    file_size INTEGER,
    mime_type VARCHAR(100)
);
```

**💡 Pro Tip:** Store files in S3/cloud storage, store URLs in database!

---

## 🎯 Constraints

### **1. NOT NULL - Require Value**

```sql
CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,  -- Required
    last_name VARCHAR(50) NOT NULL,    -- Required
    middle_name VARCHAR(50),           -- Optional
    email VARCHAR(255) NOT NULL
);
```

### **2. UNIQUE - No Duplicates**

```sql
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,  -- Single column unique
    username VARCHAR(50) UNIQUE NOT NULL
);

-- Composite unique constraint
CREATE TABLE enrollments (
    student_id INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    enrollment_date DATE NOT NULL,
    
    UNIQUE (student_id, course_id)  -- Student can't enroll in same course twice
);
```

### **3. PRIMARY KEY - Unique Identifier**

```sql
-- Single column primary key
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY
);

-- Composite primary key
CREATE TABLE order_items (
    order_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL,
    
    PRIMARY KEY (order_id, product_id)
);
```

### **4. FOREIGN KEY - Referential Integrity**

```sql
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
        ON DELETE CASCADE      -- Delete orders when customer deleted
        ON UPDATE CASCADE      -- Update order.customer_id when customer_id changes
);
```

**Foreign Key Actions:**
| Action | Behavior |
|--------|----------|
| **CASCADE** | Delete/update child rows when parent deleted/updated |
| **SET NULL** | Set foreign key to NULL when parent deleted/updated |
| **SET DEFAULT** | Set foreign key to default value |
| **RESTRICT** | Prevent deletion if child rows exist (default) |
| **NO ACTION** | Same as RESTRICT but check can be deferred |

### **5. CHECK - Custom Validation**

```sql
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    price DECIMAL(10, 2) NOT NULL CHECK (price > 0),
    stock_quantity INTEGER CHECK (stock_quantity >= 0),
    discount_percent DECIMAL(5, 2) CHECK (discount_percent BETWEEN 0 AND 100),
    
    -- Table-level check constraint
    CONSTRAINT check_price_after_discount 
        CHECK (price * (1 - discount_percent/100) > 0)
);

-- Check with multiple conditions
CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    hire_date DATE NOT NULL,
    termination_date DATE,
    salary DECIMAL(10, 2) NOT NULL,
    
    CONSTRAINT check_dates 
        CHECK (termination_date IS NULL OR termination_date > hire_date),
    CONSTRAINT check_reasonable_salary
        CHECK (salary BETWEEN 20000 AND 500000)
);
```

### **6. DEFAULT - Default Values**

```sql
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20) DEFAULT 'pending',
    is_paid BOOLEAN DEFAULT FALSE,
    tax_rate DECIMAL(5, 4) DEFAULT 0.0850,  -- 8.5%
    shipping_method VARCHAR(50) DEFAULT 'standard'
);
```

---

## 🔍 Advanced Data Types (PostgreSQL)

### **JSON/JSONB**

```sql
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    name VARCHAR(200),
    attributes JSONB  -- Faster than JSON, supports indexing
);

INSERT INTO products (name, attributes) VALUES 
('Laptop', '{"brand": "Dell", "cpu": "Intel i7", "ram_gb": 16, "ports": ["USB-C", "HDMI"]}');

-- Query JSON
SELECT name, attributes->>'brand' AS brand
FROM products
WHERE attributes->>'cpu' = 'Intel i7';

-- Create index on JSON field
CREATE INDEX idx_products_brand ON products ((attributes->>'brand'));
```

### **ARRAY**

```sql
CREATE TABLE blog_posts (
    post_id SERIAL PRIMARY KEY,
    title VARCHAR(200),
    tags TEXT[]  -- Array of text
);

INSERT INTO blog_posts (title, tags) VALUES 
('SQL Tutorial', ARRAY['sql', 'database', 'tutorial']);

-- Query array
SELECT * FROM blog_posts WHERE 'sql' = ANY(tags);
SELECT * FROM blog_posts WHERE tags @> ARRAY['sql', 'database'];
```

### **ENUM**

```sql
CREATE TYPE order_status AS ENUM ('pending', 'processing', 'shipped', 'delivered', 'cancelled');

CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    status order_status DEFAULT 'pending'
);
```

### **UUID**

```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE sessions (
    session_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 💼 Best Practices

1. **Choose smallest appropriate type**
2. **Use NOT NULL when possible**
3. **Always use DECIMAL for money**
4. **Use TIMESTAMP WITH TIME ZONE**
5. **Add CHECK constraints for validation**
6. **Use SERIAL for auto-increment PKs**
7. **Store large files outside database**

---

**Next Module:** [04-Basic Queries and Filtering](04-basic-queries.md) →
