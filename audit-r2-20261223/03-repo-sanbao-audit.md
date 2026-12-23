# Sanbao（`Sage.app`）单仓深度审计报告（R2 · 2026-12-23）

> **审计边界（4-Bucket 物理隔离）**：本报告仅审计 **`Sanbao` 仓内部桌面产品、运行态、安全边界、文案卫生、门禁与打包配置**（`SANBAO-01..SANBAO-22` 均为无需云端 API 或 `Sage-Native-soul` 契约变更即可单仓独立落地的改进项）。涉及 `Sage-2.0` 后端或 `Sage-Native-soul` 契约的跨仓接缝已物理剥离至文末「跨仓接缝备注」，不计入本仓修复清单。
>
> **引用锚点规范**：所有事实陈述均锚定 `[Sanbao@d634ccfd | path/to/file:Lstart-Lend]`，并在交付前经自动化脚本校验文件路径与行号范围真实有效。

---

## 0. Step 0 基线与 `aa53fb8d..d634ccfd` 增量摸底

| 检查项 | 实测读数 | 证据锚点 |
| --- | --- | --- |
| 远端仓库 | `origin https://github.com/zjgulai/Sanbao.git` | `git remote -v` |
| 当前 HEAD | `d634ccfde7cdfa5a132ea54b35274d8a20d7a91a`（tag `v0.3.0`，工作区干净） | `git rev-parse HEAD` / `git status --short` |
| 活跃/相关远端分支 | `origin/main`（HEAD）、`origin/feat/store-workflows @ e9f9e686`（D5.1–D5.6）、`origin/feat/sage-ui-admission-batches-20261206`、`origin/feat/store-cross-repo-alignment`、`origin/feat/wave0-foundation`、`origin/fix/store-p0` | `git branch -a` |
| 跨仓契约锁 | Epoch `1.3`，`soul_commit = 049ea001141b409ede03a11242c32ca57ab09bc6`，`pin_state = pinned`（36 份契约摘要） | [Sanbao@d634ccfd | contracts-pin.json:1-10] |
| 打包产品真源 | `Sage` / `com.lute.sage` / `0.3.0` build `1` / `arm64` / `electron 43.3.0` / `Developer ID` + `hardenedRuntime: true` + `appSandbox: false` + `notarized: true` | [Sanbao@d634ccfd | packaging-sage/product.json:1-27] |
| 仓内版本号分散漂移 | 根 `package.json` 为 `"2.0.0"`、`apps/sage-shell/package.json` 为 `"0.1.11"`、仅 `packaging-sage/product.json` 为 `"0.3.0"` | [Sanbao@d634ccfd | package.json:1-5] · [Sanbao@d634ccfd | apps/sage-shell/package.json:1-5] · [Sanbao@d634ccfd | packaging-sage/product.json:1-6] |
| 路由矩阵规模核验 | `route-skeleton.ts` 实有 `106` 个 `^const SAGE_.*_PATH` 常量，`route-authority-matrix.json` 记录 `denominator.expected = 106`、方法×路径明细 `routes.length = 119`（`ADR-0707` 笼统写作“106/106 路由零新增”） | [Sanbao@d634ccfd | apps/sage-shell/src/appservice/route-authority-matrix.json:1-10] · [Sanbao@d634ccfd | docs/adr/ADR-0707.md:31-31] |

### `aa53fb8d..d634ccfd` 真实增量（2 个提交，33 文件，+1552 / -176）

1. **`ADR-0707` 与 `v0.3.0` 正式公证 GA 签发**（`90dcf071` → `d634ccfd`）：记录了版本升至 `0.3.0`、`Sage.app` 与 `Sage-0.3.0-arm64.dmg` 双公证装订与证据晋级 [Sanbao@d634ccfd | docs/adr/ADR-0707.md:19-31]。
2. **`assets/sage/manifest.json` 发布门禁翻转**：`scripts/generate-sage-assets.mjs` 将 `approval.rights/trademark/visual` 由 `unapproved` 翻转为 `approved`（`approvedBy: "Jian Zhou"`、`approvedAt: "2026-12-23T10:01:16.772Z"`），将 `releaseGate.status` 从 `blocked` 改为 `unblocked`，并更新校验逻辑为强制要求 `approved` + 合法 UTC ISO 时间戳 [Sanbao@d634ccfd | scripts/generate-sage-assets.mjs:263-322]。
3. **`root-ownership-matrix.mjs` 引入 `--use-mock-keychain` 且 `allCriteriaVerified: false` 却 `passed: true`**：验收脚本在传入 `--use-mock-keychain` 时会向签名 `Sage.app` 注入 Chromium `--use-mock-keychain` 参数，绕过真实 macOS Keychain 授权弹窗路径 [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:46-47] · [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:189-191]；实测证据 JSON 汇总为 `verified: 6 / partial: 16 / gap: 0`，`allCriteriaVerified: false`，但 `passed` 仅绑定 `artifactValid` 仍返回 `true` [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:744-745] · [Sanbao@d634ccfd | docs/evidence/2026-12-23-signed-0-3-0-root-ownership-matrix.json:503-523]。
4. **`desktop-live-check.mjs` 放宽写请求白名单与锁定中文语言门控**：
   - `phaseWritePaths.baseline` 从仅允许 `['/.sage/search']` 放宽为 5 条路径（新增 `/.sage/settings`、`/.sage/session/attempt-status`、`/.sage/model-config`、`/.sage/credentials`）；`knowledge` 阶段新增 `/.sage/settings` [Sanbao@d634ccfd | apps/sage-shell/test/support/desktop-live-check.mjs:57-63]。
   - 因 `i18n.english-pack` 状态为 `deferred`，`first-save` 阶段不再验证英文保存，改为锁定 `zh` 并断言 `option[value="en"]` 为 disabled [Sanbao@d634ccfd | apps/sage-shell/test/support/desktop-live-check.mjs:763-799] · [Sanbao@d634ccfd | apps/sage-shell/src/product/feature-gate.ts:104-112]。

