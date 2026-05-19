---
name: multi-agent-prd-author
description: Author comprehensive Product Requirements Documents for multi-Agent platforms (systems combining multiple LLM agents, human-in-the-loop checkpoints, knowledge bases, and compliance flows). Use when the user asks to write, continue, or complete a PRD for any multi-Agent product, agent orchestration platform, AIGC content generation system, or any product whose core architecture involves multiple cooperating AI agents plus human checkpoints. Trigger on phrases like "Agent 平台 PRD", "多 Agent PRD", "Agent 工作流 PRD", "AIGC 平台 PRD", or when continuing an existing PRD that already discusses Agents, workflow, knowledge base, and compliance.
---

# Multi-Agent Platform PRD Author

This skill encodes the workflow used to produce a complete, production-grade PRD for a multi-Agent platform (e.g. landing page generation, marketing copy generation, customer-service automation). It covers the standard 8-part skeleton, the per-part clarification questions, and the writing conventions that keep the document coherent.

## When to Use

Use this skill when the user wants to:
- Start a brand-new PRD for a multi-Agent / AIGC platform — covering all 8 parts from scratch.
- Continue an in-progress PRD (e.g. existing parts 1-4, asks for part 5+).
- Author or rewrite the foundation parts (Part 1 业务边界 / Part 2 用户流程 / Part 3 Agent 编排 / Part 4 Agent Schema) when an existing draft is too thin or misaligned with the standard skeleton.
- Restructure an existing rough PRD into the standard 8-part skeleton.
- Add a missing dimension (data model, monitoring, knowledge base) to an existing PRD.

The skill covers **all 8 parts equally** — Parts 1-4 (foundation) and Parts 5-8 (build-out) each have full subsection lists, clarification banks, and writing patterns in `reference.md` and `examples.md`.

Do NOT use this skill for: single-agent prompt design, pure technical design docs (HLD/LLD), or marketing one-pagers. For those, use a more general writing approach.

## Core Workflow

Always follow these phases in order. Skipping clarification leads to rework.

### Phase 1: Discover Existing Context

Before writing anything, verify what already exists:

1. Locate the working PRD file (commonly `docs/04-prd/README.md` in AI-workflow projects).
2. Read any source materials the user provides (existing PRD parts, todo plans, architecture notes).
3. Identify which of the 8 parts are already covered, partially covered, or missing.
4. Confirm the working file path with the user before appending.

### Phase 2: Confirm Global Architecture (only on first part)

If starting from scratch, ask the user 4-6 high-level questions before any writing:

- How many Agents and what are their roles?
- Are there human-in-the-loop checkpoints? How many and where?
- What workflow modes exist (standard / refine / auto / etc.)?
- Is there a Compliance / Review mandatory node?
- What is the output deliverable (content package, image set, etc.)?
- What systems does this platform integrate with (existing CMS, A/B platform, etc.)?

Capture answers as the "global architecture lock" — every subsequent part must stay consistent with these decisions.

### Phase 3: Per-Part Clarification → Writing Loop

This loop applies **uniformly to all 8 parts**. Whether you start from scratch (parts 1-8) or continue an existing draft (e.g. parts 5-8), every part you author goes through these steps:

