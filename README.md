# Solo Company

`solo-company` is a Codex Skill for running a one-person product company with a coordinated five-role AI workflow. It helps an individual developer turn an idea into a product through planning, design, implementation, verification, and customer feedback while keeping scope and acceptance explicit.

## Who it is for

- Individual developers exploring and validating startup ideas
- Solo founders and small teams building or operating a product
- Developers who want one assistant to switch roles without losing project context
- Teams that need clear handoffs between planning, design, engineering, QA, and operations

## The five AI roles

1. **Product** — scope the problem, priorities, user flow, and acceptance criteria.
2. **UX** — clarify information hierarchy, states, labels, and interaction flow.
3. **Full-stack engineering** — inspect and modify frontend, backend, data, permissions, and deployment surfaces.
4. **QA and release** — test normal, error, permission, duplicate-submit, migration, and release paths.
5. **Operations and customer success** — validate real customer workflows, collect feedback, and turn recurring issues into product work.

## Install

Copy this folder into your Codex Skills directory:

```text
<your-codex-home>/skills/solo-product-company
```

On a default Windows installation, that is commonly:

```text
C:\Users\<your-user>\.codex\skills\solo-product-company
```

## Use

Invoke the skill explicitly with:

```text
$solo-product-company
```

Then describe the product task. The skill selects a primary role, brings in other roles only when needed, and records what was verified locally versus what still needs real-device, cloud, or founder acceptance.

## Human decision boundary

This is an operating model for a one-person company, not a fully autonomous company. The founder remains responsible for goals, scope, budget, priorities, external publication, production deployment, and final acceptance.

## Included files

- `SKILL.md` — core workflow and decision boundaries
- `agents/openai.yaml` — Codex display metadata and default prompt
- `references/roles-and-handoffs.md` — role matrix and handoff record
