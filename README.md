# Eidos Company Formation

Eidos Company Formation is a Codex plugin for turning entity setup from loose
admin work into verified state, evidence, blockers, and approval-gated next
actions.

The plugin is not a law firm, tax preparer, registered agent, or filing service.
It helps an agent coordinate work safely:

- identify the target entity, jurisdiction, owners, and purpose;
- verify current requirements from official sources before acting;
- keep Drive/docs as durable evidence;
- keep Linear as the blocker and workstream surface;
- keep owner-paid expenses separate until bank/accounting treatment is chosen;
- keep credentials and filing/payment actions behind explicit approval.

## Why This Exists

Tipsy Trailer and Eidos AGI exposed the same pattern:

1. The important work was not "make a checklist"; it was proving the current
   state.
2. Filing/account portals introduce blockers that should be tracked plainly.
3. Legal, tax, payment, and credential actions need action-time approval.
4. The useful output is an operating dashboard: current state, proof, blocker,
   next action.

## Included Skill

- `company-formation`: evidence-first formation workflow for LLCs and adjacent
  setup work.

## First Useful Prompt

```text
Use Eidos Company Formation to audit this company setup. Show current verified
state, missing evidence, blockers, and the next approval-gated action.
```

## Repo Status

Initial local plugin scaffold. Public catalog and package publishing can follow
after the skill contract is exercised on one or two real formation workflows.
