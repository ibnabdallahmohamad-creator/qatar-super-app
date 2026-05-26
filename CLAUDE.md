# Qatar Super-App — CLAUDE.md

> **Last updated:** 2026-05-26
> **Stage:** Idea / Planning — Phase 0 not yet started
> **Plan version:** 1.0 (initial_plan_1.md — 2026-05-24)

---

## Project Overview

A production Android **super-app** for Qatar that aggregates:
- **Ride-hailing:** Uber, Karwa, BadrGo, Ryde
- **Food delivery:** Talabat, Snoonu, Rafeeq, Cari

Single app for price comparison, direct booking, and real-time tracking — without switching between provider apps.

---

## Confirmed Decisions (Do Not Re-litigate)

| Decision | Choice |
|---|---|
| Platform | Android only (for now) |
| Mobile wallet | Google Pay (Apple Pay is iOS-only — not applicable) |
| Provider integration | Official API for Uber only; reverse-engineered app API scraping for all others |
| Business model | QAR 5/week subscription + 4% transparent transaction fee |
| Architecture | Modular monolith for MVP (NOT microservices) |
| Booking model | Platform-owned proxy accounts at each provider |
| Hosting (MVP) | Railway.app + Supabase + Upstash Redis |
| Scale trigger | Migrate to AWS (ECS Fargate or EKS) at 10,000+ MAU or post-fundraising |

---

## Tech Stack

### Android App
| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose |
| Architecture | MVVM + Clean Architecture |
| DI | Hilt |
| Networking | Retrofit + OkHttp |
| Real-time | Ktor WebSocket Client |
| Maps | Google Maps SDK for Android |
| Images | Coil |
| Async/State | Kotlin Coroutines + StateFlow |
| Local DB | Room |
| Payments | Tap Payments goSell Android SDK |
| Push | Firebase Cloud Messaging (FCM) |
| Analytics | PostHog Android SDK |
| Crash Reporting | Firebase Crashlytics |

### Backend
| Layer | Technology |
|---|---|
| Runtime | Node.js 20 LTS + TypeScript |
| HTTP Framework | Fastify |
| ORM | Prisma |
| Auth | jsonwebtoken + bcrypt |
| Validation | Zod |
| Job Queue | BullMQ (Redis-backed) |
| WebSocket | Socket.io + Redis adapter |
| HTTP Client | Axios |
| Testing | Vitest + Supertest |

### Infrastructure (MVP)
| Layer | Technology |
|---|---|
| Backend Hosting | Railway.app or Render.com |
| Database | Supabase (managed PostgreSQL) |
| Redis | Upstash Redis |
| Search | Typesense Cloud or Algolia |
| File Storage | Cloudflare R2 |
| CDN | Cloudflare |
| Monitoring | Betterstack (Logtail + Uptime) |
| Error Tracking | Sentry |
| CI/CD | GitHub Actions → Railway (auto-deploy on push to `main`) |
| Secrets | Doppler |

### Payments
| Component | Technology |
|---|---|
| Primary Gateway | Tap Payments (Qatar-native, QCB-compliant) |
| Supported Methods | Credit/Debit cards, Google Pay, KNET, QPay |
| Android Integration | Tap Payments goSell SDK |
| Fraud Prevention | Tap built-in + custom velocity checks |
| Backup Gateway | PayTabs (if Tap onboarding fails) |

### Maps & Location
| Component | Technology |
|---|---|
| Maps SDK | Google Maps SDK for Android |
| ETA / Routing | Google Routes API |
| Address Autocomplete | Google Places API |
| Geocoding | Google Geocoding API |

### Admin Dashboard
| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) + TypeScript |
| UI | shadcn/ui + Tailwind CSS |
| Charts | Recharts |
| Auth | Email + password + TOTP 2FA |
| Hosting | Vercel (free tier) or same Railway project |

---

## System Architecture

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

---

## Provider Adapter Interfaces

Every provider implements the same interface regardless of official API vs. scraper. The system is completely isolated from the difference.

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
- OAuth 2.0 flow: user authenticates with Uber, grants your app permission
- Uber issues user-scoped tokens; backend calls API on their behalf
- Only fully compliant and safe integration

