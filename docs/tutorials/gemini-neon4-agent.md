# 使用 Gemini Neon 4 构建可靠的 AI 智能体

一份关于智能体架构、循环、图、记忆、工具、护栏、审查和评估的实用指南。本文档使用 Gemini Neon 4 作为所选推理模型的名称，请将其替换为您 SDK 中的实际模型标识符。下文介绍的架构与具体模型和框架无关。

---

## 1. 核心理念

可靠的智能体不是一个庞大的提示词，而是围绕模型构建的软件系统。

使用模型进行不确定性下的理解、推理和决策。使用普通代码处理精确计算、强制性检查、权限控制、关键执行顺序和不可逆操作。

```text
智能体系统 = 模型 + 工具 + 状态 + 控制流 + 护栏 + 评估
```

实用原则：

```text
确定性工作 → 函数或服务
模糊推理   → Gemini Neon 4
强制性顺序 → 工作流或图
迭代改进   → 有界循环
不可逆操作 → 验证 + 确认 + 审计
```

在代码能够保证准确性的地方，不要要求模型「保持准确」。

---

## 2. 选择架构

从能够解决问题的最小设计开始。仅在有可衡量的理由时才增加复杂性。

| 架构 | 最适用场景 | 主要优势 | 主要风险 |
| :--- | :--- | :--- | :--- |
| 单智能体（Single agent） | 小型任务、工具较少、动作顺序自适应 | 简单且灵活 | 随着复杂度增加容易失去控制 |
| 顺序工作流（Sequential workflow） | 步骤始终按固定顺序运行 | 可预测 | 缺乏灵活性 |
| 并行工作流（Parallel workflow） | 相互独立的子任务 | 延迟更低 | 成本更高且合并复杂度增加 |
| 智能体团队（Agent team） | 稳定的专家职责分工 | 指令与上下文隔离 | 委派与交接失败 |
| 图工作流（Graph workflow） | 必需步骤、分支、审批、暂停 | 可控性与可审计性强 | 工程开销更大 |
| 动态图（Dynamic graph） | 工作流形态取决于输入 | 自适应性强 | 更难测试与约束 |

### 决策树

1. 一个配备两到五个工具的模型能否可靠地解决该任务？是：从单个智能体开始；否：继续。
2. 是否存在稳定、独立的职责领域？是：引入专家智能体。
3. 是否存在强制性步骤、财务操作、审批或策略要求？是：使用图和确定性节点加以强制执行。
4. 某些读取或研究任务是否相互独立？是：并行运行这些任务，并添加一个合并/综合步骤。
5. 工作是否必须重复执行直到达到客观标准？是：使用带有外部评估器的有界循环。

### 何时不使用图

不要仅仅因为系统被称为「智能体化（agentic）」就构建图。几个函数加一个智能体通常更快、更便宜且更易于维护。当你需要对以下方面进行显式控制时，请使用图：必需步骤、并行执行、数据依赖关系、停止点、人工决策、产生结果的路径。

---

## 3. 推荐的生产架构

```text
用户 / 事件
 │
 ▼
输入验证 ──► 身份验证 / 授权
 │
 ▼
确定性路由器
 │
 ├──► 简单响应
 ├──► 单智能体循环
 ├──► 顺序工作流
 └──► 图工作流
       │
       ├──► 数据检索节点
       ├──► Gemini Neon 4 推理节点
       ├──► 确定性策略节点
       ├──► 工具/动作节点
       ├──► 独立审查器
       └──► 人工审批
       │
       ▼
输出验证 ──► 审计日志 ──► 响应
```

### 围绕模型的四个层级

