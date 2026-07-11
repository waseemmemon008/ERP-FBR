# TaxFlow PK — Flows

## 1. Client onboarding flow

```
Client opens app
  → Enters NTN, CNIC, Email, Password, Name
  → Business Categorization Decision (Individual / Partnership / Private Co. / NGO)
  → System maps entity type → applicable tax authority
    (Federal-FBR, and/or Sindh-SRB, Punjab-PRA, KPK-KPRA, Balochistan-BRA)
  → Client clicks "Connect your email" → OAuth consent screen (Gmail/Outlook)
  → Token stored (encrypted), email_connections row created, status = active
  → First sync begins → "Sync Profile" triggers initial inbox scan
  → Client lands on dashboard, status = Pending (no data yet)
```

## 2. Email monitoring → compliance status flow

```
FBR/provincial authority sends email (OTP, notice, ATL update, CPR receipt)
  → Gmail/Outlook pushes webhook event to backend
  → Signature verified → event enqueued (deduped by Message-ID)
  → Archive worker stores raw email + attachments to R2, marks raw_emails.processed = false
  → Processing queue picks it up
  → Extraction worker:
      regex pre-filter (is this FBR-relevant?)
        → PDF text extraction (or OCR if scanned)
        → LLM structured extraction → JSON + confidence score
  → confidence ≥ 0.8:
      → Event: NoticeParsed → written to event store
      → Compliance engine recomputes projection → compliance_status updated
      → Event: ComplianceStatusChanged
      → Notification service triggers → Event: NotificationSent
  → confidence < 0.8:
      → Extraction marked pending_review, routed to Manual Review Queue
      → Consultant reviews → approves or corrects
      → If corrected: correction stored (original + corrected + reason)
      → Event: ManualCorrection → then ComplianceStatusChanged as above
```

## 3. Manual review flow

```
Consultant opens Review Queue
  → Sees extraction below confidence threshold, with original doc + parsed fields side by side
  → Approve as-is → extraction.status = auto_applied, feeds compliance engine
  → Correct and save → correction recorded (reviewer, original, corrected, reason, timestamp)
      → extraction.status = manual_applied
      → correction data also stored for future parser evaluation
  → Either path emits an event, updating the client's audit trail
```

## 4. Reprocessing flow (parser improvement)

```
New parser_version released (e.g., v2.5)
  → Identify archived emails processed under old version (e.g., v2.3)
  → Reprocess Request → Processing Queue (reprocess=true)
  → Extraction worker re-runs on archived raw email
  → New extraction created (new parser_version, new confidence)
  → Event: ReExtracted
  → If result changes client-facing status: Event: ComplianceStatusRecomputed
  → Original extraction retained, not overwritten — full history preserved
```

## 5. Deadline scheduler flow (proactive, not email-triggered)

```
Nightly/scheduled job runs
  → Scans compliance_status for upcoming deadlines (15th monthly sales tax,
     Sep 30 / Dec 31 income tax) per client's tax authority
  → For deadlines within alert window and status still Pending/In-Progress:
      → Event: DeadlineApproaching
      → Compliance engine may update status
      → Notification service sends reminder (WhatsApp/SMS/email/push)
```

## 6. Failure handling flow

```
Any queue stage fails (extraction error, OCR failure, API timeout)
  → Retry with exponential backoff, up to max retry count
  → If retries exhausted → message moved to Dead-Letter Queue
  → DLQ surfaced to admin/ops for manual triage — never silently dropped
  → Once resolved, message can be manually re-enqueued
```

## 7. Invoicing flow (Requirement #2, future)

```
Client is mandated for e-invoicing under current SRO
  → Client (or consultant) registers Digital Invoicing on Iris, selects
     integration mode and picks PRAL or a named licensed integrator
  → Integrator issues API credentials → provisioned into integrator_credentials
     (encrypted, environment = sandbox)
  → Your Invoice Generation Service builds JSON payload per sale
  → Transmitted via sandbox API → validated
  → After FBR clearance, environment flipped to production
  → Each invoice transmitted in real time → response includes IRN, QR code,
     digital signature → stored in invoices table, immutable
  → Records retained 6 years, available for Inland Revenue audit access
```
