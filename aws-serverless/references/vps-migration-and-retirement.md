# VPS Migration and Legacy Infrastructure Retirement

Seed and verify the target before switching live writers. When the same workload uses both stores, establish both source write fences in one maintenance window and hold application writes until both targets pass verification. After the first target-only write, recover on the target or reconcile target changes before reversing traffic. Run legacy teardown as a separate audited operation.

## 1. Zero-rewrite object storage cutover

1. Inventory the source buckets, migration-owned destination prefixes, required versions, delete markers, and CORS policies. Seed S3 while the source is live, preserving logical keys and verifying hashes and byte lengths.
2. Before switching reads or accepting application writes at the destination, block source mutations from every path, including workers, direct uploads, and outstanding signed URLs. Drain in-flight writes and prevent multipart completions. Keep the source fenced through cutover.
3. Build a final manifest from the fenced source. Copy late additions and overwrites, and reconcile deletions within the migration-owned keys so deleted objects stay absent. Verify destination key membership, hashes, lengths, and required version history against that manifest before proceeding.
4. Configure writers to use S3 and map historical public URLs and private bucket names to the new CDN and buckets. Verify rendered pages and sampled media through the new endpoints. Resume writes at the agreed cutover and confirm that live consumers have stopped accessing legacy storage before teardown.

## 2. Stopped-writer database cutover into a private VPC

1. Sync application secrets from legacy secret storage into versioned AWS secret storage and verify readback.
2. Enable edge maintenance mode and establish a source write fence. Enforce read-only access for every application writer, or stop all write paths, including workers, schedules, and direct clients, and prevent them from restarting against the source. Drain existing write transactions and verify the fence before taking the dump. Preserve pending and unacknowledged queue deliveries for the target workers. Record the last processed schedule occurrence so jobs due during the pause can be reconciled on resume.
3. Capture per-table counts from the same fenced source state as the dump. Stage the dump temporarily in encrypted private S3 with its checksum and byte length.
4. From an ephemeral in-VPC task, verify dump integrity, require an empty target (unless explicitly overridden for rehearsal), and restore it. Compare target counts with the source manifest **before** applying migrations. Stop on a mismatch.
5. Apply pending schema migrations and online indexes. Verify their expected row transformations and schema invariants separately, then remove the temporary dump as planned.
6. Validate the candidate stack and point every writer at the restored database. Switch production DNS to CloudFront, resume writers on the target, lift maintenance mode, and run the in-VPC projection backfill. Keep source writes fenced throughout.

## 3. Audited teardown and IaC retirement

Build a read-only teardown inventory keyed by provider, account, and resource ID. Identify each resource’s owner and remaining consumers. Limit destructive operations to IDs verified as exclusive to the retiring workload. Keep shared resources and resources with unknown ownership out of the deletion set.

1. **Audit live DNS, traffic, and automation first.**
   - Resolve apex, `www`, identity/email authentication records (such as SPF/DKIM/custom auth subdomains), and legacy subdomains to verify production traffic no longer points at VPS IPs.
   - Audit CI/CD pipelines, scheduled workflows, cron jobs, and monitors for SSH connections or API calls targeting legacy VPS hosts; disable obsolete automation before deleting instances so jobs do not fail continuously.
   - Check whether staging and production share a single managed database cluster before deciding between partial and full teardown.
2. **Protect live shared resources in legacy IaC state.**
   - Inspect retired IaC state before making changes. If a legacy IaC root still tracks live shared resources (such as DNS records updated out-of-band to point at CloudFront or authentication provider records), **never** run a blind destroy against that root — detach live resources from the retired state without destroying them, or transfer ownership first.
3. **Retire the inventoried buckets and keys.**
   - Use an ephemeral in-memory access key scoped to the listed source buckets and revoke it in a cleanup handler.
   - For each listed bucket, abort incomplete multipart uploads, delete its versions and delete markers in bounded batches with retries, verify it is empty, and delete it.
   - Revoke permanent keys by their inventoried IDs after their last consumer retires. Cancel an account-level storage add-on only after checking that all workloads using the subscription have retired.
4. **Retire the inventoried compute, network, and database resources.**
   - Delete the listed VPS instances, dedicated firewalls, and managed databases. After instance deletion, identify provider-created recovery snapshots by their source instance IDs and include only confirmed matches in cleanup.
   - Reconcile the final inventory against provider resources and billing. Verify that charges for the retired resources have ended.
5. **Handle retired legacy domains cleanly.**
   - Delete dead subdomain DNS records pointing to destroyed VPS IPs.
   - If keeping a retired apex domain reachable, attach a minimal viewer-request edge function returning `HTTP 301` on an existing CDN distribution with a valid TLS certificate for a zero-idle-cost HTTPS redirect.
6. **Lock retired IaC roots fail-closed.**
   - Remove obsolete deployment workflows and retired IaC definitions while keeping active unrelated roots validated in CI.
   - Replace retired IaC directories with fail-closed tombstones (deliberately invalid configuration that fails parsing before accessing remote state) and add an offline validation test ensuring every retired root rejects initialization without credentials.
