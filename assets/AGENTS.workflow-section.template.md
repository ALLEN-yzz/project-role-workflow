## Project Role Workflow

This project uses a user-confirmed, project-specific role workflow. The number of sessions is not fixed.

### Required Reading

Before acting, every role reads:

1. Root `AGENTS.md`.
2. Its role document.
3. The current shared status.
4. The incoming handoff.
5. The complete current requirement and acceptance section.
6. Additional API, architecture, design, security, or operations references only when relevant to its change.

Before work, state: current completed state, this turn's scope, explicit non-goals, acceptance criteria, and protected objects.

### Confirmed Roles

| Role | Identity label | Owns | Deliverable | Handoff target |
|---|---|---|---|---|
| {{ROLE_NAME}} | `【会话身份：{{ROLE_LABEL}}】` | {{OWNERSHIP}} | {{DELIVERABLE}} | {{NEXT_ROLE}} |

Remove this placeholder row and add only user-confirmed roles.

### Ownership

- One active owner per file area, API contract, database, deployable object, or real environment.
- Roles may work in parallel only when ownership does not overlap and the handoff contract is stable.
- A role must stop when the required decision or incoming handoff is not uniquely defined.

### Stage Flow

{{CONFIRMED_STAGE_FLOW}}

### Validation and Defects

- Distinguish implementation self-test, independent acceptance, deployment/readiness, and deployment-after verification when applicable.
- Ordinary P1/P2 defects are collected in one safe, isolated test pass and returned as one implementation batch.
- Stop immediately for P0, credential leakage, unauthorized writes, data damage, non-isolated environment access, or evidence corruption.
- Dependent checks blocked by a defect are marked blocked, not inferred as passed.

### Git and Real Environments

- Preserve unrelated user changes and dirty-worktree content.
- Do not commit, push, publish, deploy, restart, migrate, delete, rotate credentials, or alter external systems without explicit current authorization.
- Prior approval, test success, or a role assignment does not grant permission for a new real-environment mutation.

### Project-Specific Commands and Protected Objects

{{PROJECT_COMMANDS_AND_PROTECTED_OBJECTS}}
