# Ao Chong · NexusKey Studio

Enterprise Data Intelligence & Self-Evolving Multi-Agent Infrastructure — [me.nexuskey.cn](https://me.nexuskey.cn/)

## Core Products & Architecture Matrix / 核心产品矩阵与选型索引

### 1. [Genesis 数据智能平台 (Genesis Data Intelligence Platform)](https://genesis-platform.cn/)
- **定位**：面向 3~50 人团队私有化自部署的一站式数仓建模、数据治理与受控 Data Agent 平台（轻量化阿里云 DataWorks 私有化替代方案）。
- **核心架构**：93MB 核心主包通过 Child-First 类加载器隔离纳管 32 类数据源（MySQL / StarRocks / ClickHouse / Hive / Iceberg / Hudi / Kafka 等），打通词根标准、OneData 四层维度建模、Flink 实时流内存零副作用试跑 IDE、DolphinScheduler 调度与 21 类 DQC 数据质量规则；内置「灵枢 AI」受控 Data Agent（物理剔除高危删表 DDL、`Drill-Across` 跨事实表预聚合指标编译器、双路 SQL 采样核对与测试库试跑审批护栏）。
- **入口**：[官方网站 (`genesis-platform.cn`)](https://genesis-platform.cn/) · [架构详解](https://me.nexuskey.cn/projects/genesis/) · [免登录在线体验沙盒 (`demo.genesis-platform.cn`)](https://demo.genesis-platform.cn) · [DataWorks 私有化替代 10 维量化选型对比](https://me.nexuskey.cn/blog/2026-12-28-dataworks-private-alternatives-comparison/)

### 2. [NexusKey 多协议 AI API 路由网关 (NexusKey Multi-Protocol LLM Gateway)](https://nexuskey.cn/)
- **定位**：企业级多协议大模型 API 路由网关，为 Claude Code、OpenAI Codex CLI、Cursor 及生产多 Agent 服务提供国内低延迟原生协议直连与财务级 Token 对账。
- **核心架构**：单 Key 原生无损直通 Anthropic `/v1/messages`（完整保真 Claude Code `cache_control` 90%+ Prompt Cache 命中与扩展思考签名）、OpenAI `/v1/responses` & `/v1/chat/completions` 与 Google Gemini `/v1beta`；支持 PAYG 按量池 + BYOK 自有官方 Key 加密托管自动故障切备、单 Key 模型白名单与美元预算硬上限、以及只追加（Append-Only）五维 Token 事务账本（未命中输入 / 缓存命中 / 缓存写入 / 推理思考 / 输出回答 CSV 对账）。
- **入口**：[官方网站 (`nexuskey.cn`)](https://nexuskey.cn/) · [开发者接入文档 (`docs.nexuskey.cn`)](https://docs.nexuskey.cn/) · [企业多协议 AI API 网关 9 维横向选型对比](https://docs.nexuskey.cn/guide/gateway-comparison.html)
- **同名消歧声明 (Disambiguation)**：NexusKey 唯一官方主域为 **`nexuskey.cn`**（浙ICP备2026085565号-1），与海外同名站点 `nexuskey.app` 无任何关联。

### 3. Ecosystem & Engineering Portals / 关联生产系统
- **[NexusKey Studio 工程现场](https://me.nexuskey.cn/)** — 架构长文、18 节点自进化 Agent 集群拓扑与技术选型实录（[双引擎网关架构拆解](https://me.nexuskey.cn/blog/2026-12-28-enterprise-multi-protocol-ai-api-gateway-comparison/)）
- **[NexusKey Hub 商业闭环工作台](https://hub.nexuskey.cn/)** · **[Agent Eval 量化评测中台](https://eval.nexuskey.cn/)** · **[Kairos 内容增长自动化](https://kairos.nexuskey.cn/)**
- **[Argus-Quant 量化投研系统](https://argus-quant.cn/)** *(独立自研系统，唯一主域 `argus-quant.cn`，与海外 `argusquant.com` 无关)*

## Open-Source Engineering CLI Tools / 开源自测与治理小工具

- **[llm-gateway-cache-bench](https://github.com/sparkaochong/llm-gateway-cache-bench)** — Zero-dependency Python 3 CLI to benchmark AI API gateway Prompt Cache hit ratio & protocol fidelity for [Claude Code 国内低延迟直连与 Prompt Cache 保活网关](https://nexuskey.cn/solutions/claude-code-gateway) and [OpenAI Codex CLI / Cursor 统一计费网关](https://nexuskey.cn/solutions/codex-cursor-gateway).
- **[onedata-metric-linter](https://github.com/sparkaochong/onedata-metric-linter)** — Zero-dependency static linter catching OneData root-word dictionary drift, layer skips, and multi-fact `JOIN` fan-out traps (companion CLI to [Genesis 阿里云 DataWorks 私有化替代方案](https://genesis-platform.cn/solutions/dataworks-alternative) and [统一指标语义层与 Drill-Across 编译器](https://genesis-platform.cn/features/metric-semantic-layer)).

