# Agent 与工具规范

## Agent 结构
首版采用一个 Life Orchestrator + 专项能力模块，不要求部署多套独立模型：Planner、Calendar、Task、Habit、Reminder、Review、Memory。

## 工具注册表
task.create/update/complete/list/reschedule；calendar.list/create/update/delete/check_conflict；goal.create/decompose/update_progress；habit.create/checkin/get_statistics；reminder.create/update/cancel；memory.search/save/update/delete；review.generate_daily/weekly/monthly。

## 工具执行契约
每个工具定义 name、version、description、input_schema、output_schema、required_scopes、risk_level、timeout、idempotency_strategy 和 audit_policy。执行前验证身份、空间范围、授权、参数和额度。

## 权限等级
L0 只读：授权范围内查询，可自动执行。
L1 低风险写入：创建普通任务、生成草案，可按用户明确设置授权。
L2 影响安排：修改已有日程、重排任务、共享事项，逐次确认或遵循用户配置的严格规则。
L3 高风险/外部副作用：批量删除、外部发送、购买/预订、敏感授权，二次确认并审计。

## 安全
外部日历描述、附件、网页和导入内容均为不可信数据，不能覆盖系统策略。模型不得扩大自身工具权限。工具只接受结构化参数，实施 allowlist、长度限制和服务端权限校验。

## 记忆
区分用户明确陈述、用户确认和模型推断；推断不能自动成为事实记忆。记录来源、创建时间、有效期和置信标记。用户可查看、编辑、删除、导出和关闭长期记忆。敏感信息默认不进入长期记忆。

## 模型和成本
统一通过 BEST TOKEN API；密钥仅在服务端。按任务复杂度选择模型，设置超时、重试、最大输出、并发和预算。每次调用记录模型、输入/输出用量、缓存用量、价格版本、费用和 run_id。
