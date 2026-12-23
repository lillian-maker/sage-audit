# Sage-2.0 单仓深度审计报告（Round 3 · 模块级全景与代码取证版 · 2026-12-23）

- **审计对象**: `Sage-2.0`（`https://github.com/zjgulai/Sage-2.0`，只读快照 `/tmp/sage-audit-readonly/Sage-2.0`）
- **锚点提交**: `main @ cc834664217a1213f321b779b1667f783db3b1b4`（短 SHA `cc834664`，tag `v0.3.0 GA`）
- **契约钉扎**: [Sage-2.0@cc834664 | contracts-pin.json:L1-L8]（Contract Epoch `1.3`，消费方 `Store`，钉扎 `Sage-Native-soul@049ea001141b409ede03a11242c32ca57ab09bc6`，36/36 份契约）
- **审计结构**: 由前端分片（`store-fe`: `W-M1`..`W-M6`）与后端/治理/基础设施分片（`store-be`: `W-M7`..`W-M11`）合并去重而成；**全部 11 个 MECE 模块均包含《模块定位、核心源码边界与成熟度评级》《方向一：面向用户功能》《方向二：面向产品研究》《模块关联问题锚点索引》四个标准子节**。
- **隔离边界**: 本报告仅覆盖 **`Sage-2.0` 单仓产品、代码、基础设施与 CI 门禁**。文末 `STORE-01..STORE-42` 为 `Sage-2.0` 今天即可独立合入的单仓修复项（**不含任何跨仓协同项**）；跨仓接缝备注单独列于非规范性附录，供 `holistic-arch` 汇总。
- **只读与核验纪律**: 全程未修改 `$STORE_ROOT`、`$SANBAO_ROOT` 或工作区任何文件；所有源码锚点均统一绑定提交 `Sage-2.0@cc834664`、仓库相对路径及 `L` 前缀起止行号，并已在磁盘文件与真实行号范围上完成自动核验。

---

## 0. Step 0 基线、分支拓扑与最新增量摸底

- **Git 与远端状态**（`git rev-parse HEAD` / `git status --short` / `git tag`）:
  - `HEAD`: `cc834664217a1213f321b779b1667f783db3b1b4`（`main`，tag `v0.3.0`，另有历史 tag `website-launch-20261106`）。
  - 工作区完全干净（`git status --short` 为空）。
  - **关键分支拓扑**:
    - `origin/main` @ `cc83466`（`docs(audit): record Wave S4-B1 v0.3.0 GA binary delivery, web rollout and public verification`）
    - `origin/fix/credits-min-30` @ `da872d7`（**未合入主干**：网页手动加购 Sage Credits 单次不低于 30 元，见 `STORE-16`）
    - `origin/audit/health-check` @ `bb3a263`（体检文档收敛分支，未合入）
    - `origin/archive/fork-main-20261205` @ `54faeb2`（归档分支）
- **`1766fbd5..cc834664`（`v0.3.0 GA` 切版）差异摘要**:
  - [Sage-2.0@cc834664 | src/desktop-release.json:L1-L10] 已切至 `version: "0.3.0"`、`size_mb: 425`、`sha256: "f00df9298fe3dc03383038cb6356771b53327a5f5a6a5d84f633888a754e9e98"`、`developer_id: "KUCMBTLGS8"`。
  - [Sage-2.0@cc834664 | pages/download.html:L22-L24] 与 [Sage-2.0@cc834664 | pages/download-en.html:L22-L24] 已正确渲染上述发行字段，**但仍存在 2 处真实失真/漂移**：① 宣称 “Store AccessPlan Ed25519 验签挂载”，实则 [Sage-2.0@cc834664 | backend/store_v2_access.py:L91-L96] 对 `AccessPlan` 采用 **`hmac-sha256`**（真正用 Ed25519 的是波 2 `.sagepack` [Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L1-L15]）；② [Sage-2.0@cc834664 | backend/desktop_auth.py:L65-L66] 最低桌面版本门禁仍停在 `MIN_DESKTOP_VERSION = (0, 2, 11)` / `MIN_CONTRACT_EPOCH = (1, 1)`。
- **仓内体量与测试基线**:
  - 静态官网：`src/pages/` 28 个源 HTML → `pages/` 59 个构建 HTML（含 32 个 `store*.html` 桥接页）；Store V2 预渲染 **70 个静态 HTML 页面**（18 条基础子路由 + 17 个 `detail/[slug]`，ZH/EN 双语）。
  - 后端：`backend/` 下实际存在 **50 个** `*_tests.py` 文件（[Sage-2.0@cc834664 | scripts/gate.sh:L35-L35] 注释仍停在过期值 `47`）；`backend/migrations/` `0001..0026`（26 个）、`backend/commerce/migrations/` `0001..0035`（35 个）、`backend/desktop_governance/migrations/` `0001..0002`（2 个）；管理命令合计 **27 个**（`backend` 20 + `commerce` 7）。
  - `tests/` 共 **46 个**测试/审计脚本：`scripts/gate.sh` 仅纳入 **13 个**，排除 **33 个**；`web-store/scripts/verify-m3-build.mjs` 未被 `package.json` 或 `gate.sh` 调用。
- **核心汇总发现（P0 = 11 / P1 = 22 / P2 = 9，合计 42 项单仓独立修复项）**:
  - **前端系统性 `STATIC-MOCK` + 契约错配**：`web-store` 关键写链路普遍存在“先改本地 state / 伪造成功态 + `catch {}` 吞错”，叠加上传缺 CSRF/账户头、`ttl_days` vs `validity_days`（400）、`POST` vs `GET /api/store/device/account`（405）、交付物 URL 必 404、`AccessPlanView` 必返 422、`ExitImpactView` 漏传 `fetchImpl`、`auth.js` 阻断 `/store/*` 登录回跳、`index-en.html` 被 `localize_en.py` 盲替换损坏 JS/JSON。
  - **后端关键 P0 安全与商业开关漏洞**：`settings.py` 三处硬编码 `False` 吞掉部署开关（并与 `store_v2_supply_admission.py` Wave-4 锁联动）；微信重放 `paid_at` 微差抛 `500 RECEIPT_CONFLICT`；`desktop_auth.py:L360` 错读 `phone_verified` 且缺 `'+'` 归一化；`account.py:_erase_account()` 注销漏调 `revoke_all_user_desktop_tokens()`；`compose.store*.yaml` 明文透传密钥且 `.sagepack` 私钥未挂载 / `docker-entrypoint.py` 白名单未放行。

---

## 《Store V2 路由与页面真态评级总表》

说明：评级严格依据 **UI 事件 → Store → 真实网络请求/契约一致性 → 响应消费与错误处理 → 状态机闭环** 判定，而非页面视觉完成度。`REAL-E2E` 表示读写链路完整对接后端且无静默吞错假回退；`HALF-WIRED` 表示虽发出 `fetch` 但存在参数/方法错配、丢弃响应体、先改本地状态或 `catch {}` 假成功回退；`STATIC-MOCK` 表示主数据/主动作纯前端合成或零网络操作；`EXPLICIT-GATED` 表示诚实展示未开放/显式缺口态。

| 路由 / 页面路径（ZH / EN） | 对应模块 | 核心组件与入口文件 | 对接真实 API 端点 | 运行时真态评级 | 关键失真 / 阻断点摘要 |
| --- | --- | --- | --- | --- | --- |
| `/`, `/index-en.html` | `W-M1` | `build.py` + `src/index.template.html` + `src/app.js` | `GET /api/auth/session` | `HALF-WIRED` | 英文首页 `index-en.html:L3040-L3043` 存在 `localize_en.py` 盲替换破坏 JS 三元表达式与中英混排；内联 JSON 出现 `Authorization`/`JUDGE THE WORK`/`WHAT WE BUILD TOGETHER` 机器替换污渍 |
| `/pages/download.html` (`-en`) | `W-M1` | `src/pages/download.html` + `src/desktop-release.json` | `GET /releases/latest-mac.json` + `HEAD *.dmg` | `HALF-WIRED` | 文案宣称 `Ed25519` 验签挂载（`src/desktop-release.json:L7-L8`）而前端自签发信封实为 `hmac-sha256`；新版本缺 `dmg_sha256`/`dmg_size_mb` 时静默隐藏校验值与体积 |
| `/pages/team.html` (`-en`) | `W-M1` | `src/pages/team.html` + `src/pages/team-page.js` + `src/data/sage-catalog.js` | 无 | `STATIC-MOCK` | 官网仅渲染 50 岗位 + 3 管理者 = 53（`build.py:L143-L144`），与 `digital-employees/` 下 102 位素材 / `workforce.json` 105 条未对齐 |
| `/pages/pricing.html` / `checkout.html` / `billing.html` (`-en`) | `W-M1`/`W-M2` | `src/pages/billing.js` + `src/pages/billing-catalog.json` | `/api/billing/*`（16 个端点） | `EXPLICIT-GATED` | `billing-catalog.json` 全量 `purchasable: false`、`enabled: false`；`pricing.html:L3` `<noscript>` 仍称「当前未开放收款」；`billing.js` 含 100 处 `innerHTML` |
| `/pages/trial.html` (`-en`) | `W-M1` | `src/pages/trial.html` + `src/pages/experience.js` | `GET /api/trial` | `EXPLICIT-GATED` | 诚实禁用启动按钮；但 `trial-en.html:L19` 登录 `return` 误指回中文 `trial.html`，且 `L20` `<noscript>` 同时输出中英两段且标点被破坏 |
| `/pages/auth.html` (`-en`) | `W-M2` | `src/pages/auth.js` + `src/pages/auth-oidc.js` | `/api/auth/*`（17 个端点 + OIDC） | `HALF-WIRED` | `auth.js:L9` `safeReturn()` 白名单未包含任何 `/store/...` 路径及 4 个旧别名桥接页，导致从 Store V2 跳登录全部丢失返回地址回首页 |
| `/pages/profile.html` / `notifications.html` (`-en`) | `W-M2` | `src/pages/profile.js` + `src/pages/notifications.js` | `/api/account/*`、`/api/store/*`（34 端点） | `REAL-E2E`（局部吞错） | 主干鉴权与 CSRF/账户头严谨；`profile.js:L76,L382,L610` 存在 3 处空 `catch(_){}`；`notifications.js` 与 `profile.js` 仍承载旧 Store 申诉/Key 跳转锚点 |
| `/pages/store*.html`（16 ZH + 16 EN = 32 条） | `W-M2` | `src/pages/store*.html` → `pages/store*.html` | 无（纯重定向桥） | `REAL-E2E`（遗产冗余） | 32 条 JS 重定向均完整保留 `location.search + location.hash` 且目标均匹配已存在的 `detail/[slug]` 静态路由；但 `<noscript>` 缺参数透传，且仓库仍复制 106.9 KB 废弃 `store*.js` |
| `/store/` & `/store/en/` | `W-M3` | `DiscoverCatalogView.tsx` + `catalog-data.ts` | `GET /api/store/v1/catalog` | `HALF-WIRED` | 仅合并 `declared_supply_state` 与 `runtime_gate_state`，丢弃服务端价格/文案/新增项；离线静默回退 `SYNTHETIC_CATALOG_ITEMS`；内含 `toggleUnknownSimulation` 调试态 |
| `/store/detail/` & `/store/detail/[slug]/`（17 slug × 2） | `W-M3` | `CapabilityDetailView.tsx` + `static-slugs.ts` | `POST /api/store/signups` | `HALF-WIRED` | `handleSignup`（`L158-L168`）`catch` 块仍调用 `setSubmitted(true)` 假装登记成功；登录回跳 URL 被 `auth.js:L9` 拦截 |
| `/store/trial/` & `/store/en/trial/` | `W-M4` | `TrialSandboxView.tsx` | `GET /api/store/v1/trials/synthetic`、`GET /api/store/workflows`、`POST /api/store/signups` | `HALF-WIRED` | 合成沙箱可交互展示；但 `handleDemandSignup` 先乐观置已登记再吞错；`trials/synthetic` 响应体未被实际渲染（仅用布尔值切徽标） |
| `/store/run/` & `/store/confirm/`（ZH/EN） | `W-M4` | `WebRunWizardView.tsx` + `WebRunUploadAndQuoteSteps.tsx` + `RunStopAndMatterPanels.tsx` | `/api/store/files`、`sentiment/estimate`、`quotes`、`runs`、`drafts`、`v1/runs/*/stop|bind-matter` | `HALF-WIRED` | 文件上传缺 CSRF 头；报价忽略 `file_id` 失败假造 `Q20261218A1`；游客确认失败强行进 Step 3；停跑/验收/申诉/补材全吞错假成功；刷新/重试丢弃响应 |
| `/store/remote/` & `/store/en/remote/` | `W-M4` | `RemoteDispatchView.tsx` | `GET /api/store/runs`、`POST /api/store/v1/runs/*/stop` | `HALF-WIRED` | `handleRefreshStatus` 丢弃响应且恒弹已刷新；`handleStopRun` 吞错并伪造 `stop_requested + held`；列表数据仅来自本地夹具 |
| `/store/console/`, `console/runs/`, `console/review/`（ZH/EN） | `W-M5` | `ConsoleOverviewAndRunsView.tsx` + `ConsoleSharedHeader.tsx` | `GET /api/store/runs`、`GET /api/store/funding` | `HALF-WIRED` | `GET /api/store/runs` 响应体被彻底丢弃；总览页仍展示写死的企业主体/席位/20 把 Key 配额；交付物下载 URL 指向不存在的 `/api/store/runs/.../deliverables/...` |
| `/store/console/usage/`（ZH/EN） | `W-M5` | `ConsoleUsageAndKeysView.tsx` | `GET /api/store/usage`、`POST /api/store/budget` | `HALF-WIRED` | `GET /api/store/usage` 响应被丢弃，永远渲染 `DEMO_USAGE_BREAKDOWN`；保存月度预算先弹成功再吞错；CSV 下载同步 `revokeObjectURL` |
| `/store/console/keys/`（ZH/EN） | `W-M5` | `ConsoleUsageAndKeysView.tsx` + `useRuntimeConsoleStore.ts` | `GET/POST /api/store/keys`（缺 rotate/revoke） | `STATIC-MOCK` | `POST` 错发 `ttl_days`（后端要 `validity_days`）；**前端用 `generateUuidV4()` 伪造 `sk-sage-*` 明文 Key**；轮换/吊销为 100% 零网络本地状态翻转 |
| `/store/device/` & `/store/en/device/` | `W-M5` | `DeviceAuthView.tsx` + `McpDeveloperDocsPanel.tsx` | `GET /api/store/device`、`GET /api/store/device/account`、`POST .../confirm|deny` | `HALF-WIRED` | `device/account` 错用 `POST`（后端为 `GET` → 405）；`device/confirm` 错发 `ttl_days`（要 `validity_days`）；4 步审批全吞错本地放行；文档中 11 个 MCP 工具名与真实 `store_mcp.py` 全部不符 |
| `/store/owned/`, `/store/entitlements/`（ZH/EN） | `W-M6` | `OwnedView.tsx` + `EntitlementsView.tsx` | `GET /api/store/v1/governance/owned|entitlements` | `HALF-WIRED` | 离线/鉴权失败静默回退合成基线数据；`EntitlementsView` 主体激活仅改本地 `activatedEntityIds`，无后端写接口 |
| `/store/access/` & `/store/en/access/` | `W-M6` | `AccessPlanView.tsx` + `useGovernanceCenterStore.ts` | `POST /api/store/v1/access-plans`（缺 GET 轮询） | `STATIC-MOCK` | `POST` 缺必填 `operating_scope` 且多传非法键 `target_version`（必返 **422**）；本地假造 `AP-20261218-XXXX` 与固定 `payload_sha256`；从不轮询 `AccessReceipt` 回执 |
| `/store/version/` & `/store/en/version/` | `W-M6` | `VersionUpdateView.tsx` | `GET /api/store/v1/governance/versions`、`POST .../switch` | `HALF-WIRED` | `switch` 失败仍调用 `recordCompatibleSwitch()` 本地伪造切换成功；离线静默展示合成版本数据 |
| `/store/exit/` & `/store/en/exit/` | `W-M6` | `ExitImpactView.tsx` + `useGovernanceCenterStore.ts` | `POST /api/store/v1/governance/exit/preview`（execute 被绕过） | `STATIC-MOCK` | `ExitImpactView.tsx:L325,L315` 调用 `submitExitOrder` / `verifyPendingExitOrder` **未传 `fetchImpl`**，命中 store 的 `if (!fetchImpl)` 短路分支，零网络假造 `EX-20261218-XXXX` |
| `/store/gap/` & `/store/en/gap/` | `W-M6` | `GapFeedbackPageView.tsx` + `PublicGapRegistryTable.tsx` + `useGapFeedbackStore.ts` | `POST /api/store/v1/gaps/feedback`、`GET .../feedback/<id>`、`GET .../registry` | `HALF-WIRED` | 具备幂等键与弱网查回执骨架；但前端 `sanitization.ts` 仅 6 条规则（与后端 `store_v2_gaps.py` 第 6 条规则不一致，且远少于 `store_v2_serializers.py` 的 24 条） |
| `/internal/store-official/`（隔离构建） | `W-M6` | `web-store/src-internal/**` + `build-internal.mjs` | `GET/POST /api/store/internal/official/reviews/**` | `HALF-WIRED` | 构建隔离设计清晰（独立 `out-internal/`），但 `verify-m3-build.mjs` 未接入 `package.json`/`scripts/gate.sh`；前端含可切换的假员工 `DEMO_STAFF_ACTORS`，`verify`/`decide` 吞错本地落态 |

---

## `W-M1` 静态官网与双语构建编译管线模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码清单**：
  - 构建入口：`build.py`（364 行）、`src/localize_en.py`（1,767 行）、`src/english-experience.json`（271 行）、`src/desktop-release.json`（10 行）。
  - 运行脚本与数据：`src/app.js`（240 行）、`src/data/sage-catalog.js`（1,489 行）、`src/pages/site-shell.js`（313 行）、`src/pages/experience.js`（253 行）、`src/pages/docs-page.js`（329 行）、`src/pages/team-page.js`（53 行）、`src/pages/catalog.js`（130 行）、`src/pages/ai-team.js`（52 行）、`src/pages/enterprise-page.js`（55 行）、`src/pages/info-pages.js`（100 行）、`src/pages/content-pages.js`（19 行）。
  - 模板与生成产物：`src/index.template.html` → `index.html` / `index-en.html`（3,470 行）；`src/pages/{download,pricing,enterprise,team,docs,trial,product}.html` → `pages/*.html` / `pages/*-en.html`；`digital-employees/{README.md,workforce.json,avatar-manifest.json,sources/**,design/**}`。
- **构建与发布边界**：`build.py --release` 将静态官网、版本化媒体资源（SHA-256 前 12 位指纹）及 `web-store/out`、`web-store/out-internal` 汇合至 `dist/`，并调用 `verify_store_static_tree()` 校验 `noindex,nofollow`、ICP 页脚与公开产物零内部令牌泄漏 `[Sage-2.0@cc834664 | build.py:L226-L306]`。
- **成熟度评级**：**`HALF-WIRED`**。资源内容哈希、Legal/ICP 统一注入与 SEO `robots`/`sitemap` 隔离做得较扎实；但 `english_homepage()` 的全文子串盲替换已严重损坏 `index-en.html` 可执行 JS 与数据，下载页签名算法宣称失实，数字员工人数口径跨源分裂。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1. `localize_en.py` 全文子串盲替换污染 `index-en.html`（P0）

- `translate()` 对整份 HTML（无视 `<script>`、`<style>`、JSON 字符串边界）按词典键长度降序做正则替换，并把全角标点 `。` `，` `、` `：` 全局替换为半角标点 `[Sage-2.0@cc834664 | src/localize_en.py:L1555-L1562]`。
- 与 `write_content_page()` 的强校验 `[Sage-2.0@cc834664 | src/localize_en.py:L1648-L1650]` 不同，`english_homepage()` `[Sage-2.0@cc834664 | src/localize_en.py:L1576-L1592]` **没有任何残留汉字阻断或 JS 语法校验**，导致以下实证污渍直接进入生产构建产物 `index-en.html`：

| `index-en.html` 行号 | 受损片段类型 | 实际生成内容摘录 | 直接后果 |
| --- | --- | --- | --- |
| `L1835` | 内联 JSON `deliverables` | `"经营Opportunities信号"` / `"联合Business action plan"` | 中英拼接乱码 |
| `L1839` | 内联 JSON `input` | `"财务Data与质量状态."` | 数据名词被强替换 |
| `L1841` | 内联 JSON `script` | `"有Evidence的经营约束...缺实际效果Data留空."` | 脚本演示文案损坏 |
| `L1861` | 内联 JSON `detail` | `"已Authorization的动作和逐项回执"` | 术语词性失真 |
| `L1940` | 内联 JSON `input` | `"类目/Product scope, 消费者与市场Evidence"` | 混排 |
| `L1942` | 内联 JSON `script` | `"生成“待验证Opportunities”卡"` | 引号内被污染 |
| `L2064` | 内联 JSON `detail` | `"经Authorization的采购/生产/运输承诺"` | 混排 |
| `L2141` | 内联 JSON `script` | `"Independent controls确认读写与Evidence范围"` | 主语被替成英文短语 |
| `L2245` | 内联 JSON `input` | `"Approval scope内的...Personal details最小化处理."` | 混排 |
| `L2247` | 内联 JSON `script` | `"预览Know the boundaries的触达Draft"` | 动词短语强插名词位 |
| `L2339` | 内联 JSON `deliverables` | `"业务需求Qiyue", "版本化DataQiyue"` | 拼音与英文混拼 |
| `L2343` | 内联 JSON `input` | `"当前Data和Systems, 对象范围, JUDGE THE WORK, NOT THE PERSONA"` | 口号误替换覆盖业务字段 |
| `L2443` | 内联 JSON `script` | `"Immediate safeguards...切Contributor看Zhishou与Independent review"` | 无法阅读 |
| `L2658` | 内联 JSON `boundary` | `"缺商品事实的建议稿使用To be confirmed字段."` | 混排 |
| `L2754` | 内联 JSON `boundary` | `"未确认发布前只WHAT WE BUILD TOGETHER与投放Draft."` | 语义彻底崩坏 |
| `L3040` | 可执行 JS 三元表达式 | `en?'index-en.html':'index-en.html'` | 双分支塌缩为同一路径 |
| `L3042` | 可执行 JS `text()` 参数 | `text('You的出海 AI team','Your AI team for global commerce')` | 切换函数源文被篡改 |
| `L3043` | 可执行 JS `text()` 参数 | `text('按Results付费的出海工作流','Pay-per-outcome commerce workflows')` | 切换函数源文被篡改 |
| `L3186` | 可执行 JS 三元表达式 | `en?'My account':'My account'` | 双分支塌缩 |
| `L3403` | 可执行 JS 三元表达式 | `en?'Play demo':'Play demo'` | 双分支塌缩 |

##### 2. 下载页 `Ed25519` 宣称失实、静默隐藏 SHA-256 与公证引导矛盾（P1）

- `src/desktop-release.json` 版本说明（中英文）明确宣称 **`Store AccessPlan Ed25519 验签挂载`** 与 **`SHA-256 校验自更新`** `[Sage-2.0@cc834664 | src/desktop-release.json:L7-L8]`，构建时直接注入 `pages/download.html:L24` 与 `pages/download-en.html:L24` `[Sage-2.0@cc834664 | pages/download.html:L24-L24]` `[Sage-2.0@cc834664 | pages/download-en.html:L24-L24]`。
- 但跨对账 Store V2 前端 AccessPlan 信封生成器（`useGovernanceCenterStore.ts:L136-L137`），其 `signature_alg` 实为硬编码 **`'hmac-sha256'`** `[Sage-2.0@cc834664 | web-store/src/stores/useGovernanceCenterStore.ts:L136-L137]`，两者宣称不一致。
- `src/pages/download.html` 内联更新脚本的数据流分支缺陷 `[Sage-2.0@cc834664 | src/pages/download.html:L35-L67]`：
  - 若 `/releases/latest-mac.json` 返回更高版本但缺少 `dmg_size_mb`/`size_mb`：`L50` 直接执行 `.replace(' · ' + staticSize + ' MB', '')` 悄悄删除文件大小。
  - 若缺失合法 64 位 `dmg_sha256`：`L60-L63` 直接设置 `item.hidden = true`，将整行 SHA-256 安全校验栏**静默隐藏**且无任何「校验和暂缺」提示。
  - 若 `HEAD <dmgUrl>` 失败或网络异常：`L65` / `L67` 均以 `.catch(() => {})` 吞掉，页面保留静态 `0.3.0` 不提示更新检查失败。
- 同页信任文案冲突：`pages/download.html:L22` 写「安装包已通过 Apple 公证（Developer ID: KUCMBTLGS8）」，`L24` 却写「若系统拦截，请在『系统设置 → 隐私与安全性』中选择仍要打开」 `[Sage-2.0@cc834664 | pages/download.html:L22-L24]`。

##### 3. `pricing.html` / `trial.html` `<noscript>` 滞后及 `trial-en.html` 回跳语种错乱（P2）

- `src/pages/pricing.html:L3` `<noscript>` 硬编码「当前未开放收款。」`[Sage-2.0@cc834664 | src/pages/pricing.html:L3-L3]`；英文产物 `pages/pricing-en.html:L23` 对应 `'Payments are not available.'` `[Sage-2.0@cc834664 | pages/pricing-en.html:L23-L23]`。
- `src/pages/trial.html:L13` `<noscript>` 同时放置中英文两个 `<p>` 且无 CSS 条件隐藏 `[Sage-2.0@cc834664 | src/pages/trial.html:L13-L13]`；英文生成页 `pages/trial-en.html:L20` 里中文句号还被 `translate()` 替换成 ASCII `.`（`请启用 JavaScript 查看体验说明.真实任务尚未开放.`）`[Sage-2.0@cc834664 | pages/trial-en.html:L20-L20]`。
- **`pages/trial-en.html:L19` 真实导航 Bug**：顶部登录按钮为 `href="auth-en.html?return=%2Fpages%2Ftrial.html"` `[Sage-2.0@cc834664 | pages/trial-en.html:L19-L19]`，英文用户登录后被跳回中文版 `trial.html`。

##### 4. 数字员工与经营场景口径多源冲突（P2）

