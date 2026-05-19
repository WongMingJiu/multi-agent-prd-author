# multi-agent-prd-author

A QoderWork skill for authoring comprehensive Product Requirements Documents for multi-Agent platforms.

## What this skill does

Encodes the full workflow used to produce a 6000+ line PRD for a multi-Agent platform (landing page generation, marketing copy generation, customer-service automation, etc.). Covers the standard 8-part skeleton, per-part clarification banks, and writing conventions that keep the document coherent.

## The 8-part skeleton

| Part | Title (CN) | Core coverage |
| --- | --- | --- |
| 1 | 业务边界与交互原则 | Scope, non-goals, interaction principles |
| 2 | 核心用户流程与任务流转机制 | End-to-end flow, task lifecycle, modes |
| 3 | Agent 工作流与节点编排机制 | Agent DAG, retry / fallback, checkpoints |
| 4 | Agent 职责、输入输出与数据 Schema | Per-Agent contract, error modes |
| 5 | 后台产品功能模块与页面设计 | IA, page-by-page spec, empty / error states |
| 6 | 知识库与规则库设计 | All KBs, priority, maintenance UI, versioning |
| 7 | 数据模型、状态机与日志追踪 | ER, state machines, rerun, cost & failure logs |
| 8 | 权限、发布、监控与后续迭代 | RBAC, audit, publish boundary, monitoring, roadmap |

## Files

- `SKILL.md` — main entry point with workflow and conventions
- `reference.md` — canonical subsection list and clarification bank for each part
- `examples.md` — real excerpts from a worked PRD as templates

## Installation

Place this directory under `~/.qoderwork/skills/multi-agent-prd-author/` (macOS / Linux) or `%USERPROFILE%\.qoderwork\skills\multi-agent-prd-author\` (Windows).

## When to use

Trigger phrases: "Agent 平台 PRD", "多 Agent PRD", "Agent 工作流 PRD", "AIGC 平台 PRD", or when continuing a PRD that already discusses Agents, workflow, knowledge base, and compliance.

Do NOT use for: single-agent prompt design, technical design docs (HLD/LLD), or marketing one-pagers.
