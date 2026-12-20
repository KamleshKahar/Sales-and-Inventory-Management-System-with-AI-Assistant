# FlowPilot — Sales & Inventory Management

A multi-user, role-based web application that manages the complete **order-to-cash
cycle** for an Indian retail or distribution business (INR / GST): catalogue and
stock, customers, point-of-sale transactions, GST-compliant invoicing, payments,
returns (credit notes), cash ledger and business reporting — plus a **Gemini-powered
AI assistant** that answers business questions in natural language.

The system ships with **no accounts and no sample data**: a first-run wizard
bootstraps your administrator, and everything else is created through the UI.

---

## Contents

- [Architecture at a glance](#architecture-at-a-glance)
- [The three services](#the-three-services)
- [Technology stack](#technology-stack)
- [Feature modules](#feature-modules)
- [Roles & permissions](#roles--permissions)
- [First run (fresh database)](#first-run-fresh-database)
- [Running locally](#running-locally)
- [Project structure](#project-structure)
- [How the money works (billing, GST, concurrency)](#how-the-money-works-billing-gst-concurrency)
- [API contract](#api-contract)
- [AI assistant](#ai-assistant)
- [Testing & verification](#testing--verification)
- [Configuration](#configuration)
- [Design decisions worth knowing](#design-decisions-worth-knowing)
- [Documentation](#documentation)

---

## Architecture at a glance

```text
┌──────────────┐   httpOnly session cookie    ┌───────────────────────┐
│   Browser    │ ───────────────────────────► │  Next.js 16 (BFF/UI)  │  :3100
│  (React 19)  │ ◄─────────────────────────── │  proxy.js rewrite     │
└──────────────┘        JSON {data,error}     └──────────┬────────────┘
                                                        │ Authorization: Bearer <user JWT>
                                                        ▼
                                             ┌───────────────────────┐
                                             │  Express 5 REST API   │  :4000
                                             │  routes→controllers   │
                                             │  →services→repos      │
                                             └──────────┬────────────┘
                                                        │ Prisma
                                                        ▼
┌──────────────┐   POST /api/chat (user JWT)  ┌───────────────────────┐
│   Browser    │ ───────────────────────────► │  AI service (Gemini)   │  :3000
│  /chat page  │                             │  plan → allowlisted    │
└──────────────┘                             │  executor → API        │
                                             └───────────────────────┘
                                                        │
                                             MySQL 8 (Prisma migrations)
```

Key properties of this topology:

- **The REST API is the system of record.** It owns all data, money maths, GST
  rules, permissions, numbering and audit. Nothing else touches the database.
- **The AI service never touches the database.** Every number it quotes comes from
  an allowlisted API call made *with the requesting user's own JWT*, so the
  chatbot and the screens can never disagree — and the role matrix applies to chat
  exactly as it does to the UI.
- **The browser never sees a token.** The Next.js BFF promotes the httpOnly
  session cookie into an `Authorization` header server-side.

---

## The three services

| Directory | What it is | Port | Detail |
| --- | --- | :-: | --- |
| `backend/` | REST API (Express 5 + MySQL 8 + Prisma 6). Owns all data, the billing engine, GST splitting and the deny-by-default role matrix. Serves Swagger UI at `/api/docs`. | 4000 | `backend/README.md` |
| `frontend/` | Next.js 16 App Router UI + BFF proxy. Session cookie, permission-gated pages, printable A4 GST invoices, hand-rolled SVG charts. | 3100 | `frontend/README.md` |
| `ai-backend/` | Gemini-powered chat assistant. Translates natural language into a structured action plan, executes it against the allowlist with the user's JWT, and verbalises the result. | 3000 | `ai-backend/README.md` |

`dev.mjs` orchestrates all three for local development: it frees the target
ports, spawns each service with prefixed output, and tears everything down on
Ctrl+C (or as soon as any one service exits).

---

## Technology stack

| Component | Technology |
| --- | --- |
| Runtime | Node.js ≥ 20 (ESM), JavaScript |
| API framework | Express 5 |
| ORM / migrations | Prisma 6 → MySQL 8 (utf8mb4; MariaDB 10.6+ also works) |
| Validation | Zod 4 (+ `@asteasolutions/zod-to-openapi` for the OpenAPI spec) |
| Money maths | `decimal.js` — `DECIMAL(14,2)` columns, never floats |
| Auth | `jsonwebtoken` (HS256) + `bcryptjs` (cost 12), httpOnly cookie session |
| Hardening | `helmet`, `cors`, `morgan`, JSON body limit |
| API docs | swagger-ui-express — `/api/docs`, `/api/openapi.json` |
| Frontend | Next.js 16 (App Router), React 19, Tailwind CSS v4, lucide-react |
| Charts | Hand-rolled SVG components — **no chart library** |
| AI | Google Gemini via `@google/genai` (model configurable, default `gemini-3.7-flash`) |
| Tests | `node --test` (unit), 190-assertion smoke script (E2E), UI verification scripts |

---

## Feature modules

| Module | Route | What it does |
| --- | --- | --- |
| **Setup** | `/setup` | First-run wizard: creates the first administrator and (optionally) the company letterhead printed on invoices. Only works while the `users` table is empty. |
| **Dashboard** | `/dashboard` | KPI cards, real-data sales chart, recent transactions, low/out-of-stock alerts, role-filtered quick actions. |
| **Inventory** | `/inventory` | Product CRUD (auto code `PRD-101`, unique SKU, HSN, MRP/selling/cost price, tax rate, min stock level), live margin preview, stock adjustments with reason + notes, full movement log, derived `in_stock` / `low_stock` / `out_of_stock` status. |
| **Customers** | `/customers` | Customer master (auto code `CUST-001`), GSTIN, credit limit, opening balance, purchase history, outstanding balance and credit-limit utilisation. |
| **Sales (POS)** | `/sales` | POS-style line builder with stock warnings, percent/flat discounts, shipping, GST from the product's rate, and full / partial / on-credit payment modes with live balance-due preview. |
| **Invoicing** | `/invoices`, `/invoices/[id]` | Document list with `Paid / Partial / Pending / Overdue` status chips, record-payment modal, and an A4 print layout: company header, party blocks, CGST/SGST or IGST split, amount in words (crore/lakh/thousand), bank details, terms, signature. |
| **Credit notes** | `/credit-notes`, `/credit-notes/[id]` | Returns against an invoice: server recomputes money from the original prices, restocks goods, credits the invoice and writes a ledger entry — all in one transaction. Issued notes are immutable. |
| **Ledger** | dashboard/ledger view | Cash/bank movements (`IN`/`OUT`) typed `SALE_PAYMENT`, `EXPENSE`, `REFUND`, `OPENING`, … with date filters. |
| **Reports** | `/reports` | Sales summary, revenue trend (gapless, zero-filled), payment breakdown, product performance, inventory valuation, customer performance, cash flow, receivables aging, GST summary / by HSN / by customer. Date-range presets and day/week/month grouping. |
| **Users** | `/users` | ADMIN-only account management: create (temp password shown once), edit role, reset password, deactivate / reactivate. |
| **AI chat** | `/chat` | Natural-language assistant over every allowlisted domain, with confirmation gating for money-moving actions. |

Deep links are supported throughout: `/sales?action=new`, `/inventory?action=add`,
`/customers?action=add`, `/inventory?adjust=PRD-101`, `/inventory?filter=low_stock`.

---

## Roles & permissions

Permissions are **deny-by-default**: a role not explicitly listed in the
permission matrix (`backend/src/middleware/roles.js`) receives nothing. The same
matrix drives both API enforcement and what the UI renders — delivered to the
browser via `GET /api/auth/me` — so the interface and the security boundary can
never disagree. The backend re-checks every request regardless.

| | ADMIN | MANAGER | CASHIER | VIEWER |
| --- | :-: | :-: | :-: | :-: |
| Read catalogue / customers / sales / invoices | ✅ | ✅ | ✅ | ✅ |
| Dashboard + ledger | ✅ | ✅ | ✅ | ✅ |
| Create products / customers / sales | ✅ | ✅ | sales only | ❌ |
| Adjust stock | ✅ | ✅ | ✅ | ❌ |
| Record payments | ✅ | ✅ | ❌ | ❌ |
| View reports | ✅ | ✅ | ❌ | ❌ |
| Delete products | ✅ | ❌ | ❌ | ❌ |
| Manage users | ✅ | ❌ | ❌ | ❌ |
| Reverse (delete) credit notes | ✅ | ❌ | ❌ | ❌ |

Account safety rails: accounts are **deactivated, never deleted** (every sale,
payment and audit row must reference a real person); an admin cannot change their
own role or status; the last active administrator can never be demoted or
deactivated.

---

## First run (fresh database)

No accounts or sample data are seeded:

1. Start MySQL, then `cd backend && npm install && npm run migrate:deploy && npm start`.
2. Start the frontend (`cd frontend && npm install && npm run dev`) and open it.
3. With an empty database the app lands on **`/setup`** — a wizard that creates your
   first **administrator** account (and optionally the company letterhead printed on
   invoices). The endpoint only succeeds while the `users` table is empty and is
   serialised behind a MySQL advisory lock, so it **cannot be replayed** to mint
   extra admins — not even by two simultaneous visitors (`409` otherwise).
4. That administrator adds the rest of the team from the **Users** screen, assigning
   roles (ADMIN / MANAGER / CASHIER / VIEWER) and (visible-once) generated passwords.

Verify the backend end to end with `npm run smoke-test` (in `backend/`, against a
running server), the unit suite with `npm test`, and the UI checks with
`npm run verify` (in `frontend/`).

### Demo data (optional)

To skip the manual setup and get a fully populated UI immediately:

```bash
cd backend && npm run seed
```

This **wipes every row** in the business tables and inserts a consistent demo
dataset (never run it against real data):

| Area | What's covered |
| --- | --- |
| Users | All 4 roles + one deactivated account (password `Password@123`) |
| Catalogue | 7 categories, 16 products across every GST slab (0/5/12/18/28), in-stock / low-stock / out-of-stock, one soft-deleted |
| Customers | 14 (intra- and inter-state, with/without GSTIN, opening balance, credit limits, inactive, one soft-deleted) |
| Invoices | 18 over ~3 months: 8 paid, 5 overdue, 1 partial, 2 pending, 1 cancelled, 1 soft-deleted; percent + flat discounts, shipping, CGST/SGST and IGST, one mixed-slab invoice |
| Payments | Point-of-sale payments plus later settlement payments (15 rows) |
| Credit notes | 2 returns — one against a paid invoice, one against an unpaid one |
| Stock | 64 movements covering all 7 types; `Σ deltas` reconciles to live stock |
| Ledger | 34 entries covering all 6 types, incl. `PENDING` and `FAILED` rows |
| Audit | Mutation rows with actor and before/after JSON |

The script prices every document with the real billing/GST engines
(`lib/billing.js`, `lib/gst.js`) and then **verifies** its own output: stock
reconciliation, the invoice money triad, and payments summing to `paid_amount`.
It exits non-zero if any invariant fails. Sign in as
`admin@flowpilot.in` / `Password@123` (or manager/cashier/viewer variants).

---

## Running locally

### Everything at once (recommended)

```bash
node dev.mjs
```

This frees ports 3000/4000/3100, then starts and prefixes all three services,
and stops them all on Ctrl+C:

```text
ai-backend  -> http://localhost:3000
backend     -> http://localhost:4000
frontend    -> http://localhost:3100
```

> **Port note:** `ai-backend` binds 3000, which collides with a default
> `next dev` — hence the frontend runs on **3100** in this workspace.

### Service by service

```bash
# 1. DB + API  (:4000)
cd backend
npm install && cp .env.example .env    # edit DATABASE_URL
npm run prisma:generate && npm run migrate:deploy && npm start

# 2. UI  (:3100)
cd frontend && npm install && npm run dev

# 3. AI  (:3000)
cd ai-backend && npm install           # configure .env (GEMINI_API_KEY, …)
node server.js
```

### Backend scripts

| Script | Purpose |
| --- | --- |
| `npm start` / `npm run dev` | Run / run with `--watch` |
| `npm run migrate` / `migrate:deploy` / `migrate:reset` | Dev migrate / apply / reset (`reset` empties the DB so the setup wizard runs again) |
| `npm test` | Unit suite (`node --test`, no database needed) |
| `npm run smoke-test` | 190-assertion end-to-end acceptance test |
| `npm run openapi` / `npm run build` | Export the OpenAPI spec / generate + validate the Prisma client |

### Frontend scripts

| Script | Purpose |
| --- | --- |
| `npm run dev` / `build` / `start` / `lint` | Next.js lifecycle |
| `npm run verify` | Billing-math assertions + `@/…` import/named-export resolution |

---

## Project structure

```text
FlowPilot-sales-inventory/
├── dev.mjs                     # local 3-service orchestrator
├── functional.md               # what the system does (FRD)
├── technical.md                # how it is built (TRD)
├── backend/
│   ├── prisma/schema.prisma    # data model (14 tables)
│   ├── scripts/
│   │   ├── smoke-test.js       # 190-assertion E2E acceptance test
│   │   └── dump-openapi.js     # OpenAPI document exporter
│   ├── tests/                  # unit: roles, validators, billing, user.service
│   └── src/
│       ├── server.js, app.js
│       ├── config/             # env (Zod-validated), prisma client
│       ├── routes/             # auth, users, company, categories, products,
│       │                       # customers, sales, invoices, credit-notes,
│       │                       # report.routes (dashboard + ledger + reports)
│       ├── controllers/        # HTTP <-> service translation only
│       ├── services/           # business rules + transactions
│       ├── repositories/       # all SQL, incl. raw queries
│       ├── serializers/        # rows -> API shapes (code serialised as `id`)
│       ├── schemas/            # Zod validators + OpenAPI schemas
│       ├── middleware/         # authenticate, roles (RBAC matrix), validate
│       ├── lib/                # billing.js, gst.js, decimal.js, sequences
│       └── errors/             # AppError, asyncHandler
├── frontend/
│   ├── proxy.js                # session guard + /api rewrite (cookie -> Bearer)
│   ├── app/
│   │   ├── (auth)/login, (auth)/setup
│   │   ├── (dashboard)/dashboard, customers, inventory, sales,
│   │   │   invoices, invoices/[id], credit-notes, credit-notes/[id],
│   │   │   reports, users, chat      # + layout/loading/error boundaries
│   │   ├── api/auth/{login,logout,setup}/route.js   # BFF cookie handlers
│   │   └── globals.css         # Tailwind + print stylesheet
│   ├── components/             # layout/, ui/, auth/, dashboard/, customers/,
│   │                           # inventory/, sales/, invoices/, users/, reports/
│   ├── context/                # AuthContext, DataContext, ToastContext
│   ├── hooks/useServerQuery.js # useServerList / useServerResource / debounce
│   ├── lib/                    # apiClient, session, formatters, salesLogic,
│   │                           # aiClient, chatStore, storage
│   └── scripts/                # verify.mjs, check-imports.mjs
└── ai-backend/
    ├── server.js               # Express: /health, /api/chat, /api/execute
    └── .env                    # GEMINI_API_KEY, GEMINI_MODEL, FLOWPILOT_API_URL, PORT
```

Backend layering is strict: `routes → controllers → services → repositories →
Prisma → MySQL`. Prisma is confined to the repositories so raw SQL (derived stock
status, customer aggregates, report maths) stays in one place; `lib/` holds pure
domain helpers with no I/O.

---

## How the money works (billing, GST, concurrency)

### The client is never trusted with money

`POST /api/sales` discards any client-supplied `subtotal`, `taxAmount`,
`discountAmount`, `grandTotal` or per-line subtotal and recomputes everything
server-side:

```text
lineAmount      = quantity × unitPrice
subtotal        = Σ lineAmount
discountAmount  = percent → subtotal × clamp(percent,0,100)/100
              |  flat    → clamp(value, 0, subtotal)
taxableAmount   = subtotal − discountAmount
taxAmount       = taxableAmount × taxRate / 100
grandTotal      = taxableAmount + taxAmount + shippingCharges
balanceDue      = grandTotal − paidAmount − creditedAmount
```

- All money is `DECIMAL(14,2)` computed with `decimal.js`, rounded half-up to 2 dp.
- Line-level discount/tax are allocated with a **largest-remainder** algorithm so
  lines sum *exactly* to the document total — no off-by-a-paisa drift.
- `unitPrice` *is* honoured from the client (negotiated rates) but falls back to
  the catalogue selling price when omitted.
- The frontend mirror (`frontend/lib/salesLogic.js`) is byte-identical and pinned
  by `npm run verify`.

### GST from place of supply

`taxType = CGST_SGST` when the customer's state matches the company's state
(half the rate each), otherwise `IGST` at the full rate. The split is persisted on
both the invoice and its lines, so a reprint never re-derives it and the odd paisa
always lands on SGST. Report endpoints are **net of credit notes** in the window.

### Concurrency: overselling is impossible

Sale creation is one transaction: lock every product row (`SELECT … FOR UPDATE`)
**before** reading quantities, validate availability, then write invoice + items +
stock movements + payment + ledger entry + audit together, with a relative
`UPDATE` guard so stock can never go negative. Document codes come from
`document_sequences` locked the same way, so concurrent creates never collide.
The smoke test fires two simultaneous sales for the last 5 units and asserts
exactly one `201` and one `409`.

### Derived values are never stored

- **Stock status** (`in_stock` / `low_stock` / `out_of_stock`) and **`Overdue`**
  are computed at read time — stored versions drift.
- Filtering *and sorting* on them happen in SQL, so "sort by stock ascending"
  works across pages, not just within one.
- Only `PENDING | PARTIAL | PAID` are persisted; `Overdue` = not paid ∧ past due
  ∧ balance > 0. The status chips form a **true partition**:
  `Paid + Partial + Pending + Overdue === All`, and chip counts always match the
  filtered row count.

### Snapshots and soft deletes

- Invoices and credit notes **freeze** customer and product identity (name, SKU,
  unit, HSN, tax rate, address, GSTIN…), so renaming master data never alters a
  previously issued legal document.
- Categories, products, customers, invoices and credit notes are soft-deleted
  (`deleted_at`); referential conflicts return `409`; only ADMIN purge endpoints
  hard-delete, and only when nothing references the row.

---

## API contract

Base URL `/api`. Every response is enveloped **without exception**:

```json
{ "data": [ ... ], "meta": { "total": 84, "page": 1, "limit": 10, "totalPages": 9 } }
```

Every failure uses the same shape:

```json
{ "error": { "status": 422, "message": "Validation failed",
             "code": "VALIDATION_FAILED",
             "details": { "pincode": "Must be exactly 6 digits" } } }
```

| Status | Meaning |
| --- | --- |
| 400 | Malformed JSON |
| 401 | Missing / invalid / expired token |
| 403 | Authenticated but the role lacks the permission |
| 404 | Not found (including soft-deleted rows) |
| 409 | Conflict — duplicate SKU, insufficient stock, referenced delete, last-admin violation |
| 422 | Validation failed, field-keyed `details` |

Two endpoints add a `counts` block alongside `data` (both additive):
`GET /api/products` → `{ total, inStock, lowStock, outOfStock }` and
`GET /api/invoices` → `{ Paid, Partial, Pending, Overdue }`.

All list endpoints accept `page` / `limit` (default 10, max 100), `search`,
`sort`, `order` plus resource filters — filtering, sorting, pagination and
aggregation all happen in SQL, so there are no unbounded collections.
`GET /api/categories` is the one deliberately unpaginated list (filter dropdowns
need the complete active set; it is bounded by nature).

Human-readable codes (`PRD-101`, `CUST-001`, `CAT-01`, `SALE-1001`,
`INV-2026-009`, `TXN-908`) are real `UNIQUE` columns allocated from
`document_sequences` with row locks; the serializer returns the code in the `id`
field. Invoices number per calendar year.

**Full endpoint catalogue, health check and OpenAPI:** see
`technical.md` §5 and `backend/README.md`. Swagger UI is served at `/api/docs`,
the raw spec at `/api/openapi.json`, and `GET /api/health` verifies both process
and database (`200` / `503`).

---

## AI assistant

The assistant lives in `ai-backend/` and runs a two-call Gemini pipeline:

```text
User message (+ optional conversation history)
   → Gemini call #1: decode → structured action plan
        { intent, actions: [{ action, method, endpoint, parameters, body,
                              requiresConfirmation, reason }] }
   → Read actions: execute immediately
     Write/destructive actions: return requiresConfirmation=true, executed=false
   → Action executor (Node.js)
        · endpoint allowlist validation
        · dynamic ID resolution: $action[0].result.data.id
        · forwards the user's JWT on every FlowPilot call
   → FlowPilot API → MySQL → results
   → Gemini call #2: results → human-readable reply
```

### Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | Status, upstream API URL |
| POST | `/api/chat` | Decode + (maybe) execute + reply; requires bearer token |
| POST | `/api/execute` | Execute a previously confirmed plan; requires bearer token |

### Authentication — no service token

There is **no** token in `.env` and no service-account fallback. Every chat
request carries the signed-in user's JWT as `Authorization: Bearer <token>`; the
AI backend forwards it unchanged to the FlowPilot API and never verifies it
itself — the API remains the single source of truth for authn/authz. It never
logs, returns or sends the token to Gemini. Missing token → `401 Missing bearer
token`; upstream `401`/`403` surface unchanged so the frontend's normal
re-login/permission UX works.

Under the Next.js BFF the browser never handles the raw token: `proxy.js` lifts
the httpOnly session cookie into the `Authorization` header and the `/api/ai/*`
rewrite forwards it to this service.

### Safety properties

1. **Endpoint allowlist** — only predefined FlowPilot endpoints; no arbitrary URLs.
2. **Confirmation gate** — money-moving/destructive intents (create sale, record
   payment, cancel invoice, adjust stock, delete product) return a plan for
   confirmation; `POST /api/execute` re-validates before running.
3. **No invented IDs** — unknown entities must be searched first; IDs are
   referenced through `$action[n].result…` placeholders
   (e.g. "Find Parle-G and add 50 units" → search → resolve id → adjust stock).
4. **No fabricated numbers** — all arithmetic stays in the backend; the model only
   verbalises API results.
5. **No secret exposure** — API keys, tokens, passwords and DB credentials are
   never surfaced.

Supported domains: dashboard summary/alerts/recent transactions; product
search/CRUD/stock (incl. low/out-of-stock); category CRUD; customer search/CRUD;
sales view/create; invoice list/detail/payment/cancel; company view/update;
ledger; all reports; auth (current user, logout, change password).

### Manual test

```bash
# 1. Log in to FlowPilot and capture the token
TOKEN=$(curl -s -X POST http://localhost:4000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"your-admin@company.com","password":"<password>"}' \
  | node -e "let s='';process.stdin.on('data',d=>s+=d).on('end',()=>console.log(JSON.parse(s).data.token))")

# 2. Call the AI backend as that user
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"message":"Show me all active customers from Mumbai"}'
```

The easiest way to get a token is to sign in to the frontend and let it handle
the session. Tokens expire after `JWT_EXPIRES_IN` (default `8h`); re-run the login
step for a fresh one. More examples (including conversation context for
references like "him" / "that product") are in `ai-backend/README.md`.

---

## Testing & verification

| Level | Command | Scope |
| --- | --- | --- |
| **Unit (no DB)** | `cd backend && npm test` | Permission matrix, Zod validators, billing maths, user-service guards (last-admin protection, self-action rules, duplicate email, setup flow) against an in-memory fake |
| **E2E acceptance** | `cd backend && npm run smoke-test` | **190 assertions** against a running server: first-run setup, auth, user admin, CRUD, billing engine, GST splitting, stock movement, the concurrency guard (dual last-unit sale), the role matrix, every report, and the error envelopes. It bootstraps its own accounts, restores the data baseline, and exits non-zero on the first regression |
| **Frontend static** | `cd frontend && npm run verify` | Billing-math parity with the backend + every `@/…` import/named export resolves |
| **Contract** | `cd backend && npm run openapi` | Spec exported from the same Zod schemas the routes validate with |

Verified on MySQL **8.0.46** with strict `sql_mode` (`ONLY_FULL_GROUP_BY`,
`STRICT_TRANS_TABLES`, …) and `utf8mb4_0900_ai_ci`.

---

## Configuration

### Backend (`backend/.env.example`, Zod-validated at boot)

| Variable | Default | Notes |
| --- | --- | --- |
| `PORT` | `4000` | Must not collide with MySQL (3306) or other services |
| `DATABASE_URL` | — | `mysql://user:pass@host:3306/flowpilot` |
| `JWT_SECRET` | — | Required in production |
| `JWT_EXPIRES_IN` | `8h` | Session window |
| `CORS_ORIGINS` | `http://localhost:3000` | Comma-separated origin list |
| `JSON_LIMIT` | `1mb` | Request body size limit |

There are **no account or dataset variables**: accounts come only from the setup
wizard and the Users API. Config is validated with Zod at startup, so a
missing/malformed variable aborts immediately with a readable message instead of
surfacing on the first request.

### AI backend (`ai-backend/.env`)

| Variable | Default | Notes |
| --- | --- | --- |
| `GEMINI_API_KEY` | — | Your Google Gemini API key |
| `GEMINI_MODEL` | `gemini-3.7-flash` | Used for **both** pipeline calls (planning + reply) |
| `FLOWPILOT_API_URL` | `http://localhost:4000` | Upstream API |
| `PORT` | `3000` | |

`.env` must never be committed (`.gitignore` covers `node_modules/` and `.env`).

---

## Design decisions worth knowing

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Server-authoritative money | The client can never corrupt totals; one formula everywhere | Client preview must mirror the backend (kept byte-identical + pinned by tests) |
| `DECIMAL(14,2)` + decimal.js, no floats | Exact money; largest-remainder allocation sums exactly | Slightly more code than native numbers |
| Derived-not-stored stock status / `Overdue` | Stored derived values drift | Requires SQL expressions in filters/sorts |
| One `invoices` table, two projections | Sales and Invoices are two views of one document | Serializers must be kept in step |
| Human codes as `id` | Friendly URLs/keys; small frontend diff | Surrogate `BIGINT` keys still exist underneath |
| Snapshot columns on documents | Legal documents immutable to later master-data edits | Storage duplication per line |
| Lock-before-read row locking | Makes overselling impossible under concurrency | Longer transaction holds (acceptable at this scale) |
| Deny-by-default RBAC | New enum roles grant nothing accidentally | Every new permission must be explicitly assigned |
| BFF cookie session | Token never exposed to JS (reduces XSS blast radius) | Requires a server-side proxy hop |
| AI as an API client with the user's JWT | One auth source; chat and UI enforce identical permissions | Chat latency includes an extra hop |
| AI allowlist + confirmation | The LLM cannot roam or silently mutate money | New endpoints must be added to the allowlist deliberately |
| Hand-rolled SVG charts | Zero chart dependencies | Fewer chart types than a library |
| Single tenancy, layering isolates it | Simpler now; multi-tenancy later = a column + repository clause | Not multi-tenant today |

---

## Documentation

| Document | Contents |
| --- | --- |
| `functional.md` | Functional requirements: modules, use cases, business rules, workflows, non-functional requirements, acceptance criteria |
| `technical.md` | Technical design: architecture, stack, data model, full endpoint catalogue, algorithms, security, testing, configuration |
| `backend/README.md` | API contract, role matrix source of truth, design decisions, environment notes |
| `frontend/README.md` | UI modules, architecture, data flow, feature detail |
| `ai-backend/README.md` | Assistant pipeline, endpoints, safety properties, natural-language examples |
| `/api/docs` | Live Swagger UI (running backend) |