### Scraper Adapters (All Other Providers)
Methodology:
1. Use mitmproxy or Charles Proxy to intercept HTTPS traffic from provider's Android app
2. Map all relevant API endpoints: auth, price estimate, booking, tracking, order status
3. Replay API calls from backend using Axios
4. Maintain authenticated sessions using rotating platform-owned accounts
5. Build session refresh mechanism (auto-relogin when session expires)

Anti-detection:
- Rotate User-Agent headers to match real app versions
- Throttle requests to human-like rates
- Use separate IP pools per provider if possible
- Monitor for 401/403 → trigger session refresh immediately

---

## Platform Account Proxy (Booking Flow)

```
User pays platform (QAR total including 4% fee)
        ↓
Platform backend selects available platform account for chosen provider
        ↓
Platform places order via provider's API using platform account credentials
        ↓
Provider delivers to user's address
        ↓
Platform receives order/tracking updates via polling
        ↓
Platform streams tracking to user's Android app via WebSocket
```

**Account pool management:**
- Rotate after 10 orders per account per day
- Suspension detection: if 403/blocked → mark inactive, alert admin
- Recovery: auto-rotate to next available account
- Replenishment: admin dashboard to add new accounts

---

## Circuit Breaker Pattern

Every provider adapter wraps external calls in a circuit breaker (state stored in Redis):

```
CLOSED (normal): All calls pass through. Failure rate > 50% in 60s → OPEN
OPEN (failing): All calls rejected. Return cached data or mark as "unavailable". After 30s → HALF-OPEN
HALF-OPEN (testing): Allow one test call. Success → CLOSED. Failure → OPEN
```

---

## Business Model

| Tier | Price | Features |
|---|---|---|
| Free | QAR 0 | Price comparison only (acquisition funnel) |
| Standard | QAR 5/week or QAR 15/month | Full in-app booking |
| Premium | QAR 25/month | 2× loyalty multiplier, priority support, free delivery credits |

**Unit economics example:** User placing 3 orders/week at avg QAR 60: QAR 5 sub + QAR 7.20 fees = QAR 12.20/week total cost.

---

## API Endpoint Map

```
Base URL: https://api.yourapp.qa/api/v1/

POST   /auth/request-otp
POST   /auth/verify-otp
POST   /auth/refresh
POST   /auth/logout

GET    /users/me
PATCH  /users/me
GET/POST/PATCH/DELETE /users/me/addresses
GET/POST/DELETE /users/me/payment-methods

GET    /subscriptions/status
POST   /subscriptions/subscribe
POST   /subscriptions/cancel

POST   /rides/estimates
POST   /rides/book
GET    /rides/:id
POST   /rides/:id/cancel
GET    /rides/:id/track
GET    /rides/history

GET    /food/restaurants
GET    /food/restaurants/:id
GET    /food/restaurants/:id/menu
POST   /food/estimates
POST   /food/orders
GET    /food/orders/:id
POST   /food/orders/:id/cancel
GET    /food/orders/:id/track
GET    /food/orders/history

POST   /payments/intent
POST   /payments/webhook

GET    /loyalty/balance
GET    /loyalty/history
GET    /loyalty/tiers

GET/POST /notifications
POST   /notifications/mark-read/:id
POST   /notifications/fcm-token

Admin: https://admin.yourapp.qa/admin/v1/
  GET    /dashboard/live
  GET/POST /orders, /users, /providers/health, /platform-accounts
```

**Standard response envelope:**
```json
{ "success": true, "data": { ... }, "meta": { "page": 1, "totalPages": 5 } }
{ "success": false, "error": { "code": "PROVIDER_UNAVAILABLE", "message": "..." } }
```

---

## Real-Time Tracking (WebSocket)

```
WebSocket: wss://api.yourapp.qa/ws?token=<JWT>&booking_id=<id>&type=RIDE

Flow:
1. Validate JWT on handshake
2. Join room: "tracking:{booking_id}"
3. Poll provider adapter every 5 seconds: getDriverLocation() / getCourierLocation()
4. Normalize to standard LocationUpdate
5. Publish to Redis channel: "tracking:{booking_id}"
6. Socket.io Redis adapter fans out to all subscribers
7. Send to connected Android client
```

