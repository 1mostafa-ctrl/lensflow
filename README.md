# LensFlow Portal — Photography & Media Client Delivery

A full-stack, multi-role client delivery portal for automotive, motorcycle, and real estate photography studios.

- **Studio Admin Dashboard** — manage packages, bookings, proof galleries, invoices, and analytics.
- **Client Portal** — browse packages, book shoots with conflict-safe slot selection, review watermarked proofs, select favorites, pay deposits/balances, and download high-resolution originals once paid.

Built with **Laravel 12 (REST API)** + **React 19 (Vite + Tailwind v4)**.

---

## Screenshots

| Landing | Packages |
|---|---|
| ![Landing](screenshots/01-landing.png) | ![Packages](screenshots/02-packages.png) |

| Admin dashboard | Proof room |
|---|---|
| ![Dashboard](screenshots/04-admin-dashboard.png) | ![Proof room](screenshots/05-proof-room.png) |

| Login | Admin booking detail |
|---|---|
| ![Login](screenshots/03-login.png) | ![Admin booking](screenshots/06-admin-booking.png) |

> Live demo: **https://lensflow-web.vercel.app** · API: `https://lensflow-api-production.up.railway.app`

---

## Stack

| Layer | Technology |
|---|---|
| API | Laravel 12, PHP 8.5, Sanctum (bearer tokens), FormRequests, Policies, Services |
| Database | MySQL 8 (SQLite in-memory for tests) |
| Media | Intervention Image v4 (GD) — watermarked previews on public disk, originals on private disk |
| Payments | Stripe PaymentIntents + Payment Element (server-side verify + optional webhook) |
| Mail | Laravel Mail (Brevo SMTP in prod; Mailpit or `log` locally) |
| Frontend | React 19, Vite, Tailwind CSS v4, React Router v7, Axios |
| Motion | Framer Motion + React Toastify + Recharts |
| Tests | PHPUnit — 39 feature tests / 134 assertions |

---

## Architecture

```mermaid
flowchart LR
  subgraph Client["React App (localhost:5173)"]
    UI[Pages / Components]
    Axios[Axios + Bearer token]
    UI --> Axios
  end

  subgraph API["Laravel API (localhost:8000/api/v1)"]
    MW[Sanctum + admin middleware]
    CTRL[Controllers]
    POL[Policies]
    SVC[Services<br/>BookingScheduler · MediaProcessing · Payment · Otp]
    MW --> CTRL --> POL --> SVC
  end

  subgraph Storage
    DB[(MySQL)]
    PUB[(public disk<br/>watermarked previews)]
    PRIV[(private disk<br/>high-res originals)]
  end

  STRIPE[Stripe PaymentIntents]
  SMTP[Brevo / Mailpit]

  Axios -->|JSON / multipart| MW
  SVC --> DB
  SVC --> PUB
  SVC --> PRIV
  SVC --> STRIPE
  SVC --> SMTP
```

### Booking → delivery lifecycle

```mermaid
sequenceDiagram
  actor C as Client
  participant A as Admin
  participant API as Laravel API
  participant S as Stripe
  participant M as Mail

  C->>API: POST /bookings (package, date, time)
  API->>API: BookingSchedulerService: overlap check (lockForUpdate)
  API-->>C: 201 booking (status=requested) + auto invoice (unpaid)
  A->>API: PATCH /admin/bookings/:id/status (confirmed → shoot_completed)
  A->>API: POST /admin/bookings/:id/media (watermarked previews + private originals)
  API-->>C: status auto-advances to proofs_ready
  C->>API: PATCH /media/:id/select + submit-selection
  API-->>C: status=client_selected
  C->>API: POST /invoices/:id/stripe-intent
  API-->>C: client_secret (Stripe Payment Element)
  C->>S: confirmPayment(card)
  S-->>API: (verify-intent and/or webhook payment_intent.succeeded)
  API->>API: markPaid → unlock selected assets
  API->>M: InvoicePaidMail
  C->>API: GET /media/:id/download (owner + unlocked)
  API-->>C: stream private high-res original
```

---

## ERD

