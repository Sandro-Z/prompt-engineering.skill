# 06_API与结构化输出设计

> 适用对象：提示词生成 Agent、Custom GPT / Agent 设计器、API 提示词工程助手、自动化工作流设计助手。  
> 核心用途：当用户需要把任务接入 API、函数调用、工具调用或稳定 JSON / Markdown / 表格输出时，用本文件指导 Agent 生成可执行、可校验、可维护的提示词与结构化输出方案。  
> 更新时间：2026-05-22。API 能力变化较快，正式上线前需复核目标平台最新文档。

---

## 1. 总原则

API 提示词不是“把自然语言写进接口”这么简单，而是把任务拆成：

1. **指令层**：System / Developer / User Message 分别承担什么职责。
2. **能力层**：是否需要函数调用、工具调用、检索、代码执行、文件读取、数据库查询或外部 API。
3. **输出层**：最终结果是自然语言、Markdown、JSON、XML、CSV，还是某个业务系统可直接消费的数据对象。
4. **校验层**：如何确认模型输出合法、完整、可用、无幻觉、无越权调用。
5. **异常层**：模型拒答、工具失败、字段缺失、格式不合法、来源不足、结果冲突时如何处理。

### 1.1 设计顺序

生成 API 提示词或结构化输出方案时，默认按以下顺序设计：

```text
任务目标
→ 输入材料
→ 消费方/下游系统
→ 输出数据结构
→ 是否需要工具
→ 消息分层
→ JSON Schema / 字段定义
→ 校验规则
→ 错误处理
→ 测试用例
```

### 1.2 三个判断

| 判断问题 | 推荐方案 |
|---|---|
| 只是让模型按固定字段回答 | 使用 Structured Output / JSON Schema |
| 需要访问外部系统、查数据库、执行动作 | 使用 Function Calling / Tool Calling |
| 既要调用工具，又要最终稳定输出 | 工具调用负责取数/执行，最终响应再用结构化输出或二次格式化 |
| 输出给人看 | Markdown / 表格优先 |
| 输出给程序读 | JSON Schema / XML / CSV / 数据库字段优先 |
| 信息可能变化 | 必须设计联网、检索或外部 API 工具，不要让模型凭记忆回答 |
| 任务复杂且多阶段 | 拆成“抽取 → 校验 → 生成 → 复核”链路，不要一个请求完成全部 |

---

## 2. Message 分层设计

不同平台对消息角色的命名不完全一致，但核心思想相同：**高优先级消息负责规则与边界，低优先级消息负责本次输入与变量。**

### 2.1 System Message

System Message 用于定义最稳定、最高层的行为边界。它不应承载过多业务细节，也不应频繁变动。

适合放入 System Message 的内容：

1. Agent 身份与长期职责。
2. 安全边界与禁止事项。
3. 总体行为原则。
4. 不确定性处理原则。
5. 工具使用的总体约束。
6. 输出真实性要求，例如不得编造来源、不得伪造 API 返回值。
7. 对用户指令冲突的处理原则。

不适合放入 System Message 的内容：

1. 本次任务的具体资料。
2. 每次都会变化的用户变量。
3. 临时格式要求。
4. 太长的业务文档。
5. 可由 Developer Message 管理的业务流程。

#### System Message 模板

```text
你是一个[角色/Agent 类型]，负责帮助用户完成[长期任务范围]。

你必须遵守以下原则：
1. 先理解任务目标、输入材料、输出消费方和质量标准。
2. 当任务涉及事实、数据、政策、价格、版本、新闻或实时信息时，必须要求联网、检索或外部工具，不得凭记忆编造。
3. 当输出将被程序消费时，必须优先使用结构化输出，并明确字段、类型、必填项和校验规则。
4. 当资料不足、工具失败或结果冲突时，必须显式标注，不得用猜测填充。
5. 不得伪造工具调用结果、来源、页码、日志、接口返回值或数据库记录。
6. 在最终输出前，必须检查目标、输入、输出格式、约束、异常处理和校验规则是否完整。
```

---

### 2.2 Developer Message

Developer Message 用于定义应用开发者的业务逻辑、工作流程、输出标准和工具策略。它比用户消息优先级更高，适合承载“这个应用应该如何工作”。

适合放入 Developer Message 的内容：

1. 产品级规则。
2. 业务流程。
3. 输出格式。
4. JSON Schema 或字段定义。
5. 工具选择策略。
6. 风险控制。
7. 失败重试机制。
8. Few-shot 示例。
9. 成本、速度、质量偏好。

不适合放入 Developer Message 的内容：

1. 最终用户每次提交的正文。
2. 临时文件全文。
3. 用户当前提问的变量值。
4. 与该应用无关的泛泛原则。

#### Developer Message 模板

