# embed

Test the Claude API embedding and semantic search flow in isolation.

## Generate an embedding for a decision title

```bash
cd backend && node scripts/embed-test.js "which database should I use"
```

## Run a recall query against stored embeddings

```bash
cd backend && node scripts/recall-test.js "monitor setup"
```

## Check embedding coverage

```bash
psql postgresql://localhost/decision_recall -c "SELECT COUNT(*) FROM decisions WHERE embedding IS NULL;"
```

## Backfill missing embeddings

```bash
cd backend && npm run embed:backfill
```

## Notes

- Embeddings are generated via the Claude API and stored as vectors in PostgreSQL
- The recall query computes cosine similarity between the query embedding and all stored embeddings
- Requires `ANTHROPIC_API_KEY` in the environment