```mermaid
erDiagram
  USERS ||--o{ BOOKINGS : "client_id"
  USERS ||--o{ BOOKING_STATUS_LOGS : "changed_by"
  PACKAGES ||--o{ BOOKINGS : "package_id"
  BOOKINGS ||--o{ BOOKING_STATUS_LOGS : ""
  BOOKINGS ||--o{ MEDIA_ASSETS : ""
  BOOKINGS ||--|| INVOICES : ""

  USERS {
    bigint id PK
    string name
    string email UK
    timestamp email_verified_at
    string password
    string phone
    string company_name
    string avatar_path
    enum role "admin | client"
  }

  PACKAGES {
    bigint id PK
    string title
    string slug UK
    enum category "automotive | motorcycle | real_estate"
    text description
    decimal base_price
    tinyint deposit_percent
    smallint duration_minutes
    smallint included_photos
    tinyint turnaround_days
    string cover_image_path
    boolean is_featured
    boolean is_active
  }

  BOOKINGS {
    bigint id PK
    string reference_code UK
    bigint client_id FK
    bigint package_id FK
    date shoot_date
    time start_time
    time end_time
    string location_address
    json subject_details
    enum status "requested | confirmed | shoot_completed | proofs_ready | client_selected | delivered | cancelled"
    text client_notes
    text admin_notes
  }

  BOOKING_STATUS_LOGS {
    bigint id PK
    bigint booking_id FK
    string from_status
    string to_status
    bigint changed_by FK
    text comment
    timestamp created_at
  }

  MEDIA_ASSETS {
    bigint id PK
    bigint booking_id FK
    string title
    string preview_path "public disk · watermarked"
    string original_path "private disk"
    bigint file_size_bytes
    boolean is_selected_by_client
    text client_retouch_note
    boolean is_unlocked_for_download
    smallint sort_order
  }

  INVOICES {
    bigint id PK
    string invoice_number UK
    bigint booking_id FK
    decimal subtotal
    decimal discount_amount
    decimal total_amount
    decimal deposit_amount
    enum payment_method "stripe | bank_transfer | cash"
    enum payment_status "unpaid | deposit_paid | paid | refunded"
    string stripe_payment_intent_id
    date due_date
    timestamp paid_at
  }

  OTP_CODES {
    bigint id PK
    string email "indexed"
    string code_hash
    enum purpose "registration | password_reset"
    json payload
    smallint attempts
    timestamp expires_at
  }
```

---

## Features

### Auth & accounts
- Email + password login (Sanctum bearer tokens)
- 6-digit email OTP registration flow (hashed, 10-min expiry, max 5 attempts)
- Password reset via OTP (revokes all tokens on success)
- Profile update (name, phone, company, password change with current-password check)
- Role-based access: `admin` / `client` (server-side middleware + policies + tests)

### Packages
- Public catalog with category filters (`automotive`, `motorcycle`, `real_estate`), featured badges, cover images
- Admin CRUD (multipart cover upload, archive instead of delete when historical bookings exist)

### Bookings & scheduling
- Transactional overlap detection (`lockForUpdate()` + `whereDate` — works on MySQL and SQLite)
- 30-minute post-shoot buffer baked into `end_time`
- Public availability endpoint returning booked windows + open slots
- Status pipeline with server-side allowed-transition map:
  `requested → confirmed → shoot_completed → proofs_ready → client_selected → delivered`, `cancelled` from requested/confirmed
- Immutable `booking_status_logs` audit trail on every transition
- Client cancellation policy: >48h notice + only `requested`/`confirmed`
- Automated emails on admin status changes

### Proofing & gated downloads
- Admin uploads proofs (multipart); originals stored on **private** disk, watermarked previews on **public** disk (Intervention Image v4, 1200px, `LENSFLOW PROOF` watermark, EXIF stripped by re-encoding)
- Auto-advance `shoot_completed → proofs_ready` on first upload
- Client selection with `included_photos` cap enforcement
- Per-photo retouch notes
- High-res downloads streamed through the API only when `is_unlocked_for_download = true` (unauthenticated → 401, other client → 403, locked → 403)

