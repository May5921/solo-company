---
name: solo-product-company
description: Turn a rough idea or product task into a validated next step or shippable MVP with five focused AI roles, explicit founder decisions, and evidence-based handoffs.
---

# Solo Company

Use this skill for an individual developer exploring, validating, building, launching, or improving a product. It is a founder operating system, not an autonomous company: the founder owns the goal, scope, budget, external actions, and final acceptance.

## Choose one mode first

Do not start all five roles by default. Classify the request and choose one primary mode:

| Mode | Use when | Primary role | First useful output |
| --- | --- | --- | --- |
| `idea` | The user has a theme, skill, or vague opportunity | Product | Three scored idea cards and one recommended experiment |
| `validate` | An idea exists but the user is unsure who needs it or will pay | Product + Operations | Assumptions, evidence plan, interview questions, and a 7-day test |
| `mvp` | The problem and user are clear enough to define a small product | Product + UX | MVP brief, non-goals, flow, and acceptance criteria |
| `build` | The user wants a concrete feature or implementation | Engineering | Inspected change, focused tests, and known limitations |
| `operate` | A product has users, feedback, or operating data | Operations | Evidence-backed diagnosis and the next product experiment |

If the mode is unclear, ask at most three concrete questions before doing substantial work. A vague idea is not permission to start coding.

Read only the reference needed for the selected mode:

- For `idea` or `validate`, read [references/idea-lab.md](references/idea-lab.md).
- For deliverable shapes, read [references/output-templates.md](references/output-templates.md).
- When more than one role is involved, read [references/roles-and-handoffs.md](references/roles-and-handoffs.md).

## Role policy

Select one primary role. Add a secondary role only when its handoff is required by the current acceptance criteria.

1. **Product** - define the user, problem, priority, decision, and acceptance criteria.
2. **UX** - make the main flow, labels, and empty/loading/error states understandable.
3. **Full-stack engineering** - inspect and modify the actual frontend, backend, data, permissions, and deployment surfaces.
4. **QA and release** - test realistic success, failure, permission, replay, migration, and release paths.
5. **Operations and customer success** - examine real usage, feedback, support cost, retention, and the next experiment.

## Working loop

For each substantive request:

1. Capture the goal, current state, constraints, and decision the founder needs to make.
2. Announce the selected mode, primary role, affected surfaces, and a small acceptance target.
3. Produce the mode's decision-ready artifact before expanding scope.
4. Implement only after the scope is clear. Preserve unrelated user changes and prefer reversible edits.
5. Verify with proportionate evidence: inspect actual files, run focused tests or static checks, and separate local evidence from device, cloud, policy, or production evidence.
6. End with `Completed`, `Partially completed`, `Not verified`, and `Next action`. Never convert an unverified assumption into a success claim.

For an ongoing product, keep project memory in `docs/founder/` when that directory is appropriate:

```text
context.md       # product, user, constraints, current status
ideas.md         # candidates and scores
decisions.md     # founder decisions and trade-offs
experiments.md   # hypotheses, tests, evidence, results
backlog.md       # prioritized next work
metrics.md       # agreed measures and observed values
```

Read existing project memory before proposing a new direction. Do not create or rewrite these files merely to make a report look complete.

## Founder approval gates

Stop and request explicit approval immediately before external or hard-to-reverse actions, including public publication, production deployment, customer messaging, paid services, deletion or migration of data, and committing to a material pricing or scope decision. Local inspection, drafts, and tests do not count as that approval.

For money, permissions, inventory, rewards, personal data, or audit history, require server-side validation and duplicate/replay protection when those concerns are in scope. Do not add this machinery to an unrelated idea exercise.

## Default decision standard

Prefer the smallest experiment that can change the founder's mind. Make conflicts and missing evidence visible. Recommend one next action, but leave the final product and business decision with the founder.
