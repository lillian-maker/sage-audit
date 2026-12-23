# Sage-2.0 单仓深度审计报告（Round 2 · 2026-12-23）

- **审计对象**: `Sage-2.0`（`https://github.com/zjgulai/Sage-2.0`，只读快照 `/tmp/sage-audit-readonly/Sage-2.0`）
- **锚点提交**: `main @ cc834664217a1213f321b779b1667f783db3b1b4`（tag `v0.3.0`）
- **契约钉扎**: `contracts-pin.json` Contract Epoch `1.3` @ `Sage-Native-soul@049ea001141b409ede03a11242c32ca57ab09bc6`
- **隔离边界**: 本报告仅覆盖 **`Sage-2.0` 仓内产品、代码、基础设施与门禁**。`STORE-01..STORE-24` 为单仓可直接独立落地的修复清单；跨仓契约/桌面回执接缝仅在文末作简短备注供 `audit-holistic` 汇总。

---

## 0. Step 0 基线与最新增量摸底

- **Git 与远端状态**（`git remote -v` / `git rev-parse HEAD` / `git status --short`）:
  - `origin`: `https://github.com/zjgulai/Sage-2.0.git`（blobless clone）。
  - `HEAD`: `cc834664217a1213f321b779b1667f783db3b1b4`（tag `v0.3.0`，另有历史 tag `website-launch-20261106`）。
  - 工作区干净，无未提交改动。
  - **分支拓扑**:
    - `origin/main` @ `cc83466`（`docs(audit): record Wave S4-B1 v0.3.0 GA binary delivery...`）
    - `origin/fix/credits-min-30` @ `da872d7`（**未合入主干**：网页手动加购 Sage Credits 单次不低于 30 元，含 `BELOW_MINIMUM_PURCHASE` 422 校验，共 8 文件 `+95/-16` 行）
    - `origin/audit/health-check` @ `bb3a263`（体检 B4-5/B4-8/B4-9 文档收敛分支，未合入）
    - `origin/archive/fork-main-20261205` @ `54faeb2`（归档分支）
- **契约钉扎**: [Sage-2.0@cc834664 | contracts-pin.json:L1-L8] 声明 `contract_epoch: "1.3"`、`consumer: "Store"`、`soul_commit: "049ea001141b409ede03a11242c32ca57ab09bc6"`、`pin_state: "pinned"`，日期 `2026-12-22`。
- **`1766fbd5..cc834664`（`v0.3.0 GA` 切版）差异核验**:
  - 变更范围仅 5 文件（`+47/-22`）：`README.md`、`docs/WEBSITE_IMPLEMENTATION_AUDIT.md`、`src/desktop-release.json`、`pages/download.html`、`pages/download-en.html`。
  - [Sage-2.0@cc834664 | src/desktop-release.json:L1-L10] 已切至 `version: "0.3.0"`、`size_mb: 425`、`sha256: "f00df9298fe3dc03383038cb6356771b53327a5f5a6a5d84f633888a754e9e98"`、`developer_id: "KUCMBTLGS8"`。
  - [Sage-2.0@cc834664 | pages/download.html:L23-L25] 与 [Sage-2.0@cc834664 | pages/download-en.html:L23-L25] 已通过构建占位符渲染出 `0.3.0` / `425 MB` / `f00df929...`，**未见**残留 `0.2.11` / `a930f3b4` / 未替换 `{{DESKTOP_*}}` 占位符。
  - **但存在 2 处真实漂移/失真**:
    1. [Sage-2.0@cc834664 | src/desktop-release.json:L7-L8] 与渲染后的 [Sage-2.0@cc834664 | pages/download.html:L24-L24]、[Sage-2.0@cc834664 | pages/download-en.html:L24-L24] 均宣称 **“Store AccessPlan Ed25519 验签挂载 / Ed25519-verified Store AccessPlan mounting”**，但后端 [Sage-2.0@cc834664 | backend/store_v2_access.py:L91-L96] 对 `AccessPlan` 使用的是 **`hmac-sha256`**（`salted_hmac`）；真正使用 Ed25519 的是波 2 `.sagepack` 知识包组件 [Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L1-L6]。
    2. [Sage-2.0@cc834664 | backend/desktop_auth.py:L65-L66] 最低桌面版本门禁仍停在 `MIN_DESKTOP_VERSION = (0, 2, 11)`、`MIN_CONTRACT_EPOCH = (1, 1)`，未随 GA 升至契约兼容基线评审（仅作版本策略提示）。
- **静态页与测试数量基线**:
  - `src/pages/` 共有 28 个源 HTML，`pages/` 共有 59 个构建 HTML（含 32 个 `store*.html` 桥接页）；`web-store/src/app/` 含中英双语 `/store/` 应用路由。
  - `backend/` 下实际存在 **50** 个 `*_tests.py` 文件，但 [Sage-2.0@cc834664 | scripts/gate.sh:L35-L39] 注释仍写 `47 as of 2026-12-18`（动态 `find` 枚举不受影响）。

---

## 1. 静态官网与 `web-store`（Store V2）前端产品完成度与卖家体验

### 1.1 静态官网 `src/`、`build.py` 与构建产物核查

- **单一构建入口与 SEO/ICP 门禁**: [Sage-2.0@cc834664 | build.py:L28-L37] 仅放行 6 个核心页进入 `sitemap.xml` 与 `index,follow`；[Sage-2.0@cc834664 | build.py:L276-L305] 在 `--release` 时强校验 `/store/` 导出页 ≥52、`noindex,nofollow`、ICP/法定主体页脚与禁用词隔离。
- **陈旧 `<noscript>` 文案**:
  - [Sage-2.0@cc834664 | src/pages/pricing.html:L3-L3] 写死「请启用 JavaScript 查看方案。当前未开放收款。」（同步构建至 `pages/pricing.html`），未来切流收款后易与真实开关失配。
  - [Sage-2.0@cc834664 | src/pages/trial.html:L13-L13] 写死「真实任务尚未开放 / Live tasks are not available」。
  - （`pages/checkout.html:10` / `pages/checkout-en.html:10` 同样写死「当前未开放收款 / Payments are not available」。）