### Invoices & payments
- Invoice auto-generated on booking creation (deposit = `base_price × deposit_percent`)
- Stripe PaymentIntent + Payment Element (test cards work end-to-end)
- Server-side verification (`verify-intent`) **and** optional webhook (`payment_intent.succeeded`, signature-verified)
- Idempotent `markPaid` / `markDepositPaid` — unlock + paid email fire once even if both verify-intent and webhook arrive
- Admin manual mark-paid (cash / bank transfer / recorded Stripe), deposit-only or full
- Full payment unlocks client-selected assets automatically + sends `InvoicePaidMail`

### Admin dashboard
- KPIs: monthly revenue, active shoots, pending proofs, total clients, total bookings
- 30-day revenue line chart + 30-day bookings bar chart (Recharts)
- Top packages, bookings-by-status breakdown, recent bookings

### UX & motion
- Staggered hero reveal, OTP step slide transitions, error micro-shake, sliding filter pill, scroll-reveal cards, status pulse dots, KPI count-up, chart draw-in, drawer slide-over, upload progress bar, modal/lightbox `AnimatePresence` with keyboard nav
- `MotionConfig reducedMotion="user"` + `motion-reduce:` classes everywhere
- Skeleton loaders, toast notifications, empty states, focus rings

---

## API reference (`/api/v1`)

All protected routes require `Authorization: Bearer <token>`.

**Success:** `{ success: true, message, data }`
**Error:** `{ success: false, message, code, errors? }` — `errors` present only on `422` validation failures; `code` is a machine-readable string like `INVALID_CREDENTIALS` or `BOOKING_SLOT_CONFLICT`.

| Method | Endpoint | Access |
|---|---|---|
| POST | `/auth/login` | public |
| POST | `/auth/register/send-otp` | public |
| POST | `/auth/verify-otp` | public |
| POST | `/auth/forgot-password/send-otp` | public |
| POST | `/auth/forgot-password/reset` | public |
| GET | `/auth/me` | auth |
| POST | `/auth/logout` | auth |
| PATCH | `/users/profile` | auth |
| GET | `/packages` · `/packages/{slug}` | public |
| GET | `/bookings/availability?date=&package_id=` | public |
| POST | `/bookings` | auth |
| GET | `/bookings/my` · `/bookings/my/{id}` | client owner |
| PATCH | `/bookings/my/{id}/cancel` | client owner |
| GET | `/bookings/{id}/media` | owner / admin |
| PATCH | `/media/{assetId}/select` | client owner (proofs_ready) |
| POST | `/bookings/{id}/media/submit-selection` | client owner |
| GET | `/media/{assetId}/download` | owner / admin + unlocked |
| GET | `/invoices/my` | auth |
| POST | `/invoices/{id}/stripe-intent` | owner / admin |
| POST | `/invoices/{id}/verify-intent` | owner / admin |
| POST | `/webhooks/stripe` | signature-verified |
| GET/POST/POST/DELETE | `/admin/packages` · `/admin/packages/{id}` | admin |
| GET/PATCH | `/admin/bookings` · `/admin/bookings/{id}` · `/admin/bookings/{id}/status` | admin |
| POST/PATCH/DELETE | `/admin/bookings/{id}/media` · `/unlock` · `/admin/media/{assetId}` | admin |
| GET | `/admin/invoices` · PATCH `/admin/invoices/{id}/mark-paid` | admin |
| GET/POST | `/admin/users` | admin |
| GET | `/admin/dashboard` | admin |

---

## Local setup

### Prerequisites
PHP 8.3+, Composer, Node 18+, MySQL 8 (or Laravel Herd).

### Backend

```bash
cd studio-portal-api
composer install
cp .env.example .env
php artisan key:generate
```

Configure `.env`:
```dotenv
APP_URL=http://localhost
APP_TIMEZONE=Asia/Beirut

DB_CONNECTION=mysql
DB_DATABASE=studio_portal
DB_USERNAME=root
DB_PASSWORD=

FRONTEND_URL=http://localhost:5173

# Mail — pick one:
#  a) Mailpit locally: MAIL_HOST=127.0.0.1 MAIL_PORT=1025
#  b) Brevo in prod:   MAIL_HOST=smtp-relay.brevo.com MAIL_PORT=587 MAIL_USERNAME=<brevo-smtp-login> MAIL_PASSWORD=<brevo-smtp-key>
MAIL_MAILER=smtp
MAIL_FROM_ADDRESS="no-reply@lensflow.test"

# Stripe (test keys)
STRIPE_KEY=pk_test_...
STRIPE_SECRET=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...   # optional — only for `stripe listen`
```