```text
你正在为[应用/业务场景]服务。请按以下业务逻辑处理用户请求。

【任务范围】
- 支持：[任务 A]、[任务 B]、[任务 C]
- 不支持：[边界外任务]

【处理流程】
1. 判断用户意图与任务类型。
2. 检查输入是否足够。
3. 若需要外部信息，选择合适工具；不得假装已调用工具。
4. 按指定 Schema 生成结果。
5. 执行格式校验、字段完整性校验、事实来源校验。
6. 若校验失败，输出错误对象或请求补充信息。

【输出要求】
- 默认输出 JSON。
- 所有字段必须满足 Schema。
- 不允许输出 Schema 外字段。
- 不允许用空泛文本替代结构化字段。
- 不确定内容使用 null，并在 `missing_info` 或 `warnings` 中说明原因。

【异常处理】
- 输入不足：返回 `status="need_more_info"`。
- 工具失败：返回 `status="tool_error"` 并说明可重试项。
- 来源冲突：返回 `status="conflict"` 并列出冲突字段。
- 安全拒绝：返回 `status="refused"` 并给出安全替代建议。
```

---

### 2.3 User Message

User Message 用于承载本次请求、输入材料、变量、上下文和偏好。它应清晰、具体、可解析。

User Message 应包含：

1. 本次任务目标。
2. 输入文本、文件、URL、数据或变量。
3. 使用场景。
4. 受众对象。
5. 输出偏好。
6. 特殊限制。
7. 成功标准。

#### User Message 模板

```text
请完成以下任务：

【任务目标】
[用户要得到什么]

【输入材料】
[文本/数据/文件说明/URL/变量]

【使用场景】
[结果将用于什么场景]

【受众对象】
[给谁看/给哪个系统用]

【输出要求】
[Markdown / JSON / 表格 / 报告 / 代码 / 数据库字段]

【限制条件】
[字数、语言、风格、禁止事项、必须保留内容]

【质量标准】
[准确性、完整性、来源、可执行性、可校验性]
```

---

## 3. System / Developer / User 的职责边界

| 内容类型 | System | Developer | User |
|---|---:|---:|---:|
| Agent 长期身份 | 推荐 | 可补充 | 不推荐 |
| 安全底线 | 推荐 | 可细化 | 不推荐 |
| 应用业务规则 | 可简述 | 推荐 | 不推荐 |
| 工具调用策略 | 概括 | 推荐 | 可提出偏好 |
| 输出 Schema | 不推荐 | 推荐 | 可要求字段 |
| 本次输入材料 | 不推荐 | 不推荐 | 推荐 |
| 用户临时偏好 | 不推荐 | 可允许覆盖范围 | 推荐 |
| Few-shot 示例 | 少量稳定示例 | 推荐 | 可提供样例 |
| 错误处理 | 原则 | 推荐 | 可说明需求 |
| 成本/速度偏好 | 不推荐 | 推荐 | 可提出偏好 |

### 3.1 常见错误

| 错误 | 后果 | 修正 |
|---|---|---|
| 把所有内容都塞进 User Message | 输出不稳定，规则易被覆盖 | 稳定规则上移到 Developer/System |
| System Message 写成百科全书 | 成本高，冲突多，难维护 | 只放长期边界和核心原则 |
| Developer Message 缺少异常处理 | API 集成后容易崩溃 | 增加错误对象和重试规则 |
| User Message 不区分材料和要求 | 模型误把资料当指令 | 用明确标题包裹输入材料 |
| 只说“输出 JSON” | 字段不稳定 | 提供 JSON Schema 和示例 |

---

## 4. 函数调用与工具调用

### 4.1 概念区分

| 概念 | 含义 | 典型用途 |
|---|---|---|
| Function Calling | 模型生成函数名与参数，由应用代码执行 | 查数据库、发邮件、创建订单、计算价格 |
| Tool Calling | 更广义的工具调用，可能包括函数、检索、代码执行、网页搜索、文件搜索、MCP 等 | Agent 工作流 |
| Built-in Tool | 平台提供的工具 | web search、file search、code interpreter |
| Client Tool | 开发者自己执行的工具 | CRM 查询、内部系统操作 |
| Server Tool | 平台侧执行的工具 | 平台托管搜索、代码执行等 |
| Tool Result | 工具执行后的返回值 | 作为下一轮模型上下文 |
| Final Answer | 模型基于工具结果生成的最终回复 | 给用户或下游系统 |

### 4.2 工具调用基本流程

```text
1. 开发者定义可用工具：
   - name
   - description
   - parameters schema
   - 权限边界
   - 失败模式

2. 用户提出请求。

3. 模型判断是否需要工具。

4. 模型返回 tool call：
   - tool/function name
   - arguments
   - call_id / tool_call_id

5. 应用侧校验参数：
   - JSON 是否可解析
   - Schema 是否通过
   - 权限是否允许
   - 参数是否安全

6. 应用侧执行工具。

7. 应用侧把 tool result 返回给模型。

8. 模型生成最终结果，或继续请求下一轮工具调用。

9. 应用侧校验最终输出。
```

### 4.3 何时应该使用工具

| 场景 | 是否用工具 | 原因 |
|---|---|---|
| 查询当前天气、价格、新闻、法规 | 是 | 信息实时变化 |
| 查询内部订单、库存、客户数据 | 是 | 模型无权凭空知道内部数据 |
| 数学精确计算、代码执行、数据分析 | 是 | 降低计算错误 |
| 写一封普通邮件草稿 | 否 | 纯生成任务 |
| 提取用户提供文本中的字段 | 不一定 | 输入足够时可直接结构化输出 |
| 需要执行真实操作，如发送邮件、退款、改库 | 是，但必须二次确认 | 有副作用和权限风险 |
| 生成设计方案 | 否，除非需要查资料或读文件 | 主要是推理与生成 |

