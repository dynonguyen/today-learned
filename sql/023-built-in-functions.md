# Built-in Functions

## String Functions

```sql
-- Length
SELECT LENGTH('PostgreSQL');           -- 10
SELECT CHAR_LENGTH('PostgreSQL');      -- 10

-- Case
SELECT UPPER('hello');                 -- HELLO
SELECT LOWER('HELLO');                 -- hello
SELECT INITCAP('hello world');         -- Hello World

-- Trim
SELECT TRIM('  hello  ');             -- 'hello'
SELECT LTRIM('  hello');              -- 'hello'
SELECT RTRIM('hello  ');              -- 'hello'
SELECT TRIM(LEADING '0' FROM '0042'); -- '42'

-- Concatenation
SELECT CONCAT('Hello', ' ', 'World');          -- Hello World
SELECT 'Hello' || ' ' || 'World';             -- Hello World
SELECT CONCAT_WS(', ', 'Alice', 'Bob', 'Eve'); -- Alice, Bob, Eve

-- Substring
SELECT SUBSTRING('PostgreSQL' FROM 1 FOR 8);  -- PostgreS
SELECT LEFT('PostgreSQL', 4);                  -- Post
SELECT RIGHT('PostgreSQL', 3);                 -- SQL

-- Search & Replace
SELECT POSITION('gre' IN 'PostgreSQL');        -- 5
SELECT REPLACE('Hello World', 'World', 'SQL'); -- Hello SQL
SELECT TRANSLATE('hello', 'el', 'ip');         -- hippo

-- Split
SELECT SPLIT_PART('2026-02-27', '-', 2);       -- 02
SELECT REGEXP_MATCHES('abc123def456', '\d+', 'g');
-- {123}
-- {456}

-- Format
SELECT FORMAT('Hello, %s! You have %s items.', 'Alice', 5);
-- Hello, Alice! You have 5 items.

-- Pad
SELECT LPAD('42', 5, '0');   -- 00042
SELECT RPAD('hi', 5, '.');   -- hi...

-- Reverse and Repeat
SELECT REVERSE('hello');     -- olleh
SELECT REPEAT('ab', 3);     -- ababab
```

## Math Functions

```sql
-- Rounding
SELECT ROUND(3.14159, 2);    -- 3.14
SELECT CEIL(3.2);             -- 4
SELECT FLOOR(3.8);            -- 3
SELECT TRUNC(3.789, 1);      -- 3.7

-- Absolute & Sign
SELECT ABS(-42);              -- 42
SELECT SIGN(-42);             -- -1

-- Modulo & Power
SELECT MOD(17, 5);            -- 2
SELECT POWER(2, 10);          -- 1024
SELECT SQRT(144);             -- 12

-- Random
SELECT RANDOM();              -- 0.0 to 1.0
SELECT FLOOR(RANDOM() * 100 + 1)::INT;  -- 1 to 100

-- Logarithm
SELECT LN(2.71828);           -- ~1.0
SELECT LOG(10, 1000);         -- 3

-- Greatest & Least
SELECT GREATEST(1, 5, 3, 9, 2);  -- 9
SELECT LEAST(1, 5, 3, 9, 2);     -- 1
```

## Date & Time Functions

