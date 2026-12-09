# Aurora Serverless v2 Scale-to-Zero Checklist

Aurora PostgreSQL Serverless v2 only pauses to `0.0 ACU` when **zero** active connections or scheduled queries touch the writer for the full `SecondsUntilAutoPause` window. Even a single background poll, unguarded bot probe, or warm connection pool prevents auto-pause indefinitely.

## 1. Cluster and Lambda pool configuration

- Set `MinCapacity = 0`, `SecondsUntilAutoPause = 600` (or the smallest acceptable pause threshold >= 300s), `idle_session_timeout = 60000`, and `idle_in_transaction_session_timeout = 60000`.
- Do **not** put RDS Proxy in front of a `MinCapacity = 0` cluster: proxy connection pinning and pooling keep sessions alive and block auto-pause.
- In Lambda runtimes:
  - Skip boot-time schema migrations (`runMigrations()`) and background `setInterval` timers.
  - Bound the DB pool to tiny limits (for example `max = 2`, `idle_timeout = 20s`).
  - Match the HTTP server's `idleTimeout` to CloudFront/Lambda origin limits (for example `60s`).
- Never use a 5-minute cron that queries PostgreSQL to recover failed SQS dispatches; stage transient SQS-exhaustion wakeup envelopes in private S3 so the recovery check does zero SQL queries unless an outbox file actually exists.

## 2. Zero-DB bypasses and deferred wake middleware

Classify every HTTP route into one of three tiers inside a dedicated wake middleware:

1. **Zero-DB bypass** (never acquires a DB connection or wakes Aurora):
   - Health, readiness, public config, wake-status, `OPTIONS`, OAuth discovery (`/.well-known/*`), and stateless HMAC WebSocket ticket minting.
   - Unmatched routes (let 404 scanners fail with zero DB work).
   - Strictly credential-gated routes (`/api/auth/me`, `/api/account`, `/api/profile*`, `/api/admin/*`, `/mcp*`) when the request carries neither an `Authorization` header nor a refresh cookie — return `401` immediately without waking the DB.
2. **Deferred DB wake** (reads S3 projection first; wakes DB only on cache miss):
   - Public discovery pages, sitemaps, leaderboards, public profiles, first-page public histories (no `cursor` param), completed immutable entity views/media, share links, and social card metadata/portraits.
   - Short-circuit cross-entity type mismatches (for example `409` wrong entity kind) and invalid query variants (`404`) from lightweight S3 entry metadata before waking the DB.
   - On authenticated visits to public profile/entity pages, compare the viewer's subject ID against the public projection's owner ID in the client before firing owner-only DB calls.
3. **Eager DB wake** (genuinely requires PostgreSQL):
   - Authenticated writes, live mutable state, private user dashboards, and deep cursor-paginated history queries (`?cursor=...`).

## 3. Single-flight wake coordination and cold-start UX

- Coalesce concurrent wake attempts behind a single in-flight probe with a bounded wake budget (for example `42s`, safely inside a `60s` Lambda limit) and a warm-reuse window (for example `50s`) so bursts do not serialize on redundant `SELECT 1` probes.
- Catch transient Aurora resume/connect errors both before and during route execution and map them to structured HTTP `503` responses (`{ code: "database_waking", retryable: true }` + `Retry-After: 3`) rather than `500`.
- Auto-retry safe `GET`/`HEAD` requests receiving `503 database_waking` on the client; render a non-reflowing cold-start state instead of an error screen.
- Remove unnecessary idle `setInterval` polling across public and admin UIs.
- Give SSR reads on potentially uncached public pages a short timeout budget (for example `1.5s–2.5s`) so an empty cache plus sleeping DB hands off cleanly to client-side cold-start hydration instead of hanging CloudFront's `30s` origin timeout.
- Resolve canonical site base URL from environment config before falling back to request `headers()` in root layouts so static marketing/legal pages stay edge-cacheable; serve `sitemap.xml` from an S3-backed public snapshot and disallow private/auth/API paths in `robots.txt` (while keeping unfurlable share paths allowed).

## 4. Wake telemetry and iterative leak hunting

- Emit one structured, PII-free `[db-wake]` JSON log line whenever a request performs a real DB wake, deferred cache miss, warm keep-alive, or wake timeout:
  - `trigger` (`eager`, `deferred-miss`, `warm-reuse`, `timeout`), `dbState` (`warm`, `woken`, `timeout`), `method`, parameterized `route`, sorted `queryKeys` (parameter **names only**, never values), `hasAuth`, `hasRefreshCookie`, `uaClass`, `durationMs`.
- Set a dedicated `User-Agent` (such as `WebSSR/1.0`) on **every** server-side `fetch` — including social/OG card image routes and helper modules, not just the main API client — and classify it as `uaClass: "ssr"` so SSR leaks stand out clearly from external browsers and crawlers.
- After deployment and projection backfill, query CloudWatch Logs Insights for `[db-wake]` grouped by `(trigger, route, uaClass)` alongside `ServerlessDatabaseCapacity`:
  - Fix the highest-frequency anonymous/SSR/bot wakes first (typically missing completed-view projections, uncached negative 404s, first-page pagination, cross-type 409s, or concurrent map-merge lost updates).
  - Verify `ServerlessDatabaseCapacity` drops to `0.0` during idle windows and wakes cleanly only on genuine authenticated traffic or uncached writes.