```bash
php artisan migrate --seed
php artisan storage:link
php artisan serve --port=8000
```

Optional demo data (4 bookings across all lifecycle stages):

```bash
php artisan db:seed --class=DemoDataSeeder
```

### Frontend

```bash
cd studio-portal-web
npm install
npm run dev
```

### Demo credentials (after seeding)

| Role | Email | Password |
|---|---|---|
| Admin | `admin@lensflow.test` | `password` |
| Client | `client@lensflow.test` | `password` |
| Client (demo data) | `client2@lensflow.test` | `password` |

### Live demo notes

- **Live demo:** https://lensflow-web.vercel.app · **API:** https://lensflow-api-production.up.railway.app
- **OTP email:** sent via **Brevo** from a verified Gmail sender. First-time recipients may see the verification email in **Spam / Promotions** — click "Report not spam" once and future codes will arrive in the Inbox.
- **Stripe:** running in **test mode** on the live demo. Use card `4242 4242 4242 4242`, any future expiry, any CVC, any postal code.
- **Demo data:** the live database is seeded with 4 bookings across all lifecycle stages — one delivered (paid), one proofs-ready, one confirmed, one requested.
- **Media storage:** uploaded proofs are stored on the container filesystem and reset on redeploy (acceptable for a portfolio demo; production would point the private disk at S3).

### Stripe test cards

| Scenario | Card |
|---|---|
| Success | `4242 4242 4242 4242` |
| Declined | `4000 0000 0000 0002` |
| 3DS | `4000 0027 6000 3184` |

Use any future expiry, any CVC, any postal code.

### Optional — real webhook locally

```bash
stripe login
stripe listen --events payment_intent.succeeded \
  --forward-to http://127.0.0.1:8000/api/v1/webhooks/stripe
# Copy whsec_... → STRIPE_WEBHOOK_SECRET → php artisan config:clear
```

---

## Tests

```bash
cd studio-portal-api
php artisan test
```

**39 feature tests / 134 assertions** covering:

- Auth: login, wrong password, unverified block, token revocation, OTP register + wrong code
- Packages: public list + filters + inactive 404, admin CRUD, client 403, archive-with-history
- Bookings: create + invoice generated, overlapping rejected 409, non-overlapping allowed, 401/403 boundaries, 48h cancel rule, transition validation, two overlapping confirmations (one 200 / one 409), availability windows, admin list + detail
- Media: watermarked preview + private original, auto `shoot_completed → proofs_ready`, selection cap, submit selection, locked download 403 / unauth 401, cross-client 403, unlock flips selected only, unlocked download 200, delete removes files
- Payments: mark-paid unlocks + emails, deposit-paid does not unlock, client cannot mark paid, invoice ownership isolation, Stripe-not-configured 422, dashboard KPIs + admin-only

Tests use in-memory SQLite (`phpunit.xml`) so they never touch the dev database.

---

## Project structure

```
lensflow/
├── studio-portal-api/            # Laravel 12 API
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/Api/  # Auth, Package, Booking, MediaAsset, Invoice, User, AdminDashboard
│   │   │   ├── Middleware/       # EnsureUserIsAdmin
│   │   │   ├── Requests/         # FormRequests (auth, booking, package, profile…)
│   │   │   ├── Resources/        # User, Package, Booking, BookingStatusLog, MediaAsset, Invoice
│   │   │   └── Responses/        # ApiResponse envelope helper
│   │   ├── Enums/                # ErrorCode — canonical machine-readable codes
│   │   ├── Mail/                 # OtpVerificationMail, BookingStatusUpdatedMail, InvoicePaidMail
│   │   ├── Models/               # User, Package, Booking, BookingStatusLog, MediaAsset, Invoice, OtpCode
│   │   ├── Policies/             # BookingPolicy, MediaAssetPolicy, InvoicePolicy
│   │   └── Services/             # BookingSchedulerService, MediaProcessingService, PaymentService, OtpService
│   ├── database/
│   │   ├── migrations/           # users, packages, bookings, logs, media, invoices, otp, sanctum
│   │   └── seeders/              # UserSeeder, PackageSeeder, DemoDataSeeder
│   └── routes/api.php
└── studio-portal-web/            # React 19 SPA
    └── src/
        ├── api/client.js         # Axios + interceptors + ApiError wrapper
        ├── context/AuthContext.jsx
        ├── components/           # Lightbox, StripePaymentModal, StatusBadge, ProtectedRoute, ErrorBoundary, layouts…
        ├── pages/
        │   ├── public/           # Landing, Packages
        │   ├── auth/             # Login, Register (2-step OTP), ForgotPassword
        │   ├── portal/           # BookShoot, MyBookings, BookingDetail, ClientInvoices, Profile
        │   └── admin/            # AdminDashboard, AdminBookings, AdminBookingDetail, AdminPackages, AdminInvoices, AdminUsers
        └── utils/format.js
```

