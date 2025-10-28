```markdown
# Data Model: 团队任务面板

**Feature**: 团队任务面板  
**Created**: 2025-10-29

## Entities

1. Task
  - id: UUID
  - title: string (required)
  - description: text
  - priority: enum (low, medium, high)
  - tags: string[]
  - due_date: datetime
  - estimated_hours: number
  - status: enum (unassigned, in_progress, done, cancelled)
  - assignee_id: FK -> User (nullable)
  - creator_id: FK -> User
  - created_at: datetime
  - updated_at: datetime
  - completed_at: datetime (nullable)

2. User
  - id: UUID
  - name: string
  - email: string (unique)
  - role: enum (admin, member, readonly)
  - team_id: FK -> Team

3. Team
  - id: UUID
  - name: string
  - member_ids: list of User ids

4. Assignment (audit)
  - id: UUID
  - task_id: FK -> Task
  - user_id: FK -> User
  - assigned_at: datetime
  - source: enum (admin, claim)

5. ViewPreset
  - id: UUID
  - user_id: FK -> User
  - name: string
  - filters: JSON
  - layout: JSON (visualization config)

6. Report
  - id: UUID
  - start_date, end_date
  - metrics: JSON
  - generated_at

## Validation rules

- title length > 0
- due_date >= created_at (if present)
- status transitions: unassigned -> in_progress -> done; allow cancelled from any state (record audit)

## Notes on SQLite

- 使用 SQLite 时请将写操作尽可能序列化，避免高并发写入造成锁等待；考虑使用 WAL 模式并定期备份数据库文件。

``` 
