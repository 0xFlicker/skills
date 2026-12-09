# Object Storage Public Read Projections

Keep relational authority, authorization, and transactions in the database. Store derived public read projections in S3. Every projection hit must complete with **zero database queries** and expose diagnostic headers for cache hits, misses, and database wakes. Use `ETag` and `304` for public discovery snapshots. For revocable views and every alias that serves them, send `Cache-Control: no-store` and apply CloudFront’s `CachingDisabled` policy or its equivalent. A positive minimum TTL overrides the origin header. [CloudFront cache expiration](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html)

## 1. Visibility and integrity boundaries

- Persist **only** strictly public, credential-free payloads. Never cache live mutable, draft, private, unlisted, or hidden records in public projections.
- Validate decoded projection objects against strict schemas or closed-object allowlists before serving so corrupt, partial, or obsolete payloads fail closed to a database rebuild rather than leaking or crashing.
- Keep internal-only source pointers in separate internal prefixes so private bucket names and internal identifiers never enter public responses.
- Resolve every revocable URL, including aliases and share links, through the entity’s canonical S3 object. Serve only the public payload or the private-bucket variant generation it currently identifies. A missing object or a revocation marker authorizes no content. Keep variant objects and historical S3 versions inaccessible by direct public URL.
- Verify content hashes and byte lengths at write boundaries (object metadata/checksums) rather than re-downloading and re-hashing trusted internal objects on every read hop.

## 2. Concurrency and per-entity locking

Ordinary cache hits never touch the database or acquire locks. All database-backed writers (cache-miss fills, partial map merges, bulk backfills) and visibility/content invalidators for an entity **must** serialize on a shared per-entity transactional lock (such as a transactional database advisory lock):

- **Revoke before committing a hide or delete.** In the visibility transaction, acquire the entity lock and replace the canonical object with a fresh, content-free revocation marker. Confirm the replacement before committing. On a failed or uncertain replacement, roll back, surface the failure, and retry the transition. If the transaction rolls back after S3 succeeded, readers stay denied until the transition is retried or the still-public record is republished under the lock.
- **Fence delayed S3 writes.** Under the lock, read the canonical object’s ETag, then recheck current database visibility before publishing. Give every replacement a unique revision in its body. Require `If-Match` with the observed ETag for replacements (including revocation) and `If-None-Match: *` for first creation. Retain the marker as the current S3 object. An earlier PUT still in flight after lock loss will then fail its precondition if it lands after revocation. On conflict, restart from current state under the lock. [S3 conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
- **Prevent lost updates on map-valued projections:** When parallel requests populate sibling entries inside a shared JSON map (such as per-member portraits, media variants, or asset pointers), never perform read-modify-write outside the lock. Re-read the latest object from storage *inside* the lock, merge entries, and write back atomically.
- **Make negative caching (cached 404s) safe:** Optional assets that are legitimately absent on historical records will repeatedly wake the database unless absence (`null`) is cached. Because immutable projections have no TTL, a negative write **must**:
  1. Skip writing if the key is already present in the current map (never clobber a positive entry written concurrently, and avoid redundant writes).
  2. **Revalidate absence inside the same transactional lock** before persisting `null`, so an in-flight miss cannot poison the cache after an async asset job commits and purges the view.
  3. Include the view in every relevant mutation and asset-publication invalidation hook.
- **Canonicalize query aliases.** Validate filters against the supported values and normalize equivalent forms, such as an omitted variant and its explicit default, to one S3 key. Use that same mapping for reads, fills, and purges. S3 provides atomic updates only within a single key. [S3 consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel)

## 3. Invalidation, failure recovery, and bulk warming

- Put visibility transitions in a shared domain service used by HTTP handlers, admins, and workers. For ordinary refreshes that may finish after commit, record an outbox event in the mutation transaction. On delivery or redelivery, rebuild from current state under the entity lock.
- Bundle the bulk projection backfill CLI into the runtime container image and execute it as a one-shot in-VPC container task rather than trying to warm object storage via public HTTP scraping:
  - Private-VPC databases are unreachable from outside the network.
  - Public listing endpoints frequently exclude scoped or historical cohorts, leaving older entities uncached or missing newly added fields and sub-views.
  - Support dry-run, slice filtering, and batch limits, routing every backfill write through the same per-entity lock used by live traffic.
