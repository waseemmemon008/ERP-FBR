# TaxFlow PK — Architecture

## 1. Full master architecture

```
     Client app (mobile/web/desktop)      Consultant portal (mobile/web/desktop)
                    |                                    |
                    └──────────────────┬─────────────────┘
                                        |
                        Backend API (FastAPI, REST)
                                        |
        ┌───────────────────────────────┼───────────────────────────────┐
        |                               |                               |
  MONITORING ENGINE              COMPLIANCE ENGINE               INVOICING ENGINE
  (Requirement #1)               (shared, both feed it)          (Requirement #2)
        |                               |                               |
  OAuth (Gmail/Graph)            Event store (append-only)      Invoice generation service
        |                               |                               |
  Webhook receiver                Status projection             PRAL / licensed integrator
        |                        (Compliance Status Board)             API client
  Ingestion queue                       |                               |
  (dedupe by Message-ID)          Scheduler (deadline sweep)     Response handler
        |                                                        (IRN, QR, signature)
  Archive worker                                                        |
  (raw → R2 storage)                                             Immutable invoice archive
        |                                                        (6-year retention)
  Extraction worker
  Regex → PDF/OCR → LLM
  → Confidence score
        |
  ≥0.8 → Event store
  <0.8 → Manual review
        |
        └───────────────────────────────┬───────────────────────────────┘
                                        |
                          Notification service
              WhatsApp (Twilio) · SMS (Twilio) · Email (SES) · Push (FCM)

        ┌───────────────────────────────────────────────────────────────┐
        |                         DATA LAYER                            |
        |  PostgreSQL (Oracle VM or Supabase)                           |
        |  Cloudflare R2 (raw email/PDF/invoice archive)                |
        |  Redis Streams (ingestion + processing + dead-letter queues)  |
        └───────────────────────────────────────────────────────────────┘
```

## 2. Ingestion pipeline detail

```
Client Mobile App (TaxFlow PK)      Tax Consultant Web Portal
                |                                    |
                └──────────────────┬─────────────────┘
                                    |
                    Backend API (REST/GraphQL)
                                    |
        ┌───────────────────────────┼───────────────────────────┐
        |                           |                           |
  Auth & Users              Client & Business           Email Connection
    Service                     Records                  Manager (OAuth)
        |                           |                           |
        └───────────────────────────┼───────────────────────────┘
                                    |
                    Gmail API / Microsoft Graph
                                    |
                          Webhook receiver
                                    |
                       Signature verification
                                    |
              Ingestion queue (SQS/Redis Streams)
                 − dedupe by Message-ID −
                                    |
                            Archive worker
              (raw email + attachments → object storage)
                                    |
                            Processing queue
                                    |
                            Extraction worker
        ┌───────────┬────────────┬───────────┬──────────────┐
      Regex      PDF text        OCR         LLM          Confidence
      filter      extract      fallback    extraction       scoring
        └───────────┴────────────┴───────────┴──────────────┘
                                    |
                    Versioned extraction output
              (parser_version, prompt_version,
                   llm_model, confidence, fields)
                                    |
        ┌───────────────────────────┴───────────────────────────┐
  confidence ≥ 0.8                                    confidence < 0.8
        |                                                        |
        v                                                        v
  Event store (append-only)  <───────────────────  Manual review queue
        |                                          (correction stored,
        |                                            feeds eval dataset)
        v
  Compliance engine (projections)
        ^                    ^
        |                    |
    Scheduler            Event replay
  (deadline sweep)
```

## 3. Multi-platform strategy

```
                        Shared core
        Next.js + design system, role-based routing
              (client view / consultant view)
                            |
        ┌───────────────────┼───────────────────┐
        |                   |                   |
      Web                Mobile              Desktop
  Deployed directly    Capacitor wrapper    Tauri wrapper
   no wrapper          native APIs          installable app
        |                   |                   |
        └───────────────────┼───────────────────┘
                            |
        All three call the same backend API
     One auth system, one database, role determines
              UI — not infrastructure
                            |
                            v
                Final unified application
        Single login, role switch: client or consultant
          Same install, different dashboard per role
```

## 4. Infra topology (self-hosted, free-tier path)

```
                      ┌─────────────────────────────────────────┐
                      │            Cloudflare (edge)             │
                      │   DNS · TLS · DDoS protection · Tunnel   │
                      └───────────────────┬───────────────────────┘
                                          │ outbound-only tunnel
                                          │ (no inbound port open)
                      ┌───────────────────▼───────────────────────┐
                      │        Oracle Cloud — Ampere A1 VM         │
                      │        (2 OCPU / 12 GB RAM, ARM)           │
                      │                                             │
                      │   cloudflared daemon                       │
                      │        │                                    │
                      │   ┌────▼─────┐  ┌───────────┐  ┌─────────┐ │
                      │   │ Backend  │  │  Postgres │  │  Redis  │ │
                      │   │   API    │  │ (primary  │  │ (queue) │ │
                      │   │          │  │  DB)      │  │         │ │
                      │   └────┬─────┘  └───────────┘  └────┬────┘ │
                      │        │                             │      │
                      │   ┌────▼─────────────────────────────▼───┐ │
                      │   │        Extraction workers             │ │
                      │   │   Regex → PDF/OCR → LLM → Confidence  │ │
                      │   └────────────────────────────────────────┘ │
                      └───────────────────┬───────────────────────┘
                                          │
                      ┌───────────────────▼───────────────────────┐
                      │   Cloudflare R2 (object storage)           │
                      │   Raw emails · PDF attachments · archives  │
                      └─────────────────────────────────────────────┘
```

**Known limitation**: single VM, no redundancy. Documented as an accepted MVP-stage risk in Rules.md — revisit before scaling past early client cohorts.
