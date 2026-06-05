# test

Run backend or Flutter tests for Decision Recall.

## Backend

```bash
cd backend && npm test
```

To run a single test file:

```bash
cd backend && npx jest path/to/file.test.js
```

To run in watch mode:

```bash
cd backend && npx jest --watch
```

## Flutter

```bash
cd app && /Users/macpro/Development/flutter/bin/flutter test
```

To run a single test file:

```bash
cd app && /Users/macpro/Development/flutter/bin/flutter test test/path/to/file_test.dart
```

## Integration / API

Use curl to smoke-test the running backend:

```bash
curl -s http://localhost:3000/health | jq
```
