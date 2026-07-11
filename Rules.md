# TaxFlow PK — Rules

Non-negotiable engineering, data, and product rules for this system. Anyone building on this should treat these as constraints, not suggestions.

## 1. Government integration rules

- **Never build automated login/scraping against the Iris portal.** No sanctioned API exists for reading notices, withholding tax, or ATL status. This is not a temporary limitation to work around — treat unauthorized automated access to a government system as permanently out of scope, regardless of framing (defensive, internal-only, "just for testing").
- **E-invoicing submission must go through a licensed integrator** (PRAL or a private licensed integrator). Never attempt direct, unlicensed integration with FBR's Digital Invoicing system.
- **Sandbox before production, always**, for any invoice transmission — no exceptions, no shortcuts for "just this one client."

## 2. Data handling rules

- **Never store email passwords.** OAuth only. If a provider genuinely can't support OAuth, generic IMAP app-passwords are the only fallback, and only with explicit client consent and encrypted storage.
- **Encrypt all tokens at the application level** — OAuth tokens, integrator API tokens — before they touch the database. Disk-level encryption alone is not sufficient.
- **Raw source documents (emails, PDFs, invoices) are retained, never deleted**, for 6 years minimum, matching FBR's own recordkeeping expectations.
- **The event store is append-only.** No `UPDATE` or `DELETE` on the `events` table, ever. Corrections and reprocessing create new events; they never rewrite history.

## 3. Extraction & confidence rules

- **Never auto-apply a low-confidence extraction to client-facing compliance status.** Anything below the confidence threshold (0.8, current setting) must route to manual review first.
- **A client must never see a number the system isn't confident about.** If an extraction is pending review, the client sees "your consultant is verifying this," not a number that might be wrong.
- **Every extraction is versioned** (`parser_version`, `prompt_version`, `llm_model`). Never silently overwrite an old extraction with a new one — store both, link them.
- **Every manual correction is stored as labeled data**, not just applied and discarded. This is how parser accuracy gets measured and improved over time.

## 4. Reliability rules

- **Webhook handlers must be fast.** Verify signature, enqueue, return 200 — never do extraction work synchronously inside a webhook handler.
- **All queue consumers must be idempotent.** Dedupe on email Message-ID before processing, since provider webhooks are at-least-once delivery, not exactly-once.
- **Failures must never be silently dropped.** Exhausted retries go to a dead-letter queue for human triage — not to `/dev/null`.
- **Backups are mandatory before any real client data is stored**, self-hosted or not. No production client data without a nightly backup running.

## 5. Access & attribution rules

- **Every status change must be attributable** — either "system, based on extraction X" or "consultant Y, at time Z." Never an ambiguous or unlogged status change.
- **Consultants can only see their own clients' data.** Multi-tenant isolation must be enforced at the data-access layer, not just hidden in the UI.
- **Manual review and client-detail views are access-logged** — who viewed or edited what, when.

## 6. Platform/build rules

- **One shared design system, reused across all six app targets** — no platform gets a bespoke redesign that drifts from the others.
- **The web codebase is the source of truth** for both client and consultant products; mobile/desktop are wrappers (Capacitor/Tauri), not parallel rebuilds.
- **Don't consolidate into the unified role-based app until both surfaces are independently stable.** The unified app is a refactor of two mature products, not a shortcut to build both at once.

## 7. Cost & infra rules

- **Free-tier infra is acceptable for MVP, not indefinitely.** Revisit the Oracle single-VM setup before scaling past early client cohorts — no redundancy is an accepted MVP risk, not a permanent architecture decision.
- **Any cost-cutting decision that removes a safety net (backups, monitoring, redundancy) requires an explicit, written trade-off acknowledgment** — don't let "keep it free" silently erode reliability.

## 8. Legal/compliance rules

- **No claim of official FBR partnership or endorsement** unless and until such a relationship genuinely exists (e.g., through a licensed integrator agreement for invoicing).
- **A legal/data-protection review is required before onboarding real client data at scale** — this has not yet happened and is tracked as an open risk in `Implementation-Tracker.md`.