---

## 1. 桌面左侧 8 大导航面 + 设置/账号页「真闭环 vs 伪实现」X 光评级

> **IPC 架构基线（零 `preload`）**：渲染进程运行在 `nodeIntegration: false`、`contextIsolation: true`、`sandbox: true`、`webSecurity: true` 沙箱中 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/window.ts:24-31]，**无 `preload` IPC 桥**，所有服务请求统一走自定义协议 `dsh-app://app/.sage/*`（`corsEnabled: false`），由 `caller-gate.ts` 借助 `webRequest` 一次性 nonce 校验调用源，再经主进程 `handleSageServiceRequest` 路由并转发至 FD-5 `ShellHostProcess` 或主进程存储 [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:98-103] · [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:1260-1288] · [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/caller-gate.ts:1-13]。

| 导航面（侧栏分组） | 评级 | 渲染入口 | 主链路与重启持久化实况 | 关键缺口 / 诚实注记 |
| --- | --- | --- | --- | --- |
| **工作流**（工作） | `HALF-WIRED` | `WorkflowsPane` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflows-pane.tsx:87-95] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:225-244] | 本地工作流目录与需求登记持久化至 `$SAGE_ROOT/commerce/store-signups.v1.json` / `store-workflows-cache.v1.json`（`0600` 原子写，重启保留）；云端执行依赖 Store OIDC Bearer 与个人账号 | `store-signups.v1.json` 缺少 `(issuer, subject)` 归属绑定；详情抽屉遗留 `sage://workflows/<slug>` 拼接 |
| **进行中**（工作） | `REAL-E2E` | `MatterPartitionPage`（`page="in-progress"`） [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/matter/matter-partition-page.tsx:200-200] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:323-334] | 绑定 `state.matterList`、`activeContext` 与 `business-matter-event-store` / SQLite 台账；重启后通过 `runStartupOrphanRecovery` 恢复孤儿会话状态 | 仅本地任务与流状态全闭环；云端 Store Run 生命周期依赖远端同步且成功后不主动刷新 Credits 缓存 |
| **收件**（工作） | `REAL-E2E` | `MatterPartitionPage`（`page="action"`） [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:300-322] | 审批动作直连 `answerDesktopApproval` → 主进程审批中继，刷新状态视图；收件监听与待办落盘重启可恢复 | 审批仅针对当前激活 `session` 的 `pendingApprovalsByMatter` 注入，跨多个未激活会话的待审批项需进入对应会话处理 |
| **成果**（工作） | `REAL-E2E` | `MatterPartitionPage`（`page="acceptance"`） [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:335-357] | 支持产物打开、恢复、升级为自动化（带 seed 跳「自动化」页）以及 `.xlsx` 单元格 Diff 原子回写与备份撤销 | `automationModalContext.workflowOptions` 硬编码仅含 `user-sentiment-analysis` 单项；`.xlsx` 回写无文件咨询锁 |
| **专家**（资源） | `HALF-WIRED` | `ExpertsPage` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/experts/experts.tsx:56-56] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:184-224] | 53 席位名录与 256×256 `.webp` 本地头像真实加载；自建专家 `USR-*` 与团队 `TEAM-*` 持久化至本地目录，交办时将专家/技能/知识库写入草稿与会话绑定 | **`AGT-006/007/009`（及 `AGT-044`）工具策略拦截自身 `requiredCalculators`**，共 20 份冷启动技能受阻 |
| **知识中心**（资源） | `REAL-E2E` | `KnowledgePage` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/knowledge/observed-pages.tsx:132-132] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:285-299] | 本地知识库索引 `$SAGE_ROOT/knowledge/bases/index.json`（`0600` 明文）+ 双 FTS5 SQLite RAG + 六层权限交集守卫（`knowledge-intersection-guard.ts`），重启可重建并保留 | 静态存储仍为 `0600` 明文 JSON（无静态加密决策）；外部 MCP 知识库依赖 `cordis.local.patch.yml` 自动初始化 |
| **扩展**（资源） | `HALF-WIRED` | `ExtensionsPage` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/extensions-page.tsx:50-50] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:245-284] | 本机技能导入（含 `.sage-builtin-skill` 标记防覆盖）、连接器登记与 MCP 表单真实落盘；`AccessPlan` 配对抽屉走主进程验签预览与显式确认 | `AccessPlan` 存在多处 UX/回滚缺陷（`failed_terminal` 假重试按钮、硬编码 `v1.0.0`、原始 `slug`、回滚遗漏 KB/专家/连接器）；冷启动深链丢旧队列 |
| **自动化**（资源） | `REAL-E2E` | `AutomationPage` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/knowledge/observed-pages.tsx:308-308] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:460-496] | 本地 cron/调度规则、Playbook 编排、文件监听与 Webhook 触发均由主进程 `automationWiring` 驱动并落盘持久化 | 通用桌面键鼠接管 `automation.computer-use` 按设计为 `EXPLICIT-GATED`（`deferred`） |
| **设置 / 账号与用量** | `EXPLICIT-GATED`（混合 `HALF-WIRED`） | `DesktopSettingsView` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/settings-view.tsx:128-128] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:421-459] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:497-500] | 本机外观偏好、模型路由、凭证（Keychain `safeStorage`）、诊断导出与 Squirrel 自更新均已接线 | 英文包 `i18n.english-pack`、企业管理面 `enterprise.admin-panes`、多人共享 `workspace.member-sharing` 为 `deferred`；云配额/充值发票/云流水/邮件通知为 `cloud-pending` [Sanbao@d634ccfd | apps/sage-shell/src/product/feature-gate.ts:33-112]；诊断包 3/10 项恒为 `unknown` |

