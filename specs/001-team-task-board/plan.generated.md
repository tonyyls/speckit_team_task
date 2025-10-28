```markdown
# Implementation Plan: 团队任务面板

**Branch**: `1-team-task-board` | **Date**: 2025-10-29 | **Spec**: ../spec.md

## Summary

本实施计划基于 `specs/1-team-task-board/spec.md`，目标实现一个团队任务管理应用，支持多维度面板视图、任务领取/分配、统计报表与导出。前端使用 Vite + Vue 3，后端使用 Node.js，数据库采用 SQLite（MVP）。

## Technical Context

**Frontend**: Vite + Vue 3 (推荐使用 Vue Router + Pinia / state management)  
**Backend**: Node.js (建议 Node 18+)  
**Database**: SQLite（MVP），注意：SQLite 适合单节点与低并发场景；若需水平扩展，需切换到 Postgres/MySQL（NEEDS_CLARIFICATION: 参见下文）
**Testing**: Vitest (前端单元与集成)，Jest/Vitest for backend + supertest for API contract tests  
**Target Platform**: Containerized deployment on cloud (Docker) or serverless for frontend;  
**Performance Goals**: 管理视图在典型数据量（例如 1000 条活跃任务）下可感知延迟 <5s（见 Spec SC-003）。详细 API p95 目标待定（NEEDS_CLARIFICATION）
**Constraints**: SQLite 文件锁与并发限制；需在设计时考虑读写策略与备份/迁移路径
**Scale/Scope**: 初版支持单团队或小型多团队（<=1000 活跃任务），长期需支持更多数据时迁移 DB

## Constitution Check

GATE: 必须通过以下项目（来自 `.specify/memory/constitution.md`）：

- 测试驱动 (Test-First)：所有关键用户故事在实现前应有自动化测试（MUST）。
- 静态分析/代码质量：项目必须配置 lint/format 并在 CI 中作为门禁（MUST）。
- 性能目标：每个可发布特性需声明性能目标（MUST）。

当前计划评估：Spec 中包含 TDD 要求与可测性条款，计划将在 Phase 0 明确测试框架与 CI；性能目标需在 Phase 0 细化。无阻止本阶段设计的宪法违规。

## Project Structure (建议)

```
specs/1-team-task-board/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── openapi.yaml
└── tasks.md

frontend/
├── package.json
├── vite.config.ts
└── src/ (vue 组件)

backend/
├── package.json
├── src/
│   ├── server.js
│   ├── controllers/
│   └── services/
└── db/
    └── app.sqlite
```

## Complexity Tracking

若选择 SQLite，用于 MVP 是合理的，但需注意并发写入与备份策略。若必须支持跨实例写入或高并发，应改用关系数据库服务（Postgres 等）。在计划阶段将评估迁移成本并准备迁移任务。

## Phase 0: Outline & Research

待解决的 NEEDS_CLARIFICATION:

1. AUTH_METHOD: 认证/授权方案（内部账号/邮箱密码 vs SSO/OAuth2/OIDC） — 将影响用户管理与权限设计。  
2. PERFORMANCE_TARGETS: 详细 API p95/p99 等指标；Spec 中有 UI 级目标，但需明确后端指标以指导基准测试。  
3. DEPLOYMENT_ENV: 部署目标（单机 VPS / 容器化云 / serverless），影响 DB 选型（SQLite 在 serverless/多实例场景受限）。

Research tasks (Phase 0):

- Research AUTH_METHOD: 比较 OAuth2/OIDC 与本地身份验证的复杂度、用户体验与运维成本。建议在 MVP 选择本地 session+JWT 或使用 OAuth2 (若需要企业 SSO)；在 research.md 做出决定并记录迁移路线。  
- Research PERFORMANCE_TARGETS: 定义 API p95/p99、并发目标与数据量基准（以 1000/10k 活跃任务为样本），并生成基准测试方案。  
- Research DEPLOYMENT_ENV: 比较容器化单机（Docker on cloud）、PaaS（Heroku/Vercel/ Fly）和 serverless 对 SQLite 的影响，给出推荐与迁移路径。

Output: `research.md`（本目录），目标在 Phase0 完成后解决全部 NEEDS_CLARIFICATION

## Phase 1: Design & Contracts

Prereq: research.md complete

Deliverables:

- `data-model.md`：实体、字段、关系与验证规则（见 data-model.md）
- `/contracts/openapi.yaml`：API 合约草案，包含创建/领取/完成/查询任务的 endpoint
- `quickstart.md`：本地运行与开发指引（见 quickstart.md）

## Phase 2: Tasks & Implementation

概要任务（示例，后续将转为 `tasks.md`）

- T001 初始化 frontend (Vite+Vue3, router, pinia, vitest)  
- T002 初始化 backend (Node.js, express/fastify, testing harness)  
- T003 配置 SQLite 与数据迁移脚本（备份/导出机制）  
- T004 编写 Contract Tests (OpenAPI -> tests) 并确保先写测试（TDD）  
- T005 实现用户故事 1-2 的 API 与前端视图（MVP）
- T006 性能基准与监控（benchmarks, tracing, metrics）

## Next steps / Outputs

- 生成并审阅 `research.md` 以决策 AUTH_METHOD、PERFORMANCE_TARGETS、DEPLOYMENT_ENV（Phase 0）
- 在明确后创建 `data-model.md`、`contracts/openapi.yaml` 与 `quickstart.md`（Phase 1）

``` 