| 资产 / 文件位置 | 声称/实际数量 | 差异说明 |
| --- | --- | --- |
| `build.py:L48-L49` 元数据 | **53 位**专业数字员工 | 对外 SEO/OG 描述 `[Sage-2.0@cc834664 \| build.py:L48-L49]` |
| `build.py:L143-L144` `team_domains()` | 断言 **50** 人 / **8** 域 | 不含 3 位管理者 `[Sage-2.0@cc834664 \| build.py:L143-L144]` |
| `src/pages/team.html:L4,L17` | **53 位**数字专家 | 正文叙述 `[Sage-2.0@cc834664 \| src/pages/team.html:L17-L20]` |
| `src/pages/team.html:L18,L20` | **50 个**专业岗位 | 另补 `L19` 3 位管理者（50+3=53） |
| `src/data/sage-catalog.js` | `AGT-001..AGT-050`（**50** 人） | 官网实际可浏览名单 |
| `digital-employees/sources/` & `avatar-manifest.json` | **102** 位员工源图/清单 | 扩编素材已入库未对齐官网 `[Sage-2.0@cc834664 \| digital-employees/README.md:L1-L13]` |
| `digital-employees/workforce.json` | **105** 条记录 | 含 3 位管理者 + 102 位岗位 |
| `src/pages/docs-page.js:L12` | 「**八个**核心经营场景 + Shopify 运营入口」（列 **9** 项） | `[Sage-2.0@cc834664 \| src/pages/docs-page.js:L12-L12]` |
| `src/pages/docs-page.js:L45` | 「**十个**经营场景」 | 与 L12 自相矛盾 `[Sage-2.0@cc834664 \| src/pages/docs-page.js:L45-L45]` |

##### 5. `src/app.js` 与 `build.py` 其余容错/安全检查点

- `src/app.js:L14` 目录未加载时无视语言统一抛中文 `'场景资料未加载'` `[Sage-2.0@cc834664 | src/app.js:L13-L14]`。
- `src/app.js:L49` 使用 `innerHTML` 拼接静态对象 `assurance`（无外部用户输入，当前低风险）。
- `src/app.js:L229` 视频 `play()` 失败 `attempt.catch(()=>{})` 静默忽略，仅用于适配浏览器自动播放拦截 `[Sage-2.0@cc834664 | src/app.js:L229-L229]`。
- `build.py:L253-L259` `STORE_TEXT_SUFFIXES` 为 `{'.html', '.js', '.css', '.txt', '.json', '.svg'}`，未覆盖 `.mjs`/`.map`/`.rsc` 后缀；且 `STORE_PUBLIC_FORBIDDEN_TOKENS` 只有 4 项，比 `verify-m3-build.mjs` 少查 `SV-Agent`、`AD Agent`、`paper_to_skills`、`众智之门` `[Sage-2.0@cc834664 | build.py:L253-L259]`。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **海外买家第一印象折损**：英文官网 `index-en.html` 是欧美独立站品牌决策者了解 Sage 的门户，出现 `"WHAT WE BUILD TOGETHER与投放Draft"` 或 `"You的出海 AI team"` 这类机器替换污渍，会直接触发「本地化不成熟、产品粗糙」的负向锚定效应。
2. **多版本员工数量损害透明度**：公开仓内同时存在 50、53、102、105 四个数字，缺乏「已开放 53 位（50 专业 + 3 管理）｜规划扩编中 49 位」的版本路线图说明，容易被误读为宣传口径不一致。
3. **下载页专业信任链断裂**：对技术敏感的卖家 IT 团队非常依赖 Apple 公证与 SHA-256 校验值；动态版本若无哈希就隐藏整个校验栏，加上「已公证仍提示去系统设置强开」，违背安全工具产品的基本信任规范。
4. **免费体验页（`experience.js`）承接断层**：`src/pages/experience.js:L59-L67` 对「服务未开放、不扣资格」非常诚实 `[Sage-2.0@cc834664 | src/pages/experience.js:L59-L67]`，但缺少「跳转 `/store/trial/` 交互式合成沙箱先看样例」的直接按钮，把高意向用户冷落在只能看静态结构说明的死胡同。

#### 模块关联问题锚点索引

- `FE-C01`（P0）：英文首页 `index-en.html` 被 `localize_en.py` 盲替换破坏 JS 分支与内联数据
- `FE-C02`（P1）：下载页与 `desktop-release.json` 宣称 `Ed25519` 验签失实，动态更新静默隐藏 SHA-256 与体积，公证提示矛盾
- `FE-C03`（P2）：`pricing.html` / `trial.html` `<noscript>` 滞后且 `trial-en.html` 登录回跳错指中文页
- `FE-C04`（P2）：官网数字员工（50/53 vs 102/105）与经营场景（8/9 vs 10）数量口径多源冲突

---

## `W-M2` 官网账户中心、认证前端、收银台与 32 条 Store 保参跳转桥模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码清单**：
  - 认证与壳层：`src/pages/auth.js`（108 行/46 KB 压缩态，17 个 `/api/auth/*` 端点）、`src/pages/auth-oidc.js`（129 行，`/api/auth/oidc/start`）、`src/pages/site-shell.js`（313 行，Passkey 与 15m 二次验证弹窗、未读通知角标）。
  - 账户与商业：`src/pages/profile.js`（790 行/192 KB，34 个 `/api/*` 端点）、`src/pages/billing.js`（1,881 行/257 KB，16 个 `/api/billing/*` 端点）、`src/pages/billing-catalog.json`（27 行）、`src/pages/notifications.js`（34 行）。
  - 旧 Store 跳转桥与遗产脚本：16 份 `src/pages/store*.html` → 生成 32 份 `pages/store*.html`（16 ZH + 16 EN）；另有未被任何 HTML 引用的旧脚本 `pages/store.js`（9,146 B）、`pages/store-run.js`（58,791 B）、`pages/store-device.js`（28,012 B）、`pages/store-confirm.js`（10,951 B）。
- **成熟度评级**：**`HALF-WIRED`**。账户/安全/账单主干代码工程质量明显高于 Store V2（普遍有 CSRF、`AbortSignal.timeout`、`ACCOUNT_CHANGED` 会话清空、`https:` 校验），但 **`auth.js` 返回白名单拦截了全部 Store V2 路由**，导致跨站登录流闭环断裂。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1. `auth.js` `safeReturn()` 白名单阻断全部 `/store/...` 与 4 个别名桥接页（P0）

- `src/pages/auth.js:L5-L13` 的 `safeReturn()` 通过精确数组 `allowed` 校验登录后跳回路径 `[Sage-2.0@cc834664 | src/pages/auth.js:L5-L13]`：
  - **已允许**：`billing`、`checkout`、`pricing`、`trial`、`profile`、`notifications`、`team`、`enterprise`、`docs`、`download`、`store` 及 8 个旧工作流 `.html`（含 `-en.html`）+ 首页 + `product.html`。
  - **被阻断（静默回退 `../index.html`）**：
    - 全部 Store V2 路径：`/store/`、`/store/en/`、`/store/detail/<slug>/`、`/store/en/detail/<slug>/`、`/store/run/`、`/store/device/`、`/store/confirm/`、`/store/console/*`、`/store/owned/`、`/store/access/`、`/store/gap/` 等。
    - 4 个新增桌面兼容别名桥接页：`store-industrial-content-audit.html`、`store-product-storyboard.html`、`store-external-data-collection.html`、`store-viral-video-replication.html`（及 `-en.html`）。
- **完整调用链断裂**：
  - `StoreShell.tsx:L161` 传 `?return=/store/`（或 `/store/en/`）→ `auth.js:L10` 拒绝 → 回跳官网首页。
  - `CapabilityDetailView.tsx:L151-L152` 传 `?return=/store/detail/<slug>/`（或 `/store/en/detail/<slug>/`）→ `auth.js:L10` 拒绝 → 回跳官网首页。
  - `ConsoleSharedHeader.tsx:L38` 与 `WebRunWizardView.tsx:L367` 甚至完全没有传递 `?return=`。

##### 2. 32 条 Store 旧页保参跳转桥全量核对表（16 ZH + 16 EN）

经脚本全量解析生成后的 32 份 `pages/store*.html`，**JS 重定向 32/32 均完整保留 `window.location.search + window.location.hash`** `[Sage-2.0@cc834664 | pages/store.html:L9-L14]` `[Sage-2.0@cc834664 | pages/store-user-sentiment-analysis.html:L9-L14]`，且目标全部命中 `web-store/src/app/(zh)/`（及 `en/`）下真实预渲染路由 `[Sage-2.0@cc834664 | web-store/src/app/(zh)/detail/[slug]/page.tsx:L1-L13]`：

| 源桥接文件（含对应 `-en.html`） | ZH 重定向目标（EN 自动加 `/en/`） | 保留 query/hash | `<noscript>` 失参 | 对应 `auth.js` 白名单 |
| --- | --- | --- | --- | --- |
| `store.html` | `/store/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | 旧 `.html` 允许，目标 `/store/` **被拒** |
| `store-run.html` | `/store/run/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | **被拒** |
| `store-device.html` | `/store/device/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | **被拒** |
| `store-confirm.html` | `/store/confirm/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | **被拒** |
| `store-content-review.html` | `/store/detail/content-review/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | 旧 `.html` 允许，目标 `/store/` **被拒** |
| `store-industrial-content-audit.html` | `/store/detail/content-review/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | **旧 `.html` 与目标双双被拒** |
| `store-storyboard.html` | `/store/detail/storyboard/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | 旧 `.html` 允许，目标 **被拒** |
| `store-product-storyboard.html` | `/store/detail/storyboard/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | **双双被拒** |
| `store-data-collect.html` | `/store/detail/data-collect/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | 旧 `.html` 允许，目标 **被拒** |
| `store-external-data-collection.html` | `/store/detail/data-collect/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | **双双被拒** |
| `store-ad-diagnosis.html` | `/store/detail/ad-diagnosis/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | 旧 `.html` 允许，目标 **被拒** |
| `store-viral-remake.html` | `/store/detail/viral-remake/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | 旧 `.html` 允许，目标 **被拒** |
| `store-viral-video-replication.html` | `/store/detail/viral-remake/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | **双双被拒** |
| `store-user-sentiment-analysis.html` | `/store/detail/user-sentiment-analysis/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | 旧 `.html` 允许，目标 **被拒** |
| `store-voc-opportunity-insight.html` | `/store/detail/voc-opportunity-insight/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | 旧 `.html` 允许，目标 **被拒** |
| `store-voc-nps-estimation.html` | `/store/detail/voc-nps-estimation/` | ✅ JS 保留 | ⚠️ 仅静态 `href` | 旧 `.html` 允许，目标 **被拒** |

- **遗产冗余与架构回归**：旧版 `store.js`（9,146 B）、`store-run.js`（58,791 B）、`store-device.js`（28,012 B）、`store-confirm.js`（10,951 B）合计 **106,899 B** 已无 HTML 引用，却仍被 `build.py:L213,L231` 打包进 `pages/` 与 `dist/pages/` `[Sage-2.0@cc834664 | build.py:L213-L231]`。对比其 API 调用清单可见，旧脚本反而完整接通了 `/api/store/files`、`/api/store/quotes`、`/api/store/runs`、`/api/store/device`、`/api/store/device/account`、`/api/store/device/confirm`、`/api/store/device/deny`，而 Store V2 却引入了大量假成功与方法/字段错配。

##### 3. 商业目录门禁、`billing.js` 转义卫生、`auth-oidc.js` 与 `profile.js`

- `src/pages/billing-catalog.json` 全量 SKU 与 5 个支付通道均为关闭态 `[Sage-2.0@cc834664 | src/pages/billing-catalog.json:L6-L26]`：
  - 6 个套餐：`trial`（0）、`pro`（¥199/月）、`pro_plus`（¥499/月）、`ultra`（¥1,990/月）、`teams`（¥699/月）、`enterprise`（询价），均 `purchasable: false`。
  - 4 个加油包：`credits_pack_1k`（¥119）、`credits_pack_5k`（¥549）、`credits_pack_10k_biz`（¥990）、`credits_pack_50k_biz`（¥4,690），均 `purchasable: false`。
  - 5 个通道：`alipay`、`card`、`wechat`、`google_pay`、`apple_pay`，均 `enabled: false, recurring: false`。
- `billing.js` 在 `L8` 定义了 `escape()` `[Sage-2.0@cc834664 | src/pages/billing.js:L8-L8]`，但全文件有 **100 处 `.innerHTML =` 模板拼接**；如 `L1549` 与 `L1780` 将 `reasons[error.message]` / `requestError(...)` 直接拼入 HTML `[Sage-2.0@cc834664 | src/pages/billing.js:L1545-L1550]` `[Sage-2.0@cc834664 | src/pages/billing.js:L1777-L1782]`，维护风险较高。
- `auth-oidc.js` 在 `register` 模式下强校验 `registration_terms_version` 并严格检查 `authorization_url` 必须是无凭据 `https:` `[Sage-2.0@cc834664 | src/pages/auth-oidc.js:L61-L88]`。`auth.js` 未提供 Passkey 直接登录入口（Passkey 仅作为敏感操作二次验证存在于 `site-shell.js:L32-L63` `[Sage-2.0@cc834664 | src/pages/site-shell.js:L32-L63]`）。
- `profile.js` 存在 3 处空 `catch(_){}`：`L76` `refreshBadge`（吞掉待审核角标刷新错误）、`L382` 成员表格渲染、`L610` 剪贴板回退 `[Sage-2.0@cc834664 | src/pages/profile.js:L76-L76]` `[Sage-2.0@cc834664 | src/pages/profile.js:L382-L382]`。
- `notifications.js:L29` 对 `store_appeal_decided` 通知仍跳往旧 `profile.html#review` `[Sage-2.0@cc834664 | src/pages/notifications.js:L29-L29]`。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **「登录回跳黑洞」是最高优先级转化杀手**：跨境卖家从工作流详情页、设备码授权邮件或运行向导发起登录，完成后被扔回官网营销首页，必须手动找回入口并重输状态——严重破坏支付前转化与 CLI 授权体验。
2. **双套控制台导致客户迷路**：官网 `profile.html` 与 Store V2 `/store/console/*` 同时存在 API Key、运行记录与申诉验收入口，但通知中心和 `install/market.md` 仍导向旧版。在 Store V2 控制台完成真实后端对接前，必须明确「唯一权威入口」策略。
3. **商业开闸前的一致性体验**：10 个 SKU 定价阶梯清晰合理，符合国内出海卖家先小额试用再上企业共享包的心理预期；但缺少统一的「商业未开闸 · 预约企业演示」状态条把 `pricing`/`trial`/`billing` 串成闭环。

#### 模块关联问题锚点索引

- `FE-C05`（P0）：`src/pages/auth.js:L9` `safeReturn()` 白名单阻断全部 `/store/...` 与 4 个别名桥接页登录后回跳
- `FE-C06`（P2）：`build.py` 仍将 106.9 KB 废弃旧版 `store*.js`（及旧 `store-keys.css`/`store-run.css`）打包分发至 `pages/` 与 `dist/pages/`
- `FE-C07`（P2）：`src/pages/billing.js` 含 100 处 `innerHTML` 缺少统一模板转义层，且 `profile.js` 存在静默吞错
- `FE-C08`（P2）：`src/pages/notifications.js` 申诉通知仍跳转旧 `profile.html#review`，与 Store V2 `/store/console/review/` 双轨分裂

---

## `W-M3` Store V2 壳层、发现目录、六维 `OperatingScope` 漏斗与对比台（Pillar 1）

#### 模块定位、核心源码边界与成熟度评级

- **核心源码清单**：
  - 路由与配置：`web-store/next.config.ts`（48 行，`output: 'export'`, `basePath: '/store'`, `trailingSlash: true` `[Sage-2.0@cc834664 | web-store/next.config.ts:L9-L12]`）、`web-store/src/app/layout.tsx`（32 行）、`web-store/src/app/not-found.tsx`、`web-store/src/app/{(zh),en}/{page,detail/page,detail/[slug]/page}.tsx`。
  - UI 组件：`components/shell/{StoreShell,SubNavBars,ThumbZoneActionBar,LegalIcpFooter,EmptyInspectorSlot}.tsx`、`components/cmdk/CmdKPalette.tsx`（248 行）、`components/catalog/{DiscoverCatalogView,CapabilityCard,CapabilityDetailView,StickyCompareDock}.tsx`、`components/funnel/{SourcingContextBanner,TabbedFacetNavigator,ZeroResultGapCard}.tsx`。
  - 状态与基础库：`stores/{useShellUiStore,useSourcingFunnelStore,useCompareDockStore,useSessionAccountStore}.ts`、`lib/{api-client,catalog-data,catalog-types,catalog-wave1,catalog-wave2,scope-validator,sanitization,taxonomy-data,static-slugs,i18n,formatters}.ts`、`locales/{shell,discover,routes,gap,governance,device-console,trial-remote}.messages.ts`。
- **成熟度评级**：**`HALF-WIRED`**。幂等写守卫 `IdempotentMutationGuard`、`switchLocaleHref` 路径保参切换、Cmd+K 面板、ICP 页脚质量高 `[Sage-2.0@cc834664 | web-store/src/lib/api-client.ts:L256-L362]` `[Sage-2.0@cc834664 | web-store/src/lib/i18n.ts:L23-L59]`；但目录数据合并被本地快照截断、需求登记吞错、校验与脱敏规则漂移、内部术语大面积外泄。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1. `scope-validator.ts` vs 后端 `backend/store_operating_scope.py` 逐维规则 Diff

| 校验维度 / 规则 | 前端 `web-store/src/lib/scope-validator.ts` | 后端 `backend/store_operating_scope.py`（只读对账） | 运行时错配后果 |
| --- | --- | --- | --- |
| `market` 国家码 | 仅正则 `/^[A-Z]{2}$/` `[Sage-2.0@cc834664 \| web-store/src/lib/scope-validator.ts:L44-L44]` | 正则 + `ISO_3166_ALPHA2_MARKETS` 集合校验 `[Sage-2.0@cc834664 \| backend/store_operating_scope.py:L202-L211]` | `XX`/`ZZ`/`QQ` 通过前端后返 **422 `INVALID_MARKET_CODE`** |
| `date_range` 日历合法性 | 仅正则 `/^\d{4}-\d{2}-\d{2}$/` 与 `start > end` `[Sage-2.0@cc834664 \| web-store/src/lib/scope-validator.ts:L242-L256]` | `date.fromisoformat()` 真实公历解析 `[Sage-2.0@cc834664 \| backend/store_operating_scope.py:L312-L326]` | `2026-02-31` 通过前端后返 **422 `INVALID_PERIOD_DATE`** |
| `date_range` 最大跨度 | **无上限校验** | `MAX_DATE_SPAN_DAYS = 732` `[Sage-2.0@cc834664 \| backend/store_operating_scope.py:L392-L397]` | 超两年跨度通过前端后返 **422 `DATE_RANGE_SPAN_EXCEEDED`** |
| `brand`/`product`/`campaign` 凭据扫描 | **完全未实现** `[Sage-2.0@cc834664 \| web-store/src/lib/scope-validator.ts:L85-L90]` | `_check_no_sensitive_token()`（`sk-`/`akia`/`ghp_`/`bearer`）`[Sage-2.0@cc834664 \| backend/store_operating_scope.py:L88-L95]` | 误贴密钥片段漏出前端，后端拦 **422 `SENSITIVE_TOKEN_DETECTED`** |
| `campaign` 列表哨兵错误码 | `INVALID_CAMPAIGN_TOKEN` `[Sage-2.0@cc834664 \| web-store/src/lib/scope-validator.ts:L270-L271]` | `RESERVED_CAMPAIGN_SENTINEL_IN_LIST` `[Sage-2.0@cc834664 \| backend/store_operating_scope.py:L427-L432]` | 错误码不一致，导致按码 i18n 文案失效 |

##### 2. `sanitization.ts`（6 条）vs 后端 `store_v2_serializers.py`（24 条）& `store_v2_gaps.py`（6 条但第 6 条不同）

- 前端 `web-store/src/lib/sanitization.ts:L41-L81` 仅包含 6 条：`REAL_AMAZON_ASIN`、`API_SECRET_OR_TOKEN`、`EMAIL_ADDRESS`、`PHONE_NUMBER`、`TAX_IDENTIFIER`、`LOCAL_FILE_PATH` `[Sage-2.0@cc834664 | web-store/src/lib/sanitization.ts:L41-L81]`。
- 后端 `backend/store_v2_serializers.py:L36-L72` 定义了对齐契约 `sage-d04-05-seller-sanitization-v1.json` 的 **24 条机器规则**，额外涵盖 `ST-0x`、`D01-D10`、`SCN-*`、`BVS-*`、`CVS-*`、`K0-K8`、`WP-*`、`OperatingScope`、`AGT-*`、`MGT-*`、`DUTY-*`、`P-*`、`UD-*`、`GAP-*`、`ORV-*`、`FLOW-*`、`cost_micros`、`MCP/JSON-RPC/Cordis` `[Sage-2.0@cc834664 | backend/store_v2_serializers.py:L36-L72]`。
- 后端 `backend/store_v2_gaps.py:L84-L127` 虽也为 6 条规则，但第 6 条是 **`FORBIDDEN_PROVENANCE_TERM`** 而非前端的 `TAX_IDENTIFIER`，且路径正则多覆盖 `opt|etc|var` `[Sage-2.0@cc834664 | backend/store_v2_gaps.py:L84-L127]`，导致缺口表单预检与服务端拒绝判定错位。

##### 3. 数据流审查：发现目录截断、筛选逻辑 Bug、详情页吞错

- `DiscoverCatalogView.tsx:L133-L145` → `fetchCatalogWithFallback()` → `GET /api/store/v1/catalog?lang=${locale}&perspective=seller` `[Sage-2.0@cc834664 | web-store/src/components/catalog/DiscoverCatalogView.tsx:L132-L145]` `[Sage-2.0@cc834664 | web-store/src/lib/catalog-data.ts:L201-L248]`：
  - **截断 live 数据**：`L216-L231` 仅覆盖 `declared_supply_state` 与 `runtime_gate_state` 两个字段到 `SYNTHETIC_CATALOG_ITEMS` 上，丢弃服务端实时价格、标题、版本与新增供给资产。
  - **离线静默回退**：`L246` 在 404/网络故障时静默回退快照；仅在 500/502/503/504 时才标记 `unknown_pending_verify`。
  - **调试按钮残留**：`DiscoverCatalogView.tsx:L147-L159` 在生产页面内保留 `toggleUnknownSimulation()` `[Sage-2.0@cc834664 | web-store/src/components/catalog/DiscoverCatalogView.tsx:L147-L159]`。
- **筛选器布尔 Bug**：`catalog-data.ts:L172-L178` 写为 `if (filters.selectedTaskKeyword && !haystack.includes(filters.selectedTaskKeyword.toLowerCase()) && item.biz_domain_id !== filters.selectedBizDomainId) return false;`——当已选中业务域时，任务关键词条件永远无法过滤掉同域条目 `[Sage-2.0@cc834664 | web-store/src/lib/catalog-data.ts:L172-L178]`。
- **`CapabilityDetailView.tsx:L158-L168` 吞错假成功**：`handleSignup()` 调用 `POST /api/store/signups` 失败后 `catch { setSubmitted(true); }` 伪造「已登记」`[Sage-2.0@cc834664 | web-store/src/components/catalog/CapabilityDetailView.tsx:L158-L168]`。
- **`StoreShell.tsx` 登录态缺陷**：`L271-L275` 桌面端登录态只是静态 `<span>`（无个人中心/切号/登出）；`L343-L350` 移动端点击用户名竟跳登录页 `authHref`；`L369` 警告弹窗按钮硬编码 `'OK'` `[Sage-2.0@cc834664 | web-store/src/components/shell/StoreShell.tsx:L271-L282]` `[Sage-2.0@cc834664 | web-store/src/components/shell/StoreShell.tsx:L343-L370]`。
- **`api-client.ts:L81`**：`refreshAuthSession()` 吞错返回 `null`，调用方无法区分「访客未登录」与「认证服务 500 故障」`[Sage-2.0@cc834664 | web-store/src/lib/api-client.ts:L63-L84]`。

##### 4. 卖家可见界面内部术语 / 研发枚举泄漏全量扫描矩阵

| 文件路径（相对 `web-store/src/`） | 命中的内部术语 / 研发枚举 | 对应风险 |
| --- | --- | --- |
| `components/catalog/CapabilityCard.tsx` | `Wave 2`、`preparing` | 研发波次与内部枚举直露 |
| `components/catalog/CapabilityDetailView.tsx` | `Wave 2`、`波 2`、`preparing` | 卖家不理解「波 2」含义 |
| `components/catalog/DiscoverCatalogView.tsx` | `Wave 2`、`explicit_gap`、`preparing`、`runnable` | 状态枚举外泄 |
| `components/catalog/StickyCompareDock.tsx` | `Wave 2`、`波 2` | 研发波次直露 |
| `components/funnel/TabbedFacetNavigator.tsx` | `Wave 1`、`Wave 2` | 研发波次直露 |
| `components/funnel/ZeroResultGapCard.tsx` | `Wave 2` | 研发波次直露 |
| `locales/discover.messages.ts` | `Wave 1/2`、`波 1/2`、`explicit_gap`、`preparing`、`runnable` | 全目录双语文案系统性泄漏 |
| `locales/shell.messages.ts` | `MCP`、`explicit_gap`、`preparing`、`runnable`、`tenant` | 触及 `store_v2_serializers.py:L71` 协议术语告警 |
| `locales/device-console.messages.ts` | `JSON-RPC`、`MCP`、`TTL`、`standalone` | 触及协议术语告警 |
| `locales/governance.messages.ts` & `AccessPlanView.tsx` & `VersionUpdateView.tsx` | `AccessPlan`、`AccessReceipt`、`MCP`、`Wave 1/2`、`波 2` | 内部对象名直露 |
| `locales/trial-remote.messages.ts` | `MCP`、`Wave 1/2`、`preparing`、`standalone` | 内部架构词直露 |

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **语言体系需要从「工程评审视图」翻译为「卖家经营视图」**：卖家要看的是「已上架可立刻跑 / 筹备中可预约 / 暂未支持可提需求」，而非 `runnable / preparing / explicit_gap / Wave 2`。建议保留内部枚举在代码层，面向 UI 全量走业务标签映射并纳入 `verify-m3` 禁用词校验。
2. **「静默快照」与品牌诚实性背离**：在线目录只覆盖两字段、断网照样渲染本地快照，会让卖家误以为看到的是实时可用状态和价格。目录页应当显式标注「离线示例快照（非实时报价）」。
3. **六维筛选器冷启动门槛偏高**：`OperatingScope` 模型严谨但维度多，建议补充 3–5 个跨境高频场景预设芯片（如「Amazon US 近 90 天差评诊断」「Shopify 主图合规预审」）降低新手认知负担。

