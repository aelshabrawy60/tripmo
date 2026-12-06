# Tripmo (Rehla Now)

> A full-stack, bilingual (**English / Arabic**) multi-tenant travel and tour booking marketplace built with **Next.js 15**, **React 19**, **Tailwind CSS v4**, and **Supabase** — powering traveler bookings, host operations, affiliate marketing, and platform administration.

[![Next.js](https://img.shields.io/badge/Next.js-15.4-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149eca?logo=react)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38bdf8?logo=tailwindcss)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%26_Storage-3ecf8e?logo=supabase)](https://supabase.com/)
[![Kashier](https://img.shields.io/badge/Payments-Kashier_v3-5c2d91)](https://kashier.io/)

---

## Table of Contents

- [Overview](#overview)
- [Core Architecture & Portals](#core-architecture--portals)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Business Logic & Engines](#business-logic--engines)
- [API Endpoints Overview](#api-endpoints-overview)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [Background Jobs & Webhooks](#background-jobs--webhooks)
- [Security & Configuration Notes](#security--configuration-notes)

---

## Overview

**Tripmo** (branded publicly as **Rehla Now / رحلة ناو**) is an end-to-end tourism marketplace tailored for curated trips and excursions across Egypt (Cairo, Luxor, Aswan, Sharm El Sheikh, and more).

It unites four distinct user journeys inside a single Next.js App Router codebase routed via **subdomain-aware middleware**:

1. **Public Marketplace (`rehlanow.com`)**: Bilingual (`en` / `ar`) discovery, trip search, multi-currency pricing (`EGP`, `USD`, `GBP`), dynamic availability & booking, online/manual deposits, and traveler self-service cancellations/ratings.
2. **Host Dashboard (`host.*` / `/dashboard`)**: Tour operator portal with onboarding, a 7-step trip creation wizard, booking & client management, payment gateway configuration, coupon activation, and automated balance withdrawals.
3. **Affiliate Portal (`affiliate.*` / `/affiliate`)**: Partner acquisition portal with referral link generation, 15-day cookie attribution, booking tracking, and commission payouts.
4. **Admin Console (`admin.*` / `/admin`)**: Role-based back office (`owner`, `accountant`) for trip moderation, host & affiliate management, refunds, payouts, revenue analytics, and Google Sheets catalog export.

---

## Core Architecture & Portals

```mermaid
flowchart TD
    Req["Incoming HTTP Request"] --> MW["src/middleware.js (Subdomain + Locale + Currency)"]

    MW -->|"Main domain / www"| Public["Storefront (/[locale]/*)<br/>Trips, Booking, Blog, Host Profiles"]
    MW -->|"host.* subdomain"| Host["Host Dashboard (/dashboard/*)<br/>Trips Wizard, Bookings, Balance, Payouts"]
    MW -->|"affiliate.* subdomain"| Aff["Affiliate Portal (/affiliate/*)<br/>Referral Links, Earnings, Withdrawals"]
    MW -->|"admin.* subdomain"| Admin["Admin Panel (/admin/*)<br/>Moderation, Revenue, Refunds, Payouts"]

    Public --> API["Next.js Route Handlers (/api/*)"]
    Host --> API
    Aff --> API
    Admin --> API

    API --> Supa[("Supabase<br/>PostgreSQL + RPC + Storage + Auth")]
    API --> Kashier["Kashier API<br/>Sessions, Refunds, Payouts & Webhooks"]
    API --> Notif["NotificationService<br/>WhatsApp (Bird / ZixFlow) & Email (Brevo)"]
    API --> Analytics["Meta CAPI & Google Sheets"]
```

### Subdomain & Locale Routing (`src/middleware.js`)

| Host / Subdomain | Rewrite / Redirect Behavior | Primary Audience |
| :--- | :--- | :--- |
| `www` / root domain | Auto-detects `preferred-locale` cookie or `Accept-Language` (`en` / `ar`) and routes under `/{locale}/...`; initializes `currency` cookie (`EGP`, `GBP`, or `USD`) from GeoIP headers | Travelers & SEO visitors |
| `host.<domain>` | Rewrites `/` to `/dashboard/home` and serves `/dashboard/*` | Tour Hosts / Operators |
| `affiliate.<domain>` | Rewrites `/` and subpaths to `/affiliate/*` | Affiliate Partners |
| `admin.<domain>` | Rewrites `/` and subpaths to `/admin/*` (blocks `/admin/*` on non-admin subdomains) | Platform Admins |

---

## Key Features

### Traveler Storefront (`/[locale]`)
- **Bilingual & RTL/LTR Support**: Full Arabic (`ar`, `Tajawal` font, RTL) and English (`en`, `Roboto` font, LTR) experience with automatic trip content translation (`translateTrip`).
- **Multi-Currency Pricing**: Geo-detected default currency (`EGP`, `USD`, `GBP`) with live exchange rate conversion (`src/utils/currency/exhangeRates.js`) and client-side switcher.
- **Discovery & SEO**: Trending destinations & trips with ISR caching (`revalidate = 21600`), city/location filtering, similar trips recommendations (`get_similar_trips_optimized` RPC), a dedicated `/egypt-tours` landing page, 7 Egypt travel blog articles (`/blog/*`), and a dynamic `/sitemap.xml`.
- **Smart Booking Flow**: Real-time seat availability check, adult/child/infant traveler counts, time-slot selection, interactive Leaflet maps for meeting/pickup points, Kashier online checkout, and `/manual_payment/[id]` fallback.
- **OTP Authentication & Self-Service**: Phone verification via 6-digit OTP (`MessageBird/Bird` + JWT), booking lookup (`/booking`), policy-aware cancellation with automated refund/fee handling, and post-trip rating submission.

### Host Dashboard (`/dashboard`)
- **Onboarding & Storefront**: Guided onboarding flow and public host profile/white-label template support (`/host/[id]`, `src/components/Templates`).
- **7-Step Trip Creation Wizard**: Basic info, departure/destination cities, Leaflet-powered meeting point or pickup setup, availability schedules (`fixed`, `daily`, `weekly`, start times), tiered pricing & cancellation policies, multi-image Supabase Storage upload, and review.
- **Bookings & Operations**: View active/canceled bookings, add/edit manual bookings, manage trip visibility, and configure team/client records.
- **Financials & Payouts**: Real-time total vs. withdrawable balance tracking, coupon activation for commission discounts, payout method management (bank, card, wallet, instant wallet), and automated withdrawal requests.

### Affiliate Program (`/affiliate`)
- **Self-Serve Registration**: Instant referral code generation and welcome email via Brevo (`AffiliateWelcomeEmailTemplate`).
- **Attribution Tracking**: `AffiliateTracker` captures `?ref=<code>` into a 15-day `affiliate_ref` cookie and links confirmed deposits to affiliate commissions.
- **Partner Dashboard**: Shareable trip referral links, booking conversion logs, balance breakdown, and withdrawal management.

### Admin Control Center (`/admin`)
- **Role-Based Access Control**: Enforced via `requireAdmin` and `src/utils/middleware/AdminRoles.js` (`owner` vs. `accountant`).
- **Moderation & Catalog**: Approve/block trips (`POST /api/admin/trips/block`), create trips on behalf of hosts, manage hosts & affiliates, and export trip catalogs directly to Google Sheets (`/api/admin/trips/extract`).
- **Financial Operations**: Revenue summary analytics (`calculate_revenue_summary` RPC), refund logs, and withdrawal confirmation workflows.

---

## Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Framework & UI** | Next.js 15.4 (App Router), React 19, Tailwind CSS v4, Framer Motion, Lucide React, Heroicons |
| **Database & Auth** | Supabase (`@supabase/supabase-js`, `@supabase/ssr`), PostgreSQL RPCs, Supabase Storage, JWT (`jsonwebtoken`) |
| **Payments** | Kashier Payment Gateway v3/v2 (Sessions, HMAC-SHA256 verification, Refunds, Single Transfers) |
| **Messaging & Verification** | Bird / MessageBird (WhatsApp templates & Phone OTP), ZixFlow (WhatsApp), Brevo (Transactional Email) |
| **Maps & Search** | Leaflet, React-Leaflet, Fuse.js, `franc` language detection, `slugify` / `slugify-arabic` |
| **Analytics & Integrations** | Meta Pixel & Conversions API (`metaCapi.js`), Google Analytics / Ads, Microsoft Clarity, Google Sheets API (`googleapis`), `next-sitemap` |

---

## Project Structure

```text
tripmo-master/
├── messages/                    # Static localization strings (en.json, locales.js)
├── public/                      # Static assets, payment icons, blog imagery, robots.txt
├── src/
│   ├── middleware.js            # Subdomain routing, locale detection, currency cookie
│   ├── app/
│   │   ├── (auth)/auth/confirm/ # Supabase auth confirmation callback
│   │   ├── [locale]/            # Bilingual public storefront, trips, booking, blog, host pages
│   │   ├── admin/               # Admin dashboard pages
│   │   ├── affiliate/           # Affiliate portal pages
│   │   ├── dashboard/           # Host dashboard pages
│   │   ├── api/
│   │   │   ├── admin/           # Admin endpoints (trips, extract, hosts, bookings, revenue, withdraws, refunds)
│   │   │   ├── affiliate/       # Affiliate endpoints (auth, trips, bookings, balance, withdraw)
│   │   │   ├── client/          # Client endpoints (OTP auth, trips, bookings, refund check, ratings, confirm)
│   │   │   ├── dashboard/       # Host endpoints (trips, bookings, balance, coupon, gates, withdraw, cron checks)
│   │   │   ├── notifications/   # Post-trip WhatsApp rating dispatcher
│   │   │   ├── outbox/          # Idempotent payout outbox processor
│   │   │   ├── storage/         # Supabase Storage upload & delete APIs
│   │   │   ├── webhook/         # Kashier deposit & payout webhooks
│   │   │   └── sitemap.xml/     # Dynamic multilingual XML sitemap
│   │   ├── manual_payment/[id]/ # Manual deposit confirmation flow
│   │   ├── signin/ & signup/    # Host authentication routes
│   │   └── host_landing/        # Host acquisition landing page
│   ├── components/              # Modular UI (Admin, Affiliate, Bookings, Trips wizard, Payments, Templates, website)
│   ├── context/                 # Auth contexts (AuthContext, AdminAuthContext, AffiliateAuthContext)
│   ├── lib/                     # Auth wrappers, Supabase client, MessageBird Verify, Meta CAPI
│   └── utils/
│       ├── booking_engine/      # Pricing tiers, availability, seat capacity, cancellation deadlines
│       ├── trips_engine/        # Trip discovery queries & weighted popularity scoring
│       ├── payments/            # Kashier redirect flow, commission math, deposit/refund helpers
│       ├── notifications/       # ChannelDispatcher + WhatsApp (Bird, ZixFlow) & Email (Brevo) channels
│       ├── middleware/          # API guards (requireAdmin, requireAffiliate, requireClient, AdminRoles)
│       ├── currency/            # ExchangeRate-API fetcher & price formatting
│       ├── translation/         # Language detection & automatic trip translation
│       ├── supabase/            # Browser, server, middleware, and service-role Supabase clients
│       └── withdraw/            # Atomic RPC withdrawal orchestration (host & affiliate)
├── multi-step_transactions.txt  # Transactional flow notes (booking, cancellation, withdrawal)
├── next.config.mjs              # Remote image patterns & /sitemap.xml rewrite
└── package.json
```

---

## Business Logic & Engines

### 1. Booking & Dynamic Pricing (`src/utils/booking_engine/`)
- **Availability Modes**: Supports `fixed` (single date), `daily` (date range), and `weekly` (selected weekdays within a date range), plus optional multiple `start_times` per day.
- **Dynamic Pricing**: Computes base adult/child/infant pricing with optional **day-of-week** percentage multipliers (`PricePerWeeklyDays`) and **group-size** percentage tiers (`PricePerPersons`), then calculates the required `AdvancePaymentPercentage` deposit.
- **Safe Cancellations**: Canceling a refundable booking triggers an automated Kashier refund (falling back to a manual refund record if the gateway call fails), or restores the booking if both fail.

### 2. Commissions, Coupons & Escrow Release (`src/utils/payments/helpers.js`)
- **Platform Commission** (calculated on `total_price`):
  - `< 2,000 EGP`: **20%**
  - `2,000 – 8,000 EGP`: **15%**
  - `> 8,000 EGP`: **10%**
  - *Active host coupons reduce the platform commission rate proportionally.*
- **Affiliate Commission**:
  - `< 2,000 EGP`: **8%**
  - `2,000 – 8,000 EGP`: **6%**
  - `> 8,000 EGP`: **4%**
- **Release Window**: Confirmed deposits remain locked until `release_date` (typically 1 day after the trip date, or a minimum 3-day / cancellation-deadline hold for aggressive release rules) before becoming withdrawable.

### 3. Trip Ranking Score (`src/utils/trips_engine/trips_scoring.js`)
Trips are ranked using a composite score recalculated on confirmed bookings and new reviews:

$$\text{Score} = 0.4 \cdot \text{BayesianRating} + 0.2 \cdot \text{BookingFrequency} + 0.2 \cdot \text{Freshness} + 0.1 \cdot \text{Availability} + 0.1 \cdot \text{PriceValue}$$

### 4. Atomic Payouts via Transactional Outbox (`src/utils/withdraw/` & `/api/outbox/payouts`)
Host and affiliate withdrawals invoke Supabase RPC functions (`host_withdraw` / `affiliate_withdraw`) that atomically record the withdrawal, mark deposits as withdrawn, and enqueue a `payout_request` event in the `outbox` table using a UUID `outbox_id` as an idempotency key for Kashier transfers.

---

## API Endpoints Overview

| Group | Key Endpoints | Auth |
| :--- | :--- | :--- |
| **Client** | `/api/client/auth/*` (OTP & JWT), `/api/client/trips`, `/api/client/bookings` (`GET`/`POST`/`DELETE`), `/api/client/bookings/refund`, `/api/client/ratings`, `/api/client/payments/confirm`, `/api/client/host` | Public / `requireClient` |
| **Host Dashboard** | `/api/dashboard/trips` & `/visibility`, `/api/dashboard/bookings`, `/api/dashboard/balance`, `/api/dashboard/coupon`, `/api/dashboard/payments/gates`, `/api/dashboard/withdraw` & `/methods`, `/api/dashboard/profile`, `/api/dashboard/users`, `/api/dashboard/onboarding` | Supabase Auth (`withAuth`) |
| **Affiliate** | `/api/affiliate/signin`, `/api/affiliate/verify`, `/api/affiliate/trips`, `/api/affiliate/bookings`, `/api/affiliate/balance`, `/api/affiliate/withdraw` & `/methods` | `requireAffiliate` |
| **Admin** | `/api/admin/signin`, `/api/admin/verify`, `/api/admin/trips` & `/block` & `/extract`, `/api/admin/hosts`, `/api/admin/affiliates`, `/api/admin/bookings`, `/api/admin/refunds`, `/api/admin/withdraws` & `/confirm`, `/api/admin/revenue` | `requireAdmin(section)` |
| **Webhooks & Jobs** | `/api/webhook/deposits`, `/api/webhook/payouts`, `/api/outbox/payouts`, `/api/notifications/ratings`, `/api/dashboard/payments/checkPendingDeposits`, `/api/dashboard/payments/checkWithdrawableStatus` | Kashier HMAC / Cron |
| **Utilities** | `/api/cities`, `/api/storage/upload`, `/api/storage/remove`, `/api/sitemap.xml` | Public / Service |

---

## Environment Variables

Create a `.env.local` file in the project root with the following variables:

```env
# Site
NEXT_PUBLIC_SITE_URL=https://www.rehlanow.com

# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# Authentication (Client, Affiliate, Admin JWTs)
JWT_SECRET=your_strong_jwt_secret

# Kashier Payment Gateway
KASHIER_MERCHANT_ID=your_merchant_id
KASHIER_PAYMENT_KEY=your_live_payment_api_key
KASHIER_SECRET_KEY=your_live_secret_key
KASHIER_PAYMENT_KEY_TEST=your_test_payment_api_key
KASHIER_SECRET_KEY_TEST=your_test_secret_key

# Meta Conversions API (Optional - Marketing Attribution)
META_PIXEL_ID=your_meta_pixel_id
META_ACCESS_TOKEN=your_meta_capi_access_token
META_TEST_EVENT_CODE=optional_test_event_code
```

---

## Getting Started

### Prerequisites
- **Node.js** 18.18+ (or 20+ recommended for Next.js 15 & React 19)
- **npm** (or `yarn` / `pnpm` / `bun`)
- A configured **Supabase** project with the required tables (`trips`, `bookings`, `deposits`, `refunds`, `withdraws`, `withdraw_methodes`, `outbox`, `clients`, `profiles`, `Group`, `affiliates`, `admins`, `cities`, `categories`, `coupons`, `ratings`, `payment_gates`, `websites`) and RPC functions (`host_withdraw`, `affiliate_withdraw`, `calculate_revenue_summary`, `get_similar_trips_optimized`).

### Installation & Local Development

1. **Clone the repository and install dependencies:**
   ```bash
   git clone <repository-url>
   cd tripmo-master
   npm install
   ```

2. **Configure environment variables:**
   Create `.env.local` using the template in [Environment Variables](#environment-variables).

3. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

   > **Tip for testing subdomains locally:** Map `admin.localhost`, `host.localhost`, and `affiliate.localhost` to `127.0.0.1` in your OS hosts file (or test the underlying `/admin`, `/dashboard/home`, and `/affiliate` routes directly when running on bare `localhost`).

4. **Build for production:**
   ```bash
   npm run build
   npm run start
   ```
   > Note: `package.json` runs `next-sitemap` automatically via the `postbuild` script.

### Available Scripts

| Script | Description |
| :--- | :--- |
| `npm run dev` | Starts the Next.js development server |
| `npm run build` | Builds the production bundle and triggers `postbuild` (`next-sitemap`) |
| `npm run start` | Starts the production Next.js server |
| `npm run lint` | Runs ESLint via `next lint` |

---

## Background Jobs & Webhooks

To run all automated flows in production, configure:

1. **Kashier Webhooks**:
   - Deposit webhook: `POST /api/webhook/deposits` (verifies `x-kashier-signature`, confirms deposit & booking, sends WhatsApp confirmation, fires Meta `Purchase` CAPI event, and updates trip score).
   - Payout webhook: `POST /api/webhook/payouts` (verifies `x-kashier-signature` for transfer lifecycle events).
2. **Scheduled Cron Endpoints** (e.g., via Vercel Cron or external scheduler):
   - `GET /api/outbox/payouts` — Processes pending `payout_request` events in the `outbox` table via Kashier transfers.
   - `GET /api/dashboard/payments/checkPendingDeposits` — Reconciles pending deposits older than 10 minutes and cleans up abandoned bookings.
   - `GET /api/dashboard/payments/checkWithdrawableStatus` — Marks matured deposits as withdrawable (`aval`).
   - `GET /api/notifications/ratings` — Sends post-trip WhatsApp rating invitations for trips completed within the last 5 days.

---

## Security & Configuration Notes

- **Externalize Service Credentials**: Several integration files (including `BrevoEmailChannel.js`, `ZixFlowWhatsAppChannel.js`, `MessageBirdWhatsAppChannel.js`, `src/lib/messagebird.js`, `src/utils/currency/exhangeRates.js`, `src/utils/payments/kashier.js` webhook URLs, and `src/app/api/admin/trips/extract/route.js` Google Service Account keys) currently contain hardcoded fallback keys, IDs, or URLs. Move these into environment variables and rotate any exposed credentials before deploying publicly.
- **Protect Cron & Internal Endpoints**: Add authorization headers (e.g., a `CRON_SECRET` check) to `/api/outbox/payouts`, `/api/notifications/ratings`, `/api/dashboard/payments/checkPendingDeposits`, and `/api/dashboard/payments/checkWithdrawableStatus` before exposing them in production.
- **Password Hashing**: `admin_auth.js` and `affiliate_auth.js` currently compare plaintext passwords against Supabase; migrating to a salted hash (e.g., `bcrypt` / `argon2`) is recommended.
