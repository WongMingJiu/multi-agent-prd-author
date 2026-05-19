# Worked Examples — 太极项目落地页 Agent 平台 PRD

This file contains real excerpts from a 6138-line PRD produced with this skill. Use these as templates when writing a new multi-Agent platform PRD.

The skill covers all 8 parts equally. Examples 1A–1D below are dedicated to **Parts 1–4 (foundation)**; Examples 1–8 cover **Parts 5–8 (build-out)** plus cross-cutting patterns.

---

## Example 1A — Part 1 边界表 (1.4 业务边界)

When writing 1.4, always produce a two-column "做什么 / 明确不做什么" table. Vague boundaries are the #1 cause of scope creep.

```markdown
## 1.4 业务边界

| 平台做什么 | 平台明确不做什么 |
| --- | --- |
| 接收自然语言 brief，自动生成落地页内容包 | 不直接对外发布、不直接控制流量入口 |
| 调用 6 Agent + image2 完成文案与图片生成 | 不做 A/B 实验编排（由现有 A/B 系统负责） |
| 强制合规检查并产出合规报告 | 不做线上效果数据采集（由现有数据后台回流） |
| 沉淀风格库 / 高转化页面库 | 不替代现有落地页配置后台，仅产出"内容包"草稿 |
| 提供任务级成本与耗时监控 | 不做品牌设计（品牌资产由品牌库托管，不在平台内创作） |
```

---

## Example 1B — Part 2 端到端流程图 (2.2)

Use Mermaid `flowchart LR`. Mark human checkpoints with a distinct shape (here `{{...}}`).

````markdown
## 2.2 端到端用户流程图

```mermaid
flowchart LR
    A[运营创建任务] --> B[Brief Parser Agent]
    B --> C{{人工确认 Brief}}
    C -->|确认| D[Strategy & Variant Agent]
    C -->|驳回| A
    D --> E{{人工确认页面策略}}
    E -->|确认| F[Copywriter Agent]
    F --> G[Compliance Agent]
    G -->|通过| H[Visual Agent + image2]
    G -->|驳回| F
    H --> I[Image Review Agent]
    I --> J{{人工最终确认}}
    J -->|采纳| K[发布到现有落地页后台]
    J -->|微调| H
```

> 说明：标准模式共 3 个人工确认点（Brief / 策略 / 最终）；auto 模式跳过 3 个确认点并标记 `draft`；refine 模式在文案与图片层增加更细粒度的确认。
````

---

## Example 1C — Part 3 Agent 总览表 (3.1) + DAG 图例约定

```markdown
## 3.1 Agent 总览

| 代码 | 名称 | 一句话职责 | 输入来源 | 输出去向 |
| --- | --- | --- | --- | --- |
| brief_parser | Brief Parser Agent | 把自然语言 brief 解析为结构化字段 | 用户输入 + 课程库 | Strategy Agent |
| strategy_variant | Strategy & Variant Agent | 生成 N 个变体策略与 section 大纲 | brief_parser | Copywriter |
| copywriter | Copywriter Agent | 按 section 撰写各版本文案 | strategy_variant | Compliance |
| compliance | Compliance Agent | 强制合规检查 + 自动改写 | copywriter | Visual / 人工 |
| visual | Visual Agent | 生成 image2 调用所需 Prompt | compliance | image2 工具 |
| image_review | Image Review & Iteration Agent | 自动评分图片并触发迭代 | image2 输出 | 人工最终确认 |
| image2 | （工具，非 Agent） | 按 section 切片生成图像 | visual | image_review |

### 3.2 DAG 节点形状约定

- 矩形 = Agent
- 圆角矩形 = 工具节点（如 image2）
- 菱形 = 人工确认节点
- 红色边框 = 合规相关节点
```

---

## Example 1D — Part 4 单 Agent 标准小节 (以 Copywriter Agent 为模板)

每个 Agent 都按 5 个固定子节展开：

````markdown
## 4.3 Copywriter Agent

### 4.3.1 职责与边界

负责按 section 输出 N 个变体的最终文案；不负责合规判定（由 Compliance 完成）；不负责风格选择（由 Strategy & Variant 决定）。

### 4.3.2 输入 Schema

```yaml
CopywriterInput:
  task_id: string
  variant_id: string
  strategy:
    tone: string
    angle: string
    target_pain_points: list<string>
  sections: list<SectionSpec>
  kb_snapshot_id: string
  brand_rule_set_id: string
```

### 4.3.3 输出 Schema

```yaml
CopywriterOutput:
  copy_blocks:
    - section_id: hero
      headline: string
      subheadline: string
      body: string
      cta: string
  reasoning: string  # 仅 debug 用，不展示给运营
  cost:
    input_tokens: int
    output_tokens: int
    cost_usd: number
```

### 4.3.4 调用约束

| 参数 | 值 |
| --- | --- |
| max_retries | 2 |
| timeout_s | 30 |
| max_input_tokens | 8000 |
| max_output_tokens | 2000 |
| temperature | 0.7 |
| model_tier | high-quality |

### 4.3.5 失败模式与处理

| 错误码 | 触发条件 | 处理 |
| --- | --- | --- |
| ERR_KB_MISSING | kb_snapshot_id 失效 | 中止任务并提示重建 |
| ERR_OUTPUT_PARSE | 输出 JSON 校验失败 | 重试 1 次，仍失败则降级到默认模板 |
| ERR_TIMEOUT | 超过 30s | 重试 1 次 |
````

---

## Example 1 — Per-Part Clarification Pattern

Before writing **Part 6 (知识库与规则库设计)**, the conversation looked like this:

