# Qatar Super-App: Ride & Food Delivery Aggregator
## Full Architecture & Implementation Plan

> **Date:** 2026-05-24
> **Stage:** Idea / Solo or small team
> **Platform:** Android (primary)

---

## CONFIRMED DECISIONS

| Decision | Choice |
|---|---|
| Mobile wallet | Google Pay (Apple Pay is iOS-only — not applicable on Android) |
| Provider integration | Official API where available (Uber); **reverse-engineered app API scraping** for all others as a temporary bridge until formal partnerships are signed |
| Business model | QAR 5/week subscription + 4% transparent transaction fee |
| Architecture complexity | Modular monolith for MVP — microservices extracted later at scale |
| Booking model | Platform-owned proxy accounts at each provider |

---

# PART 1 — CRITICAL RISKS & HONEST ASSESSMENT

## 1.1 — The Scraping Reality

Scraping is being used as a tactical bridge until formal API agreements are signed. This decision carries significant risk that must be understood and managed:

### Legal Risks
- **Qatar Law No. 14 of 2014 (Cybercrime):** Unauthorized access to computer systems is a criminal offense. Reverse-engineering private app APIs and making automated requests may constitute unauthorized access.
- **Provider Terms of Service:** All targeted providers prohibit automated access, scraping, and reselling. Violation gives providers grounds to pursue civil action and block your platform.
- **Recommendation:** Consult a Qatar-based commercial lawyer before launching the scraping-based version. Structure the business so the legal entity is defensible. Begin formal API partnership negotiations in parallel with engineering.

### Technical Risks
- **Fragility:** Any provider app update can break your scraper overnight. Expect regular breakage.
- **Anti-bot detection:** Providers may implement CAPTCHA, rate limiting, device attestation, or request fingerprinting that blocks scrapers.
- **Authentication complexity:** Placing orders on behalf of users requires platform-owned accounts at each provider.
- **Maintenance burden:** For a small team, maintaining 6–8 scrapers simultaneously is a significant ongoing operational cost.

### The Booking Problem (Most Critical)
Price comparison via scraping is manageable. Actual booking via scraping requires a clear strategy:

| Approach | How it works | Risk Level |
|---|---|---|
| **Platform account proxy** (recommended) | Your backend holds provider accounts. User pays you. Your backend places the order using your own credentials. | Medium-legal, high-ops |
| **Credential delegation** | User gives you their provider username/password. You log in as them. | Non-starter — extreme security risk |
| **Headless browser farm** | Server-side Playwright/Puppeteer simulates app interactions. | Very fragile, high cost, likely detected |

**Recommended: Platform Account Proxy Model**

Your platform creates and maintains accounts with each provider. Orders are placed through these accounts. This is how many aggregator startups bootstrap before formal partnerships:
- Providers may ban accounts when they detect unusual ordering patterns → maintain a large rotating pool
- You assume liability for any order issues (the provider sees you, not the end user)
- Keep multiple backup accounts per provider
- This violates provider ToS — it is a calculated legal risk and must be reviewed by counsel

**Scraper Account Pool Management:**
```
Provider: KARWA
  Account Pool: [acc1@email.com, acc2@email.com, acc3@email.com ...]
  Account Rotation: rotate after 10 orders per account per day
  Suspension Detection: if 403/blocked response → mark inactive, alert admin
  Recovery: auto-rotate to next available account
  Replenishment: admin dashboard to add new accounts
```

## 1.2 — Business Model Analysis

Model: **QAR 5/week subscription + 4% transparent transaction fee**

This is superior to a hidden margin for several reasons:
- Transparent — Qatar-law compliant
- Subscription creates predictable revenue and user retention
- Lower per-transaction percentage is more competitive
- Users with high order volume benefit from the flat subscription vs. per-order fees

**Unit Economics:**
- Average order value (Qatar rides/food): QAR 45–80
- 4% of QAR 60 = QAR 2.40 per transaction
- User placing 3 orders/week: QAR 5 sub + QAR 7.20 fees = QAR 12.20/week total cost to use platform
- **Value proposition must be clear:** speed, loyalty points, unified history, one-tap reorder

**Suggested subscription tiers:**
- **Free tier:** Price comparison only, no in-app booking (acquisition funnel)
- **Standard — QAR 5/week (or QAR 15/month):** Full in-app booking
- **Premium — QAR 25/month:** 2× loyalty multiplier, priority support, free delivery credits

## 1.3 — Architecture Philosophy for Solo/Small Team

Full microservices (Kubernetes, Kafka, separate deployed services) is overkill at idea stage. The correct approach is a **modular monolith** that can be split later:

- Single deployable Node.js application
- Internally divided into domain modules: Auth, Users, Rides, Food, Payments, Tracking, Notifications, Loyalty
- Each module has its own folder, DB access layer, and types
- Modules communicate via direct TypeScript function calls — not HTTP
- When traffic demands it, any module can be extracted into its own service with minimal refactoring

---

# PART 2 — SYSTEM ARCHITECTURE

## 2.1 — High-Level Overview

```
[Android App (Kotlin + Jetpack Compose)]
        |
        | HTTPS + WebSocket
        v
[Nginx reverse proxy / API Gateway]
        |
        v
[Backend Monolith — Node.js/TypeScript + Fastify]
  ├── Auth Module
  ├── User Module
  ├── Ride Module ──────────────────> [Provider Adapter Layer]
  │   ├── UberAdapter (Official API)
  │   ├── KarwaAdapter (Scraper)
  │   ├── BadrGoAdapter (Scraper)
  │   └── RydeAdapter (Scraper)
  ├── Food Module ──────────────────> [Provider Adapter Layer]
  │   ├── TalabatAdapter (Scraper)
  │   ├── SnoonuAdapter (Scraper)
  │   ├── RafeeqAdapter (Scraper)
  │   └── CariAdapter (Scraper)
  ├── Payment Module ─────────────> [Tap Payments API]
  ├── Tracking Module ──────────── [Socket.io + Redis Pub/Sub]
  ├── Notification Module ──────── [Firebase Admin SDK → FCM]
  ├── Loyalty Module
  └── Analytics Module ─────────── [PostHog]
        |
        v
[PostgreSQL (Supabase)] + [Redis (Upstash)] + [Typesense/Algolia (search)]

[Admin Dashboard — Next.js 14]
        |
        v
[Same backend via /admin/v1/* routes, RBAC-protected]
```

