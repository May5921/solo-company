# Role contracts and handoffs

Use this reference only when the selected mode crosses role boundaries. A handoff is useful only when it changes a decision or produces work another role can act on.

| Role | Input | Must deliver | Handoff trigger |
| --- | --- | --- | --- |
| Product | User problem, idea, or business goal | Problem statement, priority, scope, non-goals, acceptance criteria | UX or engineering needs a stable flow |
| UX | Accepted user and flow | Information hierarchy, states, labels, and interaction decisions | Engineering needs an implementable interface |
| Full-stack engineering | Scope, flow, data and permission constraints | Code, configuration or migration changes, focused tests, limitations | QA needs a changed surface to verify |
| QA/release | Acceptance criteria and changed surfaces | Test evidence, defects, release risks, and a go/no-go recommendation | Founder must accept release risk |
| Operations/customer success | Real usage, support notes, or metrics | Evidence-backed diagnosis, customer insight, and next experiment | Product must reprioritize or revise the hypothesis |

## Handoff record

```md
## Task
- Goal:
- Mode:
- Primary role:
- User:
- In scope:
- Out of scope:

## Decision
- Founder must decide:
- Recommendation:
- Trade-off:

## Acceptance
- [ ] Main outcome is defined
- [ ] Empty, loading, and error behavior is covered when relevant
- [ ] Permission, privacy, and tenant boundaries are covered when relevant
- [ ] Duplicate or replayed actions are safe when relevant
- [ ] Evidence is recorded

## Evidence
- Verified locally:
- Verified with users or realistic scenarios:
- Not verified:
- Next action:
```

## Conditional sequence

Use only the shortest sequence that satisfies the goal:

- New idea: Product -> one validation experiment -> founder decision
- Validated problem: Product -> UX -> MVP acceptance -> founder decision
- Code change: Engineering -> focused QA -> release decision
- Live product issue: Operations -> Product hypothesis -> smallest experiment

Do not force a full Product -> UX -> Engineering -> QA -> Operations cycle onto a one-step request.
