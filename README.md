# AI Life — 个人生活管家

面向个人用户的跨平台 AI 生活管理 SaaS，提供 Web、iOS、Android 三端。产品不是聊天机器人或待办清单外壳，而是帮助用户把目标转化为任务和日程，持续提醒、跟踪执行并复盘。

## 核心闭环
理解目标 → 读取用户授权上下文 → 生成结构化计划 → 用户确认 → 工具执行 → 提醒跟踪 → 复盘调整。

## 产品模块
- 今日生活：每日计划、任务、日程时间线和提醒。
- 日程管理：日/周/月视图、重复规则、冲突检测和智能排期。
- 目标管理：目标拆解、里程碑和进度跟踪。
- 习惯管理：频率、打卡、暂停和趋势。
- 个人事务：账单、证件、预约和重要日期的记录提醒。
- 生活复盘：日报、周报和月报。
- 个人记忆：用户可查看、修改、删除和关闭。
- 家庭空间：后续版本，私人数据默认不共享。

## 技术基线
Web：Next.js + React + TypeScript；Mobile：React Native + Expo；API：Python + FastAPI；数据：PostgreSQL、Redis、S3 兼容对象存储；Agent：自建 Runtime、状态机和工具注册表；模型统一通过 BEST TOKEN API；部署 Docker Compose，GitHub Actions → Harbor → 部署 → 健康检查/回滚。

## 文档导航
- PRD.md：产品需求总纲
- docs/01-technical-architecture.md：技术架构
- docs/02-database-design.md：数据库设计
- docs/03-api-contracts.md：API 契约
- docs/04-client-experience.md：App/Web 交互
- docs/05-agent-and-tools.md：Agent 与工具规范
- docs/06-billing-and-commerce.md：商业化与计费
- docs/07-security-privacy.md：安全与隐私
- docs/08-roadmap-and-acceptance.md：研发路线与验收
- docs/09-claude-execution.md：Claude Code 执行规范

当前仓库用于规划和工程交付规范。文档提交不代表功能已实现、测试或上线。开发从 F0 审计与技术验证开始。
