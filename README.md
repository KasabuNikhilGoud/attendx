# AttendX — AI-Native ERP Attendance System

One platform for attendance, role-based dashboards (student, faculty, HOD,
admin), reports, and offline-first mobile. Built **issue-driven** with
**AI code review** on every pull request.

## Architecture

```text
┌────────────────────┐        ┌────────────────────┐
│  Flutter mobile    │        │  Next.js 15 web    │
│  (offline-first)   │        │  (dashboard)       │
└─────────┬──────────┘        └─────────┬──────────┘
          │  HTTPS + Supabase Auth      │
          └──────────────┬──────────────┘
                         ▼
          ┌─────────────────────────────┐
          │  Supabase (PostgreSQL)      │
          │  Auth · RLS · Realtime      │
          └─────────────────────────────┘
```

- **No Supabase keys?** Web runs in **demo mode** with built-in fake data;
  the mobile app shows `DEMO MODE` and works offline.
- **Keys configured?** Requests go to the matching environment's Supabase
  project (see [Environments](#environments)).

## Quickstart — web in 60 seconds (no backend needed)

```bash
cd web
npm install
npm run dev            # → http://localhost:3000
```

Sign in with any demo role (one-tap prefill on the login page):

| Role    | Email                 | Password    |
|---------|-----------------------|-------------|
| Student | `student@attendx.com` | `student123` |
| Faculty | `faculty@attendx.com` | `faculty123` |
| HOD     | `hod@attendx.com`     | `hod123`     |
| Admin   | `admin@attendx.com`   | `admin123`   |

### Mobile app

```bash
cd app
flutter pub get
flutter run --dart-define-from-file=.env.test   # TEST world (fake users)
```

Create `app/.env.test` from `app/.env.example` (Supabase Dashboard →
Settings → API → Project URL + anon key). The splash screen shows the
current world (`TEST DATABASE` / `STAGING` / `DEMO MODE`) and never shows a
badge in production.

## Environments

| Env | Branch | Supabase project | Data |
|---|---|---|---|
| **Test** | `develop` | `attendx-test` | fake users + dummy attendance (`seed_test.sql`) |
| **Staging** | `staging` | `attendx-staging` | schema only + bootstrap admin |
| **Production** | `main` | `attendx-prod` | real users, real data |

```text
feature/* ──PR──▶ develop ──PR──▶ staging ──PR──▶ main ──tag──▶ vX.Y.Z
                  (TEST)          (STAGING)      (PROD)
```

Full runbook: [`docs/environments.md`](docs/environments.md).

## How we build

```text
Issue ─▶ branch from develop ─▶ PR into develop ─▶ CI + AI review ─▶ merge
```

- Every change starts as a **GitHub issue** (feature / bug / security template).
- PRs go to **`develop` only** — `main` and `staging` move by promotion PRs.
- AI agents in `.github/workflows/opencode.yml`:

| Job | Trigger | Result |
|---|---|---|
| `issue-triage` | new issue | clarity check, scope, work plan, branch name |
| `pr-review` | PR opened/updated | findings (🔴🟠🟡🔵) with `file:line`, security check, verdict |
| `security-audit` | weekly + manual | `npm audit`, `flutter analyze`, secret scan |

Details: [`docs/workflow.md`](docs/workflow.md) · [`CONTRIBUTING.md`](CONTRIBUTING.md)

## CI/CD

| Workflow | Trigger | Effect |
|---|---|---|
| `quality.yml` | any PR | `flutter test` + `next build` gates |
| `build-app.yml` | push `develop` / `staging`, tag `v*` | release APK per environment |
| `opencode.yml` | issues / PRs / weekly | AI triage, AI review, security audit |

## Repo map

```text
attendx/
├── app/                Flutter mobile app (role dashboards, offline demo)
├── web/                Next.js 15 web dashboard (zero-config demo mode)
├── supabase/           schema.sql + seed/ (seed_test, bootstrap_admin)
├── docs/               environments · workflow · architecture & roadmap
├── .github/            CI/CD, OpenCode AI workflows, issue templates
├── .opencode/          AI agents (issue triage, PR reviewer)
├── AGENTS.md           rules for every AI agent
└── .devcontainer/      GitHub Codespaces (web-ready on open)
```

## Setup checklist (from zero)

1. Create Supabase projects (`attendx-test`, `attendx-staging`, `attendx-prod`)
   and run `supabase/schema.sql` in each.
2. Seed: `seed_test.sql` **only** on test; `bootstrap_admin.sql` on
   staging/prod.
3. Copy `.env.example` → real env files (`app/.env.test`, `web/.env.local`)
   and fill in the keys — never commit them.
4. Add GitHub Actions secrets: `SUPABASE_URL_*` + `SUPABASE_ANON_KEY_*` for
   test/staging/production.
5. AI workflows need no API key (free OpenCode Zen model with failover;
   optionally pin one via `OPENCODE_MODEL`).

## Stack

| Layer | Tech |
|---|---|
| Mobile | Flutter 3, Supabase Flutter, Riverpod |
| Web | Next.js 15, React 19, Tailwind v4 |
| Data | Supabase (PostgreSQL + RLS) |
| Auth | Supabase Auth, role-based |
| AI/Review | OpenCode V2 agents in GitHub Actions |

## Docs

- [`CONTRIBUTING.md`](CONTRIBUTING.md) — contribution flow (PRs to `develop`)
- [`docs/environments.md`](docs/environments.md) — environments, seeding, go-live
- [`docs/workflow.md`](docs/workflow.md) — issue → branch → PR → promote
- [`docs/ai-native-erp.md`](docs/ai-native-erp.md) — product vision
- [`docs/learning-roadmap.md`](docs/learning-roadmap.md) — build order
- [`web/README.md`](web/README.md) — web specifics

## Known follow-ups

- `v_student_subject_attendance` view is not class-scoped, so seeded
  percentages read lower than reality — see `docs/environments.md` §7.
