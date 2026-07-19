# Kisan Kart
Website https://kisan-kart-india-2026.patelpinaksh084.chatgpt.site/
Kisan Kart is a farm-to-customer marketplace with database-backed accounts, farmer onboarding and verification, location-aware shopping, multi-farmer orders, inventory history, privacy-safe traceability, logistics workflows and human-reviewed AI decision support.

## Run locally

Requires Node.js 18 or newer.

```powershell
npm install
npm start
```

Open `http://127.0.0.1:4173/#home`. The sanitized seed contains no passwords. To use seeded development accounts, set your own strong `DEMO_SEED_PASSWORD` in a private `.env` file. The `/api/auth/demo-login` testing shortcut is unavailable when `NODE_ENV=production`.

## Authentication and roles

Email sign-in uses scrypt password hashes locally and PBKDF2 on the Sites edge runtime. Sessions are random, hashed at rest, HttpOnly, SameSite cookies. Registration is limited to Customer, Farmer and Business Buyer. Password reset and email verification tokens are one-time, hashed and expire quickly. A farmer reaches the full portal only after email verification, completed onboarding and admin verification.

Navigation is generated from the authenticated database role. API guards and resource ownership checks are server-side; hiding links is not treated as authorization.

Google OAuth is optional for the local Node runtime. See [AUTH_SETUP.md](AUTH_SETUP.md).

## Data and migrations

- Local development: `data/db.json`
- Sites deployment: D1 binding `DB`, created from `.openai/drizzle/0001_kisan_kart_core.sql`
- PostgreSQL production reference: `migrations/001_*.sql` through `migrations/006_account_security_and_ownership.sql`

The schema includes users and profiles, farms, crops, listings, inventory batches/history, parent orders, farmer-scoped suborders, payments, centres/tasks, quality, delivery, traceability, notifications, forecasts, waste risk and audit logs. Foreign keys and ownership indexes cover the critical relationships.

## Delivery and checkout

The pilot supports only configured PIN codes: New Delhi `110001`, Gurugram `122001`, and Mehsana `384001`. Serviceability controls product context, fee and delivery estimate. Checkout revalidates stock and price on the server. Multi-farmer carts create one parent order and one private farmer order per supplier. Cash on delivery works; online payment remains clearly marked simulated.

## AI and logistics scope

Demand, price, route, visual-quality and waste-risk outputs are decision-support estimates. They require human approval and do not claim guaranteed income, food safety or autonomous operational control. Cold-storage sensor values remain simulated.

## Test and build

```powershell
npm run lint
npm run typecheck
npm test
npm run build
```

The tests cover registration and email verification, password security and recovery, role protection, farmer ownership, admin verification, stock validation, supported locations, multi-farmer order isolation, inventory history, traceability, AI disclaimers and business/collection workflows.

## Environment variables

- `PORT` — local port; defaults to 4173.
- `NODE_ENV` — set `production` on a real Node deployment.
- `APP_URL` — exact public origin; required for Google OAuth.
- `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` — optional Google OAuth credentials.
- `DEMO_EMAIL_MODE` — Sites hackathon mode only. `true` returns verification/reset links in the UI; use `false` with a transactional email provider for a real launch.
- `DEMO_SEED_PASSWORD` — optional local-only password for sanitized development accounts; never use it in production.

Never commit real secrets. The public Sites runtime receives D1 as binding `DB` and static files as `ASSETS`.

## SEO and deployment

The HTML source contains a crawlable H1 and core content, canonical and Open Graph metadata, semantic sections and JSON-LD. `robots.txt` and `sitemap.xml` are included. Run `npm run build` before saving a Sites version. The public deployment is:

`https://kisan-kart-india-2026.patelpinaksh084.chatgpt.site/`

## Remaining production work

Before accepting real payments or operating a physical supply chain, connect a transactional email provider, replace simulated UPI with a regulated payment gateway and webhooks, connect real maps/vehicle telemetry and sensor providers, add malware scanning for uploads, move local JSON deployments to PostgreSQL, and run an independent security/accessibility review.