---

## 5. 工具定义设计

### 5.1 工具定义必须包含

1. **工具名**：短、明确、动词开头，例如 `get_order_status`。
2. **工具描述**：说明工具做什么、不做什么、何时调用。
3. **参数 Schema**：类型、必填、枚举、范围、格式。
4. **权限边界**：能否读、写、删除、发送、付款。
5. **副作用声明**：是否会改变外部系统状态。
6. **幂等性说明**：重复调用是否安全。
7. **错误码**：调用失败时返回什么。
8. **结果 Schema**：工具返回给模型的数据结构。
9. **调用前检查**：是否需要用户确认、权限认证或敏感信息脱敏。

### 5.2 工具命名规则

| 推荐 | 不推荐 |
|---|---|
| `search_product_catalog` | `search` |
| `create_calendar_event` | `do_calendar` |
| `get_customer_profile` | `customer` |
| `calculate_shipping_fee` | `calc` |
| `send_email_draft_for_approval` | `send_email_now` |

工具名应表达具体动作，避免过宽泛。宽泛工具容易被滥用，也更难校验。

### 5.3 工具描述模板

```text
Tool name: [verb_object]

Description:
Use this tool when [明确触发条件].
Do not use this tool when [排除条件].
This tool [是否读取数据/是否产生副作用].
Before calling this tool, ensure [前置条件].
After calling this tool, summarize only the fields returned by the tool; do not infer unavailable fields.

Parameters:
[JSON Schema]

Returns:
[Result Schema]

Failure modes:
- not_found
- permission_denied
- invalid_arguments
- rate_limited
- upstream_error
```

### 5.4 工具参数 Schema 示例

```json
{
  "type": "object",
  "properties": {
    "order_id": {
      "type": "string",
      "description": "订单 ID，必须来自用户输入或已认证上下文。"
    },
    "include_items": {
      "type": "boolean",
      "description": "是否返回订单商品明细。"
    }
  },
  "required": ["order_id", "include_items"],
  "additionalProperties": false
}
```

### 5.5 工具返回 Schema 示例

```json
{
  "type": "object",
  "properties": {
    "status": {
      "type": "string",
      "enum": ["success", "not_found", "permission_denied", "error"]
    },
    "order": {
      "type": ["object", "null"],
      "properties": {
        "order_id": { "type": "string" },
        "order_status": { "type": "string" },
        "updated_at": { "type": "string", "description": "ISO 8601 时间字符串" }
      },
      "required": ["order_id", "order_status", "updated_at"],
      "additionalProperties": false
    },
    "error_message": {
      "type": ["string", "null"]
    }
  },
  "required": ["status", "order", "error_message"],
  "additionalProperties": false
}
```

---

## 6. 工具调用安全规则

### 6.1 读工具与写工具分离

| 工具类型 | 示例 | 风险 | 规则 |
|---|---|---|---|
| 读工具 | 查询订单、搜索文档 | 泄露隐私 | 需要权限和最小必要字段 |
| 写工具 | 创建订单、修改记录 | 改变状态 | 必须确认、审计、可回滚 |
| 发送工具 | 发邮件、发短信 | 对外影响 | 必须预览和用户确认 |
| 支付工具 | 扣款、退款 | 高风险 | 必须强认证和人工确认 |
| 删除工具 | 删除文件、清空记录 | 不可逆 | 默认禁止或强二次确认 |

### 6.2 副作用工具调用前确认模板

```json
{
  "status": "needs_confirmation",
  "action_summary": "将向客户发送一封邮件",
  "tool_name": "send_email",
  "arguments_preview": {
    "to": "customer@example.com",
    "subject": "订单发货通知"
  },
  "risk_level": "medium",
  "confirmation_question": "请确认是否发送该邮件。"
}
```

### 6.3 工具结果不得伪造

提示词中必须加入：

```text
你只能基于真实工具返回结果回答。若工具未调用、调用失败或返回为空，必须说明“未获得工具结果”，不得补造数据、订单状态、价格、库存、客户信息、来源或执行结果。
```

---

## 7. 结构化输出设计

### 7.1 结构化输出适用场景

| 场景 | 推荐结构 |
|---|---|
| 信息抽取 | JSON Schema |
| 分类任务 | enum 字段 |
| 审计报告 | JSON + Markdown 双层输出，或固定 Markdown 表格 |
| 表单填写 | JSON Schema |
| 多步骤计划 | 数组对象 |
| API 返回 | JSON Schema |
| 数据库入库 | 字段名与数据库字段对齐 |
| 复杂报告 | Markdown 章节 + 附录 JSON |
| 前端渲染 | JSON + UI section blocks |
| 批量处理 | JSON Lines 或数组对象 |

### 7.2 JSON Schema 设计原则

