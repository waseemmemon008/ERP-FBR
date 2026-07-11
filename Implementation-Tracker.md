# TaxFlow PK — Implementation Tracker

Status legend: `Not started` / `In progress` / `Blocked` / `Done`

## Phase 1 — Infra + ingestion

| Task | Status | Notes |
|---|---|---|
| Provision Oracle Always Free VM (Ampere A1) | Not started | Confirm region with available capacity |
| Install Docker + Docker Compose on VM | Not started | |
| Set up Postgres container | Not started | Apply schema.sql on first boot |
| Set up Redis container | Not started | |
| Install & configure cloudflared, create tunnel | Not started | No inbound ports opened |
| Register Gmail API OAuth app (Google Cloud Console) | Not started | Expect verification/security assessment delay for read-mail scope |
| Register Microsoft Graph OAuth app (Azure AD) | Not started | |
| Build webhook receiver + signature verification | Not started | |
| Build ingestion queue producer/consumer | Not started | Dedupe by Message-ID |
| Build archive worker (raw email/attachments → R2) | Not started | |
| Set up dead-letter queue | Not started | |
| Nightly backup cron (`pg_dump` → R2/B2) | Not started | Non-negotiable before real client data |

## Phase 2 — Extraction

| Task | Status | Notes |
|---|---|---|
| Collect real sample FBR/provincial notice emails | Not started | Needed to tune regex + LLM prompt against real formats |
| Build regex pre-filter | Not started | |
| Build PDF text extraction | Not started | |
| Build OCR fallback (Tesseract) | Not started | |
| Build LLM extraction with structured JSON output | Not started | Version the prompt from day one |
| Build confidence scoring + threshold routing | Not started | Threshold: 0.8 (tune based on real accuracy data) |
| Store parser_version/prompt_version/llm_model on every extraction | Not started | |

## Phase 3 — Business logic

| Task | Status | Notes |
|---|---|---|
| Build append-only event store | Not started | |
| Build compliance_status projection + rebuild job | Not started | |
| Build event replay mechanism | Not started | |
| Deploy nightly backup automation to production | Not started | |

## Phase 4 — Human operations

| Task | Status | Notes |
|---|---|---|
| Manual Review Queue UI | Not started | |
| Corrections table + storage | Not started | Doubles as eval dataset |
| Reprocessing workflow (parser_version upgrade path) | Not started | |
| Parser accuracy analytics view | Not started | |

## Phase 5 — Multi-platform expansion

| Task | Status | Notes |
|---|---|---|
| Client web app (Next.js) | Not started | |
| Wrap client web app with Tauri (desktop) | Not started | |
| Wrap consultant portal with Capacitor (mobile) | Not started | |
| Wrap consultant portal with Tauri (desktop) | Not started | |
| Finalize shared design system/component package | Not started | |

## Phase 6 — Automation & polish

| Task | Status | Notes |
|---|---|---|
| Scheduler for deadline sweeps | Not started | |
| WhatsApp Business API approval (Twilio/Meta) | Not started | Has its own onboarding timeline |
| SMS/email notification integration | Not started | |
| Consultant analytics dashboard | Not started | |
| Unified role-based app consolidation | Not started | Long-term target, not MVP |

## Phase 7 — Invoicing (Requirement #2)

| Task | Status | Notes |
|---|---|---|
| Confirm client eligibility/mandate status under current SRO | Not started | |
| Register with PRAL or licensed integrator | Not started | |
| Build Invoice Generation Service | Not started | |
| Sandbox integration testing | Not started | |
| Go-live after FBR clearance | Not started | |
| Immutable invoice archive (6-year retention) | Not started | |

## Open risks / not yet resolved

| Risk | Status |
|---|---|
| Legal/data-protection review of the whole platform | Not done |
| Single point of failure (one VM, no redundancy) | Accepted for MVP, revisit before scale |
| Google OAuth verification timeline unknown | Not started |
| No error monitoring/observability stack chosen (e.g., Sentry) | Not decided |
| No staging environment defined | Not decided |
| Row-level multi-tenancy / access control between consultants' client books | Not specified |