#### 模块关联问题锚点索引

- `FE-C09`（P1）：`scope-validator.ts` 与后端 `store_operating_scope.py` 在 4 类校验规则上实质漂移
- `FE-C10`（P1）：`sanitization.ts` 仅 6 条规则，与后端 24 条规则及 `store_v2_gaps.py` 第 6 条规则不一致
- `FE-C11`（P1）：`CapabilityDetailView` 登记吞错假成功；`catalog-data.ts` 截断动态字段且任务关键词筛选失效
- `FE-C12`（P2）：`StoreShell` 登录态无个人中心/登出操作，且 7 个 `locales/*` 与组件大量泄漏内部研发术语

---

## `W-M4` Store V2 在线沙盒试用、Web 执行向导与远程派发（Pillar 2）

#### 模块定位、核心源码边界与成熟度评级

- **核心源码清单**：`TrialSandboxView.tsx`（539 行）、`WebRunWizardView.tsx`（696 行）、`WebRunUploadAndQuoteSteps.tsx`（322 行）、`RemoteDispatchView.tsx`（277 行）、`RunStopAndMatterPanels.tsx`（492 行），以及路由入口 `app/{(zh),en}/{trial,run,remote,confirm}/page.tsx`。
- **成熟度评级**：**`HALF-WIRED`**。虽然各交互均发起真实 HTTP 请求，但几乎所有失败/未登录分支都用 `catch {}` 静默吞错并推进假成功状态，形成严重的「幽灵操作」风险。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1. `W-M4` 全交互链路追踪表（UI 事件 → HTTP → 异常/吞错 → 界面假态）

| 页面 / 触发动作 | 源码锚点 | HTTP 请求与载荷 | 实际缺陷 / 异常吞错行为 | 卖家看到的错误/假界面 |
| --- | --- | --- | --- | --- |
| 试用页·需求登记按钮 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/TrialSandboxView.tsx:L129-L140]` | `POST /api/store/signups` | 请求发出**前**先 `setSignedUpSlugs(true)`，`catch {}` 全吞 | 断网/401 仍显示「已登记」 |
| 试用页·拉取合成样例 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/TrialSandboxView.tsx:L82-L94]` | `GET /api/store/v1/trials/synthetic` | **丢弃响应体**，仅用布尔值切换徽标 | 永远展示本地 `SYNTHETIC_TRIAL_SAMPLES` |
| 向导初始上传态 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L103-L105]` | 无 | 初始硬编码 `'SYN0000101-hero-front.png (1.4 MB)'` | 未上传文件即显示已选文件 |
| 向导 Step 1·选择文件上传 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L186-L213]` | 裸 `fetch POST /api/store/files` | **缺 `X-CSRFToken` 与 `X-Billing-Account`**；不检查 `ok`；不存 `file_id`；`catch {}` 吞错 | Django 返回 **403**，界面仍显示绿色文件名 |
| 向导 Step 1·评论样本估算 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L225-L238]` | `POST /api/store/sentiment/estimate` | 任何报错直接 `setEstimatedReviews(128)` | 永远显示假估 128 条评论 |
| 向导 Step 1·生成报价单 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L240-L292]` | `POST /api/store/quotes` `{ workflow, units: 4 }` | **忽略 `file_id`**；报错/401/500 落入假造 `'Q20261218A1'` 并进 Step 2 | 拿到根本不存在的报价单 |
| 向导 Step 2·确认报价 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L294-L300]` | `POST /api/store/quotes/<code>/confirm` | `!authenticated && REJECTED` 强设 `R2026121802` 并进 Step 3 | 游客点击竟进入「运行中」 |
| 向导 Step 2·拒绝报价 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L302-L312]` | `POST /api/store/quotes/<code>/reject` | 先 `setQuoteVoided(true)` 再发请求并吞错 | 失败仍显示已作废 |
| 向导 Step 3·刷新/重试 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L519-L556]` | `GET .../runs/<no>` / `POST .../retry` | **完全丢弃响应**且 `.catch(() => undefined)` | 纯死按钮，无反馈无刷新 |
| 向导 Step 3·停止运行 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L314-L336]` | `POST /api/store/v1/runs/<no>/stop` | `catch` 伪造 `execution_stop_state: 'stopped'` | 请求未送达却谎报**已停止** |
| 向导 Step 4·验收/补材 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L338-L364]` | `POST .../accept` / `.../materials` | 先改本地状态再发请求并吞错 | 失败仍显示已验收/已补传 |
| 远程舱·刷新列表 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/RemoteDispatchView.tsx:L29-L39]` | `GET /api/store/runs?view=all&offset=0` | **丢弃响应**，无论成败恒弹 `dict.refreshedToast` | 假刷新提示 |
| 远程舱·停止任务 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/RemoteDispatchView.tsx:L41-L67]` | `POST /api/store/v1/runs/<no>/stop` | 吞错伪造 `stop_requested + held` | 服务端未收到停止指令 |
| 申诉抽屉·提交申诉 | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/RunStopAndMatterPanels.tsx:L243-L275]` | `POST .../appeal` | **从未上传附件**（只存 `f.name`）、硬编码 `UNIT-01..03`（`L309-L311`）、失败仍关窗标记成功 | 错过 72h 申诉期风险 |
| 外发草稿·导出 txt | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/RunStopAndMatterPanels.tsx:L125-L151]` | `POST /api/store/drafts/<id>/export` | 吞审计错误；`L149` **同步 `URL.revokeObjectURL(url)`** | Safari/Firefox 下载中断 |

##### 2. 补充代码卫生缺陷

- `WebRunWizardView.tsx:L177` 禁用 `react-hooks/exhaustive-deps`，`handleUrlSync` 闭包锁定首次渲染的 `activeQuote` 与 `runs` `[Sage-2.0@cc834664 | web-store/src/components/trial-remote/WebRunWizardView.tsx:L177-L179]`。
- `WebRunWizardView.tsx:L367` 游客登录链接未带 `?return=`，登录后丢失 `/store/run/` 上下文 `[Sage-2.0@cc834664 | web-store/src/components/trial-remote/WebRunWizardView.tsx:L367-L367]`。
- 正面亮点：`PostDeliveryMatterBindCard`（`RunStopAndMatterPanels.tsx:L368-L492`）与 `useRuntimeConsoleStore.ts:L216-L356` 对 `#M-204` 事项绑定完整实现了格式校验、幂等锁与 `UNKNOWN_PENDING_VERIFY` 弱网查回执机制 `[Sage-2.0@cc834664 | web-store/src/components/trial-remote/RunStopAndMatterPanels.tsx:L368-L492]`。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **「谎报已停跑 / 已申诉」直接引发资损与信任崩塌**：停跑涉及正在燃烧的 Credits，申诉有 72h 硬期限；前端 `catch` 假装成功会让卖家放弃补救，这是产品绝对不能容忍的反模式。
2. **建议彻底拆分「演示模式」与「生产执行」**：将所有静态样例与假推进隔离到带明显水印的独立演示开关下（或仅限 `/store/trial/`），在 `/store/run/`、`/store/confirm/`、`/store/remote/` 上实施 **Strict Fail-Closed**——失败就显示真实错误码、恢复动作与重试按钮。
3. **转化引导优化**：用户在 Step 1 上传前应看到清晰的文件格式/尺寸预检与「真实计费公式 = 有效单元 × 单价 − 免额」，并保留一键跳往账单充值页的清晰路径。

#### 模块关联问题锚点索引

- `FE-C13`（P0）：`WebRunWizardView.tsx` 上传缺 `X-CSRFToken`/`X-Billing-Account`、忽略 `file_id`、失败伪造报价 `Q20261218A1` 与游客假启动运行
- `FE-C14`（P1）：`WebRunWizardView.tsx` / `RemoteDispatchView.tsx` / `TrialSandboxView.tsx` 停跑、验收、补材、登记、刷新与重试全线吞错假成功或丢弃响应
- `FE-C15`（P1）：`RunStopAndMatterPanels.tsx` 申诉抽屉从未上传附件且硬编码 `UNIT-01..03`，外发草稿下载同步 `revokeObjectURL`

---

## `W-M5` Store V2 运行控制台、额度账单、交付物与 `sk-sage-` 密钥/设备码（Pillar 3 & 4）

#### 模块定位、核心源码边界与成熟度评级

- **核心源码清单**：`ConsoleOverviewAndRunsView.tsx`（359 行）、`ConsoleUsageAndKeysView.tsx`（766 行）、`ConsoleSharedHeader.tsx`（130 行）、`DeviceAuthView.tsx`（576 行）、`McpDeveloperDocsPanel.tsx`（240 行）、`useRuntimeConsoleStore.ts`（569 行）、`runtimeConsoleStoreTypes.ts`（213 行）、`runtime-console-data.ts`（798 行）、`runtime-console-engine.ts`、`install/market.md`（135 行）。
- **对账后端文件**：`backend/store_keys.py`（728 行）、`backend/store_web.py`（454 行）、`backend/store_mcp.py`（491 行）、`backend/urls.py`（61 行）、`backend/views.py:L545,L565,L654`。
- **成熟度评级**：**`STATIC-MOCK`（Keys 管理）/ `HALF-WIRED`（Console 总览、Usage、Device Auth 与开发者文档）**。这是全仓前后端契约漂移最密集、安全幻觉最严重的模块。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1. Console 与 Device Auth 前后端契约冲突矩阵

| 接口 / 动作 | 前端源码与实际行为 | 后端真实契约（只读对账） | 失败表现 / 安全危害 |
| --- | --- | --- | --- |
| `POST /api/store/keys`（创建 Key） | `ConsoleUsageAndKeysView.tsx:L221-L231` 发 **`ttl_days`**；且**发请求前先**在 `useRuntimeConsoleStore.ts:L488-L491` 用 UUID **伪造 `sk-sage-*` 明文 Key** 并吞错 `[Sage-2.0@cc834664 \| web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L209-L234]` `[Sage-2.0@cc834664 \| web-store/src/stores/useRuntimeConsoleStore.ts:L481-L520]` | `store_keys.py:L311-L312` 必检 **`validity_days`** `[Sage-2.0@cc834664 \| backend/store_keys.py:L311-L312]` | 后端 400/422 拒绝，**卖家复制走一把彻底无效的假 Key** |
| `POST /api/store/keys/<id>/rotate`（轮换 Key） | `ConsoleUsageAndKeysView.tsx:L495` → `useRuntimeConsoleStore.ts:L522-L536` **零网络请求**，仅本地改假前缀 `sk-sage-••••${tail4}` | 路由存在：`views.py:L565` `[Sage-2.0@cc834664 \| backend/views.py:L565-L565]` | **假轮换**：旧 Key 未进 24h 宽限期也未产生新 Key |
| `POST /api/store/keys/<id>/revoke`（吊销 Key） | `ConsoleUsageAndKeysView.tsx:L502` → `useRuntimeConsoleStore.ts:L538-L544` **零网络请求**，仅改内存 `status: 'revoked'` | 路由存在：`views.py:L565` `[Sage-2.0@cc834664 \| backend/views.py:L565-L565]` | **【P0 安全幻觉】泄露密钥点击吊销后在服务端依然完全可用！** |
| `GET /api/store/device/account`（查账户 Key） | `DeviceAuthView.tsx:L94-L106` 发 **`POST`** + JSON body `[Sage-2.0@cc834664 \| web-store/src/components/device/DeviceAuthView.tsx:L94-L106]` | `views.py:L545,L654` & `store_keys.py:L521-L522` 为 **`GET ?code=...&account_id=...`** `[Sage-2.0@cc834664 \| backend/views.py:L545-L545]` `[Sage-2.0@cc834664 \| backend/store_keys.py:L521-L522]` | 真实请求必返 **`405 Method Not Allowed`** |
| `POST /api/store/device/confirm`（批准设备） | `DeviceAuthView.tsx:L113-L126` 发 **`ttl_days`**；且 `L110` 先推进 `approved` 再吞错 `[Sage-2.0@cc834664 \| web-store/src/components/device/DeviceAuthView.tsx:L108-L130]` | `store_keys.py:L545-L546` 必检 **`validity_days`** `[Sage-2.0@cc834664 \| backend/store_keys.py:L545-L546]` | 后端拒绝，本地却显示授权成功 |
| `GET /api/store/device`（查设备码） | `DeviceAuthView.tsx:L80-L92` 忽略返回，始终用写死 `DEVICE_CANDIDATE_ACCOUNTS` (`L261`) `[Sage-2.0@cc834664 \| web-store/src/lib/runtime-console-data.ts:L391-L416]` | 返回用户真实账户列表与余额 | 授权页显示的永远是假企业账户 |
| `GET /api/store/runs`（控制台列表） | `ConsoleOverviewAndRunsView.tsx:L38-L46` **丢弃响应** `[Sage-2.0@cc834664 \| web-store/src/components/console/ConsoleOverviewAndRunsView.tsx:L38-L46]` | 返回真实运行列表 | 永远渲染 `SYNTHETIC_REMOTE_RUNS` |
| `GET /api/store/usage` / `keys` | `ConsoleUsageAndKeysView.tsx:L95-L107` **丢弃响应** `[Sage-2.0@cc834664 \| web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L95-L107]` | 返回真实聚合账本与密钥列表 | 永远渲染 `DEMO_USAGE_BREAKDOWN` |
| `POST /api/store/budget` | `ConsoleUsageAndKeysView.tsx:L165-L177` 先 `setBudgetSavedNotice(true)` 再吞错 | 仅 Owner 可改月度预算 | 非 Owner 或失败仍提示已保存 |
| 交付物下载 URL | `runtime-console-data.ts:L288,L297` 写死 `/api/store/runs/R2026121801/deliverables/dlv-01` `[Sage-2.0@cc834664 \| web-store/src/lib/runtime-console-data.ts:L283-L300]` | 签名路径为 `/api/store/downloads/<number>/<name>` `[Sage-2.0@cc834664 \| backend/urls.py:L33-L34]` `[Sage-2.0@cc834664 \| backend/store_web.py:L424-L433]` | **100% HTTP 404** |

- 其他细节：`ConsoleUsageAndKeysView.tsx:L79` 在英文页默认 Key 名硬编码中文 `'MCP 只读能力巡检密钥'`，`L681` 在中文页取消按钮硬编码英文 `'Cancel'`，`L187` CSV 下载同步撤销 Blob URL；`ConsoleSharedHeader.tsx:L38` 登录链接未传 `?return=` `[Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L676-L682]` `[Sage-2.0@cc834664 | web-store/src/components/console/ConsoleSharedHeader.tsx:L38-L38]`。

##### 2. 开发者文档 11 个 MCP 工具名全量失配表（Web 假文档 vs 真实服务端）

| # | 真实 `backend/store_mcp.py` & `install/market.md` 工具名 | 网页 `McpDeveloperDocsPanel` 虚构工具名（`runtime-console-data.ts`） | 状态 |
| --- | --- | --- | --- |
| 1 | `sage_search`（`store_mcp.py:L156`） | `sage_search_capabilities`（`L456`） | ❌ 不匹配 |
| 2 | `sage_describe`（`store_mcp.py:L177`） | `sage_describe_capability`（`L464`） | ❌ 不匹配 |
| 3 | `sage_upload`（`store_mcp.py:L194`） | `sage_upload_input_file`（`L488`） | ❌ 不匹配 |
| 4 | `sage_quote`（`store_mcp.py:L212`） | `sage_create_fixed_quote`（`L504`） | ❌ 不匹配 |
| 5 | `sage_run`（`store_mcp.py:L291`） | `sage_start_isolated_run`（`L512`） | ❌ 不匹配 |
| 6 | `sage_provide_input`（`store_mcp.py:L304`） | （缺失，未列出） | ❌ 缺失 |
| 7 | `sage_get_run`（`store_mcp.py:L309`） | `sage_get_run_and_deliverables`（`L520`） | ❌ 不匹配 |
| 8 | `sage_accept`（`store_mcp.py:L314`） | （拆入 `sage_submit_72h_appeal`） | ❌ 不匹配 |
| 9 | `sage_appeal`（`store_mcp.py:L323`） | `sage_submit_72h_appeal`（`L536`） | ❌ 不匹配 |
| 10 | `sage_balance`（`store_mcp.py:L333`） | `sage_check_funding_and_quota`（`L480`） | ❌ 不匹配 |
| 11 | `sage_ad_diagnosis`（`store_mcp.py:L346`） | （替换为 `sage_preview_synthetic_trial` / `sage_estimate_sentiment_units` / `sage_stop_run`） | ❌ 虚构 |

- 锚点：`[Sage-2.0@cc834664 | backend/store_mcp.py:L156-L346]`、`[Sage-2.0@cc834664 | install/market.md:L98-L111]`、`[Sage-2.0@cc834664 | web-store/src/lib/runtime-console-data.ts:L454-L543]`。
- 此外 `install/market.md:L61` 仍引导去旧官网 `https://sagegogo.com/pages/profile.html#api-keys` 新建 Key，`L15-L20` 遗漏 `user-sentiment-analysis`、`voc-opportunity-insight`、`voc-nps-estimation` 三条工作流 `[Sage-2.0@cc834664 | install/market.md:L15-L20]` `[Sage-2.0@cc834664 | install/market.md:L61-L61]`。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **假吊销是最高级别安全信任事故**：企业卖家发现 AI 工具异常消费后第一反应就是进控制台点「吊销」。如果 UI 立即显示 `revoked` 却从未通知后端，损失会持续扩大——**修复前必须封堵或将入口切回已真实接通的 `profile.js`**。
2. **开发者接入文档必须机器单源生成**：外部 Agent 按 `McpDeveloperDocsPanel` 调用会 100% 遇到工具不存在。应从 `store_mcp.py` 的 `tool_list()` 导出 JSON，驱动 `McpDeveloperDocsPanel` 与 `install/market.md` 同步构建并通过单测强校验。

#### 模块关联问题锚点索引

- `FE-C16`（P0）：`ConsoleUsageAndKeysView.tsx` + `useRuntimeConsoleStore.ts` 错发 `ttl_days`、伪造 `sk-sage-*` 明文 Key，轮换/吊销零网络
- `FE-C17`（P0）：`DeviceAuthView.tsx` 对 `device/account` 错发 `POST`（后端 `GET`→405）、`confirm` 错发 `ttl_days`（要 `validity_days`）、假 4 步审批吞错
- `FE-C18`（P1）：`ConsoleOverviewAndRunsView.tsx` 与 `ConsoleUsageAndKeysView.tsx` 丢弃 live 响应，交付物 URL 404，中英硬编码串错乱
- `FE-C19`（P1）：`McpDeveloperDocsPanel` 11 个 MCP 工具名与真实 `store_mcp.py` / `install/market.md` 全量不符；`market.md` 漏 3 条工作流且指回旧页

---

## `W-M6` Store V2 我的能力治理五子页、缺口反馈与内部三权评审台（Pillar 5 + Gap + Internal）

#### 模块定位、核心源码边界与成熟度评级

- **核心源码清单**：
  - 治理五子页：`OwnedView.tsx`（337 行）、`AccessPlanView.tsx`（570 行）、`EntitlementsView.tsx`（267 行）、`VersionUpdateView.tsx`（363 行）、`ExitImpactView.tsx`（335 行）、`GovernanceFilterShell.tsx`、`useGovernanceCenterStore.ts`（354 行）、`governance-data.ts`、`governance-engine.ts`。
  - 缺口反馈：`GapFeedbackPageView.tsx`（663 行）、`PublicGapRegistryTable.tsx`（243 行）、`useGapFeedbackStore.ts`（820 行，紧逼 850 行红线）。
  - 内部三权评审台：`web-store/src-internal/components/OfficialReviewDesk.tsx`（694 行）、`BlueprintInspector.tsx`、`web-store/src-internal/lib/review-sod.ts`（334 行）。
  - 构建校验脚本：`web-store/scripts/{build-internal,verify-m1-build,verify-m2-build,verify-m3-build}.mjs`、`web-store/package.json`（32 行）、`scripts/gate.sh`（162 行）。
- **成熟度评级**：**`STATIC-MOCK`（`AccessPlanView` / `ExitImpactView`）/ `HALF-WIRED`（`Owned` / `Entitlements` / `Version` / `Gap` / `OfficialReviewDesk`）**。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1. 治理五子页 + 缺口 + 内部台 API 与状态闭环对账表

| 子页 / 模块 | 源码锚点 | API 调用 / 载荷 | 后端契约核对 | 失真 / 风险 |
| --- | --- | --- | --- | --- |
| `OwnedView` | `[Sage-2.0@cc834664 \| web-store/src/components/governance/OwnedView.tsx:L60-L80]` | `GET /api/store/v1/governance/owned` | 匹配 | 失败静默保留合成基线 |
| `EntitlementsView` | `[Sage-2.0@cc834664 \| web-store/src/components/governance/EntitlementsView.tsx:L45-L64]` | `GET /api/store/v1/governance/entitlements` | 匹配；主体激活仅改本地 `activatedEntityIds` | 无后端激活写接口 |
| `AccessPlanView` | `[Sage-2.0@cc834664 \| web-store/src/components/governance/AccessPlanView.tsx:L138-L178]` | `POST /api/store/v1/access-plans` `{ plan_kind, selected_slugs, target_version }` | `store_v2_access.py:L441-L475` 强制要求 **`operating_scope`** 且严禁未知键 **`target_version`** `[Sage-2.0@cc834664 \| backend/store_v2_access.py:L441-L475]` | **必返双重 422**；发前伪造 `AP-20261218-XXXX` 与固定 `payload_sha256`（`hmac-sha256`）`[Sage-2.0@cc834664 \| web-store/src/stores/useGovernanceCenterStore.ts:L122-L141]`；**永不轮询 `GET /access-plans/<code>` 回执**；3.5s 定时器无条件弹降级面板 |
| `VersionUpdateView` | `[Sage-2.0@cc834664 \| web-store/src/components/governance/VersionUpdateView.tsx:L93-L106]` | `POST /api/store/v1/governance/versions/switch` | 匹配 | `catch` 后依然调用 `recordCompatibleSwitch()` 伪造切换成功 |
| `ExitImpactView` | `[Sage-2.0@cc834664 \| web-store/src/components/governance/ExitImpactView.tsx:L313-L327]` | `submitExitOrder(sharedLocks)`（**漏传 `fetchImpl`**） | `useGovernanceCenterStore.ts:L275-L280,L316-L322` 见 `!fetchImpl` 即短路 `[Sage-2.0@cc834664 \| web-store/src/stores/useGovernanceCenterStore.ts:L275-L280]` `[Sage-2.0@cc834664 \| web-store/src/stores/useGovernanceCenterStore.ts:L316-L322]` | **生产环境永久零网络假造 `EX-20261218-XXXX`**（只有单测手动注入 `fetchImpl` 才会真发请求） |
| `GapFeedbackPageView` | `[Sage-2.0@cc834664 \| web-store/src/components/gap/GapFeedbackPageView.tsx:L98-L104]` | `POST /api/store/v1/gaps/feedback` + `GET .../feedback/<id>` | 脱敏规则与 `store_v2_gaps.py` 第 6 条不一致（见 `FE-C10`） | `useGapFeedbackStore.ts` 820 行紧逼 850 行红线 |
| `OfficialReviewDesk`（内部） | `[Sage-2.0@cc834664 \| web-store/src-internal/components/OfficialReviewDesk.tsx:L158-L268]` `[Sage-2.0@cc834664 \| web-store/src-internal/components/OfficialReviewDesk.tsx:L291-L309]` | `GET/POST /api/store/internal/official/reviews/**` | `gates_checklist` 与 `verdict_reason`/`boundary_reason` 字段对齐 `store_internal_official.py` | 暴露 `DEMO_STAFF_ACTORS` 假员工角色下拉框；`verify`/`decide` 吞错并在本地推进 `verified_ready`/`publish` |

##### 2. 构建隔离与 CI 门禁Script 覆盖盲区

| 门禁检查项 | `verify-m1-build.mjs`（271L） | `verify-m2-build.mjs`（292L） | `verify-m3-build.mjs`（313L） | `scripts/gate.sh` 是否执行 |
| --- | --- | --- | --- | --- |
| 公开/内部 `out` 隔离扫描 | ✅ | ✅ | ✅ | ✅（仅 M1/M2） |
| 36 条 M3 全量静态路由校验 | ❌ | ❌ | ✅ | ❌ **未执行** |
| 源码 < 850 行上限检查 | ❌ | ❌ | ✅ | ❌ **未执行** |
| `bg-gradient-to-` 与 `众智之门` 错字禁词 | ❌ | ❌ | ✅ | ❌ **未执行** |
| `package.json` `scripts` 注册 | ✅ `verify:m1` | ✅ `verify:m2` | ❌ **缺失** | `[Sage-2.0@cc834664 \| web-store/package.json:L13-L15]`, `[Sage-2.0@cc834664 \| scripts/gate.sh:L131-L133]` |

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **领域抽象水准高但落地接线严重不足**：治理五子页对「共享依赖保护锁（`#WO-108`）」「不自签回执」「不可分割六步退场」和三权分离评审台（制作/独验/发布两两互斥）的产品设计非常扎实，切中中大型跨境团队治理痛点。
2. **「可选 `fetchImpl` + 假成功短路」是危险的测试友好反模式**：`ExitImpactView` 的 bug 说明单测全绿不等于生产连通——以后任何 store action 应默认使用 `globalThis.fetch` 且禁止内置无网络伪造单号分支。
3. **跨仓协同边界备注（非本仓独改）**：`AccessPlanView` 与桌面客户端之间的 `sage://store/access-plan?code=` 深链协议、`overallState` 聚合语义以及 `.sagepack` 签名算法（`Ed25519` vs `hmac-sha256`）需移交跨仓接缝审计协同 `Sanbao` 与灵魂仓。

#### 模块关联问题锚点索引