## 2.2 — Provider Adapter Interface

Every provider implements the same interface regardless of whether it uses an official API or a scraper. The rest of the system is completely isolated from the difference.

```typescript
// src/rides/providers/RideProvider.interface.ts
export interface RideProvider {
  readonly name: 'UBER' | 'KARWA' | 'BADRGO' | 'RYDE';
  readonly isAvailable: boolean;

  getEstimate(request: RideEstimateRequest): Promise<RideEstimate>;
  createBooking(request: CreateBookingRequest): Promise<Booking>;
  cancelBooking(bookingId: string): Promise<void>;
  getDriverLocation(bookingId: string): Promise<DriverLocation | null>;
  getBookingStatus(bookingId: string): Promise<BookingStatus>;
}

// src/food/providers/FoodProvider.interface.ts
export interface FoodProvider {
  readonly name: 'TALABAT' | 'SNOONU' | 'RAFEEQ' | 'CARI';
  readonly isAvailable: boolean;

  searchRestaurants(query: RestaurantQuery): Promise<Restaurant[]>;
  getMenu(restaurantId: string): Promise<Menu>;
  getDeliveryEstimate(request: DeliveryEstimateRequest): Promise<DeliveryEstimate>;
  createOrder(request: CreateOrderRequest): Promise<Order>;
  getOrderStatus(orderId: string): Promise<OrderStatus>;
  getCourierLocation(orderId: string): Promise<CourierLocation | null>;
}
```

### Uber Adapter — Official API
- Use Uber's Rides API (Uber for Business or Uber Direct for deliveries)
- OAuth 2.0 flow: user authenticates with Uber, grants your app permission
- Uber issues user-scoped tokens; you call the API on their behalf
- This is the only fully compliant and safe integration

### Scraper Adapters — All Other Providers
**Methodology:**
1. Use mitmproxy or Charles Proxy to intercept HTTPS traffic from the provider's Android app
2. Map all relevant API endpoints: auth, price estimate, booking, tracking, order status
3. Replay those API calls from your backend using Axios
4. Maintain authenticated sessions using rotating platform-owned accounts
5. Build a session refresh mechanism (auto-relogin when session expires)

**Anti-detection considerations:**
- Rotate User-Agent headers to match real app versions
- Throttle requests to human-like rates (never bulk-call)
- Use separate IP pools per provider if possible
- Monitor for 401/403 → trigger session refresh immediately

## 2.3 — Platform Account Proxy (Booking Flow)

Since providers don't allow third-party booking on user behalf, orders are placed through platform-owned provider accounts:

```
User pays you (QAR total including 4% fee)
        ↓
Platform backend selects available platform account for chosen provider
        ↓
Platform places order via provider's API using platform account credentials
        ↓
Provider delivers to user's address (supplied in the order)
        ↓
Platform receives order/tracking updates via polling
        ↓
Platform streams tracking to user's Android app via WebSocket
```

**Financial flow:**
- User pays platform via Tap Payments: total = provider_price + 4% fee
- Platform pays provider using corporate prepaid balance/card registered to platform accounts
- Net revenue = 4% fee + subscription revenue

## 2.4 — Circuit Breaker Pattern

Every provider adapter wraps all external calls in a circuit breaker to prevent broken scrapers from degrading the entire app:

```
States: CLOSED → OPEN → HALF-OPEN

CLOSED (normal):
  All calls pass through.
  If failure rate > 50% in last 60s → OPEN

OPEN (failing):
  All calls rejected immediately. Return cached data or mark as "unavailable".
  After 30s → HALF-OPEN

HALF-OPEN (testing):
  Allow one test call.
  Success → CLOSED
  Failure → back to OPEN
```

Circuit breaker state is stored in Redis so it is shared across all backend instances.

---

# PART 3 — TECH STACK

## 3.1 Android Frontend

| Layer | Technology | Rationale |
|---|---|---|
| Language | Kotlin | Official, modern, safe |
| UI Framework | Jetpack Compose | Declarative, composable, modern |
| Architecture | MVVM + Clean Architecture | Testable, separation of concerns |
| Dependency Injection | Hilt | Official Android DI |
| Networking | Retrofit + OkHttp | Standard, interceptor support |
| Real-time | Ktor WebSocket Client | Coroutine-native |
| Maps | Google Maps SDK for Android | Best coverage for Qatar/Doha |
| Image Loading | Coil | Kotlin-native, Compose-compatible |
| Async/State | Kotlin Coroutines + StateFlow | Native concurrency, lifecycle-aware |
| Local Database | Room | Offline cache (addresses, history) |
| Payments | Tap Payments goSell Android SDK | Qatar-native, Google Pay support |
| Push Notifications | Firebase Cloud Messaging (FCM) | Android standard |
| Analytics | PostHog Android SDK | Event tracking |
| Crash Reporting | Firebase Crashlytics | Production crash monitoring |

## 3.2 Backend

| Layer | Technology | Rationale |
|---|---|---|
| Runtime | Node.js 20 LTS + TypeScript | Large ecosystem, async I/O, fast iteration |
| HTTP Framework | Fastify | Faster than Express, built-in schema validation |
| ORM | Prisma | Type-safe DB access, clean migrations |
| Auth | jsonwebtoken + bcrypt | Standard JWT implementation |
| Validation | Zod | TypeScript-first runtime validation |
| Job Queue | BullMQ (Redis-backed) | Retry queues, scheduled jobs, dead letter |
| WebSocket | Socket.io + Redis adapter | Real-time tracking, scales horizontally |
| HTTP Client | Axios | Provider API calls / scraper requests |
| Testing | Vitest + Supertest | Fast, modern test runner |

## 3.3 Infrastructure (MVP Stage — Managed Services, Low Ops)

| Layer | Technology | Notes |
|---|---|---|
| Backend Hosting | Railway.app or Render.com | No Kubernetes overhead for solo dev |
| Database | Supabase (managed PostgreSQL) | Managed backups, row-level security |
| Redis | Upstash Redis | Serverless, pay-per-use |
| Search | Typesense Cloud or Algolia | Managed full-text search for restaurants |
| File Storage | Cloudflare R2 | S3-compatible, cheap, no egress fees |
| CDN | Cloudflare | Free tier, global edge |
| Monitoring | Betterstack (Logtail + Uptime) | Simple logs + uptime monitoring |
| Error Tracking | Sentry | Free tier, detailed stack traces |
| CI/CD | GitHub Actions | Deploy to Railway on push to main |
| Secrets | Doppler | Centralized secrets management |

