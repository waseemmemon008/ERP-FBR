# TaxFlow PK — Product Requirements Document (PRD)

## 1. Problem statement

Pakistani businesses must comply with federal (FBR) and provincial (SRB/PRA/KPRA/BRA) tax authorities, each with separate portals, deadlines, and notice systems. Tax consultants managing many clients across these jurisdictions currently track compliance manually — checking emails, portals, and deadlines by hand. This is slow, error-prone, and doesn't scale past a small client book.

## 2. Product goals

- Give consultants a single, always-current view of every client's compliance status across all five tax authorities.
- Eliminate manual checking of notices, withholding tax records, and ATL status by automating detection from clients' email.
- Give clients visibility into their own compliance status without needing to ask their consultant.
- (Later) Automate sales tax e-invoicing submission directly to FBR through a licensed integrator.

## 3. Users

| User | Needs |
|---|---|
| Client (business owner/individual taxpayer) | Peace of mind that filings are on track; alerts before deadlines; no manual portal-checking |
| Tax consultant | Portfolio-wide visibility (target: 1,500 clients); fast triage of what needs action; audit trail for every status |
| Admin (platform operator) | System health, parser accuracy over time, client onboarding oversight |

## 4. Scope

### Requirement #1 — Passive compliance monitoring (build first)
- Client connects their email (OAuth) during onboarding.
- System detects FBR/provincial notices, OTPs, ATL status changes, and acknowledgment receipts automatically.
- Extracted data populates a per-client compliance status, visible on a Kanban-style board to consultants and a simplified status view to clients.
- Clients and consultants are notified via WhatsApp/SMS/email/push on status changes and approaching deadlines.
- Low-confidence extractions route to manual review before ever reaching client-facing status.

### Requirement #2 — Automated sales tax e-invoicing (build later)
- For clients mandated under FBR's e-invoicing requirements, generate and submit compliant sales tax invoices in real time via a licensed integrator (PRAL or private).
- Returns and stores IRN, QR code, and digital signature per invoice.
- 6-year immutable retention for audit purposes.

### Out of scope (for now)
- Automated Iris portal login/scraping (no sanctioned API exists — explicitly rejected as an approach; see Rules.md).
- Automated income tax return *filing* (system tracks and informs, does not file, in this phase).
- Any functionality requiring unauthorized/unsanctioned access to government systems.

## 5. Success metrics

- % of client notices correctly auto-classified without requiring manual review (target: track and improve over time via `corrections` data).
- Time from notice arrival to client/consultant notification (target: near real-time via webhook push, not polling).
- Zero missed-deadline incidents attributable to system failure (backups, uptime, notification delivery all matter here).
- Consultant portfolio load time / usability at 1,500 concurrent clients.

## 6. Constraints

- No official FBR API exists for reading notices/withholding/ATL data — email monitoring is the only sanctioned approach (see Tech-Spec.md and Rules.md).
- Client email access requires informed consent and OAuth (never password custody).
- Budget target: infrastructure as close to $0/month as reasonably possible at MVP/early scale (see Tech-Spec.md cost breakdown).
- Data handled (CNIC, NTN, financial notices) requires security and retention discipline appropriate to a regulated domain, even though this is not itself a government system.

## 7. Release phasing

See `Implementation-Tracker.md` for the full phased plan. High-level: infra + ingestion → extraction → compliance engine → human review tooling → multi-platform expansion → automation/notifications polish → invoicing (Requirement #2).