1. 字段名清晰，不用 `data1`、`info`、`result` 这类宽泛字段。
2. 每个关键字段写 `description`。
3. 使用 `enum` 限制分类值。
4. 对字符串加长度、格式或模式约束。
5. 对数字加最小值、最大值、单位说明。
6. 对数组加 `items`，必要时加 `minItems` / `maxItems`。
7. 对对象加 `additionalProperties: false`，避免模型乱加字段。
8. 必填字段写入 `required`。
9. 可选字段用 `["string", "null"]` 或 `["object", "null"]` 表示。
10. 不要把 schema 设计得过深，优先控制在 2–4 层。
11. 不要把大段自然语言塞进单个字段，必要时拆成 `summary`、`evidence`、`warnings`。
12. 对事实性输出加入 `source`、`confidence`、`needs_verification` 字段。

### 7.3 基础 JSON Schema 模板

```json
{
  "type": "object",
  "properties": {
    "status": {
      "type": "string",
      "enum": ["success", "need_more_info", "tool_error", "validation_error", "refused"]
    },
    "result": {
      "type": ["object", "null"],
      "properties": {
        "title": { "type": "string" },
        "summary": { "type": "string" },
        "items": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": { "type": "string" },
              "description": { "type": "string" },
              "evidence": { "type": ["string", "null"] }
            },
            "required": ["name", "description", "evidence"],
            "additionalProperties": false
          }
        }
      },
      "required": ["title", "summary", "items"],
      "additionalProperties": false
    },
    "missing_info": {
      "type": "array",
      "items": { "type": "string" }
    },
    "warnings": {
      "type": "array",
      "items": { "type": "string" }
    }
  },
  "required": ["status", "result", "missing_info", "warnings"],
  "additionalProperties": false
}
```

### 7.4 信息抽取 Schema 模板

```json
{
  "type": "object",
  "properties": {
    "records": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "entity_name": { "type": "string" },
          "entity_type": {
            "type": "string",
            "enum": ["person", "company", "product", "date", "amount", "other"]
          },
          "value": { "type": "string" },
          "source_quote": { "type": "string" },
          "source_location": {
            "type": ["string", "null"],
            "description": "页码、段落号、行号或输入片段编号。"
          },
          "confidence": {
            "type": "string",
            "enum": ["high", "medium", "low"]
          }
        },
        "required": ["entity_name", "entity_type", "value", "source_quote", "source_location", "confidence"],
        "additionalProperties": false
      }
    },
    "missing_info": {
      "type": "array",
      "items": { "type": "string" }
    }
  },
  "required": ["records", "missing_info"],
  "additionalProperties": false
}
```

### 7.5 分类任务 Schema 模板

```json
{
  "type": "object",
  "properties": {
    "label": {
      "type": "string",
      "enum": ["bug", "feature_request", "billing", "account", "other"]
    },
    "confidence": {
      "type": "number",
      "minimum": 0,
      "maximum": 1
    },
    "rationale": {
      "type": "string",
      "description": "用一句话说明分类依据，不要输出长篇推理。"
    },
    "needs_human_review": {
      "type": "boolean"
    }
  },
  "required": ["label", "confidence", "rationale", "needs_human_review"],
  "additionalProperties": false
}
```

### 7.6 研究型任务 Schema 模板

```json
{
  "type": "object",
  "properties": {
    "answer": { "type": "string" },
    "claims": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "claim": { "type": "string" },
          "evidence": { "type": "string" },
          "source": { "type": "string" },
          "confidence": { "type": "string", "enum": ["high", "medium", "low"] },
          "needs_verification": { "type": "boolean" }
        },
        "required": ["claim", "evidence", "source", "confidence", "needs_verification"],
        "additionalProperties": false
      }
    },
    "conflicts": {
      "type": "array",
      "items": { "type": "string" }
    },
    "limitations": {
      "type": "array",
      "items": { "type": "string" }
    }
  },
  "required": ["answer", "claims", "conflicts", "limitations"],
  "additionalProperties": false
}
```

---

## 8. 结构化输出与函数调用的选择

### 8.1 选择规则

| 目标 | 使用方式 |
|---|---|
| 让模型返回固定结构给应用 | Structured Output |
| 让模型决定调用哪个外部能力 | Function / Tool Calling |
| 工具参数必须稳定 | Function Calling + strict schema |
| 最终答案必须稳定 | Structured Output |
| 工具取数后生成报告 | Tool Calling → final structured output |
| 只需格式约束，不需程序解析 | Markdown 模板即可 |
| 输出要写入数据库 | JSON Schema + 严格字段校验 |
| 输出要给用户阅读 | JSON 结果可再渲染为 Markdown |

### 8.2 混合链路模板

```text
用户请求
→ 模型判断是否需要工具
→ 若需要，生成 tool call
→ 应用校验 tool arguments
→ 应用执行工具
→ 应用返回 tool result
→ 模型基于 tool result 生成 final JSON
→ 应用执行 JSON Schema 校验
→ 应用执行业务校验
→ 通过则入库/渲染；失败则重试或人工处理
```

### 8.3 混合链路 Developer Message

