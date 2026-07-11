# TaxFlow PK — Technical Specification

See `Architecture.md` for full diagrams and `Schema.md` for the database. This document covers stack decisions and their rationale.

## 1. Frontend stack

| Surface | Technology | Rationale |
|---|---|---|
| Client mobile | React Native | Existing investment, native performance |
| Client web | Next.js | Shares design system/components with mobile via a common package |
| Client desktop | Tauri (wraps the Next.js web app) | Small binary, near-zero incremental frontend work over the web build |
| Consultant web | Next.js | Core existing surface |
| Consultant mobile | Capacitor (wraps the Next.js web app) | Native push/camera/biometrics without a separate codebase |
| Consultant desktop | Tauri (wraps the same Next.js web app) | Tray icon, native alerts |
| Design system | Tailwind CSS + shared React component package | One source of truth across all six targets |

## 2. Backend stack

| Layer | Technology | Rationale |
|---|---|---|
| API framework | FastAPI (Python) | Same language as OCR/LLM/PDF extraction workers, avoids a language split |
| Auth | OAuth2 (Gmail API, Microsoft Graph) for email access; JWT for app sessions | No password custody for client email |
| Queue | Redis Streams | Decouples webhook receipt from processing; supports dead-letter pattern |
| Worker runtime | Python (Celery or lightweight custom consumers) | PDF parsing, OCR, LLM calls, invoice generation |
| Database | PostgreSQL | Relational integrity + JSONB for evolving extraction payloads |
| Object storage | Cloudflare R2 | Zero egress cost — critical since raw archives get read repeatedly for audit |
| OCR | Tesseract (self-hosted) | No per-call cost, ARM-compatible |
| LLM extraction | Claude API, structured JSON output | Resilient to notice template drift, better than pure regex |
| Notifications | Twilio (WhatsApp + SMS), AWS SES, FCM | Industry-standard, well-documented |
| Invoicing (Req #2) | PRAL API or licensed integrator | Only sanctioned path for e-invoicing — see Rules.md |

## 3. Infrastructure

| Component | Technology | Cost |
|---|---|---|
| Compute | Oracle Cloud Always Free — Ampere A1 (2 OCPU/12GB, current 2026 allocation) | $0 |
| Ingress | Cloudflare Tunnel — outbound-only, no inbound ports opened | $0 |
| DNS/TLS/DDoS | Cloudflare free plan | $0 |
| Backups | Nightly `pg_dump` → R2/Backblaze B2 | ~$0–2/mo |
| CI/CD | GitHub Actions | Free tier |
| Monitoring | Uptime Robot + Oracle metrics | $0 |
| Managed alternative | Supabase Pro ($25/mo) | Trades cost for automatic backups/patching — reconsider once revenue justifies it |

**Known single point of failure**: one VM, no redundancy. Acceptable for MVP; revisit before scaling past a few hundred active clients or once uptime SLAs matter commercially.

## 4. Ingestion pipeline (Requirement #1)

```
Gmail/Outlook webhook → signature verification → Redis queue (dedupe by Message-ID)
  → Archive worker (raw email + attachments → R2)
  → Processing queue
  → Extraction worker: regex filter → PDF text/OCR → LLM extraction → confidence score
  → confidence ≥ 0.8 → Event store
  → confidence < 0.8 → Manual review queue → correction stored → Event store
  → Compliance engine (projection) → Notification service
Failures at any stage → retry with backoff → dead-letter queue → human triage
```

## 5. Invoicing pipeline (Requirement #2, future)

```
Client mandated for e-invoicing → registers integrator (PRAL/private) on Iris
  → API credentials provisioned → your Invoice Generation Service builds JSON payload
  → sandbox testing → FBR clearance → production transmission
  → Response handler captures IRN + QR + signature → Immutable invoice archive (6yr retention)
```

## 6. Non-functional requirements

- Webhook endpoints must respond fast (verify signature, enqueue, return 200) — slow/failing endpoints risk provider-side subscription suspension.
- All OAuth and integrator tokens encrypted at the application level before persisting.
- Idempotent processing via Message-ID dedupe (both Gmail Pub/Sub and MS Graph are at-least-once delivery).
- Event store is append-only; all derived views (status, analytics) are rebuildable projections.
- 6-year retention on archived documents, events, and invoices.
