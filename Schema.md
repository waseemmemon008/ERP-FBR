# TaxFlow PK — Database Schema

PostgreSQL. JSONB used where payload shape needs to evolve without migrations.

## 1. Core identity

```sql
users (
  id            UUID PRIMARY KEY,
  name          TEXT NOT NULL,
  email         TEXT UNIQUE NOT NULL,
  phone         TEXT,
  role          TEXT NOT NULL CHECK (role IN ('client','consultant','admin')),
  created_at    TIMESTAMPTZ DEFAULT now()
);

clients (
  id             UUID PRIMARY KEY,
  user_id        UUID REFERENCES users(id),
  business_name  TEXT NOT NULL,
  entity_type    TEXT NOT NULL CHECK (entity_type IN
                   ('individual','partnership','private_co','ngo')),
  ntn            TEXT,
  cnic           TEXT,
  tax_authority  TEXT NOT NULL,  -- FBR / SRB / PRA / KPRA / BRA
  onboarded_at   TIMESTAMPTZ DEFAULT now()
);
```

## 2. Requirement #1 — monitoring

```sql
email_connections (
  id                    UUID PRIMARY KEY,
  client_id             UUID REFERENCES clients(id),
  provider              TEXT CHECK (provider IN ('gmail','outlook','imap')),
  oauth_access_token    TEXT NOT NULL,   -- encrypted at application level
  oauth_refresh_token   TEXT NOT NULL,   -- encrypted at application level
  status                TEXT CHECK (status IN ('active','revoked','expired')),
  connected_at          TIMESTAMPTZ DEFAULT now(),
  last_synced_at        TIMESTAMPTZ
);

raw_emails (
  id             UUID PRIMARY KEY,
  client_id      UUID REFERENCES clients(id),
  message_id     TEXT UNIQUE NOT NULL,   -- dedupe key
  sender         TEXT,
  subject        TEXT,
  received_at    TIMESTAMPTZ,
  storage_path   TEXT NOT NULL,          -- R2 object key
  has_attachments BOOLEAN DEFAULT false,
  processed      BOOLEAN DEFAULT false
);

attachments (
  id             UUID PRIMARY KEY,
  raw_email_id   UUID REFERENCES raw_emails(id),
  filename       TEXT,
  storage_path   TEXT NOT NULL,
  mime_type      TEXT,
  ocr_required   BOOLEAN DEFAULT false
);

extractions (
  id               UUID PRIMARY KEY,
  raw_email_id     UUID REFERENCES raw_emails(id),
  parser_version   TEXT NOT NULL,
  prompt_version   TEXT NOT NULL,
  llm_model        TEXT,
  confidence       FLOAT NOT NULL,
  extracted_json   JSONB NOT NULL,
  status           TEXT CHECK (status IN
                     ('auto_applied','pending_review','manual_applied','rejected')),
  created_at       TIMESTAMPTZ DEFAULT now()
);

corrections (
  id                     UUID PRIMARY KEY,
  extraction_id          UUID REFERENCES extractions(id),
  reviewer_id            UUID REFERENCES users(id),
  original_extraction    JSONB NOT NULL,
  corrected_extraction   JSONB NOT NULL,
  correction_reason      TEXT,
  reviewed_at            TIMESTAMPTZ DEFAULT now()
);
```

## 3. Shared compliance layer (event sourcing)

```sql
events (   -- append-only, never updated or deleted
  id            UUID PRIMARY KEY,
  client_id     UUID REFERENCES clients(id),
  event_type    TEXT NOT NULL CHECK (event_type IN (
                  'EmailReceived','NoticeParsed','ManualCorrection',
                  'ReExtracted','DeadlineApproaching',
                  'ComplianceStatusChanged','NotificationSent')),
  payload       JSONB NOT NULL,
  actor_id      UUID REFERENCES users(id),  -- null if system-generated
  occurred_at   TIMESTAMPTZ DEFAULT now()
);

compliance_status (   -- projection, rebuildable by replaying events
  client_id        UUID PRIMARY KEY REFERENCES clients(id),
  current_status   TEXT CHECK (current_status IN
                     ('pending','in_progress','ready_for_review','submitted')),
  atl_status        TEXT,
  last_notice_at    TIMESTAMPTZ,
  next_deadline     DATE,
  updated_at        TIMESTAMPTZ DEFAULT now()
);

notifications (
  id           UUID PRIMARY KEY,
  client_id    UUID REFERENCES clients(id),
  channel      TEXT CHECK (channel IN ('whatsapp','sms','email','push')),
  message      TEXT,
  status       TEXT CHECK (status IN ('sent','failed','delivered')),
  sent_at      TIMESTAMPTZ DEFAULT now()
);
```

## 4. Requirement #2 — invoicing (added later, same schema family)

```sql
invoices (
  id                  UUID PRIMARY KEY,
  client_id           UUID REFERENCES clients(id),
  invoice_json         JSONB NOT NULL,
  irn                  TEXT,
  qr_code              TEXT,
  digital_signature    TEXT,
  status               TEXT CHECK (status IN
                         ('draft','sandbox','submitted','failed')),
  submitted_at         TIMESTAMPTZ
);

integrator_credentials (
  id                UUID PRIMARY KEY,
  client_id         UUID REFERENCES clients(id),
  integrator        TEXT CHECK (integrator IN ('PRAL','other')),
  api_token         TEXT NOT NULL,  -- encrypted at application level
  environment       TEXT CHECK (environment IN ('sandbox','production')),
  provisioned_at    TIMESTAMPTZ DEFAULT now()
);
```

## 5. Indexing notes

- `raw_emails.message_id` — unique index, primary dedupe mechanism.
- `events(client_id, occurred_at)` — composite index, since the audit timeline and projection rebuild both query by client ordered by time.
- `extractions(parser_version)` — index to support targeted reprocessing queries.
- `compliance_status.next_deadline` — index to support the scheduler's nightly deadline sweep.

## 6. Design principles

- `events` is the single source of truth. Never update or delete rows in it.
- `compliance_status` and any dashboards/analytics are projections — always rebuildable by replaying `events` in order.
- Every extraction carries `parser_version` + `prompt_version` + `llm_model`, enabling targeted reprocessing without touching unaffected records.
- `corrections` doubles as a labeled evaluation dataset for measuring parser accuracy over time.
- All token fields (`oauth_access_token`, `oauth_refresh_token`, `api_token`) must be encrypted at the application level before insert — never stored plaintext, even though the column itself is just `TEXT`.
