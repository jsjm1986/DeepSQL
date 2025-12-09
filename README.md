# 项目名称：DeepSQL (Deep Semantic Query Logic)

| 文档类型： | 版本： | 适用阶段： |
| --- | --- | --- |
| 技术架构规范 (Technical Specification) | V3.0 (Enterprise Edition - 2025 Standard) | 生产环境构建 (Production Build) |

## 0. 文档目的与范围
- 目的：为 DeepSQL 的设计与开发提供可落地、唯一化的技术规范，覆盖架构、模块职责、接口、技术栈与风险。
- 受众：架构师、后端/数据/前端工程师、DevOps、安全与测试。
- 范围：生产级 Text-to-SQL + 可视化链路（LangGraph 1.x + DSPy + MCP + Skills（流程描述）+ E2B 沙箱），不含业务报表定义。

## 1. 系统概述 (System Overview)

### 1.1 建设目标
本系统旨在构建一个企业级 Agentic BI (代理式商业智能) 平台，通过多智能体协作架构，解决复杂业务场景中的查数准确性、逻辑复杂性和结果呈现问题。系统需实现从“自然语言提问”到“交互式图表分析”的全链路自动化，并具备 自我修正 (Self-Correction) 与 歧义主动澄清 (Active Disambiguation) 能力。

### 1.2 核心设计原则
- 准确性优先：通过“记忆+雷达”双重校验，并引入 Human-in-the-loop (人机协同) 机制解决语义歧义。   
- 逻辑严谨性：分解+多路生成+裁判博弈；复杂推理统一由 DeepSeek-V3.2 处理长链 SQL 逻辑。   
- 协议标准化：全面采用 MCP (Model Context Protocol) 暴露数据与工具，解耦模型与基础设施。   
- CodeAct 可视化：采用 Python 代码生成范式替代静态 JSON 配置，提升数据清洗与复杂图表生成的灵活性。   
- 安全零信任：内置成本熔断，所有生成代码强制在 E2B 沙箱执行。   
- 自进化能力：引入 DSPy 自动编译 Prompt/CoT，结合验证集迭代优化。

## 2. 系统总体架构 (System Architecture)
系统采用 LangGraph Supervisor 多智能体编排架构，结合 MCP 工具协议与 E2B 沙箱。Supervisor 作为总控大脑，维护全局状态 (State)，根据任务复杂度动态调度各垂直领域的 Agent。

### 2.1 角色职责定义
| 模块名称 | 角色代号 | 核心职责 (Responsibilities) | 输入 (Input) | 输出 (Output) |
| --- | --- | --- | --- | --- |
| Supervisor | 总控大脑 | 意图识别、任务路由、状态管理、人机交互中断 (Interrupt) | 用户 Query | 最终响应 / 澄清追问 |
| Ambi-Resolver | 歧义消除者 | 检测模糊概念，生成多选项反问用户 | Query + Schema | 明确意图 / 澄清选项 |
| Data Sniper | 侦察兵 | Schema 剪枝、高基数值检索 (Value Retrieval)，MCP Client 调用 list_tables/get_ddl/search_values | Query + 全量 Schema | 精简 Schema + 值映射 |
| Logic Architect | 构建者 | 基于 DSPy + MAC-SQL 分解策略生成多路 SQL（长链推理由 DeepSeek-V3.2 承担） | Schema + 映射表 | 候选 SQL 列表 |
| The Judge | 裁判官 | 语法校验、逻辑评审、自修正反馈 (Self-Correction)，EXPLAIN 成本熔断 | 候选 SQL + 执行结果 | 获胜 SQL / 修正建议 |
| Viz Expert | 图表专家 | CodeAct (Python) 数据清洗与绘图代码生成，在 E2B 沙箱执行 | Result Set | Python 绘图代码 |

### 2.2 核心数据流向 (Core Data Flow)

```mermaid
graph TD
    User[用户终端] --> Supervisor
    
    subgraph "S0: 交互与澄清层 (New)"
        Supervisor -- "歧义检测" --> Ambi
        Ambi -- "发现歧义" --> HumanLoop((用户确认))
        HumanLoop -- "明确意图" --> Supervisor
    end

    subgraph "S1: 感知层"
        Supervisor --> Sniper
        Sniper --> VectorDB[(向量数据库)]
        note1
    end
    
    subgraph "S2: 决策层"
        Sniper --> Architect[Logic Architect]
        Architect -- "多路候选" --> Judge
        Judge -- "错误/空结果" --> Architect
        note2[循环: Error Feedback Loop]
    end
    
    subgraph "S3: 执行与表现层"
        Judge -- "获胜 SQL" --> DB[业务数据库]
        DB -- "Raw Data" --> Viz[Viz Expert]
        Viz -- "Python Code" --> Sandbox
        Sandbox -- "Chart JSON/Image" --> Supervisor
    end
    
    Supervisor --> User
```
- 说明：note1 表示感知层输出“实体映射 & Schema 子集”；note2 表示决策层的 Error Feedback Loop。