**Scale trigger:** Move to AWS (ECS Fargate or EKS) + managed RDS when MAU exceeds 10,000 or after fundraising.

## 3.4 Payments

| Component | Technology |
|---|---|
| Primary Gateway | Tap Payments (Qatar-native, QCB-compliant) |
| Supported Methods | Credit/Debit cards, Google Pay, KNET, QPay |
| Android Integration | Tap Payments goSell SDK |
| Fraud Prevention | Tap built-in + custom velocity checks |
| Refunds | Tap Payments Refund API |
| Backup Gateway | PayTabs (if Tap onboarding fails) |

## 3.5 Maps & Location

| Component | Technology |
|---|---|
| Maps SDK | Google Maps SDK for Android |
| ETA / Routing | Google Routes API |
| Address Autocomplete | Google Places API |
| Geocoding | Google Geocoding API |

## 3.6 Admin Dashboard

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) + TypeScript |
| UI Components | shadcn/ui + Tailwind CSS |
| Charts | Recharts |
| Auth | Email + password + TOTP 2FA (separate from user auth) |
| Hosting | Vercel (free tier) or same Railway project |

---

# PART 4 — DATABASE SCHEMA

```sql
-- ============================================================
-- USERS & AUTH
-- ============================================================

CREATE TABLE users (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  phone_number   VARCHAR(20) UNIQUE NOT NULL,
  full_name      VARCHAR(100),
  email          VARCHAR(255),
  profile_image  TEXT,
  loyalty_points INTEGER NOT NULL DEFAULT 0,
  tier           VARCHAR(20) NOT NULL DEFAULT 'STANDARD',
  is_verified    BOOLEAN NOT NULL DEFAULT FALSE,
  is_suspended   BOOLEAN NOT NULL DEFAULT FALSE,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE otp_sessions (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  phone_number VARCHAR(20) NOT NULL,
  otp_hash     TEXT NOT NULL,  -- bcrypt hash, never store raw OTP
  attempts     INTEGER NOT NULL DEFAULT 0,
  expires_at   TIMESTAMPTZ NOT NULL,
  used_at      TIMESTAMPTZ,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE refresh_tokens (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash TEXT NOT NULL,
  device_id  TEXT,
  expires_at TIMESTAMPTZ NOT NULL,
  revoked_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE user_addresses (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  label        VARCHAR(50) NOT NULL,  -- Home, Work, Other
  address_line TEXT NOT NULL,
  city         VARCHAR(100) NOT NULL DEFAULT 'Doha',
  latitude     DECIMAL(10,7) NOT NULL,
  longitude    DECIMAL(10,7) NOT NULL,
  is_default   BOOLEAN NOT NULL DEFAULT FALSE,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE payment_methods (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id        UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  gateway_token  TEXT NOT NULL,  -- Tap Payments token; NEVER raw card data
  card_last_four CHAR(4),
  card_brand     VARCHAR(20),
  expiry_month   INTEGER,
  expiry_year    INTEGER,
  is_google_pay  BOOLEAN NOT NULL DEFAULT FALSE,
  is_knet        BOOLEAN NOT NULL DEFAULT FALSE,
  is_default     BOOLEAN NOT NULL DEFAULT FALSE,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- SUBSCRIPTIONS
-- ============================================================

CREATE TABLE subscriptions (
  id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id              UUID NOT NULL REFERENCES users(id),
  plan                 VARCHAR(30) NOT NULL,  -- WEEKLY_5QAR, MONTHLY_15QAR, PREMIUM_25QAR
  status               VARCHAR(20) NOT NULL,  -- ACTIVE, CANCELLED, EXPIRED, PAST_DUE
  current_period_start TIMESTAMPTZ NOT NULL,
  current_period_end   TIMESTAMPTZ NOT NULL,
  cancelled_at         TIMESTAMPTZ,
  created_at           TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- RIDES
-- ============================================================

CREATE TABLE ride_bookings (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id             UUID NOT NULL REFERENCES users(id),
  provider            VARCHAR(20) NOT NULL,  -- UBER, KARWA, BADRGO, RYDE
  provider_booking_id VARCHAR(255),
  platform_account_id UUID,  -- which platform account placed the booking
  status              VARCHAR(30) NOT NULL,
  -- PENDING, CONFIRMED, DRIVER_ASSIGNED, IN_PROGRESS, COMPLETED, CANCELLED, FAILED
  pickup_address      TEXT NOT NULL,
  pickup_lat          DECIMAL(10,7) NOT NULL,
  pickup_lng          DECIMAL(10,7) NOT NULL,
  destination_address TEXT NOT NULL,
  destination_lat     DECIMAL(10,7) NOT NULL,
  destination_lng     DECIMAL(10,7) NOT NULL,
  vehicle_type        VARCHAR(50),
  driver_name         VARCHAR(100),
  driver_phone        VARCHAR(20),
  driver_rating       DECIMAL(3,2),
  vehicle_plate       VARCHAR(20),
  estimated_fare      DECIMAL(10,2) NOT NULL,
  final_fare          DECIMAL(10,2),
  transaction_fee     DECIMAL(10,2) NOT NULL,  -- 4% platform fee
  total_charged       DECIMAL(10,2) NOT NULL,
  currency            CHAR(3) NOT NULL DEFAULT 'QAR',
  eta_minutes         INTEGER,
  completed_at        TIMESTAMPTZ,
  failure_reason      TEXT,
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- FOOD ORDERS
-- ============================================================

CREATE TABLE food_orders (
  id                         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id                    UUID NOT NULL REFERENCES users(id),
  provider                   VARCHAR(20) NOT NULL,  -- TALABAT, SNOONU, RAFEEQ, CARI
  provider_order_id          VARCHAR(255),
  platform_account_id        UUID,
  restaurant_id              VARCHAR(255) NOT NULL,
  restaurant_name            VARCHAR(255) NOT NULL,
  status                     VARCHAR(30) NOT NULL,
  -- PENDING, CONFIRMED, PREPARING, PICKED_UP, NEAR_DELIVERY, DELIVERED, CANCELLED, FAILED
  delivery_address_id        UUID NOT NULL REFERENCES user_addresses(id),
  subtotal                   DECIMAL(10,2) NOT NULL,
  delivery_fee               DECIMAL(10,2) NOT NULL,
  discount                   DECIMAL(10,2) NOT NULL DEFAULT 0,
  transaction_fee            DECIMAL(10,2) NOT NULL,
  total_charged              DECIMAL(10,2) NOT NULL,
  currency                   CHAR(3) NOT NULL DEFAULT 'QAR',
  estimated_delivery_minutes INTEGER,
  actual_delivery_at         TIMESTAMPTZ,
  failure_reason             TEXT,
  placed_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  created_at                 TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE food_order_items (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id       UUID NOT NULL REFERENCES food_orders(id) ON DELETE CASCADE,
  item_id        VARCHAR(255) NOT NULL,
  item_name      VARCHAR(255) NOT NULL,
  quantity       INTEGER NOT NULL,
  unit_price     DECIMAL(10,2) NOT NULL,
  customizations JSONB,
  subtotal       DECIMAL(10,2) NOT NULL
);

-- ============================================================
-- TRANSACTIONS
-- ============================================================

CREATE TABLE transactions (
  id                     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id                UUID NOT NULL REFERENCES users(id),
  reference_id           UUID,  -- ride_bookings.id or food_orders.id
  reference_type         VARCHAR(20),  -- RIDE, FOOD, SUBSCRIPTION
  gateway                VARCHAR(30) NOT NULL,  -- TAP_PAYMENTS, PAYTABS
  gateway_transaction_id VARCHAR(255),
  gateway_charge_id      VARCHAR(255),
  amount                 DECIMAL(10,2) NOT NULL,
  currency               CHAR(3) NOT NULL DEFAULT 'QAR',
  status                 VARCHAR(30) NOT NULL,  -- PENDING, CAPTURED, REFUNDED, FAILED
  failure_reason         TEXT,
  refunded_at            TIMESTAMPTZ,
  refund_reference       VARCHAR(255),
  created_at             TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- RETRY / DEAD LETTER
-- ============================================================

CREATE TABLE order_retry_jobs (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  reference_id   UUID NOT NULL,
  reference_type VARCHAR(20) NOT NULL,  -- RIDE, FOOD
  provider       VARCHAR(20) NOT NULL,
  attempt_count  INTEGER NOT NULL DEFAULT 0,
  max_attempts   INTEGER NOT NULL DEFAULT 3,
  status         VARCHAR(20) NOT NULL,  -- PENDING, IN_PROGRESS, SUCCEEDED, DEAD
  last_error     TEXT,
  next_retry_at  TIMESTAMPTZ,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- LOYALTY
-- ============================================================

CREATE TABLE loyalty_ledger (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       UUID NOT NULL REFERENCES users(id),
  event_type    VARCHAR(30) NOT NULL,
  -- EARNED_RIDE, EARNED_FOOD, REDEEMED, EXPIRED, BONUS_WELCOME, BONUS_REFERRAL, BONUS_STREAK
  points        INTEGER NOT NULL,  -- positive = earned, negative = redeemed
  balance_after INTEGER NOT NULL,
  reference_id  UUID,
  description   TEXT,
  expires_at    TIMESTAMPTZ,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE referral_codes (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    UUID NOT NULL REFERENCES users(id),
  code       VARCHAR(20) UNIQUE NOT NULL,
  used_by    UUID REFERENCES users(id),
  used_at    TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- NOTIFICATIONS
-- ============================================================

CREATE TABLE notifications (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    UUID NOT NULL REFERENCES users(id),
  type       VARCHAR(50) NOT NULL,
  title      VARCHAR(255) NOT NULL,
  body       TEXT NOT NULL,
  data       JSONB,
  fcm_msg_id VARCHAR(255),
  read_at    TIMESTAMPTZ,
  sent_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE fcm_tokens (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token      TEXT NOT NULL UNIQUE,
  device_id  TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  last_seen  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- PLATFORM ACCOUNTS (scraper proxy model)
-- ============================================================

CREATE TABLE platform_provider_accounts (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  provider     VARCHAR(20) NOT NULL,
  email        VARCHAR(255),
  phone_number VARCHAR(20),
  session_data TEXT,  -- encrypted session token/cookie
  is_active    BOOLEAN NOT NULL DEFAULT TRUE,
  orders_today INTEGER NOT NULL DEFAULT 0,
  daily_limit  INTEGER NOT NULL DEFAULT 10,
  last_used_at TIMESTAMPTZ,
  suspended_at TIMESTAMPTZ,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- PROVIDER HEALTH
-- ============================================================

CREATE TABLE provider_health (
  provider             VARCHAR(20) PRIMARY KEY,
  is_available         BOOLEAN NOT NULL DEFAULT TRUE,
  circuit_breaker_open BOOLEAN NOT NULL DEFAULT FALSE,
  circuit_open_until   TIMESTAMPTZ,
  failure_count        INTEGER NOT NULL DEFAULT 0,
  last_checked_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

# PART 5 — API LAYER DESIGN

## 5.1 — API Endpoint Map

```
Base URL: https://api.yourapp.qa/api/v1/

