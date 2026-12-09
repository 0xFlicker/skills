# Object Storage Public Read Projections

Keep relational authority, authorization, and transactions in the database; keep binaries, large immutable documents, and derived public read projections in object storage (S3). Every projection hit must complete with **zero database queries**, expose diagnostic headers (`hit`/`miss`, database bypassed vs woken), and apply cache headers appropriate to mutability (`ETag`/`304` on public discovery snapshots; `no-store` on revocable entity and profile views).

## 1. Visibility and integrity boundaries

- Persist **only** strictly public, credential-free payloads. Never cache live mutable, draft, private, unlisted, or hidden records in public projections.
- Validate decoded projection objects against strict schemas or closed-object allowlists before serving so corrupt, partial, or obsolete payloads fail closed to a database rebuild rather than leaking or crashing.
- Keep internal-only source pointers in separate internal prefixes so private bucket names and internal identifiers never enter public responses.
- On alias or share-link hits (such as a handle or short-code pointer resolving to an entity ID), re-verify the target projection's existence in object storage before serving so hiding or deleting the target fails closed immediately.
- Verify content hashes and byte lengths at write boundaries (object metadata/checksums) rather than re-downloading and re-hashing trusted internal objects on every read hop.

## 2. Concurrency and per-entity locking

Ordinary cache hits never touch the database or acquire locks. All database-backed writers (cache-miss fills, partial map merges, bulk backfills) and visibility/content invalidators for an entity **must** serialize on a shared per-entity transactional lock (such as a transactional database advisory lock):

- **Prevent resurrection on hide or delete:** Commit visibility changes, purge projection keys inside the entity lock, and require every writer to recheck committed visibility inside the same lock before writing to object storage. An in-flight read captured prior to a hide can then never resurrect a hidden record.
- **Prevent lost updates on map-valued projections:** When parallel requests populate sibling entries inside a shared JSON map (such as per-member portraits, media variants, or asset pointers), never perform read-modify-write outside the lock. Re-read the latest object from storage *inside* the lock, merge entries, and write back atomically.
- **Make negative caching (cached 404s) safe:** Optional assets that are legitimately absent on historical records will repeatedly wake the database unless absence (`null`) is cached. Because immutable projections have no TTL, a negative write **must**:
  1. Skip writing if the key is already present in the current map (never clobber a positive entry written concurrently, and avoid redundant writes).
  2. **Revalidate absence inside the same transactional lock** before persisting `null`, so an in-flight miss cannot poison the cache after an async asset job commits and purges the view.
  3. Include the view in every relevant mutation and asset-publication invalidation hook.
- **Bound query keys and aliases:** Enforce a strict 1-to-1 mapping between supported query filter parameters and bounded projection keys so arbitrary query strings cannot spawn unbounded keys or evade invalidation. Write and purge equivalent query aliases (such as default vs explicit variant parameters) atomically inside the same lock.

## 3. Invalidation, failure recovery, and bulk warming

- Trigger projection refreshes and purges post-commit from shared domain services rather than individual HTTP handlers so admin actions, background workers, and internal APIs cannot bypass invalidation. Flush pending refreshes and queue dispatches before function freeze or container exit.
- Propagate object-deletion failures on hide and delete transitions rather than swallowing them. When a best-effort post-commit refresh fails, enqueue a durable async retry carrying the transition identity.
- Bundle the bulk projection backfill CLI into the runtime container image and execute it as a one-shot in-VPC container task rather than trying to warm object storage via public HTTP scraping:
  - Private-VPC databases are unreachable from outside the network.
  - Public listing endpoints frequently exclude scoped or historical cohorts, leaving older entities uncached or missing newly added fields and sub-views.
  - Support dry-run, slice filtering, and batch limits, routing every backfill write through the same per-entity lock used by live traffic.