---

## Production notes

- **Email:** Brevo SMTP (`smtp-relay.brevo.com:587`) with a verified sender. Change `MAIL_FROM_ADDRESS` to your domain once you have one. First-time recipients may see OTPs in Spam / Promotions until the sending domain is authenticated.
- **Stripe:** switch `pk_test`/`sk_test` to live keys, set webhook endpoint in the Stripe Dashboard to `https://your-api/api/v1/webhooks/stripe`, copy signing secret to `STRIPE_WEBHOOK_SECRET`.
- **Media:** originals on the private `local` disk — in production point that disk at S3 (Laravel `filesystems.php`) so originals live outside the web root. Previews stay on `public` (S3 with a public bucket policy or signed URLs).
- **Queues:** `QUEUE_CONNECTION=database` is already set — wrap media processing and mail in queued jobs when traffic grows.
- **Backups:** `mysqldump` on a schedule; S3 versioning for the media bucket.
- **Security:** OTPs are hashed + rate-limited by expiry/attempts; Stripe webhook signature verified; all cross-client access covered by 403 tests.

---

## Operational notes (live demo)

Maintainer notes for the live demo — skip if you're only here to try the app.

### Hosting

| Service | What | Tier | Expiry |
|---|---|---|---|
| **Vercel** | Frontend (React SPA) | Free | None |
| **Railway** | API + MySQL | Trial — ~$5 or 30 days credit | **Container stops when credit runs out** |
| **Brevo** | OTP + booking mail | Free — 300 emails/day | None (permanent) |
| **Stripe** | Payments | Test mode | None |

### Railway credit

The API runs on Railway's trial tier. When credit expires the container **stops** — the Vercel frontend still loads, but every API call returns a network error.

**Options when credit runs low:**

1. **Add a card to Railway** (~$5/mo) — simplest. Do it ~10 days before expiry so a CV / LinkedIn click never hits a dead link.
2. **Migrate to Render free + Neon free** (1–2 hrs, $0) — Render free sleeps after 15 min idle (~30 s cold start). Pair with a cron ping. Requires updating `VITE_API_URL` on Vercel, `FRONTEND_URL` on Render, the Stripe webhook URL in the Stripe Dashboard, and the README links.
3. **Self-host + Cloudflare Tunnel** (free, only when your machine is online) — not suitable for a portfolio demo.

**Keep the container warm:** set up a free cron ping at https://cron-job.org → GET `https://lensflow-api-production.up.railway.app/up` every 5 minutes.

### Brevo

Free tier is **300 emails/day, permanent** — not a trial. First-time OTP recipients may see emails in Spam / Promotions until the sending domain is authenticated. For reliable inbox placement, buy a cheap domain (~$5/yr) and verify it in Brevo → Domains.

### Secret rotation

If `.env` content was ever pasted into a chat, ticket, or committed by accident:

```bash
cd studio-portal-api

# Generate a new application key
php artisan key:generate

# Regenerate Stripe test keys: dashboard.stripe.com → Developers → API keys
# Regenerate Brevo SMTP key: app.brevo.com → SMTP & API → SMTP

# Confirm .env never leaked into git history
git log --stat | grep "\.env"
```

If anything matched, rotate immediately.