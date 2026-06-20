# Screenshots

Capture these after running the stack locally. Replace placeholders in `README.md` with committed PNGs.

## iOS (`docs/screenshots/ios/`)

| File | Screen |
|------|--------|
| `01-login.png` | Login with demo credentials hint |
| `02-jobs-list.png` | Jobs tab with filters |
| `03-job-detail.png` | Job detail — save & apply |
| `04-saved-jobs.png` | Saved jobs tab |
| `05-applications.png` | Applications with status |
| `06-profile.png` | Profile & logout |

## Backend / Ops (`docs/screenshots/backend/`)

| File | Screen |
|------|--------|
| `01-horizon-dashboard.png` | Laravel Horizon overview |
| `02-graphql-playground.png` | Sample query in GraphiQL/Altair |
| `03-sentry-event.png` | Sentry issue from `/dev/sentry-test` (optional) |

## How to capture

```bash
# iOS Simulator
xcrun simctl io booted screenshot docs/screenshots/ios/02-jobs-list.png

# Horizon
open http://127.0.0.1:8000/horizon
```

> **Note:** SVG wireframes were intentionally omitted; use real simulator screenshots for portfolio credibility.
