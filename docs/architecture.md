# Architecture

## System overview

TalentBridge is a recruitment marketplace with three actor types:

- **Candidates** — browse jobs, save favorites, apply once per job
- **Companies** — create/publish jobs, review applications
- **Admins** — approve or reject pending job posts

The iOS app and Laravel API communicate exclusively through a **GraphQL contract**.

```
┌─────────────┐     GraphQL/HTTPS      ┌──────────────────┐
│  iOS (TCA)  │ ◄────────────────────► │ Laravel API      │
└─────────────┘     Sanctum Bearer     │  Lighthouse GQL  │
                                       └────────┬─────────┘
                                                │
                    ┌───────────────────────────┼───────────────────────────┐
                    ▼                           ▼                           ▼
              ┌──────────┐               ┌─────────────┐              ┌────────────┐
              │  MySQL   │               │    Redis    │              │  Horizon   │
              └──────────┘               │   queues    │              │  workers   │
                                         └─────────────┘              └────────────┘
```

## Backend — DDD-inspired modules

```
app/
├── Domain/           # Enums, value objects, domain events
├── Application/      # Use cases (commands/queries)
├── Infrastructure/   # Eloquent, queues, GraphQL helpers, Sentry
└── Interfaces/       # GraphQL resolvers, HTTP controllers
```

| Module | Responsibility |
|--------|----------------|
| **Identity** | Users, roles, Sanctum auth |
| **Candidates** | Profiles, saved jobs |
| **Companies** | Company profiles, members |
| **Jobs** | CRUD, filtering, publish workflow |
| **Applications** | Apply, status transitions |
| **Notifications** | Queued emails/events |
| **Admin** | Job moderation |

**Flow example — apply to job:**

1. GraphQL mutation `applyToJob` → resolver
2. `ApplyToJobAction` validates duplicate, persists application
3. Dispatches `ApplicationSubmitted` domain event
4. Listener queues `SendApplicationSubmittedNotification`
5. Horizon worker processes job

Resolvers contain **no business logic**—only mapping and authorization.

## iOS — TCA architecture

```
TalentBridge/
├── App/              # Root AppFeature, session shell
├── Core/             # GraphQL, Keychain, design system, Sentry
└── Features/         # Auth, Jobs, JobDetails, SavedJobs, Applications, Profile
```

Each feature follows **State / Action / Reducer**:

- **State** — equatable view model
- **Action** — user events + async responses
- **Reducer** — pure transitions + `.run` effects for GraphQL
- **Dependencies** — `GraphQLClient`, `AuthTokenStore`, observability

Views are thin; they bind to `@Bindable` stores only.

## GraphQL contract

Single schema at `backend/talentbridge-api/graphql/schema.graphql`. Lighthouse resolves to application services. Pagination uses `JobPaginator` with `paginatorInfo`.

## Queue / Horizon flow

1. Domain events fired from application services
2. Event listeners dispatch queue jobs (`ShouldQueue`)
3. `QUEUE_CONNECTION=redis` + `php artisan horizon`
4. Workers send notification mail/logs

## Sentry observability

- **Backend:** `sentry/sentry-laravel`, safe DSN via `.env`, `/dev/sentry-test` in local only
- **iOS:** `sentry-cocoa`, captures GraphQL transport/decode failures without PII

## Authorization

Laravel policies/gates enforce role-based access:

- Candidates: save jobs, apply, view own applications
- Companies: create jobs, view company applications, update status
- Admins: `pendingJobs`, `approveJob`, `rejectJob`
