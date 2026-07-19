# Kisan Kart :- https://github.com/Pinakshhh/kisan-kart-india-2026

Website Link :- https://kisan-kart-india-2026.patelpinaksh084.chatgpt.site/

Kisan Kart is a farm-to-customer marketplace that connects customers, verified farmers, business buyers, collection-centre operators, delivery partners and administrators. The repository contains the browser application, local Node.js API, Cloudflare Worker API, database migrations, automated tests and deployment configuration used by the current project.

## Current capabilities

- Customer, farmer and business-buyer registration
- Email verification and password-reset token flows
- Secure, database-backed sessions with optional Remember Me
- Server-side role and ownership enforcement
- Farmer onboarding and administrator verification workflow
- Location-aware marketplace, serviceability and delivery estimates
- Cart, stock validation, multi-farmer checkout and order tracking
- Farmer-scoped orders, inventory history and notifications
- Collection, quality, delivery and traceability workflows
- Demand, pricing, waste-risk and route decision-support features clearly marked as estimates or simulations
- Customer profiles, saved addresses, notifications and support tickets

## Technology

- Frontend: HTML, CSS and browser JavaScript
- Local backend: Node.js HTTP server
- Hosted backend: Cloudflare Worker-compatible JavaScript
- Local data: JSON development store
- Hosted data: Cloudflare D1 with SQL migrations
- Optional integrations: Google OAuth and Resend transactional email
- Tests: Node.js test runner and integration scripts

## Repository structure

```text
assets/                 Brand and marketplace images
data/db.json            Sanitized local development seed
migrations/             PostgreSQL reference migrations
.openai/drizzle/         Cloudflare D1 migrations
.openai/hosting.json     Sites hosting bindings
worker/index.js          Hosted API worker
server.js                Local Node.js API and static server
app.js                   Public marketplace and checkout UI
farmer-portal.js         Authentication, role routing and farmer portal
advanced-features.js     Extended dashboards and workflows
phase-one.js             Additional marketplace features
tests/                   Automated integration and calculation tests
scripts/build-sites.js   Production bundle builder
```

## Local setup

Requirements: Node.js 18 or newer and npm.

```bash
npm install
copy .env.example .env
npm start
```

On macOS or Linux, replace the `copy` command with `cp`. Set `PORT`, `NODE_ENV` and `APP_URL` in `.env` as needed. Open `http://127.0.0.1:4173/#home` when using port 4173.

The exported database contains no passwords, sessions or recovery tokens. To enable seeded development accounts locally, set your own strong `DEMO_SEED_PASSWORD` in `.env`. Never use a development seed password in production.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `PORT` | Local HTTP port |
| `NODE_ENV` | Runtime mode, such as `development` or `production` |
| `APP_URL` | Exact application origin used by callbacks and emails |
| `GOOGLE_CLIENT_ID` | Optional Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Optional Google OAuth server secret |
| `RESEND_API_KEY` | Optional Resend API key for transactional email |
| `EMAIL_FROM` | Verified sender used for verification and reset emails |
| `DEMO_EMAIL_MODE` | Development-only verification-link mode |
| `DEMO_SEED_PASSWORD` | Optional local-only password for seeded accounts |

Copy `.env.example` to `.env` and supply values privately. Never commit `.env` or provider credentials.

## Authentication and authorization

Public registration is limited to `CUSTOMER`, `FARMER` and `BUSINESS_BUYER`. Administrator, collection-operator and delivery-partner roles are assigned privately. Farmer portal access requires authentication, verified email, completed onboarding and approved farmer verification.

The local server hashes passwords with scrypt. The Worker uses PBKDF2 because it runs on the Web Crypto API. Sessions and one-time tokens are stored as hashes. Protected APIs validate roles and record ownership on the server.

## Database

- Local development uses `data/db.json`.
- Sites deployment uses the `DB` D1 binding declared in `.openai/hosting.json`.
- D1 migrations are in `.openai/drizzle/`.
- PostgreSQL reference migrations are in `migrations/`.

Important entities include users, profiles, farms, crops, listings, inventory, orders, farmer suborders, payments, collection tasks, quality inspections, delivery tasks, traceability events, notifications, support tickets and audit logs.

## Validation

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

The test suite covers authentication, verification, password recovery, role protection, farmer and customer ownership, order isolation, stock validation, service areas, traceability and operational workflows.

## Production notes

- Keep `DEMO_EMAIL_MODE` disabled in production.
- Configure real email-provider credentials before enabling public registration.
- Configure Google OAuth only with server-side secrets and exact callback origins.
- Use private object storage and signed URLs before accepting identity documents or bank files.
- Online payments remain explicitly simulated; connect a regulated provider before accepting money.
- AI and logistics recommendations require human approval.

## License

No open-source license is included. Add a license only after the project owner chooses the intended usage terms.
