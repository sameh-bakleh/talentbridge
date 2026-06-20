# Setup Guide

## Prerequisites

- PHP 8.4+, Composer 2
- MySQL 8 or SQLite (local dev)
- Redis (queues / Horizon)
- Xcode 16+, XcodeGen
- Docker (optional)

## Backend — local (SQLite)

```bash
cd backend/talentbridge-api
cp .env.example .env
composer install
php artisan key:generate

# SQLite quick start
DB_CONNECTION=sqlite
# comment DB_HOST/PORT/DATABASE in .env, then:
touch database/database.sqlite

php artisan migrate --seed
php artisan serve
```

Verify: `curl -s http://127.0.0.1:8000/graphql -H 'Content-Type: application/json' -d '{"query":"{ __typename }"}'`

## Backend — Docker

```bash
cd backend/talentbridge-api
docker compose up --build
```

Services:

| Service | Port |
|---------|------|
| API | 8000 |
| MySQL | 3307 |
| Redis | 6380 |
| Horizon | (worker) |

## Horizon

1. Set `QUEUE_CONNECTION=redis` and Redis host in `.env`
2. Run `php artisan horizon`
3. Open `/horizon` (local) for dashboard

Queued jobs:

- `SendApplicationSubmittedNotification`
- `SendApplicationStatusNotification`

## Sentry (backend)

```env
SENTRY_LARAVEL_DSN=https://examplePublicKey@o0.ingest.sentry.io/0
```

Local demo route (only when `APP_ENV=local`):

```bash
curl http://127.0.0.1:8000/dev/sentry-test
```

## iOS

```bash
cd ios
xcodegen generate
open TalentBridge.xcodeproj
```

1. Select **TalentBridge** scheme
2. Ensure `GRAPHQL_BASE_URL` = `http://127.0.0.1:8000/graphql` in scheme environment
3. Run on iPhone simulator
4. Sign in with `candidate@talentbridge.demo` / `password`

### Sentry (iOS)

Set environment variable `SENTRY_DSN` in scheme or Xcode run configuration. Leave empty for local dev (SDK disabled).

### Build from CLI

```bash
cd ios
xcodegen generate
xcodebuild build \
  -project TalentBridge.xcodeproj \
  -scheme TalentBridge \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=18.4' \
  CODE_SIGNING_ALLOWED=NO \
  -skipMacroValidation
```

## Tests

```bash
# Backend
cd backend/talentbridge-api && php artisan test

# iOS
cd ios && xcodebuild test \
  -project TalentBridge.xcodeproj \
  -scheme TalentBridge \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=18.4' \
  CODE_SIGNING_ALLOWED=NO \
  -skipMacroValidation
```

## Static analysis (backend)

```bash
./vendor/bin/pint --test
php artisan lighthouse:validate-schema
composer audit
```
