# TaxFlow PK — Design (UI/UX)

## 1. Design language

- **Palette**: navy (deep blue) for structural elements/headers, teal/green for compliance-positive and status states, warm gray-cream neutral background. Reads as trustworthy and institutional without feeling cold or bureaucratic.
- **Typography**: single clean sans-serif (Inter or equivalent) across every surface — mobile, web, desktop.
- **Tone**: information-dense but uncluttered. Consultants scan many clients at once; clients want reassurance in one glance.

## 2. Client app screens (mobile / web / desktop — same component set)

**Onboarding**
1. NTN/CNIC + basic info
2. Entity type selection — Individual / Partnership / Private Co. / NGO — large tappable cards, not a dropdown
3. Email connection — single prominent "Connect your email" button → OAuth consent, with plain-language consent copy above it
4. Confirmation + first-sync-in-progress state

**Home dashboard**
- Single, large, color-coded compliance status card (Active / Attention needed / Overdue) — the one thing a client should understand in two seconds
- Upcoming deadline countdown
- Recent notices feed (card per notice)
- Bottom nav: Home / Notices / Documents / Profile

**Notice detail**
- Parsed fields (amount, deadline, tax year) shown clearly
- Link to original document
- If flagged for manual review: "Your consultant is verifying this" state instead of showing a possibly-wrong number

## 3. Consultant portal screens (mobile / web / desktop — same component set)

**Compliance Status Board**
- Kanban: Pending → In-Progress → Ready for Review → Submitted
- Each card: client name, entity type, tax authority, days-to-deadline pill
- Drag-and-drop status override → logged as an event with the consultant as actor

**Client detail view**
- Left: profile, entity type, connected-email status (with reconnect prompt if OAuth expired)
- Center: full event timeline rendered as a human-readable audit trail
- Right: quick actions (send reminder, mark reviewed, add note)

**Manual Review Queue**
- Original email/PDF (left) vs. editable extracted fields (right)
- One-click "Approve as-is" or "Correct and save" — corrections silently populate the evaluation dataset

**Analytics dashboard**
- Parser accuracy trend by `parser_version`
- Portfolio-wide compliance rate (on-time vs. overdue)
- Notice volume by tax authority

## 4. Cross-platform consistency rules

- One shared component library (buttons, cards, status badges, Kanban board) built once in the web codebase, reused verbatim in Tauri/Capacitor wrappers.
- Responsive-first: layouts must hold from a 380px phone screen to a resizable desktop window, since the same codebase serves both.
- Status changes always show who/what caused them — never ambiguous attribution.

## 5. Trust principles (non-negotiable)

- Never show a client a number the system isn't confident about — low-confidence extractions stay invisible client-side until a human confirms them.
- The event timeline is the trust mechanism — both apps expose "why does my status say this," not a black box.
- Consistent visual language across all six app targets so switching devices feels like the same product.
