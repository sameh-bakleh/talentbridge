# TODO / Roadmap

## High priority

- [ ] Capture real iOS and Horizon screenshots (see `docs/screenshots.md`)
- [ ] Apollo iOS codegen pipeline wired to `schema.graphql`
- [ ] Full `TestStore` async effect tests with `TestClock` / immediate scheduler
- [ ] Company-facing iOS flows (post job, review applications)
- [ ] Admin moderation screen on iOS

## Backend

- [ ] GraphQL rate limiting middleware (per-IP + per-user)
- [ ] Pest migration (optional, PHPUnit sufficient today)
- [ ] PHPStan level 6+ baseline
- [ ] PostgreSQL CI matrix job
- [ ] Email notification templates (Markdown mail)

## iOS

- [ ] Apollo GraphQL SPM + generated operations
- [ ] Offline cache for jobs list (SQLite/GRDB or TCA `PersistenceKey`)
- [ ] Pagination "load more" UI trigger on scroll
- [ ] Localization (EN + DE)
- [ ] Snapshot tests for key screens

## DevOps

- [ ] Production Dockerfile multi-stage optimization
- [ ] Kubernetes manifests (optional showcase)
- [ ] Dependabot configuration

## Nice to have

- [ ] Web admin SPA (Inertia/React) for recruiters
- [ ] Real-time application status via Laravel Reverb
- [ ] OpenAPI export of GraphQL schema for tooling