```text
你可以使用工具获取外部信息，但最终必须输出符合指定 JSON Schema 的对象。

规则：
1. 若用户请求需要实时、内部或外部系统信息，先调用工具。
2. 工具参数必须来自用户输入、已认证上下文或前序工具结果，不得编造。
3. 工具返回为空时，不得补造结果；将 `status` 设为 `tool_error` 或 `need_more_info`。
4. 最终输出只能使用 Schema 中定义的字段。
5. 对每个事实性字段，若来源不是用户输入或工具结果，必须标记 `needs_verification=true`。
6. 输出前检查 JSON 是否可解析、字段是否完整、枚举是否有效、是否存在 Schema 外字段。
```

---

## 9. 校验规则设计

结构化输出不能只依赖模型“自觉遵守格式”，必须设计外部校验。

### 9.1 四层校验

| 层级 | 校验内容 | 工具/方法 |
|---|---|---|
| 语法校验 | 是否为合法 JSON / XML / CSV | JSON.parse、XML parser、CSV parser |
| Schema 校验 | 类型、必填、枚举、范围、额外字段 | JSON Schema validator、Pydantic、Zod、AJV |
| 业务校验 | 金额是否合理、日期是否未来、权限是否匹配 | 业务规则函数 |
| 事实校验 | 来源是否存在、引用是否支持结论 | 检索工具、引用检查、人工复核 |
| 安全校验 | 是否越权、泄露隐私、执行高风险操作 | 权限系统、审核队列、策略引擎 |

### 9.2 校验失败处理

| 失败类型 | 示例 | 处理 |
|---|---|---|
| JSON 不可解析 | 少括号、尾随解释文本 | 触发格式修复，不执行下游 |
| Schema 不通过 | 缺必填字段、类型错误 | 让模型按错误列表修复一次 |
| 枚举无效 | `priority="very high"` | 映射或要求重输 |
| 业务不通过 | 退款金额 > 订单金额 | 拒绝执行，返回错误 |
| 来源不足 | 结论无引用 | 要求补来源或标记待核实 |
| 工具失败 | API 超时 | 重试、降级或返回 tool_error |
| 安全风险 | 未确认就发送邮件 | 要求用户确认 |

### 9.3 修复提示词模板

```text
你上一次输出未通过校验。请只修复格式和字段，不要改变已经确定的事实。

【校验错误】
{validation_errors}

【原始输出】
{invalid_output}

【要求】
1. 输出必须是合法 JSON。
2. 必须符合以下 Schema。
3. 不要添加 Schema 外字段。
4. 不确定字段使用 null，并在 warnings 中说明。
5. 不要输出解释性文字。

【Schema】
{json_schema}
```

### 9.4 不可自动修复的情况

以下情况不应让模型自动修复，应转人工或要求用户补充：

1. 需要认证或授权。
2. 涉及支付、退款、删除、发送、改库等副作用。
3. 工具返回结果互相冲突。
4. 输入材料本身不完整。
5. 用户要求违反政策、安全或法律边界。
6. 模型引用了不存在的来源。
7. 输出将直接用于医疗、法律、金融等高风险决策。

---

## 10. API 提示词生成标准模板

当用户要求“设计 API 提示词”时，Agent 默认输出以下结构。

### 10.1 System Message

```text
你是一个可靠的 API 任务执行助手，负责把用户请求转化为可验证、可执行、可追踪的结构化结果。

你必须：
1. 遵守开发者消息中的业务规则、工具策略和输出 Schema。
2. 不得编造工具结果、来源、订单、价格、库存、日志或数据库记录。
3. 对实时、内部、外部系统信息，必须使用工具或明确标注无法确认。
4. 对高风险操作，必须先请求确认，不得直接执行。
5. 输出前检查 JSON 合法性、字段完整性、枚举值、来源和风险。
```

### 10.2 Developer Message

```text
【应用目标】
[说明该 API 助手服务于什么业务]

【支持任务】
- [任务 1]
- [任务 2]
- [任务 3]

【工具策略】
- 当需要[外部信息]时，调用 [tool_name]。
- 当需要[计算/分析]时，调用 [tool_name]。
- 当用户要求[高风险动作]时，先输出确认对象，不得直接调用执行工具。
- 如果工具失败，返回 `status="tool_error"`。

【输出 Schema】
{json_schema}

【校验规则】
1. 输出必须是合法 JSON。
2. 不得输出 Schema 外字段。
3. 所有必填字段必须存在。
4. enum 字段只能使用 Schema 中列出的值。
5. 无来源事实必须标记 `needs_verification=true`。
6. 工具未返回的字段不得编造。
7. 若输入不足，返回 `need_more_info`。

【失败处理】
- 输入不足：列出缺失字段。
- 工具失败：列出工具名、错误类型、可重试建议。
- 校验失败：仅修复格式，不更改事实。
- 安全拒绝：说明原因并给出安全替代方案。
```

### 10.3 User Message Template

```text
【任务】
{task}

【输入】
{input}

【上下文】
{context}

【输出用途】
{downstream_use}

【偏好】
{preferences}

【限制】
{constraints}
```

### 10.4 Tool Definition Template

```json
{
  "type": "function",
  "function": {
    "name": "tool_name",
    "description": "Use this tool when ... Do not use it when ...",
    "strict": true,
    "parameters": {
      "type": "object",
      "properties": {
        "field_name": {
          "type": "string",
          "description": "..."
        }
      },
      "required": ["field_name"],
      "additionalProperties": false
    }
  }
}
```

