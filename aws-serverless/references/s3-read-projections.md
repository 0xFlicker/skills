# S3 Public Read Projections

Use PostgreSQL for relational authority, transactions, and locks; use S3 for binaries, immutable documents, and derived public read projections. Every cache hit must complete with **zero PostgreSQL queries**, returning diagnostic headers (`X-Projection: hit|miss`, `X-Db-State: bypassed|warm|woken`) and appropriate cache semantics (`ETag`/`304` on discovery snapshots, `private, no-store` on revocable profiles and entity views).

## 1. Strict visibility and schema boundaries

- Persist **only** strictly public, credential-free payloads. Never write live, waiting, draft, unlisted, private, or hidden entities into public projections.
- Validate decoded S3 envelopes with closed-object allowlists before serving so corrupted or partial payloads fail closed and fall back to DB rebuild instead of serving malformed data.
- Keep internal-only source pointers (such as artwork source keys) in separate internal projection prefixes; never expose private storage buckets or internal identifiers in public responses.
- For share links and handle aliases (`by-handle/<handle>.json -> { publicId }`), re-verify target existence in S3 on every cache hit so hiding or deleting the target fails closed immediately even if an alias key is delayed.
- Verify content hashes and sizes at write boundaries (`HeadObject` / checksum metadata); trust accepted internal S3 objects on read paths rather than re-downloading and re-hashing bytes at every hop.

## 2. Per-entity advisory locking against races

Ordinary S3 cache hits never touch PostgreSQL and never acquire a lock. Every PostgreSQL-backed writer and invalidator for an entity **must** serialize on a shared transactional advisory lock (`SELECT pg_advisory_xact_lock(hashtext('public-projection'), hashtext($entityId))`):

- **Anti-resurrection on hide/delete:** Hide/delete transitions purge S3 keys *inside* the advisory lock after committing visibility changes. Cache-miss builders and backfill scripts acquire the same lock and recheck committed visibility/status in `tx` before calling `PutObject`, so an overlapping read captured before a hide can never resurrect a hidden entity in S3.
- **No lost updates on map-valued views:** When multiple parallel requests populate sibling keys in a shared map projection (such as per-member portraits, character sprites, or artifact pointers), never do read-modify-write outside a lock. Re-read the latest S3 JSON object *inside* the per-entity advisory lock, merge entries, and write back atomically.
- **Safe negative caching (cached 404s):** Optional assets (such as cutouts or portraits) that are legitimately absent on historical entities will otherwise wake Aurora on every card render. Caching `null` in the map view eliminates repeat wakes, but immutable views have no TTL — so a negative write **must**:
  1. Skip writing if the key is already present in `existing` (never clobber a positive entry populated concurrently, and never issue redundant PUTs).
  2. **Revalidate absence on `tx` under the same advisory lock** before persisting `null`, so an in-flight miss cannot poison the cache after an async asset job commits and runs its invalidation purge.
  3. Include the view in every relevant mutation and asset-publication invalidation hook.
- **Canonical query keys and aliases:** Enforce a strict 1-to-1 mapping between queryable filter parameters and bounded S3 collection keys so arbitrary query combinations cannot create unbounded keys or bypass invalidation. When default and explicit query variants produce identical payloads (for example default vs explicit audience), write/purge aliases atomically inside the same lock.

## 3. Invalidation, durable retries, and bulk backfill

- Trigger projection rebuilds or purges post-commit from shared domain services (never only from one HTTP route, because admin actions, workers, and MCP/internal endpoints mutate the same entities). Flush pending projection refreshes and SQS dispatches before Lambda freezes or Fargate exits.
- Propagate `DeleteObject` failures on hide/delete transitions — never silently swallow purge errors. On best-effort post-commit refresh failure, enqueue a durable SQS `public_projection_refresh` retry job carrying the transition identity.
- Bundle the bulk backfill CLI directly into the runtime container image and run it as a one-shot in-VPC Fargate task rather than trying to warm S3 via public HTTP requests:
  - Private-VPC Aurora clusters cannot be reached from a developer laptop.
  - Public HTTP crawlers miss cohorts filtered out of default listing endpoints (for example season-scoped vs standalone collections) and leave older entries missing newly added fields or sub-views.
  - Support `--dry-run`, `--only=<slice>`, and `--limit=<N>` flags and route every backfill write through the same advisory lock used by live traffic.