```
Q1: 知识库技术方案是否锁定？
   → 选项: 不锁定（推荐）/ 锁定为某 DB / 仅文件系统
   → 用户选: 不锁定

Q2: 维护方式以什么为主？
   → 选项: UI 自助 / Excel/CSV 导入 / 接口推送
   → 用户选: Excel/CSV 导入为主

Q3: 老师库规模？
   → 选项: ≤5 / 5-20 / 20+
   → 用户选: ≤5 位，简单管理

Q4: 是否预留多产品线规则集？
   → 选项: 预留 rule_set_id / 当前不需要
   → 用户选: 预留多规则集扩展
```

Only **after** these answers were captured did the assistant write Part 6. This is mandatory — never guess these design decisions.

---

## Example 2 — Standard Subsection Header Style

Every subsection follows this exact rhythm: `## N.M <title>` → optional 1-line intro → 1-3 structural blocks (table / yaml / mermaid / numbered list).

```markdown
## 7.2 Task 数据模型

> Task 是平台的顶层聚合实体，所有 Variant / Copy / Image 都挂在 Task 下。

### 字段定义

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| task_id | string | ✓ | 业务 ID，如 task_000123 |
| course_id | string | ✓ | 关联课程 |
| status | enum | ✓ | 见 7.11 状态机 |
| kb_snapshot_id | string | ✓ | 创建时锁定的知识库快照 |
| ... | ... | ... | ... |

### YAML Schema

```yaml
Task:
  task_id: string
  course_id: string
  status: enum
  ...
```
```

---

## Example 3 — YAML Data Model Block

Use this exact shape for every entity in part 7:

```yaml
Variant:
  variant_id: string  # variant_A (per-task, A/B/C...)
  task_id: string
  status: enum  # draft / generating / ready / adopted / rejected
  strategy_summary: string
  copy_block_ids: list<string>
  image_asset_ids: list<string>
  compliance_report_id: string
  cost_usd: number
  created_at: datetime
  adopted_at: datetime  # 仅 adopted 状态有
```

Always include:
- Human-readable ID with example in comment
- Foreign keys to parent / child entities
- `status` enum referencing the dedicated state-machine section
- `cost_usd` and timestamps

---

## Example 4 — State Machine (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> created
    created --> brief_parsing
    brief_parsing --> awaiting_brief_confirm
    awaiting_brief_confirm --> brief_confirmed: 用户确认
    awaiting_brief_confirm --> cancelled: 用户取消
    brief_confirmed --> strategy_running
    strategy_running --> awaiting_strategy_confirm
    awaiting_strategy_confirm --> strategy_confirmed: 用户确认
    strategy_confirmed --> generating
    generating --> awaiting_final_confirm
    awaiting_final_confirm --> final_confirmed: 用户确认
    final_confirmed --> published: 发布
    published --> [*]
    cancelled --> [*]
```

Include this for at least: Task, Variant, Section, Compliance Report.

---

## Example 5 — Permission Matrix Pattern (Part 8)

```markdown
| 操作 | operator | designer | compliance | kb_admin | admin | viewer |
| --- | --- | --- | --- | --- | --- | --- |
| 创建任务 | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ |
| 确认 Brief / 策略 | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ |
| 强制覆盖合规结果 | ✗ | ✗ | ✓ | ✗ | ✓ | ✗ |
| 发布到落地页配置后台 | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ |
| 维护合规规则 / 禁用词 | ✗ | ✗ | ✓ | ✗ | ✓ | ✗ |
```

Always 6 columns (or whatever your role count is), checkmarks only — no half states.

---

## Example 6 — Roadmap Format (Part 8.9)

Always 4 phases with this exact heading style:

```markdown
### 8.9.2 P0 — MVP（0~3 个月）

| 编号 | 项目 | 说明 |
| --- | --- | --- |
| P0-01 | 6 Agent + image2 主链路 | 标准模式 3 个确认点跑通 |
| P0-02 | 知识库基础维护 | 课程 / 痛点 / 老师 / 合规 / 禁用词最小可用 |
| ... | ... | ... |

### 8.9.3 P1 — 稳定与提效（3~6 个月）
### 8.9.4 P2 — 扩展与智能（6~12 个月）
### 8.9.5 P3 — 平台化与开放（12+ 个月）
```

---

## Example 7 — Append Workflow (Bash + Edit)

```text
1. wc -l <prd>                        # → e.g. 5694 lines
2. Read offset=5680 (last 20 lines)   # find global status block
3. Edit:
     old_string = the existing status block
     new_string = updated status block + full new part markdown
4. grep -n "^## 8\." <prd>            # verify subsection headers
5. wc -l <prd>                        # confirm growth, e.g. 6138
```

Never use `Write` to overwrite — always `Edit` against a tail anchor.

---

## Example 8 — Closing Block (after Part 8)

```markdown
## 8.10 PRD 收束说明

### 8.10.1 全文目录
（列出 8 个 part）

### 8.10.2 与现有系统的边界回顾
- 平台不替代现有落地页配置后台，只产出"内容包"
- 平台不直接采集线上数据
- 平台不直接控制线上 A/B

### 8.10.3 落地交付优先级
第一阶段：标准模式主链路 + 合规闭环 + 发布到现有后台 + 基础监控

### 8.10.4 文档维护建议
- 详细 Prompt / UI / 技术选型 → docs/05-design / docs/06-tech
- 主 PRD 重大变更需 admin + 合规共同 review

---

# PRD 全文完
```

---

## Final Output Stats (本次基线)

- 文件: `docs/04-prd/README.md`
- 总长度: **6138 行**
- 8 个 Part 全部 ✓
- Part 5: 12 小节
- Part 6: 14 小节
- Part 7: 13 小节
- Part 8: 10 小节（含 8.10 收束）
- 全部 Part 包含 YAML Schema 与/或 Mermaid 状态图
- 全部 Part 在末尾更新了 `# PRD 全局完成状态` 块
