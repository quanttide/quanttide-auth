# Changelog

## Unreleased

### 变更

- `docs/gallery` 新增 `tenants/index.md`：租户名单按 name / label 两字段列七条（含 `quanttide-game` 量潮游戏社区、`quanttide-class` 量潮课堂社区），结论写明租户是主体不是资源实例（创始人为一人公司 OPC，课堂与游戏是社区形态的组织）（`quanttide` 量潮开源社区、`quanttide-alliance` 量潮创新联盟、`quanttide-tech` 量潮科技、`quanttide-founder` 量潮创始人、`quanttide-academy` 量潮实训基地、`quanttide-class` 量潮课堂）；README 文档索引同步
- `apps/qtcloud-auth` 删除与代码脱节的仓库级 `ROADMAP.md`，README / terraform / dev-guide 中的引用一并清理
- `apps/qtcloud-auth` 补 scope 级 `src/studio/CHANGELOG.md`：studio 变更从仓库级 CHANGELOG 迁出，发布状态不再报版本冲突；`src/studio/pubspec.yaml` 去掉自加的构建号 `+4`（版本回到 `0.1.0`，与 `studio/v0.1.0` 标签一致）
- `apps/qtcloud-auth` provider 新增登录态专用门（`LoginOnlyMiddleware`）：长期令牌不能再铸新令牌、不能批准设备授权，读端点口径不变，三块测试覆盖（`provider/v0.1.1-alpha.4`）
- `data/insight` 新增 `tenants/index.md`：租户方案要点、对照源码修正的三处（令牌时长、RS256、PAT 放行）与八条带证伪条件的判断（含主账号是角色不是身份、成员可重绑操作人）；术语改为租户用户（tenant user），后拆分为 TenantUser（可外可内）与 TenantMember，补「独立身份、不设独立密码」决定；后按主题拆为 plan/tokens/roles/identity/lifecycle 五文件，index 只留索引与状态
- `data/intention` 新增 `tenants/index.md`：租户账号核心设计意图（避免个人拼盘、理清自然人与法人关系）、主账号问题（功能不过重与法人身份并存的平衡）与边界（租户用户不设独立密码）
- `docs/specification` 新增 `definitions/index.md`：命名规则（本领域概念名不加领域前缀）与 User、Tenant、TenantUser 定义
- 概念拆分「关系与权力」：`data/intention` tenants 增「用户与成员」节（用户是关系，成员是权力）；`docs/specification` TenantUser 改为租户的用户（可外部可内部）、新增 TenantMember；`data/insight` plan/roles/identity 对齐成员门槛与可重绑主体
- 角色定级与术语定名：角色改 owner / member / user 三级，spec definitions 新增「角色」节，insight / intention 同步；命名去前缀——AuthUser / AuthOrg / AuthOrgUser / AuthOrgMember 定为 User / Tenant / TenantUser / TenantMember（中文用户 / 租户 / 租户用户 / 租户成员），概念正本在本领域，域区隔由仓库路径承担；`orgs/` 目录一并改为 `tenants/`
- `data/roadmap` 新增 `tenants/index.md`：租户功能三阶段与二期储备，README 文档索引同步；根 index.md 阶段总纲改为三阶段标题级索引
- `data/roadmap` 补「开工前置」（真实名单、鉴权层先分开登录态与长期令牌；数据层不构成前置）与「共用方」（创始人侧团队功能是同模型第二消费方）；写明本仓为租户路线图当前版；`AGENTS.md` 删已废弃的端级 roadmap 对齐规矩
- `apps/qtcloud-auth` README 术语对齐：组织改租户（ROADMAP 无此概念，不改）

