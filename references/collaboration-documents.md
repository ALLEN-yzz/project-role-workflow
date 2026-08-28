# Collaboration Document Set

Generate only documents required by the confirmed role plan. Follow an existing project convention when one exists.

## Greenfield Project Basis

When initialization follows confirmed greenfield requirements, first preserve the decisions that the role workflow depends on. Follow any user-chosen naming convention; otherwise use concise documents such as:

- `docs/PROJECT_BRIEF.md` for the confirmed outcome, users, first-release functions, non-goals, constraints, assumptions, and acceptance outcomes;
- `docs/ARCHITECTURE.md` for runtime units, technology decisions, system boundaries, data and integration design, and important tradeoffs;
- `docs/PROJECT_STRUCTURE.md` for the approved directory tree, directory purposes, feature-to-module mapping, deferred areas, and planned commands.

When the confirmed brief needs them, add only the relevant evidence artifacts:

- `docs/CONTEXT.md` for shared domain terms, definitions, disallowed synonyms, and boundary examples;
- a concise decision or research record for consequential choices, including alternatives, evidence, unknowns, and the confirmed outcome;
- a prototype note recording the question a throwaway experiment answered, its result, and why it must not be treated as production code;
- a dependency map in the approved planning/status convention, showing one owner, blockers, affected areas, and observable completion conditions per material item.

Do not manufacture missing decisions to complete these documents. Mark unresolved items clearly and keep them out of implementation ownership until confirmed. If the user requested design only in the conversation, do not create these files.

## Root Instructions

Extend `AGENTS.md` with:

- tiered reading rules: core instructions, current status, incoming handoff, current requirement section, then conditional references;
- the confirmed role table and fixed user-visible identity labels;
- single-owner file/API/environment rules;
- stage and handoff order;
- validation and batch-defect policy;
- Git and real-environment authorization boundaries;
- project-specific commands, protected objects, and sensitive-data rules.

Keep the root file concise and navigational. Put module-, role-, and operation-specific details in the nearest appropriate instruction or document, and link to the source of truth. For each owned area, provide usable entry points, commands, tests, and owner information; do not duplicate generic rules across files.

Do not replace unrelated existing instructions. Resolve conflicts explicitly with the user.

## Role Document

Create one document per selected role, normally `docs/roles/<ROLE>.md`, containing:

1. Role purpose.
2. Required reading before work.
3. Responsibilities and deliverables.
4. Allowed and prohibited actions.
5. Owned files, APIs, services, or environments.
6. Inputs and incoming handoff requirements.
7. Workflow and validation requirements.
8. Outgoing handoff format.
9. Completion criteria.
10. Fixed first-line user-visible identity label.
11. A reusable first prompt for starting that role session.

Avoid copying generic rules into every role file when root instructions already define them; role documents should add role-specific decisions.

## Shared Status

Create or adopt one current-status document, such as `docs/WORKFLOW_STATUS.md` or an existing implementation status file. It should contain:

- current requirement/version and milestone;
- confirmed role plan;
- current owner of each active area and environment;
- completed, in-progress, pending, and blocked items;
- latest freeze/build/deployment references;
- current defects and unverified boundaries;
- active decision investigations, their owners, and the next decision required;
- material work-item dependencies and blockers;
- exact next role/action.

Keep this document current rather than append-only. Historical details belong in reports or version control.

## Handoff

Use an existing handoff convention or create `docs/handoffs/`. Every handoff contains:

```text
From role:
To role:
Requirement/version:
Stage:
Objective:
Completed:
Changed or frozen scope:
Observable evidence:
Tests and results:
Defects:
Unverified boundaries:
Protected objects:
Allowed next actions:
Forbidden actions:
Acceptance conditions:
Rollback or recovery reference, if applicable:
```

Use stable identifiers for defects and acceptance criteria when the project needs auditability.

## Testing Records

When independent testing exists, keep an append-only test report with:

- test object and stage;
- environment and isolation boundary;
- requirement-to-test mapping;
- automated, browser, runtime, performance, and security results as applicable;
- reproducible defects and severity;
- blocked items;
- final conclusion.

Use batch-defect mode by default: ordinary P1/P2 findings do not stop unrelated safe checks. P0 and evidence-corrupting conditions stop immediately.

## Operations Records

When operations exists, maintain current operations status and an operations-to-test handoff. Record non-sensitive versions, hashes, state, backup, rollback, and readiness. Never store secret values or complete production configuration.

## Identity Labels

Give every user-visible role a fixed first-line label, for example:

```text
【会话身份：前端实施会话】
```

Labels identify the source role only. They do not imply success, acceptance, deployment permission, or a role switch.

## Role Changes

Before splitting, merging, or removing a role:

1. Freeze or hand off active work.
2. Record uncommitted changes and current ownership.
3. Release real-environment locks.
4. Update the role table and status.
5. Generate revised prompts only for affected roles.

Never leave two active roles believing they own the same files or environment.
