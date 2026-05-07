# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SellerMind is a SaaS platform for Amazon sellers in Brazil — a multi-tenant dashboard covering order management, financial reporting (DRE), product/stock management, ads analytics, and billing. It integrates with Amazon SP-API, Amazon Ads API, Resend (email), and Asaas/Eduzz (payments).

## Commands

```bash
pnpm install              # Install dependencies
pnpm dev                  # Dev server with Turbopack
pnpm build                # Production build (standalone output for Docker)
pnpm start                # Start production server
pnpm lint                 # ESLint (next/core-web-vitals)
pnpm lint:fix             # ESLint auto-fix
pnpm test                 # Run all tests (vitest)
pnpm test:watch           # Watch mode
npx vitest run tests/unit/pure-functions.test.ts   # Single test file
npx vitest run -t "test name"                      # Single test by name
docker compose up -d      # Local infrastructure (MongoDB + Redis)
```

Tests use `mongodb-memory-server` — no external DB needed. Test timeout is 30s.

## Architecture

**Stack:** Next.js 15 (App Router, Turbopack) · React 19 · TypeScript · MongoDB/Mongoose · Redis (ioredis) · Tailwind CSS 4

### Internal Packages

All under `packages/`, imported via `@workspace/*` path aliases (defined in `tsconfig.json`, transpiled in `next.config.mjs`):

| Package | Import | Purpose |
|---------|--------|---------|
| `mongodb` | `@workspace/mongodb` | Mongoose models (25+) and `connectMongo()` |
| `redis` | `@workspace/redis` | Redis client factory (ioredis) |
| `amazon-sp` | `@workspace/amazon-sp` | Amazon Selling Partner API client |
| `amazon-ads` | `@workspace/amazon-ads` | Amazon Advertising API client (Axios) |
| `ui` | `@workspace/ui/*` | Radix UI / shadcn component library |

### API Layer

All backend logic lives in `app/api/` as Next.js Route Handlers. Routes use `withDB()` wrapper (`lib/mongoose.ts`) which connects to MongoDB and catches `HttpError` exceptions:

```typescript
export async function GET(req: NextRequest) {
  return withDB(async () => {
    // throw new HttpError("Not found", 404) for error responses
    return NextResponse.json(data);
  });
}
```

Services in `services/` encapsulate business logic and external API calls. Mongoose models from `@workspace/mongodb` handle data persistence.

### Authentication Flow

Custom JWT + OTP (passwordless). No passwords stored.
1. User enters email → server sends 6-digit OTP via Resend (stored in Redis, 10-min TTL)
2. User submits OTP → server verifies, creates JWT in `auth_token` HttpOnly cookie
3. `middleware.ts` intercepts all requests, validates JWT, injects `x-user-id` header on protected routes
4. `components/protected-route.tsx` and `components/subscription-guard.tsx` provide client-side guards

Access guards in `lib/`:
- `require-admin.ts` — AdminMembership check
- `require-subscription.ts` — Active subscription with 3-day grace
- `require-creator.ts` / `require-not-manager.ts` — Role-based
- `require-cron-secret.ts` — `x-cron-secret` header for cron jobs
- `validate-store-from-request.ts` — Store ownership by role (owner: own stores, manager: granted, looker/admin: all)

### Amazon Integration

- `lib/amazon-sp-client.ts` — SP-API client initialization
- `lib/amazon-ads-client.ts` — Ads API client
- OAuth flows in `app/api/integrations/amazon/sp/` and `app/api/integrations/amazon/ads/`
- Token refresh in `services/get-amazon-sp-access-token.ts` and `services/get-amazon-ads-access-token.ts`

### Data Sync

Cron endpoints (`/api/cron/*`) protected by `CRON_SECRET` fetch from Amazon APIs. Services in `services/sync-*.ts` handle:
- Batching with `Promise.allSettled` for cross-store parallelism
- Retry with exponential backoff and `Retry-After` header parsing
- 200ms inter-page delay for Amazon API rate compliance
- Recent sync (today, every 2 min), backfill (7-day chunks, 90-day max), refresh (stale orders, 50-batch)

### Subscription State Machine

States: `TRIALING` → `ACTIVE` → `PAST_DUE` → `SUSPENDED`, with `CANCELED` and `EXPIRED` branches.
- 20-day free trial, 3-day grace period on overdue
- Overage detection triggers automatic upgrade with pro-rata billing
- Webhook idempotency via `WebhookLog` unique index on `(source, eventId)`
- Dual gateway: Asaas (primary), Eduzz (legacy)
- Commission system for partner referrals with frozen rates

### Caching

`withCache(key, fetcher, { ttl, prefix })` from `lib/cache.ts`. Default TTL is 300s. Invalidation is pattern-based: `invalidateCache("*storeId*", "orders")`.

### Data Fetching (Client Side)

`hooks/use-api.ts` wraps TanStack Query (`useGet`, `usePost`, `usePut`, `usePatch`, `useDelete`). Global staleTime is 5 minutes. Auth and filter state live in React Contexts (`contexts/`).

### Environment Variables

Zod-validated in `env/index.ts`. All vars have build-time defaults. Critical runtime vars:
- `DATABASE_URL` — MongoDB connection string
- `JWT_SECRET` — Token signing key
- `API_URL` / `NEXT_PUBLIC_API_URL` — API base URLs
- `REDIS_URL` — Redis connection string (e.g., `redis://host:6379` or `rediss://...` for TLS)
- `LWA_CLIENT_ID` / `LWA_CLIENT_SECRET` — Login with Amazon
- `SP_API_CLIENT_ID` / `SP_API_CLIENT_SECRET` / `SP_APPLICATION_ID`
- `ASAAS_API_KEY` / `ASAAS_WEBHOOK_TOKEN` / `BILLING_GATEWAY`
- `RESEND_API_KEY` — Email
- `CRON_SECRET` — Cron job auth

## Key Conventions

- All Mongoose queries on API routes should use `.lean()` for read-only responses
- Use `.select()` projections to exclude large fields (e.g., `-rawAmazonData`)
- Pagination is offset-based with base64-encoded `nextToken`
- Currency is BRL (Brazilian Real); dates use `America/Sao_Paulo` timezone
- UI language is Portuguese (pt-BR)
- Forms use React Hook Form + Zod schemas (in `schemas/`)
- DTOs in `dtos/` define API response shapes (separate from Zod schemas)
- Email templates in `templates/`
- `HttpError` class (`app/core/http-error.ts`) for structured API errors within `withDB`
- Multi-store support: users can have multiple Amazon stores; store context validated per-request
- Always code with performance and scalability in mind: proper indexes, caching, pagination, no N+1 queries

## Workflow

**Remote:** All commits go to `https://github.com/sellermind-project/app.git` (origin).

**Deploy cycle:** After completing a full task, ask the user "Can we deploy?" and wait for explicit approval (`approve`) before pushing. Do not push on `not approve`.
