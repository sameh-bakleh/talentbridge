# TalentBridge — Recruitment Marketplace Demo

[![Backend CI](https://github.com/sameh-bakleh/talentbridge/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/sameh-bakleh/talentbridge/actions/workflows/backend-ci.yml)
[![iOS CI](https://github.com/sameh-bakleh/talentbridge/actions/workflows/ios-ci.yml/badge.svg)](https://github.com/sameh-bakleh/talentbridge/actions/workflows/ios-ci.yml)

Production-quality portfolio monorepo demonstrating **Senior iOS** and **Laravel backend** engineering for EU/Germany hiring contexts.

## Why this project exists

TalentBridge models a real recruitment marketplace: candidates browse and apply to jobs, companies publish roles, admins moderate listings, and the platform notifies users asynchronously. It is designed to read like a technical assessment or flagship portfolio piece—not a toy CRUD demo.

## Tech stack

| Layer | Technologies |
|-------|----------------|
| **iOS** | Swift 6, SwiftUI, The Composable Architecture (TCA), async/await, Keychain, Sentry |
| **API** | GraphQL (Lighthouse), Laravel Sanctum |
| **Backend** | Laravel 12, PHP 8.4, DDD-inspired modules |
| **Infrastructure** | MySQL, Redis, Laravel Horizon, Docker Compose |
| **Observability** | Sentry (backend + iOS) |
| **Quality** | PHPUnit, TCA unit tests, GitHub Actions |

## Repository layout

```
talentbridge/
├── backend/talentbridge-api/   # Laravel GraphQL API
├── ios/                        # SwiftUI + TCA client
├── docs/                       # Architecture & setup
└── .github/workflows/          # CI pipelines
```

## Architecture summary

- **Backend:** DDD-inspired layers (`Domain`, `Application`, `Infrastructure`, `Interfaces`) with GraphQL resolvers delegating to use cases.
- **iOS:** Feature-based TCA modules with dependency-injected GraphQL client and Keychain token storage.
- **Contract:** Single GraphQL schema shared by iOS and backend. See [docs/api.md](docs/api.md).

## Screenshots

Placeholder paths — capture after running locally. See [docs/screenshots.md](docs/screenshots.md).

## Quick start

### Backend

```bash
cd backend/talentbridge-api
cp .env.example .env
composer install
php artisan key:generate
touch database/database.sqlite   # or configure MySQL in .env
php artisan migrate --seed
php artisan serve
```

GraphQL endpoint: `http://127.0.0.1:8000/graphql`

**Demo users** (password: `password`):

| Email | Role |
|-------|------|
| `candidate@talentbridge.demo` | Candidate |
| `company@talentbridge.demo` | Company |
| `admin@talentbridge.demo` | Admin |

### Horizon (queues)

```bash
# Requires Redis
php artisan horizon
# Dashboard: http://127.0.0.1:8000/horizon
```

### Docker (full stack)

```bash
cd backend/talentbridge-api
docker compose up --build
```

### iOS

```bash
cd ios
brew install xcodegen   # once
xcodegen generate
open TalentBridge.xcodeproj
```

Run on simulator with backend at `http://127.0.0.1:8000/graphql` (scheme env var `GRAPHQL_BASE_URL`).

```bash
xcodebuild build \
  -project TalentBridge.xcodeproj \
  -scheme TalentBridge \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=18.4' \
  CODE_SIGNING_ALLOWED=NO \
  -skipMacroValidation
```

## Testing

**Backend:**

```bash
cd backend/talentbridge-api
php artisan test
```

**iOS:**

```bash
cd ios
xcodebuild test \
  -project TalentBridge.xcodeproj \
  -scheme TalentBridge \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=18.4' \
  CODE_SIGNING_ALLOWED=NO \
  -skipMacroValidation
```

## CI/CD

- `backend-ci.yml` — Pint, Lighthouse schema validation, PHPUnit
- `ios-ci.yml` — XcodeGen, build, unit tests on `macos-15`

## Security notes

- No production secrets in repo; use `.env.example` placeholders.
- Sanctum bearer tokens for GraphQL authenticated operations.
- Sentry DSN configured via environment only.
- Rate limiting and policy gates on sensitive mutations.

## What this demonstrates for recruiters

- **iOS:** TCA feature architecture, testable reducers, GraphQL client abstraction, loading/empty/error UX, Keychain auth, Sentry hooks.
- **Backend:** Modular DDD boundaries, GraphQL API design, queued domain notifications, Horizon, audit logging, comprehensive feature tests.
- **Engineering maturity:** ADRs, Docker, CI, professional documentation, realistic domain modeling.

## Documentation

- [Architecture](docs/architecture.md)
- [GraphQL API](docs/api.md)
- [Setup guide](docs/setup.md)
- [Architecture decisions](docs/decisions.md)
- [Screenshots](docs/screenshots.md)
- [CHANGELOG](CHANGELOG.md)
- [TODO / roadmap](TODO.md)

## License

MIT — see [LICENSE](LICENSE).

## Author

**Sameh Bakleh** — [GitHub](https://github.com/sameh-bakleh)
