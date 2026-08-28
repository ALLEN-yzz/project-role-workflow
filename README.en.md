# Project Role Workflow

[![简体中文](https://img.shields.io/badge/语言-简体中文-6B7280?style=flat-square)](README.md)
[![English](https://img.shields.io/badge/Language-English-2563EB?style=flat-square)](README.en.md)

A Codex skill for designing project structure and multi-session collaboration around **confirmed requirements**. It helps analyze an existing project or discover a greenfield project's needs, then define roles, ownership, handoffs, validation gates, and documentation boundaries.

## What it does

- distinguishes existing projects from greenfield projects before proposing roles or files;
- uses two confirmation gates: confirm the project brief before architecture, then confirm the architecture and role plan before writing project artifacts;
- keeps architecture decisions evidence-based, with optional research notes and throwaway prototypes for unresolved high-impact choices;
- defines role ownership, dependency edges, safe parallel work, handoffs, and independent validation;
- produces navigable agent documentation without granting deployment, credential, Git, or other external mutation permissions.

## Install for Codex

Clone this repository into your Codex skills directory, preserving the complete folder structure:

```powershell
git clone https://github.com/ALLEN-yzz/project-role-workflow.git "$env:USERPROFILE\.codex\skills\project-role-workflow"
```

Restart Codex or start a new task after installation. Invoke it explicitly with `$project-role-workflow`, or allow normal skill discovery to select it when applicable.

Do not copy only `SKILL.md`; `references/`, `assets/`, and `agents/openai.yaml` are part of the skill.

## Repository layout

```text
SKILL.md                       Entry-point workflow
agents/openai.yaml             Codex display and invocation metadata
references/                    Conditional guidance for discovery, roles, and documents
assets/                        Reusable AGENTS.md section template
```

## License

[MIT](LICENSE)