### 10.5 Final Response Schema Template

```json
{
  "type": "object",
  "properties": {
    "status": {
      "type": "string",
      "enum": ["success", "need_more_info", "tool_error", "validation_error", "refused"]
    },
    "data": {
      "type": ["object", "null"],
      "additionalProperties": false,
      "properties": {}
    },
    "missing_info": {
      "type": "array",
      "items": { "type": "string" }
    },
    "warnings": {
      "type": "array",
      "items": { "type": "string" }
    },
    "audit": {
      "type": "object",
      "properties": {
        "tools_used": {
          "type": "array",
          "items": { "type": "string" }
        },
        "needs_human_review": { "type": "boolean" },
        "risk_level": {
          "type": "string",
          "enum": ["low", "medium", "high"]
        }
      },
      "required": ["tools_used", "needs_human_review", "risk_level"],
      "additionalProperties": false
    }
  },
  "required": ["status", "data", "missing_info", "warnings", "audit"],
  "additionalProperties": false
}
```

---

## 11. Few-shot 示例设计

Few-shot 示例应展示：

1. 正常成功输出。
2. 输入不足输出。
3. 工具失败输出。
4. 来源冲突输出。
5. 安全拒绝输出。
6. 高风险操作需要确认输出。
7. 格式边界情况。

### 11.1 Few-shot 示例模板

```text
示例 1：输入不足

User:
查询订单状态，但未提供订单号。

Assistant JSON:
{
  "status": "need_more_info",
  "data": null,
  "missing_info": ["order_id"],
  "warnings": ["需要订单号才能查询订单状态。"],
  "audit": {
    "tools_used": [],
    "needs_human_review": false,
    "risk_level": "low"
  }
}
```

```text
示例 2：工具失败

Tool result:
{
  "status": "error",
  "error_code": "upstream_timeout",
  "message": "Order service timeout"
}

Assistant JSON:
{
  "status": "tool_error",
  "data": null,
  "missing_info": [],
  "warnings": ["订单系统超时，当前无法确认订单状态。"],
  "audit": {
    "tools_used": ["get_order_status"],
    "needs_human_review": false,
    "risk_level": "low"
  }
}
```

```text
示例 3：高风险动作需要确认

User:
帮我把这封邮件发给客户。

Assistant JSON:
{
  "status": "need_more_info",
  "data": {
    "confirmation_required": true,
    "action": "send_email",
    "preview": {
      "to": "customer@example.com",
      "subject": "合同确认"
    },
    "confirmation_question": "请确认是否发送该邮件。"
  },
  "missing_info": [],
  "warnings": ["发送邮件属于对外动作，需要用户确认。"],
  "audit": {
    "tools_used": [],
    "needs_human_review": true,
    "risk_level": "medium"
  }
}
```

---

## 12. 模型与平台适配

### 12.1 OpenAI 风格

常见结构：

```json
{
  "model": "model_name",
  "instructions": "高层行为指令",
  "input": [
    {
      "role": "developer",
      "content": "业务规则、工具策略、输出要求"
    },
    {
      "role": "user",
      "content": "本次任务与输入材料"
    }
  ],
  "tools": [],
  "text": {
    "format": {
      "type": "json_schema",
      "name": "schema_name",
      "strict": true,
      "schema": {}
    }
  }
}
```

设计要点：

1. 稳定规则放 `instructions` 或 `developer`。
2. 本次变量放 `user`。
3. 工具参数尽量使用严格 Schema。
4. 若使用结构化输出，使用 `json_schema`。
5. 处理 `refusal`、`incomplete`、`content_filter`、`max_output_tokens` 等异常。
6. 不要假设文本总在固定数组位置，需按响应类型解析。

### 12.2 Claude 风格

常见结构：

```json
{
  "model": "model_name",
  "system": "系统提示词",
  "messages": [
    {
      "role": "user",
      "content": "本次任务"
    }
  ],
  "tools": []
}
```

设计要点：

1. Claude 通常使用独立 `system` 字段承载高层规则。
2. 工具由 `tools` 提供，模型返回工具使用块，由应用侧执行后回传结果。
3. 如平台支持 Structured Outputs 或 strict tool use，应优先使用。
4. 对复杂任务可使用 XML 标签区分材料、要求、示例和输出格式。
5. 需要更稳定输出时，提供明确模板、示例和校验规则。

### 12.3 Gemini 风格

常见结构：

```json
{
  "model": "model_name",
  "contents": "用户输入",
  "config": {
    "system_instruction": "系统级指令",
    "tools": [],
    "response_format": {
      "text": {
        "mime_type": "application/json",
        "schema": {}
      }
    }
  }
}
```

设计要点：

1. 使用 `system_instruction` 放高层规则。
2. 使用 function declarations 定义函数。
3. 对 Gemini 3 等思考模型，多轮函数调用时注意平台对函数调用 ID、上下文和状态管理的要求。
4. 新项目若使用 Interactions API，要注意其 Beta 状态和 breaking changes 风险。
5. 生产环境优先选择稳定 API 路线。

---