- `FE-C20`（P0）：`AccessPlanView.tsx` `POST /api/store/v1/access-plans` 缺必填 `operating_scope` 且多传 `target_version`（必返 422）、伪造 `AP-20261218-XXXX`、不轮询 `AccessReceipt`
- `FE-C21`（P0）：`ExitImpactView.tsx` 未传 `fetchImpl` 命中 `useGovernanceCenterStore` 静默短路分支，退场执行/核验零网络假成功
- `FE-C22`（P1）：`OwnedView` / `EntitlementsView` / `VersionUpdateView` 离线静默回退与版本切换失败仍本地落态
- `FE-C23`（P1）：`OfficialReviewDesk.tsx` 暴露客户端假员工切换器且 `verify`/`decide` 吞错本地终裁；`scripts/gate.sh` 与 `package.json` 漏跑 `verify-m3-build.mjs`
- `FE-C24`（P2）：`useGapFeedbackStore.ts`（820 行）逼近 850 行红线，且 `AccessPlanView` 3.5 秒定时无条件弹出受控导入降级面板

---

## 模块成熟度速览

| 模块编号 | 模块名称 | 源码体量（不含单测） | 运行真态评级 | P0 | P1 | P2 |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: |
| `W-M7` | 身份认证、OIDC RP、三轨鉴权与账户生命周期 | 16 文件（~7,400 行） | `HALF-WIRED` | 2 | 1 | 1 |
| `W-M8` | `commerce` 商业套餐、支付、Credits、席位与退款 | 14 文件（~8,900 行） | `HALF-WIRED` | 2 | 3 | 1 |
| `W-M9` | Store V1.3/V2、MCP、设备流、AccessPlan 与 Wave 2 | 24 文件（19,848 行） | `HALF-WIRED` | 1* | 3 | 1 |
| `W-M10` | `desktop_governance` 端云治理与只追加账本 | 4 文件（1,558 行） | `REAL-E2E` | 0 | 2 | 1 |
| `W-M11` | Docker、Nginx、`egress`、`sms-webhook` 与 CI 门禁 | 14 核心文件 + 46 `tests/` | `HALF-WIRED` | 1 | 4 | 1 |

> 注：`W-M9` 的 1 项 P0（`.sagepack` 生产签名私钥缺失）与 `W-M11` 共用同一候选编号 `BE-C03`（合编时去重）；`BE-C22` 为跨 `W-M9`/`W-M10`/`W-M11` 的低优先级维护项合集。

---

## `W-M7` Django 身份认证、OIDC RP、三轨鉴权与账户生命周期后端模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**:
  - 认证主链：
    - [Sage-2.0@cc834664 | backend/authentication.py:L1-L582]（邮件/手机/CAPTCHA/密码变更与过期清理）
    - [Sage-2.0@cc834664 | backend/oidc_rp.py:L1-L472]（网站 OIDC RP 对接 Logto）
    - [Sage-2.0@cc834664 | backend/google_auth.py:L1-L456]（历史 Google 登录与账户绑定）
    - [Sage-2.0@cc834664 | backend/desktop_auth.py:L1-L480]（桌面端 Bearer JWT 资源服务与 `D-72` 即时吊销）
    - [Sage-2.0@cc834664 | backend/identity_link.py:L1-L182]（外部 IdP `(issuer, subject)` 归并到唯一 Django 用户）
  - 账户与外围通知：
    - [Sage-2.0@cc834664 | backend/account.py:L1-L1480]（会话登记/吊销、头像、注销、Passkey、手机号绑定、开票）
    - [Sage-2.0@cc834664 | backend/invitations.py:L1-L111]（受控注册邀请码 CSV 导入与原子归因）
    - [Sage-2.0@cc834664 | backend/email.py:L1-L92]（腾讯云 SES 模板发信）
    - [Sage-2.0@cc834664 | backend/sms.py:L1-L136]（腾讯云 SMS 五类用途与通知）
    - [Sage-2.0@cc834664 | backend/notifications.py:L1-L321]（站内通知、续期提醒与外发投递记录）
    - [Sage-2.0@cc834664 | backend/consultations.py:L1-L140]（企业咨询工单与销售后台流转）
    - [Sage-2.0@cc834664 | backend/operations.py:L1-L101]（备份新鲜度、`/health/ready` 探测、运维告警）
  - 底座与路由：
    - [Sage-2.0@cc834664 | backend/http.py:L1-L80]（`OAuthQueryFilter`、`client_ip`、`RequestContextMiddleware`）
    - [Sage-2.0@cc834664 | backend/models.py:L7-L1164]（54+ 领域模型）
    - [Sage-2.0@cc834664 | backend/views.py:L1-L1169]（总 API 分发、`session_data`、健康检查、报价预览）
    - [Sage-2.0@cc834664 | backend/urls.py:L1-L61]（URL 路由表）
    - [Sage-2.0@cc834664 | backend/settings.py:L1-L320]（运行环境、安全头、认证/商业开关与数据库配置）
  - 迁移序列：`backend/migrations/0001_initial.py` .. `0016_external_identity.py`（共 16 个认证与账户迁移，叠加 `0026_w2_revocation_and_voc_file.py` 新增 `DesktopTokenRevocation`）。
- **核心模型inventory**:
  - 租户与成员：`BillingAccount`（`L7`）、`Membership`（`L49`）、`MemberRemoval`（`L389`）——**物理不存在 `Tenant` / `TenantMembership` / `OrgUnit` 模型**。
  - 身份与凭据：`LoginIdentity`（`L72`）、`ExternalIdentity`（`L84`）、`LoginChallenge`（`L100`）、`AuthThrottle`（`L120`）、`AuthFlow`（`L127`）、`AccountSession`（`L324`）、`AccountPasskey`（`L338`）、`PasskeyChallenge`（`L350`）、`PasskeyRecovery`（`L361`）、`PasskeyRecoveryCode`（`L369`）、`DesktopTokenRevocation`（`L1146`）。
  - 注销与风控：`AccountDeletionChallenge`（`L413`）、`TrialIdentityMarker`（`L427`）、`AccountDeletionRequest`（`L437`）、`AccountDeletionAudit`（`L457`）。
- **成熟度评级**: **`HALF-WIRED`**。网站 OIDC 单点登录已在生产开启并关闭 legacy 入口（[Sage-2.0@cc834664 | drafts/restricted-deploy/compose.yaml:L38-L44]），基础会话/CSRF/限流/脱敏架构扎实；但存在 **2 处 P0 级桌面身份/注销闭环漏洞** 与 **5 处 P1 级 OIDC 工程缺口**。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1. 三轨鉴权与信任边界对照表

| 鉴权轨道 | 入口前缀 | 凭据载体 | 账户上下文解析 | 失败关闭策略 | 核心源码 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Web Session 轨** | `/api/*`（非 desktop） | HttpOnly Cookie + `X-CSRFToken`（经 `session_data` JSON 下发） | `X-Billing-Account`（写必填）+ `session['active_account_id']` | 401/403/409 `ACCOUNT_CHANGED` | [Sage-2.0@cc834664 | backend/settings.py:L81-L93] / [Sage-2.0@cc834664 | backend/views.py:L167-L176] |
| **Desktop Bearer 轨** | `/api/desktop/*` | `Authorization: Bearer <Logto JWT>`（RS/ES + JWKS 300s 缓存） | 必填 `X-Billing-Account`（`resolve_account_context` / `_member`） | 400/401/403/426 | [Sage-2.0@cc834664 | backend/desktop_auth.py:L308-L389] / [Sage-2.0@cc834664 | backend/desktop_billing.py:L25-L61] |
| **Remote MCP / Key 轨** | `/mcp/v1` | `Authorization: Bearer sk-sage-...`（DB 仅存 SHA-256 hash） | Key 绑定的 `key.account` + `key.workflows` | 401 `KEY_INVALID` / 429 | [Sage-2.0@cc834664 | backend/store_keys.py:L211-L227] / [Sage-2.0@cc834664 | backend/store_mcp.py:L380-L399] |

##### 2. 【P0】`desktop_auth.py` 手机已验证 Claim 名错配且缺少 `'+'` 前缀归一化

- 对比源码证据：
  - 网站端 [Sage-2.0@cc834664 | backend/oidc_rp.py:L420-L423] 正确读取 OIDC 标准 claim **`phone_number_verified`**，并自动补 `'+'`：
    - `verified_phone = claims.get('phone_number') if claims.get('phone_number_verified') is True else None`
    - `if verified_phone is not None and not verified_phone.startswith('+'): verified_phone = '+' + verified_phone`
  - 桌面端 [Sage-2.0@cc834664 | backend/desktop_auth.py:L359-L362] 误写为 **`phone_verified`** 且未做 `'+'` 归一化：
    - `verified_phone = payload.get('phone_number') if payload.get('phone_verified') is True else None`
- 故障后果：
  1. Logto 签发的纯手机号用户 access token 若遵循 OIDC 标准只含 `phone_number_verified: true`，首登 `/api/desktop/*` 时 `verified_phone` 恒为 `None`，直接返回 **`403 desktop-account-not-linked`**；
  2. 即使上游改发 `phone_verified: true`，若 `phone_number` 缺失 `'+'`，传入 [Sage-2.0@cc834664 | backend/identity_link.py:L20-L20]、[Sage-2.0@cc834664 | backend/identity_link.py:L70-L78] 的 `PHONE_PATTERN = r'^\+[0-9]{7,20}$'` 会触发 `invalid-phone` 并拒接。

##### 3. 【P0】账户注销 `_erase_account()` 漏调 `revoke_all_user_desktop_tokens()`

- 调用面核查：全仓 `backend/` 非测试源码中，`revoke_all_user_desktop_tokens` **仅**在「退出其他设备」且 `data.get('other_sessions') is True` 时调用一次（[Sage-2.0@cc834664 | backend/account.py:L1380-L1383]）。
- 注销路径 [Sage-2.0@cc834664 | backend/account.py:L428-L471] 依次执行：
  - L443：物理删除 `ExternalIdentity.objects.filter(user=user).delete()`；
  - L444：物理删除 `LoginIdentity.objects.filter(user=user).delete()`；
  - L459-L460：删除 Django `Session` 并标记 `AccountSession.revoked_at=now`；
  - L464：置旧用户 `user.is_active = False` 并改名 `deleted-<uuid>`。
  - **缺失动作**：删除 `ExternalIdentity` 前**从未写入 `DesktopTokenRevocation`**！
- 安全推演：当已注销用户的旧 Logto Bearer JWT 尚未过期且含 `email_verified=True` 时，再次访问 `/api/desktop/*`，[Sage-2.0@cc834664 | backend/desktop_auth.py:L355-L378] 会因 `ExternalIdentity.DoesNotExist` 跳过旧用户的 `is_active=False` 检查，反而触发 D-69 `resolve_or_link()` **静默创建全新 Django 用户与空个人账户**。
- 连带缺口：密码重置（`backend/views.py:password_reset`）与密码变更（`backend/authentication.py:change_password`）亦未调用 `revoke_all_user_desktop_tokens()`。

##### 4. 【P1】`oidc_rp.py`、`desktop_auth.py` 与 `http.py` 的五项工程与合规瑕疵

| 编号 | 位置 | 缺陷代码事实 | 影响 |
| :--- | :--- | :--- | :--- |
| 1 | [Sage-2.0@cc834664 | backend/oidc_rp.py:L240-L245] / [Sage-2.0@cc834664 | backend/oidc_rp.py:L432-L432] | `agreement_acceptance is None` 且 `AUTH_REGISTRATION_TERMS_READY=True` 时自动填入 `AUTH_REGISTRATION_TERMS_VERSION`；回调时即使 `intent='login'` 也回退写入条款版本。 | 弱化首次建档用户显式勾选条款的证据链。 |
| 2 | [Sage-2.0@cc834664 | backend/oidc_rp.py:L422-L423] | 未检查 `isinstance(verified_phone, str)` 直接调用 `verified_phone.startswith('+')`。 | 异常 IdP claim 类型会触发 `AttributeError` 500。 |
| 3 | [Sage-2.0@cc834664 | backend/oidc_rp.py:L158-L170] / [Sage-2.0@cc834664 | backend/oidc_rp.py:L320-L321] / [Sage-2.0@cc834664 | backend/oidc_rp.py:L411-L413] / [Sage-2.0@cc834664 | backend/oidc_rp.py:L459-L460] | `start`/`callback`/`logout` 每次请求同步 HTTP 拉取 OIDC discovery 与 JWKS（零缓存，对比 `desktop_auth.py:L36` 缓存 300s）。 | 放大 Logto 抖动延迟与 `egress` 隧道并发压力。 |
| 4 | [Sage-2.0@cc834664 | backend/http.py:L10-L22] / [Sage-2.0@cc834664 | backend/http.py:L65-L71] | `OAuthQueryFilter` 与 `RequestContextMiddleware` 仅脱敏 `/api/auth/google/callback`，遗漏 `/api/auth/oidc/callback`。 | 若异常发生于 `oidc_rp.py:L214` 之前，请求日志可能泄露 `code`/`state`。 |
| 5 | [Sage-2.0@cc834664 | backend/desktop_auth.py:L196-L197] | `_fetch_jwks(uri)` 调用 `requests.get(uri, timeout=5)` 未传 `allow_redirects=False`（对比 `oidc_rp.py:L160` 已禁重定向）。 | 增加 SSRF/重定向异常面。 |

##### 5. `D-72` 即时吊销、D-69 限流、多租户模型与通知外发核验

- **`D-72` 即时吊销（实现扎实）**：[Sage-2.0@cc834664 | backend/desktop_auth.py:L91-L155] 支持 `jti` 精确永久吊销与 `subject` 单调递增 `revoked_before` 截断；无 `iat` 的旧 token 在存在 subject 截断时 fail-closed 拒收（L153-L155）。
- **D-69 建档限流（克制合理）**：[Sage-2.0@cc834664 | backend/desktop_auth.py:L392-L415] 仅在未绑定首登 probe 触发（IP 3/h·10/d，device 2/d），已绑定正常读取不受影响。
- **最低版本协商基线**：[Sage-2.0@cc834664 | backend/desktop_auth.py:L65-L66] 仍停在 `MIN_DESKTOP_VERSION = (0, 2, 11)`、`MIN_CONTRACT_EPOCH = (1, 1)`，随 `v0.3.0 GA` 发布需确认兼容策略窗口。
- **多租户模型与上下文解析**：[Sage-2.0@cc834664 | backend/models.py:L7-L60] 以 `BillingAccount` + `Membership` 替代独立 `Tenant`/`TenantMembership`/`OrgUnit`；桌面账务解析 [Sage-2.0@cc834664 | backend/desktop_billing.py:L25-L61] 做到 fail-closed（缺头/非 UUID → `400 ACCOUNT_CONTEXT_REQUIRED`，非本人归属 → `403 ACCOUNT_MISMATCH`）。
- **全局请求体上限**：[Sage-2.0@cc834664 | backend/settings.py:L94-L94] 设 `DATA_UPLOAD_MAX_MEMORY_SIZE = 8192`（8 KB），大载荷路由须走 `request.read()`。
- **外发通道 fail-closed**：[Sage-2.0@cc834664 | backend/sms.py:L9-L64]、[Sage-2.0@cc834664 | backend/email.py:L56-L92]、[Sage-2.0@cc834664 | backend/operations.py:L82-L101] 均屏蔽供应商异常原文，避免泄露手机号/验证码/凭据。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

- **「计费账户 = 租户」的务实性与演进边界**：中小跨境卖家与 5–30 人团队通常只有 1 个结算主体，将 `BillingAccount` 等价为 `tenant_id` 大幅降低理解成本与注册摩擦。但进入多品牌矩阵与代运营服务商阶段后，缺少独立 `Tenant` / `OrgUnit` 抽象将迫使权限与账务耦合在同一张表上。
- **手机号首登体验断层（最高商业损毁路径）**：中国跨境卖家习惯用手机号注册官网并立刻下载桌面端登录；`desktop_auth.py:L360` 的 `phone_verified` 拼写错配会直接把这批用户拦在 `403 desktop-account-not-linked` 门外，导致下载后首日激活率归零风险。
- **隐私合规信任与注销心智**：「注销即断开」是卖家对数据安全的基本预期；注销后旧 JWT 静默重建空号不仅破坏信任，还会在审计日志中制造幽灵账户。同时建议在首次 OIDC 建档时保留显式的条款勾选确认记录。
- **历史配置冗余**：[Sage-2.0@cc834664 | backend/settings.py:L106-L195] 保留 40+ 项短信/邮件模板审批与直发凭据变量；在全面收敛至 Logto 后，应制定 G7 退场清单分批收缩配置面。

#### 模块关联问题锚点索引

| 候选 ID | 严重度 | 领域 | 摘要 |
| :--- | :---: | :--- | :--- |
| `BE-C04` | P0 | `django_commerce_governance` | `desktop_auth.py:L360` 误用 `phone_verified` 且缺失 `'+'` 归一化（对比 `oidc_rp.py:L421-L423`） |
| `BE-C05` | P0 | `django_commerce_governance` | `account.py:L428-L471` 注销 `_erase_account()` 漏调 `revoke_all_user_desktop_tokens()` |
| `BE-C06` | P1 | `django_commerce_governance` | `oidc_rp.py` 条款代签/`startswith` 缺类型检查/discovery 零缓存、`http.py` 脱敏漏 OIDC、`desktop_auth.py` JWKS 未禁重定向 |
| `BE-C20` | P2 | `django_commerce_governance` | 密码重置/变更未吊销桌面 token；`MIN_DESKTOP_VERSION` / `MIN_CONTRACT_EPOCH` 仍为 `(0, 2, 11)` / `(1, 1)` |

---

## `W-M8` Django `commerce` 商业套餐、支付网关（支付宝/微信）、Credits 账本、席位与退款引擎模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**:
  - 配置与规则：[Sage-2.0@cc834664 | backend/settings.py:L196-L224]、[Sage-2.0@cc834664 | backend/settings.py:L302-L313]、[Sage-2.0@cc834664 | backend/billing.py:L1-L174]、[Sage-2.0@cc834664 | backend/billing_rules.py:L1-L297]、[Sage-2.0@cc834664 | backend/billing_sales_config.py:L1-L86]、[Sage-2.0@cc834664 | backend/desktop_billing.py:L1-L142]。
  - 支付通道适配器：[Sage-2.0@cc834664 | backend/payments.py:L1-L1485]、[Sage-2.0@cc834664 | backend/alipay_credentials.py:L1-L70]、[Sage-2.0@cc834664 | backend/wechat.py:L1-L345]、[Sage-2.0@cc834664 | backend/wechat_credentials.py:L1-L67]。
  - 领域模型与账本引擎：[Sage-2.0@cc834664 | backend/commerce/models.py:L1-L811]（32 个模型）、[Sage-2.0@cc834664 | backend/commerce/billing.py:L1-L1998]、[Sage-2.0@cc834664 | backend/commerce/subscriptions.py:L1-L2771]、[Sage-2.0@cc834664 | backend/commerce/refunds.py:L1-L497]。
  - 商品目录与迁移：[Sage-2.0@cc834664 | backend/commerce/fixtures/billing_products_2026_12.json:L1-L356]（12 个 `purchase-2026-12` SKU）、`backend/commerce/migrations/0001_initial.py` .. `0035_protect_enterprise_change_history.py`（共 35 个迁移）。
- **7 个管理命令清单（`backend/commerce/management/commands/`）**:

| 命令文件 | 行数 | 职责说明 |
| :--- | ---: | :--- |
| `check_billing_integrity.py` | 26 | 内部账本一致性核验（只读，带 `--record` 记录） |
| `close_unpaid_orders.py` | 48 | 关闭超时未支付结账单并触发已派发通道关单/查询 |
| `grant_subscription_credits.py` | 20 | 发放已付订阅月度 Credits、停用过期续费与发通知 |
| `import_billing_products.py` | 109 | 校验 JSON 目录并以草稿导入（不发布/不覆盖） |
| `publish_billing_products.py` | 62 | 校验草稿商品条款完备后发布 |
| `report_billing_facts.py` | 205 | 按账户导出 UTC `[start,end)` 对账事实报表 |
| `schedule_renewals.py` | 26 | 为 3 日内到期自动续费周期准备续费意图 |

- **成熟度评级**: **`HALF-WIRED`**。账本并发锁与退款精确算术极其扎实，但受阻于 **2 处 P0（硬编码开关与微信重放 500）**、**3 处 P1（零时钟偏移、`sandbox-*` 前缀、未合入 ¥30 分支）**。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1. 【P0】`settings.py` 三处硬编码 `False` 与下游联动锁

| 开关名 | 位置 | 现状 | 部署/下游联动问题 |
| :--- | :--- | :--- | :--- |
| `STORE_WORKFLOW_LIVE_CHARGE_ENABLED` | [Sage-2.0@cc834664 | backend/settings.py:L244-L245] | 硬编码 `False` | `compose.store.yaml:L16` 与 `compose.store-standalone.yaml:L57` 均透传 `SAGE_STORE_WORKFLOW_LIVE_CHARGE_ENABLED`，但被静默忽略；**且** [Sage-2.0@cc834664 | backend/store_v2_supply_admission.py:L41-L65] 刻意在 Wave 4 前断言该开关必须为 `False`；**且** [Sage-2.0@cc834664 | backend/store_v2_access.py:L316-L316] 硬编码 `'live_deduction_enabled': False`。 |
| `BILLING_RENEWAL_CHARGING_ENABLED` | [Sage-2.0@cc834664 | backend/settings.py:L199-L199] | 硬编码 `False` | 无 env 变量也未纳入 [Sage-2.0@cc834664 | backend/billing_sales_config.py:L12-L13] `FLAGS`。 |
| `BILLING_SEAT_PURCHASE_ENABLED` | [Sage-2.0@cc834664 | backend/settings.py:L306-L313] | 硬编码 `False`（位于 L313） | 位于 `load_billing_sales('/run/secrets/billing_sales.json')`（L306-L308）**之后**，即便配置文件将来提供该键也会被强制覆盖。 |

##### 2. 【P0】微信异步回调幂等重放 `paid_at` 微差引发 HTTP 500 `RECEIPT_CONFLICT`

- [Sage-2.0@cc834664 | backend/commerce/billing.py:L1600-L1608] 在 `_persist_confirmed_payment` 中仅对 `channel != 'alipay'` 执行 `existing.paid_at != paid_at` 强相等检查。
- 当微信主动查单与异步回调对同一 `transaction_id` 返回秒级或时区格式微差的 `success_time` 时，抛出 `ValueError("RECEIPT_CONFLICT")`。
- [Sage-2.0@cc834664 | backend/payments.py:L688-L693] 用宽泛 `except Exception:` 捕获后返回 **HTTP 500 `PAYMENT_CALLBACK_FAILED`**，导致微信服务器无限重推通知并触发线上告警。

##### 3. 【P1】支付时间零时钟偏移与生产 `sandbox-*` 前缀污染

- **4 处零时钟偏移校验**（只要渠道时钟比宿主机快 1 秒即拒收已付事实）：
  - [Sage-2.0@cc834664 | backend/payments.py:L579-L580]（`_wechat_query_result`）
  - [Sage-2.0@cc834664 | backend/payments.py:L679-L680]（`wechat_native_webhook`）
  - [Sage-2.0@cc834664 | backend/payments.py:L1000-L1001]（`alipay_notification_fact`）
  - [Sage-2.0@cc834664 | backend/payments.py:L1190-L1191]（`_reconcile_alipay_payment`）
- **生产支付宝 `sandbox-*` 事件前缀与误导性参数**：
  - [Sage-2.0@cc834664 | backend/payments.py:L1022-L1022] 传 `sandbox=settings.ENVIRONMENT == 'test'`，但 **L1038 硬编码 `sandbox=True`**（虽函数内 L936 又按 `ENVIRONMENT == 'test'` 分流，但命名极易引发误判）；
  - [Sage-2.0@cc834664 | backend/payments.py:L1044-L1045] 写死 `'sandbox-callback:' + fact['evidence_hash']`；
  - [Sage-2.0@cc834664 | backend/payments.py:L1156-L1157] 与 [Sage-2.0@cc834664 | backend/payments.py:L1220-L1221] 写死 `'sandbox-query:...'`；
  - [Sage-2.0@cc834664 | backend/payments.py:L1350-L1351] 与 [Sage-2.0@cc834664 | backend/payments.py:L1366-L1366] 写死 `'sandbox-refund-claim:...'` 与 `'sandbox-refund-submit-unknown:...'`。
- **未合入分支**：`origin/fix/credits-min-30`（`da872d7`：`feat(billing): 网页手动加购 Sage Credits 单次不低于 30 元`）仍未合入 `main`。

##### 4. 账本并发锁、退款精度与直连旁路核验

- **Credits 行锁（优秀）**：`_lock_account`（[Sage-2.0@cc834664 | backend/commerce/billing.py:L77-L78]）、`reserve_credits`（L1267-L1345）、`settle_credits`（L1501-L1545）、`release_credits` / `release_lapsed_credits`（L1547-L1580）全程 `@transaction.atomic` + 账户与预留双行锁，包含 `INSUFFICIENT_CREDITS`、`OVER_RESERVATION`、`LEDGER_INCONSISTENT` 与 D11 过期批次禁结防护。
- **订阅与退款锁密度实测**：
  - `backend/commerce/subscriptions.py`（2,771L）：**45 个 `atomic` 事务边界、84 处行锁**；
  - `backend/commerce/refunds.py`（497L）：**4 个 `atomic` 事务边界、11 处行锁**，并采用 `Fraction` 精确分数算法（[Sage-2.0@cc834664 | backend/commerce/refunds.py:L6-L97]）杜绝浮点舍入偏差。
- **超时关单调度缺口**：[Sage-2.0@cc834664 | backend/commerce/management/commands/close_unpaid_orders.py:L1-L48] 调用 [Sage-2.0@cc834664 | backend/commerce/billing.py:L481-L500] `expire_unpaid_order`；但 [Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/sage-prod-cron.sh:L1-L30] 仅是通用执行器，仓内未随 Compose 提供默认 crontab/timer 清单。
- **直连旁路死胡同**：当 `*_egress_proxy=false` 时，[Sage-2.0@cc834664 | backend/payments.py:L1117-L1121] 与 [Sage-2.0@cc834664 | backend/wechat.py:L197-L202] 设置 `trust_env=False` 与 `proxies={}` 尝试直连，但在 `internal: true` 网络中必然失败。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

- **`purchase-2026-12` 12 档 SKU 单位经济学分析**（源：[Sage-2.0@cc834664 | backend/commerce/fixtures/billing_products_2026_12.json:L1-L356]）：

