# Database Migrations

AdequateAPI uses **golang-migrate** (the `migrate/migrate` container) to apply PostgreSQL migrations.

Migrations are **SQL files** stored in the repository and executed in order.

---

## Where Migrations Live

Repository directory:

- `migrations/`

Current example:

- `migrations/0001_users.up.sql`
- `migrations/0001_users.down.sql`

---

## File Naming Convention

Each migration consists of two files:

- `NNNN_name.up.sql`   — apply migration
- `NNNN_name.down.sql` — rollback migration

Where `NNNN` is a zero-padded sequence number:

- `0001_...`
- `0002_...`
- etc.

The number defines the order of execution.

---

## Tooling: migrate/migrate

In Docker Compose there is a service:

- `migrate`
- image: `migrate/migrate:4`
- entrypoint: `migrate -path /migrations -database ${DATABASE_MIGRATION_URL}`
- migrations are mounted read-only: `./migrations:/migrations:ro`

This means the migration container is just a CLI wrapper around your SQL files.

---

## Running Migrations (Dev)

### Apply all pending migrations

```bash
make migrate
```

Equivalent (if you prefer direct compose):

```bash
docker compose run --rm migrate up
```

---

## Rolling Back

### Rollback all migrations

```bash
make rollback
```

Equivalent:

```bash
docker compose run --rm migrate down -all
```

---

## Drop Everything (Destructive)

⚠️ This removes all DB objects managed by migrate.

```bash
make migrate-clean-all
```

Equivalent:

```bash
docker compose run --rm migrate drop -f
```

Use only for local development or disposable test environments.

---

## E2E / Test Migrations

E2E stack includes a migration container (example: `test_migrate`) that runs against the test database using `.env.test` and `docker-compose.e2e.yaml`.

Typical workflow:

1. start test_db
2. run test_migrate
3. start test_app + test_nginx
4. execute tests

(Exact sequence depends on your e2e harness.)

---

## What Goes Into a Migration

Migrations may include:

- `CREATE TABLE ...`
- indexes
- constraints
- triggers/functions
- extensions

Example from the existing migration:

- enables `citext`
- creates `set_updated_at()` trigger function
- creates `users` table
- adds trigger `users_set_updated_at`
- adds index on `LOWER(email)`

---

## Guidelines

- Keep migrations **forward-only** and **immutable** once published.
- Never edit an already-applied migration in shared environments.
- Prefer new migrations over modifying old ones.
- Keep `down.sql` realistic:
  - it should reverse what `up.sql` did
  - but do not over-optimize rollback for production (many teams rollback via forward-fixes)