- **链接可达性**: `index.html`、`index-en.html`、`pages/pricing.html`、`pages/trial.html` 均未检出死链 `href="#"` 或 `javascript:` 伪链接；`src/pages/*.html` 为源码，`build.py` 通过 `shutil.copytree` 与 `unify_page_shells()` 注入 `?v=<sha256>` 版本哈希 [Sage-2.0@cc834664 | build.py:L182-L189]。
- **重大英文版机器替换损坏（严重卖家体验缺陷）**:
  - `src/localize_en.py` 的机械字符串替换导致 `index-en.html` 出现大面积中英夹杂破损文案，例如：
    - 首页标题/副标与场景 JSON 中混入 `'存量GMV联营舱'`、`'经营Opportunities信号'`、`'联合Business action plan'`、`'逐对象Execution receipts'`、`'增量归因记录'`、`'新品Evidence工厂'`、`'Continue, 转向或停止记录'` 等 [Sage-2.0@cc834664 | index-en.html:L1834-L1846]、[Sage-2.0@cc834664 | index-en.html:L1935-L1945]。
    - `index-en.html` 的 CSS selector 属性选择器甚至也被中文保留（`data-kind=价值流` / `data-kind=经营对象`）[Sage-2.0@cc834664 | index-en.html:L242-L247]，同时内嵌文件标题被改成 `Sage_九Scenarios与全员目录_v0.3_2026-09-24.md` [Sage-2.0@cc834664 | index-en.html:L1377-L1377]。
    - （另见 `index-en.html` 顶部/OG 之外的中文词条因 `localize_en.py` 未覆盖整句翻译而产生 `"You的"` / `"按Results"` 式半英半中碎片。）

### 1.2 `web-store` 全量 `STATIC-MOCK` 假动作与前后端契约错配

> [!WARNING]
> **系统性反模式**：`web-store/src/` 几乎所有核心写操作与列表页都采用了 **“先改本地 state / 伪造成功态，再 fire-and-forget 调用后端并在 `catch {}` 静默吞错”** 的实现方式。在真实生产环境下，即使后端返回 `400`/`401`/`405`/`422`/`500`，用户仍看到“已成功/已提交/已签发/已撤销”的假反馈！

| 模块 / 文件 | 缺陷事实 | 后端真实契约 | 影响 |
| :--- | :--- | :--- | :--- |
| **API Key 撤销与轮换**<br>[Sage-2.0@cc834664 | web-store/src/stores/useRuntimeConsoleStore.ts:L522-L544] | `rotateConsoleApiKey`、`revokeConsoleApiKey` **完全未调用任何后端接口**，仅修改前端内存数组。 | 刷新页面即恢复 `active`，真实 Key 永不撤销/轮换，存在安全误导。 |
| **API Key 创建与本地伪造密钥**<br>[Sage-2.0@cc834664 | web-store/src/stores/useRuntimeConsoleStore.ts:L481-L520]<br>[Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L202-L235] | ① 本地用 UUID 生成假密钥 `sk-sage-${shortSuffix}`（16 位 hex，与后端 `sk-sage-<acct4>-<head><24><tail>` 不符）；② `POST /api/store/keys` 传 **`ttl_days`** 而非 `validity_days`，且 `catch` 吞错；③ 初始化 `GET /api/store/keys` 与 `GET /api/store/usage` **直接丢弃响应体**，永远展示 `DEMO_USAGE_BREAKDOWN` [Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L95-L107]。 | [Sage-2.0@cc834664 | backend/store_keys.py:L202-L206] 强制校验 `validity_days` ∈ `(90, 180, 365)`，缺字段返回 **HTTP 400**。 | 用户拿到的密钥永远无效，真实 Key 列表与用量账本永远看不到。 |
| **设备码授权 4 步流**<br>[Sage-2.0@cc834664 | web-store/src/components/device/DeviceAuthView.tsx:L80-L143] | ① `GET /api/store/device?code=...` 丢弃响应；② **`POST /api/store/device/account`**（方法错）；③ `POST /api/store/device/confirm` 传 **`ttl_days`**（字段错）；④ `POST /api/store/device/deny` 吞错；候选账户硬编码为 `DEVICE_CANDIDATE_ACCOUNTS` [Sage-2.0@cc834664 | web-store/src/lib/runtime-console-data.ts:L391-L416]。 | 后端 `/api/store/device/account` 仅支持 `GET`（返回 **405**）；`confirm` 要求 `validity_days`（返回 **400**）。 | 真实 CLI/MCP 设备授权在网页端无法完成。 |
| **交付物下载路径错配**<br>[Sage-2.0@cc834664 | web-store/src/lib/runtime-console-data.ts:L288-L298] | 硬编码 `/api/store/runs/R2026121801/deliverables/dlv-01`、`dlv-02`。 | [Sage-2.0@cc834664 | backend/urls.py:L34-L34] 真实下载路由为 **`/api/store/downloads/<str:number>/<str:name>`**（[Sage-2.0@cc834664 | backend/store_web.py:L424-L424]）。 | 点击交付物下载必得 **404**。 |
| **Console 总览与运行列表**<br>[Sage-2.0@cc834664 | web-store/src/components/console/ConsoleOverviewAndRunsView.tsx:L35-L46] | `GET /api/store/runs?view=...&offset=0` **完全丢弃响应**；仅拉取 `/api/store/funding`，运行记录/席位摘要仍来自本地演示数据。 | 真实任务状态、验收窗口与运行列表不回显。 |
| **试用沙箱与需求登记**<br>[Sage-2.0@cc834664 | web-store/src/components/trial-remote/TrialSandboxView.tsx:L79-L140]<br>[Sage-2.0@cc834664 | web-store/src/components/catalog/CapabilityDetailView.tsx:L158-L168] | `TrialSandboxView` 探测 `/api/store/v1/trials/synthetic` 后仅切换徽章，数据仍渲染硬编码 `SYNTHETIC_TRIAL_SAMPLES`；两处 `handleDemandSignup` / `DemandSignupCard` 均在 `catch` 中置 `submitted=true`。 | 失败/未鉴权的登记请求向用户谎报成功。 |
| **网页运行向导与远程调度**<br>[Sage-2.0@cc834664 | web-store/src/components/trial-remote/WebRunWizardView.tsx:L201-L212]<br>[Sage-2.0@cc834664 | web-store/src/components/trial-remote/WebRunWizardView.tsx:L240-L364]<br>[Sage-2.0@cc834664 | web-store/src/components/trial-remote/RemoteDispatchView.tsx:L29-L67] | ① 文件上传用裸 `fetch('/api/store/files')` **未携带 `X-CSRFToken` 与 `X-Billing-Account`**（Django CSRF 必拦截为 403）且吞错；② 报价/确认/停止/验收/补材料/重试全在 `catch` 回退伪造 `Q20261218A1`、`R2026121802`、`stopped + reconciliation_pending`；③ `RemoteDispatchView.handleRefreshStatus` 丢弃 `/api/store/runs` 响应。 | 核心运行闭环在生产中无法真实驱动状态机。 |
| **AccessPlan 签发与离线信封**<br>[Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L138-L157]<br>[Sage-2.0@cc834664 | web-store/src/stores/useGovernanceCenterStore.ts:L122-L162] | 点击签发前先在前端本地生成伪造 `AP-20261218-XXXX` 与固定 `payload_sha256`（`9a0364b9...`），然后发 `POST /api/store/v1/access-plans` 并**丢弃响应/吞掉 422 等错误**。 | 真实后端签名/校验失败时前端仍弹出“已签发”假短码与伪造 SHA-256 信封。 |
| **退出/卸载工单永不调后端**<br>[Sage-2.0@cc834664 | web-store/src/components/governance/ExitImpactView.tsx:L315-L326]<br>[Sage-2.0@cc834664 | web-store/src/stores/useGovernanceCenterStore.ts:L275-L280] | `ExitImpactView` 调用 `submitExitOrder(activeExitRecord.sharedLocks)` 和 `verifyPendingExitOrder()` 时**未传 `fetchImpl`**，直接命中 store 的 `if (!fetchImpl)` 本地合成兜底，生成假 `EX-20261218-...`；`exit/preview` 响应也被丢弃。 | 退出工单在生产环境 100% 为本地假提交，后端账本零记录。 |
| **版本升级视图**<br>[Sage-2.0@cc834664 | web-store/src/components/governance/VersionUpdateView.tsx:L93-L107] | `POST /api/store/v1/governance/versions/switch` 失败被 `catch` 吞掉并照常调用 `recordCompatibleSwitch`。 | 切换失败时 UI 仍显示“已切换至新版本”。 |

