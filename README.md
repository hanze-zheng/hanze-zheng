# Hi, I'm 郑瀚泽 (Ze) 👋

**Java & Python AI Agent / RAG Application Developer** · CS Undergrad (Class of 2028)  
🎯 专注 **企业级 AI Agent 工程化（Harness Engineering）、可控工作流编排与 RAG 离线评测调优**  
📮 Email: `2956239694@qq.com` ｜ 🟢 开放 **AI 应用开发日常实习**（可随时到岗）

---

## 🧭 工程关注方向

- **Agent 工程化与可靠性**：多 Agent 状态机编排（LangGraph4j）、Policy-as-Code 权限门禁、人工审批（HITL）、PostgreSQL Checkpoint 持久化与异步任务恢复。
- **可量化 RAG 检索调优**：Elasticsearch + Qdrant 混合检索、IBM Docling 结构化文档解析、RRF + IDF 重排融合与单变量可控消融评测。
- **后端高可靠与安全治理**：Java 21 / Spring Boot / WebFlux / R2DBC / DDD 多模块、分布式幂等与租约调度、PostgreSQL 强制 RLS 多租户隔离与容器沙箱。

---

## 🚀 核心项目展示

### 1. 「协作方舟」AI 智能项目管理平台 · [`zhz-diaozhatian/task`](https://github.com/zhz-diaozhatian/task)

基于 **Java 21 + Spring Boot + WebFlux + R2DBC + LangGraph4j + ES + Qdrant + IBM Docling + Spring AI MCP** 构建的 7 模块 DDD 智能项目管理平台，打通需求分析、任务拆解、人员匹配与人工审批落库闭环。

```mermaid
flowchart LR
    U["需求输入"] --> R["RequirementAgent"]
    R --> T["TaskAgent"]
    T --> M["MatchAgent"]
    RAG["ES + Qdrant + Docling 混合检索"] -.-> R
    RAG -.-> T
    R & T & M --> V["规则 + 语义双校验 / ReThink"]
    V --> H["人工审核 (HITL)"]
    H --> DB[("候选表 → 事务发布 → 正式业务表")]
```

- **RAG 6 路可控消融实测（`task-eval` 3 类技术文档 / 30 题离线消融集，SHA-256 冻结语料）**：
  引入 **IBM Docling Sidecar** 与 3 项下游修复（CommonMark 反转义、代码块保序合并、候选池 IDF + Min-Max RRF `0.65/0.35` 单调融合），纯检索耗时 **2.0–5.3 ms（不含模型推理）**：

  | 检索策略（离线消融对照） | Recall@5 | MRR@5 | nDCG@5 |
  | --- | ---: | ---: | ---: |
  | Baseline: `vector-only` | 76.7% (23/30) | 0.564 | 0.704 |
  | `bm25-only` | 86.7% (26/30) | 0.686 | 0.839 |
  | `hybrid-rrf` | 83.3% (25/30) | 0.653 | 0.799 |
  | **Final: `hybrid-rrf + breadcrumb + bigram + rerank`** | **86.7% (26/30)** | **0.781 (+38.5%)** | **0.889 (+26.3%)** |

- **长任务异步重构与断点恢复**：针对 `RETHINK` 同步调用超 15s 触发前端取消与中断异常的问题，重构为异步 `Submission + Worker + 202 Accepted + Idempotency-Key + SSE` 推送，配合 PostgreSQL Checkpoint 持久化与执行租约，实现提交 `<2s`、页面刷新可恢复。
- **Spring AI 只读 MCP 网关**：基于 Spring AI Streamable HTTP 与飞书用户 OAuth 加密存储自研只读飞书文档 MCP 网关（默认关闭写操作）。

---

### 2. Harnis 多租户 AI Agent 运行与安全治理实践（Python）

基于 **Python 3.12 + FastAPI + PostgreSQL（强制 RLS）+ Redis + Docker 沙箱** 的企业级多租户 Agent 治理实践：
- **强制租户隔离**：PostgreSQL `ENABLE / FORCE RLS` + 非表所有者账号 + 事务级 `tenant_id` 上下文，并通过 `SECURITY DEFINER` 固定 `search_path = public, pg_temp` 防止临时表遮蔽。
- **分布式租约队列与僵死收割**：基于 `turn_jobs` + `FOR UPDATE SKIP LOCKED` 多 Worker 抢占、`lease/3` 后台心跳续约、Redis 会话锁与 `version` 乐观锁僵死会话收割，防止慢 Worker 回写覆盖。
- **防篡改审批与隔离执行**：高危工具审批凭证与操作内容 SHA-256 哈希绑定并在执行前二次校验；不可信代码在一次性 Docker 只读无网非 root 沙箱内运行。

---

### 3. 跨境电商智能导购与售后风控 Agent（实习实践）

- **Java Spring Boot + Python FastAPI + MCP** 混合架构：海外买家多语种参数/税费咨询走确定性查库防幻觉；30 天退货时效、金额分级与定制品不可退规则下沉为 Java 策略门禁（超额转 HITL 审批），配合幂等键与 Redis 锁防止并发重复退款。

---

## 🛠️ 技术栈

| 领域 | 技术与实践 |
| --- | --- |
| **Java 后端** | Java 21 · Spring Boot · WebFlux (Reactor) · Spring Security · JWT · DDD · Maven 多模块 |
| **AI Agent & RAG** | ReAct / Plan-and-Execute / Reflection · Multi-Agent · LangGraph4j · LangChain4j · Spring AI · MCP · A2A · ES + Qdrant · Eval 评测 |
| **数据与基础设施** | PostgreSQL (MVCC / RLS / R2DBC) · Redis (分布式锁 / 幂等) · Docker |
| **Python & 工具** | Python (FastAPI / Pydantic) · Claude Code · Codex |

---

## 📫 联系我

- **Email**：`2956239694@qq.com`
- **欢迎交流**：Java AI 应用开发、Multi-Agent 工程治理、RAG 评测调优与日常实习机会！