--- AUTH ---
POST   /auth/request-otp          # Send OTP to phone number
POST   /auth/verify-otp           # Verify OTP, receive JWT + refresh token
POST   /auth/refresh              # Exchange refresh token for new access token
POST   /auth/logout               # Revoke refresh token

--- USERS ---
GET    /users/me                  # Get authenticated user profile
PATCH  /users/me                  # Update name, email
GET    /users/me/addresses        # List saved addresses
POST   /users/me/addresses        # Add new address
PATCH  /users/me/addresses/:id    # Update address
DELETE /users/me/addresses/:id    # Delete address
GET    /users/me/payment-methods  # List payment methods
POST   /users/me/payment-methods  # Tokenize and save new payment method
DELETE /users/me/payment-methods/:id

--- SUBSCRIPTIONS ---
GET    /subscriptions/status      # Is user subscribed? Which plan?
POST   /subscriptions/subscribe   # Start subscription (triggers payment)
POST   /subscriptions/cancel      # Cancel at period end

--- RIDES ---
POST   /rides/estimates           # Fan out to all providers, return sorted comparison
POST   /rides/book                # Book with selected provider
GET    /rides/:id                 # Get booking details + status
POST   /rides/:id/cancel          # Cancel booking
GET    /rides/:id/track           # Polling: current driver location
GET    /rides/history             # Paginated ride history