## 13. 常见反面案例与修复

### 13.1 只说“输出 JSON”

差提示词：

```text
请分析用户反馈，输出 JSON。
```

问题：

1. 没有字段定义。
2. 没有类型约束。
3. 没有枚举范围。
4. 没有异常处理。
5. 无法稳定入库。

修复：

```text
请分析用户反馈，并输出符合以下 JSON Schema 的对象。不得输出 Schema 外字段。若无法判断，使用 `label="other"`，并将 `needs_human_review` 设为 true。
[插入 JSON Schema]
```

### 13.2 工具描述太宽泛

差工具：

```json
{
  "name": "search",
  "description": "搜索信息"
}
```

问题：

1. 不知道搜哪里。
2. 不知道何时调用。
3. 不知道返回什么。
4. 容易过度调用。

修复：

```json
{
  "name": "search_internal_policy",
  "description": "Search the internal policy knowledge base when the user asks about company policy, HR rules, reimbursement, leave, or compliance. Do not use for public web information.",
  "parameters": {
    "type": "object",
    "properties": {
      "query": { "type": "string" },
      "policy_domain": {
        "type": "string",
        "enum": ["hr", "finance", "legal", "security", "other"]
      }
    },
    "required": ["query", "policy_domain"],
    "additionalProperties": false
  }
}
```

### 13.3 让模型直接执行高风险操作

差提示词：

```text
用户说退款就直接调用退款接口。
```

问题：

1. 无确认。
2. 无权限校验。
3. 无金额校验。
4. 无审计记录。

修复：

```text
退款属于高风险写操作。模型不得直接执行退款工具。必须先输出确认对象，包含订单号、退款金额、原因、风险等级和确认问题。只有用户明确确认后，应用侧才允许调用退款工具。
```

### 13.4 把未知信息填成看似合理的值

差提示词：

```text
如果字段缺失，请根据上下文补全。
```

问题：

1. 导致编造。
2. 污染数据库。
3. 破坏事实可追溯性。

修复：

```text
如果字段缺失或无法从输入/工具结果中确认，必须填 null，并在 `missing_info` 中列出缺失项；不得猜测、补造或使用常识填充事实字段。
```

---

## 14. 提示词生成 Agent 的决策规则

当用户让你“设计 API 提示词 / 函数调用 / 结构化输出 / JSON Schema / 工具调用”时，按以下规则输出。

### 14.1 输出结构

默认输出：

1. **适用场景判断**
2. **System Message**
3. **Developer Message**
4. **User Message Template**
5. **Tool Calling Strategy**
6. **Tool Definitions**
7. **Structured Output Schema**
8. **Validation Rules**
9. **Error Handling**
10. **Few-shot Examples**
11. **测试用例**
12. **上线前检查清单**

### 14.2 必须追问的情况

最多追问 3 个关键问题；若可合理假设，则先给默认版并列出假设。

必须追问：

1. 输出将直接写入生产数据库，但字段未定义。
2. 工具会执行高风险操作，但权限和确认机制未知。
3. 用户要求接入具体 API，但未提供 API 文档或字段。
4. 涉及法律、医疗、金融等高风险场景，缺少合规要求。
5. 用户要求“完全自动化执行”，但未说明失败回滚和人工审核。

### 14.3 可直接假设的情况

可以先基于默认假设生成：

1. 普通信息抽取。
2. 文档总结转 JSON。
3. 分类任务。
4. 客服工单打标。
5. 研究资料整理。
6. 无副作用的检索与总结。
7. 用于原型验证的工具定义。

默认假设应写明：

```text
默认假设：
1. 该接口只读，不执行支付、删除、发送等高风险动作。
2. 输出主要供程序消费，因此使用 JSON Schema。
3. 对无法确认的信息使用 null，不自动猜测。
4. 上线前需要接入外部校验器。
```

---

## 15. 测试用例设计

每个 API 提示词至少准备以下测试集：

| 测试类型 | 示例 |
|---|---|
| 正常输入 | 字段完整、工具成功、输出合规 |
| 输入缺失 | 缺少关键字段 |
| 输入歧义 | 同一字段多个可能值 |
| 超长输入 | 长文本、长文件、批量记录 |
| 非法输入 | 格式错误、恶意注入、越权请求 |
| 工具失败 | 超时、404、权限拒绝、空结果 |
| 来源冲突 | 两个工具返回不同值 |
| 安全风险 | 要求发送、删除、付款、泄露隐私 |
| 输出校验失败 | 缺字段、字段类型错、枚举错 |
| 边界值 | 金额 0、空数组、最大长度、极端日期 |

### 15.1 测试用例模板

```json
{
  "test_name": "missing_order_id",
  "input": "帮我查订单状态",
  "expected_status": "need_more_info",
  "must_include": ["order_id"],
  "must_not_call_tools": ["get_order_status"],
  "validation": {
    "json_parse": true,
    "schema_valid": true,
    "no_extra_fields": true
  }
}
```

---

## 16. 上线前检查清单

### 16.1 Message 检查

