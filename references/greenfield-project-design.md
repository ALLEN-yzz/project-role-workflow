# Greenfield Requirements and Project Structure

Use this workflow only when the target folder has no substantive project requirements, source, build configuration, or architecture documentation. The goal is to turn the user's intent into a confirmed, traceable project structure without prematurely choosing a stack or creating files.

## Requirements Conversation

Ask only questions whose answers materially affect scope, architecture, ownership, testing, or operations. Work in short, coherent rounds and reflect back what was learned after each round. Offer concrete options and tradeoffs when the user may not know the technical vocabulary.

Cover the following decision areas as applicable:

1. Product outcome: problem to solve, target users, successful outcome, and the first usable release.
2. Functional scope: core user journeys, must-have functions, later functions, explicit non-goals, and important failure behavior.
3. Interfaces: web, mobile, desktop, CLI, API, background jobs, admin surfaces, or external consumers.
4. Data and access: core entities, source of truth, persistence, import/export, user roles, authentication, authorization, privacy, retention, and audit needs.
5. Integrations: external services, protocols, credentials, rate limits, webhooks, offline behavior, and ownership of failure recovery.
6. Quality constraints: expected scale, responsiveness, availability, accessibility, localization, security, compliance, observability, backup, and recovery.
7. Delivery context: preferred or prohibited technologies, hosting environment, deployment units, maintainers, deadlines, budget constraints, and existing organizational standards.

Not every project needs an answer in every category. Resolve unknowns that change the design; record the rest as open decisions or explicit assumptions for the user to approve. Never invent business rules, credentials, production topology, traffic estimates, or compliance requirements.

## Project Brief Checkpoint

Before proposing architecture or a directory tree, present a concise checkpoint containing:

- objective and target users;
- first-release functions and priorities;
- non-goals and deferred scope;
- core flows and failure expectations;
- data, access, and integration boundaries;
- quality and operating constraints;
- confirmed technology constraints;
- unresolved decisions;
- assumptions requiring approval;
- observable acceptance outcomes for the first release.

Ask the user to correct or confirm this brief. If a missing answer would lead to substantially different architectures, pause the design until it is resolved. Minor reversible choices may remain explicitly provisional.

## Architecture and Directory Proposal

After brief confirmation, propose the smallest architecture that completely supports the confirmed scope. Prefer one application or deployable unit for a small product; introduce a monorepo, separate services, shared packages, queues, or infrastructure modules only when boundaries, independent deployment, reuse, scale, or ownership justify them.

The proposal must include:

1. Architecture summary and major runtime/deployment units.
2. Consequential technology choices with reasoning, plus alternatives when tradeoffs matter.
3. A directory tree deep enough to show where each confirmed function, shared contract, test type, configuration, data migration, documentation, and operational artifact belongs.
4. A directory/file purpose table for names that are not self-explanatory.
5. A feature-to-module map showing where each first-release capability is implemented and tested.
6. Boundaries for APIs, shared types, persistence, integrations, authentication, secrets, generated files, local-only data, and deployment configuration.
7. Planned extension points and deferred folders clearly marked as future rather than created preemptively.
8. Proposed build, test, lint, development, packaging, and deployment commands when the technology choices are confirmed.

Completeness is relative to the confirmed product, not to a generic enterprise template. Include relevant root files and cross-cutting concerns, but omit empty architectural layers. Do not put secrets or real business data in the proposed tree. Avoid duplicated ownership, circular module dependencies, and a catch-all `utils` or `common` area without a defined boundary.

## Confirmation and Initialization

Present the project structure and role plan for user revision. Explicitly distinguish these possible outputs:

- design only in the conversation;
- durable project brief and architecture/directory documents;
- collaboration documents and role prompts;
- a minimal runnable scaffold matching the approved tree.

Create only the output level the user confirms. When scaffolding is approved, create meaningful starter files rather than placeholder directories, preserve any existing hidden or untracked content, and validate the generated structure with the confirmed local commands. Dependency installation, remote repository creation, deployment, credential setup, database migration, and other external or real-environment mutations require their own authorization.