## 3. 功能模块详细设计 (Detailed Design)

### 3.1 模块一：增强型双驱输入引擎 (Enhanced Dual-Drive Engine)
核心升级：引入高基数列 (High-Cardinality Columns) 的向量索引机制，解决“模糊搜索”准确率低的问题。

输入：用户 Query、全量 Schema、向量库。输出：精简 Schema、Value Mapping。

- Schema 剪枝 (Graph-based Pruning)：利用表间外键拓扑图，保留与核心实体表距离 <= 2 跳的关联表，避免上下文超长。
- 语义值映射 (Value Vector Index)：针对高基数列（如 product_name, client_address），构建独立的向量索引；top-k=5，score 阈值建议 >0.7。
- 流程：用户提问 "iPhone 15 销量" -> 检索向量库 -> 匹配数据库真实值 "IP15_PRO_MAX" -> 注入 Prompt。
- 约束：禁止直连生产库；Schema/样本数据需脱敏；向量库仅存结构/枚举值，不存明文敏感字段。
- 接口：通过 MCP Server 暴露 list_tables(), get_ddl(), search_values()，供 Data Sniper 调用。

### 3.2 模块二：自愈式裁判系统 (Self-Healing Judge Pipeline)
核心升级：从单纯的“拒绝执行”升级为“错误反馈与自我修正”。

输入：候选 SQL + 执行结果 + DDL。输出：获胜 SQL / 修正建议。

- Layer 1: 静态检查：SQL Injection Guard (sqlglot)，拦截 DROP/DELETE/UPDATE/DDL；检查表/列存在性；方言转换。
- Layer 2: 动态反馈循环 (The Repair Loop)：事务内预执行，捕获错误上下文回传 Logic Architect；最大重试 3 次。
- 成本熔断：MySQL rows_examined>1e6 或 cost>1e6 拒绝；Postgres cost>5e5 拒绝；检测全表扫描/笛卡尔积直接拒绝；仅允许 Read-Only 账号；熔断提示用户并可选降采样/缩表重试。

### 3.3 模块三：CodeAct 可视化引擎 (CodeAct Visualization Engine)
核心升级：放弃直接生成 JSON，改为生成并执行 Python 代码，提升灵活性。

输入：Result Set，用户意图。输出：Python 绘图代码 + ECharts JSON + 洞察摘要。

- 代码生成：LLM 生成 Python，使用 pandas 处理空值/时间格式/透视，pyecharts 或 plotly 生成图表；最终落地为 ECharts 配置（输出 HTML/Base64/JSON）。
- 安全沙箱 (Secure Sandbox)：E2B Sandbox（唯一选型），禁网，CPU<0.5 vCPU，Memory<512MB，Timeout<10s，白名单依赖（pandas、numpy、pyecharts/plotly、json）；可按租户调节但须在配置中心登记。
- 产出校验：生成图表前先对数据做非空/范围检查，防止空图或异常值误导。

### 3.4 模块四：歧义消解 (Ambi-Resolver)
功能：当 Logic Architect 发现用户提问有多种解释（例如 "Q1" 指 "自然年 Q1" 还是 "财年 Q1"）时，触发中断。

- 触发条件：候选 SQL 逻辑差异过大；时间/区域/币种等多义字段；向量匹配置信度低。
- 交互：生成结构化选项 {"question": "您指的 Q1 是？", "options": ["自然年 (1-3月)", "财年 (4-6月)"]}，用户选择后恢复执行。

## 4. 接口协议定义 (Interface Protocols)

### 4.1 Skills 与 MCP 的定位
- Skills：侧重“如何做/业务流程”，以自然语言/YAML + 文档描述任务、策略、澄清话术与资源引用，按需加载以节省 token。
- MCP：侧重“执行层/工具协议”，标准化暴露 DB/检索/执行等能力，保证跨平台互通与安全可观测。
- 组合方式：用 Skills 组织流程与提示，用 MCP 提供受控的工具调用。
- 兼容策略：所有工具层统一 MCP；若存在旧 Skills，同步提供 Skills → MCP 的对照，并在过渡期维护。

