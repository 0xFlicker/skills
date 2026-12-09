---
name: aws-serverless
description: Design, migrate, and operate scale-to-zero AWS serverless web architectures. Use when moving off persistent VPS instances, separating stateless and stateful workloads, keeping auto-pausing serverless databases asleep at zero capacity, serving public reads from object storage, or safely retiring legacy infrastructure and IaC state.
---

# AWS Scale-to-Zero Serverless

Separate **stateless** execution from **stateful** data and long-lived connections so idle compute and database capacity scale to zero, while durable storage, queues, and edge routing remain always-on at near-zero fixed cost. Treat any idle background query, warm pooled connection, or uncached anonymous route that wakes stateful infrastructure as a continuous cost and availability leak.

## Separate stateless and stateful boundaries

- **Match compute to execution shape.** Run stateless HTTP APIs and server-rendered web traffic on serverless functions (such as AWS Lambda behind CloudFront, with response streaming where needed). Isolate public HTTP entrypoints from internal queue and event workers using separate functions, least-privilege IAM roles, and non-public invocation paths. Offload work that exceeds function duration limits — or requires private-VPC database access for migrations, restores, and bulk backfills — to ephemeral one-shot container tasks (such as ECS Fargate).
- **Externalize connection and session state.** Replace in-process WebSockets, local disks, and in-memory caches with managed primitives: API Gateway WebSocket API plus DynamoDB for connection state, stateless signed tickets for connection auth, and S3 for binaries, large payloads, and derived read projections. Never depend on local container memory or disk surviving across requests.
- **Avoid fixed-hourly VPC and proxy traps.** Attach free S3 and DynamoDB Gateway VPC Endpoints to private subnets so storage traffic never crosses a billable NAT gateway. Skip always-on database connection proxies in front of auto-pausing serverless databases when the proxy holds idle sessions open and prevents pause. Where private subnets need light outbound internet, weigh VPC endpoints or a minimal NAT instance against fixed-cost NAT Gateways.
- **Authenticate edge-to-origin traffic and runtime config.** Pair CDN origin access controls with a constant-time rotatable shared origin secret so direct origin requests fail closed. Deliver runtime secrets atomically via versioned or generation-pointed parameters in SSM Parameter Store or Secrets Manager, failing closed on missing values and stripping legacy static cloud credentials so IAM execution roles remain authoritative.

## Keep stateful databases asleep when idle

- Configure auto-pausing serverless databases (such as Aurora Serverless v2 with minimum capacity `0`) with short server-side idle session timeouts and minimal per-instance client pools. Disable boot-time migrations and periodic background timers inside request-handling functions. Commit pending outbox events with the state change and drive delivery from a durable trigger that allows the database to pause. [Aurora Serverless v2 auto-pause](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)
- **Make anonymous traffic zero-DB by default.** Partition routes into zero-DB bypasses (health, public config, preflight, stateless auth/ticket issuance, unmatched 404 probes, and unauthenticated requests to strictly authenticated endpoints), deferred-wake public reads served from S3 read projections, and eager DB routes for writes, live mutable state, and private user data. See [object storage read projections](references/object-storage-projections.md).
- **Design for graceful cold wakes.** Coalesce concurrent cold-start probes behind a single-flight gate with a wake budget below CDN and origin timeouts and a short warm-reuse window. Mark a waking `503` retryable only when replay is safe. Auto-retry safe reads on the client, remove idle UI polling, and cap SSR read timeouts so cold misses hand off cleanly to a stable client wake state.
- **Instrument every wake.** Emit structured, PII-free wake telemetry on every real database wake, deferred cache miss, warm keep-alive, and wake timeout — recording trigger, outcome, parameterized route, query parameter *names* only, auth presence, and caller class (distinguishing internal SSR fetches via a dedicated `User-Agent`, crawlers, and browsers). See [scale-to-zero database checklist](references/scale-to-zero-database.md).

## Deployments, IaC boundaries, and VPS migration

- **Promote immutable artifacts in dependency order.** Build container images once and deploy by immutable digest across environments. Before switching live compute: (1) upload content-hashed static frontend assets additively (**never deleting** chunks still referenced by in-flight pages); (2) run pre-cutover schema migrations and online index checks from an ephemeral in-VPC task pinned to the incoming image; (3) update async, compute, and edge stacks in order.
- **Scope CI/CD trust and handle async control planes.** Bind OIDC deploy roles to immutable repository, branch, or protected-environment identity claims rather than mutable or unsupported claims. When orchestrating cross-repo or async deployment workflows via API, tolerate eventual-consistency `null` or `404` responses while newly dispatched runs materialize.
- **Separate VPS cutover from legacy teardown.** Fence legacy writers, reconcile object storage, and verify the database restore before switching traffic. Preserve historical object references through runtime mapping. After checking live dependencies, retire only resources identified as exclusive to the workload. See [VPS migration and retirement](references/vps-migration-and-retirement.md).

## Verify before release

- **Zero-DB proof:** Exercise public read routes, alias/share lookups, and negative cache hits against a failing database stub to prove cache hits execute zero queries.
- **Concurrency and revocation proof.** Race cache fills, map merges, and negative-cache writes under the shared entity lock. Fail the S3 revocation write and verify the hide rolls back. Warm the public URL and aliases through CloudFront, complete a hide, then deliver a delayed pre-hide PUT. Verify it fails its precondition and every URL still denies access.
- **Live idle proof:** After deployment and in-VPC bulk projection warming, confirm database capacity reaches `0` during idle windows and audit wake telemetry to confirm no unexplained anonymous, SSR, or crawler wakes remain.
