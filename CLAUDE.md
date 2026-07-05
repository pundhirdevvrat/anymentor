# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## What this is

AnyMentor is a multi-tenant SaaS platform: one deployment hosts many branded
"company portals," each with its own LMS, e-commerce store, CRM pipeline,
support desk, and analytics — fully data-isolated within a shared database.

Monorepo, two apps:

```
backend/   Node.js 20 + Express + Prisma + PostgreSQL 16 (REST API)
frontend/  React 18 + Vite + TailwindCSS + Zustand + React Query (SPA)
```

Read `README.md` first for the product pitch, quick start, and default
credentials. Read `docs/ARCHITECTURE.md`, `docs/DATABASE.md`, `docs/API.md`,
`docs/SECURITY.md`, and `docs/DEPLOYMENT.md` for deep dives — this file is a
condensed map plus the conventions an AI assistant needs to make consistent
edits. Don't duplicate those docs here; update them if you change something
they describe.

## Running it locally

```bash
# Backend
cd backend
npm install
cp .env.example .env        # fill DATABASE_URL + JWT secrets at minimum
npx prisma migrate dev
node prisma/seed.js
npm run dev                 # http://localhost:3000, Swagger at /api/docs (non-prod only)

# Frontend
cd frontend
npm install
npm run dev                 # http://localhost:5173
```

Or `docker-compose up -d` from repo root (Postgres + Redis + backend + frontend).

Seeded logins: `owner@anymentor.com` / `SuperSecureOwnerPass123!` (platform
owner) and `admin@demoacademy.com` / `AdminPass123!` (company admin). Demo
portal: `/c/demo-academy`.

## Backend structure

```
backend/
├── prisma/schema.prisma   All models — single source of truth for the data model
├── prisma/seed.js         Demo data seeder
├── server.js              Process entrypoint (loads src/app.js, starts listener)
└── src/
    ├── app.js             Express app: middleware pipeline + route mounting (read this first)
    ├── config/            database.js (Prisma client), email, swagger, constants.js (roles, plans, HTTP codes, brand)
    ├── middleware/         auth.js (JWT + role gates), tenant.js (company resolution/isolation),
    │                       rateLimiter, validate (Zod), upload, errorHandler
    ├── modules/            One folder per domain — see pattern below
    ├── services/           Cross-module infra: email, payment (Razorpay/PhonePe/Stripe), storage
    └── utils/              logger (Winston), apiResponse (response envelope), jwtHelper, pagination, slugify, auditLog
```

Modules: `auth, users, companies, lms, ecommerce, crm, analytics, billing, support`.

**Module file pattern is not uniform — check before assuming a layout:**
- `auth`, `users`, `companies`, `ecommerce` split into `*.routes.js` + `*.controller.js` + `*.service.js` (+ `*.schema.js` for Zod on `auth`).
- `lms`, `crm`, `analytics`, `support` collapse the controller into `*.routes.js` — the Express handler does req parsing + response directly, and calls into `*.service.js` for business logic/DB queries. There is no `lms.controller.js` etc.

When adding a route to `lms`/`crm`/`analytics`/`support`, follow the existing
inline-handler style in that module's `.routes.js`; don't introduce a
controller file unless you're deliberately refactoring the whole module —
mixing patterns within one module is worse than either pattern alone.

### Multi-tenancy — the one rule that matters most

Shared database, row-level isolation via `companyId`. There is **no ORM-level
auto-injection** of the tenant filter — every service function must pass
`companyId` explicitly in its Prisma `where` clause. This is intentional (for
auditability), which also means it's easy to get wrong. When writing or
reviewing any query against a tenant-scoped table, verify `companyId` (or the
equivalent through a relation) is in the `where`.

Route-level enforcement (in order): `authenticate` → `resolveCompany` (reads
`:companyId` from params, 5-min node-cache) → `enforceCompanyAccess` (asserts
`req.user.companyId === req.companyId` unless role is `OWNER`) → handler.
Public/optional-auth routes use `optionalAuth` instead of `authenticate`.

### Auth

JWT access token (15 min, `Authorization: Bearer`) + refresh token (7d,
httpOnly cookie, rotation detected in DB). Role hierarchy, low → high:
`USER < MANAGER < COMPANY_ADMIN < OWNER`, enforced via `requireMinRole(...)`
in `middleware/auth.js` (numeric map in `config/constants.js`). Use
`requireOwner` / `requireCompanyAdmin` / `requireManager` shortcuts where they
fit instead of re-deriving `requireMinRole('X')`.

Login is blocked until `emailVerified` — expect `403 EMAIL_NOT_VERIFIED` in
that flow; don't "fix" it by relaxing the check.

### API conventions

- All responses go through `utils/apiResponse.js` (`ApiResponse.success`,
  `.created`, `.paginated`, `.badRequest`, `.unauthorized`, `.forbidden`,
  `.notFound`, `.conflict`, `.tooManyRequests`, `.error`). Don't hand-roll
  `res.json(...)` for new endpoints — use the matching helper so the
  `{ success, data|error, meta }` envelope stays consistent.
- Validation is Zod, applied via `middleware/validate.js` against
  `*.schema.js` (currently only `auth` has one — follow that shape when
  adding validation elsewhere).
- Errors bubble to `next(err)` → `middleware/errorHandler.js`. Route handlers
  are thin try/catch wrappers; business logic and Prisma calls belong in the
  service layer, not inline in routes.
