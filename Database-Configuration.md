# Database Configuration

> As mentioned in ["Database & Entity Synchronization Guide"](https://github.com/SebasNadu/bass/wiki/Database-&-Entity-Synchronization-Guide) post by Sebas, we are using **PostgreSQL** in AWS RDS.

Following step-by-step is a documentation of how we configured the user with privileges for our application.

**1. Create the user (role):**

```sql
CREATE USER username WITH PASSWORD 'secure_password';
```

**2. Grant connection and usage privileges:**

```sql
-- Allow connection to the database
GRANT CONNECT ON DATABASE bassdb TO username;

-- Allow usage of the schema (e.g., public)
GRANT USAGE ON SCHEMA public TO username;

GRANT CREATE ON SCHEMA public TO username;
```

**3. Grant specific table privileges (but no `DROP`):**

```sql
-- Grant access to all current tables
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO username;

-- Grant access to all current sequences (for autoincrement fields)
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO username;
```

**4. Auto-grant future privileges (optional but recommended):**

```sql
-- Set default privileges for future tables created by the owner
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO username;

-- For sequences as well
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT USAGE, SELECT ON SEQUENCES TO username;
```


## What NOT to do (to avoid DROP access):

- Do **not** grant `ALL PRIVILEGES` — it includes `DROP`, `TRUNCATE`, and more.
- Do **not** make the user a superuser or assign roles like `pg_write_all_data` or `pg_execute_server_program`.

## Additional Security Tips

- Consider assigning only read-only access for some environments (e.g., staging, production).
- Use role inheritance if you want to manage privileges more cleanly across multiple users.
