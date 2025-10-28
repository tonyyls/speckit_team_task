```markdown
# Research: 团队任务面板（Phase 0）

**Related spec**: ../spec.md
**Created**: 2025-10-29

## Overview

本文档针对 plan.md 中的 NEEDS_CLARIFICATION 项进行研究、决策与替代方案列举，以便在 Phase 1 确定设计与合约。

### 1. AUTH_METHOD

Decision: 在 MVP 阶段采用本地认证 + JWT 会话（短期内），并保留 OAuth2/OIDC 集成的扩展点。

Rationale:
- 本地认证实现简单，便于快速上线与与 SQLite 集成。  
- 若日后需要企业 SSO，可通过 OAuth2/OIDC 插件或中间认证服务（Auth0/Keycloak）进行替换，保持兼容性。  

Alternatives considered:
- A) OAuth2/OIDC（优点：企业友好、支持 SSO；缺点：实现/运维成本较高）
- B) 完全托管 Auth 服务（Auth0, Clerk）（优点：减少自建成本；缺点：依赖第三方，可能收费）

Migration path: 把认证抽象为 service 层，初期内部实现 JWT；后续替换为 OAuth2 provider 时，仅需替换 service 实现并保留相同接口。

### 2. PERFORMANCE_TARGETS

Decision: 采用 Spec 中的 UI 级目标作为初始目标（管理视图加载 <5s 在 1000 活跃任务）。对于后端 API 设定保守目标：单请求 p95 < 500ms（在典型硬件/云环境下）；若需更严格目标（p95 <200ms），在 Phase1 再定义并优化。

Rationale:
- 管理视图大多涉及聚合查询与可视化，端到端小于 5s 对用户可接受。对 API 设置 p95 < 500ms 可作为后端优化目标。

Alternatives: 直接定义严格的低延迟要求（需要更复杂缓存/索引/分页），或放宽为 10s（引导更简单实现）。选 500ms 是折中方案。

### 3. DEPLOYMENT_ENV

Decision: 初版使用容器化部署（Docker）部署到单一云 VM 或小型云实例（例如 AWS/GCP/Hetzner），并将 SQLite 用作单节点数据存储；同时在设计中保留迁移到 Postgres 的脚本与数据模型兼容层。

Rationale:
- 容器化便于本地开发与部署一致性；单实例与 SQLite 配合良好。  
- 若后续需要扩展，迁移到托管 DB 服务能降低运维复杂度。

Alternatives:
- Serverless (不推荐配合 SQLite，因为多实例导致文件锁/一致性问题)  
- 直接使用托管数据库（Postgres）：更稳健但初期增加运维/成本。

## Research tasks / action items

- 在实现前确认：是否需要企业 SSO（若是，优先考虑 OAuth2 集成）。
- 制定简单的基准脚本（示例：生成 1k、10k 任务并测量管理视图查询延迟）。
- 编写数据库迁移 & 备份文档（确保从 SQLite 向 Postgres 迁移路径清晰）。

``` 
