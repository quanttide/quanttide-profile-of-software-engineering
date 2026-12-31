# CHANGELOG

## [0.1.1] - 2026-12-31

### Added
- 新增 qtcloud-course、qtcloud-learn 的领域模型与边界文档（含各项目 index 与 provider 分篇）
- 新增 qtclass 关联设计与判断文档（provider/studio 分篇）

### Changed
- 补充 qtclass 文档中的五端说明与边界内容，并同步完善相关索引

## [Unreleased]

### Added
- 新增 qtcloud-course 与 qtcloud-learn 的软件工程档案（各 index + provider 分篇），收录领域模型、教学层与研发循环、关联设计、可见性与边界、作品托管机制、术语改名前案与未决

### Changed
- qtclass 档案按五端重写总览，新增 provider（关联设计与判断）与 studio（架构决议）两篇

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
