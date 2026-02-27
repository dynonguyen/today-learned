# Triggers & Events

Triggers automatically execute functions when data changes. Event triggers react to DDL. `LISTEN`/`NOTIFY` provide real-time notifications.

## CREATE TRIGGER

```sql
CREATE TRIGGER tr_orders_audit
  AFTER INSERT OR UPDATE OR DELETE ON orders
  FOR EACH ROW
  EXECUTE FUNCTION log_order_changes();
```

### BEFORE / AFTER / INSTEAD OF

| Timing | Use Case |
|--------|----------|
| `BEFORE` | Validate, modify `NEW` before write |
| `AFTER` | Audit, side effects, notify |
| `INSTEAD OF` | Views only — replace the operation |

```sql
-- BEFORE: validate and modify
CREATE TRIGGER tr_products_uppercase
  BEFORE INSERT OR UPDATE ON products
  FOR EACH ROW
  EXECUTE FUNCTION set_name_uppercase();

-- INSTEAD OF (on view)
CREATE TRIGGER tr_view_insert
  INSTEAD OF INSERT ON my_view
  FOR EACH ROW
  EXECUTE FUNCTION handle_view_insert();
```

## Row-Level vs Statement-Level

```sql
-- Row-level: runs once per affected row
CREATE TRIGGER tr_row_audit
  AFTER UPDATE ON orders
  FOR EACH ROW
  EXECUTE FUNCTION audit_row();

-- Statement-level: runs once per statement
CREATE TRIGGER tr_stmt_audit
  AFTER UPDATE ON orders
  FOR EACH STATEMENT
  EXECUTE FUNCTION audit_statement();
```

## Trigger Functions (TG_OP, NEW, OLD)

```sql
CREATE OR REPLACE FUNCTION audit_orders()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO audit_log (table_name, operation, old_data, new_data, changed_at)
  VALUES (
    TG_TABLE_NAME,
    TG_OP,
    CASE WHEN TG_OP = 'DELETE' THEN row_to_json(OLD) ELSE NULL END,
    CASE WHEN TG_OP = 'DELETE' THEN NULL ELSE row_to_json(NEW) END,
    NOW()
  );
  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER tr_audit
  AFTER INSERT OR UPDATE OR DELETE ON orders
  FOR EACH ROW EXECUTE FUNCTION audit_orders();
```

**Special variables:**

| Variable | Description |
|----------|-------------|
| `TG_OP` | INSERT, UPDATE, DELETE |
| `NEW` | New row (INSERT/UPDATE) |
| `OLD` | Old row (UPDATE/DELETE) |
| `TG_TABLE_NAME` | Table name |
| `TG_WHEN` | BEFORE, AFTER |
| `TG_LEVEL` | ROW, STATEMENT |

## Event Triggers

React to DDL (CREATE, ALTER, DROP).

```sql
-- Log DDL commands (ddl_command_end provides command details)
CREATE OR REPLACE FUNCTION log_ddl()
RETURNS EVENT_TRIGGER AS $$
DECLARE
  obj RECORD;
BEGIN
  FOR obj IN SELECT * FROM pg_event_trigger_ddl_commands()
  LOOP
    RAISE NOTICE 'DDL: % on %', obj.command_tag, obj.object_identity;
  END LOOP;
END;
$$ LANGUAGE plpgsql;

CREATE EVENT TRIGGER evt_log_ddl
  ON ddl_command_end
  EXECUTE FUNCTION log_ddl();
```

```sql
-- Common events: ddl_command_start, ddl_command_end, sql_drop
-- sql_drop: use pg_event_trigger_dropped_objects() to inspect dropped objects
```

## LISTEN / NOTIFY

```sql
-- Listener (session 1)
LISTEN order_updates;
-- Waits for notifications

-- Notifier (session 2)
NOTIFY order_updates, 'Order 123 shipped';

-- With payload
NOTIFY order_updates, '{"order_id": 123, "status": "shipped"}';
```

```sql
-- Trigger that notifies
CREATE OR REPLACE FUNCTION notify_order_change()
RETURNS TRIGGER AS $$
BEGIN
  PERFORM pg_notify('order_updates', json_build_object(
    'op', TG_OP,
    'id', COALESCE(NEW.order_id, OLD.order_id),
    'status', COALESCE(NEW.status, OLD.status)
  )::text);
  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;
```

## Practical Patterns

### Audit Logging

```sql
CREATE TABLE audit_log (
  id SERIAL PRIMARY KEY,
  table_name TEXT,
  operation TEXT,
  old_data JSONB,
  new_data JSONB,
  changed_at TIMESTAMPTZ DEFAULT NOW(),
  changed_by TEXT
);

CREATE OR REPLACE FUNCTION audit_trigger()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO audit_log (table_name, operation, old_data, new_data)
  VALUES (TG_TABLE_NAME, TG_OP, to_jsonb(OLD), to_jsonb(NEW));
  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;
```

### updated_at Timestamps

```sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER tr_updated_at
  BEFORE UPDATE ON orders
  FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

### Data Validation

```sql
CREATE OR REPLACE FUNCTION validate_order_total()
RETURNS TRIGGER AS $$
BEGIN
  IF NEW.total < 0 THEN
    RAISE EXCEPTION 'Order total cannot be negative';
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER tr_validate_total
  BEFORE INSERT OR UPDATE ON orders
  FOR EACH ROW EXECUTE FUNCTION validate_order_total();
```

> **Good to know:** Use `RETURN NEW` in `BEFORE` triggers to allow the change; use `RETURN NULL` to cancel. Event triggers require superuser or `ddl_trigger` role. `NOTIFY` payloads are limited to ~8000 bytes.

---

## References

- [PostgreSQL Triggers](https://www.postgresql.org/docs/current/triggers.html)
- [CREATE TRIGGER](https://www.postgresql.org/docs/current/sql-createtrigger.html)
- [Event Triggers](https://www.postgresql.org/docs/current/event-triggers.html)
- [LISTEN / NOTIFY](https://www.postgresql.org/docs/current/sql-notify.html)

---

## Next Section

[User Management](./020-user-management.md)

---

## Metadata

**Generated by AI**: Claude Opus 4.5 Thinking  
**Created at**: 2026-02-27