侧栏 8 项导航与顺序真源见 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/desktop-sidebar-shell.tsx:32-42] 及分组渲染 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/sidebar-nav-groups.tsx:33-74]。

---

## 2. 核心经营引擎、专家技能与四大确定性核算器挂载真态

### 2.1 经营事项状态机与流式生命周期
- **6 阶段 `BusinessMatterStage`**：`domain/business-matter.ts` 已定义 `created` / `evidence` / `running` 等 6 阶段事件回放状态机 [Sanbao@d634ccfd | apps/sage-shell/src/domain/business-matter.ts:26-29] · [Sanbao@d634ccfd | apps/sage-shell/src/domain/business-matter.ts:414-420] · [Sanbao@d634ccfd | apps/sage-shell/src/domain/business-matter.ts:876-879]。
- **4 态 `DomainTicketState`**：`'pending' | 'confirmed' | 'running' | 'ended'` [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/types.ts:85-106]。

### 2.2 53 席位 + 94 份 `SKILL.md` 落盘与工具策略自锁（重大发现）
- Host 启动时通过 `builtin-skills-materializer.ts` 将 94 份净室 `SKILL.md` 幂等物化至 `$SAGE_ROOT/harness/skills/<skillId>/SKILL.md` 并写入 `.sage-builtin-skill` 标记 [Sanbao@d634ccfd | apps/sage-shell/src/host/builtin-skills-materializer.ts:1-25]；对话桥 `commerce-session-bridge.ts` 仅在显式选择技能时加载 `SKILL.md` 正文并生成 `sage.skills.load_receipt` 回执（未提供正文时诚实标注 `仅声明未提供正文`） [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:331-362] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:638-663]。
- **策略阻断 Defect（实测 20 / 71 份冷启动 M2 技能被自身席位策略拦截）**：
  - `expert-tool-policy-core.ts` 将「产品与创新」（`AGT-006..AGT-013`）映射为 `workspace-authoring`，其 `allowedCategories` 仅含 `['read', 'grep', 'glob', 'write', 'edit', 'web_fetch', 'mcp']`，**不含任何确定性核算器类别**；将「财务与合规」（`AGT-040..AGT-044`）映射为 `read-only-advisory`，**缺少** `gross_margin_breakeven_roas`、`first_leg_dimensional_freight`、`tiered_1688_procurement_quote` [Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:24-62] · [Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:85-109]。
  - 逐行比对 `cold-start-skill-bodies-*.ts`（共 71 份技能）实测命中 **4 个席位 / 20 份技能**被自身工具策略拦截：
    - `AGT-006`（`产品与创新 / workspace-authoring`）：**6 份**技能被拦截（缺 `gross_margin_breakeven_roas`、`listing_compliance_threshold`） [Sanbao@d634ccfd | apps/sage-shell/src/product/experts/cold-start-skill-bodies-launch.ts:12-22]
    - `AGT-007`（`产品与创新 / workspace-authoring`）：**6 份**技能被拦截（全部 4 类核算器均缺） [Sanbao@d634ccfd | apps/sage-shell/src/product/experts/cold-start-skill-bodies-launch.ts:10-25]
    - `AGT-009`（`产品与创新 / workspace-authoring`）：**6 份**技能被拦截（全部 4 类核算器均缺） [Sanbao@d634ccfd | apps/sage-shell/src/product/experts/cold-start-skill-bodies-launch.ts:9-26]
    - `AGT-044`（`财务与合规 / read-only-advisory`）：**2 份**技能被拦截（`cross-border-category-feasibility`、`p2s-ai-product-safety-certification`，缺毛利/头程/1688 报价核算器） [Sanbao@d634ccfd | apps/sage-shell/src/product/experts/cold-start-skill-bodies-expansion.ts:12-22]

### 2.3 MCP 算子自动初始化遗漏旧 Profile & 旧算子硬编码默认值注入
- **升级用户跳过 MCP 自动初始化**：`ensureRuntimeCapabilitiesPatchInitializedSync` 在 `main/index.ts:1405` 启动时调用，但只要 `runtime-capabilities.json` **或** `cordis.local.patch.yml` 任一文件已存在即直接 `return false` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:273-285] · [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:1404-1405]。升级用户或曾写过其他补丁行的存量 Profile 将永久缺失 `sage-commerce-operators` 与 `sage-knowledge-recall` 自动挂载。
- **自动触发旧版 `commerce_margin_calc` 并注入硬编码假设参数**：`commerce-session-bridge.ts` 在检测到 `$` + `¥` + 汇率正则时自动调用旧版 `commerce_margin_calc`（而非 `BigInt` 定点无默认值的 `gross_margin_breakeven_roas`），仅传 `salePriceUsd`、`unitCostCny`、`fxUsdToCny` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:389-404]；而 `commerce-operator-service.ts` 对缺失参数静默回退至硬编码默认值 `firstLegFreightUsd ?? '1.8'`、`fbaFeeUsd ?? '4.5'`、`platformReferralRate ?? '0.15'`、`returnAllowanceRate ?? '0.04'`、`adAcosRate ?? '0.15'` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-operator-service.ts:137-145]，违背「缺参数必须显式返回待补充、禁止默认估值」的原则。