- `apps/qtcloud-auth/src/lite` 登录接入收进 toolkit：改用 npm 包 `quanttide-auth`（`0.1.0-alpha.1`）的 `AuthClient`，删除手写 authService/accountApi（约 150 行）；toolkit 本体在 `packages/quanttide-auth-toolkit/packages/typescript`（首个使用方即 qtcloud-auth lite，后续其他平台按安排接入）
- `packages/quanttide-auth-toolkit` 新增 TypeScript 客户端接入包 `packages/typescript`（npm 包 `quanttide-auth`）：`AuthClient` 登录（含冷启动唤醒重试 3×3s）、token 本地存储、JWT 身份解析、账号信息与改昵称/改密码；契约文档补「客户端接入」节
- `apps/qtcloud-auth/src/studio` 修复登录遇网关 5xx（RDS 冷启动）直接报失败的问题，改为提示唤醒并自动重试（`studio/v0.1.0-alpha.3`，版本 `0.1.0-alpha.3+3`）
- `apps/qtcloud-auth` provider `0.1.0-beta.3`：运维端点新增 `PUT /admin/users/{login}/email`（改邮箱，邮箱作为登录凭证随之切换）
- `apps/qtcloud-auth` provider `0.1.0-beta.2`：运维端点新增 `PUT /admin/users/{login}/username`（改用户名，ID 与手机号等登录凭证不变）
- `apps/qtcloud-auth/src/studio` 上站 `studio.auth.cloud.quanttide.com`（首版 `studio/v0.1.0-alpha.2`：管理后台 Web 版，管理员登录查看系统账号）
- `apps/qtcloud-auth/src/studio` 增加「系统账号」页：管理员登录后列出系统全部账号；provider 新增 `GET /admin/users` 支撑该页
- `apps/qtcloud-auth/src/lite` 修复登录遇网关 5xx（RDS 冷启动）直接报失败的问题，改为提示唤醒并自动重试（`lite/v0.1.0-alpha.2`）
- `apps/qtcloud-auth/src/lite` 上站 `lite.auth.cloud.quanttide.com`（`deploy-lite.yml` + `manifests/terraform/lite.tf`：私有 OSS 桶 + CDN 私有回源 + 强制 HTTPS + DNS；acme.sh 单域名证书），首个 tag `lite/v0.1.0-alpha.1`
- `apps/qtaccount`（量潮账号中心）下线：仓库移交 quanttide-archive 归档，域名 `account.quanttide.com` 与 OSS 桶 `qtaccount-studio` 已清空
- `apps/qtcloud-auth/src/lite` 改用 React + Vite + TypeScript（lite 家族惯例），下线 Flutter 客户端；页面自 qtaccount 账号侧迁入
- 移除子模块 `apps/qtaccount`（量潮账号中心）：已拆分迁移（账号侧 → qtcloud-auth/src/lite，钱包侧 → qtcloud-pay/src/lite），仓库保留待重新规划
- 实验室子模块改名：`examples/default` → `examples/quanttide-auth-lab`（仓 quanttide-laboratory-of-authorization-engineering → quanttide-auth-lab）


### Added

- 注册子模块：`apps/qtaccount`（量潮账号中心前台，qtaccount）
- 注册子模块：`packages/quanttide-auth-toolkit`（身份认证标准库，quanttide-auth-toolkit）
- 注册子模块：`examples/default`（身份认证实验室，quanttide-laboratory-of-authorization-engineering）
- 注册子模块：`data/profile`（身份认证档案，quanttide-profile-of-authorization-engineering）
- 注册子模块：`data/intention`（身份认证意图，quanttide-intention-of-authorization-engineering）
- 注册子模块：`data/roadmap`（身份认证路线图，quanttide-roadmap-of-authorization-engineering）
- 注册子模块：`data/insight`（身份认证洞察，quanttide-insight-of-authorization-engineering）
- 注册子模块：`data/brochure`（身份认证宣传册，quanttide-brochure-of-authorization-engineering）
- 注册子模块：`data/history`（身份认证历史，quanttide-history-of-authorization-engineering）
- 注册子模块：`data/archive`（身份认证归档，quanttide-archive-of-authorization-engineering）
- 注册子模块：`docs/bylaw`（身份认证章程，quanttide-bylaw-of-authorization-engineering）
- 注册子模块：`docs/essay`（身份认证札记，quanttide-essay-of-authorization-engineering）
- 注册子模块：`docs/gallery`（身份认证案例集，quanttide-gallery-of-authorization-engineering）

## 0.1.0 (2026-07-11)

- 初始化仓库
