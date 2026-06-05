# migrate

Run PostgreSQL database migrations for the Decision Recall backend.

## Run all pending migrations

```bash
cd backend && npm run migrate
```

## Roll back the last migration

```bash
cd backend && npm run migrate:down
```

## Create a new migration file

```bash
cd backend && npm run migrate:create -- <migration-name>
```

Example: `npm run migrate:create -- create-decisions-table`

## Check migration status

```bash
cd backend && npm run migrate:status
```

## Direct psql access

```bash
psql postgresql://localhost/decision_recall
```