### 2.4 双七维门禁落地差异（`GATE-RUN-7D` vs `GATE-ADM-7D`）
- `GATE-RUN-7D` 运行就绪七维向量已实装并写入 `capability-registry.ts`。
- `GATE-ADM-7D`（`CapabilityFactRecord` 静态准入七维记录）在 `apps/sage-shell/src` 中命中 **0 处**；对应档案 `docs/evidence/dev-00/WP-D08-10.md` 明确注明「在李梁书面签认 PASS 前不新增 `capability-facts.ts`」 [Sanbao@d634ccfd | docs/evidence/dev-00/WP-D08-10.md:39-51]。

### 2.5 六层本地 KB 双 FTS5 SQLite RAG 与 `.xlsx` 单元格 Diff 原子写回
- **双 FTS5 索引**：`memory-recall.ts` 维护增量 FTS5 表 `recall` [Sanbao@d634ccfd | apps/sage-shell/src/main/memory/memory-recall.ts:415-415] · [Sanbao@d634ccfd | apps/sage-shell/src/main/memory/memory-recall.ts:568-568]；`recall-index-sqlite.ts` 维护可重建派生 FTS5 表 `recall_fts` [Sanbao@d634ccfd | apps/sage-shell/src/persistence/recall-index-sqlite.ts:139-141]。本地知识库索引 `index.json` 为 `0600` 明文 JSON [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/knowledge-store.ts:6-13]，检索前经 `knowledge-intersection-guard.ts` 执行六层权限交集检查 [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/session-kb-context.ts:29-44]。
- **`.xlsx` 原子写回边界缺口（`excel-diff-engine.ts`）**：
  - 已实现 SHA-256 校验与 `0600` 备份 [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:591-630]，但从校验 `originalSha256`（597 行）到执行 `atomicReplace0600`（633 行）之间存在**无咨询文件锁的 TOCTOU 窗口**（外部 Excel 在此期间保存会被静默覆盖）。
  - **台账写入失败不回滚**：`atomicReplace0600` 成功后调用 `appendLedger`（643 行）或回滚时调用 `writeLedgerRecords`（965 行），若台账写入返回 `'unavailable'`，目标 `.xlsx` 已被修改且**无自动回滚恢复** [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:633-666] · [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:949-973]。

---

## 3. 三层进程架构稳定性、本地数据安全与打包配置

### 3.1 `Electron main <-> ShellHostProcess` 生命周期与无自愈
- **单发终态、无崩溃自动重启、无挂死看门狗**：`ShellHostProcess` 在 `invalidateSnapshot()` 中一旦置位 `this.terminal = true`，即永久不可复用（`start()` 直接 reject `host lifecycle cannot be reused`） [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:141-141] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:192-195] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:631-642]。进程异常退出、pipe 断开或 IPC `disconnect` 后无自动重启退避策略，也无针对 `ready` / 请求响应超时的 hang watchdog [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:250-271]。
- 停止路径具备 `SIGTERM` → `SIGKILL` 阶梯清理与 `stopWithFacts` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:318-360]；启动阶段挂载 `runStartupOrphanRecovery` 回收上次异常遗留的孤儿尝试 [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:375-375] · [Sanbao@d634ccfd | apps/sage-shell/src/main/session/startup-orphan-recovery.ts:309-314]。

### 3.2 本地密钥保险箱、跨账号污染与 OIDC / 治理客户端缺陷
1. **Keychain 瞬态 "Deny" 误销毁合法 `session-vault.sealed.v1`（P0）**：`token-vault-persistence.ts` 在 `input.cipher.decryptString(buf)` 抛出任何异常时（包括用户在 macOS Keychain 弹窗点击“拒绝”或系统临时锁定），无差别调用 `quarantineCorruptFile(input.filePath)` 将合法密文文件隔离移除，导致登录态被永久销毁 [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/token-vault-persistence.ts:226-234]。
2. **本地跨账号数据串漏 + `purgeSessionResidue` 100% 死代码（P0）**：
   - `billing-account-state.v1.json` 持久化结构 `PersistedBillingAccountDocument` 无 `(issuer, subject)` 属主字段 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/billing-account-store.ts:41-50]。
   - `store-signups.v1.json` 持久化结构 `PersistedSignupsLedgerDocument` 无 `(issuer, subject)` 属主字段，同一 `$SAGE_ROOT` 切换账号时，`queued_local` 需求登记存在被新账号 `flushPendingSignups` 冒名上报的风险 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:108-126]。
   - `purgeSessionResidue` 仅在 `session-purge.ts` 定义，全仓 `src/` 零调用（100% 死代码） [Sanbao@d634ccfd | apps/sage-shell/src/main/security/session-purge.ts:65-65]。
3. **`oidc-adapter.ts` 错误采用 `id_token.exp` 作为会话过期时间（P1）**：登录入库时 `expiresAt` 写入 `new Date(claims.exp * 1000).toISOString()`，即 `id_token` 的 `exp`，而非 `access_token` 的 `exp` 或响应中的 `expires_in` [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/oidc-adapter.ts:292-302]。
4. **`desktop-governance-client.ts` 硬锁定 `personal` 账号（P1）**：`resolveAccount()` 仅过滤 `account.kind === 'personal'`，存在多个个人账号即拒绝 `store-account-selection-required`，不支持切换企业/组织计费主体 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-governance-client.ts:205-217]。

