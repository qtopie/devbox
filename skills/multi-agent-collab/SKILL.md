---
name: multi-agent-collab
description: "多Agent协作：基于务实软件工程流水线（Research -> Design -> Review -> Implementation (Code & Tests) -> Build & Pack -> Integration Testing & Smoke）与大小任务分流机制的多 Agent 协同开发工作流。"
inputs:
  feature_name:
    type: string
    description: "功能特性或任务名称"
  design_path:
    type: string
    description: "可选。指定已有的设计文档或契约路径（如 docs/rfcs/ 或 specs/），若无则按需起草"
  subagent_role:
    type: string
    description: "可选。用于编码的 Subagent/CodeBuddy 角色定位（默认：编码工程师）"
---

# Skill: 多Agent协作工作流 (Multi-Agent Collaboration Workflow)

本 Skill 吸收 SDD“先对齐契约与验收标准再动手”的出发点，摒弃脱离实际的重文档仪式感，驱动以 **务实工程流水线** 为核心的多 Agent 协同开发。通过 **Antigravity (调研/架构/验收)**、**CodeBuddy / Subagents (编码与测试实现)** 与 **User (产品负责人 / Tech Lead)** 的分工协作，兼顾交付质量与迭代速度。

---

## 🚦 任务分流原则 (Task Triage: Dual-Track)

在启动流程前，先根据改动规模与风险进行分流：

- **快车道 (`Do it / Fix it`)**：适用于单点 Bug 修复、文案/配置微调、无外部接口契约变更的局部重构。
  - **执行方式**：直接调研定位 ➔ 修改代码与对应单测 ➔ 执行本地校验/冒烟验证 ➔ 汇报结果（无需重型 Design/Review 门禁）。
- **完整工程流水线 (Full Pipeline)**：适用于新特性开发、跨模块改动、接口/数据结构契约变更、不可逆操作或存在多种技术选型的任务。

---

## 🤝 协作角色与分工 (Team Roles & Responsibilities)

| 角色 | 担当 | 核心职责 |
| :--- | :--- | :--- |
| **调研、设计与验收 (我 - Antigravity)** | 首席架构师 / 技术主管 (Architect & Tech Lead) | • **Research**：调研现有代码、依赖约束与影响面<br>• **Design**：输出轻量、落地的设计方案（契约、边界、取舍与验收标准）<br>• **Dispatch**：构造精准上下文调度 CodeBuddy/Subagents 实现<br>• **Verify**：执行代码审查、Build & Pack 以及集成/冒烟测试验收 |
| **编码与单测实现 (CodeBuddy / Subagents)** | 编码工程师 (Software Engineer) | • 根据设计方案与边界约束编写业务逻辑与单元测试 (`Code & Tests`)<br>• 保持最小改动原则 (Minimal Diff)，遇设计假设冲突及时反馈 |
| **决策与评审 (您 - User)** | 产品负责人 / Tech Lead (Product Owner) | • 确认需求边界与业务取舍<br>• 在 **Review** 阶段对设计方案进行把关与批准 (`APPROVE`) |

---

## 🔄 标准协作流程 (Full Engineering Pipeline)

```text
[0. Triage 分流] ──(小改动/单点修复)──▶ [Do it / Fix it] ──▶ [最小校验/冒烟] ──▶ 交付
       │
       ▼ (新特性 / 跨模块 / 契约变更)
[1. Research 调研]      ── 摸清现有代码、依赖约束与潜在风险
       │
       ▼
[2. Design 设计]        ── 输出轻量设计（改动范围、接口契约、关键取舍、验收标准）
       │
       ▼
[3. Review 评审]        ◀──▶ [User / Tech Lead] 确认并 APPROVE
       │
       ▼
[4. Implementation]     ── 调度 CodeBuddy / Subagent 同步完成 Code & Tests
       │   ▲ (若发现隐藏约束导致原设计不成立，允许回退到 Design 调整)
       ▼
[5. Build & Pack]       ── 全量编译、静态检查、产物构建与打包验证
       │
       ▼
[6. Integration & Smoke]── 集成测试、Harness 沙盒与端到端冒烟验证 ──▶ 交付汇报
```

---

## 📋 标准执行步骤 (Standard Operating Procedure)

当任务进入 **完整工程流水线** 时，按以下 6 个阶段推进：

### Step 1: Research (现状调研)
1. **读代码而非空想**：检索并阅读相关模块源码、现有接口定义、依赖配置与测试现状。
2. **明确约束**：识别技术栈限制、并发/性能约束、兼容性要求与潜在破坏面。
3. **更新看板**：在 `.agents/TASK.md` 登记当前任务与调研结论摘要（若项目存在该看板）。

### Step 2: Design (轻量工程设计)
基于调研结论起草简明设计（按需落盘至 `docs/rfcs/` 或 `specs/`，不写冗余八股文），重点覆盖：
1. **改动范围与边界**：明确改什么、不改什么。
2. **契约与接口变更**：数据结构、API 签名、配置项或跨模块交互契约。
3. **关键技术取舍**：备选方案对比与选型理由。
4. **验收标准 (Acceptance Criteria)**：明确可验证的测试场景与冒烟指标。

### Step 3: Review (设计评审门禁)
1. 将调研发现与设计要点呈现给用户，请求评审确认。
2. **审批门禁**：在用户明确确认或 `APPROVE` 前，不调度大规模实现代码编写（如后续实现中发现调研遗漏导致设计假设失效，须主动暂停并回退至 Design 重新对齐）。

### Step 4: Implementation (Code & Tests)
1. 构造包含清晰上下文的 Prompt 调度 `invoke_subagent`（或自主实施）：
   - 附带设计要点/契约路径与目标代码文件位置
   - 附带项目代码规范 (`docs/references/code-conventions.md`)
   - 要求 **代码实现与单元测试同步交付**，遵循最小改动原则
2. 对子代理产出进行 Diff 审查，核对逻辑正确性、错误处理、并发安全及与设计契约的一致性。

### Step 5: Build & Pack (构建与打包)
1. 执行完整构建、类型检查、Linter 与单测门禁（如 `./scripts/check.sh` 及项目打包/构建命令）。
2. 确保产物（二进制、容器镜像、包文件等）可正常构建与打包，无遗漏依赖或构建告警。
3. 若构建/测试失败累计超过 3 次仍未解决，停止盲目重试并向用户汇报诊断信息。

### Step 6: Integration Testing & Smoke (集成测试与冒烟验收)
1. 运行集成测试、Harness 沙盒测试（如 `./scripts/check-harness.sh`）或真实/类生产环境下的端到端冒烟测试。
2. 更新 `.agents/TASK.md` 任务状态，向用户汇报最终交付：
   - 核心改动文件与设计/契约链接
   - `Code & Tests`、`Build & Pack` 与 `Integration & Smoke` 的实际执行结果
   - 遗留问题或后续建议

---

## 🗒️ DomourNote 联动（个人项目可选）

若当前为个人项目且启用了 `domournote` 知识与看板管理：
- 在 **Research / Design** 阶段，可通过 `domournote` 检索历史笔记/ADR，或将核心设计摘要同步保存至 DomourNote。
- 在引用或汇报笔记、看板任务、目标里程碑时，统一附带 `dnote://<id>` 深链（如 `dnote://019b...`，32 位实体 ID 首字节自带资源类型，无需拼接类型或项目路径）以便一键跳转。