```sql
-- Current date/time
SELECT NOW();                          -- 2026-02-27 14:30:00+00
SELECT CURRENT_TIMESTAMP;             -- same as NOW()
SELECT CURRENT_DATE;                  -- 2026-02-27
SELECT CURRENT_TIME;                  -- 14:30:00+00

-- Age between dates
SELECT AGE(TIMESTAMP '2026-02-27', TIMESTAMP '1990-06-15');
-- 35 years 8 mons 12 days

-- Extract parts
SELECT EXTRACT(YEAR FROM NOW());      -- 2026
SELECT EXTRACT(MONTH FROM NOW());     -- 2
SELECT EXTRACT(DOW FROM NOW());       -- 0=Sun ... 6=Sat
SELECT DATE_PART('hour', NOW());      -- 14

-- Truncate
SELECT DATE_TRUNC('month', NOW());    -- 2026-02-01 00:00:00+00
SELECT DATE_TRUNC('hour', NOW());     -- 2026-02-27 14:00:00+00

-- Formatting
SELECT TO_CHAR(NOW(), 'YYYY-MM-DD HH24:MI:SS');  -- 2026-02-27 14:30:00
SELECT TO_CHAR(NOW(), 'Day, DD Mon YYYY');        -- Friday, 27 Feb 2026

-- Parsing
SELECT TO_DATE('27-02-2026', 'DD-MM-YYYY');       -- 2026-02-27
SELECT TO_TIMESTAMP('2026-02-27 14:30', 'YYYY-MM-DD HH24:MI');

-- Arithmetic
SELECT NOW() + INTERVAL '7 days';
SELECT NOW() - INTERVAL '3 hours';
SELECT '2026-12-31'::DATE - '2026-01-01'::DATE;  -- 364

-- Generate series of dates
SELECT generate_series(
    '2026-01-01'::DATE,
    '2026-01-07'::DATE,
    '1 day'::INTERVAL
);
```

## Conditional Functions

```sql
-- CASE
SELECT
    name,
    price,
    CASE
        WHEN price < 10 THEN 'budget'
        WHEN price < 100 THEN 'mid-range'
        ELSE 'premium'
    END AS tier
FROM products;

-- Simple CASE
SELECT
    status,
    CASE status
        WHEN 'A' THEN 'Active'
        WHEN 'I' THEN 'Inactive'
        WHEN 'P' THEN 'Pending'
    END AS status_label
FROM users;

-- COALESCE (first non-null)
SELECT COALESCE(nickname, first_name, 'Anonymous') AS display_name
FROM users;

-- NULLIF (returns NULL if equal)
SELECT NULLIF(discount, 0);  -- avoids division by zero
SELECT total / NULLIF(quantity, 0) AS unit_price FROM orders;
```

## Type Casting

```sql
-- :: operator (PostgreSQL-specific)
SELECT '42'::INT;
SELECT 3.14::TEXT;
SELECT '2026-02-27'::DATE;
SELECT '{1,2,3}'::INT[];

-- CAST function (SQL standard)
SELECT CAST('42' AS INTEGER);
SELECT CAST(NOW() AS DATE);

-- Useful casts
SELECT '{"key": "value"}'::JSONB;
SELECT 'true'::BOOLEAN;
SELECT '192.168.1.0/24'::CIDR;
```

## Generate Series

Useful for generating test data and filling gaps:

```sql
-- Numbers
SELECT generate_series(1, 10);
SELECT generate_series(0, 100, 10);  -- step of 10

-- Dates
SELECT generate_series(
    '2026-01-01'::TIMESTAMPTZ,
    '2026-12-31'::TIMESTAMPTZ,
    '1 month'::INTERVAL
);

-- Generate test data
INSERT INTO products (name, price)
SELECT
    'Product ' || g,
    ROUND((RANDOM() * 100)::NUMERIC, 2)
FROM generate_series(1, 1000) AS g;
```

> **Good to know:** `generate_series` is a set-returning function and is extremely useful for filling date gaps in reports, creating calendar tables, and generating test data. Combined with `LEFT JOIN`, it can fill in zero-count days in time-series queries.

---

## References

- [PostgreSQL - String Functions](https://www.postgresql.org/docs/current/functions-string.html)
- [PostgreSQL - Math Functions](https://www.postgresql.org/docs/current/functions-math.html)
- [PostgreSQL - Date/Time Functions](https://www.postgresql.org/docs/current/functions-datetime.html)
- [PostgreSQL - Conditional Expressions](https://www.postgresql.org/docs/current/functions-conditional.html)
- [PostgreSQL - Set Returning Functions](https://www.postgresql.org/docs/current/functions-srf.html)

---

## Next Section

- [Awesome Extensions & Tools](./024-awesome-extensions.md)

---

## Metadata

- **Generated by AI**: Claude Opus 4.5 Thinking
- **Created at**: 2026-02-27