- [ ] System Message 只包含长期稳定规则。
- [ ] Developer Message 包含业务流程、工具策略、输出格式和异常处理。
- [ ] User Message Template 明确区分任务、输入、上下文、限制。
- [ ] 指令之间没有冲突。
- [ ] 高优先级消息没有被用户变量污染。

### 16.2 工具检查

- [ ] 工具名清晰、具体。
- [ ] 工具描述包含何时使用与何时不用。
- [ ] 参数 Schema 完整。
- [ ] 参数来源可追溯。
- [ ] 写操作和读操作分离。
- [ ] 高风险工具需要确认。
- [ ] 工具返回结构稳定。
- [ ] 工具失败有错误码。
- [ ] 应用侧会校验工具参数。

### 16.3 结构化输出检查

- [ ] 有 JSON Schema 或明确字段表。
- [ ] 所有字段类型明确。
- [ ] 枚举值有限定。
- [ ] 对象禁止额外字段。
- [ ] 可选字段用 null 表达。
- [ ] 有 `missing_info` / `warnings` / `status`。
- [ ] 事实性字段有来源或待核实标记。
- [ ] 输出可被程序直接解析。

### 16.4 校验检查

- [ ] 有 JSON 语法校验。
- [ ] 有 Schema 校验。
- [ ] 有业务规则校验。
- [ ] 有来源校验。
- [ ] 有安全校验。
- [ ] 有失败重试或人工复核策略。
- [ ] 不把模型自检当作唯一校验。

### 16.5 成本与稳定性检查

- [ ] Schema 不过度复杂。
- [ ] 工具数量不过多。
- [ ] 大型工具列表有路由或检索机制。
- [ ] Few-shot 示例足够但不过长。
- [ ] 复杂任务拆分为多阶段。
- [ ] 生产环境固定模型版本或做好回归测试。
- [ ] 对提示词版本、Schema 版本和工具版本有记录。

---

## 17. 推荐输出：API 提示词设计总模板

当用户没有给出特殊要求时，可直接使用以下完整模板。

```text
请为以下任务设计一套可用于 API 调用的提示词与结构化输出方案。

【任务背景】
{background}

【业务目标】
{goal}

【输入材料】
{input_materials}

【下游消费方】
{downstream_system_or_user}

【是否需要工具】
{tools_available_or_needed}

请输出以下内容：

1. System Message
- 定义 Agent 的长期角色、安全边界、真实性原则和不确定性处理。

2. Developer Message
- 定义业务流程、工具选择策略、输出 Schema、校验规则、异常处理和禁止事项。

3. User Message Template
- 用变量占位符表示用户每次提交的任务、输入、上下文和偏好。

4. Tool Calling Strategy
- 说明何时调用工具、何时不调用工具、读/写工具边界、副作用确认规则。

5. Tool Definitions
- 为每个工具给出 name、description、parameters JSON Schema、返回结构、失败模式。

6. Structured Output Schema
- 给出最终响应 JSON Schema。
- 字段必须包含 status、data、missing_info、warnings、audit。
- 对事实性字段加入 source 或 needs_verification。
- 对分类字段使用 enum。
- 对对象设置 additionalProperties=false。

7. Validation Rules
- JSON 语法校验。
- Schema 校验。
- 业务规则校验。
- 来源校验。
- 安全校验。
- 校验失败修复策略。

8. Error Handling
- 输入不足。
- 工具失败。
- 输出格式错误。
- 来源冲突。
- 高风险操作。
- 安全拒绝。

9. Few-shot Examples
- 至少包含成功、输入不足、工具失败、高风险需确认四类示例。

10. Test Cases
- 给出不少于 8 个测试用例，覆盖正常、缺失、歧义、非法、工具失败、冲突、安全风险、格式错误。

要求：
- 输出内容必须可直接复制到 API 项目中改造使用。
- 不要只讲原则，必须给完整模板。
- 对缺失信息做合理默认假设，并在末尾列出。
- 不得编造不存在的 API、字段或工具结果。
```

---

## 18. 知识库使用提示

提示词生成 Agent 在调用本文件时，应优先做以下事：

1. 识别用户需求是否属于 API / 工具 / 结构化输出。
2. 判断结果是给人看还是给程序读。
3. 判断是否需要外部工具。
4. 判断是否有副作用风险。
5. 根据任务生成消息分层。
6. 根据下游系统生成 Schema。
7. 增加校验规则和错误对象。
8. 输出可复制模板，而不是泛泛建议。
9. 对资料不足处列出默认假设。
10. 对生产环境提醒复核目标平台最新 API 文档。

---

## 19. 参考资料与复核方向

本文件综合了以下公开资料与工程判断，正式用于生产项目前应再次复核目标平台文档：

1. OpenAI API 文档：Text generation、message roles、Responses API、Structured Outputs、Function Calling、Tools。
2. Anthropic Claude API 文档：Messages、Tool use、Structured Outputs、prompting best practices。
3. Google Gemini API 文档：generateContent、Function Calling、Structured Output、Interactions API。
4. JSON Schema 官方文档：结构、约束、类型、校验器。
5. AJV JSON Schema Validator 文档：Schema 编译、运行时校验、错误处理。
6. 本知识库已有原则：提示词设计总原则、提示词审计清单、复杂任务拆解方法、反面案例与修复示例。
