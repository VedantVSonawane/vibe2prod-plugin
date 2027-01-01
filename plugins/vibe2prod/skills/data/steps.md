# Stage 3: Data

Your data is the one thing you can't redeploy. A clean schema, versioned migrations, the right indexes and tested backups protect it.

Steps in order:

### 10. Choose database and schema

- **Stage:** 3. Data
- **Priority:** Before launch
- **Applies to:** an app that stores data
- **Problem:** The data model grew by accident and is hard to change.

Prompt:

```text
Task: Review my data model and design a clean database schema.
Requirements:
- Recommend the database type for my needs (usually a relational one such as Postgres).
- List the tables, columns, keys and relationships, with an ER diagram in text.
- Add constraints: primary keys, foreign keys, NOT NULL, unique and sensible defaults.
- Point out data I should not store at all, or should encrypt.
Done when: The schema is documented, constrained and matches how the app uses data.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 11. Database migrations

- **Stage:** 3. Data
- **Priority:** Before launch
- **Applies to:** any app with a database schema
- **Problem:** Schema changes are made by hand and differ between environments.
- **Needs first:** Choose database and schema (#10)

Prompt:

```text
Task: Manage my database schema with versioned migrations.
Requirements:
- Capture the current schema as the first migration.
- Make every future change a migration file in git.
- Run migrations automatically on deploy, staging first.
- Write changes so old and new code both work during a deploy.
Done when: Every environment's schema matches, and changes are repeatable.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 12. Database indexes

- **Stage:** 3. Data
- **Priority:** Before launch
- **Applies to:** any app with a database
- **Problem:** Lookups scan the whole table and take seconds.
- **Needs first:** Database migrations (#11)

Prompt:

```text
Task: Add database indexes for my slowest queries.
Requirements:
- Find the slowest and most frequent queries.
- Use EXPLAIN to see which ones scan full tables.
- Add indexes on the columns used in WHERE, JOIN and ORDER BY.
- Show the query time before and after, and avoid unused indexes.
Done when: Key queries use an index and return in milliseconds.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 13. Connection pooling

- **Stage:** 3. Data
- **Priority:** Before launch
- **Applies to:** a backend that talks to a SQL database
- **Problem:** Each request opens a new database connection, and the database runs out.
- **Needs first:** Choose database and schema (#10)

Prompt:

```text
Task: Add database connection pooling.
Requirements:
- Use a pool with a sensible maximum size for my hosting.
- Reuse one pool per process, not per request.
- Use a serverless-friendly pooler if I run on serverless.
- Handle pool timeouts with a clear error.
Done when: The app handles many users without exhausting database connections.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 14. Automatic backups

- **Stage:** 3. Data
- **Priority:** Before launch
- **Applies to:** any app with a database or user files
- **Problem:** One bad deploy or mistake could lose all data.
- **Start here:** yes. Without them, one mistake can lose everything.

Prompt:

```text
Task: Set up automatic database backups.
Requirements:
- Schedule daily backups with point-in-time recovery if available.
- Store backups in a separate location.
- Set a retention period.
- Write and test a restore procedure.
Done when: Data can be restored to a recent point, and the restore has been tested.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```