### 4.2 Skills → MCP 对照表（DeepSQL）
| Skills 名称 | 作用 | 对应 MCP 工具 |
| --- | --- | --- |
| schema_pruning | Schema 剪枝与上下文构建 | list_tables, get_ddl |
| value_mapping | 高基数值检索/映射 | search_values |
| readonly_query | 只读查询/采样 | read_only_query |
| plan_explain | 成本计划获取 | plan_explain |

### 4.3 Skills 最小模板（示例）
```yaml
name: schema_pruning
description: "根据业务问题剪枝相关表与字段，生成上下文"
resources:
  - ./docs/schema_pruning/guide.md   # 仅在调用时加载，节省 token
```
Skills.md（同目录）：详细步骤/澄清话术/示例输入输出/注意事项；资源可选（样例 SQL/图示）。

### 4.3 全局状态 (LangGraph State 示例)
```json
{
  "query": "用户自然语言问题",
  "schema_context": "剪枝后的 DDL",
  "value_mapping": {"华东": "East China"},
  "candidates": [{"id": "A", "sql": "SELECT ..."}],
  "winner_sql": "SELECT ...",
  "execution_plan": "EXPLAIN ...",
  "result_preview": [{"ts": "2024-01", "amount": 123}],
  "clarify_needed": false,
  "retries": {"architect": 1, "judge": 0},
  "human_handoff": false
}
```

### 4.4 MCP 工具接口 (必备)
- `list_tables()`：返回表清单（含命名空间/注释），分页上限 200。
- `get_ddl(table_name)`：返回表 DDL（脱敏），禁止返回数据。
- `search_values(table_name, column, pattern, limit=20)`：模糊枚举高基数值。
- `read_only_query(sql, row_limit=1000, timeout=5s)`：只读查询，强制行数上限与超时。
- `plan_explain(sql)`：返回 EXPLAIN 计划（不执行），用于成本熔断。
- 鉴权与安全：MCP Server 需鉴权（Token/MTLS），行数/分页硬限制；脱敏规则（敏感列过滤）；错误码标准化（4xx 参数/鉴权，5xx 服务）。
- 客户端超时/重试：默认超时 5s，重试 2 次（退避），超限直接失败并提示用户。

### 4.5 Data Sniper 输出协议 (Updated)
JSON

```json
{
  "relevant_tables": ["orders", "products"],
  "value_mappings": {
    "iphone 15": {
      "db_value": "IP15_PRO_MAX",
      "column": "product_code",
      "score": 0.92
    }
  },
  "warnings": []
}
```

### 4.6 Viz Expert 交付协议 (CodeAct Mode)
JSON

```json
{
  "strategy": "python_execution",
  "code": "import pandas as pd\nimport plotly.express as px\n...",
  "execution_result": {
    "chart_json": "{...}", 
    "insight_text": "数据表明周末销售额比工作日高 40%。"
  }
}
```

## 5. 技术栈与环境 (Tech Stack)
| 组件类别 | 选型 | 版本/来源 | 说明 |
| --- | --- | --- | --- |
| 编排框架 | LangGraph 1.x (Supervisor + Checkpointer) | >=1.0.0 | Supervisor 调度多 Agent，状态持久化（Postgres）+ LangSmith Trace。 |
| 大模型 | DeepSeek-V3.2（唯一） | API/私有部署 | 统一承担路由、澄清与长链 SQL 推理。 |
| 推理优化 | DSPy | >=1.0 | Signature + 验证集自动 Prompt/CoT 优化，替代手写 PromptTemplate。 |
| 向量检索 | Qdrant | >=1.8 | HNSW + Hybrid 检索，高基数列分库索引，支持分片与副本。 |
| 嵌入模型 | text-embedding-3-large | OpenAI API | Schema 与值索引统一向量空间。 |
| 安全沙箱 | E2B Sandbox | 最新 SDK | 统一隔离执行（禁网、限时、限内存），通过 SDK 调用。 |
| SQL 解析 | SQLGlot + EXPLAIN 成本熔断 | 最新稳定 | AST 防注入、方言转换，rows/cost 超阈值拒绝。 |
| 前端图表 | Apache ECharts | 5.x | 由 Pyecharts/Plotly 生成标准配置。 |
| 缓存与存储 | Redis 7.x + MinIO-S3 | 7.x / 最新 | Semantic Cache、Tool 调用缓存，存储中间产物。 |
| 监控与可观测 | LangSmith + Prometheus/Grafana | 最新 | 链路追踪、指标与日志审计。 |
| 工具协议 | MCP | 2025-06 规范 | 统一封装 DB/检索/执行工具，解耦模型与基础设施。 |

