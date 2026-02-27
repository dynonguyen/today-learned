# Tips & Tricks

Practical patterns and pitfalls for PostgreSQL. Covers performance, monitoring, bulk operations, and common mistakes.

## EXPLAIN ANALYZE Tricks

```sql
-- Always use ANALYZE for real execution stats
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM orders WHERE user_id = 1;

-- Buffers: shared hits = from cache, read = from disk
-- Look for: Seq Scan on large tables, high "rows" vs "actual rows"

-- JSON output for parsing
EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) SELECT ...;
```

## RETURNING to Chain Operations

```sql
-- INSERT and get generated id
INSERT INTO users (email) VALUES ('alice@example.com')
RETURNING id;

-- Use in subquery
INSERT INTO orders (user_id, total)
SELECT id, 0 FROM (
  INSERT INTO users (email) VALUES ('bob@example.com')
  RETURNING id
) sub;

-- UPDATE returning changed rows
UPDATE orders SET status = 'shipped' WHERE id = 1
RETURNING *;
```

## CTEs for Readability

```sql
WITH filtered AS (
  SELECT * FROM orders WHERE status = 'pending'
),
summed AS (
  SELECT user_id, SUM(total) AS total FROM filtered GROUP BY user_id
)
SELECT u.name, s.total
FROM users u
JOIN summed s ON s.user_id = u.id
ORDER BY s.total DESC;
```

## Prefer timestamptz Over timestamp

```sql
-- Good: stores with timezone, displays correctly
CREATE TABLE events (
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Avoid: no timezone info
CREATE TABLE events (
  created_at TIMESTAMP  -- ambiguous across timezones
);
```

## Use text Over varchar

```sql
-- Good: no length limit, same performance
CREATE TABLE products (
  description TEXT
);

-- Unnecessary: varchar(N) has no real benefit in PostgreSQL
CREATE TABLE products (
  description VARCHAR(500)  -- avoid unless you need constraint
);
```

## Prefer bigint for IDs

```sql
-- SERIAL uses INTEGER (2B max)
-- BIGSERIAL uses BIGINT (9e18)
CREATE TABLE logs (
  id BIGSERIAL PRIMARY KEY,
  message TEXT
);
```

## Connection Pooling

Use pgBouncer or application-level pooling (e.g., PgBouncer, Pgpool-II) to avoid exhausting connections.

```sql
-- Check connection count
SELECT count(*) FROM pg_stat_activity;
SELECT usename, count(*) FROM pg_stat_activity GROUP BY usename;
```

## Avoid SELECT *

```sql
-- Bad: fetches unused columns, breaks if schema changes
SELECT * FROM users;

-- Good
SELECT id, email, created_at FROM users;
```

## Prepared Statements

```sql
-- Reduces parsing, use parameterized queries
PREPARE get_user (INT) AS SELECT * FROM users WHERE id = $1;
EXECUTE get_user(1);
```

## Batch Inserts with unnest

```sql
-- Fast batch insert
INSERT INTO users (email, name)
SELECT * FROM unnest(
  ARRAY['a@x.com', 'b@x.com'],
  ARRAY['Alice', 'Bob']
);
```

## COPY for Bulk Loading

```sql
-- From CSV
COPY products (name, price) FROM '/tmp/products.csv' WITH (FORMAT csv, HEADER true);

-- To file
COPY users TO '/tmp/users.csv' WITH (FORMAT csv, HEADER true);

-- From stdin (application)
-- COPY users FROM STDIN WITH (FORMAT csv);
```

## pg_stat_activity Monitoring

```sql
-- Active queries
SELECT pid, usename, state, query, query_start
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY query_start;

-- Long-running
SELECT pid, now() - query_start AS duration, query
FROM pg_stat_activity
WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%';
```

## generate_series for Test Data

```sql
-- Generate rows
INSERT INTO logs (created_at, message)
SELECT
  generate_series('2024-01-01'::DATE, '2024-01-31', '1 day'),
  'Sample log ' || generate_series(1, 31);
```

## Common Pitfalls

### NULL Comparisons

```sql
-- Bad: NULL = NULL is NULL, not true
SELECT * FROM users WHERE deleted_at = NULL;  -- returns nothing

-- Good
SELECT * FROM users WHERE deleted_at IS NULL;
SELECT * FROM users WHERE deleted_at IS NOT NULL;
```

### Implicit Casting

```sql
-- May use wrong index or cause slow plans
SELECT * FROM users WHERE id = '123';  -- string vs integer

-- Explicit
SELECT * FROM users WHERE id = 123;
```

### N+1 Queries

```sql
-- Bad: 1 + N queries
-- For each user: SELECT * FROM orders WHERE user_id = ?

-- Good: single query with JOIN or IN
SELECT u.*, o.id AS order_id, o.total
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;
```

### Division by Zero

```sql
-- Returns NULL, not error
SELECT 1 / 0;  -- NULL

-- Use NULLIF to avoid
SELECT total / NULLIF(quantity, 0) FROM order_items;
```

> **Good to know:** Use `EXPLAIN (ANALYZE, BUFFERS)` before optimizing. Prefer `timestamptz`, `text`, and `bigint` for robustness. Use `COPY` for large bulk loads; it is much faster than `INSERT`.

---

## References

- [EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
- [PostgreSQL Data Types](https://www.postgresql.org/docs/current/datatype-datetime.html)
- [COPY](https://www.postgresql.org/docs/current/sql-copy.html)
- [pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html#PG-STAT-ACTIVITY-VIEW)
- [Use The Index Luke](https://use-the-index-luke.com/)

---

## Next Section

[References](./026-references.md)

---

## Metadata

**Generated by AI**: Claude Opus 4.5 Thinking  
**Created at**: 2026-02-27
