# Architecture Decision Records

## ADR-001: GraphQL over REST

**Status:** Accepted

**Context:** Mobile client needs flexible job listing queries (filters, nested company data, saved state) without multiple round-trips.

**Decision:** Expose a single GraphQL API via Lighthouse. Resolvers delegate to application services.

**Consequences:** Strong contract documentation required; schema validation in CI; iOS uses typed operations against the schema.

---

## ADR-002: The Composable Architecture (TCA) on iOS

**Status:** Accepted

**Context:** Portfolio must demonstrate testable, scalable SwiftUI architecture for senior roles.

**Decision:** TCA with feature reducers, dependency injection, and `TestStore` unit tests.

**Consequences:** Learning curve for reviewers unfamiliar with Point-Free ecosystem; macro validation skipped in CI via `-skipMacroValidation`.

---

## ADR-003: DDD-inspired backend modules

**Status:** Accepted

**Context:** Laravel default structure does not communicate domain boundaries for a marketplace.

**Decision:** Layer folders (`Domain`, `Application`, `Infrastructure`, `Interfaces`) with use-case classes and thin GraphQL resolvers.

**Consequences:** More files than a small demo; clearer separation for technical interviews.

---

## ADR-004: Horizon and Redis queues

**Status:** Accepted

**Context:** Application notifications must not block HTTP/GraphQL responses.

**Decision:** Domain events → queued jobs → Horizon workers on Redis.

**Consequences:** Requires Redis in production-like environments; Docker Compose includes worker service.

---

## ADR-005: Sentry for observability

**Status:** Accepted

**Context:** Demonstrate production monitoring without committing secrets.

**Decision:** Integrate Sentry on backend and iOS with DSN from environment; demo endpoint locally only.

**Consequences:** Optional in dev; recruiters can see intentional error capture patterns in code.

---

## ADR-006: Modular monorepo

**Status:** Accepted

**Context:** Single GitHub repo showcases full-stack ownership for EU hiring managers.

**Decision:** `talentbridge/` contains `ios/`, `backend/`, shared `docs/`, and `.github/workflows/`.

**Consequences:** Path-filtered CI workflows; independent versioning possible later.
