---
name: company-formation
description: Use when forming, registering, or operationalizing a company or entity, including LLC/corporation formation, ownership/governance setup, registered-agent decisions, EIN/tax setup, business banking readiness, domain/Workspace identity, formation expenses, official portal blockers, and evidence-first launch governance.
---

# Company Formation

Use this skill to turn company formation into verified state, evidence, blockers,
and approval-gated next actions.

This skill is operational, not legal advice. For legal, tax, regulatory, or
jurisdiction-specific requirements, verify current facts against official
sources before giving instructions or acting.

## Default Operating Model

- Drive or equivalent durable docs hold evidence and field-by-field prep.
- Linear or equivalent issue tracker holds workstreams, blockers, owners, and
  next actions.
- Repos hold reusable contracts, scripts, templates, and plugin logic.
- Knox or the user's credential manager holds secrets. Do not put credentials in
  chat, docs, Linear, or memory.
- Filing portals, payments, credential changes, and official submissions require
  explicit action-time approval.

## Progressive Reveal

Start with three levels only:

1. Formation map:
   entity name, jurisdiction, owner intent, current stage, blockers, and next
   proof needed.
2. Workstream:
   name availability, registered agent, filing, EIN/tax, operating agreement,
   expenses, banking, identity/domain/Workspace, insurance/licensing, and
   launch governance.
3. Evidence/action:
   official source, observed state, evidence path, approval needed, exact next
   action.

Avoid broad checklists until the current verified state is known.

## Required Output Shape

Return this shape unless the user asks for another format:

```text
Formation surface:
Verified state:
Open blockers:
Approval needed:
Next action:
Evidence path:
```

## Formation State Model

Track formation as records with these fields:

- `company_name`
- `working_name`
- `jurisdiction`
- `entity_type`
- `purpose`
- `owners`
- `management_structure`
- `registered_agent`
- `principal_office`
- `mailing_address`
- `filing_portal`
- `filing_status`
- `tax_id_status`
- `operating_agreement_status`
- `licenses_permits_status`
- `insurance_status`
- `banking_status`
- `domain_workspace_status`
- `expense_ledger_status`
- `evidence_paths`
- `blockers`
- `next_action`
- `last_verified_at`

## Workstreams

Use these workstreams by default:

- `name-and-domain`: entity name, DBA, domain, social handles.
- `owners-and-governance`: owners, managers, authority, exit assumptions.
- `registered-agent`: agent choice, address, consent, renewal responsibility.
- `filing`: official portal, formation document, fees, submission status.
- `tax-and-ein`: EIN, state tax account, sales/use tax, payroll assumptions.
- `banking-and-money`: bank readiness, owner-paid expense ledger, reimbursements.
- `identity-and-ops`: Workspace, email, DNS, password manager, admin continuity.
- `licenses-insurance-compliance`: permits, insurance, regulated activity.
- `evidence-and-blockers`: proof paths, open blockers, escalation scripts.

## Approval Boundaries

Ask for explicit approval before:

- paying a fee;
- filing or submitting an official form;
- creating or changing credentials;
- using a stored secret;
- changing DNS, domain ownership, Workspace admin state, or billing;
- choosing a legal/tax position;
- contacting a government agency or registered agent on the user's behalf;
- publishing owner, address, or sensitive entity information.

Read-only verification and drafting can proceed without approval.

## Official Source Rule

When requirements may have changed, verify with current official sources. Prefer:

- secretary of state or equivalent entity office;
- state tax authority;
- IRS or national tax authority;
- city/county permit authority;
- registered-agent provider docs only for provider-specific steps;
- bank docs only for bank-specific requirements.

Say clearly when a fact is inferred or unverified.

## Blocker Handling

Distinguish these states:

- `not-started`: no evidence yet.
- `prepared`: draft or data ready, not submitted.
- `submitted`: official action sent, waiting on response.
- `blocked`: exact blocker known and next escalation identified.
- `verified`: official or directly observed evidence confirms state.

Do not call a step done because a doc exists.

For portal blockers, record:

- portal name;
- account email;
- account/user identifier if safe to store;
- date attempted;
- exact error or missing message;
- support URL/phone/email;
- escalation script;
- next check date.

## Evidence Hygiene

Keep durable notes short and current. Archive stale planning language once live
state exists.

Do not store:

- passwords;
- one-time codes;
- recovery codes;
- full government IDs;
- payment card details;
- private addresses unless necessary and approved.

Use metadata references such as `credential_alias` or `password_path`.

## Useful Next Moves

When the user is stuck, prefer one of:

- verify the official current state;
- create the formation dashboard;
- split vague setup into workstreams;
- draft the filing packet;
- build the owner-paid expense ledger;
- write the support escalation script;
- update Linear with current blocker and next action.
