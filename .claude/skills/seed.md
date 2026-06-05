# seed

Populate the PostgreSQL database with sample decisions for development and testing the recall feature.

## Run the seed script

```bash
cd backend && npm run seed
```

## Reset and re-seed

```bash
cd backend && npm run seed:reset
```

## Manual seed via psql

```bash
psql postgresql://localhost/decision_recall < backend/db/seeds/decisions.sql
```

## What gets seeded

Sample decisions covering varied topics (tools, purchases, career, architecture) so the semantic recall feature can be tested with meaningful similarity matches. At least 10–15 decisions should be seeded to produce useful recall results.