- Payment webhooks (`/api/v1/webhooks/{razorpay,phonepe,stripe}`) are mounted
  in `app.js` **before** `express.json()` with `express.raw()` — they need the
  raw body for signature verification. Don't move the JSON body parser above
  them.
- Webhooks must be idempotent: check existing `Payment.gatewayPaymentId` +
  status before applying an update (see `docs/ARCHITECTURE.md`).

### Database

`backend/prisma/schema.prisma` is authoritative — 30+ models across auth,
LMS, e-commerce, CRM, billing, and support, all scoped by `companyId` where
tenant-specific. Changing the schema:

```bash
npx prisma migrate dev --name <descriptive_name>   # generates + applies a migration
npx prisma generate                                 # regenerate client (also runs on migrate)
```

Never hand-edit files under `prisma/migrations/`. Re-run `node prisma/seed.js`
after a `migrate reset` if you need demo data back.

## Frontend structure

```
frontend/src/
├── App.jsx                 Router root
├── pages/
│   ├── auth/                Login, Register, ForgotPassword, ResetPassword, VerifyEmail
│   ├── admin/                Company-admin panel (Dashboard, Users, Courses, Products, Orders, CRM, Support, Analytics, Settings)
│   ├── owner/                Platform-owner panel (Companies, Analytics)
│   ├── portal/                Public/customer-facing per-company pages (CourseCatalog, CourseDetail, Shop, Cart, CompanyPortal)
│   └── shared/                Profile etc.
├── components/layout/        Navbar, Sidebar, AdminLayout, ProtectedRoute
├── store/                    Zustand: authStore (localStorage), companyStore (sessionStorage, branding)
└── services/api.js           All Axios calls, grouped by domain (authApi, lmsApi, shopApi, crmApi, ...)
```

Routing shape: `/` (landing), `/login|register|...`, `/c/:slug` (company
portal + `/c/:slug/courses`, `/c/:slug/shop`), `/admin/*` (`COMPANY_ADMIN`+,
gated by `ProtectedRoute`), `/owner/*` (`OWNER` only).

**Per-company branding is runtime, not build-time.** `companyStore` writes
CSS custom properties (`--color-primary`, etc.) onto `document.documentElement`
after loading a company; Tailwind config reads those vars. Don't hardcode
brand hex values in new components — use the CSS vars / Tailwind theme so
branding keeps working per-tenant. The platform's own chrome (landing page,
admin shell) uses the fixed brand palette in `README.md` / `constants.js`
(`BRAND`) — Navy `#1a3c6e`, Gold `#d4a017`, Maroon `#800020`, Cream `#f5f0e8`,
fonts Cormorant Garamond + Rajdhani. No dark blue/black anywhere in that UI.

Token refresh is handled by an Axios interceptor with a request queue so
concurrent 401s trigger exactly one `/auth/refresh` call (see
`docs/ARCHITECTURE.md` for the exact state machine) — if you touch
`services/api.js` auth handling, preserve that dedup behavior.

## Testing & linting — current gaps

- Backend has `jest`/`supertest` wired in `package.json` (`npm test`, expects
  `tests/**/*.test.js` and a `tests/setup.js`), and CI (`ci.yml`) runs
  `npm test -- --passWithNoTests --forceExit` against a real Postgres
  service. **No test files or `tests/setup.js` exist yet** — `--passWithNoTests`
  is currently the only thing keeping CI green. If you add backend logic of
  any complexity, add the corresponding test file rather than assuming
  "no tests" is the intended steady state.
- Both `backend` and `frontend` `package.json` define `lint`/`lint:fix` via
  `eslint`, but there is **no `.eslintrc*` config file in the repo** — running
  lint will use ESLint defaults / fail to resolve config. If you need working
  lint, add the config; don't assume `npm run lint` enforces anything today.
- Frontend has no test runner configured at all.

Given the above, verifying a change currently means: run the app (Docker or
local), exercise the affected flow manually, and check `docker-compose logs`
/ the terminal for errors — not "tests pass."

## CI/CD

`.github/workflows/ci.yml` runs on push to `main`, `develop`, `claude/**` and
on PRs into `main`/`develop`: backend tests (Postgres service container),
frontend build, then Docker image builds + Trivy scan (non-blocking).
`.github/workflows/deploy.yml` runs on push to `main` only and SSHes to the
VPS to pull, migrate, and rebuild. `deploy.sh` in the repo root is a standalone
AWS EC2 Ubuntu bootstrap script (separate from the GitHub Actions deploy path).

## Conventions checklist for new code

- New backend endpoint: routes → (controller if the module already has one) →
  service → Prisma, response via `ApiResponse`, `companyId` explicit in every
  tenant-scoped query, Zod schema if the module already has one.
- New Prisma model/field: update `schema.prisma`, run `migrate dev`, update
  `docs/DATABASE.md` if it materially changes the data model.
- New frontend page: add under the matching `pages/{admin,owner,portal,auth,shared}`
  folder, wire into `App.jsx` routing, gate with `ProtectedRoute` + the right
  minimum role if it's not public, call the backend through `services/api.js`
  (don't call `axios` directly from a page/component).
- Payment gateway work: check `docs/ARCHITECTURE.md` webhook idempotency
  pattern before adding a new webhook handler.
- Don't hardcode secrets — everything sensitive is `.env`-driven; extend
  `backend/.env.example` when you add a new variable.
