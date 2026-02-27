# Constraints & Keys

Constraints enforce data integrity in PostgreSQL. Keys uniquely identify rows and define relationships between tables.

## PRIMARY KEY

Uniquely identifies each row. One per table. Implies `UNIQUE` and `NOT NULL`.

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL
);

-- Named constraint (preferred)
CREATE TABLE orders (
  order_id BIGSERIAL,
  PRIMARY KEY (order_id)
);
```

## FOREIGN KEY

Links to another table. Enforces referential integrity.

```sql
CREATE TABLE orders (
  order_id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  total DECIMAL(10,2)
);

-- Named with actions
CREATE TABLE order_items (
  item_id SERIAL PRIMARY KEY,
  order_id INTEGER NOT NULL,
  product_id INTEGER NOT NULL,
  FOREIGN KEY (order_id) REFERENCES orders(order_id)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  FOREIGN KEY (product_id) REFERENCES products(id)
    ON DELETE RESTRICT
    ON UPDATE NO ACTION
);
```

### ON DELETE / ON UPDATE Actions

| Action | ON DELETE / ON UPDATE Behavior |
|--------|-------------------------------|
| `CASCADE` | Delete/update referencing rows when parent is deleted/updated |
| `SET NULL` | Set FK column to NULL (column must be nullable) |
| `RESTRICT` | Prevent delete/update if referencing rows exist |
| `NO ACTION` | Same as RESTRICT for deferred constraints |
| `SET DEFAULT` | Set FK to column's default value |

## UNIQUE

Ensures no duplicate values in column(s).

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  username VARCHAR(50) UNIQUE
);

-- Composite unique (pair must be unique)
CREATE TABLE user_roles (
  user_id INTEGER,
  role_id INTEGER,
  PRIMARY KEY (user_id, role_id),
  UNIQUE (user_id, role_id)
);
```

## NOT NULL

Prohibits NULL values.

```sql
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  price DECIMAL(10,2) NOT NULL,
  description TEXT  -- nullable
);
```

## CHECK

Validates values against a boolean expression.

```sql
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  price DECIMAL(10,2) CHECK (price >= 0),
  quantity INTEGER CHECK (quantity > 0),
  CONSTRAINT valid_dates CHECK (created_at <= updated_at)
);

-- Cross-column check
CREATE TABLE reservations (
  start_time TIMESTAMP,
  end_time TIMESTAMP,
  CHECK (end_time > start_time)
);
```

## DEFAULT

Provides a value when none is supplied.

```sql
CREATE TABLE events (
  id SERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  status VARCHAR(20) DEFAULT 'draft',
  metadata JSONB DEFAULT '{}'::jsonb
);
```

## EXCLUDE

Ensures no two rows satisfy an exclusion constraint (useful for ranges, unique conditions).

```sql
-- Requires btree_gist extension
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE room_bookings (
  room_id INTEGER,
  period TSTZRANGE,
  EXCLUDE USING gist (room_id WITH =, period WITH &&)
);
```

## Composite Keys

Primary or unique key across multiple columns.

```sql
CREATE TABLE order_items (
  order_id INTEGER,
  line_number INTEGER,
  product_id INTEGER,
  quantity INTEGER,
  PRIMARY KEY (order_id, line_number),
  UNIQUE (order_id, line_number)
);
```

## Naming Conventions

Use descriptive names for constraints:

| Convention | Pattern | Example |
|------------|---------|---------|
| Primary key | `tablename_pkey` | `users_pkey` |
| Foreign key | `tablename_colname_fkey` | `orders_user_id_fkey` |
| Unique | `tablename_colname_key` | `users_email_key` |
| Check | `tablename_colname_check` | `products_price_check` |

```sql
CREATE TABLE users (
  id SERIAL,
  email VARCHAR(255),
  CONSTRAINT users_pkey PRIMARY KEY (id),
  CONSTRAINT users_email_key UNIQUE (email)
);
```

## Adding and Dropping Constraints

Use `ALTER TABLE` to modify constraints.

```sql
-- Add constraint
ALTER TABLE users ADD CONSTRAINT users_email_key UNIQUE (email);
ALTER TABLE orders ADD CONSTRAINT orders_user_id_fkey
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;
ALTER TABLE products ADD CONSTRAINT products_price_check CHECK (price >= 0);

-- Drop constraint
ALTER TABLE users DROP CONSTRAINT users_email_key;
ALTER TABLE orders DROP CONSTRAINT orders_user_id_fkey;
ALTER TABLE products DROP CONSTRAINT products_price_check;

-- Add NOT NULL
ALTER TABLE users ALTER COLUMN email SET NOT NULL;
ALTER TABLE users ALTER COLUMN email DROP NOT NULL;

-- Add DEFAULT
ALTER TABLE events ALTER COLUMN status SET DEFAULT 'draft';
ALTER TABLE events ALTER COLUMN status DROP DEFAULT;
```

> **Good to know:** Use `CASCADE` in `ON DELETE` for dependent data (e.g., order items when an order is deleted). Use `RESTRICT` when you must prevent deletion if dependent rows exist. `NO ACTION` is the default and behaves like `RESTRICT` for immediate checks.

---

## References

- [PostgreSQL Constraint Types](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- [Foreign Key Actions](https://www.postgresql.org/docs/current/sql-createtable.html#SQL-CREATETABLE-REFERENCES)

---

## Next Section

[CRUD Operations](./009-crud-operations.md)

---

## Metadata

**Generated by AI**: Claude Opus 4.5 Thinking  
**Created at**: 2026-02-27
