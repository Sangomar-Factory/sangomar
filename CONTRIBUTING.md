# Contributing to Sangomar

## 🌿 Branch Strategy

```
main          → production-ready code only
staging       → pre-production testing
develop       → integration branch (default for PRs)
feature/*     → new features (branch from develop)
fix/*         → bug fixes (branch from develop)
hotfix/*      → urgent prod fixes (branch from main)
```

## 📝 Commit Convention

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(auth): add phone OTP login
fix(maps): correct GPS accuracy on low-end Android
chore(infra): update AWS ECS task definition
docs(backlog): update sprint 3 stories
test(trip): add unit tests for matching engine
```

**Types:** `feat` | `fix` | `chore` | `docs` | `test` | `refactor` | `perf`

**Scopes:** `auth` | `maps` | `trip` | `payment` | `notification` | `kyc` | `commute` | `delivery` | `infra` | `backlog`

## 🔁 Pull Request Process

1. Branch from `develop`
2. Write tests for new features
3. Ensure CI passes (lint + tests + build)
4. Request review from at least 1 team member
5. Squash merge into `develop`

## 🚫 Never commit

- `.env` files or secrets
- AWS credentials
- API keys (Mapbox, Twilio, Wave, etc.)
- Personal data or KYC test documents

## 📋 Story Tracking

Every PR should reference a backlog story:
```
feat(carpool): implement journey posting flow

Implements S027 — Driver posts a new journey
Closes #27
```
