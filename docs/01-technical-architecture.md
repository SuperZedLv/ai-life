# 技术架构

## 架构原则
首版采用模块化单体 + 独立 Scheduler/Worker，避免过早微服务化。模块边界清晰，后续按负载拆分。服务端是个人数据权威来源，三端共享 API 和身份体系。

## 技术栈
- Web：Next.js、React、TypeScript。
- Mobile：React Native、Expo；日历、推送、麦克风和后台能力按平台原生适配。
- Backend：Python、FastAPI、Pydantic。
- Database：PostgreSQL。
- Cache/Queue：Redis，队列方案在 F0 验证。
- Object Storage：S3 兼容存储。
- AI：Agent Runtime + Tool Registry，模型统一通过 BEST TOKEN API。
- Observability：OpenTelemetry、Prometheus、Grafana、集中日志。
- Deployment：Docker Compose；GitHub Actions → 测试/扫描 → Harbor → 部署 → 健康检查 → 回滚。

## 逻辑模块
Identity（用户、会话、设备、OAuth）；Life Core（个人空间、时区、偏好、授权）；Task；Calendar；Goal；Habit；Reminder；Agent Runtime；Memory；Billing；Admin。

## Agent Runtime
每次执行创建 Run，保存意图、授权上下文、模型/提示词版本、工具调用、审批、实际用量和结果。支持暂停、恢复、取消、超时和重试。高风险工具不能绕过审批。

状态：PENDING → QUEUED → RUNNING → COMPLETED；RUNNING 可进入 WAITING_APPROVAL、RETRYING、PAUSED；最终可 FAILED、CANCELLED、TIMED_OUT。

## 多端同步
服务端权威；客户端缓存和离线队列；每条离线写操作生成幂等 ID；增量同步使用游标和版本号；并发冲突返回 409 或冲突对象，不静默覆盖。外部日历同步保存 provider event ID、etag/版本、游标和同步日志。

## 通知
服务端 Scheduler 生成通知任务，Worker 发送并记录供应商响应。APNs/FCM 为移动端通道，Web Push 可补充，本地通知只作为补充。必须有去重键、静默时段、用户偏好、时区、取消和重试。

## 可观测性与部署
结构化日志含 request_id、run_id、内部用户标识和错误分类，不记录密钥或不必要生活内容。监控 API 延迟、队列积压、提醒延迟、推送失败、同步失败、Agent 成功率和模型成本。开发/测试/生产隔离；镜像固定版本；密钥不入仓库；迁移前评估备份和回滚。
