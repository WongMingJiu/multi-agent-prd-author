# Multi-Agent PRD — 8 Part Skeleton & Clarification Bank

This file is the canonical reference for what each of the 8 parts must contain, and the exact clarification questions to ask the user before writing each part.

---

## Part 1 — 业务边界与交互原则

### Subsections

- 1.1 产品定位与一句话定义
- 1.2 业务场景与目标用户
- 1.3 核心价值主张
- 1.4 业务边界（做什么 / 不做什么）
- 1.5 与现有系统的关系
- 1.6 关键交互原则（人机协作哲学）
- 1.7 输入输出形态
- 1.8 名词解释

### Required structural blocks

- **1.4 边界表**：两列「做什么 / 明确不做什么」并列展示，避免后续争议。
- **1.5 系统关系图**：用 ASCII 或 Mermaid `flowchart` 画出本平台与现有系统（CMS / A/B / 数据后台等）的边界、上下游、数据流向。
- **1.7 输入输出形态**：列出所有合法输入类型（自然语言 brief / 结构化字段 / 文件上传）和最终交付形态（content package / 草稿 / 直接上线）。
- **1.8 名词解释**：至少包括 Agent、Task、Variant、Section、Brief、Compliance、Knowledge Base、Snapshot 等贯穿全文的术语。

### Clarifications to ask first

1. 平台一句话定义是什么？（用一句话回答："这是一个帮 ___ 角色 在 ___ 场景下 自动 ___ 的平台"）
2. 目标用户角色有哪些？谁是高频使用者，谁是审核 / 旁观者？
3. 业务边界："做什么"和"明确不做什么"分别有哪些？特别是：是否替代现有系统？是否直接上线？是否做投放 / A-B / 效果分析？
4. 与哪些现有系统对接？是替代、并列还是仅作为内容生产前置？
5. 人机协作哲学：Agent 主导 / 人主导 / 半自动？人对最终交付物负责的比例如何描述？
6. 最终输出物形态是什么？（内容包 / 图片包 / 文档 / API 推送 / 落地页草稿）
7. 是否有"绝不能跨越"的红线（合规、品牌、肖像权、版权）？

---

## Part 2 — 核心用户流程与任务流转机制

### Subsections

- 2.1 主用户角色与职责
- 2.2 端到端用户流程图
- 2.3 任务（Task）生命周期与状态总览
- 2.4 工作流模式对比（standard / refine / auto 或自定义）
- 2.5 模式切换规则
- 2.6 异常与回退路径
- 2.7 关键交互节点的人工确认设计
- 2.8 取消、归档、重跑的边界

### Required structural blocks

- **2.2 端到端流程图**：必须用 Mermaid `flowchart LR` 或 ASCII 流程图展示，从"创建任务"到"发布"全链路，包括人工确认点。
- **2.3 状态总览表**：列出所有 Task 顶层状态及一句话含义（详细状态机留到 Part 7.11）。
- **2.4 模式对比表**：四列「模式名 / 适用场景 / 确认点数量 / 输出标记」。
- **2.7 人工确认设计**：每个确认点说明"展示什么 / 用户要做什么决策 / 选项有哪些（确认/编辑后确认/驳回/取消）"。

### Clarifications to ask first

1. 主用户角色有哪些？哪个角色是"任务负责人"？
2. 一共几种工作流模式？分别什么时候用？（典型：standard 主流程 / refine 精修 / auto 全自动草稿）
3. 标准模式有几个人工确认点？分别在哪里、卡点是什么？
4. 自动模式是否允许？输出是否标记 `draft` / 是否限制配额？
5. 任务能否中途取消？取消后是否可恢复 / 是否消耗配额？
6. 是否支持多变体并行？是否支持单变体重跑？
7. 归档边界：完成多久后自动归档？归档后是否只读？

---

## Part 3 — Agent 工作流与节点编排机制

### Subsections

- 3.1 Agent 总览（N 个 Agent + 工具）
- 3.2 节点编排 DAG
- 3.3 节点之间的数据流
- 3.4 重试、降级、超时策略
- 3.5 分支与条件节点
- 3.6 人工确认节点机制
- 3.7 合规节点的强制性与位置
- 3.8 工具调用（image2 / OCR / 检索）的时机
- 3.9 失败处理与人工介入