1. Ask 2-6 targeted clarifying questions specific to that part. See `reference.md` for the canonical question set per part — Parts 1-4 (foundation) and Parts 5-8 (build-out) each have their own bank.
2. Wait for the user's answers. Do NOT write speculatively.
3. Write the full part (all subsections) in one shot using the conventions below.
4. Append to the working file (use Edit on the file's tail anchor, not Write — never overwrite).
5. Update the global completion status block at the end of the document.
6. Verify line count grew and the new section headers are present (`grep -n "^## N\."`).
7. Briefly summarize what was added and propose moving to the next part.

**Foundation vs build-out distinction.** Parts 1-4 are *foundation* — they define product positioning, flow, agent topology, and contracts. Once locked, Parts 5-8 (UI, knowledge base, data model, governance) must remain consistent with them. If a Part 5-8 design conflicts with a Part 1-4 decision, **stop and propose a Part 1-4 amendment first** rather than silently diverging.

### Phase 4: Closing

After part 8, append a "PRD 全文完" marker plus a `8.10 PRD 收束说明` containing:
- Full table of contents
- System-boundary recap (what the platform does NOT do)
- First-stage delivery priority
- Maintenance suggestions (where future detail docs live)

## Writing Conventions

These conventions emerged from the canonical PRD and MUST be applied uniformly:

### Document Style

- Write in **Simplified Chinese by default** unless the user explicitly switches language. Mirror the user's language.
- Each part starts with `# 第 N 部分：<title>` followed by a one-line `> 本部分定义...` summary.
- Each subsection uses `## N.M <title>`, sub-sub uses `### N.M.K`.
- Always close a part by updating the global completion status block:

  ```text
  第一部分：业务边界与交互原则 ✓
  第二部分：核心用户流程与任务流转机制 ✓
  ...
  第N部分：<title> ✓
  ```

### Structural Patterns

Use these specific patterns aggressively — they make the PRD scannable and unambiguous:

1. **Enumerated tables** for any "states", "roles", "fields", or "thresholds":

   ```markdown
   | 字段 | 类型 | 必填 | 说明 |
   | --- | --- | --- | --- |
   ```

2. **YAML schema blocks** for every data model:

   ```yaml
   Task:
     task_id: string  # task_000123 (human-readable)
     status: enum
     ...
   ```

3. **Mermaid state diagrams** for every state machine (Task, Variant, Section, Compliance, etc.).

4. **Decision matrices** for permissions, thresholds, mode comparisons (use ✓ / ✗ markers).

5. **ASCII flow blocks** for multi-step pipelines:

   ```text
   Brief 输入 → Brief Parser → 用户确认 → Strategy Agent → ...
   ```

6. **Numbered checklists** for "发布前检查"、"上线前检查" type validation gates.

### Content Patterns

- **Human-readable IDs**: always show example IDs like `task_000123`, `variant_A`, `img_task_000123_A_hero_v2`. Never use raw UUIDs in user-facing surfaces.
- **Snapshot-first storage**: copy / prompt / image versioning uses full snapshots, not diffs. State this explicitly when designing the data model.
- **KbSnapshot at task creation**: lock knowledge base versions for running tasks; document this in the data model section.
- **3-tier knowledge classification**: L1 强约束（合规/规则）/ L2 强参考（课程/痛点）/ L3 软参考（风格/历史）. Apply this taxonomy whenever a knowledge base part appears.
- **Compliance is mandatory**: never make Compliance Agent optional. Default policy: rewrite up to 2 times, then human review with mandatory `reason`.
- **Cost tracking**: every Agent run logs `input_tokens / output_tokens / cost_usd`. Image generation logs `cost_usd_per_image / iteration_index`.

### Anti-Patterns to Avoid

- ❌ Mixing technology choices into the PRD ("we will use Postgres"). Keep the PRD tech-neutral; tech selection lives in `docs/06-tech`.
- ❌ Writing speculative sections without user confirmation on architecture.
- ❌ Using diffs / patches as the canonical storage format for copy or prompts.
- ❌ Making Compliance optional or only triggered on demand.
- ❌ Skipping the global completion status update after appending a part.
- ❌ Overwriting the file with `Write`. Always use `Edit` against a tail anchor.

## The 8-Part Skeleton (Mandatory Order)

| Part | Title (CN) | Core Coverage |
| --- | --- | --- |
| 1 | 业务边界与交互原则 | Scope, non-goals, interaction principles, out-of-scope items |
| 2 | 核心用户流程与任务流转机制 | End-to-end user flow, task lifecycle, mode switching |
| 3 | Agent 工作流与节点编排机制 | Agent DAG, retry / fallback, human checkpoints, branching |
| 4 | Agent 职责、输入输出与数据 Schema | Per-Agent responsibility, input/output schema, error contract |
| 5 | 后台产品功能模块与页面设计 | Information architecture, page-by-page spec, empty / error states |
| 6 | 知识库与规则库设计 | All knowledge bases, priority ordering, maintenance UI, versioning |
| 7 | 数据模型、状态机与日志追踪 | ER, per-entity model, state machines, rerun, cost & failure logs |
| 8 | 权限、发布、监控与后续迭代 | RBAC, audit, publish boundary, monitoring, roadmap, closing |

For the canonical sub-section list and clarification questions per part, see [reference.md](reference.md).

For a complete worked example, see [examples.md](examples.md).

## File Operation Recipes

### Appending a new part

1. `Bash: wc -l <prd>` to find current length.
2. `Read: <prd>` with offset near tail to locate the global status block.
3. `Edit: <prd>` — old_string is the existing status block, new_string is the **updated** status block + the new part's full markdown + (if part 8) the closing block.
4. `Bash: grep -n "^## N\." <prd>` to verify all subsections landed.
5. Briefly report new line count and added subsection count to the user.

### When the working file does not exist yet

1. Confirm with the user where it should live (typically `docs/04-prd/README.md`).
2. Copy the source materials into the file as parts 1-N if the user provided them.
3. Then enter the per-part loop from part N+1.

## Phase Checklist

Use this checklist whenever this skill is invoked. Track in TodoWrite if the work spans multiple parts.

- [ ] Located working PRD file and confirmed path with user
- [ ] Identified which parts already exist
- [ ] For each missing part: asked clarification questions → got answers → wrote full part → appended → verified → updated status
- [ ] Closing block (8.10) added after part 8
- [ ] Final line count and TOC reported back to user
