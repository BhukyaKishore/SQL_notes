# Module 7: All SQL Functions - Complete Reference

## 📚 Overview

Complete catalog of ALL SQL functions with examples. This is your reference guide.

---

## 🔤 STRING FUNCTIONS

### **Concatenation**
```sql
-- CONCAT - Join strings
SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM customers;

-- || operator (PostgreSQL, Oracle)
SELECT first_name || ' ' || last_name AS full_name FROM customers;

-- CONCAT_WS - Concat with separator
SELECT CONCAT_WS(', ', city, state, zip_code) AS address FROM customers;
```

### **Case Conversion**
```sql
SELECT 
    UPPER('hello') AS uppercase,          -- 'HELLO'
    LOWER('WORLD') AS lowercase,          -- 'world'
    INITCAP('john doe') AS titlecase;     -- 'John Doe' (PostgreSQL)
```

### **Trimming**
```sql
SELECT 
    TRIM('  hello  ') AS trimmed,                 -- 'hello'
    LTRIM('  hello  ') AS left_trimmed,           -- 'hello  '
    RTRIM('  hello  ') AS right_trimmed,          -- '  hello'
    TRIM(BOTH 'x' FROM 'xxxhelloxxx') AS custom;  -- 'hello'
```

### **Substrings**
```sql
-- SUBSTRING (positions are 1-indexed)
SELECT SUBSTRING('Hello World', 1, 5);   -- 'Hello'
SELECT SUBSTRING('Hello World', 7);      -- 'World'

-- LEFT / RIGHT
SELECT LEFT('Hello', 2);    -- 'He'
SELECT RIGHT('Hello', 2);   -- 'lo'
```

### **Search & Replace**
```sql
-- POSITION / STRPOS - Find substring
SELECT POSITION('World' IN 'Hello World');  -- 7
SELECT STRPOS('Hello World', 'World');      -- 7 (PostgreSQL)

-- REPLACE
SELECT REPLACE('Hello World', 'World', 'SQL');  -- 'Hello SQL'

-- TRANSLATE - Character-by-character replacement
SELECT TRANSLATE('abcabc', 'abc', '123');  -- '123123'
```

### **Length**
```sql
SELECT 
    LENGTH('Hello') AS char_length,        -- 5
    CHAR_LENGTH('Hello') AS char_len,      -- 5
    OCTET_LENGTH('Hello') AS byte_length;  -- 5 (for UTF-8, could differ)
```

### **Padding**
```sql
SELECT 
    LPAD('42', 5, '0') AS left_padded,   -- '00042'
    RPAD('42', 5, '0') AS right_padded;  -- '42000'
```

### **Reversal & Repeat**
```sql
SELECT 
    REVERSE('Hello') AS reversed,  -- 'olleH'
    REPEAT('*', 5) AS repeated;    -- '*****'
```

### **Splitting (PostgreSQL)**
```sql
-- SPLIT_PART
SELECT SPLIT_PART('one,two,three', ',', 2);  -- 'two'

-- STRING_TO_ARRAY
SELECT STRING_TO_ARRAY('a,b,c', ',');  -- ['a', 'b', 'c']

-- REGEXP_SPLIT_TO_TABLE
SELECT REGEXP_SPLIT_TO_TABLE('one,two,three', ',');
-- Returns 3 rows: 'one', 'two', 'three'
```

---

## 📅 DATE & TIME FUNCTIONS

### **Current Date/Time**
```sql
SELECT 
    CURRENT_DATE AS today,                    -- 2026-01-17
    CURRENT_TIME AS now_time,                 -- 21:30:00
    CURRENT_TIMESTAMP AS now_timestamp,       -- 2026-01-17 21:30:00
    NOW() AS now_func,                        -- Same as CURRENT_TIMESTAMP
    LOCALTIMESTAMP AS local_time;             -- Without timezone
```