### 3.3 自更新器、协议边界、诊断包与文档漂移
1. **`auto-updater.ts` 三项缺陷（P1）**：
   - `stageVerifiedArchive` 每次重试均对 `nativeUpdater` 重复调用 `.on('update-downloaded', ...)` 与 `.on('error', ...)`，未移除旧监听器导致内存与回调泄漏 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:980-994]。
   - 同上 `stageVerifiedArchive` 未监听 `update-not-available`，Squirrel 判定无更新时 Promise 永久挂起 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:980-994]。
   - `fetchManifestJson` 与 `streamDownloadArchiveToDisk` 硬要求 `res.statusCode === 200`，未处理 HTTP `301/302/307/308` 重定向 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:420-423] · [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:473-476]。
2. **`dsh-app://app` 自定义协议与安全边界**：整体设计严谨（`corsEnabled: false`、零 `preload`、一次性 nonce `caller-gate`、`shouldGateIdentity` 返回结构化拒绝） [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:100-103] · [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:1260-1284]，但 `dsh-app://app` 身份拒绝仍使用 HTTP `200` 携带 `{ code: 'identity-*' }` JSON 体，依赖前端解析，易被通用 HTTP 监控误判为成功。
3. **`D-83` 诊断包导出过薄（P2）**：
   - `createDiagnosticsWiring` 未传入 `knowledgeBaseCount`、`connectorCount`、`automationRuleCount`，导致 10 项检查中固定 **3 项恒为 `unknown`** [Sanbao@d634ccfd | apps/sage-shell/src/main/main-boot-resilience.ts:67-78] · [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:108-126]。
   - 仅导出日志文件元数据清单（名称/mtime/字节数），**不含脱敏日志正文尾段** [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:36-41]。
   - `scrubMachinePath` 仅脱敏 `^\/(?:Users|home)\/[^/]+` 前缀，不处理内嵌路径或非 home 卷路径（如 `/private/var/folders/...`） [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:49-51]。
4. **文档与契约内部漂移（P2）**：
   - `2026-12-12-stitch-27-surface-contract.json` 头部 `online.projectId` 为 `"11167952065278097692"`、`designMdRepoBytes: 60243` vs `designMdOnlineBytes: 57843`，而同文件 `authority` 段仍写着旧项目号 `projects/9802098687329149060` [Sanbao@d634ccfd | docs/specs/2026-12-12-stitch-27-surface-contract.json:13-35]。
   - `docs/evidence/dev-00/WP-D01-06.md` YAML 头 `status: proposed`，正文第 2 节却称已完成 `D-78` 证据闭环 [Sanbao@d634ccfd | docs/evidence/dev-00/WP-D01-06.md:1-31]。
   - `docs/adr/ADR-0687.md` D5 仍钉在旧基准 `Sage-Native-soul @ ce84a87` 与 `18` 份契约（实际 `contracts-pin.json` 已升至 Epoch `1.3` @ `049ea001`、36 份契约） [Sanbao@d634ccfd | docs/adr/ADR-0687.md:61-65] · [Sanbao@d634ccfd | contracts-pin.json:1-10]。
   - `docs/adr/ADR-0688.md` 描述 `W2-2a` 黄金向量为 `6 正 + 7 反`（需与最新核算器套件口径核对并在后续修正索引）。

---

## 4. 桌面卖家交互体验、文案卫生与 `pnpm run gate` 盲区

### 4.1 首启无模型 Key 摩擦
- 首次引导第 2 步 `OnboardingPage` 嵌入 `InstanceCredentialCard`（默认仅主推内置 DeepSeek 官方 Key 配置），若卖家使用其他模型服务需点击次要链接「使用其他模型服务」直接结束整个引导跳转「设置 › 模型」 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/onboarding-page.tsx:238-253] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/home-guide.ts:1-12]。若跳过配置进入首页，未配置提示卡仅在 `catalogDefault` 为内置 DeepSeek 或空时出现，自定义默认路由但缺少凭证时的提示逻辑需依赖 `modelRoutes.list()` 二次读取。

### 4.2 `apps/sage-shell/src/product/**` 卖家可见工程术语泄漏（实测 46+ 处）
除 `overseas-commerce-engine.ts` 直接输出 `$SAGE_ROOT 0700/0600` [Sanbao@d634ccfd | apps/sage-shell/src/product/commerce/overseas-commerce-engine.ts:773-773] 外，扫描 `src/product/app/desktop/**/*.tsx` 命中 **46 行**含中文且携带工程术语的文案（典型示例）：
- **数据根 / 0600 / 幂等写入 / SHA-256**：
  - `enterprise-pane.tsx:255-256`、`settings-profile-pane.tsx:524-528`、`settings-sandbox-companions-pane.tsx:350-363`（直接向卖家展示“数据根归属与权限封印”“0600 已封印”） [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/settings-profile-pane.tsx:524-528]
  - `access-plan-pairing-drawer.tsx:223`（“幂等写入本机数据根”）、`306`（“本地数据根”）、`380/494/522-523/547`（“7 维门禁”及原始 `item.slug`） [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:223-224] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:380-383]
  - `excel-diff-panel.tsx:227-231`（“SHA-256 完整校验”） [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/windows/excel-diff-panel.tsx:227-231]
- **内部代号与协议术语**：
  - `Magpie`（`settings-models-controls.tsx:313,326`、`settings-models-pane.tsx:338`）
  - `Ultra Review` / `Dreams` / `WakerFlow`（`desktop-composer.tsx:217,223,256`）
  - `Bearer`（`extensions-market.tsx:181,186,218`）· `OAuth 2.1 · PKCE S256 · RFC 8707`（`mcp-form-v2.tsx:488`）· `SKILL.md`（`page-secondary-views.tsx:256`、`extensions-page-sections.tsx:36,157`）