### Required structural blocks

- **3.1 Agent 总览表**：列「Agent 代码 / 名称 / 一句话职责 / 输入来源 / 输出去向」。
- **3.2 编排 DAG**：用 Mermaid `flowchart` 画出全部 Agent + 工具节点 + 人工确认节点 + 合规节点。节点形状区分：矩形=Agent，圆角=工具，菱形=人工确认，红框=合规。
- **3.3 数据流表**：每条边写明「上游输出字段 → 下游消费字段」，避免后续 Schema 失配。
- **3.4 策略表**：每个 Agent 的「最大重试次数 / 超时秒数 / 降级动作 / 失败后流向」。
- **3.7 合规位置**：明确合规节点是"主链路必经"还是"仅在文案输出后插入"，并给出强制性级别。

### Clarifications to ask first

1. 一共几个 Agent？每个 Agent 一句话职责？是否还有外部工具节点（image2 / OCR / 检索 / 翻译）？
2. 编排是 DAG 还是状态机？是否有循环（如图片迭代）？
3. 合规节点位置是固定的（必经）还是按规则触发？是否对所有产出都强制？
4. 重试上限是多少？超过后流向哪？（人工 / 失败 / 降级到默认配置）
5. 是否有分支节点？分支条件是什么？
6. Agent 是否可并行？例如多个变体的文案是否并行生成？
7. 工具节点（image2 等）是否也走重试 / 降级？

---

## Part 4 — Agent 职责、输入输出与数据 Schema

### Subsections

针对每个 Agent，标准小节：
- 4.N.1 职责与边界
- 4.N.2 输入 Schema（YAML）
- 4.N.3 输出 Schema（YAML）
- 4.N.4 调用约束（重试、token 上限、温度、模型版本）
- 4.N.5 失败模式与处理

最后一节：4.X 工具调用契约（image2 / OCR / 检索的统一入口）

### Required structural blocks

- **4.N.1 职责与边界**：明确 "做什么 / 不做什么 / 越界时如何返回"。
- **4.N.2 输入 Schema**：用 YAML 描述，每个字段标注「必填 / 来源 Agent / 数据类型 / 示例值」。
- **4.N.3 输出 Schema**：同样 YAML，并给出最少 1 个完整示例。
- **4.N.4 调用约束**：表格列「max_retries / timeout_s / max_input_tokens / max_output_tokens / temperature / model_tier」。
- **4.N.5 失败模式表**：列「错误码 / 触发条件 / 默认处理 / 是否对用户可见」。
- **4.X 工具契约**：所有工具节点（image2 等）的统一接口，避免每个 Agent 自己包装工具。

### Clarifications to ask first

1. 每个 Agent 的输入是上一个节点的全量输出还是裁剪后的子集？是否有 KbSnapshot 一并注入？
2. 输出 Schema 是否需要严格 JSON Schema 校验？校验失败时是触发重试还是直接报错？
3. 是否需要标准化错误码（例如 `ERR_COMPLIANCE_BLOCKED` / `ERR_KB_MISSING`）？
4. 是否对 Agent 调用做模型分层（高质量模型 vs 廉价模型）？谁决定走哪一档？
5. 多变体是否共享同一次 Brief Parser 输出？是否共享同一次合规检查？
6. 工具节点（image2）是否也定义输入/输出 Schema？是否记录单次成本？

---

## Part 5 — 后台产品功能模块与页面设计

### Subsections

- 5.1 后台信息架构（导航 + 一级模块）
- 5.2 任务列表页
- 5.3 创建任务页
- 5.4 Brief 确认页
- 5.5 页面策略确认页
- 5.6 多版本文案与合规结果页
- 5.7 图片审查与 Prompt 微调页
- 5.8 版本管理与状态流转
- 5.9 合规报告展示
- 5.10 与现有落地页配置后台衔接
- 5.11 权限与操作日志入口
- 5.12 异常状态与空状态设计

### Clarifications to ask first

1. 任务列表的核心筛选维度有哪些？
2. 三个确认页（Brief / 策略 / 最终）是否要在同一交互节奏下设计？
3. 图片审查页是否支持 inline Prompt 微调？
4. 与现有后台是跳转还是嵌入？

---

## Part 6 — 知识库与规则库设计

