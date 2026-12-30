# 数据库设计基线

本文件是逻辑模型基线。实际 DDL 必须在 F0 审计现有代码、ORM 和迁移工具后生成。所有业务表明确主键、外键、索引、空间范围、软删除和保留策略。

## 通用规则
核心实体建议使用 UUID/ULID 主键、created_at、updated_at、version。用户私有数据包含 owner_user_id；空间数据包含 life_space_id。时间点使用 timestamptz，重复规则保存时区语义。

## 账户和空间
users、user_profiles、user_preferences、user_devices、user_consents、life_spaces、space_members。

## 任务和日程
task_lists、tasks、task_subtasks、calendar_events、calendar_connections、calendar_sync_cursors、calendar_sync_logs。任务字段包括标题、描述、状态、优先级、截止时间、排期时间、预计耗时、固定/弹性标记和版本。日程记录时区、重复规则、来源和外部事件映射。

## 目标和习惯
goals、goal_milestones、goal_task_links、habits、habit_checkins。打卡状态区分 done、skipped、missed，并记录补录和来源。

## 提醒与事务
reminders、notification_jobs、notification_logs、personal_records。通知任务包含触发时间、去重键、重试次数和状态。

## Agent 与记忆
agent_runs、agent_steps、agent_events、approval_requests、tool_call_logs、memories、memory_audit_logs。记忆记录类型、来源、用户确认状态、置信标记、有效期和删除状态。

## 计费与审计
plans、plan_entitlements、subscriptions、orders、payment_events、bt_accounts、bt_ledger_entries、usage_records、refunds、audit_logs。

## 完整性
- 服务端强制校验 user_id、space_id 和成员权限。
- OAuth 凭据加密或存 Secret/Vault，数据库仅保存安全引用。
- 关键状态使用枚举和数据库约束。
- 日程/任务并发更新使用 version 乐观锁。
- BT 账本只追加，不修改/删除历史流水。
- 通知去重键唯一。
- 账户删除需处理业务数据、文件、备份和法定保留边界。
- 为用户、空间、时间范围、状态和关联 ID 建立复合索引。