### 4.3 抽屉、深链、回滚与缓存一致性 Defect 清单
1. **`workflow-detail-drawer.tsx` 遗留旧协议拼接**：`item.connectUri ?? \`sage://workflows/${item.slug}\`` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflow-detail-drawer.tsx:84-84]。
2. **`AccessPlanPairingDrawer` 三项 UI 伪态/硬编码**：
   - 渲染原始 `item.slug` / `slug` 作为组件主标题 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:346-346] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:379-379] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:404-404]；
   - 自动化列表版本号硬编码 `v1.0.0` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:382-382]；
   - 回执同步状态判断为 `receiptSync?.syncState !== 'synced'`，导致即使处于 **`failed_terminal`** 仍展示可点击的「立即重试」假按钮 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:508-518]。
3. **冷启动深链丢旧队列 + Hook 丢弃返回值**：
   - `store-deeplink-intake.ts` 的 `bindRuntime()` 仅派发 `pendingQueue[pendingQueue.length - 1]!`，丢弃此前入队的其他冷启动深链 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:265-283]。
   - `useStoreAccessPlanDeepLink` 调用 `void readPendingStoreAccessPlan()` 直接丢弃返回值，依赖 `window.__SAGE_PENDING_STORE_ACCESS_PLAN__` 或 `CustomEvent` 注入 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/use-access-plan-deeplink.ts:58-94]。
4. **`access-plan-coordinator.ts` 死分支与不完整回滚**：
   - `overallState` 的 `else { overallState = 'unknown' }` 分支在逻辑上永远不可达（前一支 `anyRequiredUnready || retainedSafeAny || anyItemUnready` 完备覆盖 `if` 的否定域） [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:474-482]。
   - 当 `retainSafe === false && anyRequiredUnready` 时，仅回滚 `newlyInstalledSkills` 与 `newlyCreatedPlaybookRefs`，**未回滚**本轮新建的知识库（`knowledgeBaseIdBySlug`）、挂载的专家（`mountedExpertIdsBySlug`）、预注册连接器（`ensurePendingConnectorPreRegistered`），且后续仍继续写入自动化规则 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:463-472] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:506-535]。
5. **Store 操作后 Credits 缓存陈旧**：`cloud-commerce-session-service.ts` 执行 `store-start` / `store-cancel` / `store-accept` / `store-appeal` 成功后直接返回 run 投影，**未触发 Credits 余额缓存失效或重刷** [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-session-service.ts:718-728]。

### 4.4 `pnpm run gate` / `gate:full` / Stitch 视觉守卫盲区
1. **`stitch-visual-parity.mjs` 仅做离线哈希复核**：文件头明确声明「不现场渲染、不调 Chrome/Electron；不把历史截图当作当前产品全部视觉状态的证明」——仅校验 `2026-12-16` 历史 PNG 与 summary 摘要自洽，无法发现新 commit 引入的视觉回归 [Sanbao@d634ccfd | scripts/gates/stitch-visual-parity.mjs:1-14]。
2. **`gate-ui-terminology.mjs` 词表盲区**：`FORBIDDEN_TERMS` 未覆盖 `数据根`、`0600 已封印`、`幂等写入`、`7 维门禁`、`SHA-256`、`Magpie`、`WakerFlow`、`Ultra Review`、`Dreams`、`Bearer`、`PKCE`、`SKILL.md`、`slug` 及运行时拼装的字符串，故上述 46+ 处泄漏全部绕过门禁 [Sanbao@d634ccfd | scripts/gates/gate-ui-terminology.mjs:39-57]。
3. **`quick` 模式跳过实机静置探针**：`sage-idle-render` 仅在 `modes: ['full']` 运行，`quick` 模式仅输出 skip [Sanbao@d634ccfd | scripts/gate.mjs:178-184]；且 `root-ownership-matrix.mjs` 中 `passed` 仅看 `artifactValid` 而不要求 `allCriteriaVerified`（当前 `6/22` verified 亦为 `passed: true`） [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:744-745]。

---

## 5. 本仓专属独立建议清单（Sanbao Only：`SANBAO-01..SANBAO-22`）

> 所有项均为 **`Sanbao` 单仓可独立交付修复**，不依赖 `Sage-2.0` 云端 API 或 `Sage-Native-soul` 契约修改。

### P0（上线安全与核心可用性阻断）

