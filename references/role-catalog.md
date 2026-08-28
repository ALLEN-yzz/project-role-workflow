# Dynamic Role Catalog

Use this catalog to recommend the smallest role set that preserves useful ownership and independence. The user makes the final choice.

## Candidate Roles

| Role family | Use when | Typical outputs | Common merge |
|---|---|---|---|
| Product / requirements | Product meaning, scope, priorities, acceptance, or unresolved decisions matter | PRD, decisions, acceptance criteria, implementation/operations handoff | May be performed by the user or coordinator for a small task |
| Project coordination | Several roles, dependencies, freezes, or environment locks need active coordination | Role plan, ownership matrix, current status, stage gates | Often combined with requirements |
| UX / product design | User flows, interaction behavior, visual system, accessibility, or prototypes require independent design judgment | Flows, wireframes, design specification, design acceptance | May combine with frontend for a small UI |
| Frontend implementation | Browser/mobile UI has its own codebase, build, state model, or acceptance | UI code, component tests, browser self-test, frontend freeze | Combine with backend for a small full-stack change |
| Backend implementation | APIs, business rules, persistence, queues, or authentication have independent contracts | Service code, schema/API tests, backend freeze | Combine with frontend for a small full-stack change |
| Platform / integration | Connectors, protocols, SDK adapters, distributed execution, or third-party integration dominate | Adapter code, compatibility tests, protocol evidence | May combine with backend |
| Data / AI implementation | Migrations, analytics, ML models, prompts, evaluation, or data pipelines need distinct expertise and evidence | Data contracts, migrations, evaluation, model/pipeline artifacts | May combine with backend when modest |
| Testing / acceptance | Independent evidence is valuable or implementation must not grade itself | Test report, reproducible defects, acceptance conclusion | May combine with implementation only for low-risk work when the user accepts reduced independence |
| Security / privacy review | Credentials, authorization, untrusted input, regulated data, or sensitive deployment warrants separate review | Threat review, security findings, privacy evidence | May be a test specialization rather than a full session |
| Deployment / operations | Real environments, services, credentials, networking, backups, migrations, rollback, or monitoring are in scope | Runbook, readiness state, backup/rollback evidence, operations handoff | Omit when no real-environment operation exists |
| Documentation / release | External documentation, packaging, release notes, or publication is a substantial independent deliverable | User docs, package, release checklist | Usually merge with implementation or coordination |

## Split Criteria

Split frontend and backend when one or more are true:

- separate repositories, build pipelines, or deployment units;
- an API contract must be frozen before either side can proceed;
- meaningful parallel implementation is possible without editing the same files;
- browser behavior and server correctness require different acceptance evidence;
- one side can be delivered or rolled back independently.

Keep them combined when the change is small, shares most files, has one build/deploy unit, or the handoff cost exceeds the independence benefit.

Split testing into functional, security, performance, or deployment-after acceptance only when risk and evidence justify it. Do not create multiple testing sessions merely to increase role count.

Add an operations role only when real environment state may change. Local isolated development and build verification alone do not require a dedicated operations session.

## Sizing Heuristic

- One role: trivial, low-risk, self-contained work where independent acceptance is unnecessary.
- Two or three roles: ordinary feature work, often requirements/implementation/testing or implementation/testing.
- Four to six roles: meaningful product, frontend/backend, independent acceptance, and deployment boundaries.
- More than six roles: use only when distinct ownership and deliverables clearly outweigh coordination overhead.

These are heuristics, not quotas.

## Proposal Format

Before creating files, show:

| Proposed role | Why needed | Owns | Must not do | Input | Deliverable | Handoff to | Work items / dependencies |
|---|---|---|---|---|---|---|---|

Then show:

- roles that may be merged;
- roles that should stay independent and why;
- stage order;
- safe parallel work;
- shared files or environments requiring an ownership lock;
- material work or decision items, their blocking edges, and observable completion conditions;
- user decisions still required.

Do not generate the final role documents until the user confirms the role plan, unless the user supplied and approved the complete role set in the same request.