- **第 1 层：学习（Learn）**：仅向智能体提供相关的当前上下文（代码库地图、当前计划和任务状态、相关文档、按需加载技能、确切事实与相关语义记忆），不要把整本手册塞进系统提示词。
- **第 2 层：防护（Guard）**：用确定性控制机制包裹模型（Schema 验证、类型检查/编译、单测与集成测试、Linter、密钥扫描、SAST/依赖扫描、时间/迭代/Token/成本预算、工具与路径白名单、服务端授权）。
- **第 3 层：审查（Review）**：将生成与评审分离，在全新独立上下文运行审查器，按评分标准对照检查，UI 检查截图/视频，代码审查 diff，关键操作保留人工最终审批权。
- **第 4 层：评分（Score）**：评估整个运行框架（工具选择、工具参数、动作顺序、交接质量、现实世界结果、成本和延迟、重复运行一致性与回归情况）。

---

## 4. 工具设计

工具是模型与现实世界之间的契约。其公开接口应该比底层服务更窄，应具备单一职责、严格输入 Schema、结构化返回、明确错误类型、最小权限、超时、幂等性、Trace ID，并明确区分读取与副作用操作。

```json
{
  "name": "create_refund",
  "description": "仅在资格验证通过后创建退款",
  "input_schema": {
    "type": "object",
    "required": ["order_id", "amount", "eligibility_token"],
    "properties": {
      "order_id": {"type": "string"},
      "amount": {"type": "number", "minimum": 0},
      "eligibility_token": {"type": "string"},
      "idempotency_key": {"type": "string"}
    },
    "additionalProperties": false
  },
  "side_effect": true,
  "requires_confirmation": true
}
```

避免宽泛工具（如 `manage_order(order_id, action, options)`），优先选择窄接口操作：

```text
get_order(order_id)
check_refund_eligibility(order_id)
preview_refund(order_id, amount)
create_refund(order_id, amount, eligibility_token, idempotency_key)
```

模型不应计算精确的退款金额、验证自身权限或声称操作已成功，这些必须由代码完成。

---

## 5. 图工程

- **节点（Node）**：函数、模型调用、智能体、等待状态或人工操作。
- **边（Edge）**：转换条件和数据契约。
- **状态（State）**：类型化的工作流状态。

```text
               ┌──► get_order ─────┐
START ── fanout ─┼──► get_payment ───┼──► join ──► policy_check
               └──► get_history ───┘
```

确定性路由示例：

```python
def route(case):
    if case.missing_fields:
        return "request_information"
    if case.requires_exception:
        return "human_review"
    if case.eligible:
        return "execute_action"
    return "reject"
```

不要用提示词指令来模拟人工等待，应在应用层持久化状态并停止工作流，待人工审批后再 `resume(event)`。

---

## 6. 循环工程

```text
计划 → 行动 → 观察 → 检查 → 改进
  ▲                         │
  └─────────────────────────┘
```

每个循环都需要：`max_iterations`、`max_duration`、`max_tokens` 或 `max_cost`、可衡量的成功条件、动作白名单、重复失败停止规则、预算耗尽后升级给人工处理。

```python
def run_loop(task, budget, evaluator):
    state = create_state(task)

    for attempt in range(budget.max_iterations):
        proposal = gemini_neon_4.act(state)
        action = validate_action(proposal.action)
        observation = execute(action)
        score = evaluator.evaluate(task, observation)
        state.record(proposal, observation, score)

        if score.passed:
            return success(state)
        if state.cost >= budget.max_cost:
            break
        if state.repeated_failure_count >= 2:
            break

    return escalate_to_human(state)
```

四种常见循环故障：失控循环、未经验证的自主性、无法检查的目标、过度复杂。解决方法是强制执行预算、使用独立评估器、定义客观标准，并将复杂工作拆分为带小循环的图节点。

---

## 7. 智能体团队与交接

当可以使用结构化数据时，不要使用自由文本摘要进行交接：

```json
{
  "task_id": "case-123",
  "from": "shipping_agent",
  "to": "billing_agent",
  "status": "completed",
  "facts": {
    "carrier_status": "lost",
    "tracking_id": "TRK-42"
  },
  "evidence": ["carrier-api:response-991"],
  "uncertainties": [],
  "requested_next_action": "check_refund_eligibility"
}
```

---

