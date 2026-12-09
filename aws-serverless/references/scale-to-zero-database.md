# Scale-to-Zero Database Checklist

An auto-pausing serverless database only scales to zero capacity when **zero** active sessions, pooled connections, or scheduled queries touch the writer for the entire pause window. A single idle poller, unguarded crawler route, or warm proxy pool will keep the database billed continuously.

## 1. Connection lifecycle and idle hygiene

- Configure minimum capacity to `0`, an explicit auto-pause window, and short server-side idle session and idle-in-transaction timeouts so abandoned connections close quickly.
- Avoid placing an always-on connection proxy in front of a `0`-capacity serverless database if the proxy maintains warm backend connections and prevents auto-pause.
- Inside stateless request-handling functions:
  - Never run schema migrations on cold boot; execute migrations in a pre-cutover one-shot task.
  - Disable periodic background timers and in-process schedulers.
  - Bound database connection pools tightly (small max connections and short idle expiry) and align HTTP server idle timeouts with CDN and function origin limits.
- When a mutation creates follow-up work, commit its unique command ID, the state change, and the outbox events together. Give delivery a durable trigger that survives the caller exiting immediately after commit. For a queue command, acknowledge the input only after the broker accepts its outgoing events. On redelivery, use the recorded command ID to resume dispatch without repeating the mutation. For HTTP-initiated work, a durable workflow started before the mutation can own this retry. Give each event a stable ID so consumers can deduplicate a publish that succeeded before its acknowledgement was recorded. Verify that delivery and recovery permit database auto-pause during idle periods. [Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

## 2. Three-tier route classification

Classify every HTTP endpoint into one of three database-wake tiers in request middleware:

1. **Zero-DB bypass** (never opens a connection or triggers a wake):
   - Health checks, readiness probes, public runtime config, CORS preflight, OAuth/OIDC discovery documents, and stateless signed ticket issuance (such as WebSocket connection tickets).
   - Unmatched routes so automated scanner 404 traffic fails cheaply with zero database work.
   - Strictly authenticated endpoints when the incoming request carries neither an authorization header nor a session/refresh cookie — return `401` immediately before touching the database.
2. **Deferred DB wake** (serves from object-storage projections first; wakes the database only on cache miss):
   - Public catalogs, discovery feeds, sitemaps, leaderboards, public profiles, unpaginated first-page histories, settled immutable records and their media, share links, and social preview cards.
   - Short-circuit cross-type mismatches (such as `409` wrong resource kind) and invalid query variants (`404`) from lightweight cached metadata before waking the database.
   - When an authenticated user views a public resource, compare the viewer's identity against the public projection's owner ID on the client before issuing owner-only database requests.
3. **Eager DB wake** (genuinely stateful):
   - Authenticated writes, live mutable state, private user dashboards, and deep cursor-paginated queries.

## 3. Cold-start coordination and client UX

- Coalesce concurrent cold-start probes behind a single-flight coordinator with a bounded wake timeout safely shorter than CDN/function origin limits and a short warm-reuse window so traffic bursts do not queue behind repeated readiness checks.
- Return a waking `503` with `retryable: true` and `Retry-After` for safe reads, mutations known to have failed before any side effects, or writes whose durable idempotency key covers all side effects. Reuse the same key on replay. If the connection drops during commit and the write lacks that protection, report the outcome as unknown and reconcile it before resubmitting.
- Auto-retry safe idempotent reads (`GET`/`HEAD`) on the client when receiving a waking `503`, and render a stable, non-reflowing cold-start state instead of an error screen.
- Remove idle client polling intervals across both public and admin views.
- Cap SSR data fetches on potentially uncached public pages with a short timeout so an empty cache plus sleeping database hands off cleanly to client-side cold-start hydration rather than hitting the CDN origin timeout.
- Keep static pages edge-cacheable by resolving canonical site URLs from environment configuration before falling back to request headers. Serve sitemaps from public projections and block crawlers from private, auth, and API paths in `robots.txt` while keeping share-preview paths unfurlable.

## 4. Wake telemetry and iterative leak hunting

- Emit a structured, PII-free wake event whenever a request triggers a real wake, deferred cache miss, warm keep-alive, or wake timeout. Include trigger reason, database state, HTTP method, parameterized route, sorted query-parameter *names* (never values), credential presence, caller class, and duration.
- Tag **every** internal server-side `fetch` — including image, preview, and metadata routes, not just the primary API client — with a dedicated `User-Agent` so internal SSR traffic is cleanly distinguished from external browsers and crawlers.
- After deployment and bulk projection warming, compare database capacity metrics against wake logs grouped by `(trigger, route, callerClass)`. Eliminate the highest-frequency anonymous, SSR, and crawler wakes iteratively until capacity consistently rests at `0` during idle periods.
