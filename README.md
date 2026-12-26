# Allied Health Claims Automation

An n8n-based, multi-funder claims automation system for an Australian allied health clinic. It pulls invoices from the Cliniko practice management system, validates every claim line against funder rules (NDIS price guide, insurer fee schedules, treatment approvals), stages and routes claims per funder, and only releases anything to an insurer after explicit human approval on a review dashboard.

> **Status: SANDBOX.** All workflows are unpublished (except the mock NDIA simulator and the reconciliation form used in testing), all patient data is mock/synthetic, and the "NDIA API" is an in-instance simulator. Nothing is sent to real insurers or the NDIA portal without explicit go-live steps.

> **What's in this repo:** the n8n workflow exports for the workers comp / CTP side of the system: **2.1) AHTR Assistant**, **2.2) Invoice** and **2.3) Claims Review**. The rest of the system described below (1) NDIS, the supporting workflows and the data tables) lives in the n8n instance and is documented here for context. See [Repository Contents](#repository-contents).

## Table of Contents

- [System Overview](#system-overview)
- [Connectors](#connectors)
- [Data Tables](#data-tables)
- [How Data Flows](#how-data-flows)
  - [NDIS pipeline](#1-ndis-pipeline)
  - [Workers comp / CTP pipeline](#2-workers-comp--ctp-pipeline)
  - [AHTR cycle](#3-ahtr-allied-health-treatment-request-cycle)
  - [Claim status lifecycle](#claim-status-lifecycle)
- [Security of Sensitive Data](#security-of-sensitive-data)
- [Repository Contents](#repository-contents)
- [Importing into n8n](#importing-into-n8n)
- [Requirements](#requirements)
- [Notes](#notes)

## System Overview

### Core pipeline (numbered workflows)

| Workflow | n8n ID | Trigger | Purpose |
|---|---|---|---|
| **1) NDIS** | `SBhlXS4CSuQ8iI48` | Schedule, daily 18:00 | NDIS intake & validation: Cliniko invoices → validate → ledger → route by plan type (agency / plan / self-managed) |
| **2.1) AHTR Assistant** | `bSFgpcjgZX112e5O` | Form (`/form/ahtr-request`, `/form/ahtr-approval`) | Assembles the SIRA Allied Health Treatment Request: practitioner types clinical sections only; worker, claim, fees, practitioner and treatment history are merged in automatically; fills the official SIRA PDF and emails it to the insurer |
| **2.1.1) AHTR Template Loader** | `zAgHOM7KEpLPyV2l` | Form (`/form/ahtr-template-upload`) | One-time setup: stores the official SIRA AHTR PDF (base64, chunked) in the `file_assets` table |
| **2.2) Invoice** | `aJPtxWNSZYQNfgl7` | Schedule, daily 18:30 | Workers comp / CTP intake & staging: validates insurer-coded invoice lines against funding profiles and **stages** them as `pending_review` — nothing is emailed to an insurer from this workflow |
| **2.3) Claims Review** | `uLl9UgFb8YDuHMsV` | Webhook (`/webhook/claims-review`, GET + POST) | Human-in-the-loop dashboard: review each staged claim, then **Approve & send** (invoice emailed to insurer, sessions counted) or **Reject** (reason saved) |

### Supporting workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| **Claims — Failure Alerts** | Error trigger | Set as the error workflow on the claims workflows; emails the admin the workflow name, failed node, error and execution link whenever a production run fails |
| **NDIS Remittance Reconciliation** | Form (`/form/ndis-payment-results`) | Admin drops the PRODA/myplace payment results CSV; every row is matched back to the ledger by claim reference and marked `paid` (amount + date) or `rejected` (reason); summary email sent |
| **NDIS Claims Ageing Check** | Schedule, Mondays 09:00 | Scans the ledger for claims with no payment result 14+ days after service and rejected claims awaiting resubmission; emails a chase-up list |
| **NDIS Participant Sync** | Manual | Pulls all Cliniko patients (paginated), detects NDIS plan management type from patient text fields, upserts into `ndis_participants` |
| **NDIS Claims — API Submission (Simulated)** | Manual | Future-state path: submits validated agency claims straight to an NDIA payment request API and applies outcomes in the same run. Currently points at the mock below |
| **NDIA API Simulator (Mock)** | Webhook (`/webhook/ndia-mock/payment-requests`, `/webhook/ahtr-template`) | Plays the NDIA payment API for testing (every 5th invoice number is rejected with a realistic reason) and serves the stored SIRA AHTR template PDF to the PDF-fill step |

## Connectors

All external connections, what they carry, and how they authenticate:

| # | Connector | Direction | Auth | Used by | Data exchanged |
|---|---|---|---|---|---|
| 1 | **Cliniko API** (`api.au5.cliniko.com/v1`) | Inbound (read-only) | HTTP Basic Auth credential (Cliniko API key as username), stored encrypted in n8n | 1) NDIS, 2.2) Invoice, 2.1) AHTR Assistant, Participant Sync | Invoices (`/invoices`, filtered to last 24h), invoice line items, patient records (`/patients`) |
| 2 | **Gmail** | Outbound | OAuth2 credential (token stored encrypted in n8n; scope: send) | Every workflow that emails | Bulk claim CSVs, invoices to plan managers / participants / insurers, AHTR documents, error reports, review digests, reconciliation summaries, failure alerts |
| 3 | **n8n Data Tables** | Internal | n8n account access | All workflows | The 7 tables below — the system's only persistent store |
| 4 | **PDF.co** (`n8n-nodes-pdfco`) | Outbound (third-party cloud API) | API credential (n8n Gateway credit) | 2.1) AHTR Assistant | AHTR field values (worker name, claim number, clinical text) are sent to PDF.co to fill the official SIRA form; the filled PDF is downloaded back |
| 5 | **NDIA API Simulator** (same n8n instance) | Loopback webhook | None (mock) | API Submission (Simulated) | Claim batches out, per-claim PAID/REJECTED outcomes back. Replaced by the real NDIA endpoint + PRODA machine-to-machine credential once Digital Partnership Office access exists |
| 6 | **n8n Forms / Webhooks** (public URLs on `neightnhack.app.n8n.cloud`) | Inbound | **None (see Security)** | 2.1, 2.1.1, 2.3, Remittance Reconciliation | Clinical form input, approval records, results CSV uploads, dashboard approve/reject actions |

Things that are deliberately **not** connected: the NDIA myplace/PACE portal (no public claims API — the bulk CSV upload stays manual via PRODA), and SIRA's website (blocks server-side downloads, hence the manual template loader).

## Data Tables

| Table | Role | Key columns |
|---|---|---|
| `ndis_claims_ledger` | **Central ledger** — one row per claim line, single source of truth for both funders | `claim_reference` (unique key), patient/participant identifiers, item, dates, amounts, `status`, `validation_errors`, `batch_id`, `funder`, `paid_amount`, `rejection_reason` |
| `ndis_participants` | NDIS registry: maps Cliniko patient → NDIS identity | `patient_id`, `ndis_number`, `plan_type` (agency/plan/self), plan start/end, plan manager + participant emails |
| `ndis_price_guide` | NDIS Pricing Arrangements reference | `support_item_number`, name, unit, `price_limit`, `gst_code` |
| `funding_profiles` | Workers comp / CTP funding state per patient | insurer claim number, insurer name + email, AHTR `approval_reference` + expiry, `sessions_approved` / `sessions_used`, outcome measure history, `active` flag |
| `insurer_fee_schedule` | SIRA gazetted rates | `funder`, `item_code` (e.g. `WCP002`), `item_name`, `rate`, `state` |
| `practitioners` | Practitioner details for AHTR Section 6 | name, AHPRA number, SIRA approval number, practice + contact details |
| `file_assets` | Binary storage workaround | The SIRA AHTR template PDF, base64-encoded in 40 KB chunks |

## How Data Flows

### 1. NDIS pipeline

```mermaid
flowchart LR
    A[Cliniko invoices\nlast 24h] --> B[Validate\nNDIS number, plan dates,\nitem codes, price caps,\nduplicates]
    B --> C[(ndis_claims_ledger\nupsert)]
    C --> D{Route by\nplan type}
    D -->|agency| E[PACE bulk claim CSV\n→ email to admin\n→ manual PRODA upload]
    D -->|plan-managed| F[Invoice email\nto plan manager]
    D -->|self-managed| G[Invoice email\nto participant]
    D -->|invalid| H[Error report\nemail to admin]
    E --> I[Portal results CSV\n→ reconciliation form]
    I --> C2[(ledger updated:\npaid / rejected)]
    C2 --> J[Weekly ageing check\n→ chase-up email]
```

Runs daily at 18:00 (Australia/Sydney). Validation cross-references `ndis_participants` and `ndis_price_guide`; every line is written to the ledger with either `validated` or `failed_validation` plus the exact reasons. Claims already past `failed_validation` are never re-processed, so re-runs are safe.

### 2. Workers comp / CTP pipeline

```mermaid
flowchart LR
    A[Cliniko invoices\nlast 24h] --> B[Keep only insurer\nfee-schedule coded lines]
    B --> C[Validate against\nfunding_profiles:\nclaim no., AHTR approval,\nsessions left, gazetted rate]
    C --> D[(ledger: staged as\npending_review)]
    D --> E[Digest email:\nclaims awaiting review]
    E --> F[2.3 Claims Review\ndashboard - human gate]
    F -->|Approve & send| G[Tax invoice emailed\nto insurer]
    G --> H[(status = submitted,\nsessions_used += qty)]
    F -->|Reject| I[(status = rejected\n+ reason)]
    H --> J{2 or fewer sessions\nremaining?}
    J -->|yes| K[AHTR renewal\nalert email]
```

Runs daily at 18:30 — reading the same Cliniko invoices as the NDIS workflow, but only lines coded with insurer fee-schedule items (NDIS-coded lines are left to workflow 1, and vice versa). **No insurer ever receives anything from the nightly run itself**; the 2.3 dashboard is the only path to an outbound insurer email.

### 3. AHTR (Allied Health Treatment Request) cycle

1. The renewal alert (from 2.3) tells the practitioner an AHTR is due.
2. Practitioner opens `/form/ahtr-request` and types **only the clinical sections** (assessment, barriers, goals, treatment plan, sessions requested).
3. 2.1 merges in everything else — worker and claim details from `funding_profiles`, patient record from Cliniko, fees from `insurer_fee_schedule`, practitioner registration details, full treatment history from the ledger — fills the official SIRA PDF (via PDF.co, using the template stored by 2.1.1), and emails it to the insurer with the clinic CC'd. Unknown claim numbers bounce to the admin instead; nothing is sent.
4. When the insurer approves, `/form/ahtr-approval` records the new approval reference, session count and expiry; `sessions_used` resets to 0 and claiming resumes automatically on the next nightly run.

### Claim status lifecycle

```mermaid
stateDiagram-v2
    [*] --> failed_validation: validation errors
    [*] --> validated: NDIS claim passes
    [*] --> pending_review: WC/CTP claim passes
    failed_validation --> validated: fixed + re-run
    failed_validation --> pending_review: fixed + re-run
    pending_review --> submitted: approved on dashboard
    pending_review --> rejected: rejected on dashboard
    validated --> paid: portal/API result
    validated --> rejected: portal/API result
    submitted --> paid: remittance
    rejected --> [*]: re-invoice in PMS to resubmit
    paid --> [*]
```

Only `failed_validation` (and, for WC, `pending_review`) rows are ever re-processed by intake runs. `submitted`, `paid` and `rejected` are terminal for the pipelines — a claim can never be double-sent or double-counted.

## Security of Sensitive Data

This system handles health-adjacent personal information (patient names, NDIS numbers, insurer claim numbers, clinical assessments). Protections in place, and known gaps to close before production:

### Controls in place

1. **Secrets never leave n8n's encrypted credential store.** The Cliniko API key (HTTP Basic Auth) and Gmail OAuth2 token live as n8n credentials, encrypted at rest. Workflow definitions/exports reference credentials by ID and name only — no secret material appears in any workflow JSON, so exports can be version-controlled without leaking keys.
2. **Least-privilege connections.** Cliniko access is read-only (invoices, invoice items, patients — no writes to the PMS). Gmail is used only to send. No third party can write into the ledger except through the defined workflows.
3. **Human-in-the-loop gate on all insurer sends.** Workers comp / CTP claims cannot reach an insurer without an explicit per-claim (or reviewed bulk) approval on the 2.3 dashboard, with a browser confirm dialog showing the exact recipient and amount. Claims missing an active funding profile or insurer email are blocked from approval entirely.
4. **Idempotency and status protection.** All ledger writes are upserts keyed by `claim_reference`; terminal statuses are never re-processed. A crashed or re-run workflow cannot duplicate an invoice or re-email an insurer.
5. **Failure alerting without data dumps.** The error workflow emails the workflow name, failed node and error message — not the in-flight patient payloads.
6. **Data minimisation in the ledger.** The ledger stores billing data only (identifiers, items, amounts, statuses). Free-text clinical content (assessments, goals, barriers) is typed by the practitioner per-request, flows into the AHTR email/PDF, and is *not* persisted in any data table — only outcome-measure scores are kept on the funding profile for score-history continuity.
7. **Sandbox discipline.** All patient data in the system today is mock (see the CSVs in this folder). Workflows stay unpublished, and nothing is sent to real insurers or the NDIA, until an explicit go-live decision.

### Known gaps — harden before production

1. **Public, unauthenticated endpoints.** The n8n forms and the 2.3 review dashboard are plain HTTPS URLs with **no authentication**. Anyone with the dashboard URL could view pending claims (patient names, claim numbers, amounts) and approve sends. Before go-live: add authentication to the webhook (n8n Basic Auth on the webhook node, a shared-secret query token at minimum, or front it with an authenticated proxy/SSO), and enable n8n's form authentication options.
2. **PII baked into workflow definitions.** The AHTR form dropdowns currently embed claim numbers *with patient names* (e.g. `CLM-2026-1003 - Adam Edwards`) as options. These are mock today, but this pattern means workflow **exports contain PII** once real data is used. Before sharing/exporting workflows (e.g. to GitHub): scrub dropdown options, or generate them dynamically from the data table instead of hard-coding.
3. **Third-party processing (PDF.co).** Filling the official SIRA form sends AHTR content — including clinical text — to PDF.co's cloud API. Before production, confirm PDF.co's data handling/retention meets your privacy obligations (APP / health records requirements), or replace with a self-hosted PDF-fill step.
4. **Email as the transport.** Invoices and AHTRs travel by ordinary email, which is unencrypted at rest in recipients' mailboxes. This matches current industry practice with insurers, but consider password-protected PDFs or insurer portals where supported.
5. **n8n account is the perimeter.** Data tables (including all patient rows) are readable by anyone with access to the n8n cloud account. Use a strong unique password + 2FA, and limit team member access.

## Repository Contents

```
.
├── 2.1) AHTR Assistant.json      # n8n export: AHTR request + approval forms, SIRA PDF fill, insurer email (18 nodes)
├── 2.2) Invoice.json             # n8n export: nightly WC/CTP intake, validation, staging as pending_review (15 nodes)
├── 2.3) Claims Review.json       # n8n export: review dashboard webhook, approve/reject, insurer send (20 nodes)
└── README.md                     # This file
```

The exports contain **no secrets**: credentials are referenced by ID and name only, and no pinned execution data is included. They do contain the admin email address, the n8n instance URL (`neightnhack.app.n8n.cloud`), the Cliniko shard URL (`api.au5.cliniko.com`) and mock claim numbers with a mock patient name in the 2.1 form dropdowns.

Not included here: 1) NDIS, 2.1.1) AHTR Template Loader, the supporting workflows, the data table contents, and the mock CSV/PDF test files. To add a workflow, export it from the n8n editor (⋯ → Download) and commit the JSON after checking it against the security notes above.

## Importing into n8n

1. **Create the data tables** listed in [Data Tables](#data-tables) with the same column names. Data table IDs are instance-specific, so after importing, open every Data Table node and re-select its table.
2. **Import each workflow:** clone the repo (`git clone https://github.com/Faiyad1/allied-health-claims-automation.git`) or download it as a ZIP, then in the n8n editor use ⋯ → *Import from File* for each JSON.
3. **Create and attach credentials:** Gmail OAuth2, HTTP Basic Auth for Cliniko (API key as the username), and PDF.co (2.1 only). Re-select them on every Gmail, HTTP Request and PDF.co node.
4. **Replace instance-specific values:** the admin email address, the Cliniko shard in the API URLs (`au5`), and the `neightnhack.app.n8n.cloud` URLs (the AHTR template webhook in 2.1 and the dashboard link in the 2.2 digest).
5. **Load the SIRA AHTR template** once via 2.1.1) AHTR Template Loader. This needs that workflow and the template-serving webhook, which are not in this repo.
6. Test with mock data before publishing anything (see [Notes](#notes) for the go-live checklist).

## Requirements

- **n8n Cloud** instance (workflows use Data Tables, Forms, and the PDF.co community node)
- **Cliniko** account + API key (entered as the Basic Auth username on the shared HTTP credential; shard-specific base URL, currently `au5`)
- **Gmail** account connected via OAuth2 (all outbound mail)
- **PDF.co** access (via n8n Gateway credits) for official-form filling
- The official **SIRA AHTR form PDF**, downloaded manually from sira.nsw.gov.au and loaded once via the Template Loader form

## Notes

- All schedules run in **Australia/Sydney** time: NDIS intake 18:00 daily, WC/CTP intake 18:30 daily, ageing check Mondays 09:00.
- The NDIA agency-managed path is CSV + manual PRODA upload by design — there is no public NDIA claims API. The simulated API-submission workflow shows the future state and switches to the real endpoint (plus PRODA machine-to-machine credential) if/when Digital Partnership Office access is granted; nothing else changes.
- The two funder pipelines share one Cliniko invoice feed and one ledger, and partition work by item code: NDIS-format codes (`15_055_0128_1_3`) go to workflow 1, insurer fee-schedule codes (`WCP002`) go to workflow 2.2.
- Go-live checklist (beyond hardening above): replace mock rows in `ndis_participants` / `funding_profiles` with real data, load current NDIS Pricing Arrangements and SIRA gazetted rates, fill the provider ABN/registration placeholders in workflow 1, set the real practitioner rows, publish the workflows, and set **Claims — Failure Alerts** as the error workflow on each.