--- FOOD ---
GET    /food/restaurants          # Search: ?lat=&lng=&q=&provider=
GET    /food/restaurants/:id      # Restaurant details
GET    /food/restaurants/:id/menu # Full menu
POST   /food/estimates            # Compare delivery cost/ETA across providers
POST   /food/orders               # Place order
GET    /food/orders/:id           # Order status
POST   /food/orders/:id/cancel    # Cancel order
GET    /food/orders/:id/track     # Polling: courier location
GET    /food/orders/history       # Paginated order history

--- PAYMENTS ---
POST   /payments/intent           # Create Tap Payments charge session
POST   /payments/webhook          # Tap Payments callback (HMAC-verified)

--- LOYALTY ---
GET    /loyalty/balance           # Current points + tier
GET    /loyalty/history           # Ledger entries paginated
GET    /loyalty/tiers             # Tier definitions and thresholds

--- NOTIFICATIONS ---
GET    /notifications             # Inbox paginated
POST   /notifications/mark-read/:id
POST   /notifications/fcm-token   # Register/update device FCM token

--- ADMIN (https://admin.yourapp.qa/admin/v1/) ---
GET    /dashboard/live            # Active orders + rides map
GET    /orders                    # All orders with filters
POST   /orders/:id/refund         # Manual refund trigger
GET    /users                     # User search
POST   /users/:id/suspend         # Suspend user account
POST   /users/:id/adjust-points   # Manual loyalty point adjustment
GET    /providers/health          # Circuit breaker status per provider
POST   /providers/:name/toggle    # Enable/disable provider
GET    /platform-accounts         # Provider account pool
POST   /platform-accounts         # Add new platform account
DELETE /platform-accounts/:id     # Remove account
```

## 5.2 — Standard Response Envelope

```json
{
  "success": true,
  "data": { ... },
  "meta": { "page": 1, "totalPages": 5 }
}

{
  "success": false,
  "error": {
    "code": "PROVIDER_UNAVAILABLE",
    "message": "Karwa is currently unavailable. Please try another provider."
  }
}
```

---

# PART 6 — REAL-TIME SYSTEMS

## 6.1 — Tracking Architecture (WebSocket)

```
Android establishes WebSocket connection:
  wss://api.yourapp.qa/ws?token=<JWT>&booking_id=<id>&type=RIDE

Socket.io server (Node.js):
  1. Validate JWT on handshake
  2. Join room: "tracking:{booking_id}"
  3. Spin up polling loop for this booking (every 5 seconds)
  4. Call provider adapter: getDriverLocation() / getCourierLocation()
  5. Normalize response to standard LocationUpdate
  6. Publish to Redis channel: "tracking:{booking_id}"
  7. Socket.io Redis adapter fans out to all subscribers in room
  8. Send to connected Android client

Stop polling when: order status = COMPLETED, CANCELLED, or FAILED
```

**LocationUpdate message format:**
```json
{
  "type": "LOCATION_UPDATE",
  "bookingId": "uuid",
  "provider": "KARWA",
  "actor": {
    "lat": 25.2854,
    "lng": 51.5310,
    "heading": 180,
    "speedKmh": 35
  },
  "etaMinutes": 4,
  "status": "EN_ROUTE",
  "timestamp": "2026-05-24T10:30:00Z"
}
```

**StatusUpdate message format:**
```json
{
  "type": "STATUS_UPDATE",
  "bookingId": "uuid",
  "status": "DRIVER_ASSIGNED",
  "message": "Your driver Mohammed is on the way",
  "driverDetails": {
    "name": "Mohammed A.",
    "phone": "+974XXXXXXXX",
    "rating": 4.8,
    "vehiclePlate": "QAR-1234",
    "vehicleModel": "Toyota Camry"
  }
}
```

## 6.2 — Redis Pub/Sub for Horizontal Scaling

```
Tracking worker → publish to Redis channel "tracking:{id}"
Socket.io server (any instance) → subscribed to all tracking channels
Socket.io Redis adapter → routes message to the correct connected socket
```

This allows the WebSocket server to be scaled horizontally without sticky sessions.

---

# PART 7 — PAYMENT FLOW

## 7.1 — Full Standard Payment Flow

```
Step 1: User selects provider and presses "Book" or "Place Order"

Step 2: Android calls POST /api/v1/payments/intent
  Body: {
    referenceId: "ride-booking-uuid",
    referenceType: "RIDE",
    amountQar: 45.00
  }

Step 3: Backend processes request
  a. Verify user has active subscription
  b. Calculate: platform_fee = 45.00 × 0.04 = 1.80
  c. total = 45.00 + 1.80 = 46.80
  d. Create transaction record: status = PENDING
  e. Call Tap Payments API: create charge for 46.80 QAR
  f. Return { chargeId, tapPaymentToken } to Android

Step 4: Android opens Tap goSell payment sheet
  User selects payment method: Google Pay / Card / KNET
  Payment is processed client-side via Tap SDK

Step 5: Tap Payments sends webhook to POST /api/v1/payments/webhook
  {
    "id": "chg_xxx",
    "status": "CAPTURED",
    "amount": 46.80,
    "currency": "QAR",
    ...
  }

Step 6: Webhook handler (HMAC signature verified)
  a. Find pending transaction by chargeId
  b. Update transaction status: CAPTURED
  c. Enqueue "place-order" job to BullMQ

Step 7: BullMQ worker executes
  a. Select available platform account for provider (round-robin, respect daily limit)
  b. Call provider adapter: createBooking() or createOrder()
  c. Store provider's booking ID in DB
  d. Update booking status: CONFIRMED
  e. Award loyalty points (1 pt per QAR)
  f. Send push notification: "Order Confirmed"
  g. Emit StatusUpdate via WebSocket

Step 8: If provider call fails → retry logic
```

## 7.2 — Retry & Automatic Refund Flow

```
Provider API fails (network error, account banned, scraper broke)
        ↓
BullMQ retry strategy:
  Attempt 1: immediate retry
  Attempt 2: 30 seconds delay
  Attempt 3: 2 minutes delay
        ↓
All 3 attempts failed:
  1. Mark transaction: status = REFUND_PENDING
  2. Mark booking/order: status = FAILED, failure_reason = last_error
  3. Call Tap Payments Refund API
  4. Mark transaction: status = REFUNDED, refunded_at = NOW()
  5. Create support_tickets record for admin review
  6. Send push notification to user:
     "We couldn't complete your order. A full refund of QAR 46.80 has been issued.
      It will appear on your card within 3–7 business days."
  7. Optional: credit in-app wallet with same amount for instant compensation
  8. Alert admin if failure rate > 5% in 1 hour (provider outage indicator)
```

---

# PART 8 — LOYALTY SYSTEM

## 8.1 — Earning Rules

| Trigger | Points Earned |
|---|---|
| Complete a ride | 1 pt per QAR spent (rounded down) |
| Complete a food order | 1 pt per QAR spent (rounded down) |
| First ever order (welcome bonus) | +100 pts |
| Refer a friend (they complete first order) | +200 pts |
| 5 completed orders in any rolling 7-day window | +250 pts streak bonus |
| Active subscriber monthly bonus | +50 pts |

## 8.2 — Tiers & Multipliers

| Tier | Cumulative Points | Earning Multiplier | Visual |
|---|---|---|---|
| Standard | 0 – 999 | 1× | Grey badge |
| Silver | 1,000 – 4,999 | 1.25× | Silver badge |
| Gold | 5,000 – 14,999 | 1.5× | Gold badge |
| Platinum | 15,000+ | 2× | Platinum badge |

Tier is recalculated on every loyalty ledger entry. Stored on `users.tier` for fast display.

## 8.3 — Redemption Rules

- 100 points = QAR 1.00 discount
- Minimum redemption: 500 points (= QAR 5)
- Maximum per transaction: 20% of order total
- Points expiry: 12 months after last account activity
- Expired points: batch job runs nightly, writes EXPIRED entries to ledger

---

# PART 9 — NOTIFICATION SYSTEM

## 9.1 — Notification Triggers & Priorities

| Event | Push | In-App | Android Priority |
|---|---|---|---|
| Ride confirmed | Yes | Yes | HIGH |
| Driver assigned | Yes | Yes | HIGH |
| Driver arriving (< 2 min) | Yes | Yes | MAX |
| Ride completed | Yes | Yes | DEFAULT |
| Order confirmed | Yes | Yes | HIGH |
| Kitchen preparing order | Yes | Yes | DEFAULT |
| Courier picked up order | Yes | Yes | HIGH |
| Courier arriving (< 5 min) | Yes | Yes | MAX |
| Order delivered | Yes | Yes | DEFAULT |
| Payment captured | Yes | Yes | HIGH |
| Payment failed | Yes | Yes | MAX |
| Refund issued | Yes | Yes | HIGH |
| Loyalty tier upgraded | Yes | Yes | DEFAULT |
| Weekly promotional offer | Yes (if opted in) | No | MIN |

## 9.2 — Implementation Flow

```
Event occurs in backend module
    ↓
Notification.send({ userId, type, title, body, data }) called
    ↓
Look up user's FCM tokens from fcm_tokens table
    ↓
Call Firebase Admin SDK: admin.messaging().sendMulticast()
    ↓
Log result to notifications table
    ↓
If token returns UNREGISTERED error: delete token from fcm_tokens
```

**Notification data payload** (used by Android to deep-link):
```json
{
  "type": "RIDE_CONFIRMED",
  "bookingId": "uuid",
  "deepLink": "yourapp://rides/uuid"
}
```

---

# PART 10 — ADMIN DASHBOARD

## 10.1 — Tech Stack
- **Framework:** Next.js 14 (App Router) + TypeScript
- **UI:** shadcn/ui + Tailwind CSS
- **Charts:** Recharts
- **Auth:** Separate admin credentials — email + password + TOTP 2FA (Google Authenticator)
- **Roles:** SUPER_ADMIN, OPERATIONS, SUPPORT, FINANCE

## 10.2 — Dashboard Sections

### Live Operations
- Map showing all active rides and food orders (Google Maps JS API)
- Real-time order/ride count per provider
- Provider health status indicators (green/red per provider)
- Live alert feed: payment failures, provider outages, refund triggers

### Order Management
- Table with filters: date range, provider, status, user
- Click any order to see full timeline of status changes
- Manual refund button (requires FINANCE role)
- Status override (for edge cases)
- Notes field for support context

### User Management
- Search by phone number or name
- View full order/ride history
- Suspend/unsuspend account with reason
- Manual loyalty point adjustment with audit note

### Finance
- Revenue dashboard: subscription revenue, transaction fee revenue, refunds issued
- GMV (Gross Merchandise Value) per provider
- Daily/weekly/monthly breakdown
- Export to CSV

### Provider Accounts
- Table of all platform_provider_accounts per provider
- Status: active, daily order count vs limit, last used, suspended
- Add new account button
- Mark account suspended / reactivate

### Provider Health
- Circuit breaker status per provider
- Failure count, last failure timestamp
- Manual override: force open/close circuit
- Scraper session health (last successful call per provider)

### Notifications
- Send broadcast push notification to all users or segment
- Schedule notification for future time
- View delivery stats

---

# PART 11 — ANALYTICS SYSTEM

## 11.1 — Key Metrics to Track

**Business:**
- GMV per day/week/month
- Subscription signups and churn
- Transaction fee revenue
- Refund rate per provider

**Product:**
- Ride: search → estimate → book → complete funnel conversion
- Food: browse → add to cart → checkout → complete funnel
- Average session duration
- Most searched locations (rides)
- Most ordered restaurants (food)
- Feature usage: saved addresses, loyalty redemption, Google Pay vs card

**Provider:**
- Success rate per provider (bookings completed / attempted)
- Average ETA accuracy (estimated vs actual)
- Average price variance (estimated vs final)
- Scraper uptime per provider

## 11.2 — Implementation

**PostHog** (open-source, self-hostable):
- Backend: emit events to PostHog on every significant action
- Android: PostHog Android SDK for client-side events
- Events: `ride_estimate_requested`, `ride_booked`, `ride_completed`, `food_order_placed`, `payment_captured`, `subscription_started`, etc.
- PostHog dashboard: funnels, cohorts, session replay (for UX debugging)

---

# PART 12 — MVP SCOPE

## What's IN the MVP

**Android App:**
- Phone number OTP authentication
- Ride section: enter pickup + destination (Google Places autocomplete)
- Compare 2 providers: Uber + Karwa
- Book directly in app
- Google Maps tracking screen (driver on map, ETA countdown)
- Google Pay + card payment via Tap Payments
- Push notifications (ride lifecycle)
- Saved addresses (up to 3)
- Ride history
- Subscription: QAR 5/week plan

**Backend:**
- Auth module (OTP via Unifonic/Twilio + JWT)
- User module (profile, addresses, payment methods)
- Ride module (UberAdapter + KarwaAdapter)
- Payment module (Tap Payments charge + webhook)
- WebSocket tracking (Socket.io + Redis)
- FCM push notifications
- BullMQ retry queue + auto-refund
- Subscription enforcement

**Admin Dashboard:**
- Live order list
- Manual refund trigger
- Provider health toggle
- Platform account management (add/suspend Karwa accounts)

## What's NOT in MVP (future phases)

- Food delivery section (entire vertical)
- BadrGo + Ryde adapters
- Loyalty point earning/redemption (show in UI, don't activate)
- Loyalty tiers
- Referral program
- Full analytics dashboard
- Restaurant search + Typesense
- Promo system

---

# PART 13 — PHASED DEVELOPMENT PLAN

## Phase 0: Foundation (Weeks 1–2)
**Goal:** Skeleton is running, deployed, CI/CD green

- Create monorepo: Turborepo with `apps/backend`, `apps/android`, `apps/admin`
- Backend: Fastify + TypeScript + Prisma init, connect to Supabase PostgreSQL
- Database: run initial schema migrations
- Redis: connect Upstash
- CI/CD: GitHub Actions → Railway (auto-deploy on push to `main`)
- Environments: `local`, `staging`, `production`
- Android: create new project, add Hilt, Compose navigation shell, placeholder screens

## Phase 1: Auth (Weeks 2–3)
**Goal:** User can register and log in with phone OTP

- Backend: OTP generation (random 6-digit), SMS sending via Unifonic (GCC-native) or Twilio
- Backend: OTP verify endpoint, JWT issue, refresh token rotation, logout
- Backend: Rate limiting: max 3 OTP requests per phone per hour; lockout after 3 wrong attempts
- Android: Phone entry screen, OTP input screen, token storage in EncryptedSharedPreferences
- Android: Retrofit interceptor adds Authorization header automatically

## Phase 2: User Profile (Weeks 3–4)
**Goal:** User can manage their profile, addresses, and payment methods

- Backend: User CRUD, address CRUD, payment method tokenization via Tap Payments
- Android: Profile screen, address list + add/edit with Google Maps picker
- Android: Tap goSell SDK integration (card form + Google Pay)
- Backend: Tap Payments webhook: charge status updates

## Phase 3: Subscription (Week 4)
**Goal:** Paywall in place; booking requires active subscription

- Backend: Subscription create + status check + auto-renewal BullMQ job
- Android: Subscription screen, plan selection, payment flow
- Backend: Middleware checks subscription before any booking endpoint

## Phase 4: Ride MVP — Uber Adapter (Weeks 4–7)
**Goal:** Can compare Uber prices and book a real Uber ride inside the app

- UberAdapter: OAuth 2.0 flow (user grants permission), getEstimate, createBooking, getBookingStatus, getDriverLocation
- Ride aggregator: fan-out to available providers, normalize responses, sort by cheapest/fastest/comfort
- Android: Ride home screen, pickup/destination input (Places autocomplete)
- Android: Provider comparison screen (price, ETA, vehicle type cards)
- Android: Booking confirmation + payment initiation
- Android: Live tracking screen (Google Maps + driver marker + ETA countdown)
- Backend: WebSocket tracking server (Socket.io)
- Backend: BullMQ retry queue + auto-refund logic
- Push notifications: ride status lifecycle

## Phase 5: Ride MVP — Karwa Scraper (Weeks 7–9)
**Goal:** Karwa rides bookable alongside Uber

- Intercept Karwa app API with mitmproxy, document all endpoints
- Build KarwaAdapter (session management, account pool, circuit breaker)
- Platform account management in DB + admin UI
- Test real Karwa bookings with test accounts
- Monitor scraper health

## Phase 6: Alpha Testing (Weeks 9–10)
**Goal:** Real users complete real rides

- Internal team test on real Qatar phones with real rides
- Fix edge cases (network drops, provider errors, timeout handling)
- Sentry error monitoring review
- Admin dashboard: manual refunds work end-to-end
- Performance review: p95 API response times

## Phase 7: Food Delivery — Talabat (Weeks 10–14)
**Goal:** Users can order food from Talabat

- Reverse-engineer Talabat app API
- Build TalabatAdapter (restaurant search, menu, order, tracking)
- Restaurant search with Typesense (index Talabat restaurant data)
- Android: Food home screen, category browse, restaurant cards
- Android: Restaurant detail + menu with Compose LazyColumn
- Android: Cart management (local Room DB + sync to backend)
- Android: Checkout + payment
- Android: Food tracking screen

## Phase 8: Remaining Food Providers (Weeks 14–18)
- Snoonu adapter
- Rafeeq adapter
- Cari adapter
- Multi-provider comparison for same restaurant (where applicable)

## Phase 9: Loyalty System (Weeks 18–20)
- Loyalty ledger + earning on every completed order
- Tier recalculation
- Redemption at checkout (up to 20% discount)
- Referral code system
- Android: Loyalty screen (tier badge, points balance, history, how-to-earn)
- Android: Referral share sheet

## Phase 10: Analytics + Optimization (Weeks 20–24)
- PostHog event integration across backend + Android
- Conversion funnel dashboards
- Admin analytics tab
- Load testing (k6 or Artillery)
- Database query optimization (add indexes based on slow query log)
- CDN caching for restaurant images

## Phase 11: Soft Launch + Public Launch
- Invite-only Qatar beta (50–200 users)
- Feedback collection, critical bug fixes
- Google Play Store listing (screenshots, description, privacy policy URL)
- Full public launch in Qatar

---

# PART 14 — SECURITY ARCHITECTURE

1. **Transport Security:** TLS 1.3 minimum. Android OkHttp uses certificate pinning (`CertificatePinner`) against your API domain. Prevents MITM.

2. **Authentication:**
   - Access tokens: JWT, 15-minute expiry
   - Refresh tokens: 30-day expiry, single-use with rotation, stored hashed in PostgreSQL
   - OTP: 6-digit numeric, bcrypt-hashed, 5-minute TTL, 3-attempt lockout (15-min cooldown), never stored in plain text

3. **Payment Security:**
   - PCI-DSS compliance achieved via Tap Payments tokenization — your backend never sees raw card numbers
   - Webhook HMAC-SHA256 signature verification (reject webhooks with invalid signatures)
   - All payment state transitions require server-side webhook confirmation (never trust client-side success callbacks)

4. **Secrets Management:**
   - All secrets (DB credentials, API keys, FCM credentials) in Doppler
   - Injected at runtime as environment variables
   - Zero secrets in code or `.env` files committed to git
   - `.gitignore` enforced

5. **Input Validation:**
   - Zod schema validation on every API route handler
   - Prisma uses parameterized queries — no SQL injection surface
   - Validate lat/lng ranges (must be within Qatar bounding box)

6. **Rate Limiting:**
   - `@fastify/rate-limit` plugin
   - OTP request: 3/hour per phone number
   - Booking: 10/hour per user
   - Price estimates: 30/minute per user (cached 90 seconds in Redis)

7. **Provider Credentials:**
   - Platform account passwords encrypted with AES-256-GCM before storing in `session_data`
   - Encryption key stored in Doppler, never in DB

8. **Audit Trail:**
   - Immutable `audit_log` table: every payment, refund, admin action, suspension recorded
   - Admin actions always log the admin's user ID and timestamp

9. **Fraud Detection:**
   - Velocity checks: > 3 orders/hour from same account → auto-flag for manual review
   - Geolocation anomaly: order placed from outside Qatar → flag (not block, but alert)
   - Duplicate transaction detection: same amount + same user within 30 seconds → reject

10. **Android Security:**
    - `EncryptedSharedPreferences` for all local token storage
    - ProGuard/R8 code obfuscation in release builds
    - No sensitive data written to Android logs in production builds
    - Deep links validated against allowlist (prevent intent hijacking)

---

# PART 15 — MONETIZATION ROADMAP

## Immediate
- **Subscription:** QAR 5/week or QAR 15/month (80% of revenue at launch)
- **Transaction fee:** 4% on every completed booking (20% of revenue at launch)

## Short-term (3–6 months)
- **Premium tier:** QAR 25/month — 2× loyalty multiplier + free delivery credits
- **Free tier → paywall funnel:** Let users compare prices for free; require subscription to book
- **In-app wallet:** Users top up QAR credit. Refunds go to wallet (instant). Drives stickiness.

## Medium-term (6–18 months)
- **Provider featured placement:** Providers pay to be ranked first in comparison results
- **Promotional campaigns:** Providers fund discounts distributed via your loyalty/promo system
- **B2B corporate plan:** Monthly invoice, company dashboard, expense categorization

## Long-term
- **White-label licensing:** Sell the platform (with scraper framework) to operators in Bahrain, Kuwait
- **Data insights:** Anonymized, aggregated demand heatmaps sold to providers for planning

---

# PART 16 — FUTURE EXPANSION OPPORTUNITIES

| Opportunity | Effort | Revenue Potential | Notes |
|---|---|---|---|
| iOS App | Medium | High | Qatar has high iPhone penetration; adds Apple Pay |
| Grocery delivery | Medium | High | Lulu Hypermarket, Carrefour Qatar — same scraper approach |
| Pharmacy delivery | Low-Medium | Medium | Woqod, Al Meera pharmacy delivery |
| Laundry / dry cleaning | Low | Medium | Several Qatar providers already have apps |
| Corporate B2B fleet | High | Very High | Reimbursement reports, central billing |
| GCC expansion | High | Very High | UAE (Careem), Saudi (Jahez), Kuwait |
| BNPL at checkout | High | High | Partner with Tabby or Tamara |
| Insurance upsell | Low | Medium | Ride insurance add-on at checkout |

---

# PART 17 — KNOWN RISKS REGISTER

| Risk | Severity | Probability | Mitigation Strategy |
|---|---|---|---|
| Provider bans platform accounts | Critical | High | Large rotating account pool; rapid replacement workflow; admin alert system |
| Provider app update breaks scraper | High | Very High | Automated scraper health monitoring; alert within 5 minutes of failure; dedicate engineering time weekly for scraper maintenance |
| Qatar legal action (cybercrime / ToS) | High | Medium | Legal consultation before launch; pivot to official APIs as priority; consider registering as a "price comparison service" not a booking agent |
| Tap Payments merchant account rejected | Medium | Low | Have PayTabs application ready as backup; ensure clean CR |
| Uber API access restricted | Medium | Low | Build Uber scraper as fallback adapter (same interface) |
| Users notice 4% surcharge, abandon | Medium | Medium | Strong value prop: loyalty points offset the fee; highlight time/comparison savings |
| Data breach exposing user phone numbers | Critical | Low | Encryption at rest; minimal PII collected; PDPL compliance; regular security audits |
| All providers simultaneously unavailable | Low | Low | Show clear error, never charge user, suggest opening provider app directly |
| Provider underdelivers (wrong address, etc.) | High | Medium | Platform takes responsibility (you placed the order); customer support escalation; insurance consideration |

---

# PART 18 — VERIFICATION & TESTING PLAN

## End-to-End Test Scenarios

1. **Auth flow:** Request OTP on Qatar number → receive SMS → enter OTP → receive JWT + refresh token → token is accepted on protected endpoint

2. **Subscription paywall:** Unsubscribed user tries to book → receives 403 with upgrade prompt → subscribes → can now book

3. **Ride estimate:** Send POST /rides/estimates with Doha coordinates → receive responses from both Uber and Karwa → prices are plausible QAR amounts → ETA is < 60 minutes

4. **Ride booking + payment:** Select Karwa, confirm booking → payment sheet appears → use Tap test card → webhook fires → booking status = CONFIRMED → WS message received

5. **Live tracking:** Connect WebSocket after booking → receive LocationUpdate every ~5 seconds → driver marker moves on map → ETA countdown updates

6. **Push notifications:** Complete a ride booking → receive FCM notification "Ride Confirmed" on device within 10 seconds

7. **Retry logic:** Simulate provider failure (mock adapter returns error) → confirm 3 retry attempts with correct delays → confirm auto-refund API called → confirm push notification sent

8. **Loyalty points:** Complete a QAR 50 ride → check loyalty_ledger → 50 points added → user.loyalty_points updated

9. **Admin refund:** Find order in admin dashboard → click Refund → confirm Tap Payments Refund API called → transaction status = REFUNDED

10. **Circuit breaker:** Mock provider to fail 10 consecutive times → confirm circuit_breaker_open = TRUE in provider_health → subsequent estimates skip that provider immediately → confirm recovery after 30 seconds

---

*Plan version 1.0 — 2026-05-24*
*Next step: Phase 0 — monorepo scaffolding + backend skeleton*