### 1.3 前后端校验器与脱敏规则漂移 + 文档路径过期

- **`scope-validator.ts` 缺失 4 项后端校验**（对比 [Sage-2.0@cc834664 | web-store/src/lib/scope-validator.ts:L43-L258] 与 [Sage-2.0@cc834664 | backend/store_operating_scope.py:L50-L398]）:
  1. **ISO-3166 alpha-2 集合校验缺失**：后端校验 `item not in ISO_3166_ALPHA2_MARKETS`（L50-72, L205），前端仅测 `/^[A-Z]{2}$/`（L44）。
  2. **敏感令牌检查 `_check_no_sensitive_token` 缺失**：后端在 `brand`/`product`/`campaign` 三维拦截 `sk-`/`AKIA`/`ghp_`/`Bearer`（L88-95, L138-144, L171, L293, L439），前端完全无此校验。
  3. **真实日历合法性校验缺失**：后端用 `date.fromisoformat()` 拦截 `2026-02-31`（L319-326），前端仅测正则 `/^\d{4}-\d{2}-\d{2}$/`（L249-250）。
  4. **跨度上限 `MAX_DATE_SPAN_DAYS = 732` 缺失**：后端拒绝超过 732 天的 `date_range`（L80, L392-397），前端未校验。
- **`00-MASTER-PLAN.md` 路径过期**: [Sage-2.0@cc834664 | docs/store-refactor/00-MASTER-PLAN.md:L25-L25] 引用不存在的 `web-store/src/lib/operating-scope.ts`，实际文件为 `web-store/src/lib/scope-validator.ts`。
- **前后端脱敏规则严重不对称**: [Sage-2.0@cc834664 | web-store/src/lib/sanitization.ts:L41-L81] 仅包含 6 条粗粒度 PII/凭据正则（ASIN/Key/Email/Phone/Tax/Path），而后端 [Sage-2.0@cc834664 | backend/store_v2_serializers.py:L38-L72] 维护了完整的 **24 条 `D04_05_SELLER_SANITIZATION_RULES`**（缺口接口 [Sage-2.0@cc834664 | backend/store_v2_gaps.py:L84-L127] 也比前端多了 `FORBIDDEN_PROVENANCE_TERM`）。

### 1.4 卖家文案清晰度、硬编码英文与绕过 `D04-05` 的内部术语泄漏

- **中文视图中的硬编码英文残片**:
  - [Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L479-L479]：`of`；L645/L653：`aria-label="Per-run cap"` / `"Monthly budget"`；L681：按钮文本写死 `Cancel`。
  - [Sage-2.0@cc834664 | web-store/src/components/device/DeviceAuthView.tsx:L286-L286]：`Active Keys:`。
  - [Sage-2.0@cc834664 | web-store/src/components/governance/VersionUpdateView.tsx:L177-L177]：`Plan: {rec.activePlanCode}`。
  - [Sage-2.0@cc834664 | web-store/src/components/trial-remote/WebRunWizardView.tsx:L681-L681]：`≤ 21 MB · 72h · 0 credit quote`。
- **绕过 `D04-05` 正则的内部架构黑话直接暴露给卖家**:
  - `web-store/src/locales/discover.messages.ts` L8/L39/L56/L71/L72/L87/L122/L123 大量使用 **「波 1」「波 2 显式缺口」「0 伪购买按钮」** 等内部交付波次术语。
  - `web-store/src/locales/trial-remote.messages.ts` L42/L60/L69/L75 直接向卖家展示英文枚举 **`standalone · 独立远程留存`**。
  - `web-store/src/locales/governance.messages.ts` L12/L13/L108 暴露 **「波 2 待供给缺口资产类别（零伪可用绿灯）」「波 2 三条版本冻结」**。
  - [Sage-2.0@cc834664 | web-store/src/components/trial-remote/TrialSandboxView.tsx:L498-L498]、[Sage-2.0@cc834664 | web-store/src/components/catalog/CapabilityDetailView.tsx:L243-L243]、[Sage-2.0@cc834664 | web-store/src/components/governance/GovernanceFilterShell.tsx:L251-L251] 硬编码「波 2 规格 / 波 2 缺口 / 波 2 待供给缺口」。
  - （另有 `src/locales` 多处 `AccessPlan`、`L0–L1` 等术语绕过后端 24 条正则，因为它们未列入 `RULE-*` 词表。）

---