## 6. 开发实施计划 (Updated)
- 阶段一：基础骨架
  - 搭建 LangGraph 1.x Supervisor + Checkpointer（Postgres），接入 LangSmith 追踪。
  - 部署 E2B 沙箱，打通 Python 执行链路。
  - 接入监控与安全底座：Prometheus/Grafana 基线看板，审计日志链路，PII 脱敏策略落地。
  - 审计字段要求：模型调用散列、工具名、SQL 哈希、用户/租户 ID、耗时、行数、错误码；日志保留≥90天。
  - 验收标准 (DoD)：LangGraph 工作流可运行；E2B 任务成功率≥99%；审计日志完整；基础监控与告警联通。
- 阶段二：双驱感知
  - 实现 Data Sniper，构建 Value Vector Index 处理高基数数据（Qdrant）。
  - 完成 Schema 剪枝与映射管线的评测集与阈值设定。
  - 验收标准：≥200 条问答-SQL/Schema 覆盖集；剪枝召回率≥90%、精确率≥80%；高基数映射 top-1 命中率≥70%、top-3≥90%；MCP 工具覆盖 list_tables/get_ddl/search_values。
- 阶段三：博弈与修正
  - 基于 DSPy 构建 Logic Architect，准备 ≥200 组问答-SQL 验证集，跑自动 Prompt/CoT 优化（统一使用 DeepSeek-V3.2 处理复杂推理）。
  - 开发 The Judge 的 Error Feedback Loop；接入 Ambi-Resolver 前端交互。
  - 引入 Semantic Cache（Redis）：相似 Query 命中直接返回，未命中走全链路；相似度阈值建议 ≥0.85，TTL 10-30 分钟，LRU 逐出，命中失败回退全链路。
  - 验收标准：逻辑准确率（EX 指标）≥90%；自愈循环收敛率≥80%；Ambi-Resolver 触发与恢复链路通过端到端测试；缓存命中正确率 100%（不返错结果）。
- 阶段四：生产化加固
  - 实施 Prompt Injection 防御测试、EXPLAIN 成本熔断策略压测；设置 recursion_limit=10，连续失败 3 次转人工。
  - 全链路性能与成本压测（k6/Locust），审计与告警联调（Prometheus/Grafana）。
  - 固定成本阈值：EXPLAIN rows_examined > 1e6 或 cost 超阈值即拒绝；E2B 资源上限 CPU<0.5 vCPU, Memory<512MB, Timeout<10s。
  - 回滚/人工兜底：触发条件（连续 3 次失败或熔断超限/澄清无解）；Supervisor 记录失败上下文，转人工处理路径可回放状态继续执行。
  - 验收标准：QPS/延迟/成本指标达标；安全红队测试通过；告警漏报=0；人工兜底链路可用；缓存/熔断/沙箱降级行为通过脚本验证。

## 7. 风险与规避 (Risk Control)
- 代码执行风险 (RCE)：
  - 规避：严格限制 Viz Expert 生成代码的 import 库白名单（仅限 pandas, numpy, pyecharts/plotly）；统一在 E2B 沙箱隔离执行，禁网、限时限内存。   
- SQL 注入与删库：
  - 规避：数据库账号仅赋予 SELECT 权限（Read-Only）；Judge 层强制进行 AST 解析，拦截所有 DDL/DML 语句 。   
- Token 成本失控：
  - 规避：引入 Semantic Cache (语义缓存)，对相似 Query 直接返回历史结果，不再调用 LLM 。   
- 数据泄露与合规：
  - 规避：Schema/样本数据脱敏，向量库不存敏感字段；审计模型调用、SQL 下发、沙箱日志；敏感列返回前统一遮蔽。
- 可观测性缺失：
  - 规避：LangSmith 跟踪每条链路；Prometheus/Grafana 监控沙箱资源、LLM 延迟与错误率；异常自动告警。
- 死循环与无限重试：
  - 规避：Supervisor recursion_limit=10；Logic Architect 连续失败 3 次转人工；The Judge 预执行失败即返回错误上下文，不进入无限再生。
