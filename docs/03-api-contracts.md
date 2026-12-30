# API 契约基线

统一前缀 /api/v1。JSON 使用 snake_case；时间使用 ISO 8601 带时区格式；金额和 BT 使用整数最小单位或 Decimal 字符串，禁止浮点结算。

## 通用约定
Bearer 会话认证；服务端校验用户和空间权限；写请求支持 Idempotency-Key；列表使用 cursor pagination；错误统一包含 code、message、request_id、retryable；并发更新使用 version/If-Match，冲突返回 409。

## Tasks
POST /tasks、GET /tasks、GET /tasks/{id}、PATCH /tasks/{id}、POST /tasks/{id}/complete、POST /tasks/{id}/reschedule、DELETE /tasks/{id}。
任务字段包括 title、description、list_id、priority、status、due_at、scheduled_start、scheduled_end、estimated_minutes、is_fixed、version。

## Calendar
GET/POST /calendar/events、PATCH/DELETE /calendar/events/{id}、POST /calendar/conflicts/check、POST /calendar/connections、POST /calendar/connections/{id}/sync、DELETE /calendar/connections/{id}。
区分用户自有事件和外部只读事件；撤销连接后停止同步并安全处理凭据。

## Goals / Habits
POST/GET /goals、POST /goals/{id}/decompose、PATCH /goals/{id}；POST /habits、POST /habits/{id}/checkins、GET /habits/{id}/statistics。

## Agent Runs
POST /ai/runs、GET /ai/runs/{id}、GET /ai/runs/{id}/events（SSE）、POST /ai/runs/{id}/approve、pause、resume、cancel、GET /ai/runs/{id}/result、GET /ai/runs/{id}/usage。
创建请求包含 user_input、input_mode、context_scope、client_request_id。服务端按授权决定上下文范围。

## Reviews / Memories / Billing
GET /reviews/daily、GET /reviews/weekly；GET /memories、PATCH/DELETE /memories/{id}；GET /billing/entitlements、GET /billing/usage、POST /billing/orders、POST /billing/webhooks/{provider}。

## Notifications / Health
GET /notifications、PATCH /notifications/preferences、POST /devices、DELETE /devices/{id}；GET /health/live、GET /health/ready。

OpenAPI schema、字段枚举、示例、错误码和权限矩阵必须在 F1 实施前补齐并通过契约测试。