## 2. 内部评审台 `/internal/store-official/` 与公私物理隔离

- **后端强保障（整体扎实）**:
  - [Sage-2.0@cc834664 | backend/store_internal_official.py:L118-L126] `_require_staff` 强校验 `is_authenticated_staff`（非 staff 一律 `403 STAFF_PERMISSION_REQUIRED`），所有响应带 `Cache-Control: private, no-store`、`X-Robots-Tag: noindex, nofollow, noarchive`、`Vary: Cookie` [Sage-2.0@cc834664 | backend/store_internal_official.py:L91-L95]。
  - 核验与终裁均在 `transaction.atomic()` + `select_for_update()` 行锁下执行，强校验三权分离（制作人 `submitted_by` ≠ 独立验收人 `verified_by` ≠ 签发人 `decided_by`，冲突返回 `409 SEPARATION_OF_DUTIES_VIOLATION`）[Sage-2.0@cc834664 | backend/store_internal_official.py:L487-L511]、[Sage-2.0@cc834664 | backend/store_internal_official.py:L668-L700]、[Sage-2.0@cc834664 | backend/store_internal_official.py:L769-L776]。
  - 五道准入硬门未全过时禁发上架（`422 ADMISSION_GATE_INCOMPLETE`）[Sage-2.0@cc834664 | backend/store_internal_official.py:L759-L767]，并在签发时复扫卖家公开投影与占位价锁（`409 GATE_PRICING_PLACEHOLDER_BLOCKED`）[Sage-2.0@cc834664 | backend/store_internal_official.py:L779-L800]。
  - 兜底路由 `internal_official_fallback` 对非 staff 探测统一 403，不泄露路由是否存在 [Sage-2.0@cc834664 | backend/store_internal_official.py:L836-L841]。
- **前端缺陷**:
  - [Sage-2.0@cc834664 | web-store/src-internal/components/OfficialReviewDesk.tsx:L25-L41] 内置 `DEMO_STAFF_ACTORS`（`staff_producer_lin` / `staff_verifier_chen` / `staff_publisher_zhou`）并允许在离线/接口失败时回退到本地模拟状态机；[Sage-2.0@cc834664 | web-store/src-internal/components/OfficialReviewDesk.tsx:L158-L170]、[Sage-2.0@cc834664 | web-store/src-internal/components/OfficialReviewDesk.tsx:L212-L234] 的 `verify` / `decide` 在 `catch {}` 吞错后**直接更新本地 UI 为已验收/已签发**！虽然真正后端仍被 `is_staff` + SoD 守住，但在内部评审操作中极易误导评审员以为操作已落库。
- **公私物理隔离与 SourceMap 检查**:
  - [Sage-2.0@cc834664 | web-store/scripts/build-internal.mjs:L123-L138] 将内部评审台独立构建至 `out-internal/`（`basePath: '/internal/store-official'`），并在 [Sage-2.0@cc834664 | web-store/scripts/build-internal.mjs:L249-L267] 与 [Sage-2.0@cc834664 | build.py:L254-L300] 扫描公开产物禁止包含 `store-official`、`StoreOfficial`、`/api/store/internal`、`BlueprintInspector`。
  - **缺失 `.map` SourceMap 阻断**：`build.py` 与 `build-internal.mjs` 均未断言 `dist/store/`、`dist/internal/store-official/` 中零 `.map` 文件，也未在 `next.config.ts` 显式锁定 `productionBrowserSourceMaps: false`（虽 Next.js 默认关闭，但缺乏显式门禁防回归）[Sage-2.0@cc834664 | web-store/next.config.ts:L9-L20]。

---

## 3. Django 5.2 商业账务、治理后端与数据库迁移健壮性

### 3.1 商业目录、开关死锁与支付回调缺陷

- **`purchase-2026-12` 12 档目录**: `backend/commerce/fixtures/billing_products_2026_12.json` 确含 **12 条** `terms_version: "purchase-2026-12"` 记录；但未合入的 `origin/fix/credits-min-30`（`da872d7`）提示主干尚未包含网页手动加购 30 元最低门槛。
- **【P0】硬编码 `False` 开关吞掉部署层环境变量**:
  - [Sage-2.0@cc834664 | backend/settings.py:L244-L245]：`STORE_SUPPLY_ACTIVATION_ENABLED` 正常读取 `SAGE_STORE_SUPPLY_ACTIVATION_ENABLED`，紧邻的 **`STORE_WORKFLOW_LIVE_CHARGE_ENABLED = False` 却硬编码忽略了环境变量**，而 [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store.yaml:L16-L16] 和 [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store-standalone.yaml:L57-L57] 都已透传 `SAGE_STORE_WORKFLOW_LIVE_CHARGE_ENABLED`！
  - [Sage-2.0@cc834664 | backend/settings.py:L199-L199]：`BILLING_RENEWAL_CHARGING_ENABLED = False` 无 env / `billing_sales.json` 注入通道。
  - [Sage-2.0@cc834664 | backend/settings.py:L306-L313]：`load_billing_sales('/run/secrets/billing_sales.json')` 执行在 L306-308，**`BILLING_SEAT_PURCHASE_ENABLED = False` 硬编码在 L313 之后**，即使配置文件后续扩展该键也会被覆盖。
- **【P0】微信回调幂等重放 `paid_at` 不一致触发 HTTP 500 `RECEIPT_CONFLICT`**:
  - [Sage-2.0@cc834664 | backend/commerce/billing.py:L1602-L1608] 仅对 `channel != 'alipay'` 跳过 `existing.paid_at != paid_at` 校验；当微信查询与异步通知对同一 `transaction_id` 返回秒级/时区格式微差的时间戳时，抛出 `ValueError("RECEIPT_CONFLICT")`，并在 [Sage-2.0@cc834664 | backend/payments.py:L688-L693] 被宽泛 `except Exception:` 捕获返回 **HTTP 500 `PAYMENT_CALLBACK_FAILED`**，导致微信无限重试告警。
- **【P1】支付回调与对账 0 秒时钟偏移容忍**:
  - 以下 **4 处**均严格要求 `paid_at <= timezone.now()` 且零宽限，只要支付渠道时钟比宿主机快 1 秒就会拒绝入账：
    - [Sage-2.0@cc834664 | backend/payments.py:L579-L580]（`_wechat_query_result`）
    - [Sage-2.0@cc834664 | backend/payments.py:L679-L680]（`wechat_native_webhook`）
    - [Sage-2.0@cc834664 | backend/payments.py:L1000-L1001]（`alipay_notification_fact`）
    - [Sage-2.0@cc834664 | backend/payments.py:L1190-L1191]（`_reconcile_alipay_payment`）