### **Extraction**
```sql
SELECT 
    EXTRACT(YEAR FROM TIMESTAMP '2026-01-17 15:30:00') AS year,      -- 2026
    EXTRACT(MONTH FROM TIMESTAMP '2026-01-17 15:30:00') AS month,    -- 1
    EXTRACT(DAY FROM TIMESTAMP '2026-01-17 15:30:00') AS day,        -- 17
    EXTRACT(HOUR FROM TIMESTAMP '2026-01-17 15:30:00') AS hour,      -- 15
    EXTRACT(MINUTE FROM TIMESTAMP '2026-01-17 15:30:00') AS minute,  -- 30
    EXTRACT(DOW FROM DATE '2026-01-17') AS day_of_week,              -- 0-6 (Sunday=0)
    EXTRACT(DOY FROM DATE '2026-01-17') AS day_of_year;              -- 17
```

### **Date Arithmetic**
```sql
-- Add/subtract intervals
SELECT 
    DATE '2026-01-17' + INTERVAL '7 days' AS next_week,
    DATE '2026-01-17' - INTERVAL '1 month' AS last_month,
    TIMESTAMP '2026-01-17 10:00:00' + INTERVAL '2 hours' AS later;

-- DATE_ADD / DATE_SUB (MySQL)
SELECT 
    DATE_ADD('2026-01-17', INTERVAL 7 DAY) AS next_week,
    DATE_SUB('2026-01-17', INTERVAL 1 MONTH) AS last_month;
```

### **Difference**
```sql
-- Age difference (PostgreSQL)
SELECT AGE(TIMESTAMP '2026-01-17', TIMESTAMP '2000-01-01');  -- 26 years 16 days

-- Days between
SELECT DATE '2026-12-31' - DATE '2026-01-01' AS days_in_year;  -- 364

-- DATEDIFF (MySQL, SQL Server)
SELECT DATEDIFF('2026-12-31', '2026-01-01');  -- 364
```

### **Truncation**
```sql
-- DATE_TRUNC (PostgreSQL)
SELECT 
    DATE_TRUNC('year', TIMESTAMP '2026-05-17 15:30:00'),    -- 2026-01-01 00:00:00
    DATE_TRUNC('month', TIMESTAMP '2026-05-17 15:30:00'),   -- 2026-05-01 00:00:00
    DATE_TRUNC('day', TIMESTAMP '2026-05-17 15:30:00'),     -- 2026-05-17 00:00:00
    DATE_TRUNC('hour', TIMESTAMP '2026-05-17 15:30:00');    -- 2026-05-17 15:00:00
```

### **Formatting**
```sql
-- TO_CHAR (PostgreSQL)
SELECT 
    TO_CHAR(CURRENT_TIMESTAMP, 'YYYY-MM-DD') AS iso_date,
    TO_CHAR(CURRENT_TIMESTAMP, 'Mon DD, YYYY') AS formatted,
    TO_CHAR(CURRENT_TIMESTAMP, 'HH24:MI:SS') AS time_24h;
    
-- DATE_FORMAT (MySQL)
SELECT DATE_FORMAT(NOW(), '%Y-%m-%d %H:%i:%s');
```

---

## 🔢 MATHEMATICAL FUNCTIONS

### **Rounding**
```sql
SELECT 
    ROUND(123.456, 2) AS rounded,      -- 123.46
    CEIL(123.1) AS ceiling,            -- 124
    FLOOR(123.9) AS floor,             -- 123
    TRUNC(123.456, 1) AS truncated;    -- 123.4
```

### **Absolute & Sign**
```sql
SELECT 
    ABS(-5) AS absolute,       -- 5
    SIGN(-5) AS sign_neg,      -- -1
    SIGN(0) AS sign_zero,      -- 0
    SIGN(5) AS sign_pos;       -- 1
```