| ID | area | runtime_tier | 问题与单仓独立修复方案 | 关键锚点 |
| --- | --- | --- | --- | --- |
| `SANBAO-01` | `security_packaging_ux` | `main-host` | **区分 Keychain 拒权与密文损坏**：`token-vault-persistence.ts` 在 `decryptString` 抛错时禁止直接 `quarantineCorruptFile` 销毁合法 `session-vault.sealed.v1`；保留原文件并返 `cipher-unavailable`（或 `keychain-denied`）引导用户重试授权。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/token-vault-persistence.ts:226-234] |
| `SANBAO-02` | `security_packaging_ux` | `main-host` | **为账本与需求登记补齐 `(issuer, subject)` 属主绑定并接线 `purgeSessionResidue`**：在 `billing-account-state.v1.json`、`store-signups.v1.json` 写入 `ownerKey = (issuer, subject)`，切换账号时隔离读写与 `flushPendingSignups`，并在登出/换号流中真实调用 `purgeSessionResidue`。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/billing-account-store.ts:41-50] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:122-126] · [Sanbao@d634ccfd | apps/sage-shell/src/main/security/session-purge.ts:65-65] |
| `SANBAO-03` | `main_host_runtime` | `main-host` | **解除 `AGT-006/007/009` 与 `AGT-044` 对自身 `requiredCalculators` 的工具策略拦截**：按 `cold-start-skill-bodies-*.ts` 实际依赖为「产品与创新」/「财务与合规」受控开放对应只读确定性核算器类别，并补单测防回归。 | [Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:24-62] · [Sanbao@d634ccfd | apps/sage-shell/src/product/experts/cold-start-skill-bodies-launch.ts:9-26] · [Sanbao@d634ccfd | apps/sage-shell/src/product/experts/cold-start-skill-bodies-expansion.ts:12-22] |
| `SANBAO-04` | `main_host_runtime` | `main-host` | **移除 `commerce-session-bridge.ts` 自动调用旧版硬编码默认值 `commerce_margin_calc`**：切换为 `BigInt` 定点无默认值的 `gross_margin_breakeven_roas`，参数不足时返回 `待补充`，消除静默估算幻觉。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:389-404] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-operator-service.ts:137-145] |
| `SANBAO-05` | `main_host_runtime` | `main-host` | **升级 Profile 幂等补齐内置 MCP 算子行**：改造 `ensureRuntimeCapabilitiesPatchInitializedSync`，即使 `capFile` 或 `patchFile` 已存在，只要缺少内置 `sage-commerce-operators` / `sage-knowledge-recall` 且用户未显式禁用，即安全合并追加（保留既有用户行）。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:273-285] |

### P1（可靠性、一致性与核心体验）

| ID | area | runtime_tier | 问题与单仓独立修复方案 | 关键锚点 |
| --- | --- | --- | --- | --- |
| `SANBAO-06` | `main_host_runtime` | `main-host` | **为 `ShellHostProcess` 增加崩溃退避自动重启与挂死看门狗**：在主进程外包一层 Host Supervisor（区分主动 stop 与意外退出），并添加 `ready`/长请求心跳看门狗，避免单次崩溃导致应用永久不可用。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:192-195] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:631-642] |
| `SANBAO-07` | `main_host_runtime` | `main-host` | **修复 `.xlsx` 写回 TOCTOU 咨询锁与 `appendLedger` 失败回滚**：在 `confirm()` 与 `rollbackWritebackSnapshot()` 中加同目录锁文件，或在 `rename` 前核对 inode/mtime；台账写入失败时立即用 `0600` 备份原子回滚原文件并返错。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:591-666] · [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:949-973] |
| `SANBAO-08` | `security_packaging_ux` | `main-host` | **修正 `oidc-adapter.ts` 会话过期时间来源**：改为读取 `access_token` JWS 内的 `exp`（或响应 `expires_in`）并取与 `id_token.exp` 中更短的合理值，防止访问令牌已过期但本地仍视作有效。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/oidc-adapter.ts:292-302] |
| `SANBAO-09` | `main_host_runtime` | `main-host` | **修复 `auto-updater.ts` 监听器泄漏、缺失 `update-not-available` 与 HTTP 301/302 重定向**：改用 `once` / `finally` 清理 `nativeUpdater` 监听，补监听 `update-not-available`，并在 `openValidatedRequest` 内支持最多 3 跳且逐跳重跑 `validateUpdateFeedUrl` 的安全重定向。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:420-423] · [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:473-476] · [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:980-994] |
| `SANBAO-10` | `main_host_runtime` | `main-host` | **补全 `AccessPlan` `retainSafe=false` 全资源回滚并删除死分支**：回滚时同步清理新建 KB、挂载专家与预注册连接器，阻断失败计划写入自动化规则；移除 `overallState` 不可达的 `'unknown'` 死分支。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:463-482] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:506-535] |
| `SANBAO-11` | `surface_e2e_wiring` | `renderer` | **修复 `AccessPlanPairingDrawer` 假重试、硬编码 `v1.0.0` 与原始 `slug`**：`syncState === 'failed_terminal'` 时隐藏或禁用「立即重试」并给出终态指引；从契约读取真实自动化版本；将 `item.slug` 映射为中文展示名。 | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:346-383] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:508-518] |
| `SANBAO-12` | `surface_e2e_wiring` | `main-renderer` | **修复冷启动深链丢旧队列与 Hook 丢弃返回值**：`bindRuntime()` 按 FIFO 逐条排空 `pendingQueue`；`useStoreAccessPlanDeepLink` 消费 `readPendingStoreAccessPlan()` 返回值作为挂载兜底。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:265-283] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/use-access-plan-deeplink.ts:58-94] |
| `SANBAO-13` | `surface_e2e_wiring` | `main-renderer` | **`store-start/cancel/accept/appeal` 后强制失效/重刷 Credits 缓存**：在 `cloud-commerce-session-service.ts` 成功分支触发账号额度重拉或标记缓存脏状态，避免卖家看到旧余额。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-session-service.ts:718-728] |
| `SANBAO-14` | `security_packaging_ux` | `main-host` | **`desktop-governance-client.ts` 移除硬锁定 `personal` 账号**：改为注入当前激活 `billingAccountId`（与 Store 客户端共享同一计费上下文，默认回退 `personal`）。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-governance-client.ts:205-217] |

### P2（文案卫生、诊断质量、门禁与文档对齐）