- **【P1】生产支付宝回调硬编码 `sandbox-callback:` 事件前缀**:
  - [Sage-2.0@cc834664 | backend/payments.py:L1044-L1045] 无论 `ENVIRONMENT` 是否为 `production`，统一写入 `'sandbox-callback:' + fact['evidence_hash']`，严重污染生产审计流水与告警筛选。（类似地，`submit_alipay_refund` L1350、`_reconcile_alipay_payment` L1156/L1220 也沿用 `sandbox-*` 前缀。）
- **订单超时自动关单与 Credits 账本行锁（核验结论：账本行锁扎实）**:
  - Credits 预留、结算、释放、过期退回、发放与回执入账全部在 `@transaction.atomic` 下首先调用 `_lock_account(account)`（`BillingAccount.objects.select_for_update()`）[Sage-2.0@cc834664 | backend/commerce/billing.py:L77-L78]，并锁定 `Reservation` / `Order` 行 [Sage-2.0@cc834664 | backend/commerce/billing.py:L1268-L1296]、[Sage-2.0@cc834664 | backend/commerce/billing.py:L1502-L1580]；具备 `INSUFFICIENT_CREDITS`（L1284/L1333）、`OVER_RESERVATION`（L1515）、`LEDGER_INCONSISTENT`（L1523）防透支校验。
  - 超时未支付关单函数 `expire_unpaid_order` 存在 [Sage-2.0@cc834664 | backend/commerce/billing.py:L482-L492]，仅针对“未派发且无收款事实”订单，需依赖外部/管理命令或用户发起动作触发（无独立后台常驻定时清理器在 `compose.yaml` 中自动轮询）。

### 3.2 三轨鉴权、租户隔离、AccessPlan 依赖与 Ed25519 密钥风险

- **三轨鉴权与租户隔离（整体扎实）**:
  - Web 轨：`Session + CSRF + X-Billing-Account`，[Sage-2.0@cc834664 | backend/store_v2_trial_remote.py:L84-L120] `resolve_tenant_member` 对写操作强制要求 `X-Billing-Account`，并与 `session['active_account_id']` 不一致时返回 `409 ACCOUNT_CHANGED`。
  - 桌面 Bearer 轨：[Sage-2.0@cc834664 | backend/desktop_auth.py:L102-L143] 基于 `DesktopTokenRevocation` 支持按 `jti` 精确撤销与按 `subject` 单调递增截断时间撤销；[Sage-2.0@cc834664 | backend/desktop_billing.py:L25-L61] `resolve_account_context` 对缺头/非法 UUID/非归属账户 fail-closed 返回 `400 ACCOUNT_CONTEXT_REQUIRED` 或 `403 ACCOUNT_MISMATCH`。
  - 远程 MCP / API Key 轨：`sk-sage-` 仅存 SHA-256 hash [Sage-2.0@cc834664 | backend/store_keys.py:L211-L227]。
- **【P1】`store_v2_access.py` `_visit()` 静默跳过 `explicit_gap` 必选依赖**:
  - [Sage-2.0@cc834664 | backend/store_v2_access.py:L197-L208] 在展开 `reg['dependencies']['all']` 时，如果某个**必选依赖**是 `static_supply_state == 'explicit_gap'` 且不在 `published_cands` 中，代码会**静默跳过它**而非拒绝签发或显式标记缺失依赖，可能签发一份表面完整但缺少必选依赖的 `AccessPlan`。
- **【P0】`store_v2_wave2_bundles.py` 生产缺私钥即运行时崩溃 / 开发测试随机漂移**:
  - [Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L127-L147]：生产环境读取 `SAGE_STORE_SAGEPACK_PRIVATE_KEY_PEM` 或 `SAGE_STORE_SAGEPACK_PRIVATE_KEY_FILE`，若均未配置则在**请求运行时**抛出 `RuntimeError('SAGEPACK_SIGNING_KEY_UNCONFIGURED')`；而 `compose.store.yaml` [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store.yaml:L13-L37] 与 `compose.store-standalone.yaml` [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store-standalone.yaml:L25-L71] **均未注入这两个变量或 secret 文件**！开发/测试环境则生成进程内随机临时密钥，跨进程重启公钥会漂移。

### 3.3 数据库迁移序列与 PG16 / 文件库 SQLite 对等性

- 迁移序列完整线性：
  - `backend`: `0001..0026`（共 26 个，最新 `0026_w2_revocation_and_voc_file.py`）
  - `backend.desktop_governance`: `0001..0002`（共 2 个，最新 `0002_ud04_capability_ledger.py`）
  - `backend.commerce`: `0001..0035`（共 35 个，最新 `0035_protect_enterprise_change_history.py`）
- [Sage-2.0@cc834664 | backend/settings.py:L63-L77]（`36b4644`）已将本地测试库切至文件型 SQLite（`tmp/sage-local-test.sqlite3`，WAL + `timeout=30` + `transaction_mode='IMMEDIATE'`），解决了 `LiveServerTestCase` 多线程并发 `sqlite3.InterfaceError`；但 SQLite 的锁粒度（库级写锁）与 `select_for_update()` 语义仍不同于生产 PostgreSQL 16，行锁并发与部分唯一约束仍需 PG16 专项脚本验真。

---

## 4. Docker 生产部署、Nginx 网关与 `egress` 出站沙箱自洽性

- **【P1】出站域名白名单与后端 HTTPS 目标核查**:
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.egress.yaml:L38-L40] 默认 `SAGE_EGRESS_ALLOW` 仅含 `auth.sagegogo.com`, `ses.tencentcloudapi.com`, `captcha.tencentcloudapi.com`, `sms.tencentcloudapi.com`, `openapi.alipay.com`, `api.mch.weixin.qq.com`，通过 `${SAGE_STORE_EGRESS_HOSTS:-}` 扩展。
  - `api.deepseek.com`（[Sage-2.0@cc834664 | backend/settings.py:L267-L270]）与 `ca.luteos.com`（内容审核 MCP）未进默认白名单，完全依赖部署环境显式填写 `SAGE_STORE_EGRESS_HOSTS`。
  - **关键缺口**：客户自定义 `ConnectorConnection.revocation_endpoint`（[Sage-2.0@cc834664 | backend/desktop_governance/api.py:L485-L485]）为动态外部 HTTPS 域名，在严格白名单 `egress_proxy.py` 下**必然被 `403 Forbidden` 拒绝**（且无清晰的策略说明/降级提示）。
  - **直连旁路死胡同**：当 `billing_sales.json` 将 `alipay_egress_proxy` 或 `wechat_egress_proxy` 设为 `false` 时，[Sage-2.0@cc834664 | backend/payments.py:L1118-L1121] 与 [Sage-2.0@cc834664 | backend/wechat.py:L198-L201] 会同时设置 `trust_env=False` 和 `proxies={}`，试图绕过代理直连公网；但在 `internal: true` 的无外网 Docker 容器中直连必然失败，造成配置误导。
