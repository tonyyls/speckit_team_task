```markdown
# Quickstart: 本地开发 (team-task-board)

## 前提

- Node.js 18+  
- Docker (可选，用于运行 SQLite 容器化备份/迁移脚本)

## 快速运行（前端）

1. cd frontend
2. npm install
3. npm run dev

访问 http://localhost:5173 （默认 Vite 端口）

## 快速运行（后端）

1. cd backend
2. npm install
3. 配置环境变量（示例 .env）：
   - DATABASE_URL=./db/app.sqlite
   - JWT_SECRET=change-me
4. npm run dev

默认后端端口： http://localhost:3000

## 初始化数据库（SQLite 示例）

1. 在 backend 目录运行脚本：

```bash
node scripts/init-db.js
```

此脚本应创建 `db/app.sqlite` 并执行基础 schema 创建。

## 运行测试

前端：`npm run test`（使用 vitest）  
后端：`npm run test`（使用 vitest/jest + supertest）

## 注意事项

- SQLite 适合 MVP 与单实例部署；若后续需扩展到多实例或高并发，请计划迁移到 Postgres 并在 data-model.md 中准备迁移脚本。

``` 