LocationUpdate format:
```json
{
  "type": "LOCATION_UPDATE",
  "bookingId": "uuid",
  "provider": "KARWA",
  "actor": { "lat": 25.2854, "lng": 51.5310, "heading": 180, "speedKmh": 35 },
  "etaMinutes": 4,
  "status": "EN_ROUTE",
  "timestamp": "2026-05-24T10:30:00Z"
}
```

---

## Payment Flow

```
1. User presses "Book"
2. Android calls POST /payments/intent
3. Backend: verify subscription → calculate fee (4%) → create PENDING transaction → call Tap → return chargeId
4. Android opens Tap goSell payment sheet (Google Pay / Card / KNET)
5. Tap sends webhook to POST /payments/webhook (HMAC-verified)
6. Webhook: update transaction CAPTURED → enqueue "place-order" BullMQ job
7. Worker: select platform account → call provider adapter → store provider booking ID → update status CONFIRMED → award loyalty points → send push notification → emit StatusUpdate via WebSocket
8. On failure: retry 3 times (0s, 30s, 2m) → auto-refund → push notification to user
```

---

## Loyalty System

### Earning Rules
| Trigger | Points |
|---|---|
| Complete ride or food order | 1 pt per QAR spent |
| First ever order (welcome bonus) | +100 pts |
| Refer a friend (they complete first order) | +200 pts |
| 5 orders in any rolling 7-day window | +250 pts streak bonus |
| Active subscriber monthly bonus | +50 pts |

### Tiers
| Tier | Cumulative Points | Multiplier |
|---|---|---|
| Standard | 0–999 | 1× |
| Silver | 1,000–4,999 | 1.25× |
| Gold | 5,000–14,999 | 1.5× |
| Platinum | 15,000+ | 2× |

### Redemption
- 100 points = QAR 1.00 discount
- Minimum redemption: 500 pts (= QAR 5)
- Maximum per transaction: 20% of order total
- Points expiry: 12 months after last account activity

---

## Database Schema (Key Tables)

- `users` — phone_number, full_name, email, loyalty_points, tier, is_verified, is_suspended
- `otp_sessions` — phone_number, otp_hash (bcrypt), attempts, expires_at
- `refresh_tokens` — user_id, token_hash, device_id, expires_at, revoked_at
- `user_addresses` — user_id, label, address_line, latitude, longitude, is_default
- `payment_methods` — user_id, gateway_token (Tap), card_last_four, is_google_pay, is_knet
- `subscriptions` — user_id, plan, status, current_period_start, current_period_end
- `ride_bookings` — user_id, provider, provider_booking_id, platform_account_id, status, pickup/destination coords, driver details, fares
- `food_orders` — user_id, provider, provider_order_id, platform_account_id, restaurant, status, delivery_address_id, totals
- `food_order_items` — order_id, item_id, item_name, quantity, unit_price, customizations
- `transactions` — user_id, reference_id, reference_type, gateway, gateway_transaction_id, amount, status
- `order_retry_jobs` — reference_id, provider, attempt_count, max_attempts, status, next_retry_at
- `loyalty_ledger` — user_id, event_type, points, balance_after, reference_id, expires_at
- `referral_codes` — user_id, code, used_by, used_at
- `notifications` — user_id, type, title, body, data, fcm_msg_id, read_at
- `fcm_tokens` — user_id, token, device_id, last_seen
- `platform_provider_accounts` — provider, email, phone_number, session_data (encrypted), is_active, orders_today, daily_limit
- `provider_health` — provider, is_available, circuit_breaker_open, circuit_open_until, failure_count

---

## Security Architecture

1. **Transport:** TLS 1.3 minimum. Android OkHttp uses certificate pinning against API domain.
2. **Auth:** JWT 15-min expiry; refresh tokens 30-day, single-use, stored hashed; OTP bcrypt-hashed, 5-min TTL, 3-attempt lockout.
3. **Payments:** PCI-DSS via Tap tokenization (backend never sees raw card numbers). Webhook HMAC-SHA256 verification.
4. **Secrets:** All in Doppler, injected as env vars at runtime. Zero secrets in code or `.env` in git.
5. **Input Validation:** Zod on every route; Prisma parameterized queries; lat/lng validated to Qatar bounding box.
6. **Rate Limiting:** OTP: 3/hour per phone. Booking: 10/hour per user. Estimates: 30/min per user (Redis-cached 90s).
7. **Provider Credentials:** Platform account passwords AES-256-GCM encrypted in DB; key in Doppler.
8. **Audit Trail:** Immutable `audit_log` table for every payment, refund, and admin action.
9. **Fraud Detection:** >3 orders/hour → flag; order from outside Qatar → flag; duplicate transaction within 30s → reject.
10. **Android:** EncryptedSharedPreferences for tokens; ProGuard/R8 in release builds; no sensitive data in production logs.