| ID | area | runtime_tier | 问题与单仓独立修复方案 | 关键锚点 |
| --- | --- | --- | --- | --- |
| `SANBAO-15` | `security_packaging_ux` | `renderer` | **清理卖家可见工程术语并扩充 `gate-ui-terminology.mjs` 词表**：将 `数据根`、`0600 已封印`、`幂等写入`、`7 维门禁`、`SHA-256`、`Magpie`、`WakerFlow`、`Ultra Review`、`Dreams`、`Bearer`、`PKCE`、`SKILL.md`、`slug`、`$SAGE_ROOT` 等迁移至折叠诊断区或替换为卖家白话，并同步补入词表门禁。 | [Sanbao@d634ccfd | apps/sage-shell/src/product/commerce/overseas-commerce-engine.ts:773-773] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/settings-profile-pane.tsx:524-528] · [Sanbao@d634ccfd | scripts/gates/gate-ui-terminology.mjs:39-57] |
| `SANBAO-16` | `surface_e2e_wiring` | `renderer` | **清理 `workflow-detail-drawer.tsx` 遗留 `sage://workflows/<slug>` 回退拼接**：缺失 `connectUri` 时改为诚实提示「暂未提供外部直连地址」，禁止拼装未登记旧协议。 | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflow-detail-drawer.tsx:84-84] |
| `SANBAO-17` | `main_host_runtime` | `main-host` | **充实 `D-83` 诊断包导出与增强 `scrubMachinePath`**：从主进程注入真实 `knowledgeBaseCount`、`connectorCount`、`automationRuleCount` 消除 3 项恒 `unknown`；附加最近脱敏日志尾段；扩展 `scrubMachinePath` 覆盖 `/private/var/folders/` 与 Windows 路径及内嵌路径。 | [Sanbao@d634ccfd | apps/sage-shell/src/main/main-boot-resilience.ts:67-78] · [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:49-51] · [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:108-126] |
| `SANBAO-18` | `surface_e2e_wiring` | `renderer` | **优化无模型 Key 首启引导与成果页快捷自动化列表**：在 `OnboardingPage` 第 2 步同屏支持切换其他模型服务（而非跳过结束引导）；解除 `automationModalContext.workflowOptions` 仅含单项的硬编码。 | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/onboarding-page.tsx:238-253] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:346-351] |
| `SANBAO-19` | `security_packaging_ux` | `gate-tooling` | **收紧 `root-ownership-matrix.mjs` 通过判据与显式标注 mock keychain**：拆分 `artifactValid` 与 `releaseVerified`，禁止将 `allCriteriaVerified: false`（`6/22`）及 `--use-mock-keychain` 运行记作无条件 `passed: true`。 | [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:46-47] · [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:744-745] |
| `SANBAO-20` | `security_packaging_ux` | `gate-tooling` | **消除 `desktop-live-check.mjs` 写白名单放宽盲区**：区分只读查询与真写路由（`/.sage/settings` 仅允许 S002 引导段发生一次，不全局放行整个 `baseline` / `knowledge` 阶段）。 | [Sanbao@d634ccfd | apps/sage-shell/test/support/desktop-live-check.mjs:57-63] |
| `SANBAO-21` | `security_packaging_ux` | `docs-packaging` | **修正 4 处仓内文档与版本漂移**：① 统一 `stitch-27-surface-contract.json` 中 `9802098687329149060` vs `11167952065278097692` 项目号；② 更新 `ADR-0687` D5 至 Epoch `1.3` / 36 份契约；③ 核对并对齐 `WP-D01-06.md` YAML `status` 与正文声明；④ 明确标注 `package.json`（`2.0.0`）/`apps/sage-shell/package.json`（`0.1.11`）非出货版本或与 `packaging-sage/product.json`（`0.3.0`）同步。 | [Sanbao@d634ccfd | docs/specs/2026-12-12-stitch-27-surface-contract.json:13-35] · [Sanbao@d634ccfd | docs/adr/ADR-0687.md:61-65] · [Sanbao@d634ccfd | docs/evidence/dev-00/WP-D01-06.md:1-31] · [Sanbao@d634ccfd | apps/sage-shell/package.json:1-5] |
| `SANBAO-22` | `security_packaging_ux` | `gate-tooling` | **补齐视觉门禁实机回归提示**：在 `pnpm run gate:full` 汇总中显式标记 `stitch-visual-parity` 仅验证历史快照校验和，不替代当前构建渲染比对，避免误读为“已实时视觉验收”。 | [Sanbao@d634ccfd | scripts/gates/stitch-visual-parity.mjs:1-14] · [Sanbao@d634ccfd | scripts/gate.mjs:178-184] |

---

## 跨仓接缝备注（供 `audit-holistic` 汇总，**不计入 `SANBAO-01..22`**）

1. **`GATE-ADM-7D`（`CapabilityFactRecord`）签认依赖**：`Sanbao` 侧 `WP-D08-10.md` 等待 `DEV-00` 人工签认后方可编码，需与 `Sage-Native-soul` 准入七维字段及 `Sage-2.0` Store 上架准入对齐。
2. **多计费主体 `desktop-governance-client.ts` 与 `Sage-2.0` `X-Billing-Account` 契约**：`Sanbao` 放开非 `personal` 账号前，需与 `Sage-2.0` 确认各治理端点对企业/团队账号的权限语义。
3. **`i18n.english-pack` 多语言延期**：当前桌面锁定 `zh`，若云端 Store 后续返回英文 `name_en` / 英文错误信息，需协同决定语言切换解封时间点。
4. **`origin/feat/store-workflows @ e9f9e686` 历史分支去留**：需与跨仓主干合并状态对照，避免误合入旧版 D5.1–D5.6 代码覆盖 `main` 上的 Wave F3–F8 契约。
5. **`dsh-app://app` HTTP `200` 身份拒绝码与 `106` vs `119` 路由统计口径**：若需对外统一错误码与路由覆盖率报告，建议在 `Sage-Native-soul` 契约文档中显式区分「路径常量数（106）」与「方法×路径权限条目数（119）」。