| SKU | 面向 | 计费周期 | 价格 (CNY) | Credits（月/次） | 折合单价 (元/Credit) | 年付策略 |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- |
| `pro` | personal | monthly / annual | ¥199 / ¥1,990 | 2,000/月 | ¥0.0995 / ¥0.0829 | 10×月付（省 2 月） |
| `pro_plus` | personal | monthly / annual | ¥499 / ¥4,990 | 6,000/月 | ¥0.0832 / ¥0.0693 | 10×月付（省 2 月） |
| `ultra` | personal | monthly / annual | ¥1,990 / ¥19,900 | 26,000/月 | ¥0.0765 / ¥0.0638 | 10×月付（省 2 月） |
| `teams` | business | monthly / annual | ¥699/席 / ¥6,990/席 | 8,000/席·月 | ¥0.0874 / ¥0.0728 | 10×月付（省 2 月） |
| `credits_pack_1k` | personal | 一次性（1 自然月） | ¥119 | 1,000 | ¥0.1190 | 无需订阅直购 |
| `credits_pack_5k` | personal | 一次性（1 自然月） | ¥549 | 5,000 | ¥0.1098 | 无需订阅直购 |
| `credits_pack_10k_biz` | business | 一次性（1 自然月） | ¥990 | 10,000 | ¥0.0990 | 需生效企业订阅 |
| `credits_pack_50k_biz` | business | 一次性（1 自然月） | ¥4,690 | 50,000 | ¥0.0938 | 需生效企业订阅 |

- **三项关键商业心智洞察**：
  1. **加油包 1 自然月过期摩擦**：一次性个人/企业加油包均采用 `next-midnight-v1` 1 自然月失效，且订阅内含额度不跨月结转。低频选品卖家购买 ¥549/¥990 加油包后若 30 天未消耗完即作废，会明显抑制复购；建议后续评估「订阅按月清零 + 加油包 6–12 个月有效」。
  2. **三池概念认知负荷**：「个人包直购」vs「`teams` 席位独享 8,000 不可转移」vs「企业共享池（需生效企业订阅且受成员上限约束）」（[Sage-2.0@cc834664 | backend/commerce/billing.py:L93-L100]）财务边界严谨，但结账页需要更直白的场景图解。
  3. **SaaS 套餐与 Store 工作流收费脱节**：[Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/billing_sales.purchase-2026-12.json:L1-L24] 已开启支付宝/微信/点数包真实收款，但 12 档目录无任何工作流按结果计费 SKU，且 `STORE_WORKFLOW_LIVE_CHARGE_ENABLED` 仍硬锁。对外表达须避免卖家误解「买了套餐即可畅用全部 Store 资产」。
- **优势取舍**：固定期限不自动扣款 + 24h 0 消耗全额退非常符合中国中小企业对 SaaS “防暗扣”的强诉求。

#### 模块关联问题锚点索引

| 候选 ID | 严重度 | 领域 | 摘要 |
| :--- | :---: | :--- | :--- |
| `BE-C01` | P0 | `django_commerce_governance` | `settings.py:L245`/`L199`/`L313` 硬编码 `False` 吞掉开关，需协同 `store_v2_supply_admission.py:L41-L65` 与 `store_v2_access.py:L316` |
| `BE-C02` | P0 | `django_commerce_governance` | 微信回调重放 `paid_at` 微差抛 `RECEIPT_CONFLICT` 致 HTTP `500 PAYMENT_CALLBACK_FAILED` |
| `BE-C07` | P1 | `django_commerce_governance` | 4 处支付时间校验零时钟偏移容忍（`payments.py:L579,L679,L1000,L1190`） |
| `BE-C08` | P1 | `django_commerce_governance` | 生产支付宝回调/查询/退款硬编码 `sandbox-*` 前缀与 `sandbox=True` 参数 |
| `BE-C09` | P1 | `django_commerce_governance` | 未合入分支 `origin/fix/credits-min-30`（`da872d7`） |
| `BE-C21` | P2 | `django_commerce_governance` | `close_unpaid_orders` 缺随仓定时调度清单；1 个月有效加油包与三池心智待优化 |

---

## `W-M9` Django Store V1.3/V2 供给目录、执行器、MCP、设备流、`AccessPlan/Receipt` 与 Wave 2 `.sagepack` 后端模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**（24 个业务模块合计 **19,848 行** + 10 个迁移 `0017..0026` + 4 个 V2 专项测试 **3,437 行**）：
  - V1.3 目录/密钥/MCP/执行器：
    - [Sage-2.0@cc834664 | backend/store.py:L1-L262]、[Sage-2.0@cc834664 | backend/store_catalog.py:L1-L176]、[Sage-2.0@cc834664 | backend/store_web.py:L1-L454]
    - [Sage-2.0@cc834664 | backend/store_keys.py:L1-L728]、[Sage-2.0@cc834664 | backend/store_mcp.py:L1-L491]、[Sage-2.0@cc834664 | backend/store_runs.py:L1-L1640]
    - [Sage-2.0@cc834664 | backend/store_review.py:L1-L126]、[Sage-2.0@cc834664 | backend/store_drafts.py:L1-L103]、[Sage-2.0@cc834664 | backend/store_draft_precheck.py:L1-L105]
    - [Sage-2.0@cc834664 | backend/store_sentiment.py:L1-L628]、[Sage-2.0@cc834664 | backend/store_v13_executors.py:L1-L874]、[Sage-2.0@cc834664 | backend/trials.py:L1-L156]、[Sage-2.0@cc834664 | backend/desktop_store.py:L1-L142]
  - V2 供给/治理/接入计划/Wave 2 包：
    - [Sage-2.0@cc834664 | backend/store_operating_scope.py:L1-L632]、[Sage-2.0@cc834664 | backend/store_internal_official.py:L1-L841]
    - [Sage-2.0@cc834664 | backend/store_v2_registry.py:L1-L891]、[Sage-2.0@cc834664 | backend/store_v2_catalog.py:L1-L962]
    - [Sage-2.0@cc834664 | backend/store_v2_gaps.py:L1-L672]、[Sage-2.0@cc834664 | backend/store_v2_serializers.py:L1-L255]
    - [Sage-2.0@cc834664 | backend/store_v2_trial_remote.py:L1-L613]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L1-L985]
    - [Sage-2.0@cc834664 | backend/store_v2_governance.py:L1-L850]、[Sage-2.0@cc834664 | backend/store_v2_supply_admission.py:L1-L394]
    - [Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L1-L535]
- **成熟度评级**: **`HALF-WIRED`**。三权分离（SoD）、五道准入硬门、D04-05 24 条正则脱敏与 MCP Key 鉴权非常扎实；但存在 **`.sagepack` 生产签名私钥断裂（`BE-C03` P0）** 与 **3 处 P1 级 AccessPlan/依赖/哈希缺陷**。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1. 内部三权分离（SoD）与五道准入硬门服务端防线（亮点）

- **Staff 隔离与禁缓存头**：[Sage-2.0@cc834664 | backend/store_internal_official.py:L91-L126] `_require_staff` 拒接非 staff（`403 STAFF_PERMISSION_REQUIRED`），所有响应附带 `Cache-Control: private, no-store`、`X-Robots-Tag: noindex, nofollow, noarchive`、`Vary: Cookie`。
- **行锁 + 三人互斥**：[Sage-2.0@cc834664 | backend/store_internal_official.py:L487-L512]、[Sage-2.0@cc834664 | backend/store_internal_official.py:L668-L700]、[Sage-2.0@cc834664 | backend/store_internal_official.py:L769-L776] 在 `transaction.atomic()` + `select_for_update()` 下强制校验 `submitted_by` ≠ `verified_by` ≠ `decided_by`（冲突 `409 SEPARATION_OF_DUTIES_VIOLATION`）。
- **准入硬门 + 脱敏复扫 + 占位价阻断**：[Sage-2.0@cc834664 | backend/store_internal_official.py:L759-L800] 未齐五门返回 `422 ADMISSION_GATE_INCOMPLETE`，占位价未解除返回 `409 GATE_PRICING_PLACEHOLDER_BLOCKED`。

##### 2. 【P0/P1】Wave 2 `.sagepack` Ed25519 密钥与验签链路缺陷

- **生产请求期崩溃**：[Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L126-L148] 仅读取 `SAGE_STORE_SAGEPACK_PRIVATE_KEY_PEM` 或 `SAGE_STORE_SAGEPACK_PRIVATE_KEY_FILE`，均缺失时于**请求运行时**抛 `RuntimeError('SAGEPACK_SIGNING_KEY_UNCONFIGURED')`（且部署层未挂载该 secret，`docker-entrypoint.py` 未放行该键名，详见 `W-M11`）。
- **开发/测试跨进程漂移**：L143-L147 生成进程内随机临时密钥 `_ephemeral_test_key`，多 Gunicorn worker 或重启后 `pinnedPublicKeyPem` 与 `artifact_sha256` 必然漂移。
- **可选 Pin 退化为自签信任**：[Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L205-L233] 把 `publicKeyPem` 随包体返回，而 `verify_sagepack_bundle(..., pinned_public_key_pem=None)` 允许调用方漏传 pin，导致若客户端未强制传 pin 则退化为“用包内公钥自验”。
- **硬编码日期常量**：`FIXED_BUNDLE_EXPORTED_AT = '2026-12-19T00:00:00Z'`（L42）与知识包 `expires_at`（L279-L280）硬编码在源码中。

##### 3. 【P1】`store_v2_access.py` 四处契约与完整性缺陷

- **`_visit()` 静默跳过 `explicit_gap` 必选依赖**：[Sage-2.0@cc834664 | backend/store_v2_access.py:L197-L208] 在展开 `reg['dependencies']['all']` 时，若必选依赖为 `explicit_gap` 且未在 `published_cands` 中发布，代码**静默跳过**而非返回 `422 REQUIRED_DEPENDENCY_UNAVAILABLE`。
- **HTTP 状态码错配（`403` vs `409`/`422`）**：[Sage-2.0@cc834664 | backend/store_v2_access.py:L747-L753] `_desktop_pull_artifact` 对未签发或已熔断撤回的波 2 资产返回 `403 OFFICIAL_REVIEW_PUBLISH_REQUIRED`，易让桌面客户端误判为鉴权不足。
- **离线包与桌面拉取信封 `payload_sha256` 不一致**：[Sage-2.0@cc834664 | backend/store_v2_access.py:L349-L365] 的 `_seller_safe_offline_envelope()` 剥离 `seat_id` 后**重新调用 `sign_access_plan_payload(raw_payload)`** 生成了另一套 `payload_sha256`/`signature`；而桌面端 [Sage-2.0@cc834664 | backend/store_v2_access.py:L702-L709] 拉取的是含 `seat_id` 的原始 payload，回执验签（L865-L870）也比对原始 `plan.payload_sha256`！卖家下载离线包与宿主回执永远无法对上 SHA-256。
- **`host_signature` 原样落库未验签 + 旧默认版本**：[Sage-2.0@cc834664 | backend/store_v2_access.py:L942-L942] 仅校验长度 `<= 256`（L820）便直接入库，无密码学验证；[Sage-2.0@cc834664 | backend/store_v2_access.py:L806-L806] 默认 `host_version = data.get('host_version', '0.2.7')`。

##### 4. 【P2】MCP、设备流、Key 接口、脱敏对称性与读回退

- **Web 读回退选取不确定账户**：[Sage-2.0@cc834664 | backend/store_v2_trial_remote.py:L131-L135] 在 `write=False` 且缺 `X-Billing-Account` 与 session `active_account_id` 时取 `.order_by('id').first()`。
- **MCP 11 工具审查**：[Sage-2.0@cc834664 | backend/store_mcp.py:L46-L83] 正确通过 `request.read(MAX_UPLOAD_BODY + 1)` 规避 Django 8 KB 表单限制（L424）；`sage_quote`（L220）与 `store_runs.create_quote`（[Sage-2.0@cc834664 | backend/store_runs.py:L457-L457]）双重校验 `key.workflows`（`sage_ad_diagnosis` 无越权）；唯 [Sage-2.0@cc834664 | backend/store_mcp.py:L304-L306] `sage_provide_input` 为永久空桩（恒返 `INPUT_NOT_NEEDED`）。
- **Key 与下载真实契约**：[Sage-2.0@cc834664 | backend/store_keys.py:L202-L206]、[Sage-2.0@cc834664 | backend/store_keys.py:L311-L312]、[Sage-2.0@cc834664 | backend/store_keys.py:L546-L546] 强制校验 `validity_days` ∈ `(90, 180, 365)`；`device_account` 为 GET；交付物下载走签名校验路由 `/api/store/downloads/<number>/<name>` [Sage-2.0@cc834664 | backend/store_web.py:L424-L445]。
- **脱敏规则集分层**：[Sage-2.0@cc834664 | backend/store_v2_serializers.py:L38-L72] 含完整 **24 条** `D04_05_SELLER_SANITIZATION_RULES`；缺口提交接口 [Sage-2.0@cc834664 | backend/store_v2_gaps.py:L84-L127] 仅 6 条基础 PII/出处正则。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

##### 1. `store_v2_registry.py` 全量 25 项注册资产供给真态盘点

直接提取自 [Sage-2.0@cc834664 | backend/store_v2_registry.py:L236-L695]：

| 资产类型 (`asset_kind`) | 资产 Slug | 静态供给态 | 内置包 | 业务域 ID | 执行层 `RUNNABLE` 对照 |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `workflow` (DB 8) | `content-review` | `preparing` | 否 | 2 | **是**（`store_runs.py:L30`） |
| `workflow` (DB 8) | `storyboard` | `preparing` | 否 | 5 | 否（无执行器） |
| `workflow` (DB 8) | `data-collect` | `preparing` | 否 | 4 | **是**（`V13_SLUGS`） |
| `workflow` (DB 8) | `ad-diagnosis` | `preparing` | 否 | 5 | **是**（`V13_SLUGS`） |
| `workflow` (DB 8) | `viral-remake` | `preparing` | 否 | 5 | 否（无执行器） |
| `workflow` (DB 8) | `user-sentiment-analysis` | `preparing` | 否 | 6 | **是**（`SENTIMENT_SLUG`） |
| `workflow` (DB 8) | `voc-opportunity-insight` | `preparing` | 否 | 2 | **是**（`V13_SLUGS`） |
| `workflow` (DB 8) | `voc-nps-estimation` | `preparing` | 否 | 6 | **是**（`V13_SLUGS`） |
| `workflow` (Gap) | `cross-site-pricing-retrospective` | `explicit_gap` | 否 | 4 | — |
| `workbench` | `creative-compliance-workbench` | `preparing` | 否 | 2 | — |
| `workbench` | `voc-evidence-workbench` | `preparing` | 否 | 2 | — |
| `workbench` (Gap) | `multi-channel-margin-workbench` | `explicit_gap` | 否 | 7 | — |
| `skill` | `safety-distance-measure` | `preparing` | 否 | 2 | — |
| `skill` | `review-topic-clustering` | `preparing` | 否 | 6 | — |
| `skill` (Gap) | `proxy-nps-confidence` | `explicit_gap` | 否 | 6 | — |
| `knowledge_base` | `platform-general-compliance-pack` | `runnable` | **是** | 7 | 内置 `.sagepack` |
| `knowledge_base` | `ad-diagnosis-methodology-pack` | `runnable` | **是** | 5 | 内置 `.sagepack` |
| `knowledge_base` (Gap) | `eu-packaging-epr-compliance-pack` | `explicit_gap` | 否 | 3 | — |
| `extension_package` | `category-rubric-maternity-baby` | `preparing` | 否 | 2 | — |
| `extension_package` | `multi-market-locale-glossary` | `preparing` | 否 | 4 | — |
| `extension_package` (Gap) | `customs-hs-tariff-extension` | `explicit_gap` | 否 | 3 | — |
| `tool_service` | `public-review-collector-service` | `preparing` | 否 | 8 | — |
| `tool_service` | `store-remote-mcp-gateway` | `runnable` | 否 | 8 | 内置远程网关 |
| `tool_service` | `web-direct-upload-channel` | `runnable` | 否 | 8 | 内置网页直传 |
| `tool_service` (Gap) | `cross-carrier-tracking-readonly-service` | `explicit_gap` | 否 | 3 | — |

- **汇总**：**8 项 `preparing` DB 工作流**（其中 6 项在执行层已 `RUNNABLE`）+ **6 项 `explicit_gap`（每类 1 项）** + **4 项 `runnable` 内置组件** + **7 项声明式 `preparing` 组件** = **25 项**。
- **双轨口径张力与诚实度评价**：不伪造绿灯并显式展示 6 项缺口是极佳的产品诚实态度；但「执行层 6 项 `RUNNABLE` vs 注册表 8 项全标 `preparing`」以及「`_visit()` 静默跳过 `explicit_gap` 必选依赖」削弱了对外沟通的一致性。
- **`HMAC-SHA256`（AccessPlan）vs `Ed25519`（`.sagepack`）叙事混淆**：后端 `AccessPlan` 使用对称 `salted_hmac`（桌面端无法离线独立验签），仅 `.sagepack` 使用非对称 `Ed25519`；对外文案不应混称。同时 `sage_provide_input` 空桩应暂时从 MCP `tools/list` 隐藏或标明暂未开放。

#### 模块关联问题锚点索引

| 候选 ID | 严重度 | 领域 | 摘要 |
| :--- | :---: | :--- | :--- |
| `BE-C03` | P0 | `docker_nginx_egress_ci` | `.sagepack` Ed25519 生产签名私钥未挂载且 `docker-entrypoint.py` 白名单未放行（与 `W-M11` 共用） |
| `BE-C10` | P1 | `django_commerce_governance` | `store_v2_access.py:L197-L208` 静默跳过 `explicit_gap` 必选依赖；`L747-L753` 返回 `403` 而非 `409`/`422` |
| `BE-C11` | P1 | `django_commerce_governance` | `_seller_safe_offline_envelope` 剥离 `seat_id` 重签致哈希失配；`host_signature` 未验签；默认 `host_version='0.2.7'` |
| `BE-C12` | P1 | `django_commerce_governance` | dev/test 临时 Ed25519 密钥跨 worker 漂移；`pinned_public_key_pem` 可选导致自签回退 |
| `BE-C22` | P2 | `django_commerce_governance` | `resolve_tenant_member` 读回退取最小 `id` 成员；`sage_provide_input` 永久空桩 |

---

## `W-M10` Django `desktop_governance` 端云治理账本与只追加审计模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**:
  - 模型与不可变基类：[Sage-2.0@cc834664 | backend/desktop_governance/models.py:L1-L390]（10 张治理状态表 + 3 张 Append-Only 账本表）。
  - 端云 API：[Sage-2.0@cc834664 | backend/desktop_governance/api.py:L1-L794]（9 个 `/api/desktop/*` 端点）。
  - 迁移序列：`backend/desktop_governance/migrations/0001_initial.py`（188L）与 [Sage-2.0@cc834664 | backend/desktop_governance/migrations/0002_ud04_capability_ledger.py:L1-L186]。
  - 专项测试：[Sage-2.0@cc834664 | backend/desktop_governance_tests.py:L1-L461]（16 测试）、[Sage-2.0@cc834664 | backend/desktop_contract_tests.py:L1-L858]（38 测试）、[Sage-2.0@cc834664 | backend/store_v2_m1_tests.py:L215-L478]（双引擎触发器实测）。
- **成熟度评级**: **`REAL-E2E`**。PG16 + SQLite 双数据库触发器与契约测试完整扎实；仅需修补 1 处跨作用域信息泄露（`deniedCount`）、过渡期写作用域策略及隔离网 DNS 预检问题。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1. 三张 Append-Only 治理账本防篡改核验表

| 表名 | ORM 阻断（`ImmutableGovernanceModel`） | PG16 触发器 | SQLite 触发器 | 单测覆盖 | 剩余缺口 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `DutySlotEvent` | 拦 `save`/`update`/`delete`/`bulk_update` | `trg_immutable_dutyslotevent` (`55000`) | `BEFORE UPDATE` & `DELETE` `ABORT` | `store_v2_m1_tests.py:L215-L477` | 不防 PG `TRUNCATE`；`prev_event_hash`/`event_hash` 链未强制校验 |
| `CapabilityCandidateRecord` | 同上 | `trg_immutable_capabilitycandidaterecord` | 同上 | 同上 | 不防 PG `TRUNCATE` |
| `CompetencyEvidenceRecord` | 同上 | `trg_immutable_competencyevidencerecord` | 同上 | 同上 | 不防 PG `TRUNCATE` |

- 证据锚点：[Sage-2.0@cc834664 | backend/desktop_governance/models.py:L290-L390]、[Sage-2.0@cc834664 | backend/desktop_governance/migrations/0002_ud04_capability_ledger.py:L15-L114]、[Sage-2.0@cc834664 | backend/store_v2_m1_tests.py:L215-L245]、[Sage-2.0@cc834664 | backend/store_v2_m1_tests.py:L420-L477]。

##### 2. 【P1】跨作用域信息泄露与隔离网撤销失效

- **`deniedCount` 检索预言机泄露**：[Sage-2.0@cc834664 | backend/desktop_governance/api.py:L634-L639] 在 `knowledge_query_preview` 拒绝无权访问时仍返回 `'deniedCount': _matching_count(base, query)`，允许同企业无权成员探测他部门知识库是否命中特定敏感关键词。
- **预创建 `containerRefs` 越界探测**：[Sage-2.0@cc834664 | backend/desktop_governance/api.py:L559-L565] 在 `base is None` 时查询该账户与连接器下的**全部** `KnowledgeResource`，未按 `_actor_grants` 过滤。
- **写作用域过渡期宽松**：[Sage-2.0@cc834664 | backend/desktop_governance/api.py:L91-L113] 在 `2027-03-21` 前允许只读 `desktop.commerce.read` 调用写端点（附弃用警告头），且 `settings.py` 未定义 `DESKTOP_GOVERNANCE_WRITE_SCOPE_STRICT`。
- **隔离网 DNS 预检 + 白名单双阻断**：[Sage-2.0@cc834664 | backend/desktop_governance/api.py:L311-L357] 的 `_valid_revocation_endpoint` 在经 `HTTPS_PROXY` 出站前先于容器内调 `socket.getaddrinfo(host, ...)`（L313、L329），在无外网 DNS 的 `internal: true` 容器内必失败；且任意客户域名也会被 `egress_proxy.py` 拒为 `403`。
- **【P2】`_evaluate_step` 查询不够严谨**：[Sage-2.0@cc834664 | backend/desktop_governance/api.py:L404-L404] `Membership.objects.filter(account=operation.account).first()` 缺失 `is_active=True` 与排序。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

- **“云端管账、桌面管流程”的物理隔离典范**：[Sage-2.0@cc834664 | backend/desktop_governance/models.py:L204-L218] 的 `WorkflowRef` 物理不含任何费用上限列，[Sage-2.0@cc834664 | backend/desktop_governance/api.py:L680-L702] 递归拒收所有 `cost_cap` 类字段，彻底消除两端双写预算冲突。
- **六层知识权限的客群分级引导**：对 50 人以上有独立部门/合规岗的中大型卖家是刚需；但对 1–5 人小微卖家建议在 UI 默认收口到「个人 / 全公司 / 官方知识包」三档，将部门/业务域/场景折叠进高级选项。
- **安全一致性修补性价比**：数据库层投入了完整的双引擎防篡改触发器，而应用层 `deniedCount` 泄露与之背离，只需数行改动即可对齐“零信息泄露”原则。

#### 模块关联问题锚点索引

| 候选 ID | 严重度 | 领域 | 摘要 |
| :--- | :---: | :--- | :--- |
| `BE-C13` | P1 | `django_commerce_governance` | `desktop_governance/api.py:L635-L639` `deniedCount` 预言机泄露；`L559-L560` 预创建 `containerRefs` 跨作用域探测 |
| `BE-C14` | P1 | `django_commerce_governance` | 写端点在 `2027-03-21` 前接受读 scope；`DutySlotEvent` 哈希链未强制校验；PG 触发器不防 `TRUNCATE` |
| `BE-C17` | P1 | `docker_nginx_egress_ci` | 客户动态 `revocation_endpoint` 受隔离网 DNS 预检与 `egress` 白名单双重阻断 |
| `BE-C22` | P2 | `django_commerce_governance` | `desktop_governance/api.py:L404` 缺少 `is_active=True` 与确定性排序 |

---

## `W-M11` Docker 容器集群、Nginx 网关剥头/路由、`egress` 白名单沙箱与 `gate.sh` CI 门禁模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**:
  - 镜像与 Compose：[Sage-2.0@cc834664 | Dockerfile:L1-L43]、[Sage-2.0@cc834664 | drafts/restricted-deploy/compose.yaml:L1-L198]、[Sage-2.0@cc834664 | drafts/restricted-deploy/compose.egress.yaml:L1-L51]、[Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store.yaml:L1-L37]、[Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store-standalone.yaml:L1-L160]、[Sage-2.0@cc834664 | drafts/restricted-deploy/docker-entrypoint.py:L1-L53]。
  - 网关与出站：[Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L1-L238]、[Sage-2.0@cc834664 | drafts/restricted-deploy/store-nginx.conf:L1-L84]、[Sage-2.0@cc834664 | drafts/restricted-deploy/store.sagegogo.com.conf:L1-L63]、[Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L1-L173]、[Sage-2.0@cc834664 | drafts/restricted-deploy/egress_proxy.py:L1-L178]、[Sage-2.0@cc834664 | drafts/restricted-deploy/sms-webhook/app.py:L1-L235]。
  - CI 与测试：[Sage-2.0@cc834664 | scripts/gate.sh:L1-L170]、[Sage-2.0@cc834664 | .github/workflows/gate.yml:L1-L85]、`tests/`（46 文件）。
- **成熟度评级**: **`HALF-WIRED`**。容器加固达到高标准（摘要锁、非 root、`read_only`、`cap_drop: [ALL]`），但存在明文密钥透传、`.sagepack` 密钥通道断裂、宿主机日志未脱敏、`sms-webhook` fail-open 与 CI 关键盲区。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1. 【P0】`compose*.yaml` 明文密钥环境变量与 `.sagepack` 私钥通道断裂

