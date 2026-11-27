---
name: privacy-forward-accounts
description: Design or review account systems that avoid retaining email addresses in the app while supporting exact email lookup and verified account deletion requests. Use for new designs, privacy retrofits, or support workflows with this requirement.
---

# Privacy-Forward Accounts

Define which systems see email, what they need it for, and how long they retain it. Count identity providers, mail delivery, and support inboxes in that inventory. Describe the privacy promise at the boundary the app actually controls.

## Identity and exact lookup

- Use an opaque internal account ID for application records. Bind a managed sign-in credential to an authenticated provider identity, such as the OpenID Connect issuer and subject pair. Treat email as a changeable attribute. When linking providers, require proof of control of the existing account and the new credential. A verified email match can guide that flow. [OpenID Connect Core, §5.7](https://www.openid.net/specs/openid-connect-core-1_0.html#ClaimStability)
- Persist an email lookup index only if the app needs email-based support lookup. Normalize the address in one server-side routine used at enrollment, migration, and lookup. Apply the same identity rules as the app's provider contract. Preserve distinct local parts and aliases unless the contract explicitly equates them.
- For an exact index, use a full HMAC-SHA-256 digest of the normalized address with a dedicated random key kept outside the database in a secret manager or KMS. Scope keys to the environment and the intended matching boundary. Restrict access to the key and lookup endpoint. The digest is pseudonymous personal data and reveals equality within its matching scope. [NIST on HMAC](https://csrc.nist.gov/glossary/term/hash_based_message_authentication_code) · [ICO on pseudonymisation](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/anonymisation/pseudonymisation/)
- Keep the provenance of verified claims separate from imported legacy lookup entries. Keep claim changes and revocations aligned with account state. Keep a key version and a tested recovery and rotation plan. Treat a missing or mismatched key as an unavailable lookup. A digest by itself cannot be rekeyed. Derive a fresh digest when an address is available through a trusted source, such as verified reauthentication, and define when old key versions and their lookup entries can be retired.
- Pass raw addresses transiently in a protected request body. Keep raw addresses and digests out of response payloads, public profiles, browser persistence, URLs, request capture, error details, telemetry, and general-purpose support notes. Inspect success and failure paths through the browser, proxy, application, and downstream services. Use opaque IDs for correlation.

## Lookup and deletion

1. Prefer signed-in self-service with recent reauthentication. Resolve the target from the authenticated session. Give locked-out users a support path with verification through an existing sign-in method or an approved account-recovery process.
2. In support, let authorized staff submit an exact email lookup with rate limits and restricted results. Resolve zero, one, or multiple matches explicitly. Keep those outcomes inside the authorized support surface. Clear the input after lookup. Treat a single match as a lead for verification. Handle shared, changed, or recycled addresses with stronger evidence tied to the account before disclosing it or deleting anything.
3. Require a separate deletion action on the resolved account, with confirmation and a server-side recheck of actor authority, target, and current account state. Tell the requester what will be removed, what will be retained under policy, and whether external cleanup is pending.
4. Retire local access and enqueue cleanup in a durable transaction. Revoke sessions and credentials, remove email digests and other in-scope identifiers, and block stale provider identities and delayed events from provisioning a new account ID. Make downstream deletion retryable and idempotent. Use app- or tenant-scoped removal for shared identity services. Keep only the opaque IDs and status needed for cleanup, and retire that data when its purpose ends.
5. Record the actor, target account ID, time, and outcome in a restricted audit record. Confirm local deletion once it can be reapplied from any supported restore point. Apply the product's retention policy to records that have a documented reason to survive deletion.

## Verify before release

- Use synthetic addresses and accounts across every supported sign-in and deletion path. Cover normalized exact match, no match, ambiguity, address reassignment, unauthorized lookup, stale confirmation, repeated deletion, and a provider cleanup failure followed by retry.
- Inspect stored data and captured telemetry after the test. Verify that a deleted user cannot sign in, a delayed event cannot recreate the account, and restore procedures reapply deletions before serving traffic. Report local deletion and downstream cleanup as distinct outcomes.
- If the app already stores email, follow the [legacy cutover and restore procedure](references/legacy-cutover.md).