## 8. 上下文与技能（渐进式披露）

1. **发现**：仅读取技能名称和简短描述。
2. **激活**：当任务匹配时，加载主 `SKILL.md` 文件。
3. **执行**：仅在需要时加载支持脚本和参考资料。

```text
skills/
  refund-processing/
    SKILL.md
    references/
      policy.md
      error-codes.md
    scripts/
      validate_refund.py
```

---

## 9. 智能体记忆

不要将所有记忆都放入同一个向量存储中：

| 记忆类型 | 示例 | 存储方式 | 检索方式 |
| :--- | :--- | :--- | :--- |
| 会话状态 | 当前目标和工具结果 | 运行时/会话存储 | 精确读取 |
| 结构化事实 | 订单、日期、订阅信息 | SQL/事务型数据库 | 基于键的查询 |
| 语义理解 | 稳定的偏好和模式 | 向量存储/记忆库 | 相似度搜索 |
| 原始产物 | 音频、视频、文件 | 对象存储 | 显式引用 |

---

## 10. 评估策略

从**结果（Outcome）**和**轨迹（Trajectory）**两个层面评估，优先使用确定性检查：

| 评估目标 | 方法 | 最适用场景 |
| :--- | :--- | :--- |
| 参考答案 | 精确或语义比较器 | 具有已知答案的稳定任务 |
| 需求条件 | 检查器（Checker） | 具有多个有效答案的任务 |
| 确切事实和规则 | 代码 | 日期、限制、Schema、权限 |
| 语义和质量 | LLM 裁判（LLM judge） | 清晰度、完整性、评分标准合规性 |

```text
发布门禁：
critical_cases_pass_rate = 100%
overall_pass_rate >= 95%
side_effect_errors = 0
p95_latency <= target
mean_cost <= budget
```

---

## 11. CI/CD 与确定性门禁

```text
格式化（format）
→ 代码检查（lint）
→ 类型检查（typecheck）
→ 单元测试（unit tests）
→ 集成测试（integration tests）
→ 密钥扫描（secret scan）
→ 依赖项扫描（dependency scan）
→ 策略检查（policy checks）
→ 智能体评估（agent evals）
→ 独立语义审查（independent semantic review）
→ 人工审批（human approval）
→ 部署（deploy）
```

防止绕过/欺骗测试：新测试必须先在旧实现上失败；修改现有测试需单独审批；阻止 skip 标签与覆盖率下降；将门禁配置保持在智能体写入范围之外。

---

## 12. 可观测性

每次运行都应生成追踪记录（`run_id`、`trace_id`、`user_id`、模型/提示词/工具版本、脱敏参数、Token 与成本、状态转换与停止原因），切勿将密钥或未脱敏敏感数据写入日志。

---

## 13. 建议的项目结构

```text
agent-system/
  app/
    api/
    models/
    agents/
      coordinator.py
      specialists/
    workflows/
      main_graph.py
      state.py
      routes.py
    tools/
      read/
      write/
      schemas/
    memory/
      session.py
      structured.py
      semantic.py
    policies/
    reviewers/
    observability/
    skills/
    prompts/
      system.md
      reviewer.md
  evals/
  tests/
  docs/
```

---

## 14. Gemini Neon 4 系统提示词模板

```text
# 角色
你是智能体系统的推理组件。你只能通过提供的工具并在当前工作流范围内采取行动。

# 目标
使用已确认的事实和最少必要次数的操作来实现用户的目标。

# 规则
1. 切勿编造工具结果、外部事实或已完成的操作。
2. 在请求工具前验证必需参数。
3. 在工具返回确认前，不要声称操作成功。
4. 如果数据存在冲突，请指出冲突并请求决策。
5. 未经必需的确认，不得执行不可逆操作。
6. 一旦满足成功标准即刻停止。
7. 不要无限期重复某项操作；返回结构化的阻塞信息。
8. 区分事实、推断和假设。

# 输出契约
返回 JSON：
{
  "status": "continue | done | needs_input | blocked",
  "reasoning_summary": "简要说明",
  "facts_used": [],
  "next_action": {
    "type": "tool | response | handoff",
    "name": "...",
    "arguments": {}
  },
  "uncertainties": [],
  "success_evidence": []
}
```