- **【P0】明文环境变量传递密钥（违背自身安全注释）**:
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store.yaml:L5-L7] 注释明确要求 `SAGE_STORE_SENTIMENT_LLM_API_KEY` 仅放 `auth_credentials.json`（“never here”），但第 22 行仍直接透传明文环境变量 [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store.yaml:L22-L22]。
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store-standalone.yaml:L47-L47] 与 [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store-standalone.yaml:L62-L63] 同样以明文环境变量传入 `SAGE_OIDC_CLIENT_SECRET`、`SAGE_STORE_SENTIMENT_ENGINE_KEY`、`SAGE_STORE_SENTIMENT_LLM_API_KEY`。
- **【P1】Nginx 网关、缓存头、超时分裂与日志脱敏不一致**:
  - **`/releases` 缺 `Cache-Control: no-cache`**：[Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L227-L232] 未对 `/releases`（302）及 `/releases/latest-mac.json` 设置 `Cache-Control: no-cache`，与 [Sage-2.0@cc834664 | README.md:L48-L48] 文档声明直接冲突；且 `location /releases/` 默认无显式 `no-cache` 策略可能让 CDN/代理缓存旧版更新清单。
  - **超时参数分裂**：[Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L97-L98] `proxy_read_timeout`/`proxy_send_timeout` 为 **`35s`**，而 [Sage-2.0@cc834664 | drafts/restricted-deploy/store-nginx.conf:L69-L70] 与 [Sage-2.0@cc834664 | drafts/restricted-deploy/store.sagegogo.com.conf:L60-L61] 为 **`65s`**；且三者均未显式配置 `proxy_buffering`。
  - **`store.sagegogo.com` 四路径 `301` 限制**：[Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L133-L172] 仅放行 `= /mcp/v1`、`/oauth/device`、`/oauth/token`、`/install/market.md`，其余（含 `/.well-known/*`、`/mcp/v1/` 尾斜杠）一律 **301** 跳转至 `sagegogo.com`，且**未处理 `OPTIONS` CORS 预检**。
  - **【P1】宿主机 Nginx 访问日志未脱敏**：容器内 `docker-nginx.conf:41` 与 `store-nginx.conf:36` 均采用 `sage_no_query` 剔除查询串，并配 [Sage-2.0@cc834664 | drafts/restricted-deploy/sage-nginx-entrypoint.sh:L18-L96] FIFO 过滤错误日志；但宿主机 [Sage-2.0@cc834664 | drafts/restricted-deploy/store.sagegogo.com.conf:L31-L31] 直接使用 Nginx 默认 `access_log`（含完整 `$request_uri` 查询参数），存在 OAuth `code`/`state` 或 token 落盘风险。
  - **Basic Auth 与公私保护**: `docker-nginx.conf:108-169` 已对 `/sales/`、`/api/store/internal*`、`/internal/store-official/`、`/internal/app-crowdtest/` 施加 Basic Auth 与 `X-Robots-Tag`。`/releases/` alias 走静态文件服务支持 HTTP `Range` (`206 Partial Content`)。

---

## 5. `scripts/gate.sh` 与自动化测试真实覆盖盲区

- **CI 流水线实态**:
  - [Sage-2.0@cc834664 | .github/workflows/gate.yml:L71-L78]：PR 跑 `scripts/gate.sh quick`，`main` push 跑 `scripts/gate.sh full`。
  - [Sage-2.0@cc834664 | scripts/gate.sh:L107-L109] 明确把 Docker/镜像/浏览器/PostgreSQL/发布验收脚本排除在 CI 之外（如 `tests/store-v2-e2e.cjs`、`tests/store-ui.cjs`、`tests/store-keys-ui.cjs`、`tests/postgres-audit.cjs`、`tests/docker-audit.py`、`tests/release-audit.cjs` 等）。
  - [Sage-2.0@cc834664 | web-store/package.json:L6-L14] 仅注册了 `verify:m1` 与 `verify:m2`；仓库已存在的 `web-store/scripts/verify-m3-build.mjs` **未被 `package.json` 也不被 `gate.sh:135-136` 调用**！
- **为什么 `STATIC-MOCK`、`400/405/422` 错配和硬编码 `False` 能全绿通过 CI？**
  1. **`web-store` 单测仅测纯逻辑与离线 mock**：从未对着真实 Django 服务跑 Playwright 端到端链路，因此 `ttl_days` vs `validity_days`（400）、`POST /api/store/device/account`（405）、`/deliverables/dlv-01`（404）以及 `catch {}` 吞错伪成功完全不会被触发。
  2. **没有“API 请求/响应 schema 契约联检”**：前后端各自单测，`store_keys.py` 测的是正确字段 `validity_days`，前端 `useRuntimeConsoleStore.ts` 测的是内存数组状态变更，二者之间零契约对撞。
  3. **没有“环境变量 ↔ `settings.py` 对齐检查”**：没有任何门禁检查 `compose.store.yaml` 透传的 `SAGE_*` 变量是否真的在 `settings.py` 中被读取，导致 `STORE_WORKFLOW_LIVE_CHARGE_ENABLED = False` 静默失效仍绿灯。
  4. **没有 SourceMap / 卖家黑话（如“波 2”、“standalone”）及 `index-en.html` 中文字残留扫描**：`tests/bilingual-content-audit.cjs` 与 `D04-05` 正则未覆盖上述碎片与机械替换破损词。

---

## 6. 本仓专属独立建议清单（Sage-2.0 Only：`STORE-01..STORE-24`）

> 全部条目均为 **`Sage-2.0` 单仓今天即可独立开发并合入上线**的修复项，按优先级 `P0 → P1 → P2` 与领域归类。

