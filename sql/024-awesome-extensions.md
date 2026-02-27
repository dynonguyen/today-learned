# Awesome Extensions & Tools

## Managing Extensions

```sql
-- List available extensions
SELECT * FROM pg_available_extensions ORDER BY name;

-- Install an extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- List installed extensions
SELECT * FROM pg_extension;

-- Drop an extension
DROP EXTENSION IF EXISTS "uuid-ossp";
```

## Popular Extensions

### uuid-ossp / gen_random_uuid

Generate UUIDs for primary keys:

```sql
-- Built-in (PostgreSQL 13+)
SELECT gen_random_uuid();

-- Via extension (older versions)
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
SELECT uuid_generate_v4();
```

### pg_stat_statements

Track query performance statistics:

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Top 10 slowest queries
SELECT
    calls,
    ROUND(total_exec_time::NUMERIC, 2) AS total_ms,
    ROUND(mean_exec_time::NUMERIC, 2) AS avg_ms,
    query
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

### pg_trgm

Trigram-based fuzzy text matching:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- Similarity search
SELECT name, similarity(name, 'Jonh') AS sim
FROM users
WHERE name % 'Jonh'
ORDER BY sim DESC;

-- GIN index for fast LIKE/ILIKE
CREATE INDEX idx_users_name_trgm ON users USING GIN (name gin_trgm_ops);
SELECT * FROM users WHERE name ILIKE '%john%';
```

### citext

Case-insensitive text type:

```sql
CREATE EXTENSION IF NOT EXISTS citext;

CREATE TABLE accounts (
    id    SERIAL PRIMARY KEY,
    email CITEXT UNIQUE NOT NULL
);

-- 'Alice@Example.com' and 'alice@example.com' are treated as equal
INSERT INTO accounts (email) VALUES ('Alice@Example.com');
INSERT INTO accounts (email) VALUES ('alice@example.com');  -- unique violation
```

### pgcrypto

Cryptographic functions for hashing and encryption:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Hash a password
SELECT crypt('my_password', gen_salt('bf'));

-- Verify a password
SELECT (crypt('my_password', stored_hash) = stored_hash) AS valid;

-- Generate random bytes
SELECT encode(gen_random_bytes(16), 'hex');
```

### PostGIS

Geospatial data support:

```sql
CREATE EXTENSION IF NOT EXISTS postgis;

CREATE TABLE locations (
    id   SERIAL PRIMARY KEY,
    name TEXT,
    geom GEOMETRY(Point, 4326)
);

INSERT INTO locations (name, geom)
VALUES ('Office', ST_SetSRID(ST_MakePoint(-73.935242, 40.730610), 4326));

-- Find locations within 5km
SELECT name, ST_Distance(
    geom::GEOGRAPHY,
    ST_SetSRID(ST_MakePoint(-73.9, 40.7), 4326)::GEOGRAPHY
) AS distance_m
FROM locations
WHERE ST_DWithin(
    geom::GEOGRAPHY,
    ST_SetSRID(ST_MakePoint(-73.9, 40.7), 4326)::GEOGRAPHY,
    5000
);
```

### pgvector

Vector similarity search for AI/ML embeddings:

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
    id        SERIAL PRIMARY KEY,
    content   TEXT,
    embedding VECTOR(1536)
);

-- Cosine similarity search
SELECT content, 1 - (embedding <=> '[0.1, 0.2, ...]'::VECTOR) AS similarity
FROM documents
ORDER BY embedding <=> '[0.1, 0.2, ...]'::VECTOR
LIMIT 5;

-- IVFFlat index for fast ANN search
CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
```

### TimescaleDB

Time-series data at scale:

```sql
-- After installing TimescaleDB
CREATE TABLE metrics (
    time        TIMESTAMPTZ NOT NULL,
    sensor_id   INT,
    temperature DOUBLE PRECISION
);

SELECT create_hypertable('metrics', 'time');

-- Time-bucket aggregation
SELECT
    time_bucket('1 hour', time) AS bucket,
    AVG(temperature)
FROM metrics
WHERE time > NOW() - INTERVAL '24 hours'
GROUP BY bucket
ORDER BY bucket;
```

## GUI Tools

| Tool | Description |
|------|-------------|
| **pgAdmin** | Official, full-featured web-based admin tool |
| **DBeaver** | Universal database tool with PostgreSQL support |
| **DataGrip** | JetBrains IDE for databases (paid) |
| **TablePlus** | Lightweight native GUI for macOS/Windows/Linux |

## CLI Tools

| Tool | Description |
|------|-------------|
| **psql** | Official PostgreSQL CLI (ships with PostgreSQL) |
| **pgcli** | Enhanced CLI with auto-complete and syntax highlighting |
| **pg_dump** | Backup a database to a file |
| **pg_restore** | Restore from a pg_dump archive |

## Connection Pooling

### PgBouncer

Lightweight connection pooler for PostgreSQL:

```ini
; pgbouncer.ini
[databases]
mydb = host=localhost port=5432 dbname=mydb

[pgbouncer]
listen_port = 6432
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 25
```

## Migration Tools

| Tool | Language | Description |
|------|----------|-------------|
| **golang-migrate** | Go | CLI and Go library for migrations |
| **Flyway** | Java | Version-based SQL migrations |
| **Liquibase** | Java | XML/YAML/SQL changelog migrations |
| **Alembic** | Python | SQLAlchemy migration tool |
| **dbmate** | Go | Lightweight, framework-agnostic |
| **Prisma Migrate** | TypeScript | Part of the Prisma ORM ecosystem |

> **Good to know:** Always enable `pg_stat_statements` in production — it's the single most valuable extension for identifying slow queries and performance bottlenecks. It has minimal overhead and provides insights no external tool can match.

---

## References

- [PostgreSQL - Extensions](https://www.postgresql.org/docs/current/contrib.html)
- [PostGIS Documentation](https://postgis.net/documentation/)
- [pgvector GitHub](https://github.com/pgvector/pgvector)
- [TimescaleDB Documentation](https://docs.timescale.com/)
- [PgBouncer Documentation](https://www.pgbouncer.org/)
- [pgcli](https://www.pgcli.com/)

---

## Next Section

- [Tips & Tricks](./025-tips-tricks.md)

---

## Metadata

- **Generated by AI**: Claude Opus 4.5 Thinking
- **Created at**: 2026-02-27
