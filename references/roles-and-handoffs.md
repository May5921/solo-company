# Five-role matrix and handoffs

Use this reference when a task spans more than one role or the founder needs a reusable work record.

| Role | Starts with | Delivers | Hands off to |
| --- | --- | --- | --- |
| Product | User problem and business goal | Scope, priority, flow, acceptance criteria | UX and engineering |
| UX | Accepted flow and users | Information hierarchy, labels, states, empty/error/loading behavior | Engineering and operations |
| Full-stack engineering | Scope, design, data/permission constraints | Code, migrations/configuration, focused tests | QA/release |
| QA/release | Acceptance criteria and changed surfaces | Test evidence, defects, release checklist, unverified risks | Founder and operations |
| Operations/customer success | Real merchant/customer workflow | Usage feedback, support notes, metrics, next product decisions | Product |

## Handoff record

For a non-trivial task, record:

```md
## Task
- Goal:
- Primary role:
- User or merchant:
- In scope:
- Out of scope:

## Acceptance
- [ ] Main workflow completes
- [ ] Empty/loading/error states are understandable
- [ ] Permission and tenant boundaries hold
- [ ] Duplicate or replayed actions are safe
- [ ] Tests run and results recorded

## Evidence
- Verified locally:
- Verified on real device/cloud:
- Not verified:
- Decision needed from founder:
```

## Recommended order for a new product

Product scope → UX flow → data and permission model → implementation → focused tests → acceptance on realistic scenarios → release → operation feedback.