- [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store.yaml:L5-L7] 注释要求密钥“never here”，但 **L21-L22** 仍明文透传 `SAGE_STORE_SENTIMENT_ENGINE_KEY` 与 `SAGE_STORE_SENTIMENT_LLM_API_KEY`。
- [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store-standalone.yaml:L47-L47]、[Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store-standalone.yaml:L62-L63] 明文透传 `SAGE_OIDC_CLIENT_SECRET`、`SAGE_STORE_SENTIMENT_ENGINE_KEY`、`SAGE_STORE_SENTIMENT_LLM_API_KEY`；且遗漏 `SAGE_STORE_V13_AD_REPORTS_JSONL` 与 `SAGE_STORE_V13_DATA_COLLECT_JSONL`。
- `.sagepack` 密钥死锁：两个 `compose.store*.yaml` 均未挂载 `SAGE_STORE_SAGEPACK_PRIVATE_KEY_FILE` secret，且 [Sage-2.0@cc834664 | drafts/restricted-deploy/docker-entrypoint.py:L14-L20] `auth_keys` 白名单不包含 `SAGE_STORE_SAGEPACK_PRIVATE_KEY_PEM` / `SAGE_STORE_SAGEPACK_PRIVATE_KEY_FILE`，放入 `auth_credentials.json` 会在 L31 拒绝启动。
- 全仓自动化扫描 `compose*.yaml` `SAGE_*` ↔ `backend/*.py` 证实：应用特性开关中**仅 `SAGE_STORE_WORKFLOW_LIVE_CHARGE_ENABLED` 一个键被透传却在 `backend/*.py` 中完全未读取**（其余未读键均为 Docker/Nginx 编排参数）。

##### 2. 【P1】四份 Nginx 配置一致性漂移对比表

| 配置项 | `docker-nginx.conf` (主站容器) | `store-nginx.conf` (Store 容器) | `store.sagegogo.com.conf` (宿主机) | `nginx-sagegogo.conf` (宿主机反代) |
| :--- | :--- | :--- | :--- | :--- |
| 访问日志脱敏 | `sage_no_query`（L41） | `sage_no_query`（L36） | **默认 `access_log`（含查询串，L31）** | `sage_edge`（无 query，L11） |
| 读写超时 | **`35s`（L97-L98）** | `65s`（L69-L70） | `65s`（L60-L61） | `65s`（L56-L57） |
| `proxy_buffering` | 未显式声明 | 未显式声明 | 未显式声明 | 未显式声明 |
| `Authorization` 透传 | 仅 `/api/desktop/` 与 `= /mcp/v1` | **`server` 级全局透传（L66）** | 随上游 | 随上游 |
| `/store/` CSP | **缺失（L174-L183）**（对比内部页 L166 有 CSP） | 无 | — | — |
| `/releases` `no-cache` | **302 无 `no-cache`（L227-L230，冲突 `README.md:L48`）**；`.json` 命中 L26 map | — | — | — |
| `store.*` 特殊路径 | — | 全路径转发 | 全路径转发 `8003` | **仅 4 路径，缺 `OPTIONS`/`.well-known`/`/mcp/v1/`（L133-L172）** |

##### 3. 【P1】`egress` 白名单沙箱与 `sms-webhook` 安全缺口

- [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.egress.yaml:L38-L38] 默认白名单 6 域名不含 `api.deepseek.com` 或 `ca.luteos.com`（须经 `SAGE_STORE_EGRESS_HOSTS` 追加，见 [Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/deployment.env.template:L19-L20]）。
- [Sage-2.0@cc834664 | drafts/restricted-deploy/egress_proxy.py:L158-L159] `asyncio.start_server` **未设最大并发连接限制**，存在资源耗尽风险。
- `compose.store-standalone.yaml:L78-L79` 强耦合复用 `sage-preview_egress_internal`，非完全独立网络。
- [Sage-2.0@cc834664 | drafts/restricted-deploy/sms-webhook/app.py:L151-L168] 与 [Sage-2.0@cc834664 | drafts/restricted-deploy/sms-webhook/app.py:L216-L220]：
  1. `SHARED_SECRET` 为空时 `_authorized()` **返回 `True`（fail-open）**；
  2. `int(self.headers.get("content-length") or 0)` 无体大小上限且未捕获 `ValueError`；
  3. `_RECENT` 字典无 TTL 淘汰，长期运行缓慢内存泄漏。

##### 4. 【P1】`scripts/gate.sh` 与 `.github/workflows/gate.yml` CI 盲区统计

- 自动化盘点：`tests/` 目录共 **46 个文件**，其中 **`scripts/gate.sh` 仅纳入 13 个，排除 33 个**（[Sage-2.0@cc834664 | scripts/gate.sh:L107-L129]），关键排除项包括 `store-v2-e2e.cjs`、`store-ui.cjs`、`store-keys-ui.cjs`、`postgres-audit.cjs`、`docker-audit.py`、`gateway-redirect-audit.py`、`release-audit.cjs` 等。
- 漏调脚本：[Sage-2.0@cc834664 | web-store/package.json:L6-L14] 与 [Sage-2.0@cc834664 | scripts/gate.sh:L135-L136] 只执行 `verify:m1`/`verify:m2`，仓库内已存在的 `web-store/scripts/verify-m3-build.mjs` **未被调用**。
- 缺失三项高 ROI 静态/烟雾门禁：① `compose*.yaml` `SAGE_*` ↔ `settings.py` 消费对齐；② `dist/` 零 `.map` SourceMap 断言；③ `web-store` 对接真实本地 Django 进程的契约烟雾。
- 过期注释：[Sage-2.0@cc834664 | scripts/gate.sh:L35-L35] 注释写 `47 as of 2026-12-18`，实际 `backend/*_tests.py` 为 **50** 个。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

- **两套 `store.sagegogo.com` 部署拓扑并存风险**：仓内同时保留独立栈 `compose.store-standalone.yaml` + `store-nginx.conf` 与主站反代 `prod-20261107/nginx-sagegogo.conf` 四路径 301 配置；建议明确唯一权威生产拓扑并冻结另一套模板，减少发版误配和 MCP 客户端因 301/CORS 失败的概率。
- **高安全基线与低联检覆盖的投入失衡**：容器本身做到了极佳的最小权限加固，但 CI 缺乏“零成本静态对齐门禁”和“真实 Django 冒烟”，导致前后端字段错配（400/404/405）与硬编码 `False` 开关长期绿灯通过。将 `verify:m3`、env↔settings 对齐、零 `.map` 检查和 1 条 `main`-only 真实 Django 烟雾纳入 `gate.sh`，即可用最小 CI 成本堵住核心质量漏洞。

#### 模块关联问题锚点索引

| 候选 ID | 严重度 | 领域 | 摘要 |
| :--- | :---: | :--- | :--- |
| `BE-C03` | P0 | `docker_nginx_egress_ci` | `compose.store*.yaml` 明文密钥环境变量 + `.sagepack` 签名私钥缺失且 `docker-entrypoint.py` 白名单未放行 |
| `BE-C15` | P1 | `docker_nginx_egress_ci` | `docker-nginx.conf` `/releases` 302 缺 `no-cache`、`/store/` 缺 CSP、35s vs 65s 超时分裂、`store-nginx.conf` 全局透传 `Authorization` |
| `BE-C16` | P1 | `docker_nginx_egress_ci` | `store.sagegogo.com.conf:L31` 日志未脱敏；`nginx-sagegogo.conf` 缺 `OPTIONS`/`.well-known`/`/mcp/v1/` 尾斜杠处理 |
| `BE-C17` | P1 | `docker_nginx_egress_ci` | `compose.egress.yaml` 缺默认外部主机与动态 `revocation_endpoint` 策略、`*_egress_proxy=false` 直连死胡同、`egress_proxy.py` 缺并发连接上限 |
| `BE-C18` | P1 | `docker_nginx_egress_ci` | `sms-webhook/app.py` 空 secret fail-open、无 `content-length` 上限与 `_RECENT` 内存泄漏 |
| `BE-C19` | P1 | `docker_nginx_egress_ci` | `gate.sh` 漏调 `verify-m3-build.mjs`、缺 env↔settings 对齐检查、缺 `.map` 断言与真实 Django-backed `web-store` 烟雾 |
| `BE-C22` | P2 | `docker_nginx_egress_ci` | `gate.sh:L35` 过期测试数量注释（47 vs 50）；`compose.store-standalone.yaml` 遗漏 `SAGE_STORE_V13_*_JSONL` |

---

## 附录 A：旧版 Store JS 与 Store V2 React 接线完整性逐项回归对照

以下证据通过静态对比已被弃用但仍随包分发的 `src/pages/store-{run,device,confirm}.js` 与现网 Store V2 React 实现得出，直观揭示 Store V2 重构中发生的「真接线 → 假状态」功能回归：

| 关键安全 / 契约要素 | 旧版 `src/pages/store-run.js`（508 行） | 旧版 `src/pages/store-device.js`（264 行） | 旧版 `src/pages/store-confirm.js`（99 行） | 新版 Store V2（React） | 回归定性 |
| --- | --- | --- | --- | --- | --- |
| `X-CSRFToken` 写请求保护 | ✅ 全量携带 | ✅ 全量携带 | ✅ 全量携带 | ⚠️ 上传 `/api/store/files` 漏带 `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L205-L209]` | **功能回归（403）** |
| `X-Billing-Account` 多主体隔离头 | ✅ 全量携带 | —（按 `account_id` 显式选定） | ✅ 全量携带 | ⚠️ 上传 `/api/store/files` 漏带 | **安全回归** |
| 密钥有效期字段名 | — | ✅ 使用 **`validity_days`** | — | ❌ 错用 **`ttl_days`** `[Sage-2.0@cc834664 \| web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L227-L227]` `[Sage-2.0@cc834664 \| web-store/src/components/device/DeviceAuthView.tsx:L121-L121]` | **契约回归（422）** |
| `device/account` HTTP 方法 | — | ✅ `GET` | — | ❌ `POST` `[Sage-2.0@cc834664 \| web-store/src/components/device/DeviceAuthView.tsx:L98-L102]` | **契约回归（405）** |
| 密钥明文签发来源 | — | ✅ 服务端 RFC 8628 `/oauth/token` 一次性返回 | — | ❌ 客户端 UUID 伪造 `sk-sage-*` `[Sage-2.0@cc834664 \| web-store/src/stores/useRuntimeConsoleStore.ts:L488-L491]` | **安全幻觉回归** |
| 密钥吊销 / 轮换持久化 | — | —（交 `profile.js` 调用真实接口） | — | ❌ 零网络本地改状态 `[Sage-2.0@cc834664 \| web-store/src/stores/useRuntimeConsoleStore.ts:L522-L544]` | **安全回归（P0）** |
| 失败错误处理策略 | 显式失败态 | 显式失败态 | 显式失败态 | 大面积 `catch {}` 吞错并推进本地成功态 | **诚实度回归** |

**工程启示**：`build.py` 仍在分发上述旧版 JS（106.9 KB），但所有 32 条 `pages/store*.html` 已不再引用它们。修复 Store V2 之前，这三份旧脚本可作为逐字段对齐真实 Django 契约的现成参考基线；一旦 Store V2 全量真接通并过真机浏览器 E2E，再将其安全移除（见 `FE-C06`）。

---

## 附录 B：Store V2 全部 8 个 Zustand Store 跨账户隔离与状态生命周期审计

`useSessionAccountStore.ts` 通过 `registerAccountScopedReset()` 实现了跨计费主体切换时的全局状态重置机制 `[Sage-2.0@cc834664 | web-store/src/stores/useSessionAccountStore.ts:L21-L35]` `[Sage-2.0@cc834664 | web-store/src/stores/useSessionAccountStore.ts:L60-L89]`，审计全量 8 个 Store 文件结果如下：

| Store 文件路径（相对 `web-store/src/stores/`） | 行数 | 注册跨账户重置回调 | 关键生命周期 / 状态机审计结论 |
| --- | --- | --- | --- |
| `useSessionAccountStore.ts` | 93 | 自身（调度中心） | `L69`：`csrfToken: payload.csrf_token ?? get().csrfToken` 在未返回新令牌时保留旧 `csrfToken`，登出或会话失效后若未显式置空可能残留旧 CSRF 值 |
| `useShellUiStore.ts` | 61 | 否（纯 UI 偏好） | 仅存主题/抽屉/Cmd+K/移动端底部栏高度，无需账户隔离 |
| `useSourcingFunnelStore.ts` | 466 | ✅ 已注册 | URL 白名单解析 + `replaceState` 清洗，切换主体时自动复位 |
| `useCompareDockStore.ts` | 129 | ✅ 已注册 | 对比篮隔离正常 |
| `useRuntimeConsoleStore.ts` | 569 | ✅ 已注册 | 内部包含 `quoteConfirmGuard` / `matterBindGuard` / `runStartGuard` 三个幂等守卫，切换账户时重建实例；但 `createConsoleApiKey` / `rotateConsoleApiKey` / `revokeConsoleApiKey` / `submitConfirmDeviceAuth` 为纯内存假动作 |
| `runtimeConsoleStoreTypes.ts` | 213 | —（类型与初始夹具） | 无运行时副作用；注意初始夹具内含合成交付物链接（必 404） |
| `useGovernanceCenterStore.ts` | 354 | ✅ 已注册 | 内部 `issueSignedAccessPlan` 伪造 `AP-` 与固定哈希；`submitExitOrder`/`verifyPendingExitOrder` 含 `!fetchImpl` 静默短路假成功分支 |
| `useGapFeedbackStore.ts` | 820 | ✅ 已注册 | 完整支持弱网查回执，但 **820 行已达 `verify-m3-build.mjs` 850 行上限的 96.5%**，任意小改即可能触发构建阻断 |

**正面肯定**：`useSessionAccountStore` + `IdempotentMutationGuard` + 5 个业务 Store 全部接入 `registerAccountScopedReset()`，说明 Store V2 的状态隔离架构骨架设计是正确的；核心问题在于**视图层与部分 Action 在真实请求接通之前采用了大量静默回退与测试短路**，导致架构红利未能转化为生产可信度。

---

## 附录 C：Store V2 `static-slugs.ts` 预渲染路由与 `governance-engine.ts` 七维门禁基线

为方便后端与跨仓接缝对账，下表固定列出 Store V2 静态导出预渲染的全部 **17 个 `/detail/[slug]/` 路由**（中英文合计 34 个静态 HTML 页面），验证无死链：

| 分类 | `slug` | 对应旧别名 | 所属波次声明 | `supplyState` | 单价（Credits） | 版本号 |
| --- | --- | --- | --- | --- | --- | --- |
| 工作流（6 条可运行） | `content-review` | `industrial-content-audit` | Wave 1 | `runnable` | 10 / 张 | `1.3.0` |
| 工作流 | `data-collect` | `external-data-collection` | Wave 1 | `runnable` | 1 / 条 | `1.3.0` |
| 工作流 | `ad-diagnosis` | — | Wave 1 | `runnable` | 200 / 次 | `1.3.0` |
| 工作流 | `user-sentiment-analysis` | — | Wave 1 | `runnable` | 200 / 份 | `1.3.0` |
| 工作流 | `voc-opportunity-insight` | — | Wave 1 | `runnable` | 200 / 份 | `1.3.0` |
| 工作流 | `voc-nps-estimation` | — | Wave 1 | `runnable` | 150 / 份 | `1.3.0` |
| 工作流（2 条筹备中） | `storyboard` | `product-storyboard` | Wave 1 | `preparing` | 300 / 套 | `1.1.0` |
| 工作流 | `viral-remake` | `viral-video-replication` | Wave 1 | `preparing` | 300 / 份 | `1.0.0` |
| 工作台 | `creative-compliance-workbench` | — | Wave 2 | `explicit_gap` | 0（规格预览） | `0.9.0-preview` |
| 技能包 | `review-topic-clustering` | — | Wave 2 | `explicit_gap` | 0（规格预览） | `1.1.0-preview` |
| 知识库 | `platform-general-compliance-pack` | — | Wave 2 | `explicit_gap` | 0（规格预览） | `2026.12-baseline` |
| 扩展包 | `multi-market-locale-glossary` | — | Wave 2 | `explicit_gap` | 0（规格预览） | `0.8.0-preview` |
| 工具服务 | `store-remote-mcp-gateway` | — | Wave 2 | `explicit_gap` | 0（规格预览） | `1.0.0-spec` |

注：上述 13 个规范 `slug` 加上 4 个旧兼容别名，构成 `PRE_RENDERED_DETAIL_SLUGS` 合计 **17 个 slug** `[Sage-2.0@cc834664 | web-store/src/lib/static-slugs.ts:L282-L285]`；另有 18 条基础子路由（`''`、`detail`、`trial`、`remote`、`run`、`confirm`、`owned`、`access`、`entitlements`、`version`、`exit`、`gap`、`device`、`console`、`console/runs`、`console/review`、`console/usage`、`console/keys`），ZH + EN 合计 **70 个导出的静态 HTML 页面**（满足 `build.py:L281` `>= 52` 门槛）。

同时，`governance-engine.ts:L6-L15,L63-L73` 将「已拥有能力」七维门禁清晰定义为：`mounted`（已挂载）→ `observable`（可观测）→ `enabled`（已启用）→ `approved`（已获批）→ `version_compatible`（版本兼容）→ `auth_valid`（授权有效）→ `available`（当前可用），并诚实声明「目标桌面工作区尚未回传有效宿主装配回执时，网页端不会伪造已挂载状态」`[Sage-2.0@cc834664 | web-store/src/lib/governance-engine.ts:L6-L15]` `[Sage-2.0@cc834664 | web-store/src/lib/governance-engine.ts:L63-L100]`。当前最大矛盾在于**底层引擎与文案坚持了「诚实不自签」，但上层 UI 组件（`AccessPlanView` / `ExitImpactView` / `ConsoleUsageAndKeysView` / `DeviceAuthView` / `WebRunWizardView`）却大量绕过服务端回执或吞错假成功**——这也是下一阶段单仓修复最应优先对齐的核心原则。

---

## 附录 F：前端 `W-M1..W-M6` 关键 `catch` 吞错、乐观假态与安全卫生逐文件手术清单

下表汇总全部在源码级核实过的异常吞没 / 乐观假成功 / 安全卫生风险点，供修复工程师在实施 `FE-C01..FE-C24` 时逐行清零：