### P0（阻断真实可用 / 生产崩溃 / 安全与数据真实性）

1. **`STORE-01` [`web_and_store_ui`] 打通 API Key 全生命周期真实接口并移除假密钥生成**
   - 修改 `useRuntimeConsoleStore.ts:481-544` 与 `ConsoleUsageAndKeysView.tsx:95-107,202-235`：`create` 改为 `POST /api/store/keys` 并传 **`validity_days`**，仅展示后端返回的真实一次性 `sk-sage-...`；`rotate`/`revoke` 调真实后端端点；`GET /api/store/keys` 与 `GET /api/store/usage` 解析并渲染真实响应。失败时显式报错，移除静默 `catch {}`。
2. **`STORE-02` [`web_and_store_ui`] 修复设备码授权 `DeviceAuthView` 方法与字段错配并接入真实状态机**
   - 修改 `DeviceAuthView.tsx:80-143`：`/api/store/device/account` 改为 `GET`（替代错误的 `POST`）；`confirm` 传 `validity_days`（替代 `ttl_days`）；移除硬编码 `DEVICE_CANDIDATE_ACCOUNTS` 作为生产数据源，失败时停止推进 4 步流并展示真实错误码。
3. **`STORE-03` [`web_and_store_ui`] 移除核心写流 `catch {}` 假成功回退与未鉴权裸上传**
   - 覆盖 `WebRunWizardView.tsx:201-212,240-364`（上传改走带 `X-CSRFToken` 与 `X-Billing-Account` 的封装）、`RemoteDispatchView.tsx:29-67`、`AccessPlanView.tsx:138-157`（后端 `POST /api/store/v1/access-plans` 成功后再展示短码/信封，禁本地伪造 `AP-20261218-XXXX` 与硬编码 SHA-256）、`ExitImpactView.tsx:315-326`（必须传入真实 `fetchImpl`）、`VersionUpdateView.tsx:93-107`、`TrialSandboxView.tsx:129-140`、`CapabilityDetailView.tsx:158-168`、`OfficialReviewDesk.tsx:158-170,212-234`。仅在显式 `?demo=1` 沙箱模式下允许合成预览。
4. **`STORE-04` [`web_and_store_ui`] 修正交付物下载 URL 匹配真实路由**
   - 将 `runtime-console-data.ts:288,297` 及前端拼接逻辑对齐 `backend/urls.py:34` 的 `/api/store/downloads/<number>/<name>`，消除点击下载必 404 问题。
5. **`STORE-05` [`django_commerce_governance`] 修复 `settings.py` 硬编码 `False` 吞掉部署开关**
   - `backend/settings.py:245` 改为读取 `os.environ.get('SAGE_STORE_WORKFLOW_LIVE_CHARGE_ENABLED') == '1'`；明确 `BILLING_RENEWAL_CHARGING_ENABLED`（L199）与 `BILLING_SEAT_PURCHASE_ENABLED`（L313）的 `billing_sales.json` 加载顺序，避免覆盖。
6. **`STORE-06` [`django_commerce_governance`] 修复微信回调重放 `paid_at` 微差导致的 HTTP 500 `RECEIPT_CONFLICT`**
   - 在 `backend/commerce/billing.py:1605-1607` 对同 `order_id/amount_minor/currency` 的 `wechat` 幂等重放沿用首次已入账 `paid_at`（与 `alipay` 策略一致），消除重复回调触发 500 无限重试。
7. **`STORE-07` [`docker_nginx_egress_ci`] 修复 `compose.store*.yaml` 明文密钥环境变量与 `.sagepack` 签名私钥缺失**
   - 移除 `compose.store.yaml:22` 与 `compose.store-standalone.yaml:47,62-63` 的明文密钥环境变量，统一收敛至 `/run/secrets/auth_credentials.json`（只读 `0400`）；注入 `SAGE_STORE_SAGEPACK_PRIVATE_KEY_FILE` secret 挂载，避免生产首次导出波 2 知识包时抛出 `SAGEPACK_SIGNING_KEY_UNCONFIGURED`。

### P1（体验严重破损 / 安全加固 / 契约一致性 / 网关可靠）

8. **`STORE-08` [`web_and_store_ui`] 修复 `index-en.html` 机械替换造成的中英混杂损坏**
   - 审查并重写 `src/localize_en.py` 中对场景 JSON、CSS 属性选择器与文件名的粗暴词替换，确保 `index-en.html` 卖家可见文案零残余中文碎片（如 `存量GMV联营舱`、`经营Opportunities信号` 等）且 CSS `[data-kind=...]` 正常命中。
9. **`STORE-09` [`web_and_store_ui`] 修正 `download*.html` 与 `src/desktop-release.json` 关于 AccessPlan 验签算法的失实描述**
   - 将 `src/desktop-release.json:7-8` 中的 `Store AccessPlan Ed25519 验签挂载` 更正为准确的 **`HMAC-SHA256 签名（与 Ed25519 `.sagepack` 组件包区分）`** 并重跑 `build.py`。
10. **`STORE-10` [`web_and_store_ui`] 对齐 `scope-validator.ts` 缺失的 4 项后端校验**
    - 在 `web-store/src/lib/scope-validator.ts` 补齐 ISO-3166 alpha-2 集合校验、敏感令牌正则拦截、`date.fromisoformat` 真实日历校验与 `MAX_DATE_SPAN_DAYS = 732`。
11. **`STORE-11` [`web_and_store_ui`] 对齐前端 `sanitization.ts` 与后端 24 条 `D04-05` 脱敏规则**
    - 从权威规则集自动生成/同步 `web-store/src/lib/sanitization.ts`，补全 `FORBIDDEN_PROVENANCE_TERM` 及剩余 18 条规则，确保缺口表单在提交前即可准确提示。
12. **`STORE-12` [`web_and_store_ui`] 清除卖家可见 UI 中的硬编码英文与绕过 `D04-05` 的内部术语**
    - 替换 `ConsoleUsageAndKeysView.tsx`（`Cancel`/`of`/英文 `aria-label`）、`DeviceAuthView.tsx`（`Active Keys:`）、`VersionUpdateView.tsx`（`Plan:`）、`WebRunWizardView.tsx` 中的硬编码英文；清理 `discover.messages.ts` / `trial-remote.messages.ts` / `governance.messages.ts` 与组件中的「波 1 / 波 2 缺口」「`standalone`」「0 伪购买按钮」等内部黑话。