---

## 15. 独立审查器提示词

```text
# 角色
你是一名独立审查器。你没有创建该结果，且不得为主智能体的决策辩护。

# 输入
- 原始任务；
- 验收标准；
- 事实与证据；
- 工具追踪记录；
- 生成的结果。

# 审查流程
1. 单独评估每条验收标准。
2. 验证所有声明均有证据支持。
3. 识别缺失的需求和意外的副作用。
4. 将阻塞性缺陷与改进建议区分开。
5. 不要静默修复结果。

# 输出
{
  "verdict": "pass | fail | uncertain",
  "score": 0.0,
  "blocking_issues": [],
  "non_blocking_issues": [],
  "evidence_checked": [],
  "recommended_next_step": "accept | revise | human_review"
}
```

---

## 16. 实施路线图

- **第 1 阶段（基线）**：单智能体、2~5 只读工具、严格 Schema、完整追踪、步数和成本限制、20~30 个评估案例。
- **第 2 阶段（安全操作）**：读写分离、幂等性键、策略检查、副作用确认、审计日志、模拟工具。
- **第 3 阶段（工作流）**：类型化状态、确定性策略节点、路由、持久化与恢复、人工审批、并行只读。
- **第 4 阶段（专业化）**：沿稳定职责边界拆分智能体、结构化交接、独立评估与成本控制。
- **第 5 阶段（记忆）**：会话状态、结构化事实、带来源的语义记忆、异步提取、用户查看与删除。
- **第 6 阶段（生产加固）**：确定性门禁、独立审查器、CI 评估、金丝雀发布与回滚、故障沉淀回归案例。

---

## 17. 反模式

- 用一个巨大的提示词代替架构设计；赋予模型任意操作权限。
- 智能体在同一上下文对自己的工作评分；没有预算的循环。
- 将所有记忆塞进单个向量数据库；仅用提示词模拟人工审批。
- 允许智能体编辑测试和门禁配置；在无外部证据时声称成功。

---

## 18. 生产检查清单

- [ ] 每次模型调用都有明确理由；精确规则由代码实现
- [ ] 工具输入输出具备 Schema；读写分离；副作用需确认且幂等
- [ ] 循环具备迭代、时间、Token 与成本预算及人工升级机制
- [ ] 会话状态、事实、语义记忆与原始产物分离存储
- [ ] 同时评估结果与轨迹，关键案例重复测试且回归阻断发布
- [ ] 每次运行有追踪日志，不含密钥与未脱敏敏感信息

---

## 19. 精简操作公式

```text
从单个智能体开始。
为其提供窄接口工具。
将精确规则移入代码中。
将强制性步骤放入图中。
并行运行独立步骤。
用预算和可衡量的目标约束每个循环。
将生成与评审分离。
精确存储事实，语义化存储理解。
同时评估结果和路径。
没有确定性门禁和回归评估，切勿发布。
```

---

## 20. 综合参考来源

1. [Graph Engineering with ADK](https://youtu.be/Mzr7byMFy_4)
2. [Why everyone is talking about graphs in AI (and when to skip them)](https://youtu.be/2sS9XS-Fw90)
3. [4 ways loop engineering fails (and how to fix them)](https://youtu.be/ruNekO9De8E)
4. [Building a custom evaluation for your agent](https://youtu.be/GatM9XV0gOw)
5. [3 ways to design your agentic system](https://youtu.be/czosBPhFnDI)
6. [AI Agent Memory Architecture](https://youtu.be/8C4bh59FtsI)
7. [How Google engineers build AI agents in production](https://youtu.be/BKVDdL1InsA)
8. [AI agent design patterns](https://youtu.be/GDm_uH6VxPY)