### Subsections

- 6.1 知识库总体定位与三层分类（L1/L2/L3）
- 6.2 课程介绍库
- 6.3 痛点库
- 6.4 风格库
- 6.5 合规规则库
- 6.6 禁用词 / 风险词库
- 6.7 安全替代表达库
- 6.8 老师资料与授权素材库
- 6.9 品牌规则库
- 6.10 历史高转化页面库
- 6.11 默认配置库
- 6.12 知识库调用优先级
- 6.13 知识库维护后台
- 6.14 版本管理与生效规则

### Clarifications to ask first

1. 知识库是否锁定技术方案？（推荐：不锁定，PRD 保持技术中立）
2. 维护方式：UI 自助 / Excel 导入 / 接口推送 哪个为主？
3. 多产品线是否复用？是否需要 `rule_set_id` 等多规则集机制？
4. 痛点库是封闭枚举还是自由输入 + 智能关联？
5. 风格库是预设包还是关键词字典 + 历史沉淀？
6. 老师库规模大致多少人？

---

## Part 7 — 数据模型、状态机与日志追踪

### Subsections

- 7.1 核心实体关系（ER 图）
- 7.2 Task 数据模型
- 7.3 Variant 数据模型
- 7.4 Section 数据模型
- 7.5 Copy 数据模型
- 7.6 Compliance Report 数据模型
- 7.7 Visual Prompt 数据模型
- 7.8 Image Asset 数据模型
- 7.9 Image Iteration 数据模型
- 7.10 Agent Run Log 数据模型
- 7.11 状态机设计（Mermaid）
- 7.12 重跑与回退机制
- 7.13 成本耗时与失败日志

### Clarifications to ask first

1. ID 形态：UUID / 人可读业务 ID / 双轨？
2. 状态机详细程度：枚举表 / 转移表 / Mermaid 图 哪些都要？
3. 成本追踪粒度：是否要 token 级 + USD 费用？
4. 多版本存储：全量快照还是增量 diff？

---

## Part 8 — 权限、发布、监控与后续迭代

### Subsections

- 8.1 角色与权限模型（RBAC）
- 8.2 操作日志与审计
- 8.3 发布与后台对接边界
- 8.4 Agent 运行监控
- 8.5 图片生成质量监控
- 8.6 合规风险监控
- 8.7 成本与耗时监控
- 8.8 运营指标与效果回流
- 8.9 后续迭代路线图（P0/P1/P2/P3）
- 8.10 PRD 收束说明（TOC + 边界回顾 + 优先级 + 维护建议）

### Clarifications to ask first

1. 角色模型：几个角色？是否需要数据范围权限？
2. 审计粒度：字段级 before/after，还是事件级？
3. 发布是平台直接上线还是输出 package 给现有后台？
4. 监控告警分级（L1-L4）？
5. 路线图分几个阶段？（推荐：P0 MVP / P1 稳定提效 / P2 扩展智能 / P3 平台化开放）

---

## Standard Closing Block (Place at End of Part 8)

```text
# 第八部分：权限、发布、监控与后续迭代 ✓

# PRD 全文完
```

Plus a `8.10 PRD 收束说明` containing:

1. **8.10.1 全文目录** — list all 8 parts
2. **8.10.2 与现有系统的边界回顾** — re-state what the platform does NOT do
3. **8.10.3 落地交付优先级** — re-emphasize first-stage scope
4. **8.10.4 文档维护建议** — where future detail docs live (`docs/05-design`, `docs/06-tech`, etc.)

---

## Universal Conventions Recap

| Convention | Example |
| --- | --- |
| Human-readable IDs | `task_000123`, `variant_A`, `img_task_000123_A_hero_v2` |
| 3-tier KB classification | L1 强约束 / L2 强参考 / L3 软参考 |
| Snapshot storage | CopyBlock / PromptVersion / ImageAsset 全量快照 |
| KbSnapshot at task creation | Lock KB versions for running tasks |
| Compliance mandatory | Rewrite ≤ 2 times → human review with mandatory reason |
| Cost tracking | input_tokens / output_tokens / cost_usd per Agent run |
| Mode set | standard (3 checkpoints) / refine (more) / auto (none, marked draft) |
| Tech-neutral | No DB / framework / cloud lock-in in the PRD |