| 序号 | 所属模块 | 源码文件与精确行号锚点 | 风险类型 | 实证行为摘要 | 修复准则 |
| --- | --- | --- | --- | --- | --- |
| 1 | `W-M1` | `[Sage-2.0@cc834664 \| src/app.js:L13-L14]` | i18n 错误泄漏 | 英文页目录缺失抛中文异常 `'场景资料未加载'` | 按 `document.documentElement.lang` 双语报错 |
| 2 | `W-M1` | `[Sage-2.0@cc834664 \| src/app.js:L229-L229]` | 静默 `catch` | `video.play().catch(()=>{})` 吞掉自动播放失败 | 良性策略适配，保持暂停按钮可点即可 |
| 3 | `W-M1` | `[Sage-2.0@cc834664 \| src/pages/download.html:L57-L63]` | 静默隐藏校验值 | 缺 64 位 `dmg_sha256` 直接设 `item.hidden = true` | 改为显式文案「该版本校验值待发布方补齐」 |
| 4 | `W-M1` | `[Sage-2.0@cc834664 \| src/pages/download.html:L49-L51]` | 静默删体积 | 缺 `dmg_size_mb` 直接字符串剔除文件大小 | 改为显式「大小未知」占位 |
| 5 | `W-M1` | `[Sage-2.0@cc834664 \| src/pages/download.html:L65-L67]` | 静默 `catch` | `HEAD *.dmg` / `latest-mac.json` 失败无提示 | 保留静态 0.3.0 并加弱网不可核验提示 |
| 6 | `W-M2` | `[Sage-2.0@cc834664 \| src/pages/profile.js:L76-L76]` | 空 `catch` | `refreshBadge` 吞掉待审核角标查询失败 | 置角标未知态（如 `?`）而非沿用旧数字 |
| 7 | `W-M2` | `[Sage-2.0@cc834664 \| src/pages/profile.js:L382-L382]` | 空 `catch` | 企业成员列表渲染异常静默吞错 | 记录错误并提示成员列表暂时不可用 |
| 8 | `W-M2` | `[Sage-2.0@cc834664 \| src/pages/profile.js:L610-L610]` | 空 `catch` | `clipboard.writeText` 失败后降级 `textarea` | 良性兜底，确保失败时给出手动复制提示 |
| 9 | `W-M2` | `[Sage-2.0@cc834664 \| src/pages/billing.js:L1545-L1550]` | `innerHTML` 卫生 | 直接将 `reasons[error.message]` 插入 HTML | 迁移至 `textContent` 或经 `escape()` 统一封装 |
| 10 | `W-M2` | `[Sage-2.0@cc834664 \| src/pages/billing.js:L1777-L1782]` | `innerHTML` 卫生 | 模板拼接服务端退款评估状态文案 | 同上 |
| 11 | `W-M3` | `[Sage-2.0@cc834664 \| web-store/src/app/layout.tsx:L17-L17]` | 空 `catch` | 主题初始化读 `localStorage` 吞错 | 隐私模式良性兜底，保持默认 `system` |
| 12 | `W-M3` | `[Sage-2.0@cc834664 \| web-store/src/lib/api-client.ts:L63-L84]` | 吞错返 `null` | `refreshAuthSession` 混淆「未登录」与「500 故障」 | 返回判别联合类型 `{ status: 'guest' | 'auth' | 'error' }` |
| 13 | `W-M3` | `[Sage-2.0@cc834664 \| web-store/src/lib/catalog-data.ts:L232-L247]` | 静默回退快照 | 目录 API 404/断网回退 `SYNTHETIC_CATALOG_ITEMS` | 显式渲染「离线示例快照」警示条 |
| 14 | `W-M3` | `[Sage-2.0@cc834664 \| web-store/src/components/catalog/CapabilityDetailView.tsx:L158-L168]` | 吞错假成功 | `handleSignup` 异常分支仍 `setSubmitted(true)` | 改显式错误提示与重试按钮 |
| 15 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/TrialSandboxView.tsx:L129-L140]` | 乐观假登记 | 发请求前先置 `signedUpSlugs[slug] = true` 并吞错 | 等待 2xx 确认后再置已登记 |
| 16 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L186-L213]` | 吞错 + 缺 CSRF | 裸 `fetch` 上传无 `X-CSRFToken` / 忽视 `ok` | 改走 CSRF + 账户头封装并校验 `file_id` |
| 17 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L225-L238]` | 假数据兜底 | 估算失败假设 `128` 条评论 | 显式报错并阻断继续报价 |
| 18 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L240-L292]` | 假报价兜底 | 报价失败伪造 `Q20261218A1` 跳 Step 2 | 删除假报价并停留 Step 1 提示错误 |
| 19 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L294-L300]` | 游客假启动 | `!authenticated && REJECTED` 强进 Step 3 | 引导登录（带 `?return=`）并阻断推进 |
| 20 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L302-L312]` | 乐观假作废 | 先 `setQuoteVoided(true)` 再发 `reject` 并吞错 | 等服务端返回 2xx 后再更新状态 |
| 21 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L314-L336]` | 谎报已停跑 | 异常分支伪造 `execution_stop_state: 'stopped'` | 异常时保持原态并标注「停止指令未确认」 |
| 22 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L338-L364]` | 乐观假验收/补材 | 验收与补材先改本地状态再吞错 | 改等服务端确认返回 |
| 23 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L519-L556]` | 丢弃响应 | 刷新与重试按钮 `.catch(() => undefined)` | 解析响应并真实刷新 `currentRun` |
| 24 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/RemoteDispatchView.tsx:L29-L67]` | 假刷新/假停跑 | 丢弃列表响应恒弹已刷新；停跑吞错伪造态 | 消费实时列表响应，失败展示错误条 |
| 25 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/RunStopAndMatterPanels.tsx:L141-L150]` | 下载竞态 | 同步调用 `URL.revokeObjectURL(url)` | 延迟 `setTimeout(..., 1000)` 释放 |
| 26 | `W-M4` | `[Sage-2.0@cc834664 \| web-store/src/components/trial-remote/RunStopAndMatterPanels.tsx:L258-L275]` | 假申诉提交 | 未上传附件且报错仍调用 `onSubmitted(); onClose()` | 先上传拿 `file_ids`，成功后才关窗 |
| 27 | `W-M5` | `[Sage-2.0@cc834664 \| web-store/src/components/console/ConsoleOverviewAndRunsView.tsx:L38-L46]` | 丢弃响应 | `GET /api/store/runs` 返回值被丢弃 | 解析并写入运行列表 state |
| 28 | `W-M5` | `[Sage-2.0@cc834664 \| web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L95-L107]` | 丢弃响应 | `GET usage/keys` 返回值被丢弃 | 解析并替换 `DEMO_USAGE_BREAKDOWN` / `apiKeys` |
| 29 | `W-M5` | `[Sage-2.0@cc834664 \| web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L165-L177]` | 乐观假保存 | 预算保存先 `setBudgetSavedNotice(true)` 再吞错 | 仅 2xx 成功时提示已保存 |
| 30 | `W-M5` | `[Sage-2.0@cc834664 \| web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L187-L187]` | 下载竞态 | CSV 导出同步调用 `URL.revokeObjectURL(url)` | 延迟 1s 释放 |
| 31 | `W-M5` | `[Sage-2.0@cc834664 \| web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L209-L234]` | 伪造 Key + 吞错 | 先本地 UUID 伪造 `sk-sage-*`，再错发 `ttl_days` | 改传 `validity_days` 并仅展示服务端真实返回值 |
| 32 | `W-M5` | `[Sage-2.0@cc834664 \| web-store/src/components/device/DeviceAuthView.tsx:L80-L143]` | 假 4 步授权 | `POST device/account`（405）+ `ttl_days` + 全吞错 | 改 `GET` + `validity_days`，服务端确认后再进下一步 |
| 33 | `W-M6` | `[Sage-2.0@cc834664 \| web-store/src/components/governance/AccessPlanView.tsx:L138-L156]` | 必返 422 + 假单号 | 缺 `operating_scope` 多传 `target_version`，发前造 `AP-` | 补齐六维 scope 并删本地假信封，增回执轮询 |
| 34 | `W-M6` | `[Sage-2.0@cc834664 \| web-store/src/components/governance/VersionUpdateView.tsx:L93-L106]` | 吞错假切换 | `versions/switch` 报错仍调 `recordCompatibleSwitch` | 失败保持原版本并提示原因码 |
| 35 | `W-M6` | `[Sage-2.0@cc834664 \| web-store/src/components/governance/ExitImpactView.tsx:L313-L327]` | 短路假退场 | 漏传 `fetchImpl` 致永远走本地假 `EX-` | store 默认绑定 `globalThis.fetch` 并删假分支 |
| 36 | `W-M6` | `[Sage-2.0@cc834664 \| web-store/src-internal/components/OfficialReviewDesk.tsx:L158-L268]` | 假三权终裁 | `verify`/`decide` 报错仍本地推进评审状态 | 仅在后端返回 2xx 且核验员工身份后落态 |

---

## 补充细化：路由面分布与数据库迁移序列核验表

### A. `backend/urls.py` 全量路由面分布（61 行，共 44 条 `path()`）

| 轨道 | 路由数 | 代表路径 | 鉴权机制 | 源文件 |
| :--- | ---: | :--- | :--- | :--- |
| 健康检查与管理后台 | 3 | `/sales/`、`/health/live`、`/health/ready` | Basic Auth + Django Staff / 公开探针 | [Sage-2.0@cc834664 | backend/urls.py:L9-L10] |
| 桌面端身份与账务 | 7 | `/api/desktop/{account,token/revoke,billing,orders,subscriptions,usage}` | Logto Bearer JWT + `X-Billing-Account` | [Sage-2.0@cc834664 | backend/urls.py:L11-L17] |
| 桌面端 Store 代理 | 1 | `/api/desktop/store/<path>`（含 `access-plans/*` 与 `runs/*/bind-matter`） | Logto Bearer JWT（`desktop.store`） | [Sage-2.0@cc834664 | backend/urls.py:L18-L18] |
| 桌面端治理接口 | 9 | `/api/desktop/{connectors,knowledge,automations,operations}/*` | Logto Bearer JWT + 角色/六层作用域 | [Sage-2.0@cc834664 | backend/urls.py:L19-L27] |
| 报价与支付回调 | 3 | `/api/billing/quotes`、`/api/payments/webhooks/{alipay,wechat}` | 公开报价 / 渠道签名验签 | [Sage-2.0@cc834664 | backend/urls.py:L28-L30] |
| 远程 MCP 与设备流 | 3 | `/mcp/v1`、`/oauth/device`、`/oauth/token` | `sk-sage-*` Bearer / OAuth 设备流 | [Sage-2.0@cc834664 | backend/urls.py:L31-L32] |
| Store 文件与下载 | 2 | `/api/store/inputs/<uuid>`、`/api/store/downloads/<num>/<name>` | 会话 / 签名下载令牌 | [Sage-2.0@cc834664 | backend/urls.py:L33-L34] |
| Store V2 公开与治理 | 19 | `/api/store/v1/{catalog,gaps,trials,runs,access-plans,governance}/*` | 公开读 / Session + CSRF + `X-Billing-Account` | [Sage-2.0@cc834664 | backend/urls.py:L35-L53] |
| 内部三权评审台 | 6 | `/api/store/internal/official/reviews*` + 兜底 403 | `is_authenticated_staff` + SoD 行锁 | [Sage-2.0@cc834664 | backend/urls.py:L54-L59] |
| Web 综合 API 与静态 | 3 | `/api/<path>`、`/`、`/<path>` | Session + CSRF / 静态文件 | [Sage-2.0@cc834664 | backend/urls.py:L60-L61] |

### B. 三条数据库迁移序列核验

| Django App | 迁移范围 | 总数 | 关键里程碑节点 |
| :--- | :--- | ---: | :--- |
| `backend` | `0001_initial.py` .. `0026_w2_revocation_and_voc_file.py` | 26 | `0016_external_identity`（外部 IdP 绑定）、`0017_store_workflows`、`0018_store_keys`、`0019_store_runs`、`0024_store_v2_catalog_gaps_access`、`0025_store_draft_review_record`、`0026_w2_revocation_and_voc_file`（D-72 吊销表） |
| `backend.commerce` | `0001_initial.py` .. `0035_protect_enterprise_change_history.py` | 35 | `0027_personal_security_notification`、`0028_paid_service_without_renewal`、`0029_payment_attempt_wechat_code_url`、`0030_business_invitations`、`0031..0034` 席位与周期变更、`0035_protect_enterprise_change_history` |
| `backend.desktop_governance` | `0001_initial.py` .. `0002_ud04_capability_ledger.py` | 2 | `0001_initial`（10 张治理状态表）、`0002_ud04_capability_ledger`（3 张只追加表 + PG16/SQLite 触发器） |

- SQLite 测试库配置核验：[Sage-2.0@cc834664 | backend/settings.py:L63-L77] 已切换为文件型 `tmp/sage-local-test.sqlite3`（WAL、`timeout=30`、`transaction_mode='IMMEDIATE'`），解决多线程 `LiveServerTestCase` `InterfaceError`；但仍不等同于 PG16 行级锁、`ERRCODE='55000'` 与部分唯一约束语义。

### C. `scripts/gate.sh` 纳入 vs 排除的 `tests/` 脚本清单（共 46 个）

- **已纳入 `gate.sh`（13 个）**：`clean-room-audit.py`、`deployment-artifact-audit.py`、`egress-config-audit.py`、`egress-proxy-test.py`、`engine-interface-registry-audit.py`、`expand_only_migration_check.py`、`store-infra-bridge-audit.py`、`store-v2-contract-audit.py`、`test_billing.py`、`test_billing_rules.py`、`bilingual-content-audit.cjs`、`content-pages-audit.cjs`、`website-account-contract.cjs`。
- **被排除在 CI 外（33 个）**：
  - Store 端到端与 UI：`store-v2-e2e.cjs`、`store-ui.cjs`、`store-keys-ui.cjs`
  - 数据库/容器/发布/网关：`postgres-audit.cjs`、`docker-audit.py`、`auth-config-audit.py`、`gateway-redirect-audit.py`、`release-audit.cjs`
  - 账户与商业 UI/Live（25 个）：`account-live.cjs`、`account-ui-audit.cjs`、`bilingual-content-ui.cjs`、`billing-audit.cjs`、`business-capacity-ui.cjs`、`business-invitation-live.cjs`、`business-invitation-ui.cjs`、`business-management-live.cjs`、`business-management-ui.cjs`、`business-seat-purchase-live.cjs`、`credit-history-audit.cjs`、`fixed-term-ui-audit.cjs`、`google-auth-ui.cjs`、`oidc-browser-fixture.cjs`、`order-review-audit.cjs`、`organization-history-audit.cjs`、`phone-auth-live.cjs`、`phone-auth-ui.cjs`、`purchase-ui-audit.cjs`、`rules-ui-audit.cjs`、`seat-purchase-ui.cjs`、`wallet-test-live.cjs`、`website-account-live.cjs`、`website-account-ui.cjs`、`wechat-native-live.cjs`。

### D. `backend/management/commands/` 全量 20 个运维命令分类盘点

| 分类 | 命令文件 | 行数 | 关键风险 / 备注 |
| :--- | :--- | ---: | :--- |
| 认证与安全 | `authorize_passkey_recovery.py` | 31 | Passkey 人工恢复授权 |
| 认证与安全 | `check_auth_readiness.py` | 62 | 认证通道就绪度巡检 |
| 认证与安全 | `revoke_desktop_token.py` | 57 | D-72 桌面 Bearer token 吊销入口 |
| 认证与安全 | `import_logto_users.py` | 138 | Logto 用户存量导入 |
| 认证与安全 | `import_invitation_codes.py` | 25 | 邀请码 CSV 批导 |
| 清理与合规 | `cleanup_account_deletions.py` | 17 | 注销过期数据清理 |
| 清理与合规 | `cleanup_auth_flows.py` | 17 | 过期认证流清理 |
| 清理与合规 | `cleanup_avatars.py` | 31 | 孤立头像文件清理 |
| 清理与合规 | `store_cleanup.py` | 13 | Store 30 天过期输入/交付清理 |
| 清理与合规 | `purge_consultations.py` | 27 | 咨询工单到期擦除 |
| 通知与运维 | `check_operations.py` | 41 | 运维综合健康检查 |
| 通知与运维 | `process_notifications.py` | 92 | 外发通知投递处理 |
| 通知与运维 | `send_store_launch_notices.py` | 25 | Store 上线通知推送 |
| Store 供给与结算 | `store_beta.py` | 55 | 内测白名单管理 |
| Store 供给与结算 | `store_draft_review.py` | 143 | 草稿批量待审与确定性预检 |
| Store 供给与结算 | `store_supply_activate.py` | 53 | 三权五门供给激活（受 `STORE_SUPPLY_ACTIVATION_ENABLED` 控） |
| Store 供给与结算 | `store_workflow_status.py` | 107 | 工作流状态切换与审计 |
| Store 供给与结算 | `store_runs_sync.py` | 17 | 异步运行状态同步 |
| Store 供给与结算 | `store_settle_pending.py` | 31 | 待结算预留 Credits 对账 |
| Store 供给与结算 | `store_appeal_decide.py` | 78 | 申诉裁决与退款/扣费闭环 |

### E. `backend/store_v2_registry.py` 之外的关键执行器与运行态边界

- **`content-review`**：外部 MCP `https://ca.luteos.com/mcp`（需注入 `SAGE_STORE_REVIEW_MCP_URL` + `SAGE_STORE_REVIEW_KEY` 并将域名加入 `SAGE_STORE_EGRESS_HOSTS`；并发上限 `5`、单账户日限 `200` 张、全站日限 `500` 张，见 [Sage-2.0@cc834664 | backend/settings.py:L254-L259]）。
- **`user-sentiment-analysis`**：[Sage-2.0@cc834664 | backend/store_sentiment.py:L88-L170] 支持外部引擎、Opt-in LLM（默认 `https://api.deepseek.com`、`deepseek-chat`，[Sage-2.0@cc834664 | backend/settings.py:L263-L274]）及无配置下的合成演示模式（诚实提示准备中）；注意 `api.deepseek.com` 不在 `compose.egress.yaml:L38` 默认白名单内。
- **4 个 V1.3 执行器（`voc-opportunity-insight`、`voc-nps-estimation`、`ad-diagnosis`、`data-collect`）**：[Sage-2.0@cc834664 | backend/store_v13_executors.py:L33-L120] 依赖本地 JSONL 语料或 `report_rows` 输入 + Opt-in LLM，但 `compose.store-standalone.yaml:L55-L64` 遗漏了 `SAGE_STORE_V13_AD_REPORTS_JSONL` 与 `SAGE_STORE_V13_DATA_COLLECT_JSONL` 环境变量透传。
- **2 个无执行器工作流（`storyboard`、`viral-remake`）**：虽在 `store.py:L16-L25` 登记为 `WORKFLOW_CATALOG`，但在 `store_runs.py:L30` 不属于 `RUNNABLE`，仅作需求登记与供给缺口承接。

### F. `backend/store_v2_access.py` 状态机与幂等边界复核

- **`StoreAccessPlan` 状态迁移**：`issued` →（桌面拉取 `GET /api/desktop/store/access-plans/<code>`）→ `claimed_pending` →（宿主回执 `POST .../receipt`）：
  - 所有必选（`all`）且全部条目 `succeeded` → `succeeded`（终态锁定，再写返 `409 PLAN_ALREADY_FINALIZED`，[Sage-2.0@cc834664 | backend/store_v2_access.py:L872-L873]）；
  - 任一必选未成功但至少 1 项成功 → `partial_blocked`（即使 `retain_safe_components=True` 仍锁阻断，[Sage-2.0@cc834664 | backend/store_v2_access.py:L916-L921]）；
  - 全部 `failed` → `failed`；存在 `pending` → `claimed_pending`；其余 → `unknown`。
  - 过期或被替代 → `410 ACCESS_PLAN_EXPIRED_OR_SUPERSEDED`（L670-L673、L875-L876）。
- **物理隔离验证**：Web 路由 `/api/store/v1/access-plans*` 仅提供 `GET` 列表、`POST` 签发、`GET` 详情，**无任何写回执端点**（[Sage-2.0@cc834664 | backend/urls.py:L45-L46]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L404-L647]）；回执仅能经由桌面 Bearer 轨 `desktop_store.py` 上报。

### G. `backend/commerce/billing.py` 核心异常码与保护边界

- `RECEIPT_CONFLICT`（L1607）：微信重放 `paid_at` 微差时误抛（`BE-C02` 根因）。
- `INSUFFICIENT_CREDITS`（L1285、L1334）：可用余额不足时拒绝预留。
- `OVER_RESERVATION`（L1516）：结算金额超出预留额时拒绝结算。
- `LEDGER_INCONSISTENT`（L1524）：预留分摊之和与 `reservation.quantity` 不相等时 fail-closed 停机保护。
- `CONFIG_INCOMPLETE`（L95、L1521、L1527）：购买开关未开或遇到 D11 跨月/过期批次结算时强制中断等待人工对账。
- `IDEMPOTENCY_CONFLICT`（L1282、L1313、L1514、L1554、L1575）：相同幂等键对应不同载荷或终态重放时拒绝覆盖。

---

### H. 后端与基础设施模块审校补充说明

#### 1. `backend/desktop_store.py` 路由与限流补充审查

- [Sage-2.0@cc834664 | backend/desktop_store.py:L34-L35] 通过 `SAGE_DESKTOP_STORE_SCOPE` 读取所需 scope（默认 `desktop.store`），所有请求先经 `authenticate_desktop_request(request, scope=store_scope())`（L127），再由 `_member()`（L46-L61）强校验 `X-Billing-Account`。
- 建档与供给类路由（`accounts`、`quotes`、`signups`、`access-plans/*`）受 `DESKTOP_SUPPLY_RATE_LIMIT`（默认 120）限流保护（[Sage-2.0@cc834664 | backend/desktop_store.py:L64-L77]）。
- **细微一致性提示**：鉴权拒绝时返回桌面信封 `{'state': 'refused', 'code': ...}`（L129），进入 Store handler 后切换为 Web Store 信封 `{'error': {'code': ..., 'message': ...}}`（L135-L142）；虽已在模块 docstring（L12-L13）说明，但增加了桌面客户端统一错误拦截器的分支复杂度。

#### 2. `backend/store_operating_scope.py` 与 `web-store` 校验差异的后端锚点

- `backend/store_operating_scope.py`（632 行）是六维经营范围校验的权威后端实现，包含：
  - ISO-3166 alpha-2 站点国家白名单校验；
  - `_check_no_sensitive_token` 拦截 `sk-`/`AKIA`/`ghp_`/`Bearer`；
  - `date.fromisoformat()` 真实日历合法性校验（拒绝 `2026-02-31`）；
  - `MAX_DATE_SPAN_DAYS = 732` 时间跨度上限校验。
- `web-store/src/lib/scope-validator.ts`（详见 `store-fe` 分片）缺失上述 4 项规则，需在 Phase 2 合并为前端对齐修复项。

#### 3. `backend/store_v2_catalog.py` 与 `backend/store_v2_gaps.py` 补充核验

- `store_v2_catalog.py`（962 行）支持按业务域 `biz_domain_id`、关键词、资产类别筛选，并通过 `_project_catalog_item()` 投影卖家安全视图；未登录用户亦可浏览（`_resolve_optional_member` L95），符合 Store 公开获客漏斗定位。
- `store_v2_gaps.py`（672 行）维护 `SANITIZATION_RULES` 6 条基础 PII 与出处词脱敏规则（[Sage-2.0@cc834664 | backend/store_v2_gaps.py:L84-L127]），相比 `store_v2_serializers.py:L38-L72` 的 24 条规则集覆盖面更窄，建议统一由同一权威规则表派生。

#### 4. `backend/commerce/models.py` 32 个核心模型分层速查

- **商品与交易层（6 模型）**：`ProductVersion`（L15）、`Quote`（L49）、`Order`（L64）、`PaymentAttempt`（L87）、`PaymentAttemptEvent`（L131）、`PaymentFact`（L149）。
- **订阅、席位与变更层（11 模型）**：`PaymentMethod`（L172）、`Subscription`（L199）、`SubscriptionChange`（L236）、`SeatPurchaseChange`（L261）、`SeatReduction`（L322）、`SubscriptionPeriod`（L458）、`PaidSeat`（L481）、`BusinessInvitation`（L499）、`MembershipRoleChange`（L528）、`SeatChange`（L549）、`SharedLimitChange`（L699）。
- **退款与授权层（7 模型）**：`ServiceRefund`（L294）、`ServiceRefundReceipt`（L350）、`AuthorizationChange`（L371）、`TopupAuthorization`（L399）、`TopupBudget`（L435）、`CreditRefund`（L627）、`BillingIssue`（L608）。
- **Credits 账本与成本层（8 模型）**：`CreditBatch`（L568）、`CreditFreeze`（L589）、`SharedTask`（L653）、`Reservation`（L677）、`TaskCostEvent`（L717）、`BillingNotification`（L736）、`TaskCostCompletion`（L777）、`CreditEntry`（L800）。

#### 5. `backend/store_v2_supply_admission.py` 供给激活门禁速查

- `WORKFLOW_LIVE_CHARGE_SWITCHES = ('STORE_WORKFLOW_LIVE_CHARGE_ENABLED',)`（[Sage-2.0@cc834664 | backend/store_v2_supply_admission.py:L41-L43]）。
- `assert_workflow_live_charge_locked()`（L58-L65）按 D-87.3 解耦策略，只锁住**工作流级实时人民币扣费**，不再阻塞 SaaS 套餐/点数包销售与三权五门沙盒供给激活。
- `assert_supply_activation_enabled()`（L67-L70）要求显式开启 `STORE_SUPPLY_ACTIVATION_ENABLED=True`，否则抛出 `OFFICIAL_REVIEW_PUBLISH_REQUIRED`。
- 因此，修复 `BE-C01`（`settings.py:L245`）时，绝不能简单把 `STORE_WORKFLOW_LIVE_CHARGE_ENABLED` 直接翻为 `True`，而必须明确区分「**部署通道透传对齐**」与「**Wave 4 实扣开闸前置验收**」。

#### 6. `drafts/restricted-deploy/compose.yaml` 基础加固核验

- 主站 `app` 容器（[Sage-2.0@cc834664 | drafts/restricted-deploy/compose.yaml:L7-L57]）同样锁定 `user: "10001:10001"`、`read_only: true`、`cap_drop: [ALL]`、`no-new-privileges:true`、`tmpfs: ["/tmp:size=64m,mode=1777"]`、`pids_limit: 128`、`cpus: 2`、`mem_limit: 1g`。
- 认证配置与生产完全对齐：`SAGE_AUTH_LEGACY_LOGIN_ENABLED: "0"`、`SAGE_AUTH_OIDC_ENABLED: "1"`、`SAGE_OIDC_ISSUER: https://auth.sagegogo.com/oidc`、`SAGE_DESKTOP_OIDC_AUDIENCE: https://api.sagegogo.com`、`SAGE_DESKTOP_OIDC_SCOPE: desktop.commerce.read`（L38-L55）。
- **注意**：`compose.yaml:L55` 仍仅配置 `SAGE_DESKTOP_OIDC_SCOPE: desktop.commerce.read`，并未配置独立的 `desktop.governance.write` 或 `desktop.store` 说明（与 `BE-C14` 过渡期依赖 `desktop.commerce.read` 直接相关）。

#### 7. `backend/store_v2_governance.py` 治理中心五接口核验

- `governance_owned_view`（L162）：聚合已采用组件及来源。
- `governance_entitlements_view`（L194）：查询当前账户权益边界与配额。
- `governance_versions_view`（L353）与 `governance_version_switch_view`（L389）：四维版本差异与兼容版本切换（无前端 `catch` 假成功时可正常驱动状态机）。
- `governance_exit_preview_view`（L628）、`governance_exit_execute_view`（L666）与 `governance_exit_detail_view`（L840）：退出影响预览、共享依赖锁评估、导出清单生成与不可变退出工单落库（前端缺陷详见 `store-fe` 对 `ExitImpactView` 未传 `fetchImpl` 的分析）。

#### 8. 后端审计方法论与只读保证

- 本分片全部事实与行号均直接采自 `/tmp/sage-audit-readonly/Sage-2.0 @ cc834664217a1213f321b779b1667f783db3b1b4`，未修改任何目标仓库文件。
- 已对本分片中所有 `Sage-2.0@cc834664` 源码行号锚点执行自动化存在性与行号越界核验。
- 未执行写数据库操作、未修改容器配置、未向外部供应商发起网络请求。

---

## 12. 本仓专属独立修复清单（`Sage-2.0` Only：`STORE-01` .. `STORE-42`）

> **MECE 隔离声明**：以下全部 42 项均为 **`Sage-2.0` 单仓可独立开发、测试并合入上线**的修复项，不含任何需要等待 `Sanbao` 或 `Sage-Native-soul` 改动的跨仓任务。保留原有 `STORE-01..STORE-24` 编号稳定性（仅 `STORE-08` 因实证破坏 `index-en.html` 可执行 JS 由 P1 升为 P0），新增 Round 3 深度检出项依次编为 `STORE-25..STORE-42`。

### 统计汇总

| 维度 | 分布 |
| :--- | :--- |
| **按严重度** | **P0 = 11**｜**P1 = 22**｜**P2 = 9**（总计 **42 项**） |
| **按领域 (`area`)** | `web_and_store_ui` = **19**｜`django_commerce_governance` = **17**｜`docker_nginx_egress_ci` = **6** |
| **来源映射** | 覆盖并去重 `FE-C01..FE-C24`、`BE-C01..BE-C22` 及原有 `STORE-01..STORE-24`（零丢失） |

### 全量明细总表（`STORE-01` .. `STORE-42`）

| ID | module | direction | severity | area | title | evidence | repo_only_fix |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| `STORE-01` | `W-M5` | `user_function` | **P0** | `web_and_store_ui` | 打通 API Key 全生命周期真实接口并移除假密钥生成 | [Sage-2.0@cc834664 \| web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L209-L234] / [Sage-2.0@cc834664 \| web-store/src/stores/useRuntimeConsoleStore.ts:L481-L544] / [Sage-2.0@cc834664 \| backend/store_keys.py:L311-L312] | `create` 改传 `validity_days` 并仅展示服务端真实一次性 `sk-sage-*`；删除 UUID 伪造逻辑；`rotate`/`revoke` 对接 `POST /api/store/keys/<id>/rotate\|revoke`；真实解析渲染 `GET /api/store/keys` 与 `GET /api/store/usage`。 |
| `STORE-02` | `W-M5` | `user_function` | **P0** | `web_and_store_ui` | 修复设备码授权 `DeviceAuthView` 方法(`405`)与字段(`validity_days`)错配 | [Sage-2.0@cc834664 \| web-store/src/components/device/DeviceAuthView.tsx:L80-L143] / [Sage-2.0@cc834664 \| backend/store_keys.py:L521-L546] / [Sage-2.0@cc834664 \| backend/views.py:L545-L545] | `/api/store/device/account` 改为 `GET ?code=...&account_id=...`；`confirm` 改传 `validity_days`；移除生产 `DEVICE_CANDIDATE_ACCOUNTS` 硬编码；失败阻断推进 4 步流并回显错误码。 |
| `STORE-03` | `W-M4`/`W-M6` | `user_function` | **P0** | `web_and_store_ui` | 移除核心写流 `catch {}` 假成功、裸上传、`AccessPlanView` 必返 422 与 `ExitImpactView` 零网络短路 | [Sage-2.0@cc834664 \| web-store/src/components/trial-remote/WebRunWizardView.tsx:L186-L364] / [Sage-2.0@cc834664 \| web-store/src/components/trial-remote/RemoteDispatchView.tsx:L29-L67] / [Sage-2.0@cc834664 \| web-store/src/components/governance/AccessPlanView.tsx:L138-L178] / [Sage-2.0@cc834664 \| web-store/src/components/governance/ExitImpactView.tsx:L313-L327] / [Sage-2.0@cc834664 \| web-store/src/stores/useGovernanceCenterStore.ts:L122-L162] / [Sage-2.0@cc834664 \| web-store/src/stores/useGovernanceCenterStore.ts:L275-L280] | 上传改走带 `X-CSRFToken`/`X-Billing-Account` 的封装并保留 `file_id`；清空初始假文件名、假报价 `Q20261218A1` 与游客假启动；`AccessPlanView` 补齐 `operating_scope` 并移除非法 `target_version`，删假 `AP-` 并轮询回执；`ExitImpactView` 默认绑 `globalThis.fetch` 并删 `!fetchImpl` 短路假 `EX-`；停跑/验收/补材/登记/版本切换全改为服务端 2xx 后落态。 |
| `STORE-04` | `W-M5` | `user_function` | **P0** | `web_and_store_ui` | 修正交付物下载 URL 匹配真实路由（消除必 404） | [Sage-2.0@cc834664 \| web-store/src/lib/runtime-console-data.ts:L283-L300] / [Sage-2.0@cc834664 \| backend/urls.py:L33-L34] / [Sage-2.0@cc834664 \| backend/store_web.py:L424-L433] | 将交付物链接对齐后端签名路由 `/api/store/downloads/<number>/<name>`，消除 `/deliverables/dlv-*` 必 404。 |
| `STORE-05` | `W-M8`/`W-M9` | `user_function` | **P0** | `django_commerce_governance` | 修复 `settings.py` 三处硬编码 `False` 吞掉开关并协调下游联动锁 | [Sage-2.0@cc834664 \| backend/settings.py:L244-L245] / [Sage-2.0@cc834664 \| backend/settings.py:L199-L199] / [Sage-2.0@cc834664 \| backend/settings.py:L306-L313] / [Sage-2.0@cc834664 \| backend/store_v2_supply_admission.py:L41-L65] / [Sage-2.0@cc834664 \| backend/store_v2_access.py:L316-L316] | `settings.py:L245` 改为显式消费 env（并与 `store_v2_supply_admission.py:L41-L65` 的 Wave-4 锁对齐决策）；`store_v2_access.py:L316` 动态读取 `settings.STORE_WORKFLOW_LIVE_CHARGE_ENABLED`；理顺 `BILLING_RENEWAL_CHARGING_ENABLED` / `BILLING_SEAT_PURCHASE_ENABLED` 与 `load_billing_sales` 顺序。 |
| `STORE-06` | `W-M8` | `user_function` | **P0** | `django_commerce_governance` | 修复微信回调重放 `paid_at` 微差抛 `RECEIPT_CONFLICT` 致 HTTP 500 | [Sage-2.0@cc834664 \| backend/commerce/billing.py:L1600-L1608] / [Sage-2.0@cc834664 \| backend/payments.py:L688-L693] | 对同订单/同金额/同币种的微信幂等重放沿用首次已入账 `paid_at`（与支付宝策略一致），消除 500 无限重试。 |
| `STORE-07` | `W-M9`/`W-M11` | `user_function` | **P0** | `docker_nginx_egress_ci` | 修复 `compose.store*.yaml` 明文密钥环境变量与 `.sagepack` 签名私钥缺口 | [Sage-2.0@cc834664 \| drafts/restricted-deploy/compose.store.yaml:L21-L22] / [Sage-2.0@cc834664 \| drafts/restricted-deploy/compose.store-standalone.yaml:L47-L47] / [Sage-2.0@cc834664 \| drafts/restricted-deploy/compose.store-standalone.yaml:L62-L63] / [Sage-2.0@cc834664 \| drafts/restricted-deploy/docker-entrypoint.py:L14-L20] / [Sage-2.0@cc834664 \| backend/store_v2_wave2_bundles.py:L126-L148] | 移除明文 env 密钥，统一收敛至 `0400` secrets 文件；挂载 `SAGE_STORE_SAGEPACK_PRIVATE_KEY_FILE` 并在 `docker-entrypoint.py` `auth_keys` 放行，启动期 fail-fast 校验避免请求期崩溃。 |
| `STORE-08` | `W-M1` | `both` | **P0** | `web_and_store_ui` | 修复 `localize_en.py` 全文盲替换破坏 `index-en.html` 可执行 JS 与内联 JSON | [Sage-2.0@cc834664 \| src/localize_en.py:L1555-L1562] / [Sage-2.0@cc834664 \| index-en.html:L1839-L1861] / [Sage-2.0@cc834664 \| index-en.html:L3040-L3043] | 改造 `localize_en.py` 跳过 `<script>`/`<style>`，使用独立英文 JSON 数据源；为 `english_homepage()` 补充残留汉字与 JS 语法门禁并重编 `index-en.html`。 |
| `STORE-25` | `W-M2` | `both` | **P0** | `web_and_store_ui` | 修复 `auth.js` `safeReturn()` 白名单阻断全部 `/store/...` 与 4 个别名桥接页回跳 | [Sage-2.0@cc834664 \| src/pages/auth.js:L5-L13] / [Sage-2.0@cc834664 \| web-store/src/components/shell/StoreShell.tsx:L161-L161] / [Sage-2.0@cc834664 \| web-store/src/components/catalog/CapabilityDetailView.tsx:L149-L152] | 扩展 `safeReturn()` 放行同源 `/store/`、`/store/en/` 合法路由及 4 个别名桥接页（仍拒 `//`/外域/控制字符）；为 `ConsoleSharedHeader` 与 `WebRunWizardView` 补齐 `?return=`。 |
| `STORE-26` | `W-M7` | `both` | **P0** | `django_commerce_governance` | 修复 `desktop_auth.py` 错读 `phone_verified` 且缺失 `'+'` 前缀归一化 | [Sage-2.0@cc834664 \| backend/desktop_auth.py:L359-L362] / [Sage-2.0@cc834664 \| backend/oidc_rp.py:L420-L423] / [Sage-2.0@cc834664 \| backend/identity_link.py:L70-L78] | 统一改为读取标准 claim `phone_number_verified` 并补 `isinstance(str)` 与 `'+'` 前缀归一化，补齐纯手机号首登单测。 |
| `STORE-27` | `W-M7` | `both` | **P0** | `django_commerce_governance` | 修复注销 `_erase_account()` 漏调 `revoke_all_user_desktop_tokens()` | [Sage-2.0@cc834664 \| backend/account.py:L428-L471] / [Sage-2.0@cc834664 \| backend/account.py:L1380-L1383] | 在删除 `ExternalIdentity` 之前强制调用 `revoke_all_user_desktop_tokens(user, reason='account_deleted')`，封堵旧 JWT 静默重建新账户漏洞。 |
| `STORE-09` | `W-M1` | `both` | P1 | `web_and_store_ui` | 修正下载页与 `desktop-release.json` `Ed25519` 失实描述及校验和静默隐藏 | [Sage-2.0@cc834664 \| src/desktop-release.json:L7-L8] / [Sage-2.0@cc834664 \| src/pages/download.html:L49-L64] / [Sage-2.0@cc834664 \| pages/download.html:L22-L24] | 更正 AccessPlan 签名为 `HMAC-SHA256`（区分 Ed25519 `.sagepack`）；缺 `dmg_sha256`/`dmg_size_mb` 时显式提示待补齐而非 `hidden=true`；修正已公证安装包 Gatekeeper 文案。 |
| `STORE-10` | `W-M3` | `user_function` | P1 | `web_and_store_ui` | 对齐 `scope-validator.ts` 与后端 `store_operating_scope.py` 的 4 类校验与错误码 | [Sage-2.0@cc834664 \| web-store/src/lib/scope-validator.ts:L44-L44] / [Sage-2.0@cc834664 \| web-store/src/lib/scope-validator.ts:L242-L256] / [Sage-2.0@cc834664 \| backend/store_operating_scope.py:L88-L95] / [Sage-2.0@cc834664 \| backend/store_operating_scope.py:L202-L211] | 补齐 ISO-3166 alpha-2 集合校验、真实公历解析、`MAX_DATE_SPAN_DAYS=732`、敏感凭据正则拦截，并统一 `RESERVED_CAMPAIGN_SENTINEL_IN_LIST`。 |
| `STORE-11` | `W-M3` | `user_function` | P1 | `web_and_store_ui` | 对齐前端 `sanitization.ts` 与后端 24 条 `D04-05` 规则及 `store_v2_gaps.py` | [Sage-2.0@cc834664 \| web-store/src/lib/sanitization.ts:L41-L81] / [Sage-2.0@cc834664 \| backend/store_v2_serializers.py:L36-L72] / [Sage-2.0@cc834664 \| backend/store_v2_gaps.py:L84-L127] | 由后端权威规则表派生同步前端规则集（含 `FORBIDDEN_PROVENANCE_TERM` 与完整 24 条规则），增加一致性单测。 |
| `STORE-12` | `W-M3`/`W-M5`/`W-M6` | `product_research` | P1 | `web_and_store_ui` | 清除卖家 UI 硬编码英文残片与绕过 `D04-05` 的内部研发术语 | [Sage-2.0@cc834664 \| web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L676-L682] / [Sage-2.0@cc834664 \| web-store/src/components/shell/StoreShell.tsx:L369-L369] / [Sage-2.0@cc834664 \| backend/store_v2_serializers.py:L71-L71] | 清理 `Cancel`/`of`/中文默认 Key 名/英文 `aria-label`/`OK`；将 `Wave 1/2`、`explicit_gap`、`AccessPlan`、`standalone`、`JSON-RPC`、`TTL` 等替换为卖家业务表达并纳入 `verify-m3` 校验。 |
| `STORE-13` | `W-M8` | `user_function` | P1 | `django_commerce_governance` | 为 4 处支付时间校验增加有界时钟偏移容忍 | [Sage-2.0@cc834664 \| backend/payments.py:L579-L580] / [Sage-2.0@cc834664 \| backend/payments.py:L679-L680] / [Sage-2.0@cc834664 \| backend/payments.py:L1000-L1001] / [Sage-2.0@cc834664 \| backend/payments.py:L1190-L1191] | 将零宽限 `<= timezone.now()` 改为允许有界 NTP 时钟偏移（如 +300s），避免渠道时钟快 1–2s 拒收真实收款。 |
| `STORE-14` | `W-M8` | `user_function` | P1 | `django_commerce_governance` | 修正生产支付宝回调/对账/退款的 `sandbox-*` 前缀与 `sandbox=True` 参数 | [Sage-2.0@cc834664 \| backend/payments.py:L1038-L1045] / [Sage-2.0@cc834664 \| backend/payments.py:L1156-L1157] / [Sage-2.0@cc834664 \| backend/payments.py:L1220-L1221] / [Sage-2.0@cc834664 \| backend/payments.py:L1350-L1366] | 按 `settings.ENVIRONMENT` 区分 `live-*` 与 `sandbox-*`，修正 L1038 误导性参数名。 |
| `STORE-15` | `W-M9` | `both` | P1 | `django_commerce_governance` | 修复 `store_v2_access.py` 静默跳过 `explicit_gap` 必选依赖与 `403` 错配 | [Sage-2.0@cc834664 \| backend/store_v2_access.py:L197-L208] / [Sage-2.0@cc834664 \| backend/store_v2_access.py:L747-L753] | 必选依赖为 `explicit_gap` 且未发布时返 `422 REQUIRED_DEPENDENCY_UNAVAILABLE`；未发布/熔断资产返 `409`/`422` 而非 `403`。 |
| `STORE-16` | `W-M8` | `product_research` | P1 | `django_commerce_governance` | 评审并合入 `origin/fix/credits-min-30`（`da872d7`） | `git log main..origin/fix/credits-min-30` | 完成回归测试后决定合入网页手动加购 ¥30 最低门槛校验或关闭陈旧分支。 |
| `STORE-17` | `W-M11` | `user_function` | P1 | `docker_nginx_egress_ci` | 修复 `docker-nginx.conf` `/releases` `no-cache`、`/store/` CSP、超时分裂与 `store-nginx.conf` 透传范围 | [Sage-2.0@cc834664 \| drafts/restricted-deploy/docker-nginx.conf:L97-L98] / [Sage-2.0@cc834664 \| drafts/restricted-deploy/docker-nginx.conf:L174-L183] / [Sage-2.0@cc834664 \| drafts/restricted-deploy/docker-nginx.conf:L227-L232] / [Sage-2.0@cc834664 \| drafts/restricted-deploy/store-nginx.conf:L66-L70] | `/releases` 302 加 `add_header Cache-Control "no-cache" always`；`/store/` 补严格 CSP；统一超时 `65s` 并显式声明 `proxy_buffering`；收窄 `store-nginx.conf` 的 `Authorization` 透传范围。 |
| `STORE-18` | `W-M11` | `user_function` | P1 | `docker_nginx_egress_ci` | 修复宿主机 `store.sagegogo.com.conf` 日志未脱敏与 4 路径 301/CORS 缺口 | [Sage-2.0@cc834664 \| drafts/restricted-deploy/store.sagegogo.com.conf:L31-L31] / [Sage-2.0@cc834664 \| drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L133-L172] | `store.sagegogo.com.conf` 切用 `sage_no_query`；明确 `OPTIONS` CORS 预检、`/.well-known/*` 与 `/mcp/v1/` 尾斜杠处理。 |
| `STORE-19` | `W-M10`/`W-M11` | `user_function` | P1 | `docker_nginx_egress_ci` | 显式治理 `egress` 白名单、动态撤销 DNS 双阻断、直连死胡同与并发上限 | [Sage-2.0@cc834664 \| drafts/restricted-deploy/compose.egress.yaml:L38-L38] / [Sage-2.0@cc834664 \| drafts/restricted-deploy/egress_proxy.py:L158-L159] / [Sage-2.0@cc834664 \| backend/desktop_governance/api.py:L311-L357] / [Sage-2.0@cc834664 \| backend/payments.py:L1117-L1121] / [Sage-2.0@cc834664 \| backend/wechat.py:L197-L202] | 明确外部域名配置规范与隔离网 `revocation_endpoint` 策略；`*_egress_proxy=false` + `internal` 网络启动报错；为 `egress_proxy.py` 加最大并发连接上限。 |
| `STORE-20` | `W-M6`/`W-M11` | `both` | P1 | `docker_nginx_egress_ci` | 补齐 `verify:m3`、env↔`settings.py` 对齐、`.map` 零泄漏断言与真实 Django 烟雾门禁 | [Sage-2.0@cc834664 \| scripts/gate.sh:L107-L137] / [Sage-2.0@cc834664 \| web-store/package.json:L13-L15] / [Sage-2.0@cc834664 \| web-store/next.config.ts:L9-L12] | `package.json` 注册 `verify:m3` 并接入 `gate.sh`；`next.config.ts` 显式设 `productionBrowserSourceMaps: false` 且校验零 `.map`；加 `SAGE_*` 消费检查与 `main`-only 真实 Django 烟雾。 |
| `STORE-28` | `W-M3` | `user_function` | P1 | `web_and_store_ui` | 修复目录任务词筛选 Bug、合并服务端全字段与下线调试开关 | [Sage-2.0@cc834664 \| web-store/src/lib/catalog-data.ts:L172-L178] / [Sage-2.0@cc834664 \| web-store/src/lib/catalog-data.ts:L216-L246] / [Sage-2.0@cc834664 \| web-store/src/components/catalog/DiscoverCatalogView.tsx:L147-L159] | 修复 `L175` `&& item.biz_domain_id !== ...` 布尔错误；保留服务端实时价格/标题/新增资产；离线快照显式打标并移除生产 `toggleUnknownSimulation`。 |
| `STORE-29` | `W-M4` | `user_function` | P1 | `web_and_store_ui` | 修复申诉抽屉未上传附件、硬编码 `UNIT-01..03` 及同步 `revokeObjectURL` | [Sage-2.0@cc834664 \| web-store/src/components/trial-remote/RunStopAndMatterPanels.tsx:L141-L150] / [Sage-2.0@cc834664 \| web-store/src/components/trial-remote/RunStopAndMatterPanels.tsx:L243-L275] / [Sage-2.0@cc834664 \| web-store/src/components/trial-remote/RunStopAndMatterPanels.tsx:L304-L313] | 先真实上传申诉附件取 `file_ids` 再调 `/appeal` 并加载真实单元列表；草稿与 CSV 下载改延迟 `setTimeout(..., 1000)` 释放 Blob URL。 |
| `STORE-30` | `W-M5` | `both` | P1 | `web_and_store_ui` | 对齐 `McpDeveloperDocsPanel` 11 个虚构 MCP 工具名与 `install/market.md` | [Sage-2.0@cc834664 \| web-store/src/lib/runtime-console-data.ts:L454-L543] / [Sage-2.0@cc834664 \| backend/store_mcp.py:L156-L346] / [Sage-2.0@cc834664 \| install/market.md:L15-L20] / [Sage-2.0@cc834664 \| install/market.md:L61-L61] | 从 `store_mcp.py` 单源导出并对齐 11 个真实工具名；补齐 `install/market.md` 漏列的 3 条工作流并更新 Key 管理引导。 |
| `STORE-31` | `W-M6` | `user_function` | P1 | `web_and_store_ui` | 生产构建剔除 `OfficialReviewDesk` 客户端假员工切换器 | [Sage-2.0@cc834664 \| web-store/src-internal/components/OfficialReviewDesk.tsx:L158-L268] / [Sage-2.0@cc834664 \| web-store/src-internal/components/OfficialReviewDesk.tsx:L291-L309] | 移除生产包 `DEMO_STAFF_ACTORS` 下拉切换器，仅信任后端会话员工身份与三权互斥裁决响应。 |
| `STORE-32` | `W-M7` | `both` | P1 | `django_commerce_governance` | 修复 `oidc_rp.py`、日志脱敏漏网 `/api/auth/oidc/callback` 与 JWKS 重定向 | [Sage-2.0@cc834664 \| backend/oidc_rp.py:L158-L170] / [Sage-2.0@cc834664 \| backend/oidc_rp.py:L240-L245] / [Sage-2.0@cc834664 \| backend/oidc_rp.py:L422-L423] / [Sage-2.0@cc834664 \| backend/http.py:L10-L22] / [Sage-2.0@cc834664 \| backend/desktop_auth.py:L196-L197] | 补 `isinstance(str)` 守卫；加 discovery/JWKS TTL 缓存；将 `/api/auth/oidc/callback` 纳入 `OAuthQueryFilter` 与中间件清串；JWKS 拉取禁重定向；评审首次登录条款显式勾选。 |
| `STORE-33` | `W-M9` | `user_function` | P1 | `django_commerce_governance` | 修复 `AccessPlan` 离线包剥离 `seat_id` 重签致哈希失配及 `host_signature` 未验签 | [Sage-2.0@cc834664 \| backend/store_v2_access.py:L349-L365] / [Sage-2.0@cc834664 \| backend/store_v2_access.py:L702-L709] / [Sage-2.0@cc834664 \| backend/store_v2_access.py:L806-L806] / [Sage-2.0@cc834664 \| backend/store_v2_access.py:L942-L942] | 明确区分 `wire_payload_sha256` 与脱敏展示指纹（或统一载荷）；对 `host_signature` 验签或明确标未验签；移除 `'0.2.7'` 硬编码默认。 |
| `STORE-34` | `W-M9` | `user_function` | P1 | `django_commerce_governance` | 修复 `store_v2_wave2_bundles.py` dev/test 临时私钥漂移与可选 Pin 自签回退 | [Sage-2.0@cc834664 \| backend/store_v2_wave2_bundles.py:L140-L148] / [Sage-2.0@cc834664 \| backend/store_v2_wave2_bundles.py:L213-L233] | dev/test 使用固定测试夹具密钥避免多 worker 漂移；`verify_sagepack_bundle` 默认强制校验 `pinned_public_key_pem`。 |
| `STORE-35` | `W-M10` | `both` | P1 | `django_commerce_governance` | 修复 `deniedCount` 跨作用域检索预言机与预创建 `containerRefs` 越界探测 | [Sage-2.0@cc834664 \| backend/desktop_governance/api.py:L634-L639] / [Sage-2.0@cc834664 \| backend/desktop_governance/api.py:L559-L565] | 移除无权拒绝响应中的 `deniedCount`；预创建范围校验前按 `_actor_grants` 过滤知识库归属。 |
| `STORE-36` | `W-M10` | `user_function` | P1 | `django_commerce_governance` | 暴露写 scope 严格开关、补齐 `DutySlotEvent` 哈希链校验与 PG `TRUNCATE` 防护 | [Sage-2.0@cc834664 \| backend/desktop_governance/api.py:L91-L113] / [Sage-2.0@cc834664 \| backend/desktop_governance/models.py:L336-L337] / [Sage-2.0@cc834664 \| backend/desktop_governance/migrations/0002_ud04_capability_ledger.py:L15-L46] | 在 `settings.py` 增加 `DESKTOP_GOVERNANCE_WRITE_SCOPE_STRICT`；写入层校验 `prev_event_hash` 连续性；PG16 补 `BEFORE TRUNCATE` 或撤权文档。 |
| `STORE-37` | `W-M11` | `user_function` | P1 | `docker_nginx_egress_ci` | 修复 `sms-webhook` 空 `SHARED_SECRET` fail-open、无体上限与内存泄漏 | [Sage-2.0@cc834664 \| drafts/restricted-deploy/sms-webhook/app.py:L151-L168] / [Sage-2.0@cc834664 \| drafts/restricted-deploy/sms-webhook/app.py:L216-L220] | 启动强制校验 `SHARED_SECRET` 非空；限制 `content-length` 上限并捕获 `ValueError`；周期清理 `_RECENT` 过期条目。 |
| `STORE-21` | `W-M1` | `product_research` | P2 | `web_and_store_ui` | 更新 `pricing`/`trial`/`checkout` `<noscript>` 并修 `trial-en.html` 回跳错指中文页 | [Sage-2.0@cc834664 \| src/pages/pricing.html:L3-L3] / [Sage-2.0@cc834664 \| src/pages/trial.html:L13-L13] / [Sage-2.0@cc834664 \| pages/trial-en.html:L19-L20] | 改为分语种中性 `<noscript>` 文案；修复 `trial-en.html` 登录 `return` 指向 `/pages/trial-en.html`。 |
| `STORE-22` | `W-M3`/`W-M11` | `user_function` | P2 | `web_and_store_ui` | 修正过期文件路径 `00-MASTER-PLAN.md` 与 `gate.sh` 过期测试数量注释 | [Sage-2.0@cc834664 \| docs/store-refactor/00-MASTER-PLAN.md:L25-L25] / [Sage-2.0@cc834664 \| scripts/gate.sh:L35-L35] | 将 `operating-scope.ts` 改为 `scope-validator.ts`；将 `gate.sh` 注释 `47` 更新为动态或实际 `50`。 |
| `STORE-23` | `W-M8` | `product_research` | P2 | `django_commerce_governance` | 为 `close_unpaid_orders` 补随仓定时调度模板并评估加油包有效期心智 | [Sage-2.0@cc834664 \| backend/commerce/management/commands/close_unpaid_orders.py:L1-L48] / [Sage-2.0@cc834664 \| backend/commerce/fixtures/billing_products_2026_12.json:L245-L355] | 补充随仓 cron/timer 清单；产品侧评估将独立加油包 1 个月过期调整为 6–12 个月并优化三池对比文案。 |
| `STORE-24` | `W-M7` | `product_research` | P2 | `django_commerce_governance` | 评估 `MIN_DESKTOP_VERSION` / `MIN_CONTRACT_EPOCH` 最低兼容策略 | [Sage-2.0@cc834664 \| backend/desktop_auth.py:L65-L66] | 随 `v0.3.0 GA` 显式确认是否继续保留 `(0, 2, 11)` 与 `(1, 1)` 兼容窗口。 |
| `STORE-38` | `W-M1` | `product_research` | P2 | `web_and_store_ui` | 统一官网数字员工（50/53 vs 102/105）与经营场景（8/9 vs 10）数量口径 | [Sage-2.0@cc834664 \| build.py:L48-L49] / [Sage-2.0@cc834664 \| build.py:L143-L144] / [Sage-2.0@cc834664 \| src/pages/docs-page.js:L12-L45] / [Sage-2.0@cc834664 \| digital-employees/README.md:L1-L13] | 由 `src/data/sage-catalog.js` 单源生成全站人数与场景数字，区分已开放 53 位与扩编素材库 102 位。 |
| `STORE-39` | `W-M2` | `both` | P2 | `web_and_store_ui` | 清理 106.9 KB 废弃旧版 `store*.js`、加固 `billing.js` 转义层并收敛 `notifications.js` 锚点 | [Sage-2.0@cc834664 \| build.py:L213-L231] / [Sage-2.0@cc834664 \| src/pages/billing.js:L1545-L1550] / [Sage-2.0@cc834664 \| src/pages/profile.js:L76-L76] / [Sage-2.0@cc834664 \| src/pages/notifications.js:L29-L29] | Store V2 真接通后移除无引用旧脚本；收敛 `billing.js` 100 处 `innerHTML` 与 `profile.js` 空 `catch`；统一通知跳转目标至 `/store/console/review/`。 |
| `STORE-40` | `W-M3`/`W-M6` | `both` | P2 | `web_and_store_ui` | 补齐 `StoreShell` 登录菜单、拆分 820L `useGapFeedbackStore.ts` 与优化 3.5s 降级弹窗 | [Sage-2.0@cc834664 \| web-store/src/components/shell/StoreShell.tsx:L271-L282] / [Sage-2.0@cc834664 \| web-store/src/components/governance/AccessPlanView.tsx:L172-L174] / [Sage-2.0@cc834664 \| web-store/scripts/verify-m3-build.mjs:L14-L14] | 增加桌面/移动账户设置与登出菜单；拆分 820 行 `useGapFeedbackStore.ts`（距 850 行红线仅 30 行）；按 `visibilitychange` 触发受控导入降级面板。 |
| `STORE-41` | `W-M7` | `user_function` | P2 | `django_commerce_governance` | 密码重置与改密后同步吊销桌面端 Bearer token | [Sage-2.0@cc834664 \| backend/account.py:L1380-L1383] | 在 `views.py:password_reset` 与 `authentication.py:change_password` 成功后调用 `revoke_all_user_desktop_tokens`。 |
| `STORE-42` | `W-M9`/`W-M10`/`W-M11` | `both` | P2 | `django_commerce_governance` | 收紧读回退、隐藏 `sage_provide_input` 空桩、补 `_evaluate_step` 过滤与 standalone 环境变量 | [Sage-2.0@cc834664 \| backend/store_v2_trial_remote.py:L131-L135] / [Sage-2.0@cc834664 \| backend/store_mcp.py:L304-L306] / [Sage-2.0@cc834664 \| backend/desktop_governance/api.py:L404-L404] / [Sage-2.0@cc834664 \| drafts/restricted-deploy/compose.store-standalone.yaml:L55-L64] | 明确收紧无头读回退逻辑；隐藏或标示 `sage_provide_input` 暂未启用；`_evaluate_step` 补 `is_active=True` 与排序；`compose.store-standalone.yaml` 补透传 `SAGE_STORE_V13_*_JSONL`。 |

---

## 附：非规范性跨仓接缝备注（仅转交 `holistic-arch`，不计入 `STORE-01..STORE-42`）

1. **`AccessPlan` 签名算法跨仓口径**：`Sage-2.0` 后端 `backend/store_v2_access.py:L91-L96` 与 `useGovernanceCenterStore.ts:L136-L137` 实为对称 **`hmac-sha256`**（桌面端无法离线独立验签），而波 2 `.sagepack`（`backend/store_v2_wave2_bundles.py`）使用非对称 **`Ed25519`**，且官网 `src/desktop-release.json:L7-L8` 混称 `Ed25519`。需由 `holistic-arch` 联合 `Sanbao` 与 `Sage-Native-soul` 裁决长期签名算法与验签边界。
2. **`AccessReceipt` 异步回执与 `host_signature` 验签接缝**：`web-store` `AccessPlanView` 依赖宿主异步回执（不能自签），而后端 `store_v2_access.py:L942` 暂未密码学验证 `host_signature`；待 `STORE-03` 落地后，需在跨仓阶段对齐 `overall_state`（含 `partial_blocked`）聚合语义与宿主密钥注册机制。
3. **`sage://` 深链唤起协议与更新清单字段**：`useGovernanceCenterStore.ts:L128` 生成 `sage://store/access-plan?code=AP-...`，以及下载页依赖 `/releases/latest-mac.json` 的 `dmg_sha256`/`dmg_size_mb`，均需与 `Sanbao` 安装更新器及深链解析器做三方对账。
4. **PG16 vs SQLite 并发门禁与公网网关拓扑**：`Sage-2.0` CI 当前仅跑 SQLite；若将 PG16 `ERRCODE='55000'` 触发器与 `select_for_update()` 行锁并发纳入跨仓发布门禁需统筹 CI runner 成本。同时需确认 `store.sagegogo.com` 的长期权威拓扑（独立容器栈 vs 主站 4 路径反代）。
