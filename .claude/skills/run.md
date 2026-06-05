# run

Start the Decision Recall backend or Flutter app for local development and testing.

## Backend (Node.js + Express)

```bash
cd backend && npm install && npm run dev
```

The backend runs on `http://localhost:3000` by default.

## Flutter app

```bash
cd app && /Users/macpro/Development/flutter/bin/flutter pub get && /Users/macpro/Development/flutter/bin/flutter run
```

Run `flutter devices` first to pick a target device or simulator.

## Both together

Start the backend first, then the Flutter app in a second terminal. The Flutter app expects the backend at `http://localhost:3000`.

## Database

Ensure PostgreSQL is running and the `decision_recall` database exists before starting the backend:

```bash
psql -c "CREATE DATABASE decision_recall;" 2>/dev/null || echo "already exists"
```
