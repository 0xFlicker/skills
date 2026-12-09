# VPS-to-Serverless Cutover and Safe Legacy Teardown

Execute cutovers in reversible, checksum-verified stages and treat legacy teardown as a separate audited operation so live production DNS, assets, and CI pipelines are never broken.

## 1. Zero-rewrite object storage cutover

1. Inventory legacy public and private buckets (object counts, byte totals, versions, delete markers, CORS policies).
2. Copy objects into AWS S3 (`public`, `data`, `evidence` buckets) with SHA-256 and byte-length verification, preserving logical object keys.
3. Configure runtime compatibility variables (`LEGACY_PUBLIC_BASE_URLS`, `LEGACY_PRIVATE_BUCKET`) so historical database rows referencing old bucket URLs or bucket names resolve transparently from AWS CloudFront/S3 without rewriting historical records.
4. Keep compatibility variables active permanently after cutover; verify live rendered HTML and sampled media requests return `200` from Amazon S3 / CloudFront with **zero** live requests hitting legacy object storage before deleting legacy buckets.

## 2. Stopped-writer database cutover to private-VPC Aurora

1. Sync application secrets from the legacy secret store into atomic AWS SSM `SecureString` generations and verify readback.
2. Enable edge maintenance mode (`503` via CloudFront Function) and drain active writers; verify zero active non-idle writers and zero tuple mutations on the source database.
3. Take a consistent custom-format dump (`pg_dump --format=custom --serializable-deferrable`) with a SHA-256 and byte-length manifest, and upload it temporarily to encrypted private S3.
4. Run a one-shot in-VPC Fargate restore task that verifies manifest hash and length, fails closed if target tables already contain rows (unless explicitly overridden for rehearsal), restores via `pg_restore`, applies pending schema migrations and `CONCURRENTLY` browse indexes, verifies exact per-table row-count parity, and deletes the temporary S3 dump objects.
5. Verify the candidate domain (such as `next.example.com`) end to end, flip apex/`www` DNS to CloudFront, disable maintenance mode, and run an in-VPC Fargate projection backfill task.

## 3. Complete legacy teardown checklist

Run a read-only audit before destroying any legacy resource:

1. **Audit live DNS and callers first.**
   - Resolve primary, `www`, auth/DKIM (`clerk.*`, SPF/DKIM), and legacy domains with `dig` to confirm production traffic no longer hits legacy IPs.
   - Audit scheduled GitHub Actions workflows, EventBridge schedules, and cron jobs for SSH connections or API calls targeting legacy hosts; disable obsolete workflows before deleting instances so they stop firing daily errors.
   - Verify whether staging and production share a single managed database cluster before deciding between partial vs full teardown.
2. **Protect live DNS tracked by legacy IaC state.**
   - Inspect legacy Terraform/OpenTofu state before running any state command. If retired state still contains live DNS records (for example Cloudflare records later pointed to CloudFront), **never** run `tofu destroy` against that root — detach live DNS records with `tofu state rm` so state is emptied without touching live DNS.
3. **Empty and cancel legacy object storage completely.**
   - Create a short-lived key scoped strictly to the target buckets (kept in memory only, never written to disk or logged) and revoke it in a `finally` block.
   - For every bucket: abort all incomplete multipart uploads, delete every object version and delete marker (`ListObjectVersions` + batched `DeleteObjects` at 1,000 keys/request with bounded concurrency and retry), run a `ListObjectsV2` sweep, and delete the bucket.
   - Revoke all permanent access keys and explicitly cancel the provider's Object Storage add-on subscription if billed as a flat monthly base fee.
4. **Delete compute, firewalls, databases, and hidden recovery snapshots.**
   - Delete compute instances, managed DB clusters, and dedicated firewalls (leaving any unrelated account firewalls/resources untouched).
   - **Check private images and snapshots *after* deleting instances:** providers such as Linode/Akamai automatically generate retained recovery disk images upon instance deletion. List private images after deletion and remove those automatic recovery snapshots explicitly.
   - Re-verify `0` instances, `0` DBs, `0` buckets, `0` keys, `0` volumes/NodeBalancers, and `0` private images remain.
5. **Retire legacy domains cleanly.**
   - Remove dead subdomain DNS records pointing to destroyed IPs.
   - If redirecting a retired apex domain (for example an older personal or project domain), attach a minimal `viewer-request` CloudFront Function returning `HTTP 301` on an existing distribution with a valid ACM certificate for a zero-idle-cost HTTPS redirect.
6. **Leave fail-closed IaC tombstones.**
   - Remove obsolete workflows and retired infrastructure definitions from the legacy IaC repository, keeping only active non-retired roots.
   - Replace retired Terraform/OpenTofu roots with a deliberately invalid HCL attribute (such as `RETIRED_ROOT_DO_NOT_RUN = "..."`) that fails parsing before backend initialization, and add an offline unit test verifying `tofu init -backend=false` rejects every retired root.
