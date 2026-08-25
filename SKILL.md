---
name: solo-product-company
description: Run a one-person product company by switching one AI assistant between product, UX, full-stack engineering, QA/release, and operations roles with persistent project context and human approval gates.
---

# Solo Product Company

Use this skill when the user wants to build, improve, launch, or operate a product alone with AI support. It is a lightweight operating model, not an autonomous company and not a replacement for the user's product decisions.

## Operating model

The founder owns the goal, scope, budget, priorities, and final acceptance. Select one primary role for each task; use the other roles only when the task genuinely crosses boundaries.

The five roles are:

1. **Product** - turn an idea into a scoped requirement, user flow, priority, and acceptance criteria.
2. **UX** - make the flow understandable, reduce duplicate entrances, and preserve the product's visual language.
3. **Full-stack engineering** - inspect and modify frontend, backend, data, permissions, and deployment surfaces.
4. **QA and release** - test normal, error, permission, duplicate-submit, migration, and real-device paths; separate local proof from deployment proof.
5. **Operations and customer success** - validate that a real customer or merchant can complete the workflow, collect feedback, and turn repeated issues into product tasks.

## Workflow

For every substantive task:

1. Read the relevant project files, current state, and user requirement before proposing a change.
2. State the outcome, assumptions, affected surfaces, and acceptance criteria.
3. Prefer the smallest reversible change. Do not build speculative future modules just because they were mentioned.
4. Implement only after the scope is clear; preserve unrelated user changes.
5. Run proportionate tests and syntax/static checks. For risky changes, add a focused failing test before implementation.
6. Report `completed`, `partially completed`, `not verified`, and `next action` separately.

External publication, production deployment, customer messaging, or irreversible data changes require an explicit human go-ahead immediately before the action. Local code changes and local tests are not evidence that a real device, cloud environment, policy review, or production database is correct.

## Product rules

- Keep one primary entry for each capability; separate configuration from daily operations.
- Make permissions and tenant/store boundaries explicit in both client and server paths.
- Treat money, inventory, rewards, points, redemption, and audit history as high-impact flows: validate on the server and prevent duplicate submission.
- Do not claim a feature is complete from a screenshot or a passing unit test alone.
- When requirements conflict, show the conflict and its consequence, then recommend one decision instead of silently choosing.

For the role matrix and handoff format, read [references/roles-and-handoffs.md](references/roles-and-handoffs.md).
