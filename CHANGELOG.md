# CHANGELOG

## [0.1.0] - 2026-12-31

### Added
- 初始化软件工程工作档案仓库，新增 qtclass 软件工程档案与 Site 领域模型
- 新增 qtcloud-asset 软件工程档案、领域模型档案及演化路线图
- 新增 qtcloud-execute、qtcloud-auth、qtcloud-pay 的工程档案、领域模型及认证/支付接入方案
- 新增 qtcloud-work CLI/Studio 工程档案、模块分析、依赖图（HTML/JSON）与 CLI 易用性评审
- 新增学习管理领域模型 JSON 契约及关联重构设计

### Changed
- 平台展示名统一改为“办公云”，并将 qtclass 档案合并为 index/site 两篇接入 MyST GitHub Pages 部署
- 领域模型档案拆分为 provider/cli 两份，并精简学习管理领域模型字段与关联关系
- execute 认证接入改为网关层 JWT 鉴权（阿里云 API 网关 + FC 直连封禁）

### Removed
- 移除学习管理领域模型档案视图层，剥离 TypeScript 版本
- 清空 qtcloud-work 档案原有内容