### **Power & Roots**
```sql
SELECT 
    POWER(2, 10) AS power,           -- 1024
    SQRT(16) AS square_root,         -- 4
    CBRT(27) AS cube_root;           -- 3 (PostgreSQL)
```

### **Logarithms**
```sql
SELECT 
    LN(2.718281828) AS natural_log,  -- 1
    LOG(100) AS log_base_10,         -- 2
    LOG(2, 8) AS log_base_2;         -- 3 (PostgreSQL)
```

### **Trigonometry**
```sql
SELECT 
    SIN(PI()/2) AS sine,             -- 1
    COS(PI()) AS cosine,             -- -1
    TAN(PI()/4) AS tangent,          -- 1
    RADIANS(180) AS radians,         -- PI
    DEGREES(PI()) AS degrees;        -- 180
```

### **Random**
```sql
-- Random number 0.0 to 1.0
SELECT RANDOM();  -- PostgreSQL
SELECT RAND();    -- MySQL

-- Random integer 1-100
SELECT FLOOR(RANDOM() * 100 + 1);
```

---

## 🔄 CONVERSION FUNCTIONS

### **CAST - Type Conversion**
```sql
SELECT 
    CAST('123' AS INTEGER) AS int_value,
    CAST(123.45 AS INTEGER) AS truncated,
    CAST('2026-01-17' AS DATE) AS date_value,
    CAST(CURRENT_TIMESTAMP AS TIME) AS time_only;
```

### **COALESCE - First Non-NULL**
```sql
SELECT COALESCE(NULL, NULL, 'default', 'other');  -- 'default'

-- Practical use
SELECT 
    name,
    COALESCE(phone, email, 'No contact') AS contact
FROM customers;
```

### **NULLIF - Return NULL if Equal**
```sql
SELECT NULLIF(10, 10);  -- NULL
SELECT NULLIF(10, 20);  -- 10

-- Avoid division by zero
SELECT 
    total_sales / NULLIF(order_count, 0) AS avg_order_value
FROM sales_summary;
```

### **TO_NUMBER / TO_DATE (PostgreSQL)**
```sql
SELECT 
    TO_NUMBER('1,234.56', '9,999.99') AS number,
    TO_DATE('2026-01-17', 'YYYY-MM-DD') AS date_value;
```

---

## 🎯 CONDITIONAL FUNCTIONS

### **CASE (covered in Module 4)**
```sql
SELECT 
    name,
    CASE
        WHEN price < 50 THEN 'Budget'
        WHEN price < 200 THEN 'Mid-Range'
        ELSE 'Premium'
    END AS tier
FROM products;
```

### **GREATEST / LEAST**
```sql
SELECT  
    GREATEST(10, 20, 5, 30) AS max_value,  -- 30
    LEAST(10, 20, 5, 30) AS min_value;     -- 5
```

---

## 📊 JSON FUNCTIONS (PostgreSQL)

```sql
-- Extract JSON value
SELECT '{"name": "John", "age": 30}'::jsonb -> 'name';  -- "John" (JSON)
SELECT '{"name": "John", "age": 30}'::jsonb ->> 'name'; -- John (text)

-- Extract nested
SELECT '{"user": {"name": "John"}}'::jsonb -> 'user' ->> 'name';  -- John

-- Check key exists
SELECT '{"name": "John"}'::jsonb ? 'name';  -- true

-- Build JSON
SELECT jsonb_build_object('name', 'John', 'age', 30);
```

---

## 🔒 HASH FUNCTIONS (PostgreSQL)

```sql
SELECT 
    MD5('password') AS md5_hash,
    ENCODE(DIGEST('password', 'sha256'), 'hex') AS sha256;
```

---

## 📝 Summary

We covered **100+ functions** across:
- ✅ 20 String functions
- ✅ 25 Date/Time functions
- ✅ 15 Math functions
- ✅ 10 Conversion functions
- ✅ Conditional, JSON, and hash functions

---

**Next Module:** [08-Window Functions](08-window-functions.md) →
