# Sage 双产品运行时红队审计报告（Round 2 · `R2-product-runtime-redteam`）

- **审计日期**：`2026-12-23`
- **审计轮次**：`R2-product-runtime-redteam`（100% 只读实代码取证，保留 Round 1 两份报告不变）
- **实时 `v0.3.0 GA` 基线**：
  - `Sage-Native-soul`：`2442814d557ea779995cb78580d62234d71e4603`（短 SHA `2442814d`，tag `v0.3.0`，Epoch `1.3`，`docs/contracts/` 相对 `049ea001` 无改动）
  - `Sage-2.0`：`cc834664217a1213f321b779b1667f783db3b1b4`（短 SHA `cc834664`，tag `v0.3.0`，`pinned_soul`: `049ea001141b409ede03a11242c32ca57ab09bc6`）
  - `Sanbao`：`d634ccfde7cdfa5a132ea54b35274d8a20d7a91a`（短 SHA `d634ccfd`，tag `v0.3.0`，`pinned_soul`: `049ea001141b409ede03a11242c32ca57ab09bc6`）
- **问题总数**：**48** 条（**S0: 8** / **S1: 30** / **S2: 10**），与 JSON 严格 1:1 对齐。
- **已核验正面防线（非缺陷）**：`contracts-pin.json` 36/36 SHA-256 一致；`/api/store/internal/official/*` 三角色分离与五道准入门禁在 `select_for_update()` 行锁下严密生效；`GapFeedbackPageView` 已实装幂等锁与真实错误透传；`94` 份 `SKILL.md` 真实物化并按需注入 prompt；双 `node:sqlite` FTS5 RAG 与 `.xlsx` 细胞级原子回写真实可用；`$SAGE_ROOT` 封签失败闭锁与 `D-83` 零遥测外发核验通过。

### 严重度 × 穿透链分布矩阵

| 穿透链 | S0（上线阻断） | S1（假闭环/错配/串账） | S2（卫生/边角/治理） | 合计 |
|---|---:|---:|---:|---:|
| 增量与回归快筛 (`delta`) | 0 | 1 | 1 | 2 |
| 链 1 · 官网/Store 转化与自动更新 (`acquisition_update`) | 1 | 6 | 2 | 9 |
| 链 2 · 身份建档/跨租户/网关/出站 (`auth_gateway_egress`) | 3 | 7 | 1 | 11 |
| 链 3 · 深链/AccessPlan/回执交接 (`store_desktop_handoff`) | 3 | 5 | 0 | 8 |
| 链 4/5.2b · 桌面核心闭环与本机混沌 (`desktop_core_loop`) | 0 | 6 | 1 | 7 |
| 链 5.1/5.2a · 卖家卫生与云端开闸混沌 (`ux_copy_and_golive`) | 1 | 5 | 3 | 9 |
| 反向校准 `Sage-Native-soul` (`soul_reverse_calibration`) | 0 | 0 | 2 | 2 |
| **合计** | **8** | **30** | **10** | **48** |

### Top 10 `S0 → S1 → S2` 运行时断链 / 网关暗桩 / 卖家黑话

| # | ID | 级别 | 核心症状 |
|---:|---|---|---|
| 1 | `RT-001` | **S0** | Store `AccessPlanView` POST 必返 `422` 并吞错拉起硬编码假单 `AP-20261218-XXXX` |
| 2 | `RT-004` | **S0** | Store V2 控制台 API Key **吊销与轮换完全未调用后端**（服务端密钥仍可扣费） |
| 3 | `RT-005` | **S0** | 纯手机号 `D-69` 桌面端首次登录必然 `403`（非标准 `phone_verified` 且缺 `+` 归一化） |
| 4 | `RT-006` | **S0** | `store.sagegogo.com` 四路径白名单 + `301` 破坏 CORS 预检、`/.well-known/*` 与 `/mcp/v1/` |
| 5 | `RT-007` | **S0** | `compose.egress.yaml` 默认缺失 `api.deepseek.com`、`ca.luteos.com` 与客户 `revocation_endpoint` |
| 6 | `RT-008` | **S0** | `settings.py` 硬编码 3 个商业化总闸为 `False`，覆盖 compose 环境变量 |
| 7 | `RT-003` | **S0** | `explicit_gap` 强依赖被静默跳过，且 `.sagepack` Ed25519 私钥缺失致生产崩溃/哈希漂移 |
| 8 | `RT-002` | **S0** | `workflow-detail-drawer.tsx` 生成旧格式 `sage://workflows/<slug>` 被主进程拦截 |
| 9 | `RT-016` | **S1** | `billing-account-state.v1.json` 无主体绑定且登出不清，切号引发跨账号余额/账户串账 |
| 10 | `RT-044` | **S2** | 卖家界面大量泄漏 `explicit_gap`/`partial_blocked`/`HMAC-SHA256`/`PKCE`/`WO-108`/`波 2` 等术语（绕过 24 条 D04-05 正则） |

---

## ① 最新增量提交与回归快筛表

| 仓库 / 范围 | 变更规模 | 核心内容 | 红队回归风险结论 |
|---|---|---|---|
| `Sage-Native-soul` `0eb423dd..2442814d` | 3 files, `+53/-30` | `2442814` 封存 8/8 `VERIFIED-GA` 宪法清单与路线图锚点 | `docs/contracts/` 零改动（相对 `049ea001` 为空 diff），仅文档治理增量 |
| `Sage-2.0` `1766fbd5..cc834664` | 5 files, `+47/-22` | `39de231` 切至 `0.3.0 GA`（425 MB, `f00df929...`）；`cc83466` 记录公开验真审计 | HTML 中 `0` 处过期 `0.2.11`/`a930f3b4`，`0` 处未替换 `{{TOKEN}}`；但下载页仍留 `Ed25519` 误导文案（`RT-034`） |
| `Sanbao` `aa53fb8d..d634ccfd` | 33 files, `+1552/-176` | `90dcf071` 解封素材并升版 `0.3.0`；`d634ccfd` 写入公证证据与 ADR-0707 | **S1**：矩阵验收用 `--use-mock-keychain` 且 `allCriteriaVerified: false`（`RT-009`）；**S2**：`desktop-live-check.mjs` 基线白名单 1→5、首存语言退回 `zh`、超时加倍至 30s（`RT-039`） |
| `Sanbao` `6193a993..d634ccfd` | 54 files, `+2098/-206` | 累计 V2 壳层、打包脚本与验收测试对齐 | 未新增 `.skip`/`.only`/`xit`/`xdescribe` 测试 |
| 三仓 `contracts-pin.json` | 36/36 条目 | `pin_format: sage-contracts-pin-v1.1`, `contract_epoch: 1.3`, `soul_pin_sha256: 71f2bad9...` | **PASS**（0 缺失、0 SHA-256 失配、0 跨仓差异；但缺失 6 份真实物理运行时契约，见 `RT-047`） |

---

## ② 双产品运行时真态评级矩阵（`REAL-E2E` / `HALF-WIRED` / `STATIC-MOCK` / `EXPLICIT-GATED`）

