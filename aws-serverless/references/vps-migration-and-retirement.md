# VPS Migration and Legacy Infrastructure Retirement

Execute migrations from persistent VPS instances in reversible, checksum-verified stages, and run legacy teardown as a separate audited operation so live DNS, assets, and CI pipelines are never disrupted.

## 1. Zero-rewrite object storage cutover

1. Inventory legacy public and private buckets, recording object counts, byte totals, versioning status, delete markers, and CORS policies.
2. Copy objects into target S3 buckets with hash and byte-length verification while preserving logical object keys.
3. Configure runtime compatibility mapping from legacy public base URLs and legacy private bucket names to the new CDN and S3 buckets so historical database rows keep resolving cleanly without rewriting historical records.
4. Keep compatibility mapping enabled after cutover, and verify that live rendered pages and sampled media requests serve `200` from the new CDN/S3 with **zero** live requests hitting legacy object storage before deleting legacy buckets.

## 2. Stopped-writer database cutover into a private VPC

1. Sync application secrets from legacy secret storage into versioned AWS secret storage and verify readback.
2. Enable edge maintenance mode (`503` at the CDN) and drain active writers; confirm zero active non-idle writers and zero ongoing mutations on the source database before taking a consistent snapshot/dump.
3. Pair the dump with a checksum and byte-length manifest and stage it temporarily in encrypted private S3.
4. Run an ephemeral in-VPC restore task that verifies manifest integrity, fails closed if target tables already contain rows (unless explicitly overridden for rehearsal), restores the database, applies pending schema migrations and online indexes, verifies per-table row-count parity, and deletes temporary dump objects.
5. Validate the new stack end to end on a candidate hostname, switch production DNS to CloudFront, lift maintenance mode, and run an in-VPC projection backfill task.

## 3. Audited teardown and IaC retirement

Perform a read-only audit before deleting any legacy resource:

1. **Audit live DNS, traffic, and automation first.**
   - Resolve apex, `www`, identity/email authentication records (such as SPF/DKIM/custom auth subdomains), and legacy subdomains to verify production traffic no longer points at VPS IPs.
   - Audit CI/CD pipelines, scheduled workflows, cron jobs, and monitors for SSH connections or API calls targeting legacy VPS hosts; disable obsolete automation before deleting instances so jobs do not fail continuously.
   - Check whether staging and production share a single managed database cluster before deciding between partial and full teardown.
2. **Protect live shared resources in legacy IaC state.**
   - Inspect retired IaC state before making changes. If a legacy IaC root still tracks live shared resources (such as DNS records updated out-of-band to point at CloudFront or authentication provider records), **never** run a blind destroy against that root — detach live resources from the retired state without destroying them, or transfer ownership first.
3. **Empty and cancel legacy object storage completely.**
   - Use an ephemeral in-memory access key scoped strictly to target buckets (never written to disk or logged) and revoke it in a cleanup handler.
   - For every bucket: abort incomplete multipart uploads, delete all object versions and delete markers in bounded concurrent batches with retries, verify the bucket is empty, and delete the bucket.
   - Revoke all permanent access keys and cancel any flat-fee object-storage subscription add-on once all buckets are gone.
4. **Delete compute, firewalls, databases, and hidden recovery snapshots.**
   - Delete VPS instances, dedicated firewalls (leaving unrelated account resources untouched), and managed databases.
   - **Inspect private disk images and snapshots *after* deleting VPS instances:** several hosting providers automatically create retained recovery images when an instance is deleted. List private images after deletion and remove those automatic snapshots explicitly.
   - Re-verify zero remaining billable instances, databases, buckets, access keys, volumes, load balancers, and private images.
5. **Handle retired legacy domains cleanly.**
   - Delete dead subdomain DNS records pointing to destroyed VPS IPs.
   - If keeping a retired apex domain reachable, attach a minimal viewer-request edge function returning `HTTP 301` on an existing CDN distribution with a valid TLS certificate for a zero-idle-cost HTTPS redirect.
6. **Lock retired IaC roots fail-closed.**
   - Remove obsolete deployment workflows and retired IaC definitions while keeping active unrelated roots validated in CI.
   - Replace retired IaC directories with fail-closed tombstones (deliberately invalid configuration that fails parsing before accessing remote state) and add an offline validation test ensuring every retired root rejects initialization without credentials.
