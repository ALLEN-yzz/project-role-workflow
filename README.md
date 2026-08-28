# Project Role Workflow

A Codex skill for designing project structure and multi-session collaboration around confirmed requirements. It helps analyze an existing project or discover a greenfield project's needs, then define roles, ownership, handoffs, validation gates, and documentation boundaries.

中文版说明见下方。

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

## 中文说明

这是一个用于 Codex 的项目角色协作 Skill。它会先判断当前目录是已有项目还是空项目；在确认需求后设计架构、目录和可伸缩的角色协作流程；最后才根据用户批准的范围生成协作文档或脚手架。

它强调：需求确认、单一所有权、可执行交接、实施自测与独立验收分离，以及真实环境操作的明确授权边界。

## License

[MIT](LICENSE)
