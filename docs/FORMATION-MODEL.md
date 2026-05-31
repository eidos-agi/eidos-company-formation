# Formation Model

This model is for a small-business or startup formation workflow where agents
can help, but official side effects remain approval-gated.

## State Machine

| State | Meaning | Proof |
| --- | --- | --- |
| `not-started` | No reliable evidence exists. | Empty dashboard row or no source found. |
| `prepared` | Drafts or field values are ready. | Draft filing packet, owner decision, or reviewed form. |
| `submitted` | An official action was sent. | Portal receipt, confirmation number, or sent support request. |
| `blocked` | Progress is stopped by a named condition. | Error message, missing email, unavailable credential, or unresolved decision. |
| `verified` | The state is confirmed by an official or directly observed source. | Official portal, government record, email receipt, DNS/API state, or bank/vendor confirmation. |

## Core Records

### Formation Dashboard

| Field | Purpose |
| --- | --- |
| `company_name` | Legal name or proposed legal name. |
| `jurisdiction` | State/country where the entity is formed. |
| `entity_type` | LLC, corporation, nonprofit, partnership, or other. |
| `owner_intent` | Who owns the entity and why. |
| `management` | Member-managed, manager-managed, directors/officers, etc. |
| `current_stage` | One state from the state machine. |
| `blocker` | The exact blocking condition, if any. |
| `next_action` | The smallest action that changes state. |
| `approval_needed` | Payment, filing, credential, legal/tax decision, or none. |
| `last_verified_at` | Timestamp or date of latest direct verification. |
| `evidence_path` | Drive path, issue link, local repo path, or official URL. |

### Expense Ledger

Owner-paid setup costs should be captured before a bank account exists.

| Field | Purpose |
| --- | --- |
| `date` | Purchase/payment date. |
| `payer` | Person/entity who paid. |
| `vendor` | Vendor or government office. |
| `amount` | Amount paid. |
| `currency` | Currency code. |
| `category` | Filing, registered agent, domain, Workspace, legal, tax, other. |
| `business_purpose` | Why this belongs to the entity. |
| `receipt_path` | Evidence location. |
| `treatment_pending` | Reimbursement, contribution, loan, or unknown. |

### Blocker

| Field | Purpose |
| --- | --- |
| `system` | Portal/vendor/government office. |
| `account_email` | Login or contact email, if safe. |
| `safe_identifier` | Non-secret account identifier. |
| `observed_at` | When the blocker was observed. |
| `symptom` | Exact error or missing state. |
| `impact` | What cannot proceed. |
| `next_escalation` | Support request, phone call, retry date, or owner decision. |
| `evidence_path` | Screenshot, email, note, or issue. |

## Workstream Order

1. Owner intent and management authority.
2. Name/jurisdiction/entity type.
3. Registered agent and address.
4. Filing packet.
5. Filing submission.
6. EIN/tax accounts.
7. Operating agreement and governance docs.
8. Bank readiness and setup expense ledger.
9. Domain, Workspace, DNS, and password manager.
10. Licenses, insurance, and launch compliance.

The order can change, but every change should name the reason.
