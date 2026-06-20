# Changelog

All notable changes to TalentBridge are documented here.

## [1.0.0] - 2026-06-20

### Added

- Laravel GraphQL API with DDD-inspired module structure
- Identity, Jobs, Applications, Candidates, Admin, Notifications domains
- Sanctum authentication, RBAC policies, audit logging
- Laravel Horizon queue workers for application notifications
- Sentry integration (backend + iOS) with safe `.env` placeholders
- Docker Compose stack (API, MySQL, Redis, Horizon, queue worker)
- SwiftUI iOS app with TCA feature architecture
- GraphQL client abstraction, Keychain token storage
- Features: login, jobs list/filter, job detail, saved jobs, applications, profile
- PHPUnit feature tests (auth, jobs filter, apply duplicate, status, queue)
- iOS unit tests (GraphQL client, token store, reducer state transitions)
- GitHub Actions: `backend-ci.yml`, `ios-ci.yml`
- Professional documentation (architecture, API, setup, ADRs)

### Demo data

- Seeded users: `candidate@`, `company@`, `admin@` at `talentbridge.demo`
- Sample published jobs for Berlin/Munich/Remote

[1.0.0]: https://github.com/sameh-bakleh/talentbridge/releases/tag/v1.0.0