13. **`STORE-13` [`django_commerce_governance`] 为 4 处支付时间校验增加合理时钟偏移容忍（如 ±300s）**
    - 修复 `payments.py:579,679,1000,1190` 的零容忍 `<= timezone.now()` 判定，改为允许有界 NTP 时钟偏差窗口，防止因渠道服务器快 1–2 秒拒收真实收款。
14. **`STORE-14` [`django_commerce_governance`] 修正生产支付宝回调/对账/退款的 `sandbox-*` 事件前缀**
    - 将 `payments.py:1044,1156,1220,1350` 按 `settings.ENVIRONMENT` 区分 `live-*` 与 `sandbox-*`，保证生产审计可信。
15. **`STORE-15` [`django_commerce_governance`] 修复 `store_v2_access.py` `_visit()` 静默跳过 `explicit_gap` 必选依赖**
    - 在 `store_v2_access.py:197-208` 当必选依赖为 `explicit_gap` 且未发布时返回 `422 REQUIRED_DEPENDENCY_UNAVAILABLE`（或显式标注阻塞项），禁止静默剥离必选依赖。
16. **`STORE-16` [`django_commerce_governance`] 评审并合入 `origin/fix/credits-min-30`（`da872d7`）**
    - 主干尚未包含网页手动加购 30 元最低门槛校验（`BELOW_MINIMUM_PURCHASE`），需完成回归评审后决定合入或关闭陈旧分支。
17. **`STORE-17` [`docker_nginx_egress_ci`] 修复 `docker-nginx.conf` `/releases` 缺失 `Cache-Control: no-cache` 并统一超时与 `proxy_buffering`**
    - 为 `docker-nginx.conf:227-232` 的 `location = /releases` 与 `/releases/latest-mac.json` 显式添加 `Cache-Control: no-cache`（与 `README.md:48` 对齐）；统一 `docker-nginx.conf`（35s）与 `store-nginx.conf` / `store.sagegogo.com.conf`（65s）读写超时，并显式声明 `proxy_buffering`。
18. **`STORE-18` [`docker_nginx_egress_ci`] 修复宿主机 `store.sagegogo.com.conf` 访问日志脱敏与 4 路径 CORS/尾斜杠行为**
    - `store.sagegogo.com.conf:31` 改为使用 `sage_no_query`（剔除查询串），防 OAuth 参数泄露；评估并明确 `nginx-sagegogo.conf:133-172` 对 `OPTIONS` CORS 预检、`/.well-known/*` 和 `/mcp/v1/` 的显式处理，避免误 301。
19. **`STORE-19` [`docker_nginx_egress_ci`] 显式处理 `egress` 动态撤销端点与直连旁路死胡同**
    - 在 `desktop_governance/api.py` 与运维文档中明确客户 `revocation_endpoint` 受 `SAGE_EGRESS_ALLOW` 管控（避免静默 403）；当 `*_egress_proxy=false` 且处于 `internal: true` 网络时，在启动检查中报错而非尝试无效的直连旁路（`payments.py:1118-1121`、`wechat.py:198-201`）。
20. **`STORE-20` [`docker_nginx_egress_ci`] 将 `verify:m3`、env↔settings 对齐检查、`.map` 零泄漏断言接入 CI 门禁**
    - 在 `web-store/package.json` 与 `scripts/gate.sh` 接入 `verify-m3-build.mjs`；在 `build.py` 与 `build-internal.mjs` 增加零 `.map` SourceMap 检查（并在 `next.config.ts` 显式配置 `productionBrowserSourceMaps: false`）；新增 `compose*.yaml` `SAGE_*` 环境变量在 `settings.py` 被消费的静态检查，以及 `tests/store-v2-e2e.cjs` 对接真实本地 Django 进程的契约烟雾测试。

### P2（文档一致性 / 可维护性 / 运维体验）

21. **`STORE-21` [`web_and_store_ui`] 将 `pricing.html` / `trial.html` / `checkout.html` 的 `<noscript>` 改为中性文案**
    - 更新 `src/pages/pricing.html:3` 与 `src/pages/trial.html:13` 等处写死的「当前未开放收款 / 真实任务尚未开放」，避免后续开闸后产生矛盾提示。
22. **`STORE-22` [`web_and_store_ui`] 修正 `00-MASTER-PLAN.md` 过期文件路径与 `gate.sh` 过期测试数量注释**
    - 将 `docs/store-refactor/00-MASTER-PLAN.md:25` 的 `operating-scope.ts` 改为 `scope-validator.ts`；将 `scripts/gate.sh:35` 注释从 `47` 更新为动态或实际 `50`。
23. **`STORE-23` [`django_commerce_governance`] 为未支付超时订单补齐定期清理命令/部署调度文档**
    - 现有 `expire_unpaid_order`（`commerce/billing.py:482`）缺乏默认周期性触发器，需补充管理命令与宿主机 cron/timer 部署规范并明确与渠道对账关系。
24. **`STORE-24` [`django_commerce_governance`] 评估 `backend/desktop_auth.py:65` `MIN_DESKTOP_VERSION` 与 `MIN_CONTRACT_EPOCH` 最低兼容策略**
    - 当前仍为 `(0, 2, 11)` 与 `(1, 1)`，随 `v0.3.0 GA` 发布需显式确认是否保留对旧版客户端的兼容窗口。

---

## 附：跨仓接缝备注（仅转交 `audit-holistic`，不计入 `STORE-01..STORE-24`）

- **AccessPlan 签名算法跨仓口径**：`Sage-2.0` 后端 `store_v2_access.py:91-96` 实为 `hmac-sha256`，而 `download*.html` 与部分桌面叙事称为 `Ed25519`；需由 `audit-holistic` 联合 `Sanbao` 与 `Sage-Native-soul` 裁决长期签名算法与验签责任边界。
- **AccessReceipt 回执接缝**：`web-store` 侧 `AccessPlanView.tsx` 依赖宿主异步回执（不能自签）；待 `Sage-2.0` 修复 `STORE-03` 后，仍需在 `audit-holistic` 阶段联调 `Sanbao` 宿主回执闭环。
- **PG16 vs SQLite 并发门禁**：`Sage-2.0` CI 当前仅跑 SQLite；若后续将 PG16 纳入跨仓发布门禁，需统筹 CI runner 成本。
