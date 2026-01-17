# Module 12: Transactions and Concurrency Control

## 📚 Overview

**Transactions** ensure data integrity through ​ACID properties.

---

## 🎯 ACID Properties

### **A - Atomicity**
All operations succeed or all fail (no partial updates)

### **C - Consistency**
Database moves from one valid state to another

### **I - Isolation**
Concurrent transactions don't interfere

### **D - Durability**
Committed changes survive crashes

---

## 🔄 Transaction Commands

```sql
BEGIN;  -- or START TRANSACTION;
    UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
    UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;
COMMIT;  -- Save changes

-- OR

ROLLBACK;  -- Undo changes
```

---

## 🔐 Isolation Levels

### **1. READ UNCOMMITTED**
- Lowest isolation
- Can read uncommitted changes (dirty reads)
- Rarely used

### **2. READ COMMITTED** ⭐ (PostgreSQL default)
- Can only read committed data
- Prevents dirty reads
- Allows non-repeatable reads

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

### **3. REPEATABLE READ** (MySQL default)
- Same query returns same results within transaction
- Prevents non-repeatable reads
- Allows phantom reads

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

### **4. SERIALIZABLE**
- Highest isolation
- Transactions execute as if serial
- Prevents all anomalies
- Slowest performance

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

---

## ⚠️ Concurrency Problems

### **Dirty Read**
```
TX1: UPDATE products SET price = 100 WHERE id = 1;
TX2: SELECT price FROM products WHERE id = 1;  -- Reads 100 (uncommitted!)
TX1: ROLLBACK;  -- TX2 read invalid data!
```

### **Non-Repeatable Read**
```
TX1: SELECT price FROM products WHERE id = 1;  -- Returns 50
TX2: UPDATE products SET price = 100 WHERE id = 1; COMMIT;
TX1: SELECT price FROM products WHERE id = 1;  -- Returns 100 (changed!)
```

### **Phantom Read**
```
TX1: SELECT COUNT(*) FROM products WHERE price > 100;  -- Returns 5
TX2: INSERT INTO products VALUES (..., 150); COMMIT;
TX1: SELECT COUNT(*) FROM products WHERE price > 100;  -- Returns 6 (phantom!)
```

---

## 🔒 Locking

### **Row-Level Locks**
```sql
SELECT * FROM products WHERE product_id = 1 FOR UPDATE;
-- Locks this row until transaction commits

SELECT * FROM products WHERE product_id = 1 FOR SHARE;
-- Shared lock (allows other reads, blocks writes)
```

### **Table-Level Locks**
```sql
LOCK TABLE products IN EXCLUSIVE MODE;
```

---

## 💾 SAVEPOINTS

```sql
BEGIN;
    INSERT INTO orders (...) VALUES (...);
    
    SAVEPOINT sp1;
    
    INSERT INTO order_items (...) VALUES (...);
    
    SAVEPOINT sp2;
    
    INSERT INTO order_items (...) VALUES (...);
    
    -- Undo last insert only
    ROLLBACK TO SAVEPOINT sp2;
    
    -- Undo all order_items
    ROLLBACK TO SAVEPOINT sp1;
    
COMMIT;
```

---

## 🔥 Real-World Example: Bank Transfer

```sql
CREATE OR REPLACE FUNCTION transfer_money(
    from_account INT,
    to_account INT,
    amount DECIMAL
) RETURNS VOID AS $$
DECLARE
    from_balance DECIMAL;
BEGIN
    -- Lock source account
    SELECT balance INTO from_balance
    FROM accounts
    WHERE account_id = from_account
    FOR UPDATE;
    
    -- Check sufficient funds
    IF from_balance < amount THEN
        RAISE EXCEPTION 'Insufficient funds';
    END IF;
    
    -- Deduct from source
    UPDATE accounts 
    SET balance = balance - amount
    WHERE account_id = from_account;
    
    -- Add to destination
    UPDATE accounts
    SET balance = balance + amount
    WHERE account_id = to_account;
    
    -- Implicit COMMIT when function returns
END;
$$ LANGUAGE plpgsql;

-- Use it
SELECT transfer_money(1, 2, 500.00);
```

---

## 💼 Pro Tips

**Tip 1:** Keep Transactions Short
```sql
-- ❌ BAD: Long transaction
BEGIN;
    SELECT * FROM large_table;  -- Takes 10 seconds
    -- Do business logic
    UPDATE ...;
COMMIT;

-- ✅ GOOD: Short transaction
-- Query outside transaction
SELECT * FROM large_table;
-- Do business logic

BEGIN;
    UPDATE ...;
COMMIT;  -- Fast!
```

**Tip 2:** Handle Deadlocks
```sql
BEGIN;
    SET LOCAL lock_timeout = '5s';
    
    -- Your queries
    
COMMIT;
```

---

**Next Module:** [13-Stored Procedures, Functions, Triggers](13-stored-procedures-functions-triggers.md) →
