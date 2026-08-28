# Project Role Workflow

[![简体中文](https://img.shields.io/badge/语言-简体中文-2563EB?style=flat-square)](README.md)
[![English](https://img.shields.io/badge/Language-English-6B7280?style=flat-square)](README.en.md)

一个用于 Codex 的项目角色协作 Skill。它会围绕**已确认的需求**设计项目结构与多会话协作方式：分析已有项目，或探索空项目的需求；随后明确角色、所有权、交接、验证关卡和文档边界。

## 能做什么

- 在提出角色或创建文件之前，先区分当前目录是已有项目还是空项目；
- 使用两道确认门：先确认项目简报，才设计架构；再确认架构和角色方案，才创建项目产物；
- 对重大不确定性采用基于证据的架构决策，必要时通过研究笔记或一次性原型验证；
- 定义角色所有权、依赖关系、安全并行范围、交接与独立验证；
- 生成易于 Agent 导航的协作文档，但不会因此获得部署、凭据、Git 或其他外部写操作的权限。

## 安装到 Codex

将本仓库克隆到 Codex Skills 目录，并保留完整目录结构：

```powershell
git clone https://github.com/ALLEN-yzz/project-role-workflow.git "$env:USERPROFILE\.codex\skills\project-role-workflow"
```

重启 Codex 或新开一个任务后即可使用。可显式调用 `$project-role-workflow`，也可由正常的 Skill 自动发现机制在合适的任务中选用。

不要只复制 `SKILL.md`；`references/`、`assets/` 和 `agents/openai.yaml` 都是 Skill 的组成部分。

## 仓库结构

```text
SKILL.md                       主流程
agents/openai.yaml             Codex 展示与调用元数据
references/                    按需读取的需求、角色和文档指引
assets/                        可复用的 AGENTS.md 模板片段
```

## 许可证

[MIT](LICENSE)