---

## MVP Scope (Phase 4 end-state)

**In Android MVP:**
- Phone number OTP authentication
- Ride section: pickup + destination (Google Places autocomplete)
- Compare Uber + Karwa
- Book directly in app
- Google Maps tracking screen (driver on map, ETA countdown)
- Google Pay + card payment via Tap Payments
- Push notifications (ride lifecycle)
- Saved addresses (up to 3)
- Ride history
- QAR 5/week subscription

**Not in MVP (future phases):**
- Food delivery vertical
- BadrGo + Ryde adapters
- Loyalty point earning/redemption
- Referral program
- Full analytics dashboard
- Restaurant search + Typesense
- Promo system

---

## Phased Development Plan

| Phase | Weeks | Goal |
|---|---|---|
| 0 | 1–2 | Monorepo skeleton, CI/CD, DB connected, deploy green |
| 1 | 2–3 | Auth: OTP login with SMS, JWT, refresh tokens |
| 2 | 3–4 | User profile: addresses, payment methods, Tap tokenization |
| 3 | 4 | Subscription paywall |
| 4 | 4–7 | Ride MVP — Uber adapter, comparison UI, live tracking, BullMQ queue |
| 5 | 7–9 | Ride MVP — Karwa scraper adapter |
| 6 | 9–10 | Alpha testing with real Qatar rides |
| 7 | 10–14 | Food vertical — Talabat adapter + restaurant search |
| 8 | 14–18 | Remaining food providers (Snoonu, Rafeeq, Cari) |
| 9 | 18–20 | Loyalty system + referral program |
| 10 | 20–24 | Analytics + PostHog + load testing + DB optimization |
| 11 | 24+ | Invite-only beta → Google Play soft launch → public launch |

**Next step:** Phase 0 — monorepo scaffolding + backend skeleton

---

## Monorepo Structure (Phase 0 target)

```
/ (Turborepo root)
├── apps/
│   ├── backend/       # Node.js/TypeScript + Fastify modular monolith
│   ├── android/       # Kotlin + Jetpack Compose Android app
│   └── admin/         # Next.js 14 admin dashboard
├── packages/
│   └── types/         # Shared TypeScript types (if needed)
├── turbo.json
├── package.json
└── CLAUDE.md
```

---

## Known Risks Register

| Risk | Severity | Probability | Mitigation |
|---|---|---|---|
| Provider bans platform accounts | Critical | High | Large rotating account pool; rapid replacement; admin alerts |
| Provider app update breaks scraper | High | Very High | Automated health monitoring; 5-min failure alert; weekly maintenance time |
| Qatar legal action (Cybercrime Law / ToS) | High | Medium | Legal consultation before launch; pursue official APIs in parallel; register as "price comparison service" |
| Tap Payments merchant account rejected | Medium | Low | PayTabs application ready as backup |
| Uber API access restricted | Medium | Low | Build Uber scraper fallback adapter |
| Users abandon due to 4% surcharge | Medium | Medium | Loyalty points offset fee; strong value prop on time/comparison |
| Data breach exposing user phone numbers | Critical | Low | Encryption at rest; minimal PII; PDPL compliance; security audits |

---

## Claude Code Instructions

- **Always follow confirmed architecture decisions above.** Do not suggest microservices, Apple Pay, or hidden fees.
- **All code must use the confirmed tech stack.** No substitutions without explicit user approval.
- **Provider adapter pattern is mandatory.** Every provider (API or scraper) implements the same interface. The rest of the system never knows the difference.
- **After every successful codebase change:** update this CLAUDE.md with what changed and push to GitHub.
- **Modular monolith structure:** Modules communicate via direct TypeScript function calls, not HTTP.
- **Security first:** Never expose raw card data, never store secrets in code, always validate at boundaries.
- **MVP discipline:** Do not implement Phase 7+ features during Phase 0–6 work.