| 产品 | 功能面 | 评级 | 代码锚点 | 真态差距与补充说明 |
|---|---|---|---|---|
| `Sanbao` | 工作 · 工作流 (WorkflowsPane) | **EXPLICIT-GATED** | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflows-pane.tsx:L87-L194]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/store-workflow-catalog.ts:L194-L284]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:L32-L40] | 缓存与离线登记 0600 落盘重启可保留；但目录内仅 1 个 live（user-sentiment-analysis）+ 8 个 coming-soon（7 个标 preparing），且 content-review 在 UI 硬编码注入，本地 released 与 Store V2 DB preparing 分叉。 |
| `Sanbao` | 工作 · 进行中 (MatterPartitionPage in-progress) | **REAL-E2E** | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/matter/matter-partition-page.tsx:L200-L232]、[Sanbao@d634ccfd | apps/sage-shell/src/main/matter/matter-list.ts:L88-L92] | 经 partitionOf() 实时聚合真实 drafts/attempts/pending/artifacts 存储，重启可完整恢复。 |
| `Sanbao` | 工作 · 收件 (MatterPartitionPage action) | **HALF-WIRED** | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/matter/matter-partition-page.tsx:L209-L210]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/matter/matter-partition-page.tsx:L249-L262]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/inbox/inbox-messages.ts:L62-L81] | 消息与唤醒列表走 /.sage/inbox/messages 真持久化；但忽略/已处理（ignoredIds/handledIds）仅存 React useState，刷新/重启即丢失。 |
| `Sanbao` | 工作 · 成果 (DeliverablesAssetLibrary + StoreDeliverables) | **REAL-E2E** | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/session/deliverables-asset-library.tsx:L123-L140] | 本地成果与版本列表真实持久化；云端 StoreDeliverables 页签依赖 /.sage/cloud-commerce 鉴权与云端开闸。 |
| `Sanbao` | 资源 · 专家 (ExpertsPage + 53 席位 SOP) | **HALF-WIRED** | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/experts/experts.tsx:L56-L160]、[Sanbao@d634ccfd | apps/sage-shell/src/main/extensions/expert-directory-store.ts:L6-L7]、[Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:L24-L94] | 自定义专家与团队 CRUD 真实落盘；但 AGT-006/007/009 等首发席位被工具策略锁死，无法调用技能声明的 requiredCalculators。 |
| `Sanbao` | 资源 · 知识中心 (KnowledgePage + KnowledgeGraphView) | **REAL-E2E** | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/knowledge/observed-pages.tsx:L132-L298]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/knowledge/knowledge-graph-view.tsx:L105-L120]、[Sanbao@d634ccfd | apps/sage-shell/src/main/memory/memory-recall.ts:L80-L136] | 双 node:sqlite FTS5 真实检索并注入 Host prompt；混合向量 RRF 仅在配置 embedding 客户端时激活。 |
| `Sanbao` | 资源 · 扩展 (ExtensionsPage + ExtensionsMarket) | **REAL-E2E** | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/extensions-page.tsx:L50-L165]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/extensions-page-actions.ts:L80-L114]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/extensions-market.tsx:L30-L45] | 本地技能/连接器安装与 effectiveRead（cordis.local.patch.yml）真实持久化；市场页混杂可装条目与未连接占位条目（EXPLICIT-GATED）。 |
| `Sanbao` | 资源 · 自动化 (AutomationPage + TicketStore) | **REAL-E2E** | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/knowledge/observed-pages.tsx:L308-L409]、[Sanbao@d634ccfd | apps/sage-shell/src/main/domain/automation-store.ts:L4-L8]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L473-L473] | definitions.v1、runs.v1 与 tickets.v1 均 0600 落盘；但新建规则下拉 workflowOptions 硬编码仅含 user-sentiment-analysis。 |
| `Sanbao` | 核心链 · VOC → Shopify (D-85) | **HALF-WIRED** | [Sanbao@d634ccfd | apps/sage-shell/src/domain/business-matter.ts:L26-L43]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/storefront-compiler.ts:L50-L275]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/storefront-draft-runtime.ts:L205-L227] | OS 2.0 Liquid 编译器与 Shopify 草稿 API 已实装（受主主题保护闸控制）；但运行时仅跑 6 阶段 Matter / 4 态 Ticket，且 VOC 云端运行不自动产出 storefront-draft.json。 |
| `Sanbao` | 核心链 · 94 份 SKILL.md 真实注入 | **REAL-E2E** | [Sanbao@d634ccfd | packaging-sage/scripts/produce-inputs.mjs:L303-L317]、[Sanbao@d634ccfd | apps/sage-shell/src/host/builtin-skills-materializer.ts:L201-L302]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/expert-sop-skill-loader.ts:L366-L417] | 启动时幂等物化至 $SAGE_ROOT/harness/skills/<id>/SKILL.md，显式选中后真实读盘注入 prompt；未选中技能仅作目录摘要。 |
| `Sanbao` | 核心链 · 四大确定性核算器 (Host Tool) | **HALF-WIRED** | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/deterministic-calculator-service.ts:L39-L245]、[Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L276-L276]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:L389-L404] | MCP 传输已全链路接通；但被席位策略锁死、升级档案跳过自动挂载，且 bridge 仍内联调用带默认估算值的旧版 commerce_margin_calc。 |
| `Sanbao` | 核心链 · 六层知识库 RAG (双 SQLite FTS5) | **REAL-E2E** | [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/knowledge-chunk.ts:L68-L199]、[Sanbao@d634ccfd | apps/sage-shell/src/persistence/recall-index-sqlite.ts:L1-L220]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:L406-L440] | 结构化分块（含 CSV 表头保留）、双 FTS5 索引与 prompt 注入全部实装并可重建。 |
| `Sanbao` | 核心链 · .xlsx 单元格级原子回写与回滚 | **REAL-E2E** | [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:L325-L383]、[Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:L550-L643]、[Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:L929-L956] | 含公式保护、TOCTOU SHA-256、符号链接阻断、0600 备份与 fsync 原子替换；仅缺跨进程建议锁与 appendLedger 失败自动回滚（S2）。 |
| `Sanbao` | 本机防线 · $SAGE_ROOT 封签与失败闭锁 | **REAL-E2E** | [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/root-startup-gate.ts:L122-L147]、[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/root-startup-gate.ts:L227-L295] | 遇属主异常/混态/封签不可用直接 fail-closed（exit(2)）并弹中文提示，零写入污染。 |
| `Sanbao` | 本机防线 · 诊断包导出 (D-83) | **HALF-WIRED** | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/diagnostics-export-section.tsx:L140-L176]、[Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:L36-L51]、[Sanbao@d634ccfd | apps/sage-shell/src/main/main-boot-resilience.ts:L67-L78] | 100% 本地零遥测外发；但导出的 JSON 丢弃 detail 且无日志/崩溃内容，3/10 项自检恒为 unknown。 |
| `Sanbao` | 本机防线 · 自动更新 (Squirrel.Mac) | **HALF-WIRED** | [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L177-L213]、[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L980-L994]、[Sanbao@d634ccfd | packaging-sage/scripts/write-update-manifest.mjs:L37-L58] | manifest 字段与 SHA-256 常量时间校验对齐；但 stageVerifiedArchive 存在监听器泄漏/挂起风险，且不支持 301/302 重定向。 |
| `Sage-2.0` | 官网首页 (index.html / index-en.html) | **REAL-E2E** | [Sage-2.0@cc834664 | index-en.html:L3042-L3043]、[Sage-2.0@cc834664 | src/pages/site-shell.js:L181-L183] | 主 CTA 链路畅通，但 Store 入口仅经 JS 注入“产品”下拉暴露；英文首页残留错译字符串 'You的出海 AI team'。 |
| `Sage-2.0` | 定价 / 账单 / 结账页 (pricing.html + billing.js) | **REAL-E2E** | [Sage-2.0@cc834664 | src/pages/pricing.html:L3-L3]、[Sage-2.0@cc834664 | src/pages/trial.html:L13-L13] | JS 实时调用 /api/auth/session 与 /api/billing/*；但 <noscript> 仍残留“当前未开放收款/真实任务尚未开放”过期文案，且生产收款受 settings.py 硬编码 False 阻断。 |
| `Sage-2.0` | 公开下载页 (download.html / download-en.html) | **HALF-WIRED** | [Sage-2.0@cc834664 | src/desktop-release.json:L7-L8]、[Sage-2.0@cc834664 | src/pages/download.html:L13-L16]、[Sage-2.0@cc834664 | src/pages/download.html:L49-L64] | 已切至 0.3.0 GA（425 MB）；但虚假宣称 AccessPlan 采用 Ed25519（实为 hmac-sha256），且自动更新升版时会隐藏校验和与体积。 |
| `Sage-2.0` | 32 个 /pages/store*.html 桥接页 | **HALF-WIRED** | [Sage-2.0@cc834664 | pages/store.html:L8-L12] | JS location.replace 正确保留 query/hash 跳转至 /store/，但缺失 <meta http-equiv="refresh"> 兜底。 |
| `Sage-2.0` | Store V2 Pillar 1 · 发现目录 (/store/) | **HALF-WIRED** | [Sage-2.0@cc834664 | web-store/src/lib/catalog-data.ts:L201-L248] | 拉取 /api/store/v1/catalog 后仅覆盖两项状态字段到静态 SYNTHETIC_CATALOG_ITEMS，失败时静默回退快照。 |
| `Sage-2.0` | Store V2 · 工作流详情页 (/store/detail/[slug]/) | **HALF-WIRED** | [Sage-2.0@cc834664 | web-store/src/components/catalog/CapabilityDetailView.tsx:L158-L168]、[Sage-2.0@cc834664 | web-store/src/components/catalog/CapabilityDetailView.tsx:L696-L715]、[Sage-2.0@cc834664 | backend/store_v2_registry.py:L190-L190] | 未就绪能力有清晰需求登记/缺口引导；但已登录提交 DemandSignupCard 时吞掉 POST 错误并强置 submitted=true。 |
| `Sage-2.0` | Store V2 Pillar 2 · 试用沙箱 (/store/trial/) | **STATIC-MOCK** | [Sage-2.0@cc834664 | web-store/src/components/trial-remote/TrialSandboxView.tsx:L79-L94]、[Sage-2.0@cc834664 | web-store/src/components/trial-remote/TrialSandboxView.tsx:L129-L140] | 丢弃 /api/store/v1/trials/synthetic 响应体，恒渲染静态 SYNTHETIC_TRIAL_SAMPLES；需求登记乐观置位并吞错。 |
| `Sage-2.0` | Store V2 Pillar 2 · 网页运行向导 (/store/run/, /confirm/) | **STATIC-MOCK** | [Sage-2.0@cc834664 | web-store/src/components/trial-remote/WebRunWizardView.tsx:L103-L105]、[Sage-2.0@cc834664 | web-store/src/components/trial-remote/WebRunWizardView.tsx:L201-L300] | 预置假文件 SYN0000101-hero-front.png，丢弃上传响应，估算回落 128、报价回落 Q20261218A1，未登录确认拒绝后仍推进至假单 R2026121802。 |
| `Sage-2.0` | Store V2 Pillar 2 · 远程派发 (/store/remote/) | **STATIC-MOCK** | [Sage-2.0@cc834664 | web-store/src/components/trial-remote/RemoteDispatchView.tsx:L29-L67] | 刷新丢弃 GET /api/store/runs 响应恒弹已刷新 toast；停止运行在报错时伪造本地 stop_requested/held。 |
| `Sage-2.0` | Store V2 Pillar 3 · 已购/权益/版本/退出 | **HALF-WIRED** | [Sage-2.0@cc834664 | web-store/src/components/governance/VersionUpdateView.tsx:L93-L107] | 挂载时拉取 /api/store/v1/governance/*，为空则静默保留 SYNTHETIC_*；VersionUpdateView 在 catch 中本地切换版本。 |
| `Sage-2.0` | Store V2 Pillar 3 · AccessPlan 签发与拉起 | **STATIC-MOCK** | [Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L126-L178]、[Sage-2.0@cc834664 | web-store/src/stores/useGovernanceCenterStore.ts:L127-L140] | POST payload 缺少 operating_scope 且带禁字段 target_version（必返 422），吞错后拉起硬编码假单 AP-20261218-XXXX，且从不轮询真实回执。 |
| `Sage-2.0` | Store V2 Pillar 4 · 缺口反馈 (/store/gap/) | **REAL-E2E** | [Sage-2.0@cc834664 | web-store/src/stores/useGapFeedbackStore.ts:L714-L780] | Store V2 唯一实装 IdempotentMutationGuard + UNKNOWN_PENDING_VERIFY 锁与真实错误透传的页面。 |
| `Sage-2.0` | Store V2 Pillar 5 · 控制台概览/运行/复核 | **STATIC-MOCK** | [Sage-2.0@cc834664 | web-store/src/components/console/ConsoleOverviewAndRunsView.tsx:L38-L106]、[Sage-2.0@cc834664 | web-store/src/components/console/ConsoleOverviewAndRunsView.tsx:L193-L210] | 仅 /api/store/funding 余额条更新状态；GET /api/store/runs 响应被丢弃，运行列表/席位/活跃密钥恒渲染静态种子。 |
| `Sage-2.0` | Store V2 Pillar 5 · 控制台用量与 API Keys | **STATIC-MOCK** | [Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L95-L107]、[Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L202-L235]、[Sage-2.0@cc834664 | web-store/src/stores/useRuntimeConsoleStore.ts:L481-L544] | S0/S1 安全断链：创建发错参数（ttl_days vs validity_days）并展示假 sk-sage-*；轮换与吊销完全不调用后端！ |
| `Sage-2.0` | Store V2 Pillar 5 · 设备授权 (/store/device/) | **STATIC-MOCK** | [Sage-2.0@cc834664 | web-store/src/components/device/DeviceAuthView.tsx:L80-L143]、[Sage-2.0@cc834664 | web-store/src/components/device/DeviceAuthView.tsx:L261-L261]、[Sage-2.0@cc834664 | backend/store_keys.py:L521-L546] | POST /api/store/device/account（后端仅 GET → 405）且 ttl_days 错配（400），空 catch 吞错后渲染假账户并伪造 4 步审批。 |
| `Sage-2.0` | Store V2 后台 · 官方三角色审签与五道准入门禁 | **REAL-E2E** | [Sage-2.0@cc834664 | backend/store_internal_official.py:L668-L833] | select_for_update() 行锁下严格执行三角色分离（409 SEPARATION_OF_DUTIES_VIOLATION）与五道准入门禁（422 ADMISSION_GATE_INCOMPLETE），未发现绕过。 |

---

## ③ 五大穿透链逐条代码证据与断链/暗桩清单（`RT-001`–`RT-048`）

### 增量与回归快筛 (`delta`)

#### `RT-009` [S1] v0.3.0 GA root-ownership 矩阵验收使用 --use-mock-keychain 且 allCriteriaVerified 为 false
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：归档的 0.3.0 GA 属主隔离矩阵在启动 Electron 时注入 --use-mock-keychain 绕过了真实 macOS Keychain 弹窗与锁屏路径；且报告内 allCriteriaVerified: false（6 verified / 16 partial）仍被标为 passed: true。
- **代码证据**：[Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L46-L47]、[Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L189-L194]、[Sanbao@d634ccfd | docs/adr/ADR-0707.md:L30-L30]、[Sanbao@d634ccfd | docs/evidence/2026-12-23-signed-0-3-0-root-ownership-matrix.json:L1-L1]
  - [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L46-L47]：默认或显式启用 --use-mock-keychain 参数
  - [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L189-L194]：spawn 测试实例传递 mock keychain flag
  - [Sanbao@d634ccfd | docs/adr/ADR-0707.md:L30-L30]：记录 GA 验收运行于 mock keychain 条件
  - [Sanbao@d634ccfd | docs/evidence/2026-12-23-signed-0-3-0-root-ownership-matrix.json:L1-L1]：allCriteriaVerified: false / verified: 6 / partial: 16
- **修复建议**：在发布前真机人工演练中移除 --use-mock-keychain 重跑签发版 Sage.app Keychain 验收，并收紧验收门禁阻止 partial 状态静默置为 passed: true。

#### `RT-039` [S2] desktop-live-check.mjs 放宽基线写白名单至 5 项、语言退回 zh，超时加倍及素材门禁代码翻转
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：回归脚本 baseline 写操作白名单由 1 扩至 5（新增 settings/attempt-status/model-config/credentials），first-save 语言从 en 退回 zh（i18n.english-pack 延后），wave-f5 超时由 15s 加倍至 30s；另 generate-sage-assets.mjs 直接在代码内翻转 releaseGate: unblocked。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/test/support/desktop-live-check.mjs:L57-L63]、[Sanbao@d634ccfd | apps/sage-shell/test/support/desktop-live-check.mjs:L764-L799]、[Sanbao@d634ccfd | apps/sage-shell/test/wave-f5-inbox-watch-and-b03.spec.ts:L214-L406]、[Sanbao@d634ccfd | scripts/generate-sage-assets.mjs:L263-L322]
  - [Sanbao@d634ccfd | apps/sage-shell/test/support/desktop-live-check.mjs:L57-L63]：baseline 允许 5 个非 GET 路径
  - [Sanbao@d634ccfd | apps/sage-shell/test/support/desktop-live-check.mjs:L764-L799]：first-save 改为 zh
  - [Sanbao@d634ccfd | apps/sage-shell/test/wave-f5-inbox-watch-and-b03.spec.ts:L214-L406]：超时放宽至 30_000 ms
  - [Sanbao@d634ccfd | scripts/generate-sage-assets.mjs:L263-L322]：代码内翻转 rights/trademark/visual approved 与 releaseGate: unblocked
- **修复建议**：在 PR/发布说明中显式登记测试放宽理由与恢复期限，将素材授权签批移至独立只读证据文件而非代码默认值。

### 链 1 · 官网/Store 转化与自动更新 (`acquisition_update`)

#### `RT-004` [S0] Store V2 控制台 API Key 吊销与轮换（Revoke/Rotate）完全未调用后端
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：卖家在控制台点击“吊销”或“轮换”API Key 后界面立即显示已失效/已更换，但前端仅修改 Zustand 本地状态，从未请求后端接口，被“吊销”的真实密钥在服务端仍可无限期调用扣费。
- **代码证据**：[Sage-2.0@cc834664 | web-store/src/stores/useRuntimeConsoleStore.ts:L522-L544]、[Sage-2.0@cc834664 | backend/views.py:L565-L565]
  - [Sage-2.0@cc834664 | web-store/src/stores/useRuntimeConsoleStore.ts:L522-L544]：rotateConsoleApiKey / revokeConsoleApiKey 仅做本地数组 map，零 fetch
  - [Sage-2.0@cc834664 | backend/views.py:L565-L565]：后端存在真实的 API Key 吊销/管理端点
- **修复建议**：吊销与轮换必须先调用后端 API 并等待 HTTP 200 落库确认后再更新 UI，同时在报错时阻断本地状态变更并提示用户。

#### `RT-010` [S1] Store V2 控制台创建 API Key 参数错配（ttl_days vs validity_days）并展示伪造 sk-sage-*
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：创建密钥请求发送 ttl_days，而后端严格要求 validity_days（返回 400）；前端丢弃响应并生成非真实的本地 sk-sage-* 密钥展示给用户，用户复制配置后必然鉴权失败。
- **代码证据**：[Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L202-L235]、[Sage-2.0@cc834664 | backend/store_keys.py:L311-L312]
  - [Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L202-L235]：发送 ttl_days、丢弃响应并展示伪造本地密钥
  - [Sage-2.0@cc834664 | backend/store_keys.py:L311-L312]：后端校验字段为 validity_days
- **修复建议**：字段名改为 validity_days，仅在 HTTP 201 成功时展示后端返回的一次性真实密钥明文，错误直接弹窗提示。

#### `RT-011` [S1] DeviceAuthView 方法与字段双重错配（405/400），空 catch 掩盖并伪造 4 步授权审批
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：设备授权页对 /api/store/device/account 发送 POST（后端仅允许 GET → 405）且发送 ttl_days（后端要求 validity_days → 400），空 catch 吞掉所有异常后渲染硬编码 DEVICE_CANDIDATE_ACCOUNTS 并伪造全流程成功。
- **代码证据**：[Sage-2.0@cc834664 | web-store/src/components/device/DeviceAuthView.tsx:L80-L143]、[Sage-2.0@cc834664 | web-store/src/components/device/DeviceAuthView.tsx:L261-L261]、[Sage-2.0@cc834664 | backend/views.py:L545-L545]、[Sage-2.0@cc834664 | backend/store_keys.py:L521-L546]
  - [Sage-2.0@cc834664 | web-store/src/components/device/DeviceAuthView.tsx:L80-L143]：4 步流程先改本地状态并吞错
  - [Sage-2.0@cc834664 | web-store/src/components/device/DeviceAuthView.tsx:L261-L261]：渲染硬编码候选账户
  - [Sage-2.0@cc834664 | backend/views.py:L545-L545]：device/account 仅接受 GET
  - [Sage-2.0@cc834664 | backend/store_keys.py:L521-L546]：后端要求 validity_days
- **修复建议**：将查询改为 GET、审批字段改为 validity_days，移除 DEVICE_CANDIDATE_ACCOUNTS 与空 catch，按真实服务端状态推进步骤。

#### `RT-012` [S1] Store V2 控制台交付物下载 URL 错配（必然 404）
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：前端运行数据模型拼接 /api/store/runs/{no}/deliverables/{id}，而 Django 实际路由为 /api/store/downloads/{no}/{name}，点击下载必然 404。
- **代码证据**：[Sage-2.0@cc834664 | web-store/src/lib/runtime-console-data.ts:L288-L297]、[Sage-2.0@cc834664 | backend/urls.py:L34-L34]
  - [Sage-2.0@cc834664 | web-store/src/lib/runtime-console-data.ts:L288-L297]：硬编码 /api/store/runs/{no}/deliverables/{id}
  - [Sage-2.0@cc834664 | backend/urls.py:L34-L34]：实际下载路由为 /api/store/downloads/{no}/{name}
- **修复建议**：直接透传后端返回的 signed/canonical download_url，禁止前端自行拼接下载地址。

#### `RT-013` [S1] Store V2 多个核心页面普遍存在丢弃响应、吞错与静默假闭环
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：除 GapFeedbackPageView 外，ConsoleOverviewAndRunsView、ConsoleUsageAndKeysView（预算保存先弹成功 toast）、CapabilityDetailView（DemandSignupCard 吞错置 true）、TrialSandboxView、WebRunWizardView（预置假文件、假估算 128、假报价 Q20261218A1、未登录推进 R2026121802）、RemoteDispatchView、VersionUpdateView 均在失败或响应未消费时呈现假成功。
- **代码证据**：[Sage-2.0@cc834664 | web-store/src/components/console/ConsoleOverviewAndRunsView.tsx:L38-L106]、[Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L165-L177]、[Sage-2.0@cc834664 | web-store/src/components/catalog/CapabilityDetailView.tsx:L158-L168]、[Sage-2.0@cc834664 | web-store/src/components/trial-remote/TrialSandboxView.tsx:L79-L140]、[Sage-2.0@cc834664 | web-store/src/components/trial-remote/WebRunWizardView.tsx:L201-L300]、[Sage-2.0@cc834664 | web-store/src/components/trial-remote/RemoteDispatchView.tsx:L29-L67]、[Sage-2.0@cc834664 | web-store/src/components/governance/VersionUpdateView.tsx:L93-L107]
  - [Sage-2.0@cc834664 | web-store/src/components/console/ConsoleOverviewAndRunsView.tsx:L38-L106]：丢弃 /api/store/runs 响应，恒渲染静态种子
  - [Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L165-L177]：保存月度预算前弹成功 toast 并吞错
  - [Sage-2.0@cc834664 | web-store/src/components/catalog/CapabilityDetailView.tsx:L158-L168]：需求登记 POST 吞错后强制 submitted=true
  - [Sage-2.0@cc834664 | web-store/src/components/trial-remote/TrialSandboxView.tsx:L79-L140]：丢弃 trials 响应体并乐观置位登记状态
  - [Sage-2.0@cc834664 | web-store/src/components/trial-remote/WebRunWizardView.tsx:L201-L300]：假估算 128 / 假报价 Q20261218A1 / 未登录推进 R2026121802
  - [Sage-2.0@cc834664 | web-store/src/components/trial-remote/RemoteDispatchView.tsx:L29-L67]：丢弃刷新响应，停止失败时伪造 stop_requested
  - [Sage-2.0@cc834664 | web-store/src/components/governance/VersionUpdateView.tsx:L93-L107]：catch 分支本地切换版本
- **修复建议**：以 useGapFeedbackStore 的 IdempotentMutationGuard + 显式错误态为范本，移除所有生产构建中的静默 catch 与 SYNTHETIC_* 兜底回写，仅在显式 demoPreview 模式下展示演示数据。

#### `RT-014` [S1] latest-mac.json 缺 DMG 字段，自动更新升版后 download.html 隐藏校验和与文件体积
- **目标仓**：`Sage-2.0`, `Sanbao` ｜ **需补运行时契约**：是
- **运行时症状**：write-update-manifest.mjs 仅输出 Squirrel.Mac .zip 的 sha256 与 url，不含 dmg_sha256/dmg_size_mb；一旦线上 latest-mac.json 版本高于静态 HTML，download.html 会将校验和元素 hidden=true 并剥离安装包体积。
- **代码证据**：[Sanbao@d634ccfd | packaging-sage/scripts/write-update-manifest.mjs:L37-L58]、[Sage-2.0@cc834664 | src/pages/download.html:L49-L64]
  - [Sanbao@d634ccfd | packaging-sage/scripts/write-update-manifest.mjs:L37-L58]：仅写出 .zip 元数据，未输出 dmg_sha256/dmg_size_mb
  - [Sage-2.0@cc834664 | src/pages/download.html:L49-L64]：版本前进时隐藏 [data-desktop-checksum-item] 并清空体积
- **修复建议**：制定 latest-mac.json 跨仓契约，补充可选或必填的 dmg_url / dmg_sha256 / dmg_size_mb 字段，由发版脚本一次性生成。

#### `RT-015` [S1] auto-updater.ts stageVerifiedArchive 重复绑定监听器且忽略 update-not-available
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：每次调用 stageVerifiedArchive 均向 nativeUpdater 追加 'update-downloaded'/'error' 监听而未清理，多次重试将引发监听器泄漏与重复回调；若触发 update-not-available，Promise 永不 settle 导致更新状态卡死。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L980-L994]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L980-L994]：nativeUpdater.on 未成对 removeListener 且漏监听 update-not-available
- **修复建议**：改用一次性绑定并在 resolve/reject 的 finally 中移除全部监听器，补齐 update-not-available 拒绝分支与超时保护。

#### `RT-040` [S2] 英文官网存在错译混杂字串，pricing/trial 残留过期 noscript，32 个桥接页缺 meta refresh
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：index-en.html 出现 'You的出海 AI team' 与 '按Results付费的出海工作流'；ConsoleUsageAndKeysView.tsx 硬编码 Cancel / of；pricing.html / trial.html 的 <noscript> 仍提示“当前未开放收款/真实任务尚未开放”；32 个 store*.html 桥接页缺 <meta http-equiv="refresh"> 兜底。
- **代码证据**：[Sage-2.0@cc834664 | index-en.html:L3042-L3043]、[Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L479-L681]、[Sage-2.0@cc834664 | src/pages/pricing.html:L3-L3]、[Sage-2.0@cc834664 | src/pages/trial.html:L13-L13]、[Sage-2.0@cc834664 | pages/store.html:L8-L12]
  - [Sage-2.0@cc834664 | index-en.html:L3042-L3043]：中英混杂损坏 JS 字符串
  - [Sage-2.0@cc834664 | web-store/src/components/console/ConsoleUsageAndKeysView.tsx:L479-L681]：中文界面硬编码 Cancel / of
  - [Sage-2.0@cc834664 | src/pages/pricing.html:L3-L3]：过期 noscript 文案
  - [Sage-2.0@cc834664 | src/pages/trial.html:L13-L13]：过期 noscript 文案
  - [Sage-2.0@cc834664 | pages/store.html:L8-L12]：仅 JS replace，无 meta refresh
- **修复建议**：修复英文批量替换损坏文案、同步更新 noscript，并为 32 个桥接页补充 meta refresh 兜底。

#### `RT-041` [S2] 自动更新 manifest 缺嵌套一致性校验、不跟随 301/302 且下载页 parseVersion 拒预发布号
- **目标仓**：`Sanbao`, `Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：parseSquirrelManifest 未比对顶层与 releases[0].updateTo 的 url/version 一致性；下载流遇 CDN 301/302 直接报错；download.html 的 parseVersion 无法解析 semver prerelease 后缀。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L189-L197]、[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L420-L476]、[Sage-2.0@cc834664 | src/pages/download.html:L13-L16]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L189-L197]：未交叉校验 updateTo.url / updateTo.version
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L420-L476]：拒绝非 200 状态，不支持重定向
  - [Sage-2.0@cc834664 | src/pages/download.html:L13-L16]：parseVersion 不支持 prerelease 标签
- **修复建议**：补齐顶层/嵌套字段一致性校验，允许同源/白名单 HTTPS 有限跳转，并在下载页采用完整 semver 解析。

### 链 2 · 身份建档/跨租户/网关/出站 (`auth_gateway_egress`)

#### `RT-005` [S0] 纯手机号 D-69 桌面端首次登录必然 403 desktop-account-not-linked
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：仅绑定手机号的新卖家首次通过 OIDC PKCE 登录 Sage.app 时，后端错误读取非标准 claim phone_verified（标准为 phone_number_verified），且未做 E.164 前导 + 归一化、漏传 agreement_version，导致自动建档失败。
- **代码证据**：[Sage-2.0@cc834664 | backend/desktop_auth.py:L359-L371]、[Sage-2.0@cc834664 | backend/oidc_rp.py:L420-L433]、[Sage-2.0@cc834664 | backend/identity_link.py:L70-L78]
  - [Sage-2.0@cc834664 | backend/desktop_auth.py:L359-L371]：读取 phone_verified，缺少 + 前缀归一化与 agreement_version
  - [Sage-2.0@cc834664 | backend/oidc_rp.py:L420-L433]：Web 端正确使用标准 phone_number_verified 并传 agreement_version
  - [Sage-2.0@cc834664 | backend/identity_link.py:L70-L78]：_normalize_phone 严格要求 ^\+[0-9]{7,20}$
- **修复建议**：将 desktop_auth.py 对齐 oidc_rp.py：使用 phone_number_verified、复用 _normalize_phone 补齐 + 前缀，并显式透传 agreement_version。

#### `RT-006` [S0] store.sagegogo.com 四路径白名单 + 301 重定向破坏 CORS 预检、OAuth 发现与 MCP 子路径
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：是
- **运行时症状**：非精确匹配路径全部 301 跳转至 sagegogo.com，导致 RFC 9728/8414 /.well-known/* 探测、/mcp/v1/、/oauth/device/* 及浏览器 OPTIONS 预检失效；且后端 store_mcp.py / store_keys.py 对 OPTIONS 返 405、对跨源 Origin 返 403/400，GET SSE 流返 405。
- **代码证据**：[Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L104-L173]、[Sage-2.0@cc834664 | backend/store_mcp.py:L410-L416]、[Sage-2.0@cc834664 | backend/store_keys.py:L631-L636]、[Sage-2.0@cc834664 | backend/store_keys.py:L675-L680]
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L104-L173]：四路径白名单之外全部 301 至 https://sagegogo.com$request_uri
  - [Sage-2.0@cc834664 | backend/store_mcp.py:L410-L416]：拒绝 OPTIONS 与 GET SSE 流（405）及跨源 Origin
  - [Sage-2.0@cc834664 | backend/store_keys.py:L631-L636]：拒绝 OPTIONS 预检与非同源 Origin
  - [Sage-2.0@cc834664 | backend/store_keys.py:L675-L680]：OAuth token 端点拒绝跨源请求
- **修复建议**：明确统一生产 canonical origin，在入口契约中规定 /.well-known/*、/mcp/v1(/) 与 /oauth/device/* 路由及 308/CORS 预检策略；禁用 301 破坏带体/带 Authorization 请求。

#### `RT-007` [S0] compose.egress.yaml 默认出站白名单缺失 DeepSeek、评审 MCP 及客户 revocation_endpoint
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：是
- **运行时症状**：在隔离生产网络中，情感分析默认模型 api.deepseek.com、评审服务 ca.luteos.com 均不在默认 SAGE_EGRESS_ALLOW 内（未手工补配即 CONNECT 403）；而治理远程吊销需访问任意客户 OAuth revocation_endpoint，在白名单代理架构下必然失败返回 remote-revoke-failed。
- **代码证据**：[Sage-2.0@cc834664 | drafts/restricted-deploy/compose.egress.yaml:L38-L40]、[Sage-2.0@cc834664 | backend/store_sentiment.py:L444-L485]、[Sage-2.0@cc834664 | backend/desktop_governance/api.py:L344-L357]、[Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/deployment.env.template:L18-L28]
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.egress.yaml:L38-L40]：默认白名单未包含 api.deepseek.com 与 ca.luteos.com
  - [Sage-2.0@cc834664 | backend/store_sentiment.py:L444-L485]：默认直连 api.deepseek.com
  - [Sage-2.0@cc834664 | backend/desktop_governance/api.py:L344-L357]：访问任意客户 revocation_endpoint 必然在代理层失败
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/deployment.env.template:L18-L28]：缺少上述默认域名与配置说明
- **修复建议**：建立统一的 egress 允许域名注册表并同步 compose.egress.yaml 与 deployment.env.template；对客户 OAuth revocation_endpoint 提供带 SSRF 校验的受控出站策略或显式人工吊销提示。

#### `RT-016` [S1] billing-account-state.v1.json 缺少账号归属绑定且登出不清，导致跨账号串账显示
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：同一 $SAGE_ROOT 内用户 A 登出后用户 B 登录，因 billing-account-state.v1.json 无 (issuer, subject)/user_id 且 logout/onSessionEnded 不删除，B 会直接看到 A 的 accounts、activeBillingAccountId、displayName、availableCredits 与缓存余额。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/billing-account-store.ts:L28-L50]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/billing-account-store.ts:L422-L491]、[Sanbao@d634ccfd | apps/sage-shell/src/main/app-service.ts:L1574-L1609]、[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/root-lifecycle.ts:L107-L115]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/billing-account-store.ts:L28-L50]：持久化 schema 不含账号 owner 标识
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/billing-account-store.ts:L422-L491]：读取时未校验当前登录主体
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/app-service.ts:L1574-L1609]：logout 未清理 billing-account-state.v1.json
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/root-lifecycle.ts:L107-L115]：onSessionEnded 未清理账户缓存
- **修复建议**：为账务缓存文件增加 (issuer, subject) 绑定，切换或登出主体时强制清理内存与磁盘缓存（接通 session-purge.ts）。

#### `RT-017` [S1] store-signups.v1.json 离线需求登记队列跨账号无校验自动刷出
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：用户 A 离线提交的工作流需求登记暂存于 store-signups.v1.json；用户 B 登录后调用 readBillingAccounts/readStoreWorkflows 时 flushPendingSignups 未校验队列条目归属即自动 POST，将 A 的需求串账记到 B 名下。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-session-service.ts:L468-L470]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-session-service.ts:L509-L511]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:L39-L40]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-session-service.ts:L468-L470]：readBillingAccounts 自动触发 flushPendingSignups
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-session-service.ts:L509-L511]：readStoreWorkflows 自动触发 flushPendingSignups
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:L39-L40]：本地队列文件缺少主体隔离键
- **修复建议**：给每条离线队列记录写入 owner (issuer, subject)，仅刷新与当前活跃会话一致的条目；登出时隔离或提示待确认记录。

#### `RT-018` [S1] purgeSessionResidue 物理残留清理为 100% 死代码，全仓零调用方
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：虽然项目已实现专门的会话残留清理模块 session-purge.ts，但在 apps/sage-shell/src/ 内没有任何登出、吊销或账号切换路径调用它。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/security/session-purge.ts:L65-L65]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/security/session-purge.ts:L65-L65]：导出 purgeSessionResidue，全仓零调用点
- **修复建议**：将 purgeSessionResidue 接入 logout、D-72 吊销回调及账号切换流程，并将返回非空残余列表视为清理未完成并阻断新会话启动。

#### `RT-019` [S1] desktop-governance-client.ts 硬编码锁死 personal 账户，企业租户无法调用治理接口
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：与支持显式 billingAccountId 的 desktop-store-client.ts 不同，desktop-governance-client.ts 忽略传入的 billingAccountId 并硬锁 personal，导致企业租户（kind: 'business'）从桌面端发起 /connectors/impact、/knowledge/*、/operations/* 请求全部错租户或失败。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L205-L217]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-store-client.ts:L812-L839]、[Sanbao@d634ccfd | apps/sage-shell/src/domain/billing-account-state.ts:L130-L141]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L205-L217]：忽略 billingAccountId 并硬锁 personal
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-store-client.ts:L812-L839]：对照：store client 正确透传显式 billingAccountId
  - [Sanbao@d634ccfd | apps/sage-shell/src/domain/billing-account-state.ts:L130-L141]：账户映射正确支持 business→enterprise 与 billing_admin→admin
- **修复建议**：重构 desktop-governance-client.ts 复用与 desktop-store-client.ts 相同的活跃 billingAccountId 解析与 X-Billing-Account 请求头。

#### `RT-020` [S1] oidc-adapter.ts 刷新时钟追踪 id_token.exp 而非 access_token.exp
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：验证 access_token.exp 后即被丢弃，实际写入 vault.signIn 的过期时间是 id_token 的 claims.exp；当 Logto 签发的 access_token 短于 id_token 时，桌面端将持续发送过期 Bearer 直到触发 401，反之则造成无意义高频刷新。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/authority/oidc-adapter.ts:L118-L118]、[Sanbao@d634ccfd | apps/sage-shell/src/main/authority/oidc-adapter.ts:L298-L299]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/oidc-adapter.ts:L118-L118]：校验 access_token.exp 后未保留
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/oidc-adapter.ts:L298-L299]：将 id_token 的 claims.exp 写入 vault.signIn
- **修复建议**：以 min(access_token.exp, id_token.exp)（优先 access_token.exp）作为刷新调度基准。

#### `RT-021` [S1] 双 Nginx 拓扑配置分裂与超时倒挂（宿主机 65s → 容器 35s 提前截断 504）
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：是
- **运行时症状**：独立拓扑 store-nginx.conf 宽泛透传 Authorization 且超时 65s；生产主机 nginx-sagegogo.conf（65s）却反代至 docker-nginx.conf（默认剥离 Authorization、超时仅 35s、proxy_buffering 保持 on），慢 /mcp/v1 与 LLM 推理会在 35s 被容器层提前切断报 504。
- **代码证据**：[Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L93-L97]、[Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L185-L219]、[Sage-2.0@cc834664 | drafts/restricted-deploy/store-nginx.conf:L66-L80]、[Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L133-L168]
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L93-L97]：server 默认剥离 Authorization 且 proxy_read_timeout 仅 35s
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L185-L219]：仅 ^~ /api/desktop/ 与精确 = /mcp/v1 透传 Authorization，其余 /api/store/* 与 /oauth/* 剥离
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/store-nginx.conf:L66-L80]：独立栈透传 Authorization 且超时 65s（与生产栈分裂）
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L133-L168]：宿主机 65s 反代至 35s 容器栈
- **修复建议**：收敛为单一权威 Nginx 配置基线，确保上游超时 >= 容器层超时，并为 /mcp/v1 显式调优 proxy_read_timeout 与 proxy_buffering off。

#### `RT-022` [S1] 支付宝与微信客户端设置 trust_env=False 忽略 HTTPS_PROXY
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：若 billing_sales.json 未显式将 alipay_egress_proxy / wechat_egress_proxy 设为 true，支付对账与退款请求会绕过 egress:3128 代理，在 internal: true 隔离网络中直接超时失败。
- **代码证据**：[Sage-2.0@cc834664 | backend/payments.py:L1118-L1120]、[Sage-2.0@cc834664 | backend/wechat.py:L198-L201]、[Sage-2.0@cc834664 | backend/billing_sales_config.py:L76-L82]
  - [Sage-2.0@cc834664 | backend/payments.py:L1118-L1120]：session.trust_env = False 忽略环境变量代理
  - [Sage-2.0@cc834664 | backend/wechat.py:L198-L201]：session.trust_env = False 忽略环境变量代理
  - [Sage-2.0@cc834664 | backend/billing_sales_config.py:L76-L82]：依赖 JSON 中布尔开关决定是否走 egress 代理
- **修复建议**：隔离生产启动自检中强制校验代理开关与网络模式一致，或在无直连路由时默认走 SAGE_EGRESS_PROXY。

#### `RT-042` [S2] D-69 限流信任客户端指纹头、compose 隐式依赖默认 scope 及明文 LLM key 注释自相矛盾
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：每日 2 次建档限流依赖未校验的 X-Desktop-Device-Fingerprint 请求头（可被轮换绕过）；compose.yaml 未显式设置 SAGE_DESKTOP_STORE_SCOPE；compose.store.yaml 明文透传 SAGE_STORE_SENTIMENT_LLM_API_KEY 与其顶部注释“仅存于 auth_credentials.json”冲突。
- **代码证据**：[Sage-2.0@cc834664 | backend/desktop_auth.py:L408-L408]、[Sage-2.0@cc834664 | drafts/restricted-deploy/compose.yaml:L54-L55]、[Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store.yaml:L5-L22]
  - [Sage-2.0@cc834664 | backend/desktop_auth.py:L408-L408]：直接信任客户端请求头 X-Desktop-Device-Fingerprint
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.yaml:L54-L55]：未显式声明 SAGE_DESKTOP_STORE_SCOPE
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store.yaml:L5-L22]：明文 env var 传递 LLM key 与文件头注释矛盾
- **修复建议**：限流叠加可信服务端信号（IP/验证手机号/账户）；显式声明 scope 变量并将 LLM 密钥迁回受保护凭据文件。

### 链 3 · 深链/AccessPlan/回执交接 (`store_desktop_handoff`)

#### `RT-001` [S0] AccessPlanView POST 契约错配必返 422，吞错后拉起本地伪造 AP-20261218-XXXX
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：卖家在 Store 点击签发并拉起桌面端时，前端先生成硬编码假单并发送缺少 operating_scope、携带禁字段 target_version 的请求，后端必返 422；前端静默吞错并以假码拉起 Sage.app，桌面端回查必然 404 ACCESS_PLAN_NOT_FOUND。
- **代码证据**：[Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L138-L178]、[Sage-2.0@cc834664 | web-store/src/stores/useGovernanceCenterStore.ts:L127-L140]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L441-L475]
  - [Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L138-L178]：先调用 issueSignedAccessPlan() 生成假单再 POST 非法 payload，catch {} 吞错后触发 <a>.click()
  - [Sage-2.0@cc834664 | web-store/src/stores/useGovernanceCenterStore.ts:L127-L140]：硬编码 AP-20261218-${shortSuffix} 与伪造 payload_sha256 (9a0364b9...)
  - [Sage-2.0@cc834664 | backend/store_v2_access.py:L441-L475]：封闭白名单拒绝 target_version 并强制要求 operating_scope
- **修复建议**：先向后端 POST 合法 {plan_kind, selected_slugs, operating_scope}，失败时显式展示可操作错误并阻断拉起；仅使用后端返回的 plan_code 与 deep_link_uri 触发 sage://。

#### `RT-002` [S0] workflow-detail-drawer.tsx 生成旧格式 sage://workflows/<slug>，被主进程解析器拒绝
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：是
- **运行时症状**：桌面端工作流详情抽屉在缺少 connectUri 时回落拼接 sage://workflows/<slug> 并提示复制接入，但主进程严格只接受 sage://store/access-plan?code=AP-YYYYMMDD-XXXX，导致链接 100% 失败（path-traversal-or-unknown-target）。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflow-detail-drawer.tsx:L84-L87]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflow-detail-drawer.tsx:L148-L148]、[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:L47-L105]
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflow-detail-drawer.tsx:L84-L87]：fallback 拼接 `sage://workflows/${item.slug}` 并写入提示词
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflow-detail-drawer.tsx:L148-L148]：UI 直接展示该失效 URI
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:L47-L105]：fail-closed 校验 hostname==='store' 与 pathname==='/access-plan'
- **修复建议**：移除 sage://workflows/<slug> 硬编码回落，统一使用后端下发或合规的 sage://store/access-plan?code=；若工作流未开放则隐藏“标准工具连接”框并引导登记需求。

#### `RT-003` [S0] explicit_gap 强依赖被静默跳过，且 .sagepack Ed25519 私钥缺失导致生产崩溃/多 worker 哈希漂移
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：是
- **运行时症状**：voc-nps-estimation 将 explicit_gap 资产 proxy-nps-confidence 声明为 dependencies.all，但 _visit() 静默跳过未报错，产出残缺 AccessPlan；同时生产环境缺少 PEM 配置时 store_v2_wave2_bundles.py 抛 RuntimeError('SAGEPACK_SIGNING_KEY_UNCONFIGURED')，开发/多 worker 下每次生成临时私钥导致签发与拉取阶段 SHA-256 不一致。
- **代码证据**：[Sage-2.0@cc834664 | backend/store_v2_registry.py:L372-L372]、[Sage-2.0@cc834664 | backend/store_v2_registry.py:L495-L496]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L204-L208]、[Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L127-L147]
  - [Sage-2.0@cc834664 | backend/store_v2_registry.py:L372-L372]：voc-nps-estimation 声明 deps_all 含 explicit_gap
  - [Sage-2.0@cc834664 | backend/store_v2_registry.py:L495-L496]：proxy-nps-confidence 标记 explicit_gap
  - [Sage-2.0@cc834664 | backend/store_v2_access.py:L204-L208]：_visit() 静默跳过 explicit_gap 依赖而非阻断
  - [Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L127-L147]：生产无 PEM 直接抛 RuntimeError，非生产按进程随机生成 Ed25519 私钥
- **修复建议**：_visit() 遇 explicit_gap 必返 409 EXPLICIT_GAP_NOT_MOUNTABLE；在部署编排与启动自检中强制挂载持久化 Ed25519 私钥文件/KMS 并支持 key_id 轮转。

#### `RT-023` [S1] AccessPlanView 从未轮询真实 AccessReceipt，且 3.5s 后无条件弹出兜底面板
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：网页端从未调用 GET /api/store/v1/access-plans* 回查桌面端真实挂载回执（恒渲染 SYNTHETIC_ACCESS_PLAN_CANDIDATES）；且点击拉起后 setTimeout(..., 3500) 无视页面 visibilitychange/blur，即便 Sage.app 已成功打开仍弹出“未检测到客户端”兜底。
- **代码证据**：[Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L126-L136]、[Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L172-L174]、[Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L465-L533]
  - [Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L126-L136]：仅读写本地状态，未拉取服务端回执列表
  - [Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L172-L174]：无条件 setTimeout(..., 3500) 弹出兜底面板
  - [Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L465-L533]：回执卡片恒渲染 SYNTHETIC_ACCESS_PLAN_CANDIDATES
- **修复建议**：监听 visibilitychange/blur 抑制已成功唤起时的兜底弹窗；接入真实 AccessPlan/AccessReceipt 轮询接口并在等待期展示真实状态。

#### `RT-024` [S1] 冷启动 bindRuntime() 仅分发队尾深链，且渲染进程丢弃 readPendingStoreAccessPlan 返回值
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：应用关闭期间若触发 >1 条 sage:// 深链，bindRuntime() 仅推送 pendingQueue[length-1]，较早的请求永久滞留内存；且 use-access-plan-deeplink.ts 直接 void readPendingStoreAccessPlan() 忽略返回值。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:L265-L283]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/use-access-plan-deeplink.ts:L65-L91]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:L265-L283]：bindRuntime() 仅 notify 队尾元素
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/use-access-plan-deeplink.ts:L65-L91]：调用 readPendingStoreAccessPlan() 但丢弃返回结果
- **修复建议**：改为按序 drain 全部待处理深链并在前端消费 readPendingStoreAccessPlan() 返回值，避免冷启动偶发丢单。

#### `RT-025` [S1] AccessReceipt overallState 聚合状态机双端分叉且 retainSafe=false 回滚不完整
- **目标仓**：`Sanbao`, `Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：当回执仅含 pending/unknown 且 retainSafe=true 时，桌面端一律聚合为 partial_blocked（导致 unknown 分支不可达），而 Store 后端计算为 pending/unknown；另当 retainSafe=false 触发回滚时，仅删除 skills 与 playbooks，新解压的 KBs、自定义专家、扩展、连接器及 seatBindings 仍残留磁盘。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:L463-L482]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L918-L928]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:L463-L482]：回滚仅删两类资产；anyItemUnready 令 unknown 分支不可达
  - [Sage-2.0@cc834664 | backend/store_v2_access.py:L918-L928]：后端状态机对 pending/unknown 有独立聚合
- **修复建议**：对齐双端 overallState 真值表并补齐回归单测；为全部 5 类挂载器实现幂等逆向 rollback 钩子并覆盖 seatBindings 清理。

#### `RT-026` [S1] AccessPlanPairingDrawer 对 failed_terminal 提供假重试按钮，并硬编码版本与 MCP 域名
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：回执队列中已终态失败（failed_terminal）的条目在 UI 上显示“离线队列待重试”并提供可点击“立即重试”按钮，但 flushDue() 永久跳过该状态；同时自动化版本硬编码 v1.0.0、多项直接显示原始 item.slug；挂载器硬编码 https://mcp.sagegogo.com/${trimmed} 且自动合成每日 09:00 编排。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:L502-L518]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-receipt-queue.ts:L504-L504]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:L346-L404]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L355-L355]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:L487-L492]
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:L502-L518]：failed_terminal 仍标“离线队列待重试”并启用重试按钮
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-receipt-queue.ts:L504-L504]：flushDue() 永久跳过 failed_terminal
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:L346-L404]：展示原始 slug 且自动化硬编码 v1.0.0
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L355-L355]：硬编码 https://mcp.sagegogo.com/${trimmed}
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:L487-L492]：自动合成每日 09:00 Store Plan 自动化
- **修复建议**：区分可重试与终态失败（终态提示原因与人工处理路径），展示本地化名称与真实版本号；MCP URL 与自动化节奏改为由服务端 plan item 显式下发。

#### `RT-027` [S1] 18/27 AP/AR 错误码（叠加官方审签共 20/29）缺卖家文案映射，且 OFFICIAL_REVIEW_PUBLISH_REQUIRED HTTP 403/409 冲突
- **目标仓**：`Sanbao`, `Sage-2.0`, `Sage-Native-soul` ｜ **需补运行时契约**：是
- **运行时症状**：sage-error-codes-v1.json 仅保存开发者向 when 描述，reason-copy.ts 缺失 18 个 AP/AR 码与 Official 码的卖家中文指引（异常时透传生冷英文码）；且 OFFICIAL_REVIEW_PUBLISH_REQUIRED 在契约与 Sanbao 客户端均为 HTTP 409，store_v2_access.py 却返回 403。
- **代码证据**：[Sage-Native-soul@2442814d | docs/contracts/registries/sage-error-codes-v1.json:L1-L20]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L68-L68]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L747-L753]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/reason-copy.ts:L1-L60]
  - [Sage-Native-soul@2442814d | docs/contracts/registries/sage-error-codes-v1.json:L1-L20]：131 条注册码中仅含 developer-facing when 字段（27 条 AP/AR 码 18 条未映射）
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L68-L68]：OFFICIAL_REVIEW_PUBLISH_REQUIRED 映射为 409
  - [Sage-2.0@cc834664 | backend/store_v2_access.py:L747-L753]：实际返回 HTTP 403
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/reason-copy.ts:L1-L60]：缺失 EXPLICIT_GAP_NOT_MOUNTABLE / OFFICIAL_REVIEW_PUBLISH_REQUIRED 等映射
- **修复建议**：统一 OFFICIAL_REVIEW_PUBLISH_REQUIRED 为 HTTP 409（或同步修订契约）；在 sage-error-codes-v1.json 中扩展 seller_copy_zh / seller_copy_en / next_step_action 并生成客户端映射。

### 链 4/5.2b · 桌面核心闭环与本机混沌 (`desktop_core_loop`)

#### `RT-028` [S1] 收件页 triage 忽略/已处理仅存 React 内存；user-sentiment-analysis 双仓发布状态分叉
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：卖家在收件页标记忽略或已处理后重启应用即复原；同时 user-sentiment-analysis 在 Sanbao 本地目录标为 released，在 Store V2 注册表 DB 中仍为 preparing，造成跨端认知撕裂。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/matter/matter-partition-page.tsx:L249-L262]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/store-workflow-catalog.ts:L194-L284]、[Sage-2.0@cc834664 | backend/store_v2_registry.py:L190-L190]
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/matter/matter-partition-page.tsx:L249-L262]：ignoredIds / handledIds 仅存 React useState
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/store-workflow-catalog.ts:L194-L284]：user-sentiment-analysis 在本地标为 live/released
  - [Sage-2.0@cc834664 | backend/store_v2_registry.py:L190-L190]：Store V2 DB 中同一工作流仍标 preparing
- **修复建议**：将收件 triage 状态持久化至本地 SQLite/0600 JSON；建立单源供给状态同步测试，禁止双仓对同一工作流发布态各执一词。

#### `RT-029` [S1] 9 状态 Matter / 8 阶段 Ticket（STG-01..08）未驱动桌面端运行时，VOC 与 Shopify 草稿需人工衔接
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：全仓 apps/sage-shell/src/ 对 STG-01..08 与 9 态/8 阶段枚举零命中，运行时实际驱动 6 阶段 BusinessMatterStage 与 4 态 DomainTicketState；且 VOC 云端运行不自动产出 storefront-draft.json。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/domain/business-matter.ts:L26-L43]、[Sanbao@d634ccfd | apps/sage-shell/src/main/matter/matter-lifecycle-events.ts:L53-L100]、[Sanbao@d634ccfd | apps/sage-shell/src/main/domain/types.ts:L85-L85]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/storefront-service-bridge.ts:L1-L80]
  - [Sanbao@d634ccfd | apps/sage-shell/src/domain/business-matter.ts:L26-L43]：6 阶段 BusinessMatterStage 定义
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/matter/matter-lifecycle-events.ts:L53-L100]：生命周期事件基于 6 阶段运转
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/types.ts:L85-L85]：4 态 DomainTicketState 定义
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/storefront-service-bridge.ts:L1-L80]：依赖手工/工作区 storefront-draft.json 输入
- **修复建议**：要么将宪法层状态机收敛回实际可落地的 6 阶段/4 态模型，要么补齐显式映射表与 VOC→storefront-draft.json 自动交接器。

#### `RT-030` [S1] 首发席位被工具策略锁死无法调用四大核算器，升级档案跳过挂载且内联回落旧版公式
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：AGT-006/007/009 等“产品与创新”席位被分配 workspace-authoring（无核算器分类且无 bash），其技能声明的 requiredCalculators 调用在 Host/whitelist 层被拦截；同时升级用户档案因 runtime-capabilities-store.ts:276 存在即跳过自动挂载，commerce-session-bridge.ts 仍内联调用带默认估算值的旧版 commerce_margin_calc。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:L24-L94]、[Sanbao@d634ccfd | apps/sage-shell/src/host/bridge-endpoints.ts:L368-L383]、[Sanbao@d634ccfd | apps/sage-shell/src/main/session/expert-capability-whitelist.ts:L355-L368]、[Sanbao@d634ccfd | apps/sage-shell/src/product/experts/cold-start-skill-bodies-launch.ts:L9-L26]、[Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L276-L276]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:L389-L404]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce-mcp-server.ts:L42-L46]
  - [Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:L24-L94]：产品/经营/品牌/服务分配 workspace-authoring，无核算器白名单
  - [Sanbao@d634ccfd | apps/sage-shell/src/host/bridge-endpoints.ts:L368-L383]：严格按 allowedCats 校验并拦截核算器调用
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/session/expert-capability-whitelist.ts:L355-L368]：第二道白名单同步拦截
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/experts/cold-start-skill-bodies-launch.ts:L9-L26]：技能显式声明 requiredCalculators
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L276-L276]：任意配置文件已存在即跳过自动初始化挂载
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:L389-L404]：内联自动调用旧版 commerce_margin_calc
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce-mcp-server.ts:L42-L46]：旧核算器含 1.8 / 4.5 等默认估算值
- **修复建议**：为首发席位策略精确授予其技能声明的四大确定性核算器只读工具权限；修复升级档案幂等补挂载逻辑；下线旧版带默认估算值的内联回落。

#### `RT-031` [S1] ShellHostProcess 无崩溃自动重启与卡死看门狗，单次故障即永久锁死
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：Host 子进程仅在 main/index.ts:129 单次实例化；崩溃或 invalidateSnapshot 后 this.terminal = true 永久锁死，单次调用超时仅 reject Promise 不重建子进程，卖家必须彻底重启整个桌面应用。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L112-L160]、[Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L189-L195]、[Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L631-L666]、[Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L129-L129]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L112-L160]：单次生命周期状态定义，无 supervisor 重启
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L189-L195]：启动一次并锁定组成
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L631-L666]：invalidateSnapshot 永久置 terminal=true
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L129-L129]：全局仅实例化一次 ShellHostProcess
- **修复建议**：为 Host 引入带退避上限（如 3 次）的守护拉起与心跳卡死检测，重建时复用既有 runStartupOrphanRecovery 收敛在途写操作（autoResend: false）。

#### `RT-032` [S1] macOS safeStorage Keychain 瞬时拒绝或锁屏即隔离销毁有效会话 Vault
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：token-vault-persistence.ts 在 decryptString() 抛出任意异常时都会立即调用 quarantineCorruptFile()，导致 Keychain 瞬时点击“拒绝”或系统钥匙串锁定时销毁本可恢复的有效 session-vault.sealed.v1，迫使卖家重新登录（与保留原文件的 sealed-credential-store.ts 不一致）。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/authority/token-vault-persistence.ts:L227-L234]、[Sanbao@d634ccfd | apps/sage-shell/src/main/authority/sealed-credential-store.ts:L216-L218]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/token-vault-persistence.ts:L227-L234]：任意 decryptString() 抛错均隔离销毁 Vault 文件
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/sealed-credential-store.ts:L216-L218]：对照：保留原文件不误隔离
- **修复建议**：仅在密文头/JSON 结构确定损坏时隔离；遇钥匙串拒绝或不可用错误保留原文件并弹出中文重试指引。

#### `RT-033` [S1] D-83 诊断包导出过薄（缺 detail/日志），且 3/10 项自检恒为 unknown
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：诊断包虽保证 100% 本地零外发，但导出 JSON 仅包含 {checkId, label, state}（丢弃 detail、不含任何脱敏日志或崩溃记录），且 main-boot-resilience.ts 漏传 knowledgeBaseCount/connectorCount/automationRuleCount，导致 3 项启动检查恒为 unknown。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/diagnostics-export-section.tsx:L140-L176]、[Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:L36-L41]、[Sanbao@d634ccfd | apps/sage-shell/src/main/main-boot-resilience.ts:L67-L78]
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/diagnostics-export-section.tsx:L140-L176]：导出 JSON 剥离 detail 且不含日志内容
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:L36-L41]：仅清点文件名/mtime/bytes
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/main-boot-resilience.ts:L67-L78]：漏传三项计数导致 3/10 检查恒 unknown
- **修复建议**：补齐 3 项计数值并打包脱敏后 detail 与最近尾行日志/崩溃摘要（保持全路径脱敏与本地导出）。

#### `RT-043` [S2] .xlsx 原子回写缺跨进程锁与台账失败补偿；诊断脱敏正则仅剥离行首路径
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：excel-diff-engine.ts 在校验 SHA-256 至重命名之间无建议锁/mtime 检查，且 appendLedger 失败时已替换文件不会自动回滚（originalTargets 仅驻留内存）；scrubMachinePath 正则仅匹配行首 /Users|home/。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:L593-L643]、[Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:L49-L51]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:L593-L643]：无建议锁，appendLedger 失败后未自动回滚
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:L49-L51]：scrubMachinePath 仅剥离行首用户目录前缀
- **修复建议**：增加 mtime 二次校验与 appendLedger 失败回滚补偿，将路径脱敏正则升级为全局匹配。

### 链 5.1/5.2a · 卖家卫生与云端开闸混沌 (`ux_copy_and_golive`)

#### `RT-008` [S0] settings.py 硬编码 3 个商业化总闸为 False（忽略 compose 环境变量）且占位价锁死发布
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：即便运维在 compose.store.yaml 注入开关，backend/settings.py 仍硬编码 BILLING_RENEWAL_CHARGING_ENABLED、STORE_WORKFLOW_LIVE_CHARGE_ENABLED、BILLING_SEAT_PURCHASE_ENABLED 为 False，生产永远无法开闸扣费；叠加 store_catalog.PRICES 占位价触发 409 GATE_PRICING_PLACEHOLDER_BLOCKED，所有工作流均无法上线。
- **代码证据**：[Sage-2.0@cc834664 | backend/settings.py:L199-L199]、[Sage-2.0@cc834664 | backend/settings.py:L245-L245]、[Sage-2.0@cc834664 | backend/settings.py:L313-L313]、[Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store.yaml:L16-L16]、[Sage-2.0@cc834664 | backend/store_internal_official.py:L792-L800]、[Sage-2.0@cc834664 | backend/store_catalog.py:L12-L88]
  - [Sage-2.0@cc834664 | backend/settings.py:L199-L199]：BILLING_RENEWAL_CHARGING_ENABLED = False
  - [Sage-2.0@cc834664 | backend/settings.py:L245-L245]：STORE_WORKFLOW_LIVE_CHARGE_ENABLED = False
  - [Sage-2.0@cc834664 | backend/settings.py:L313-L313]：BILLING_SEAT_PURCHASE_ENABLED = False
  - [Sage-2.0@cc834664 | drafts/restricted-deploy/compose.store.yaml:L16-L16]：overlay 透传开关变量但未绑定至 live charge
  - [Sage-2.0@cc834664 | backend/store_internal_official.py:L792-L800]：占位价阻断官方发布（409 GATE_PRICING_PLACEHOLDER_BLOCKED）
  - [Sage-2.0@cc834664 | backend/store_catalog.py:L12-L88]：多项工作流仍保留占位定价
- **修复建议**：商业化开关改为显式受控环境变量读取（默认仍为 False fail-closed），并补齐经审批的正式商品价表与开闸检查清单。

#### `RT-034` [S1] 公开下载页虚假宣称 “Store AccessPlan Ed25519 验签挂载”
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：src/desktop-release.json 注入 download.html 的发布说明宣称 AccessPlan 采用 Ed25519 验签挂载，而实际 AccessPlan 信封使用 hmac-sha256（仅 .sagepack 知识包采用 Ed25519）。
- **代码证据**：[Sage-2.0@cc834664 | src/desktop-release.json:L7-L8]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L608-L608]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-store-access-plan.ts:L21-L21]
  - [Sage-2.0@cc834664 | src/desktop-release.json:L7-L8]：对外文案宣称 'Store AccessPlan Ed25519 验签挂载'
  - [Sage-2.0@cc834664 | backend/store_v2_access.py:L608-L608]：AccessPlan 信封实际签名为 hmac-sha256
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-store-access-plan.ts:L21-L21]：客户端零私钥仅校验摘要，信封算法标注 hmac-sha256
- **修复建议**：将公开下载页文案修正为面向卖家的准确描述（如“受签名保护的配置包安全校验挂载”），消除对加密算法的误导性陈述。

#### `RT-035` [S1] 支付宝与微信支付回调对 paid_at 零时钟偏移容忍（快 1 秒即 400 丢单）
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：两路真实支付回调均严格校验 dispatched_at <= paid_at <= timezone.now()（0 秒容差）；生产环境一旦 PSP 时钟快于容器 UTC 哪怕 1 秒，已验签的真实收款回调将被拒绝返回 HTTP 400。
- **代码证据**：[Sage-2.0@cc834664 | backend/payments.py:L679-L682]、[Sage-2.0@cc834664 | backend/payments.py:L1000-L1001]、[Sage-2.0@cc834664 | backend/payments.py:L1039-L1040]
  - [Sage-2.0@cc834664 | backend/payments.py:L679-L682]：零偏移严格区间校验
  - [Sage-2.0@cc834664 | backend/payments.py:L1000-L1001]：支付宝回调路径受控
  - [Sage-2.0@cc834664 | backend/payments.py:L1039-L1040]：回调时间校验无 skew 窗口
- **修复建议**：引入受控时钟偏移容忍窗口（例如 +/- 300s 并记录告警指标），且强制配置 NTP 同步监控。

#### `RT-036` [S1] 微信支付回调重放若 paid_at 略有差异则返回 500 RECEIPT_CONFLICT
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：_persist_confirmed_payment 仅对 channel == 'alipay' 放宽重放 paid_at 不一致；微信渠道重试若携带不同时间戳将报错 500，破坏微信侧幂等重推预期。
- **代码证据**：[Sage-2.0@cc834664 | backend/commerce/billing.py:L1600-L1608]、[Sage-2.0@cc834664 | backend/commerce/billing.py:L1754-L1760]
  - [Sage-2.0@cc834664 | backend/commerce/billing.py:L1600-L1608]：仅对 alipay 放宽 paid_at 差异
  - [Sage-2.0@cc834664 | backend/commerce/billing.py:L1754-L1760]：微信重放不一致抛出 RECEIPT_CONFLICT
- **修复建议**：在金额、币种、订单号与交易号均完全一致的前提下，对微信重放同样保持幂等返回 200 并记录时间戳偏差审计日志。

#### `RT-037` [S1] D-72 吊销残留窗口：在线空闲达令牌 TTL，断网降级可达 24h 离线主权模式
- **目标仓**：`Sanbao`, `Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：服务端每次请求均同步查询 DesktopTokenRevocation（<=1s 生效）；但桌面端 ensureFresh() 在本地未过期时不主动探测服务端，且刷新遇网络不可达时降级进入 24 小时内存离线主权会话。
- **代码证据**：[Sage-2.0@cc834664 | backend/desktop_auth.py:L135-L155]、[Sanbao@d634ccfd | apps/sage-shell/src/main/authority/identity-session-manager.ts:L63-L86]、[Sanbao@d634ccfd | apps/sage-shell/src/main/authority/identity-session-manager.ts:L128-L128]、[Sanbao@d634ccfd | apps/sage-shell/src/main/authority/offline-sovereignty.ts:L21-L65]
  - [Sage-2.0@cc834664 | backend/desktop_auth.py:L135-L155]：服务端每请求同步校验吊销表
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/identity-session-manager.ts:L63-L86]：刷新失败触发离线降级路径
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/identity-session-manager.ts:L128-L128]：!expired(material) 时直接返回 fresh 不探活
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/offline-sovereignty.ts:L21-L65]：OFFLINE_SOVEREIGN_TTL_MS = 24h
- **修复建议**：缩短离线主权窗口或在敏感云端操作/定期心跳时强制在线复核吊销状态，在产品文档中明确宣示离线边界。

#### `RT-038` [S1] Store 扣费/取消/验收动作后桌面端额度 UI 缓存不失效
- **目标仓**：`Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：触发 store-start/store-cancel/store-accept/store-appeal 后未失效或刷新 billing-account-state.v1.json 的 cachedBillingByAccountId，sage-readout.ts 持续显示旧余额直到用户手动刷新。
- **代码证据**：[Sanbao@d634ccfd | apps/sage-shell/src/main/settings/sage-readout.ts:L195-L195]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-session-service.ts:L586-L591]
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/sage-readout.ts:L195-L195]：直接读取 cachedBillingByAccountId
  - [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-session-service.ts:L586-L591]：Store 扣费/变更后未刷新余额缓存
- **修复建议**：在所有变更额度的 Store 动作成功后自动触发一次静默余额刷新或置脏标记。

#### `RT-044` [S2] 卖家可见界面大量泄漏内部术语并绕过全部 24 条 D04-05 正则（Store 中文 68 处 + Sanbao）
- **目标仓**：`Sage-2.0`, `Sanbao` ｜ **需补运行时契约**：是
- **运行时症状**：现行 D04-05 规则仅扫描内部代号，漏网大量卖家完全无法理解的枚举/加密/协议/波次词汇：explicit_gap、partial_blocked、read_only、UNKNOWN_PENDING_VERIFY、HMAC-SHA256、PKCE S256、RFC 8707、OAuth 2.1、desktop.store、波 1/波 2、ABI、WO-108、tenant isolation、SYN0000101 等。
- **代码证据**：[Sage-2.0@cc834664 | web-store/src/locales/discover.messages.ts:L39-L222]、[Sage-2.0@cc834664 | web-store/src/locales/governance.messages.ts:L26-L291]、[Sage-2.0@cc834664 | web-store/src/locales/routes.messages.ts:L170-L336]、[Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L431-L503]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/extensions-market.tsx:L181-L218]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/mcp-form-v2.tsx:L213-L251]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:L59-L296]
  - [Sage-2.0@cc834664 | web-store/src/locales/discover.messages.ts:L39-L222]：出现 '波 2 显式缺口'、'波 1 / 波 2'、'L0-L1' 等术语
  - [Sage-2.0@cc834664 | web-store/src/locales/governance.messages.ts:L26-L291]：出现 read_only / partial_blocked / WO-108 / FOLLOW/EXTEND/INDEPENDENT
  - [Sage-2.0@cc834664 | web-store/src/locales/routes.messages.ts:L170-L336]：出现 HMAC-SHA256 / SHA-256 / OAuth 2.0 / desktop.store
  - [Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L431-L503]：直接暴露 offlineEnvelopeJson 与 item.reasonCode
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/extensions-market.tsx:L181-L218]：暴露 Streamable HTTP / Authorization (Bearer token) / OAuth 2.1
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/mcp-form-v2.tsx:L213-L251]：暴露 PKCE S256 / RFC 8707 / OAuth Client ID
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:L59-L296]：暴露 partial_blocked / desktop.store / SHA-256 / 原始 slug
- **修复建议**：在 sage-d04-05-seller-sanitization-v1.json 增补上述正则并将检查门禁挂至编译后的 web-store 与 apps/sage-shell/src/product/ 产物扫描，所有技术字段默认折叠于高级详情内。

#### `RT-045` [S2] 现行 24 条 D04-05 正则在源码内仍有直接命中（MCP/JSON-RPC、席位 ID 与遗留 BVS）
- **目标仓**：`Sage-2.0`, `Sanbao` ｜ **需补运行时契约**：否
- **运行时症状**：Store locales 直接命中 31 处 RULE-INTERNAL-PROTOCOL-JARGON（MCP/JSON-RPC）；Sanbao 命中 16+2 处专家/管理席位 ID；未引用的遗留文件 src/pages/catalog-data.js 仍保留 339 处席位 ID 与 34 处 BVS-* 代号。
- **代码证据**：[Sage-2.0@cc834664 | web-store/src/locales/device-console.messages.ts:L10-L242]、[Sage-2.0@cc834664 | src/pages/catalog-data.js:L8-L460]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/store-run-contract.ts:L279-L283]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/appearance-live-preview.tsx:L22-L24]
  - [Sage-2.0@cc834664 | web-store/src/locales/device-console.messages.ts:L10-L242]：多处直接渲染 MCP / JSON-RPC
  - [Sage-2.0@cc834664 | src/pages/catalog-data.js:L8-L460]：遗留未引用文件含大量席位 ID 与 BVS-* 代号
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/store-run-contract.ts:L279-L283]：产品目录中直接保留席位 ID
  - [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/appearance-live-preview.tsx:L22-L24]：演示文案含管理/专家席位 ID
- **修复建议**：清理或移出遗留未引用 catalog-data.js，将用户可见处的 MCP/JSON-RPC 与席位代号替换为卖家可理解的功能描述。

#### `RT-046` [S2] 生产支付宝回调路由复用 alipay_sandbox_webhook 并写入 sandbox-callback: 前缀
- **目标仓**：`Sage-2.0` ｜ **需补运行时契约**：否
- **运行时症状**：线上路由 api/payments/webhooks/alipay 调用 alipay_sandbox_webhook，落库 event_key 带 sandbox-callback: 前缀（功能上被 ENVIRONMENT == 'test' 内部覆盖，但误导运维排障与财务审计取证）。
- **代码证据**：[Sage-2.0@cc834664 | backend/urls.py:L29-L29]、[Sage-2.0@cc834664 | backend/payments.py:L936-L1044]
  - [Sage-2.0@cc834664 | backend/urls.py:L29-L29]：生产支付宝路由指向 alipay_sandbox_webhook
  - [Sage-2.0@cc834664 | backend/payments.py:L936-L1044]：写入 event_key = 'sandbox-callback:' + hash
- **修复建议**：拆分或重命名为环境无关的 alipay_webhook，并按真实环境写入 live-callback: / sandbox-callback: 前缀。

### 反向校准 `Sage-Native-soul` (`soul_reverse_calibration`)

#### `RT-047` [S2] 6 份关键物理运行时契约在 Sage-Native-soul/docs/contracts/ 完全缺位
- **目标仓**：`Sage-Native-soul` ｜ **需补运行时契约**：是
- **运行时症状**：docs/contracts/ 36 份契约零命中 sage://、latest-mac、artifacts/<slug>、egress-allowlist、seller_copy_zh，导致跨仓各写各的并直接诱发 RT-002/003/006/007/014/027 等断链。
- **代码证据**：[Sage-Native-soul@2442814d | docs/contracts/README.md:L19-L19]、[Sage-Native-soul@2442814d | docs/contracts/sage-access-plan-v1.schema.json:L162-L176]、[Sage-Native-soul@2442814d | docs/contracts/registries/sage-error-codes-v1.json:L1-L20]
  - [Sage-Native-soul@2442814d | docs/contracts/README.md:L19-L19]：登记 36 份受锁契约，均未涵盖以下 6 项物理传输契约
  - [Sage-Native-soul@2442814d | docs/contracts/sage-access-plan-v1.schema.json:L162-L176]：仅定义 ArtifactDelivery 描述符，缺拉取信封、403/409 状态与密钥轮转规则
  - [Sage-Native-soul@2442814d | docs/contracts/registries/sage-error-codes-v1.json:L1-L20]：缺少面向卖家的双语文案与下一步动作字段
- **修复建议**：新增 6 份轻量级 Tier-1 运行时契约：sage-deeplink-uri-v1、sage-desktop-update-feed-v1、sage-ingress-routing-contract-v1、sage-artifact-bundle-v1、sage-egress-allowlist-v1，并扩展 sage-error-codes-v1 卖家文案字段。

#### `RT-048` [S2] 工程宪法存在过度设计与文档计数漂移（README 36 vs 14→18，脚本逾 4,300 行）
- **目标仓**：`Sage-Native-soul` ｜ **需补运行时契约**：否
- **运行时症状**：docs/contracts/README.md 同文件内 L19 写 36 份而 L72 仍描述 14→18 份；scripts/ 累计逾 4,300 行校对脚本（含 HTML 蓝图同步 749 行）；当生产仅 1 个已发布工作流时，contracts-pin 却强锁 108 能力、138 工作包、117 分类并在静态前端暴露 7 维门禁灯与三层版本号。
- **代码证据**：[Sage-Native-soul@2442814d | docs/contracts/README.md:L19-L72]、[Sage-Native-soul@2442814d | scripts/check-contracts.mjs:L1-L20]、[Sage-Native-soul@2442814d | scripts/sync_prd_blueprint_html.py:L1-L20]
  - [Sage-Native-soul@2442814d | docs/contracts/README.md:L19-L72]：L19 标注 36 份文件，L72 仍残留 14 → 18 份旧描述
  - [Sage-Native-soul@2442814d | scripts/check-contracts.mjs:L1-L20]：832L 主校验脚本
  - [Sage-Native-soul@2442814d | scripts/sync_prd_blueprint_html.py:L1-L20]：437L 非运行时 HTML 蓝图同步脚本
- **修复建议**：拆分 Tier-1 运行时契约锁（约 8 份真正被代码解析的 wire schema）与 Tier-2 规划目录（不阻塞发版）；下线 HTML 蓝图同步冗余，卖家视图在 v0.3.0 收敛为“可用 / 准备中 / 需要处理”三态。

---

## ④ 反向校准 `Sage-Native-soul` 工程宪法

### A. 漏锁的 6 份真实物理运行时契约（当前 `docs/contracts/` 零命中）

| 缺失契约 | 跨仓真实摩擦证据 | 建议落盘契约 |
|---|---|---|
| `sage://` 深链 URI Schema | 后端/主进程只认 `sage://store/access-plan?code=`，旧抽屉生成 `sage://workflows/<slug>`（`RT-002`），冷启动仅派发队尾（`RT-024`） | `sage-deeplink-uri-v1.schema.json`（scheme、允许路径、单参数正则、队列 drain 与兜底抑制） |
| `/releases/latest-mac.json` 更新源 | `auto-updater.ts` 硬编码默认 URL，仅输出 `.zip` 元数据导致 `download.html` 升版丢校验和/体积（`RT-014`） | `sage-desktop-update-feed-v1.schema.json`（`version`/`url`/`sha256`/`dmg_*`/`min_os`/`notes`） |
| Nginx Header 透传与域名重定向 | `docker-nginx.conf` 默认剥离 `Authorization` 且 `35s`，`store-nginx.conf` `65s`，`store.sagegogo.com` `301` 破坏预检与发现（`RT-006`/`RT-021`） | `sage-ingress-routing-contract-v1.md` + fixture（canonical origin、308 策略、CORS、超时与缓冲） |
| `/artifacts/<slug>` 签名包交付信封 | `sage-access-plan-v1.schema.json:L162-L176` 仅含描述符，未锁拉取信封、`403` vs `409` 状态及 Ed25519 密钥轮转（`RT-003`/`RT-027`） | 扩展 `sage-access-plan-v1.schema.json` (`v1.1`) 或新增 `sage-artifact-bundle-v1.schema.json` |
| `egress` 出站域名白名单注册表 | 域名散落代码字面量，默认白名单遗漏 `api.deepseek.com` / `ca.luteos.com` / 客户 `revocation_endpoint`（`RT-007`） | `registries/sage-egress-allowlist-v1.json` |
| 错误码 → 卖家双语文案映射 | `sage-error-codes-v1.json` 仅存 dev `when`，18/27 AP/AR 码在 `reason-copy.ts` 缺映射（`RT-027`） | 扩展 `sage-error-codes-v1.json`：`seller_copy_zh`、`seller_copy_en`、`next_step_action` |

### B. 过度设计与复杂度减负（Ceremony vs Value）

1. **文档自相矛盾与冗余脚本瘦身**：`docs/contracts/README.md` L19 标注 **36** 份受锁契约，而 L72 仍残留 **14 → 18**；`scripts/` 累计逾 **4,300** 行校对脚本（含 `check-contracts.mjs` 832L、`check-trace-chain.mjs` 672L、`soul_gate_checks.py` 642L、`sync_prd_blueprint_html.py` 437L、`prd_blueprint_parsers.py` 312L、`gate_soul_constitution.py` 293L、`check-governance-ledger.py` 252L、`build_pages_site.py` 245L）。**减负**：下线非运行时 HTML 蓝图同步，将 README 表格改为单一源自动生成。
2. **拆分层级锁（Tier-1 Runtime vs Tier-2 Planning）**：在 `AccessPlanView` 尚发假单、Store DB 8 条工作流全为 `preparing` 的阶段，将 138 工作包 / 117 分类 / 108 能力跟踪与 311 行台账全部放入同一发布阻断锁内收益极低。**减负**：仅将 ~8 份真实被代码解析的 wire schema 保留在 Tier-1 发版阻断锁，规划类目录移入非阻断 Tier-2（延至 Wave 3/4）。
3. **收敛卖家端复杂心智模型**：静态 `v0.3.0` 向卖家直接暴露“7 维门禁灯 + 三层版本号 + `FOLLOW/EXTEND/INDEPENDENT` + 6 步不可合一退出矩阵 + `WO-108`”。**减负**：默认收敛为 **可用 / 准备中（可登记需求） / 需要处理** 三态，技术明细放入折叠区。
4. **重平衡 `D04-05` 扫描靶心**：24 条旧正则过度关注内部文档代号（`BVS-01`、`P-10`），漏放真正面向卖家的 `UNKNOWN_PENDING_VERIFY`、`HMAC-SHA256`、`PKCE`、`desktop.store`、`partial_blocked`、`波 2`。**减负**：将 CI 扫描前移至编译后的 `web-store` 与 `apps/sage-shell/src/product/` 用户可见产物。

---

## ⑤ 三层落地执行路线

### 第一层：不改契约立即可修（按 `S0 → S1 → S2`）
- **S0（上线前必清）**：
  1. `RT-004`：为控制台 API Key 吊销/轮换接通真实后端 API，禁止本地假更新。
  2. `RT-001`：修复 `AccessPlanView` POST payload（补 `operating_scope`、去 `target_version`）并停止吞错拉起假单。
  3. `RT-005`：`desktop_auth.py` 改用标准 `phone_number_verified`、`+` 归一化及透传 `agreement_version`。
  4. `RT-008`：`settings.py` 三个商业总闸改为显式受控 env（默认 False），备齐正式价表。
- **S1（稳定性与账务一致性）**：
  - Store：`RT-010`（`validity_days`）、`RT-011`（`GET` + `validity_days`）、`RT-012`（透传下载 URL）、`RT-013`（清除静默假闭环）、`RT-023`（回执轮询 + 兜底抑制）、`RT-034`（修正 `Ed25519` 文案）、`RT-035`/`RT-036`（支付时钟偏移容忍与微信重放幂等）。
  - Desktop：`RT-015`（updater 监听器清理）、`RT-016`/`RT-017`/`RT-018`（接通 `session-purge` 与主体绑定防串账）、`RT-019`（企业账户治理透传）、`RT-020`（`access_token.exp`）、`RT-024`/`RT-025`/`RT-026`（冷启动队列 drain、完整回滚、终态按钮禁用）、`RT-028`（收件 triage 持久化与双仓状态同步）、`RT-030`（核算器策略放开与升级补挂载）、`RT-031`（Host 守护重启）、`RT-032`（Keychain 瞬时拒绝保留 Vault）、`RT-033`（诊断包补齐 `detail` 与计数）、`RT-038`（额度自动刷新）。
- **S2（体验卫生）**：`RT-039`–`RT-043`、`RT-045`–`RT-046`、`RT-048`。

### 第二层：需补跨端运行时契约
1. `sage-deeplink-uri-v1.schema.json` → 彻底消除 `RT-002` 与跨端深链语义漂移。
2. `sage-desktop-update-feed-v1.schema.json` → 根治 `RT-014` 自动更新升版丢校验和/体积。
3. `sage-ingress-routing-contract-v1.md` → 锁定 `RT-006` / `RT-021` 的统一 canonical origin、308/CORS 与超时基线。
4. `sage-artifact-bundle-v1.schema.json`（或 `sage-access-plan-v1.1`）→ 锁定 `RT-003` / `RT-027` 的拉取信封、`409` 状态码与 Ed25519 密钥轮转。
5. `registries/sage-egress-allowlist-v1.json` → 统一 `RT-007` 的出站代理域名清单。
6. 扩展 `sage-error-codes-v1.json` 与 `sage-d04-05-seller-sanitization-v1.json` → 根治 `RT-027` / `RT-044`。

### 第三层：上线前真机 / 生产人工演练清单
- [ ] **真实 macOS Keychain 去 mock 演练**：在未传 `--use-mock-keychain` 的签名公证版 `Sage.app` 上重跑 `root-ownership-matrix`，验证钥匙串点击“拒绝”与锁屏解锁后 `session-vault.sealed.v1` 不被误隔离（闭环 `RT-009` / `RT-032`）。
- [ ] **真实 PSP 回调时钟偏移与重放演练**：使用沙箱/小额真实支付宝与微信回调，注入 `+10s` 时钟偏移与不同 `paid_at` 重放，验证不报 `400`/`500` 且账务仅入账一次（闭环 `RT-035` / `RT-036`）。
- [ ] **真实跨账号切换与吊销演练**：在同一台 Mac / 同一 `$SAGE_ROOT` 上执行账号 A 登录 → 离线登记 → 扣费 → 登出 → 账号 B 登录，确认零余额/账户/队列串账，并核验 `D-72` 吊销后在线探活与离线提示（闭环 `RT-016`–`RT-018` / `RT-037`）。
- [ ] **真实 Nginx 经由 `store.sagegogo.com` 联调**：在生产等价双层 Nginx 上逐条测通 `OPTIONS` 预检、`/.well-known/*`、`/mcp/v1`（含 >35s 长推理）、`/api/desktop/*` Bearer 透传与 `egress:3128` 访问 DeepSeek/评审 MCP（闭环 `RT-006` / `RT-007` / `RT-021` / `RT-022`）。
- [ ] **冷/热双模式 `sage://` 深链与完整挂载回滚演练**：应用关闭态连续唤起 2 条真实签名 `AccessPlan`，验证不丢单、不误弹 3.5s 兜底、网页端实时回读 `AccessReceipt`，以及强制失败时 `retainSafe=false` 全量 5 类资产回滚（闭环 `RT-001` / `RT-023`–`RT-025`）。
- [ ] **Host 强杀与诊断包演练**：运行时 `kill -9` Host 子进程验证自动拉起与孤儿写操作 `timeout_unknown` 收敛，并人工检查导出的 `D-83` 诊断包零凭据泄漏、10/10 状态明确（闭环 `RT-031` / `RT-033`）。
