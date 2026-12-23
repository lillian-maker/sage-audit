# Sanbao（`Sage.app`）单仓全模块深度审计报告（R2 · V3 合并终版 · 2026-12-23）

> **审计边界（4-Bucket 物理隔离）**：本报告由 `sanbao-ui`（`D-M1..D-M8`, `D-M11`）与 `sanbao-core`（`D-M9`, `D-M10`, `D-M12`）双分片深度源码审查合并去重编制，**仅审计 `Sanbao` 单仓内部桌面产品、Host 运行时、安全边界、文案卫生、门禁与打包配置**。文末统一动作桶 `SANBAO-01..SANBAO-46` 均为无需云端 API 或 `Sage-Native-soul` 契约变更即可单仓独立落地的改进项。涉及 `Sage-2.0` 后端或 `Sage-Native-soul` 契约的跨仓接缝已物理剥离至文末「跨仓接缝备注（非规范）」，不计入 `SANBAO-*` 编号。
>
> **引用锚点规范**：所有事实陈述均锚定形如 `Sanbao@d634ccfd | path/to/file:Lstart-Lend` 的源码引用（`HEAD = d634ccfde7cdfa5a132ea54b35274d8a20d7a91a`），并经自动化脚本逐条核验文件真实存在与行号不越界。
>
> **IPC 架构基线（零 `preload`）**：渲染进程运行于 `nodeIntegration: false`、`contextIsolation: true`、`sandbox: true`、`webSecurity: true` 沙箱中 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/window.ts:L24-L31]，**无 `preload` IPC 桥**；所有服务请求统一走自定义协议 `dsh-app://app/.sage/*`（`corsEnabled: false`），由 `caller-gate.ts` 借助 `webRequest` 一次性 nonce 校验调用源，再经主进程路由至 `app-service.ts` 或 FD-3/4/5 `ShellHostProcess` [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L100-L103] · [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/caller-gate.ts:L135-L194]。

---

## 0. Step 0 基线、`aa53fb8d..d634ccfd` 增量与 `SANBAO-*` 总览

| 检查项 | 实测读数 | 证据锚点 |
| --- | --- | --- |
| 远端仓库 | `origin https://github.com/zjgulai/Sanbao.git` | `git remote -v` |
| 当前 HEAD | `d634ccfde7cdfa5a132ea54b35274d8a20d7a91a`（tag `v0.3.0`，工作区干净） | `git rev-parse HEAD` / `git status --short` |
| 跨仓契约锁 | Epoch `1.3`，`soul_commit = 049ea001141b409ede03a11242c32ca57ab09bc6`，`pin_state = pinned`（`36` 份契约摘要） | [Sanbao@d634ccfd | contracts-pin.json:L1-L15] |
| 打包产品真源 | `Sage` / `com.lute.sage` / `0.3.0` build `1` / `arm64` / `electron 43.3.0` / `Developer ID`（`KUCMBTLGS8`）+ `hardenedRuntime: true` + `appSandbox: false` + `notarized: true` | [Sanbao@d634ccfd | packaging-sage/product.json:L1-L27] |
| 公证晋级证据 | `Sage-0.3.0-arm64.dmg`（`445,186,776` B，SHA-256 `f00df929...e9e98`），绑定构建提交 `90dcf071`，Apple `Accepted` 回执 `8600009c-cb3c-4a49-b938-37301538155b` | [Sanbao@d634ccfd | docs/notes/implemented/packaging/evidence/current-release-manifest.json:L8-L41] · [Sanbao@d634ccfd | docs/notes/implemented/packaging/evidence/f00df9298fe3dc03383038cb6356771b53327a5f5a6a5d84f633888a754e9e98-3e7bf5cc260affb8/dmg-notarization-receipt.json:L1-L14] |
| 仓内版本号分散 | 根 `package.json` = `2.0.0`、`apps/sage-shell/package.json` = `0.1.11`、仅 `packaging-sage/product.json` 与 `README.md` = `0.3.0`（另 `release/` 遗留 `2.5.0.latest.json`） | [Sanbao@d634ccfd | package.json:L1-L5] · [Sanbao@d634ccfd | apps/sage-shell/package.json:L1-L5] · [Sanbao@d634ccfd | release/2.5.0.latest.json:L1-L12] |
| 路由矩阵规模核验 | `route-authority-matrix.json` 实有 `119` 条路由（`read-only: 18` / `local-system: 49` / `protected-effect: 50` / `personal-cloud: 2`），但头部 `denominator.expected` 仍停留在 `106` | [Sanbao@d634ccfd | apps/sage-shell/src/appservice/route-authority-matrix.json:L1-L20] · [Sanbao@d634ccfd | docs/adr/ADR-0707.md:L31-L31] |
| 门禁与调试壳体量 | `scripts/gates/` 含 `44` 个 `.mjs` 门禁脚本（+2 配置 JSON）；`scripts/gate.mjs` 注册 `81` 项检查；`src/web-harness/` 达 `6,513` 行 | [Sanbao@d634ccfd | scripts/gate.mjs:L170-L195] |

### `aa53fb8d..d634ccfd` 真实增量摘要（2 个提交：`90dcf071` → `d634ccfd`）

1. **`ADR-0707` 与 `v0.3.0` 正式公证 GA 签发**：版本升至 `0.3.0`，完成 `Sage.app` 与 `Sage-0.3.0-arm64.dmg` 双公证装订与证据晋级 [Sanbao@d634ccfd | docs/adr/ADR-0707.md:L27-L31]。
2. **`assets/sage/manifest.json` 发布门禁解封**：权利、商标与视觉批准态翻转为 `approved` 并解封 `releaseGate`。
3. **`root-ownership-matrix.mjs` 假绿陷阱**：传入 `--use-mock-keychain` 时绕过真实 Keychain 弹窗，且结果 `verified: 6 / partial: 16 / gap: 0`（`allCriteriaVerified: false`）仍因 `passed: artifactValid` 输出 `passed: true` [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L46-L47] · [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L744-L745] · [Sanbao@d634ccfd | docs/evidence/2026-12-23-signed-0-3-0-root-ownership-matrix.json:L503-L523]。
4. **`desktop-live-check.mjs` 写白名单放宽**：`phaseWritePaths.baseline` 放宽至 5 条路径（含 `/.sage/settings`、`/.sage/model-config`、`/.sage/credentials`），`knowledge` 阶段亦允许 `/.sage/settings` [Sanbao@d634ccfd | apps/sage-shell/test/support/desktop-live-check.mjs:L57-L63]。

### 审计发现汇总（`SANBAO-01..SANBAO-46` 单仓专属动作桶）

| 维度 | 统计分布 |
| --- | --- |
| **按严重度** | **`P0`: 10** · **`P1`: 18** · **`P2`: 18** · **合计: 46** |
| **按领域 (`area`)** | `main_host_runtime`: **21** · `security_packaging_ux`: **18** · `surface_e2e_wiring`: **7** |
| **按运行层级 (`runtime_tier`)** | `main-host`: **28** · `renderer`: **6** · `gate-tooling`: **4** · `main-renderer`: **3** · `docs-packaging`: **2** · `main-host+gate`: **2** · `renderer+gate`: **1** |
| **按方向 (`direction`)** | `user_function`: **26** · `both`: **16** · `product_research`: **4** |
| **旧号保留 vs 本轮新增** | 保留并二次实盘核实 `SANBAO-01..22`（**22 项**）+ 双分片深度挖掘新增 `SANBAO-23..46`（**24 项**） |

---

## `Sanbao` 8 大固定导航面 + 4 核心支撑面运行时真态与产品成熟度总表

> **评级口径**：`REAL-E2E`（端到端主链路真实闭环、持久化与错误路径清晰）；`HALF-WIRED`（核心骨架或部分能力真实落地，但存在关键策略阻断、升级盲区、硬编码降级或云端依赖未齐）；`STATIC-MOCK`（以静态目录/原型占位为主）；`EXPLICIT-GATED`（显式以特性开关/未配置状态拒绝执行，诚实降级）。

| 表面类别 | 导航 / 支撑面 | 模块编号 | 核心入口组件与主进程路由锚点 | 运行时真态 | 产品成熟度与关键事实摘要 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 固定导航 1 | **工作流**（`work` 组） | `D-M2` | `WorkflowsPane` / `store-workflow-catalog.ts` / `personal-cloud` 2 条路由 | `HALF-WIRED` | 10 条场景目录里仅 **2 条 `live`（可试跑）**，其余 **8 条 `coming-soon`（准备中/筹备中）**；依赖个人云配置，本地未登录时诚实降级。 |
| 固定导航 2 | **进行中**（`work` 组） | `D-M2` | `MatterPartitionPage("in-progress")` / `business-matter-event-store.ts` / `ledger-sqlite-store.ts` | `REAL-E2E` | SQLite WAL + `FULL` 双库事件溯源真实落盘；6 阶段 `BusinessMatterStage` + `delivery-accepted` / `outcome-reviewed-*` 分离严谨，但心智复杂度偏高。 |
| 固定导航 3 | **收件**（`work` 组） | `D-M3` | `MatterPartitionPage("action")` / `main-inbox-wiring.ts` / `inbox-provider-{file,feishu-ws,wecom-webhook}.ts` | `HALF-WIRED` | 文件投递与飞书 WS（手写 Protobuf `pbbp2.Frame`）真实可用；企微/钉钉仅回环监听 `127.0.0.1` 需用户自建隧道；移动审批桥 LAN 模式无 TLS 且无 OTP 限速。 |
| 固定导航 4 | **成果**（`work` 组） | `D-M4` | `MatterPartitionPage("acceptance")` / `excel-diff-engine.ts` / `formula-preserving-patcher.ts` / `artifacts.ts` | `HALF-WIRED` | 公式保护与 `tmp+fsync+rename` 原子替换真实扎实；但 `confirm()` 无建议性文件锁，且 `appendLedger` 失败后不回滚原 `.xlsx`，返回 `state:'written'` + `revisionId:null`。 |
| 固定导航 5 | **专家**（`resources` 组） | `D-M5` | `ExpertsPage` / `expert-registry.generated.ts` / `base/expert-tool-policy-core.ts` / `commerce-operator-service.ts` | `HALF-WIRED` | `3` 席 `MGT-001..003` + `50` 席 `AGT-001..050` 与 `94` 个内置 `SKILL.md` 物化完整；**但 `20/71` 冷启动技能被策略表锁死确定性算子**，旧 `commerce_margin_calc` 仍静默填入 5 项硬编码默认值。 |
| 固定导航 6 | **知识中心**（`resources` 组） | `D-M6` | `KnowledgePage` / `knowledge-intersection-guard.ts` / `recall-index-sqlite.ts` / `sagepack-bundle.ts` | `HALF-WIRED` | 六层归属三元交集与 SQLite FTS5 BM25 检索真实实现；**但 `.sagepack` 验签参数 `pinnedPublicKeyPem` 可选**，且云端挂载链路未传入固定公钥，存在自签名绕过信任风险。 |
| 固定导航 7 | **扩展**（`resources` 组） | `D-M7` | `ExtensionsPage` / `runtime-capabilities-store.ts` / `stdio-mcp-sandbox.ts` / `skill-ast-scanner.ts` | `HALF-WIRED` | 四层技能 AST 扫描、stdio 白名单环境变量与 SSRF 熔断器扎实；旧「插件」Tab 已收敛为「扩展包」；**升级用户路径因 `existsSync(capFile \|\| patchFile)` 提前返回，永远漏初始化内置 MCP 行**；市场仍为 4 条静态目录（`ADR-0477` 禁止直装）。 |
| 固定导航 8 | **自动化**（`resources` 组） | `D-M8` | `AutomationPage` / `launch-agent.ts` / `watch-source.ts` / `webhook-source.ts` / `cybernetic-patrol-engine.ts` | `HALF-WIRED` | LaunchAgent、目录监听、GitHub Webhook 与本地巡检闭环骨架真实落地；但规则变更提示依赖重启，巡检引擎空转期保持 **1 Hz SQLite 轮询**，UI 直接暴露 `(macOS LaunchAgents)` 术语。 |
| 核心支撑 1 | **壳层启动、协议与首次上手** | `D-M1` | `main/index.ts` / `route.ts` / `caller-gate.ts` / `frame-policy.ts` / `login-page.tsx` / `desktop-home-content.tsx` | `REAL-E2E` | 单帧树污染检测、`$SAGE_ROOT` 互斥锁/密钥封印与安全模式设计极其克制扎实；局部缺陷为未配置 LLM 首屏引导、登录条款非链接、试用按钮缺 `disabled={busy}` 与身份失效返回 HTTP `200`。 |
| 核心支撑 2 | **全局搜索与命令面板**（`搜索` 行） | `D-M1`/`D-M6` | `desktop-sidebar-shell.tsx` / `monitor-and-search-pages.tsx` | `REAL-E2E` | 联邦检索覆盖任务/会话/知识/专家/技能/成果/收件/页面跳转，且无活跃事项时允许设备聚合态检索（`ADR-0456`）；失败与不可用三态区分诚实。 |
| 核心支撑 3 | **移动与远程审批桥** | `D-M3` | `mobile-approval-bridge.ts` / `remote-approval-ports.ts` | `HALF-WIRED` | 远端 IM HMAC/单次令牌指纹绑定严谨；但 LAN 审批桥绑定 `0.0.0.0` 明文 HTTP 且 6 位 OTP `/pair` 零限速/零锁定。 |
| 核心支撑 4 | **设置、脱敏与本地诊断** | `D-M11` | `settings-nav-schema.ts` / `diagnostics-bundle.ts` / `main-logger.ts` / `run-telemetry.ts` / `seller-sanitization-pipeline.ts` | `REAL-E2E` | 真正零遥测（`uploadToServer: false`、本地 JSONL `0600` 轮转）；但 `scrubMachinePath` 仅匹配行首 Unix 路径，`D04-05` 正则漏掉 `Seatbelt`/`LaunchAgent`/`PKCE`/`SKILL.md` 等实现术语。 |

---

## `D-M1` 壳层启动编排、`dsh-app://` 协议边界、左侧 8 导航骨架与首次上手（Onboarding）模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - 协议与路由：`apps/sage-shell/src/main/route.ts`（16 行）、`apps/sage-shell/src/main/index.ts`（1,429 行）、`apps/sage-shell/src/main/appservice-binding.ts`（42 行）、`apps/sage-shell/src/main/app-service.ts`（1,611 行）、`apps/sage-shell/src/appservice/route-skeleton.ts`（4,901 行）、`apps/sage-shell/src/appservice/route-authority-matrix.json`（3,721 行）
  - 壳层安全与启动韧性：`apps/sage-shell/src/main/shell/caller-gate.ts`（202 行）、`frame-policy.ts`（152 行）、`window.ts`（147 行）、`root-lock-recovery.ts`（193 行）、`root-startup-gate.ts`（333 行）、`safe-mode.ts`（234 行）、`store-deeplink-intake.ts`（302 行）、`store-browser-session.ts`（141 行）、`main-boot-resilience.ts`（436 行）
  - 桌面渲染外壳与首屏：`apps/sage-shell/src/product/app/desktop/desktop-sidebar-shell.tsx`（551 行）、`desktop-home-content.tsx`（330 行）、`first-run-frame.tsx`（25 行）、`login-page.tsx`（149 行）、`page.tsx`（695 行）、`ui/page-secondary-views.tsx`（539 行）
- **成熟度评级**：**`REAL-E2E`**（安全边界、数据根保护与安全模式回退在桌面 Electron 应用中属于工程高水准；首屏商业转化与少量边界防御仍需打磨）。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

```mermaid
flowchart LR
  R["Renderer (dsh-app://app)"] -->|"fetch('/.sage/...')"| WR["webRequest.onBeforeRequest (caller-gate.ts)"]
  WR -->|"校对 WebContents / mainFrame / origin / resourceType==='xhr'"| HDR["onBeforeSendHeaders (注入单次 nonce)"]
  HDR -->|"x-sage-caller-proof"| PH["protocol.handle('dsh-app') (main/index.ts)"]
  PH -->|"verifySageServiceCaller + FramePolicy.snapshot()"| ID["identitySessions.ensureFresh()"]
  ID -->|"handleSageServiceRequest"| AS["app-service.ts (119 路由)"]
```

1. **自定义协议与单帧树调用门禁**：
   - `main/index.ts` 注册 `dsh-app` 为 `standard: true, secure: true, supportFetchAPI: true, corsEnabled: false, stream: true, codeCache: true` [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L100-L103]。
   - 由于 `corsEnabled: false` 导致同源 `dsh-app:` 请求不含 `Origin`/`Referer`，`caller-gate.ts` 通过 `webRequest.onBeforeRequest` 校验 `frame === contents.mainFrame`、`frame.origin === SAGE_APP_ORIGIN`、`frame.detached === false`、`frame.parent === null`、`frame.top === frame` 且 `resourceType === 'xhr'` [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/caller-gate.ts:L135-L148]，在 `onBeforeSendHeaders` 剥离渲染层伪造头后注入 24 字节随机单次 nonce [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/caller-gate.ts:L158-L183]，再由 `protocol.handle` 消费 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/caller-gate.ts:L187-L194]。
   - **关键细节点**：`main/index.ts` 通过 `getAdditionalWindows` 仅放行 `excelDiffWiring.windows()` 与 `w4Main.additionalWindows()` [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L1019-L1019]；`window.ts` 强制锁死 `SAGE_WINDOW_WEB_PREFERENCES`（`nodeIntegration: false, contextIsolation: true, sandbox: true, webSecurity: true, nodeIntegrationInSubFrames: false, webviewTag: false`）[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/window.ts:L24-L31]。
   - **已核实边界缺陷**：
     - `window.ts` 的 `will-navigate` 监听直接执行 `new URL(url).protocol !== 'dsh-app:'`，无 `try/catch`，若 Chromium 传入畸形 URL 会抛未捕获同步异常 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/window.ts:L99-L101]。
     - `protocol.handle` 中当 `shouldGateIdentity(url.pathname)` 刷新身份失败时，返回 **HTTP `200`** 携带 `{ code, stage: 'identity', retryable: false }` [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L1272-L1281]，而非语义化 `401`。虽然渲染层依赖 JSON `code` 字段判定，但任何通用监控/客户端若按 `response.ok` 判断会误判成功。
     - `main/index.ts` 的单实例互斥锁仅在 `app.isPackaged` 为真时启用 [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L1371-L1375]，未打包开发态可能同时启两个进程撞击同一 `$SAGE_ROOT`（虽然后续仍有 `acquireStartupLock` 兜底 [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L1379-L1379]）。
     - **试用横幅 DOM 注入**：试用模式下在 `did-finish-load` 通过 `window.webContents.executeJavaScript(TRIAL_BANNER_SCRIPT)` 动态注入横幅 [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L1314-L1327]，虽可控，但相对于 React 组件声明式渲染更具样式/CSP 脆弱性。
2. **`$SAGE_ROOT` 启动锁、密钥封印与 Safe Mode 恢复**：
   - `root-lock-recovery.ts` 严格遵守“绝不自动删除过期/损坏锁文件”不变量，为 `holder-alive` / `holder-stale` / 不可读记录分别提供“打开数据目录”“选择独立新空目录启动（`--sage-root`）”和“退出”[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/root-lock-recovery.ts:L53-L101]。
   - `root-startup-gate.ts` 对未绑定设备的旧非空目录绝不静默认领，强制弹窗要求操作者选择（0）写入 0600 备份回执后绑定、（1）切换空目录、（2）取消退出零字节改动 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/root-startup-gate.ts:L1-L14]、[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/root-startup-gate.ts:L105-L120]。
   - `safe-mode.ts` 在连续 2 次启动失败后将 `cordis.local.patch.yml` 与 `plugin-installs.json` 重命名为 `.safe-mode-<stamp>.bak`（保持补丁文件**不存在**以匹配兼容矩阵摘要），并将 `profile-current.json` 回退至 `baseGeneration`，全程不触碰业务数据目录 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/safe-mode.ts:L1-L19]、[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/safe-mode.ts:L180-L234]。
   - **安全亮点**：`configurePreLockElectronPaths` 在抢占单实例锁前将 Electron 的 `userData`/`sessionData` 指向 `tmpdir()/sage-pre-lock/<sha256>`，确保拒绝启动弹窗对旧数据根保持零字节污染 [Sanbao@d634ccfd | apps/sage-shell/src/main/main-boot-resilience.ts:L213-L227]。
3. **Deep Link 接收入口与受控店铺浏览器**：
   - `store-deeplink-intake.ts` 对 `sage://store/access-plan?code=<plan_code>` 执行极其严格的 fail-closed 校验（长度 ≤ 256、禁控制字符/空白/fragment/userinfo/port、原始串禁 `..`/`%2e`/`\\`、严格单参数 `code` 且匹配 `ACCESS_PLAN_CODE_RE`），并仅写入内存 `pendingQueue` 等待人工确认，**绝不静默挂载** [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:L58-L105]、[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:L220-L250]。
   - `store-browser-session.ts` 将每家店铺隔离在 `persist:sage_store_<id>` 分区，在 `loadURL` 前强制验证 `ks.applyStrictPartitionProxy()` 成功，并默认挂载 `STRICT_READONLY` 的 `createCommerceWriteFreezeGuard` [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-browser-session.ts:L39-L104]。
4. **登录页与首屏未配置 LLM 引导摩擦**：
   - `login-page.tsx`：
     - **按钮并发态漏洞**：主登录与本机密钥按钮均有 `disabled={busy}`，但「先试用，不登录」按钮缺失 `disabled={busy}` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/login-page.tsx:L124-L140]，连点可能触发并发试用登录请求。
     - **条款文本非交互链接**：`继续即表示同意《服务条款》与《隐私政策》。` 为纯 `<p>` 文本，无任何链接或弹窗 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/login-page.tsx:L146-L146]。
     - **错误静默吞没**：`trial` 分支在 `code === 'w2-unrouted'` 时静默 `return` 且 `catch {}` 吞掉传输错误 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/login-page.tsx:L38-L47]，导致离线异常时界面无任何反馈。
   - `desktop-home-content.tsx` 的 `CredentialGuideCard`（未配置模型 API Key 时出现在首页）状态机设计良好（区分 `idle/saving/verifying/verified/auth_failed/network_unreachable/save_failed`），保存后立刻清空密码输入框并探测 8 秒连通性 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/desktop-home-content.tsx:L211-L276]。但仍要求卖家自行粘贴 DeepSeek API Key（`placeholder="粘贴 API Key"`）[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/desktop-home-content.tsx:L286-L286]，对非技术卖家有显著冷启动摩擦。
5. **左侧固定 8 导航映射与路由矩阵漂移**：
   - `desktop-sidebar-shell.tsx` 定义 `搜索`（无分组）+ `工作` 组（`工作流 / 进行中 / 收件 / 成果`）+ `资源` 组（`专家 / 知识中心 / 扩展 / 自动化`）共 8 个固定导航面 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/desktop-sidebar-shell.tsx:L32-L42]。
   - `desktop-home-content.tsx` 中的 `Page` 联合类型仍保留 `20` 个页面名（包括待迁出的 `'协作'`）[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/desktop-home-content.tsx:L22-L22]，`page-secondary-views.tsx` 通过 `switch (page)` 把 `'协作'` 与 `'全部任务'` 合并渲染为 `AllTasksEntry` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L394-L410]。
   - `route-authority-matrix.json` 实际记录 `119` 条路由，而其 `denominator.expected` 仍停留在 `106`（`sourceCommit: eeff8967...`），说明新增 13 条路由后未同步更新分母元数据。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **左栏 IA 收敛清晰，但“新任务 vs 工作流 vs 进行中”的边界仍存在理解成本**：`工作` 组以事项生命周期（找流程 -> 看进度 -> 做决策 -> 验成果）排列，`资源` 组以工具资产排列，明显优于早期平铺菜单。但首次进入的跨境卖家往往分不清应该先在「新任务」自由输入、点「试试这些」，还是去「工作流」找标准流程；尤其是首页 `HomeContent` 同时展示了问候语、API Key 引导卡、开工确认卡、4 个示例卡、场景快捷入口和关注事项卡。
2. **BYOK 冷启动阻力过高**：`CredentialGuideCard` 已经做到“当场输入、当场探测、失败区分 401/403 与网络超时”，工程体验很好；但从卖家视角看，刚下载桌面端就被要求“先去申请并粘贴 DeepSeek API Key”，转化流失率极高。演进上应优先提供“云端登录即享试用额度”作为默认主路径，把 BYOK 退居为“高级/自有密钥”二级入口。
3. **安全弹窗的“工程师口吻”取舍**：`root-lock-recovery.ts` 和 `root-startup-gate.ts` 的“绝不静默删锁/绝不静默认领”保护了用户本地资产，非常克制；但弹窗细节暴露了 `root-lock.json`、`pid`、`formal`、`0600 迁移元数据备份回执`、`元数据摘要 16 位哈希` 等概念，普通卖家遇到崩溃重启后看到这些信息容易恐慌，建议在默认层级给一句人话动作建议，把路径/PID/摘要收进折叠的「技术详情」。
4. **隐私与法律合规入口缺失**：登录页底部的《服务条款》与《隐私政策》不可点击，对于强调“本地数据主权、零遥测”的桌面软件反而削弱了信任感。

#### 模块关联问题锚点索引

| ID | module | direction | severity | area | runtime_tier | title | evidence | repo_only_fix |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UI-C01` | `D-M1` | `user_function` | `P2` | `security_packaging_ux` | `REAL-E2E` | `window.ts` `will-navigate` 回调中 `new URL(url)` 缺少 `try/catch` | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/shell/window.ts:L99-L101]` | 使用安全解析函数包裹 `new URL(url)`，解析失败时默认 `event.preventDefault()`。 |
| `UI-C02` | `D-M1` | `user_function` | `P2` | `main_host_runtime` | `REAL-E2E` | `protocol.handle` 身份刷新失败返回 HTTP `200` 而非 `401` | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/index.ts:L1272-L1281]` | 返回 HTTP `401`（保持 JSON 错误体不变）并在客户端确认统一按 `code` 处理。 |
| `UI-C03` | `D-M1` | `both` | `P2` | `surface_e2e_wiring` | `REAL-E2E` | 登录页「先试用」按钮缺 `disabled={busy}`、条款非可点击链接且 `w2-unrouted`/异常静默吞没 | `[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/login-page.tsx:L38-L47]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/login-page.tsx:L138-L146]` | 为试用按钮补齐 `disabled={busy}`，将条款改为可点击弹窗/外链，并在异常分支提示可读原因。 |
| `UI-C04` | `D-M1` | `user_function` | `P2` | `main_host_runtime` | `REAL-E2E` | `route-authority-matrix.json` 分母停留在 `106` 而实际已存在 `119` 条路由 | `[Sanbao@d634ccfd \| apps/sage-shell/src/appservice/route-authority-matrix.json:L1-L20]` | 重跑矩阵生成脚本并同步更新 `denominator.expected` 与 `sourceCommit`（并纳入 CI 校验）。 |
| `UI-C05` | `D-M1` | `product_research` | `P1` | `security_packaging_ux` | `REAL-E2E` | 首屏未配置 LLM 引导依赖卖家自备粘贴 API Key 且锁/迁移弹窗偏工程口吻 | `[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/desktop-home-content.tsx:L280-L291]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/main/shell/root-startup-gate.ts:L105-L120]` | 增加云端登录免 Key 试用主路径，将 `root-lock.json`/PID/哈希摘要折叠进「技术详情」。 |

#### 补充代码核验：侧栏状态机、主进程 V8 回收与隔离窗口边界

- **侧栏互斥浮层 FSM 与持久化**：`desktop-sidebar-shell.tsx` 使用互斥状态 `SidebarOverlay`（最多同时打开一个菜单或对话框，避免右键菜单与弹窗叠层），并将 `sidebarCollapsed` 与 `expandedSidebarGroups`（最多 24 组）通过 `schedulePersistUiSessionPatch` 同步及 `pagehide`/`beforeunload` 双事件刷盘 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/desktop-sidebar-shell.tsx:L137-L180]。
- **主进程启动后 V8 内存压缩策略**：`main-boot-resilience.ts` 在启动时及 5 秒后通过 `setFlagsFromString('--expose_gc')` + `runInNewContext('gc')` 主动触发主进程垃圾回收，且配合 `--max-semi-space-size=4` 与禁用 `SpareRendererForSitePerProcess` 控制 Chromium 闲置常驻内存（约省 ~45 MB）[Sanbao@d634ccfd | apps/sage-shell/src/main/main-boot-resilience.ts:L180-L190]、[Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L1367-L1369]。需要注意：`--expose_gc` 运行期动态注入属于全局 V8 开关副作用，虽包在 `try/catch` 中安全降级，但应确保不暴露至渲染进程。
- **主窗崩溃自动恢复**：`bindMainWindowResilience` 仅允许连续 3 次自动重载恢复，耗尽后弹出中文对话框说明「你的本地任务与记忆数据未受影响」，提供「立即重启 / 退出」[Sanbao@d634ccfd | apps/sage-shell/src/main/main-boot-resilience.ts:L146-L178]。
- **二级隔离窗口的 `FramePolicy` 边界**：`createIsolatedSageWindow` 复用 `SAGE_WINDOW_WEB_PREFERENCES` 并强制调用方提供 `allowNavigation` 白名单，但故意不挂载主窗口的 `FramePolicy`（以免副窗事件污染主渲染树状态）[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/window.ts:L111-L141]。此设计合理，唯一前提是 `caller-gate.ts` 的 `getAdditionalWindows` 仅返回已验证主进程创建的副窗句柄（当前仅包含 `excelDiffWiring.windows()` 与 `w4Main.additionalWindows()`）。
- **无活跃事项时的窗口聚合读取（`ADR-0456`）**：`app-service.ts` 对 `state.read` 与 `search.query` 在 `activeMatterContext.snapshot() === null` 时走 `admitDeviceAggregateRead`（仅验证调用方绑定、身份会话与主帧树未污染），使新安装用户尚未创建任何事项前仍可使用搜索与读取设备状态 [Sanbao@d634ccfd | apps/sage-shell/src/main/app-service.ts:L112-L160]。
- **单机多窗口/首屏门禁派生（`page.tsx`）**：`deriveDesktopShellGate` 显式区分 `login | onboarding | shell` 三态，只有在 `accountRead.kind === 'read'` 且 `auth === 'signed-out'` 且未走试用入口时才退回登录门 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/page.tsx:L71-L81]。
- **启动目录锁的预隔离保障**：`main/index.ts` 在 `requestSingleInstanceLock()` 之前先执行 `configurePreLockElectronPaths(paths)`，将 Chromium 单实例锁文件隔离至临时目录 [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L1366-L1379]、[Sanbao@d634ccfd | apps/sage-shell/src/main/main-boot-resilience.ts:L213-L227]。

#### `D-M1` 方向二补充：首次上手漏斗与信任锚点演进建议

1. **三段式首屏分流**：建议在登录页把「登录云端账号（赠送体验额度，免配置密钥）」作为唯一主按钮，「使用自有 API Key」和「本地试用」收入底部次级链接，避免用户在 S001 阶段产生“我要不要先注册 DeepSeek 开发者账号”的犹豫。
2. **启动恢复分层呈现**：所有 `root-lock-recovery.ts` / `root-startup-gate.ts` 弹窗统一采用“一句话结论 + 推荐操作按钮 + 可折叠技术详情（路径 / PID / SHA-256 摘要）”，保持零静默写入原则同时显著降低焦虑。

---

## `D-M2` 导航面 1 & 2 —「工作流（Workflows）」与「进行中（Session & Matter Engine）」模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - 工作流目录与云端执行：`apps/sage-shell/src/product/app/desktop/extensions/workflows-pane.tsx`（649 行）、`store-workflow-catalog.ts`（439 行）、`apps/sage-shell/src/domain/business-scenarios-catalog.ts`（290 行）、`apps/sage-shell/src/main/commerce/cloud-commerce-session-service.ts`
  - 事项状态机、回放门禁与持久化：`apps/sage-shell/src/domain/business-matter.ts`（1,878 行）、`apps/sage-shell/src/domain/matter-replay-gate.ts`（187 行）、`apps/sage-shell/src/persistence/business-matter-event-store.ts`（3,657 行）、`apps/sage-shell/src/persistence/ledger-sqlite-store.ts`（356 行）
  - 界面路由：`apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx`（`case '工作流'`, `case '进行中'`）
- **成熟度评级**：**工作流 `HALF-WIRED` / 进行中 `REAL-E2E`**。本地事件溯源与双库持久化极其扎实；云端工作流目录 10 项中仅 2 项 `live`。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **Store 云端工作流目录 vs 本地事项分离**：
   - `page-secondary-views.tsx` 中 `'工作流'` 渲染 `WorkflowsPane`，传入 `billingAccounts`、`storeResilience` 和 `automation` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L225-L244]；`'进行中'` 渲染 `MatterPartitionPage page="in-progress"` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L323-L334]。
   - **真实状态分布（脚本实测 `store-workflow-catalog.ts`）**：目录含 `9` 个去重 slug（`user-sentiment-analysis`, `industrial-content-audit`, `external-data-collection`, `ad-diagnosis`, `product-storyboard`, `viral-video-replication`, `voc-opportunity-insight`, `voc-nps-estimation`, `internal-eval-canary`），共 `10` 条 status 声明——**仅 2 条为 `'live'`（`可试跑`），其余 8 条为 `'coming-soon'`（`准备中`/`筹备中`）** [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/store-workflow-catalog.ts:L42-L90]。
   - **`VOC -> Shopify`（`D-85`）与硬编码 `workflowOptions` 现状**：在 `page-secondary-views.tsx` 中，传给「成果转自动化」弹窗与「自动化」页面的 `workflowOptions` **硬编码为仅 1 条** `[{ workflowSlug: 'user-sentiment-analysis', name: '用户情绪分析' }]` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L346-L351]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L473-L473]。意味着其它 `live` 工作流（如 `industrial-content-audit`）无法从「成果」或「自动化」页面直接选择绑定。
2. **双 SQLite 库事件溯源与防篡改边界**：
   - `business-matter-event-store.ts`（`business-matter-v1.sqlite3`, `user_version=1`, `application_id=0x53414745`）使用 `journal_mode: 'delete'`, `synchronous: 3`, `foreign_keys: 1`, `trusted_schema: 0`, `fullfsync: 1`, `defensive: true`, `extensionLoading: false` [Sanbao@d634ccfd | apps/sage-shell/src/persistence/business-matter-event-store.ts:L53-L57]、[Sanbao@d634ccfd | apps/sage-shell/src/persistence/business-matter-event-store.ts:L195-L215]，并通过 `lstatSync`/`realpathSync`/硬链接检查防符号链接与路径替换。
   - `ledger-sqlite-store.ts`（`data/ledger/ledger-v1.sqlite3`）独立存放业务事实与 4 检查点（`INITIATED/APPROVED/ASYNC_HANDOFF/TERMINAL`）审计日志，强制 `WAL` + `FULL` + `busy_timeout = 5000` + `trusted_schema = OFF` 并拒绝 `>16KB` 载荷 [Sanbao@d634ccfd | apps/sage-shell/src/persistence/ledger-sqlite-store.ts:L1-L23]。
3. **事项阶段模型与 `RG-01..RG-07` 回放门禁**：
   - `domain/business-matter.ts` 严格区分 6 个执行阶段（`created | evidence | running | clarification | artifact-receipt | failed-retry`）、2 个修订级交付锁结论（`delivery-accepted | stopped`）和 5 个事项级结果（`none | delivered-observing | outcome-reviewed-met | outcome-reviewed-missed | legacy-delivery-accepted`）[Sanbao@d634ccfd | apps/sage-shell/src/domain/business-matter.ts:L26-L43]，遵循 `ADR-0682` “工单交付不等于经营成果”。
   - `domain/matter-replay-gate.ts` 为纯函数实现 `evaluateRgReplayStream`，确定性评估 `RG-01..RG-07`（版本连续性、防自审、未知超时未对账禁重试、撤权后禁派发、`runtime_gate_7d` 全绿才派发、停机与额度释放双事实分离）[Sanbao@d634ccfd | apps/sage-shell/src/domain/matter-replay-gate.ts:L9-L17]、[Sanbao@d634ccfd | apps/sage-shell/src/domain/matter-replay-gate.ts:L72-L174]。
   - **细微缺陷**：`evaluateRgReplayStream` 在 `L167-L172` 中仅对 `RG-01` 和 `RG-06` 做了缺失终端事件校验，其它门禁（如 `RG-02`..`RG-05`, `RG-07`）如果传入**空事件数组 `events: []`** 且无 `semanticViolation` 参数，会直接返回 `null`（即 `passed`）[Sanbao@d634ccfd | apps/sage-shell/src/domain/matter-replay-gate.ts:L76-L173]！

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **10 大场景与 52 个焦点域的目录体系极具电商专业度，但“2 可试跑 vs 8 筹备中”落差明显**：`business-scenarios-catalog.ts` 把跨境运营拆成 10 个卖家自然语言场景（市场进入、新品改良、店铺增长、客服质量、补货履约、经营财务等）[Sanbao@d634ccfd | apps/sage-shell/src/domain/business-scenarios-catalog.ts:L59-L90]，非常契合卖家心智；但点进「工作流」后大量卡片仍是 `准备中/筹备中`，容易让付费期待用户产生“内容很丰满、能跑的太少”的落差。
2. **「交付验收」与「经营结果复核」分离是正确的 B2B 建模，但前台应简化翻译**：底层把“表改对了”和“销量涨了”拆成双层状态极具工程诚信，避免了 AI 产品常见的“完成即宣称成功”；但在卖家视图中绝不能直接抛出 9 态/8 阶段术语，应保持当前 `进行中 / 收件 / 成果` 的三栏日常语言投影。
3. **跨页工作流选择断裂**：`user-sentiment-analysis` 在多个 UI 接缝里被硬编码为唯一默认选项，限制了第二条 `live` 工作流（商品内容合规预审）形成“执行 → 成果 → 定期自动化”的飞轮。

#### 模块关联问题锚点索引

| ID | module | direction | severity | area | runtime_tier | title | evidence | repo_only_fix |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UI-C06` | `D-M2` | `user_function` | `P2` | `surface_e2e_wiring` | `HALF-WIRED` | `page-secondary-views.tsx` 硬编码 `workflowOptions` 仅含 `user-sentiment-analysis` | `[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L346-L351]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L473-L473]` | 改为从 `STORE_WORKFLOW_ADMISSIONS` / 动态目录中筛选全部 `live` 工作流注入。 |
| `UI-C07` | `D-M2` | `user_function` | `P2` | `main_host_runtime` | `REAL-E2E` | `evaluateRgReplayStream` 对空事件流 `events: []`（除 `RG-01/06` 外）默认放行返回 `passed` | `[Sanbao@d634ccfd \| apps/sage-shell/src/domain/matter-replay-gate.ts:L76-L173]` | 增加 `if (events.length === 0) return 'empty-event-stream'` 或按 `gate_id` 显式校验必达事件类型。 |
| `UI-C08` | `D-M2` | `product_research` | `P1` | `surface_e2e_wiring` | `HALF-WIRED` | 工作流目录 10 项仅 2 项 `live`、8 项 `coming-soon`，且缺乏一键筛选「立即可用」默认视图 | `[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/extensions/store-workflow-catalog.ts:L42-L90]` | 默认将「可试跑」置顶展示并增加“仅看可用”默认/显著筛选，筹备中改为可订阅通知的路线图折叠区。 |

#### 补充代码核验：投影读取四段准入链与 `RG-01..RG-07` 状态机规则矩阵

1. **有活跃事项时的投影读取四段式强校验（`app-service.ts`）**：
   - `verifyCaller`：必须持有主进程签发且与 `correlation` 匹配的 `callerBinding` [Sanbao@d634ccfd | apps/sage-shell/src/main/app-service.ts:L167-L172]。
   - `resolveInitialContext`：绑定 `sessionRef`、`matterRef`、`contextGeneration` 与 `frameGeneration`，会话不一致立刻返 `stale` [Sanbao@d634ccfd | apps/sage-shell/src/main/app-service.ts:L173-L198]。
   - `authorizeRead`：通过 `options.authorizeProjectionRead` 执行主进程读策略判决 [Sanbao@d634ccfd | apps/sage-shell/src/main/app-service.ts:L199-L212]。
   - `resolveFreshScope`：二次复核 `activeMatterContext`、主帧树污染状态、`matterRehydrate` 版本号与默认工作区链接（`defaults.length === 1`）[Sanbao@d634ccfd | apps/sage-shell/src/main/app-service.ts:L213-L250]。
2. **`WorkflowsPane` 与 `MatterPartitionPage` 分层明细**：
   - `store-workflow-catalog.ts` 当前注册的 9 个唯一 slug 涵盖：`user-sentiment-analysis`（`live`）、`industrial-content-audit`（`live`）、`external-data-collection`（`coming-soon`）、`ad-diagnosis`（`coming-soon`）、`product-storyboard`（`coming-soon`）、`viral-video-replication`（`coming-soon`）、`voc-opportunity-insight`（`coming-soon`）、`voc-nps-estimation`（`coming-soon`）、`internal-eval-canary`（`coming-soon`），所有入目录对象均声明 `subScenarioId`、`leadExpertId`、`skillIds`、`stepKnowledgeBaseIds` 与 `minVerificationLevel` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/store-workflow-catalog.ts:L42-L90]。
   - **`evaluateRgReplayStream` 完整阻断规则核验** [Sanbao@d634ccfd | apps/sage-shell/src/domain/matter-replay-gate.ts:L87-L173]：
     - 序列与幂等：`stream_version !== prevVersion + 1` → `stream-version-gap`；重复 `event_id` → `duplicate-event-id`。
     - 7 维门禁：`runtime-gate-7d-evaluated` 存在非 `true` 项后派发 → `gate-run-7d-unmet-dispatch`。
     - 独立评审：`producerId === reviewerId` → `self-review-forbidden`。
     - 超时对账：`attempt-dispatch-unknown` 后未先对账（`reconciledFirst === false`）就重试 → `unreconciled-unknown-timeout-retry`。
     - 撤权熔断：`authority-revoked-or-halted` / `decision-revoked` 后仍出现 `attempt-started` 或 `postRevocationDispatches > 0` → `post-revocation-execution-forbidden`。
     - 双事实结算：`settlement-reconciled` 中 `dualFactsSeparated === false` 或 `RG-06` 缺该事件 → `stop-and-quota-release-conflated`。
     - 工单与经营结果分离：`RG-01` 仅见 `receipt-recorded` 而无 `matter-outcome-reviewed` → `work-order-conflated-as-matter-outcome`。

#### `D-M2` 路线分类与云端回退对照

| 路由分类 (`route-authority-matrix.json`) | 登记数量 | 典型能力范围 | 离线/未登录行为 |
| :--- | :---: | :--- | :--- |
| `read-only` | `18` | `state.read` / `search.query` / `artifacts` / `runs` | 无活跃事项时走设备聚合读取，否则严格四段准入 |
| `local-system` | `49` | 设置 / 知识库 / 扩展 / 自动化 / 诊断 / 审查 | 本地独立运行，不依赖云端 Store |
| `protected-effect` | `50` | 会话发送 / 审批 / 写工作区 / Excel 回写 | 须通过会话核心与作用域新鲜度复核 |
| `personal-cloud` | `2` | Store 工作流目录 / 远程运行与计费 | 未配置或未登录时返回 `cloud-not-configured` / `cloud-signed-out`（附缓存状态） |

---

## `D-M3` 导航面 3 —「收件（Inbox、IM 通道与远程 HMAC 审批）」模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - 主进程装配与通道实现：`apps/sage-shell/src/main/main-inbox-wiring.ts`（378 行）、`apps/sage-shell/src/main/inbox/inbox-provider-feishu-ws.ts`（735 行）、`apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts`（450 行）、`apps/sage-shell/src/main/inbox/remote-approval-ports.ts`（115 行）、`apps/sage-shell/src/main/inbox/inbox-provider-file.ts`（559 行）
  - 移动审批桥：`apps/sage-shell/src/main/session/mobile-approval-bridge.ts`（312 行）
  - 渲染层：`apps/sage-shell/src/product/app/desktop/inbox/inbox-channels-section.tsx`、`notification-center-page.tsx`、`ui/page-secondary-views.tsx`（`case '收件'`）
- **成熟度评级**：**`HALF-WIRED`**。本地文件投递与飞书 WS 长连接工程完整度高；企微/钉钉受制于自建公网隧道；移动局域网审批桥存在严重传输安全短板。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **三类收件通道真实性核查**：
   - **`file` 通道**：监控 `$SAGE_ROOT/inbox/drop/<channelId>/*.json` 与生产态 `~/Documents/Sage-Inbox` [Sanbao@d634ccfd | apps/sage-shell/src/main/main-inbox-wiring.ts:L169-L179]，含防抖与文件写入稳定性检查。
   - **飞书 WS 长连接（`inbox-provider-feishu-ws.ts`）**：零原生依赖手写 `pbbp2.Frame` 二进制 Protobuf 编解码（varint、bytes、header、Gzip 解压上限 `1 MiB`、分片重组上限 `64` 桶×`64` 片、TTL `30s`）并发送控制帧 `ping` 与数据帧 `ACK` [Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-feishu-ws.ts:L19-L33]、[Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-feishu-ws.ts:L81-L245]，属于高质量纯 TS 实现。
   - **企微 / 钉钉 Webhook（`inbox-provider-wecom-webhook.ts`）**：严格绑定 `127.0.0.1`、拒收 `<!DOCTYPE`/`<!ENTITY` 防 XXE、限制请求体 `256 KiB`、`timingSafeEqual` 验证 SHA-1 / HMAC-SHA256，钉钉额外校验 `±1h` 时间戳窗口 [Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L44-L105]、[Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L166-L168]、[Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L425-L425]。
   - **已核实隐患**：`inbox-provider-wecom-webhook.ts` 中 `wecom` 的 `GET` 与 `POST` 验签函数 `verifyWecomSignature` 未校验 `timestamp` 新鲜度窗口（不同于钉钉的 `DINGTALK_TS_WINDOW_MS`），且去重集合 `seenKeys` 仅存内存上限 `4096` 条，进程重启即清空 [Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L91-L99]、[Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L245-L261]。虽然远端审批有单次令牌二次防护，但普通指令重放窗口偏宽。
2. **远程 IM 审批令牌绑定（`remote-approval-ports.ts`）**：
   - 指纹覆盖 `matterRef + requestId + toolName + reason + outcome`（使拒绝码不能用于 `/approve`），并在消费时**实时重读 live 审批卡片重算指纹**，拒绝过期、重发或篡改动作 [Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/remote-approval-ports.ts:L49-L53]、[Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/remote-approval-ports.ts:L80-L103]。设计非常扎实。
3. **移动审批桥严重安全缺陷（`mobile-approval-bridge.ts`）**：
   - **无 OTP 暴力破解限速/锁定**：`/pair` 接口接收 6 位数字配对码（仅 `900,000` 种组合，有效期 `10` 分钟），虽然使用了 `timingSafeEqual` 且成功即焚毁，但**没有任何失败计数器、IP 限速或连续错误作废机制** [Sanbao@d634ccfd | apps/sage-shell/src/main/session/mobile-approval-bridge.ts:L162-L174]。
   - **LAN 模式明文 HTTP 且绑定全网卡 `0.0.0.0`**：开启 `allowLan` 时，`resolveBindEndpoint` 直接返回 `bindHost: '0.0.0.0'`（而非仅绑定探测到的私网 IPv4 接口），且全程使用明文 `node:http`（无 TLS），6 位配对码与后续 `Bearer` 会话令牌在局域网/公共 Wi-Fi 上裸奔 [Sanbao@d634ccfd | apps/sage-shell/src/main/session/mobile-approval-bridge.ts:L203-L212]、[Sanbao@d634ccfd | apps/sage-shell/src/main/session/mobile-approval-bridge.ts:L224-L227]、[Sanbao@d634ccfd | apps/sage-shell/src/main/session/mobile-approval-bridge.ts:L252-L252]。
   - **UI 术语泄露**：`inbox-channels-section.tsx` 在配置表单直接要求普通卖家填写并理解 `HMAC 签名密钥（可选）` 和 `x-wecom-signature-256`（由正则扫描脚本直接命中）。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **多渠道价值落差**：飞书 WS 长连接不需要公网 IP 或隧道，**最适合中小跨境团队开箱即用**；而企微/钉钉回调绑定 `127.0.0.1` 要求卖家自行架设反向代理/隧道，基本把 90% 的非技术卖家挡在门外。应明确把飞书标为「推荐 · 免公网配置」，并将企微/钉钉标为「企业 IT 接入」。
2. **「收件」视图审批覆盖面窄**：`page-secondary-views.tsx` 中 `case '收件'` 仅传入**当前活跃会话 `session`** 的 `pendingApprovalsByMatter` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L308-L318]，如果其他后台事项也有待审批请求，在「收件」页不会展示内联审批按钮，只能点进对应会话处理。
3. **移动审批桥安全提示缺位**：在咖啡馆/展会等公共 Wi-Fi 下扫码使用 `http://` 明文审批存在被窃听或爆破的风险，应默认仅允许 `127.0.0.1` 或配对失败 5 次即熔断作废配对码。

#### 模块关联问题锚点索引

| ID | module | direction | severity | area | runtime_tier | title | evidence | repo_only_fix |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UI-C09` | `D-M3` | `user_function` | `P0` | `security_packaging_ux` | `HALF-WIRED` | 移动审批桥 `/pair` 6 位 OTP 零限速零锁定，且 LAN 模式以明文 HTTP 绑定 `0.0.0.0` | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/session/mobile-approval-bridge.ts:L162-L174]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/main/session/mobile-approval-bridge.ts:L203-L227]` | 增加失败上限（如 5 次失败即焚毁 `pairingCode`）与每 IP 限速；LAN 模式绑定具体私网 IPv4 而非 `0.0.0.0`，并在 UI 显式警示明文局域网风险（或引入 TLS/自签证书）。 |
| `UI-C10` | `D-M3` | `user_function` | `P1` | `main_host_runtime` | `HALF-WIRED` | 企微 Webhook 验签缺少 `timestamp` 时间窗校验，去重缓存仅存内存 | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L91-L99]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L245-L261]` | 参照钉钉逻辑增加 `timestamp` 时间窗（如 `±5m`）校验，并将近期 `externalId` 持久化至 SQLite 去重表。 |
| `UI-C11` | `D-M3` | `product_research` | `P2` | `surface_e2e_wiring` | `HALF-WIRED` | 「收件」页仅挂载当前活跃会话的内联审批按钮，未聚合多事项待审批 | `[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L308-L318]` | 在主进程 readout 汇总全部事项的待审批卡片并传入 `MatterPartitionPage`。 |
| `UI-C12` | `D-M3` | `product_research` | `P2` | `security_packaging_ux` | `HALF-WIRED` | 企微配置表单直曝 `HMAC 签名密钥` 与 `x-wecom-signature-256` 协议头名 | `[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/inbox/inbox-channels-section.tsx:L313-L328]` | 将其改名为「高级签名校验密钥（选填）」，协议头名移入折叠说明或帮助文档。 |

#### 补充代码核验：IM 发送者身份盖章、通道对比与平台回复静默失败路径

- **签名先于身份盖章**：在 `inbox-provider-wecom-webhook.ts` 中，钉钉与企微均在签名验证通过后才调用 `authenticateImSenderMessage(msg, channel.channelId, kind)`，且钉钉刻意不把可随意改名的 `senderNick` 当作身份主体，只记住组织分配的 `senderStaffId ?? senderId` [Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L77-L81]、[Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L324-L326]、[Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L402-L404]。
- **平台指令回复异步异常吞没**：`main-inbox-wiring.ts` 在处理远端指令并回发 IM 消息时使用 `.then(...).catch(() => null)` 与外层 `.catch(() => undefined)` [Sanbao@d634ccfd | apps/sage-shell/src/main/main-inbox-wiring.ts:L116-L135]；若平台 token 过期或网络超时导致审批回执未送达用户手机，界面与通道健康记录不会收到显式失败计数。
- **远程审批按启动周期归零**：`main-inbox-wiring.ts` 注释明确声明 `remoteApproval` 的单次令牌库仅驻留内存，“a restart re-arms nothing” [Sanbao@d634ccfd | apps/sage-shell/src/main/main-inbox-wiring.ts:L65-L67]、[Sanbao@d634ccfd | apps/sage-shell/src/main/main-inbox-wiring.ts:L139-L146]。
- **多通道接入成本对比**：

| 通道 | 传输协议与网络前提 | 验签 / 鉴权机制 | 重放防护 | 卖家开箱可用度 |
| :--- | :--- | :--- | :--- | :--- |
| 本地 `file` | 监听 `~/Documents/Sage-Inbox` | 文件系统权限 + 稳定性防抖 | `externalId` 账本去重 | 高（无需网络） |
| 飞书 WS | 出站长连接 `wss://`（手写 Protobuf `pbbp2.Frame`） | `{ appId, appSecret }` 换取端点 | `SeqID`/`LogID` + 账本去重 | 高（免公网 IP） |
| 企业微信 Webhook | 回环 `127.0.0.1`（需用户自建隧道） | SHA-1 / 可选 HMAC-SHA256 | 仅内存 `seenKeys`（缺时间窗） | 低（IT 部署门槛） |
| 钉钉 Webhook | 回环 `127.0.0.1`（需用户自建隧道） | HMAC-SHA256 + `timestamp` | `±1h` 时间窗 + 内存去重 | 低（IT 部署门槛） |
| 移动审批桥 | 本机或 LAN `0.0.0.0` 明文 HTTP | 6 位一次性 OTP → Bearer | 成功后即焚（缺失败锁定） | 危险（LAN 裸奔） |

---

## `D-M4` 导航面 4 —「成果（Deliverables、验收台账与 `.xlsx` 单元格级 Diff 原子回写）」模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - 成果观察与评审台账：`apps/sage-shell/src/main/matter/artifacts.ts`（408 行）、`review-store.ts`（617 行）
  - Excel 单元格级 Diff 与保公式回写：`apps/sage-shell/src/main/files/excel-diff-engine.ts`（996 行）、`excel-diff-lifecycle.ts`（100 行）、`excel-diff-wiring.ts`（193 行）、`formula-preserving-patcher.ts`（363 行）
  - UI 路由：`apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx`（`case '成果'`）
- **成熟度评级**：**`HALF-WIRED`**。保公式 OOXML 补丁与双人/隔离窗口核对设计堪称亮点，但回写事务原子性与并发文件锁存在实锤缺陷。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **成果线索与版本一致性（`artifacts.ts`）**：
   - `artifacts.ts` 严格遵循“文件系统变化只是 clue 而非生成回执”原则：每条线索必须经新鲜 `stat` 确认可读才写入卡片，并锁定不透明 `version` 令牌，防止预览时文件被后续更新漂移 [Sanbao@d634ccfd | apps/sage-shell/src/main/matter/artifacts.ts:L7-L16]。
2. **保公式 OOXML 补丁（`formula-preserving-patcher.ts`）**：
   - 通过 `fflate` 解压工作簿逐格扫描 `<f>` 标签（含共享公式），任何试图覆盖公式单元格且未显式允许 `allowFormulaOverride` 的补丁都会被硬拦截，返回 `ERR_FORMULA_CELL_PROTECTED` 及受保护坐标清单 [Sanbao@d634ccfd | apps/sage-shell/src/main/files/formula-preserving-patcher.ts:L73-L100]、[Sanbao@d634ccfd | apps/sage-shell/src/main/files/formula-preserving-patcher.ts:L194-L214]。
   - 重算派生公式缓存 `<v>` 并设置 `fullCalcOnLoad="1"`，备份原字节至 `$SAGE_ROOT/matters/<matterId>/artifact-versions/`（`0600`），最后以 `open('wx', 0o600) + write + fsync + rename + dir fsync` 原子替换 [Sanbao@d634ccfd | apps/sage-shell/src/main/files/formula-preserving-patcher.ts:L277-L283]、[Sanbao@d634ccfd | apps/sage-shell/src/main/files/formula-preserving-patcher.ts:L330-L356]。
   - **细微精度局限**：`patchSpreadsheetBytes` 仅执行 `3` 轮公式迭代重算（`for (let pass = 0; pass < 3; pass += 1)`）[Sanbao@d634ccfd | apps/sage-shell/src/main/files/formula-preserving-patcher.ts:L243-L254]，超过 3 层依赖链的交叉表公式缓存可能滞后（虽有 `fullCalcOnLoad="1"` 兜底，但回写后直接预览 `kpiDelta` 可能不准确）。
3. **关键实锤 Bug：`confirm()` 缺失建议性文件锁 & `appendLedger` 失败未回滚原文件（`excel-diff-engine.ts`）**：
   - **TOCTOU 并发覆盖风险**：在校验 `originalSha256`（`L595-L597`）与执行 `atomicReplace0600(originalPath, ...)`（`L633`）之间**无任何建议性文件锁（`flock`/lockfile）**，也未检测 Excel 常见锁文件 `~$*.xlsx` [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:L595-L635]。如果卖家正打开表格保存改动，会被静默覆盖。
   - **账本失败不回滚（原子性破裂）**：`L633` 先替换了用户工作区目标 `.xlsx`，**直到 `L643` 才调用 `appendLedger(...)`**；当 `ledger === 'unavailable'`（例如磁盘满、权限异常）时，函数**不会从刚写入的 `backupPath` 回滚 `originalPath`**，而是直接跳过 `onWritebackSnapshot` 并返回 **`{ state: 'written', revisionId: null, ledger: 'unavailable', canonical: { kind: 'pending' } }`** [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:L633-L669]！导致磁盘内容已变、回滚台账缺失、用户界面却看到 `written`。
   - **静默吞错读台账**：`excel-diff-lifecycle.ts` 的 `readLedgerRecords()` 在 `catch` 中直接返回 `[]` [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-lifecycle.ts:L49-L56]，如果旧台账文件暂时损坏，下一笔 `appendLedger` 会基于空数组覆写原文件，**直接清空全部历史回写与撤销记录**！

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **极其贴合跨境卖家痛点的王牌差异化能力**：亚马逊/独立站运营高度依赖多 Sheet 利润核算与广告投放 `.xlsx` 报表；AI 产品最怕“改坏公式/静默覆写原表”。Sanbao 的“独立隔离窗口逐格 Diff + 红线毛利/保本 ROAS 预警 + 禁止覆写公式格”是产品最硬核的信任护城河。
2. **「财务红线阈值」硬编码透明度不足**：`excel-diff-engine.ts` 使用全局 `GROSS_MARGIN_FLOOR` / `BREAK_EVEN_ROAS_CEILING` 判定 `ok/warn/danger` [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:L240-L249]，不同类目（如 3C 配件 vs 美妆高毛利）盈亏线差异极大，建议允许卖家按工作区/店铺配置红线阈值。
3. **「撤销安全感」需与账本严格一致**：正因为产品主打“可回滚的 AI 改表”，`appendLedger` 失败导致“已改表但无撤销记录”以及 `readLedgerRecords` 损坏返回 `[]` 覆写历史，会直接击穿用户对该核心卖点的信任。

#### 模块关联问题锚点索引

| ID | module | direction | severity | area | runtime_tier | title | evidence | repo_only_fix |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UI-C13` | `D-M4` | `user_function` | `P0` | `main_host_runtime` | `HALF-WIRED` | `excel-diff-engine.ts` 在 `appendLedger` 失败时不回滚已替换的 `.xlsx`，仍返回 `state: 'written'` | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/files/excel-diff-engine.ts:L633-L669]` | 改为先写预提交/WAL 台账记录再原子替换目标表；若台账写入失败则拒绝替换（或替换后失败时立刻用 `backupBytes` 原子回滚并返 `refused`）。 |
| `UI-C14` | `D-M4` | `user_function` | `P0` | `main_host_runtime` | `HALF-WIRED` | `excel-diff-lifecycle.ts` `readLedgerRecords()` 异常时返回 `[]`，下次 `appendLedger` 会清空历史回滚台账 | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/files/excel-diff-lifecycle.ts:L49-L72]` | 区分 `absent` 与 `unreadable/corrupt`；损坏时备份 `.corrupt` 并拒绝追加写入，绝不以空数组覆写既有台账。 |
| `UI-C15` | `D-M4` | `user_function` | `P1` | `main_host_runtime` | `HALF-WIRED` | `confirm()` 校验 SHA 与原子替换间缺少建议性文件锁与 Excel `~$` 锁检测（TOCTOU） | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/files/excel-diff-engine.ts:L595-L635]` | 在同目录检测 `~$<basename>` 提示用户先关闭 Excel，并使用 lockfile 串行化并发回写 + 替换前再次校验 mtime/inode。 |
| `UI-C16` | `D-M4` | `user_function` | `P2` | `main_host_runtime` | `HALF-WIRED` | `patchSpreadsheetBytes` 公式重算仅固定 3 轮，深层公式链 `kpiDelta` 预览可能失真 | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/files/formula-preserving-patcher.ts:L243-L254]` | 改为拓扑排序或收敛检测（直到无单元格值变化或达到安全上限如 16 轮），未收敛时显式标注。 |

#### 补充代码核验：同仓三态存储标杆对比（`review-store.ts` vs `excel-diff-lifecycle.ts`）

- **正例标杆 `review-store.ts`**：明确约定“文件不存在才是诚实空读取，文件畸形必须返回 `unavailable` 绝不退化为空列表” [Sanbao@d634ccfd | apps/sage-shell/src/main/matter/review-store.ts:L21-L22]、[Sanbao@d634ccfd | apps/sage-shell/src/main/matter/review-store.ts:L96-L98]，且严格区分本地持久化回执 `'saved'` 与编排层生命周期，不伪造新修订版本 [Sanbao@d634ccfd | apps/sage-shell/src/main/matter/review-store.ts:L15-L19]、[Sanbao@d634ccfd | apps/sage-shell/src/main/matter/review-store.ts:L100-L105]。
- **反例对比 `excel-diff-lifecycle.ts`**：`readLedgerRecords()` 在 `catch` 中直接返回 `[]` [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-lifecycle.ts:L49-L56]，且 `MAX_LEDGER_RECORDS = 512` 滚动截断无归档告警 [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-lifecycle.ts:L11-L11]。
- **路径边界防护核验**：`excel-diff-wiring.ts` 在 `canonicalizeTrustedDirectory` 中拒绝符号链接目录、非绝对路径以及**直接把 `options.dataRoot` 当作业务工作区**，并通过 `checkSafePath` 双重限制来源与目标 [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-wiring.ts:L63-L75]。
- **回写执行顺序对比（建议修复方案）**：当前顺序为 `读原表/验 SHA → 写备份 → 原子替换原表 → appendLedger（失败不回滚）`；安全事务顺序应改为 `抢占 lockfile / 检 ~$ 锁 → 复验 SHA/inode → 写备份 → 写预提交 pending 台账 → 原子替换原表 → 标记台账 committed（替换失败则标记 aborted 并保留原表）`。

---

## `D-M5` 导航面 5 —「专家（53 席岗位专家、`MGT` 顾问边界、94 内置技能与四大确定性核算器）」模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - 专家注册表与工具策略：`apps/sage-shell/src/product/expert-registry.generated.ts`（`MGT-001..003` + `AGT-001..050`）、`apps/sage-shell/src/base/expert-tool-policy-core.ts`（228 行）
  - 内置技能物化与冷启动声明：`apps/sage-shell/src/host/builtin-skills-materializer.ts`（302 行）、`assets/experts/pilot-skills/*/SKILL.md`（实测 **94** 个）、`apps/sage-shell/src/product/experts/cold-start-skill-bodies-{launch,growth,expansion}.ts`（实测 **71** 个）
  - 确定性核算器与旧桥接：`apps/sage-shell/src/domain/deterministic-calculators.ts`（829 行）、`apps/sage-shell/src/main/commerce/commerce-operator-service.ts`（200 行）、`apps/sage-shell/src/main/commerce/commerce-session-bridge.ts`（901 行）
- **成熟度评级**：**`HALF-WIRED`**。专家编制与 94 技能物化完整、新四大核算器严守 `BigInt` 零浮点与诚实缺失输入；**但策略表错配锁死了 `20/71` 冷启动技能，旧算子桥仍静默填默认值**。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **53 席专家与 `MGT` 只读边界**：
   - 脚本核验 `expert-registry.generated.ts` 精确包含 **`3` 席管理顾问（`MGT-001`, `MGT-002`, `MGT-003`）** 和 **`50` 席专岗专家（`AGT-001`..`AGT-050`）**。
   - `expert-tool-policy-core.ts` 将 `MGT-001..003` 及任何 `MGT-*` 前缀严格映射为 `'read-only-advisory'`（禁止 `write/edit/bash`）[Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:L78-L82]、[Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:L160-L165]。
2. **94 个内置 `SKILL.md` 幂等物化**：
   - 脚本核验 `assets/experts/pilot-skills/*/SKILL.md` 共 **94 个**。`builtin-skills-materializer.ts` 在 Host 启动时执行清洁室正则检测与 `.sage-builtin-skill` 标记保护，不覆盖用户自定义技能 [Sanbao@d634ccfd | apps/sage-shell/src/host/builtin-skills-materializer.ts:L1-L37]、[Sanbao@d634ccfd | apps/sage-shell/src/host/builtin-skills-materializer.ts:L61-L63]。
3. **关键实锤 Bug #1：`expert-tool-policy-core.ts` 锁死 `20/71` 冷启动技能的 `requiredCalculators`**：
   - 分组策略表将 `产品与创新`（`AGT-006..AGT-013`）映射为 `'workspace-authoring'`（**零核算器权限**），将 `财务与合规`（`AGT-040..AGT-044`）映射为 `'read-only-advisory'`（仅有合规检查，**无毛利/头程/1688 核算器权限**）[Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:L25-L62]、[Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:L85-L109]。
   - **脚本实测精确清单**：在 `cold-start-skill-bodies-{launch,growth,expansion}.ts` 全部 **71 个**冷启动技能中，共有 **20 个技能（28.2%）** 被各自负责席位的工具策略直接拦截：
     - **`AGT-006`（6 项，产品与创新）**：`customer-rfm-analyzer`, `customer-voice-analyzer`, `jtbd-analyzer`, `p2s-causal-sentiment-attribution`, `p2s-latent-class-demand-segmentation`, `p2s-personabot-rag-profiling`
     - **`AGT-007`（6 项，产品与创新）**：`competitor-deep-analysis`, `market-insight-product-selection`, `p2s-category-trend-forecasting`, `p2s-competitor-new-product-detection`, `p2s-product-category-opportunity-scoring`, `trend-stage-timing-analyzer`
     - **`AGT-009`（6 项，产品与创新）**：`ai-product-designer`, `creating-financial-models`, `joint-solution-blueprint`, `p2s-conjoint-analysis-product-design`, `to-tickets`, `write-spec`
     - **`AGT-044`（2 项，财务与合规）**：`cross-border-category-feasibility`, `p2s-ai-product-safety-certification`
   - 这直接导致卖家调用上述核心选品/建模/合规技能时，专家**无法调用技能自己声明必需的确定性核算器**，被迫退回大模型心算或报错拒绝！
4. **关键实锤 Bug #2：新旧两套核算器双轨分裂，`commerce_margin_calc` 静默填入 5 项硬编码默认值**：
   - 新模块 `domain/deterministic-calculators.ts` 使用 `BigInt` 精确十进制，缺参严格返回 `INDETERMINATE_MISSING_INPUT` + `missing_fields` + `outputs: null`，**绝不捏造默认值** [Sanbao@d634ccfd | apps/sage-shell/src/domain/deterministic-calculators.ts:L11-L15]。
   - **但旧桥接路径 `commerce-session-bridge.ts`** 正则提取 `$售价`、`¥成本`、`汇率` 后调用旧 `executeCommerceOperatorCall({ operator: 'commerce_margin_calc', salePriceUsd, unitCostCny, fxUsdToCny })` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:L382-L404]，完全未传 5 个关键财务项；而 `commerce-operator-service.ts` **静默填入硬编码默认值**：`firstLegFreightUsd = '1.8'`, `fbaFeeUsd = '4.5'`, `platformReferralRate = '0.15'`, `returnAllowanceRate = '0.04'`, `adAcosRate = '0.15'` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-operator-service.ts:L140-L144]！更糟的是，`L402` 将结果直接注入 prompt，**没有任何提示告知卖家或模型这 5 项费用是拍脑袋默认值**！同时 `L159` 在 `preAdCny <= 0n` 时返回魔法哨兵值 **`breakEvenRoas: 999`** [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-operator-service.ts:L159-L160]。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **53 席岗位专家对跨境卖家心智价值很高，但“席位数量感”需转化为“任务导向推荐”**：把复杂跨境业务映射为“管经营/做产品/跑供应/控广告/审财务”角色很容易理解，且 `MGT` 只读顾问边界避免越权操作店铺。但 53 席全量展示在选择界面容易产生决策疲劳，应默认突出与首次引导经营范围最相关的 6-8 位核心专家。
2. **双核算器并存侵蚀“算准不幻觉”的核心承诺**：卖家对利润和报价极其敏感。一个入口严格要求缺参报错，另一个自动正则触发入口却悄悄按 `$1.8` 头程和 `$4.5` FBA 算出精确到分位的净利率——同一句提问得出看似权威的“确定性数字”，实际误差可能高达 20 个百分点！产品上必须立即废除静默默认值，缺参即列清单追问。
3. **工具策略与技能清单必须单源化校验**：`AGT-006/007/009/044` 这类高频选品与可行性评估专家被锁死核算器，说明专家策略表和技能 `requiredCalculators` 之间缺少构建期契约测试。

#### 模块关联问题锚点索引

| ID | module | direction | severity | area | runtime_tier | title | evidence | repo_only_fix |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UI-C17` | `D-M5` | `user_function` | `P0` | `main_host_runtime` | `HALF-WIRED` | `expert-tool-policy-core.ts` 策略分组锁死 `20/71` 冷启动技能的 `requiredCalculators`（波及 `AGT-006/007/009/044`） | `[Sanbao@d634ccfd \| apps/sage-shell/src/base/expert-tool-policy-core.ts:L85-L109]` | 为 `AGT-006/007/009/044` 增加按席位/技能的只读确定性核算器白名单（不放开 `bash`/写权限），并新增单测断言 71 项技能 `requiredCalculators ⊆ allowedCategories`。 |
| `UI-C18` | `D-M5` | `both` | `P0` | `main_host_runtime` | `HALF-WIRED` | 旧 `commerce_margin_calc` 桥接静默填入 5 项硬编码财务默认值并向 prompt 注入无标注“确定性结果”及 `999` 哨兵值 | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:L392-L403]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/commerce-operator-service.ts:L140-L160]` | 将桥接切换至 `deterministic-calculators.ts`；缺参时返回 `INDETERMINATE_MISSING_INPUT` 与待补字段，或在过渡期内显式标注“以下 5 项为假设值”并移除 `999` 哨兵。 |
| `UI-C19` | `D-M5` | `product_research` | `P2` | `surface_e2e_wiring` | `HALF-WIRED` | 53 席全量展示在首次选择时认知负荷较高，缺“按经营范围置顶推荐” | `[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L184-L208]` | 结合 onboarding 经营范围（站点/平台/类目）默认置顶 6-8 位推荐专家，其余折叠至「全部岗位」。 |

#### 补充证据表：脚本实测 `20/71` 冷启动技能被策略表阻断完整清单

> 验证脚本扫描 `apps/sage-shell/src/product/experts/cold-start-skill-bodies-{launch,growth,expansion}.ts` 全部 **71** 条声明，对比 `base/expert-tool-policy-core.ts` 的 `GROUP_TOOL_PROFILES` 与 `EXPERT_TOOL_PROFILES`。

| 声明文件与行号 | 技能 ID (`skillId`) | 负责席位 | 所属分组 / 当前策略 | 被拦截的必需核算器 (`requiredCalculators`) |
| :--- | :--- | :--- | :--- | :--- |
| `cold-start-skill-bodies-expansion.ts:L12` | `cross-border-category-feasibility` | `AGT-044` | 财务与合规 / `read-only-advisory` | `gross_margin_breakeven_roas`, `first_leg_dimensional_freight`, `tiered_1688_procurement_quote` |
| `cold-start-skill-bodies-expansion.ts:L22` | `p2s-ai-product-safety-certification` | `AGT-044` | 财务与合规 / `read-only-advisory` | `gross_margin_breakeven_roas` |
| `cold-start-skill-bodies-launch.ts:L9` | `ai-product-designer` | `AGT-009` | 产品与创新 / `workspace-authoring` | `first_leg_dimensional_freight`, `tiered_1688_procurement_quote` |
| `cold-start-skill-bodies-launch.ts:L10` | `competitor-deep-analysis` | `AGT-007` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas`, `listing_compliance_threshold` |
| `cold-start-skill-bodies-launch.ts:L11` | `creating-financial-models` | `AGT-009` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas`, `tiered_1688_procurement_quote`, `first_leg_dimensional_freight` |
| `cold-start-skill-bodies-launch.ts:L12` | `customer-rfm-analyzer` | `AGT-006` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas` |
| `cold-start-skill-bodies-launch.ts:L13` | `customer-voice-analyzer` | `AGT-006` | 产品与创新 / `workspace-authoring` | `listing_compliance_threshold` |
| `cold-start-skill-bodies-launch.ts:L14` | `joint-solution-blueprint` | `AGT-009` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas` |
| `cold-start-skill-bodies-launch.ts:L15` | `jtbd-analyzer` | `AGT-006` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas` |
| `cold-start-skill-bodies-launch.ts:L16` | `market-insight-product-selection` | `AGT-007` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas`, `first_leg_dimensional_freight`, `tiered_1688_procurement_quote` |
| `cold-start-skill-bodies-launch.ts:L17` | `p2s-category-trend-forecasting` | `AGT-007` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas` |
| `cold-start-skill-bodies-launch.ts:L18` | `p2s-causal-sentiment-attribution` | `AGT-006` | 产品与创新 / `workspace-authoring` | `listing_compliance_threshold` |
| `cold-start-skill-bodies-launch.ts:L19` | `p2s-competitor-new-product-detection` | `AGT-007` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas` |
| `cold-start-skill-bodies-launch.ts:L20` | `p2s-conjoint-analysis-product-design` | `AGT-009` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas`, `tiered_1688_procurement_quote` |
| `cold-start-skill-bodies-launch.ts:L21` | `p2s-latent-class-demand-segmentation` | `AGT-006` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas` |
| `cold-start-skill-bodies-launch.ts:L22` | `p2s-personabot-rag-profiling` | `AGT-006` | 产品与创新 / `workspace-authoring` | `listing_compliance_threshold` |
| `cold-start-skill-bodies-launch.ts:L23` | `p2s-product-category-opportunity-scoring` | `AGT-007` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas`, `tiered_1688_procurement_quote`, `first_leg_dimensional_freight` |
| `cold-start-skill-bodies-launch.ts:L24` | `to-tickets` | `AGT-009` | 产品与创新 / `workspace-authoring` | `listing_compliance_threshold` |
| `cold-start-skill-bodies-launch.ts:L25` | `trend-stage-timing-analyzer` | `AGT-007` | 产品与创新 / `workspace-authoring` | `gross_margin_breakeven_roas` |
| `cold-start-skill-bodies-launch.ts:L26` | `write-spec` | `AGT-009` | 产品与创新 / `workspace-authoring` | `listing_compliance_threshold`, `gross_margin_breakeven_roas` |

> **关键补充**：在 `commerce-session-bridge.ts` 中，除旧算子问题外，`sanitizeUntrustedReference` 逃逸 `<untrusted_reference>` 与 `<sage_context_bar>` 围栏标签 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:L126-L132]，`consumeSingleTurnMemorySkip` 实现单回合 `[本次不用]` 物理剥离长期记忆 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:L155-L168]——防注入与隐私控制扎实。

---

## `D-M6` 导航面 6 —「知识中心（六层归属本地知识库、Hybrid RAG、图谱与 `.sagepack` 验签挂载）」模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - 六层归属守卫：`apps/sage-shell/src/main/knowledge/knowledge-intersection-guard.ts`（728 行）、`apps/sage-shell/src/domain/knowledge-access.ts`
  - 检索索引：`apps/sage-shell/src/persistence/recall-index-sqlite.ts`（367 行）
  - `.sagepack` 验签与挂载：`apps/sage-shell/src/main/knowledge/sagepack-bundle.ts`（196 行）、`apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts`（980 行）、`apps/sage-shell/src/main/commerce/desktop-store-access-plan.ts`
- **成熟度评级**：**`HALF-WIRED`**。六层归属交集和防越权泄露设计非常严谨；但 `.sagepack` 云端挂载链缺失固定公钥（`pinnedPublicKeyPem`），存在实质信任链漏洞。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **六层归属三元交集守卫（`knowledge-intersection-guard.ts`）**：
   - 在检索入口强制执行 `组织授权 ∩ 专家/工作流声明 ∩ 本次选库边界 (KnowledgeSelectionIntent)`，涵盖 `personal/mine | org | business_domain/domain | business_scenario/scenario | company | sage_pack` 六层单选，**权限绝不向上冒泡** [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/knowledge-intersection-guard.ts:L1-L15]、[Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/knowledge-intersection-guard.ts:L48-L83]。
   - 选定外部动态容器不可达/过期时执行 fail-closed `coverageGap`，**绝不静默扩搜全工作区**；无权命中的标题/正文被物理剥离，仅返回诚实计数 `有 N 条你无权查看的依据` 并写入 `c07-ledger.ts` [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/knowledge-intersection-guard.ts:L9-L14]。
2. **本地 Hybrid RAG 索引（`recall-index-sqlite.ts`）**：
   - 通过 grep 验证 `recall-index-sqlite.ts` 基于 SQLite **FTS5 虚拟表 + BM25 排序**，同时结合 `embedding-client.ts` 向量召回实现本地混合检索（未引入额外原生 `sqlite-vec` 依赖）。
3. **关键实锤安全漏洞：`.sagepack` Ed25519 自签名信任绕过**：
   - `sagepack-bundle.ts` 的 `importSagepack(raw, options?)` 将 `options?.pinnedPublicKeyPem` 设计为**可选字段** [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/sagepack-bundle.ts:L160-L181]。当 `pinnedPublicKeyPem === undefined` 时，代码直接用包内自带的 `bundle.publicKeyPem` 验签 `bundle.signature`——**任何攻击者都可以生成一对临时 Ed25519 密钥、打包恶意知识库或扩展并自签名，100% 通过校验**！
   - 更关键的是：在 `access-plan-item-mounters.ts` 中，插件挂载路径（`L394-L397`）与知识包挂载路径（`L843-L846`）均为透传 `bundle.pinnedPublicKeyPem === undefined ? undefined : ...` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L393-L399]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L842-L848]；而在上游 `desktop-store-access-plan.ts` 中，脚本全文检索 `pinnedPublicKeyPem` 命中数为 **`0`**！这证实从 Store 云端拉取的 AccessPlan 挂载链**根本未注入官方固定公钥**。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **六层归属心智对个体卖家偏重、对企业团队恰如其分**：`我的 / 团队组织 / 业务域 / 业务场景 / 公司 / 官方包` 六层权限在多品牌/多店铺企业里非常合理，且防止跨店串数据和员工越权看利润底表。但对单人或 2-3 人小团队而言，创建知识库时面临六选一会产生明显困惑——默认应聚焦为「个人私有」与「官方专业包」，其余团队分层折叠在「协作与组织」切换后展开。
2. **「无权依据计数」是极佳的透明交互**：提示“有 N 条你无权查看的依据”既杜绝了信息泄露，又诚实告知回答可能受限于权限范围，避免卖家误判“AI 漏查了”。
3. **官方 `.sagepack` 缺少信任根会破坏商业付费心智**：既然官方知识包在商业上主打“已验证、签名可信的行业资产”，必须由应用内置固定公钥钉扎（Key Pinning）并在 UI 展示真实的签名验证徽章，而非可被自签伪造的空壳验签。

#### 模块关联问题锚点索引

| ID | module | direction | severity | area | runtime_tier | title | evidence | repo_only_fix |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UI-C20` | `D-M6` | `user_function` | `P0` | `security_packaging_ux` | `HALF-WIRED` | `.sagepack` `importSagepack` 允许省略 `pinnedPublicKeyPem` 导致自签名包通过验签，且 `desktop-store-access-plan.ts` 零处传参 | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/knowledge/sagepack-bundle.ts:L160-L181]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L394-L397]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L843-L846]` | 在官方 `sage_pack` / AccessPlan 挂载路径中强制要求 `pinnedPublicKeyPem`（从随包内置只读信任根读取并支持轮换列表），未钉扎时 fail-closed 拒绝。 |
| `UI-C21` | `D-M6` | `product_research` | `P2` | `surface_e2e_wiring` | `REAL-E2E` | 六层知识库归属对个人/小微卖家心智偏重，缺少单人模式精简呈现 | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/knowledge/knowledge-intersection-guard.ts:L48-L83]` | 单人/本地模式下新建知识库默认仅展示「我的」并折叠其余组织分层。 |

---

## `D-M7` 导航面 7 —「扩展（MCP 治理沙箱、连接器保险箱、技能 AST 扫描与市场投影）」模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - 扩展页与静态市场：`apps/sage-shell/src/product/app/desktop/extensions/extensions-page.tsx`（306 行）、`apps/sage-shell/src/product/plugin-market-registry.generated.ts`（39 行）
  - 运行时能力初始化与升级路径：`apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts`（340 行）
  - MCP 沙箱、熔断与技能安全扫描：`apps/sage-shell/src/host/stdio-mcp-sandbox.ts`（638 行）、`apps/sage-shell/src/host/mcp-circuit-breaker.ts`（279 行）、`apps/sage-shell/src/main/extensions/mcp.ts`（919 行）、`apps/sage-shell/src/base/skill-ast-scanner.ts`（190 行）
- **成熟度评级**：**`HALF-WIRED`**。沙箱与安全扫描处于行业前沿水准；但老用户升级初始化漏装内置 MCP 行、同步写配置吞掉 remint 异常、以及市场仍停留在 4 条不可直装目录是明显短板。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **「插件」Tab 重构与市场静态目录**：
   - `extensions-page.tsx` 将顶层标签收敛为 `EXTENSION_TABS = ['市场', '扩展包', '连接器', '技能']` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/extensions-page.tsx:L44-L48]，把原「插件」统一重塑为「扩展包」。
   - `plugin-market-registry.generated.ts` 仅含 **4 条目录项**（`seller-protocol`, `translator`, `browser-skill`, `modlens`），注释明确标注 `install actions are intentionally not wired (ADR-0477)` [Sanbao@d634ccfd | apps/sage-shell/src/product/plugin-market-registry.generated.ts:L1-L39]。
2. **关键实锤 Bug #1：老用户升级路径永远漏初始化内置 MCP 服务行（`runtime-capabilities-store.ts`）**：
   - `ensureRuntimeCapabilitiesPatchInitializedSync(paths)` 第 `276` 行：
     ```ts
     if (existsSync(capFile) || existsSync(patchFile)) return false
     ```
     [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L273-L285]。
   - **真实影响**：任何从旧版本升级、或者在首次运行前已存在 `runtime-capabilities.json` / `cordis.local.patch.yml` 的用户，启动时都会直接 `return false`，导致 `mcp-client-sage-commerce-operators`（核算算子 MCP）与 `mcp-client-sage-knowledge-recall`（知识召回 MCP）**永远不会被自动补齐**！用户必须手动进设置切换一次开关并重启才会生效。
3. **关键实锤 Bug #2：`applyRuntimeCapabilitiesSync` 吞掉 `applyLocalPatchRemint` 失败**：
   - `L263` 执行 `void applyLocalPatchRemint({ paths, patchBytes, writePatch: () => true }).catch(() => undefined)` 后立刻返回 `{ ok: true, config: next }` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L259-L264]，导致磁盘补丁已改但世代封印 remint 失败时 UI 仍显示保存成功。
   - 此外 `readRuntimeCapabilities` 在 JSON 损坏或 schema 不匹配时静默回退到默认配置无告警 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L90-L116]，且将 JSON 数组写入扩展名为 `.yml` 的 `cordis.local.patch.yml`（依赖 YAML 是 JSON 超集，但易误导运维手改）。
4. **stdio 沙箱、SSRF 熔断与技能四层扫描**：
   - `stdio-mcp-sandbox.ts` 实施 `shell: false`, `detached: true`（独立进程组）、最小白名单环境变量，明确拒绝用户覆盖 `NODE_OPTIONS`/`ELECTRON_RUN_AS_NODE`/`PYTHONPATH`/`LD_PRELOAD`/`DYLD_*` 并固定 `--use-system-ca` [Sanbao@d634ccfd | apps/sage-shell/src/host/stdio-mcp-sandbox.ts:L31-L32]、[Sanbao@d634ccfd | apps/sage-shell/src/host/stdio-mcp-sandbox.ts:L72-L119]。
   - `mcp-circuit-breaker.ts` 完整分类 `169.254.x.x`、云元数据域名、IPv6 映射地址及私网段，并提供三态熔断器 [Sanbao@d634ccfd | apps/sage-shell/src/host/mcp-circuit-breaker.ts:L9-L120]。
   - `skill-ast-scanner.ts` 覆盖 4 层扫描（零宽/bidi 隐写与隐藏 HTML 注释注入、禁访问凭证路径、`eval`/`execSync`/元数据 IP、压缩包相对路径穿越）[Sanbao@d634ccfd | apps/sage-shell/src/base/skill-ast-scanner.ts:L14-L190]。
   - **缺位核实**：全文检索 `GATE-ADM-7D` / `CapabilityFactRecord` 命中数为 **`0`**，表明桌面端尚未实现与跨仓契约对齐的 7 维扩展准入事实记录对象。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **市场投影的“看得到但装不了”落差**：保留 4 个高质量推荐项（如 `Seller Protocol`、`BrowserSkill`）但禁止一键直装是保守且安全的选择（避免第三方 npm `install` 脚本供应链风险），但应在 UI 给出更明确的“为何需手动审核/下一步怎么用”引导。
2. **老用户升级丢内置核算/检索工具是最致命的体验暗伤**：内置的 `sage-commerce-operators` 和 `sage-knowledge-recall` 是产品核心差异化能力，升级路径静默跳过初始化会导致老用户突然发现“模型不会调核算器/不会查知识库”。
3. **表单中残留协议术语**：`mcp-form-v2.tsx` 直接展示 `协议标准：OAuth 2.1 · PKCE S256 · RFC 8707`，`extensions-page-sections.tsx` 直接要求用户找 `SKILL.md` / `frontmatter`，对非工程卖家友好度偏低。

#### 模块关联问题锚点索引

| ID | module | direction | severity | area | runtime_tier | title | evidence | repo_only_fix |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UI-C22` | `D-M7` | `user_function` | `P0` | `main_host_runtime` | `HALF-WIRED` | `ensureRuntimeCapabilitiesPatchInitializedSync` 在旧文件存在时直接返回 `false`，导致升级用户漏装内置 MCP 行 | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L273-L285]` | 改为幂等合并模式：按用户配置中 `!== false` 的内置项逐行补齐缺失的 `mcp-client-sage-commerce-operators` / `mcp-client-sage-knowledge-recall`，保留已有行及显式禁用标记。 |
| `UI-C23` | `D-M7` | `user_function` | `P1` | `main_host_runtime` | `HALF-WIRED` | `applyRuntimeCapabilitiesSync` fire-and-forget 吞掉 `applyLocalPatchRemint` 失败 | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L259-L264]` | 切换调用点到 async `updateRuntimeCapabilities` 或将 remint 失败状态持久化并显式告知需重启修复。 |
| `UI-C24` | `D-M7` | `user_function` | `P2` | `main_host_runtime` | `EXPLICIT-GATED` | `GATE-ADM-7D` / `CapabilityFactRecord` 准入事实模型在桌面端缺位（0 命中） | `[Sanbao@d634ccfd \| apps/sage-shell/src/base/skill-ast-scanner.ts:L1-L190]` | 在扩展/技能准入流程中落地结构化 `CapabilityFactRecord` 落盘，衔接静态扫描与运行时审批。 |
| `UI-C25` | `D-M7` | `product_research` | `P2` | `security_packaging_ux` | `HALF-WIRED` | 扩展表单向卖家暴露 `OAuth 2.1 · PKCE S256 · RFC 8707` 与 `SKILL.md`/`frontmatter` 术语 | `[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/extensions/mcp-form-v2.tsx:L488-L488]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/extensions/extensions-page-sections.tsx:L36-L36]` | 将技术标准文本移入折叠「开发者详情」，并把“包含 SKILL.md 的目录”改写为“标准技能包文件夹”。 |

#### 补充代码核验：连接器密钥保险箱、技能 YAML 解析与四态挂载诚实度

- **连接器保险箱（`connector-secret-vault.ts`）**：强制 `safeStorage.isEncryptionAvailable()` 为真才写入密封信封（否则返回 `safe-storage-unavailable`），目录 `0700`、文件 `0600`、`openSync(..., O_NOFOLLOW)` 防符号链接劫持，并支持 `allSecretValuesForRedaction()` 供日志/stdio 脱敏器复用 [Sanbao@d634ccfd | apps/sage-shell/src/main/extensions/connector-secret-vault.ts:L1-L120]。
- **技能包扫描器的 YAML Frontmatter 简化正则（`skill-bundle-scan.ts`）**：`manifestHints` 使用正则 `^${key}:\s*"?([^"\n]+)"?\s*$` 解析 `name`/`version` [Sanbao@d634ccfd | apps/sage-shell/src/main/extensions/skill-bundle-scan.ts:L58-L69]；遇到单引号或 YAML 折叠块时会保留引号或漏读，影响导入回显名称。
- **MCP 挂载四态诚实度（`mcp.ts`）**：严格区分 `saved` / `mounted` / `saved-no-tools` / `unavailable` [Sanbao@d634ccfd | apps/sage-shell/src/main/extensions/mcp.ts:L9-L24]，杜绝“配置已保存即谎报已连接”。
- **市场注册表状态细节**：`browser-skill` 备注已通过 `0.2.2-rc.5` 隔离根安装与卸载零残留实测，`modlens` 仍为 `trust: 'unverified'`、`peerOk: 'unknown'` [Sanbao@d634ccfd | apps/sage-shell/src/product/plugin-market-registry.generated.ts:L37-L38]。

---

## `D-M8` 导航面 8 —「自动化（Cron/Watch/Webhook 触发器、巡检引擎与无头工作流执行器）」模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - 触发源：`apps/sage-shell/src/main/domain/launch-agent.ts`（212 行）、`watch-source.ts`（372 行）、`webhook-source.ts`（320 行）
  - 巡检引擎与无头执行：`apps/sage-shell/src/main/domain/cybernetic-patrol-engine.ts`（175 行）、`local-patrol-workflow.ts`（106 行）、`headless-workflow-executor.ts`（928 行）、`apps/sage-shell/src/persistence/patrol-sqlite-store.ts`（150 行）
  - 写入冻结守卫：`apps/sage-shell/src/main/shell/commerce-write-freeze.ts`（325 行）
  - UI：`apps/sage-shell/src/product/app/desktop/automation/{automation-form,deliverable-to-automation-modal}.tsx`
- **成熟度评级**：**`HALF-WIRED`**。安全边界（显式同意安装 LaunchAgent、回环 HMAC Webhook、巡检零模型调用/零自动回滚）极佳；但高频轮询、规则热重载缺失与术语外露仍需收口。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **LaunchAgent 定时唤醒（`launch-agent.ts`）**：
   - 强制要求 `userAuthorized === true` 才写入 `~/Library/LaunchAgents/com.sage.automation.<id>.plist`，拒绝符号链接目标，替换前先 `unload`，加载失败时自动恢复备份 plist 并重装 [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/launch-agent.ts:L102-L160]。
2. **目录监听与 Webhook 触发源（`watch-source.ts`, `webhook-source.ts`）**：
   - `watch-source.ts` 将首次枚举视为基线（防止开机瞬间为历史报表狂发工单），以 `mtimeMs:size` 快照去重 [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/watch-source.ts:L14-L28]。**注意**：顶部注释仍诚实写明“editing them needs a restart — the honest MVP limit”，尽管接口已暴露 `reload()` [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/watch-source.ts:L77-L77]。
   - `webhook-source.ts` 默认无规则不监听，仅绑定 `127.0.0.1:48123`，`kind` 当前仅支持 `'github'` [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/webhook-source.ts:L18-L24]、[Sanbao@d634ccfd | apps/sage-shell/src/main/domain/webhook-source.ts:L89-L89]，并强迫经过人工 Ticket 门禁。
3. **巡检引擎（`cybernetic-patrol-engine.ts`）与 `C7` 结算**：
   - 感知与门禁完全确定性执行（`costMicroUsd: 0, modelCalls: 0`），发现库存/净毛利跌破阈值或 4/24/72h 复核恶化 ≥ 20% 时绝不自动回滚，仅发送人工审批通知并触发 `createAutoGoldenEvalHarvester` 采集评测样本 [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/cybernetic-patrol-engine.ts:L4-L12]、[Sanbao@d634ccfd | apps/sage-shell/src/main/domain/cybernetic-patrol-engine.ts:L70-L95]、[Sanbao@d634ccfd | apps/sage-shell/src/main/domain/local-patrol-workflow.ts:L72-L85]。
   - **性能缺陷**：`engine.start()` 启动了一个 **每秒触发一次（`1000ms`）的 `setInterval`**，持续调用 `deps.store.reconcileOrphans` 和 `verifyDue()` 读写 SQLite [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/cybernetic-patrol-engine.ts:L157-L167]！对于以 4h/24h/72h 为复核周期的业务，1 Hz 轮询完全过度消耗 I/O 与电量。
   - `commerce-write-freeze.ts` 定义 `STRICT_READONLY`（默认）与 `GUARDED_WRITE` 双模式，在只读模式下未识别的变更按钮标签默认拦截 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/commerce-write-freeze.ts:L26-L38]。
4. **UI 术语泄露**：`automation-form.tsx:L350` 与 `deliverable-to-automation-modal.tsx:L496` 直接向卖家显示 `应用关闭时由系统后台定时唤醒执行（macOS LaunchAgents）`。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **「本地零成本巡检 + 恶化 20% 人工审批」极其符合跨境经营逻辑**：卖家完全信任“零大模型消耗、不动店铺后台、只帮我盯毛利和库存红线”的守护模式，比黑盒全自动调价/改出价更容易促成开启。
2. **Webhook 仅限 GitHub 对卖家实用性低**：跨境卖家日常对接的是 Shopify/ERP/物流/飞书通知，而非 GitHub PR；将 `webhook-source.ts` 扩展为通用 HMAC JSON Webhook（或隐藏在开发者高级选项下）更贴合目标客群。
3. **后台电量与静默功耗**：1 Hz SQLite 轮询在 MacBook 合盖/待机唤醒场景下不利于口碑，应改为基于最近 `dueAtMs` 动态调度或退避至 30-60s。

#### 模块关联问题锚点索引

| ID | module | direction | severity | area | runtime_tier | title | evidence | repo_only_fix |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UI-C26` | `D-M8` | `user_function` | `P1` | `main_host_runtime` | `HALF-WIRED` | `cybernetic-patrol-engine.ts` 以 `1000ms` 间隔 1 Hz 轮询 SQLite 孤儿对账与复核任务 | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/domain/cybernetic-patrol-engine.ts:L157-L167]` | 改为按 30-60s 周期或根据最近 `dueAtMs` 计算单次 `setTimeout` 唤醒（`registerExecutedPrescription` 时重算）。 |
| `UI-C27` | `D-M8` | `product_research` | `P2` | `security_packaging_ux` | `HALF-WIRED` | 自动化创建表单与转自动化弹窗直接暴露 `(macOS LaunchAgents)` 系统术语 | `[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/automation/automation-form.tsx:L350-L350]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/automation/deliverable-to-automation-modal.tsx:L496-L496]` | 改为卖家语言「应用关闭时也在 macOS 后台按时唤醒运行」。 |
| `UI-C28` | `D-M8` | `product_research` | `P2` | `main_host_runtime` | `HALF-WIRED` | `webhook-source.ts` 仅接受 `kind: 'github'`，且监听规则变更依赖重启提示 | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/domain/webhook-source.ts:L89-L89]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/main/domain/watch-source.ts:L26-L28]` | 将 GitHub Webhook 标记为开发者高级入口，并接线已存在的 `reload()` 避免修改后重启。 |

---

## `D-M9` Host 子进程运行时、进程守护、文件/命令沙箱与模型路由底座模块

#### 模块定位、核心源码边界与成熟度评级

- **成熟度评级**：**`HALF-WIRED`**（进程隔离与基础协议成熟度高，但缺失崩溃自愈与挂死看门狗，且存在升级补丁漏装、吞错裂脑及子进程守卫盲区）
- **核心架构定位**：负责 Electron 主进程与 `@deepseek-ai/cordis` / `dsh` 插件运行时之间的进程边界与通信底座。主进程以 `ELECTRON_RUN_AS_NODE=1` 拉起独立纯 Node 子进程，通过 FD-3/4 字节管道承载 `dsh-app://app` HTTP/流式请求，通过 FD-5 Node IPC 承载 allowlist `bridge-call` / `bridge-stream` 与 `safeStorage` 凭证预注入，并在 Host 侧安装 `ctx.sandbox`（Seatbelt）、`ctx.fs` 读守卫、`ctx.subprocess` ripgrep 守卫、审批/澄清中继与 BYOK 多级模型故障转移。
- **核心源码边界清单**：

| 子域 | 文件路径 | 行数 | 核心符号与职责 |
| --- | --- | --- | --- |
| 生命周期管理 | `apps/sage-shell/src/main/runtime/host-process.ts` | 758 | `ShellHostProcess`、`BridgeCallError`、`stopWithFacts`、`bridgeCall`、`bridgeStream` |
| 环境解析 | `apps/sage-shell/src/main/runtime/runtime.ts` | 88 | `resolveHostRuntime`、`resolveSageElectronPaths` |
| 启动水合 | `apps/sage-shell/src/main/runtime/boot-host-hydration.ts` | 112 | `createMainSafeStorageCipher`、`reconcileBootPolicyOrTrial`、`prepareBootAuthorityAndCredentials`、`runGatedBootHydrationAndHostStart` |
| 能力配置 | `apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts` | 340 | `readRuntimeCapabilities`、`buildCapabilityPatchRows`、`applyRuntimeCapabilitiesSync`、`ensureRuntimeCapabilitiesPatchInitializedSync`、`updateRuntimeCapabilities` |
| 清单观测 | `apps/sage-shell/src/main/runtime/runtime-inventory.ts` | 453 | `HostLiveInventoryActiveSnapshot`、`HostLiveInventoryUnavailableSnapshot` |
| 清单合成 | `apps/sage-shell/src/main/runtime/runtime-inventory-provider.ts` | 730 | `RuntimeInventoryProvider`、`RuntimeInventoryResult` |
| 就绪态门面 | `apps/sage-shell/src/main/runtime/runtime-inventory-readiness.ts` | 57 | `createRuntimeInventoryReadiness`（single-flight 非阻塞快照） |
| 电源锁 | `apps/sage-shell/src/main/runtime/power-blocker-runtime.ts` | 114 | `createPowerBlockerRuntime`（引用计数 + TTL 看门狗） |
| 电源锁原语 | `apps/sage-shell/src/main/runtime/power-blocker-lease.ts` | 86 | `createRefCountedPowerLock` |
| Host 入口 | `apps/sage-shell/src/host/index.ts` | 723 | `runShellHost`、`startHostProcess`、`routeRequest` |
| 组合装配 | `apps/sage-shell/src/host/composition.ts` | 163 | `createShellProfileContext`、`composeShellPatches`、`COMMERCIAL_HOST_HARDENING_ROWS` |
| 桥接实现 | `apps/sage-shell/src/host/bridge-endpoints.ts` | 3,717 | `hydrateSealedCredentialOverlay`、`resolveBridgeCall`、`resolveBridgeStreamCall`（**单体上帝文件**） |
| 占位处理器 | `apps/sage-shell/src/host/handler.ts` | 9 | `FetchHandler` 类型定义 |
| 会话分页 | `apps/sage-shell/src/host/session-page.ts` | 316 | `createSessionPageSource` |
| 审批中继 | `apps/sage-shell/src/host/approval-relay.ts` | 237 | `createApprovalRelay`、`installApprovalRelay` |
| 澄清中继 | `apps/sage-shell/src/host/user-questions-relay.ts` | 303 | `createUserQuestionsRelay`、`installUserQuestionsRelay` |
| 沙箱提供者 | `apps/sage-shell/src/host/sage-sandbox.ts` | 82 | `provideSageSandbox`（Seatbelt fail-closed） |
| 文件守卫 | `apps/sage-shell/src/host/sage-fs.ts` | 71 | `installSageFsGuard` |
| 子进程守卫 | `apps/sage-shell/src/host/sage-subprocess.ts` | 58 | `installSageSubprocessGuard` |
| 模型配置 | `apps/sage-shell/src/main/settings/model-config.ts` | 386 | `createModelConfig` |
| 模型探测 | `apps/sage-shell/src/main/settings/model-http-probe.ts` | 127 | `resolveProviderProbeTarget`、`probeModelProviderHttpAuth` |
| 模型路由 | `apps/sage-shell/src/main/settings/model-routing.ts` | 357 | `classifyRouteTier`、`resolveFailoverChain`、`resolveStrategyAwareRouteChain`、`createRouteHealthTracker` |
| 孤儿恢复 | `apps/sage-shell/src/main/session/startup-orphan-recovery.ts` | 696 | `runStartupOrphanRecovery` |

```mermaid
flowchart LR
  Renderer["Renderer (sandbox=true, zero preload)"] -->|"fetch dsh-app://app/.sage/*"| Main["Electron Main (caller-gate + route)"]
  Main -->|"FD-3 Request Pipe (framed + backpressure)"| Host["ShellHostProcess (ELECTRON_RUN_AS_NODE=1)"]
  Host -->|"FD-4 Response Pipe (framed + backpressure)"| Main
  Main <-->|"FD-5 Node IPC (BRIDGE_ENDPOINTS allowlist + credentials/hydrate)"| Host
  Host --> Sandbox["ctx.sandbox (Seatbelt fail-closed)"]
  Host --> FsGuard["ctx.fs (resolve + 5 read methods)"]
  Host --> SubGuard["ctx.subprocess (ripgrep only)"]
```

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 1.1 `ShellHostProcess` 单发终态生命周期、无崩溃自愈与挂死盲区

- **单发终态状态机（`P1`，对应 `SANBAO-06`）**：
  - 私有标记 `private terminal = false` 控制全实例寿命 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L141-L141]。
  - 不可用原因封闭枚举为 `'not-ready' | 'invalidated' | 'fatal' | 'exit' | 'disconnect' | 'stopped'` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L78-L84]。
  - 一旦 `invalidateSnapshot(reason)` 执行，`this.terminal = true` 不可逆置位、`runtimeGeneration += 1`、`runtimeEffective = undefined` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L631-L642]。
  - 再次调用 `start()` 会立刻 reject `'sage shell: host lifecycle cannot be reused'` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L189-L195]。
  - `exit` 与 `disconnect` 事件直接触发 `this.fail(...)`，清空所有 `pending` 与 `bridgePending` 并将其 reject 为 `bridge-host-lost` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L259-L270] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L650-L666]。**全仓无 Host Supervisor 自动退避重启机制**，子进程一次异常退出即导致整个桌面应用永久不可用。
- **三处超时/看门狗缺口**：
  1. **`start()` 无 `ready` 启动超时**：返回 `this.readyPromise`，但未挂任何定时器 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L189-L272]。若子进程在 `boot()`、Cordis 插件装配或 `observeRuntimeEffective()` 阶段死锁，启动流程永久挂起。
  2. **`fetch()` 转发无默认看门狗**：`bridgeCall()` 针对端点配置了 `10s / 20s / 25s / 120s` 多档超时 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L26-L29] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L699-L715]，但 `fetch()` 仅监听调用方传入的 `request.signal` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L275-L315]。若 Host 侧 handler 既不发响应头也不发 `error`，`pending` 条目将永久泄漏。
  3. **`bridgeStream()` 误用 10 秒只读超时**：第 745-750 行直接套用 `READONLY_BRIDGE_TIMEOUT_MS`（`10_000ms`）控制整个流式 RPC 的终局结算 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L745-L750]。任何超过 10 秒的合法流式会话都会被主进程提前删除 `bridgePending` 并报 `bridge-result-unknown`，后续到达的 `bridge-frame` 在第 571 行被静默丢弃 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L568-L582]。
- **正面亮点——优雅停机阶梯**：`stop()` 严格执行 `shutdown` IPC → 销毁 `requestPipe` 写端（触发子进程 FD-3 EOF）→ `10s` 等待 → `SIGTERM` → `5s` 等待 → `SIGKILL` → `5s` 超时抛错 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L318-L338]，且 `stopWithFacts()` 以 `budgetMs = 12_000` 产结构化 `stopped | failed | unknown` 分类 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L352-L370]。

###### `ShellHostProcess` 生命周期状态迁移与超时档位实盘表

| 阶段 / 操作 | 前置条件 / 触发源 | 状态迁移 / 行为 | 超时控制（实测常量） | 失败后果 |
| --- | --- | --- | --- | --- |
| 构造初始化 | `new ShellHostProcess(runtime)` | `snapshot.kind = 'unavailable'`, `reason = 'not-ready'`, `terminal = false` | 无 | — |
| `start()` 首次拉起 | `started === false && terminal === false` | `spawn` 子进程 + 暴露 FD-3/4/5 + 预发送 `credentials/hydrate` | **无 `ready` 启动超时** | 子进程卡死则永久挂起 |
| `start()` 终态复用 | `terminal === true`（`exit`/`disconnect`/`fatal`/`invalidated`/`stopped`） | 直接 reject `'sage shell: host lifecycle cannot be reused'` | 无 | 必须人工重启应用 |
| `ready` 握手核验 | 收到 IPC `type: 'ready'` | 校验 `profileGeneration` 与 `manifestSha256`，置 `kind = 'active'` | 无 | 不匹配则 `fail('fatal')` + `SIGTERM` |
| `fetch(request)` | `snapshot.kind === 'active'` | 帧化写 FD-3，流式读 FD-4，支持 `desiredSize <= 0` 背压 | **无默认看门狗**（仅依赖调用方 `signal`） | `pending` 永久驻留泄漏 |
| `bridgeCall()` 常规只读 | allowlist 命中 `BRIDGE_ENDPOINTS` | 经 FD-5 发送 `{ type: 'bridge-call' }` | `10_000ms`（`READONLY_BRIDGE_TIMEOUT_MS`） | 返 `bridge-result-unknown` |
| `bridgeCall()` 长耗时 | `attachment/upload-commit` / `officeToPdf/render` / `directory/pick` | 同上 | `120_000ms` | 返 `bridge-result-unknown` |
| `bridgeCall()` 探测 | `modelConfig/test` / `mcp/probe` | 同上 | `25_000ms` / `20_000ms` | 返 `bridge-result-unknown` |
| `bridgeStream()` 流式 | `BRIDGE_ENDPOINTS[endpoint] === 'stream'` | 严格递增 `seq` 回调 `onFrame` | **`10_000ms`（错误复用只读常量）** | 超过 10s 的流被截断并丢帧 |
| `stop()` 停机 | 主进程主动关闭 | `shutdown` IPC → destroy FD-3 → `10s` `SIGTERM` → `5s` `SIGKILL` | `10s + 5s + 5s`（`stopWithFacts` 预算 `12s`） | 分类为 `stopped/failed/unknown` |

###### `resolveHostRuntime` 环境清洗矩阵

| 环境变量类别 | 处理动作 | 源码锚点 | 风险/备注 |
| --- | --- | --- | --- |
| `NODE_OPTIONS` | **强制剔除** | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime.ts:L55-L55] | 防止注入 `--require` / `--inspect` |
| `LUTE_SHELL_*` / `SAGE_*` | **强制剔除** | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime.ts:L56-L57] | 防止向子进程泄漏壳层控制开关 |
| `DSH_HOME` | **剔除并覆写为 `paths.harnessHome`** | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime.ts:L58-L58] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime.ts:L78-L78] | 杜绝继承宿主机外部 Harness 目录 |
| `npm_*` / `pnpm_*` / `corepack_*` | **正则剔除** | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime.ts:L37-L37] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime.ts:L59-L59] | 防止包管理器变量干扰运行时 |
| `ELECTRON_RUN_AS_NODE` | **强制设为 `'1'`** | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime.ts:L71-L71] | 确保 Electron 二进制以纯 Node ABI 运行 |
| `DSH_PERMISSION_MODE` | `sandboxMode === 'read-only'` 时设为 `'read-only'` | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime.ts:L73-L76] | 与 Seatbelt 模式联动 |
| `SAGE_NODE_BINARY` | 直接 `input.env.SAGE_NODE_BINARY ?? input.execPath` | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime.ts:L80-L80] | **需确认打包态已忽略该变量防劫持** |

###### `model-routing.ts` 三层故障转移与冷却规则核验

| 维度 | 实装逻辑 | 源码锚点 |
| --- | --- | --- |
| 层级分类 | `LOCAL_PROVIDER_PATTERN` 或回环/私网 IP → `local`；`PROXY_PROVIDER_PATTERN` 或自定义 `baseURL` → `proxy`；`OFFICIAL_CLOUD_PROVIDERS` → `cloud` | [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-routing.ts:L43-L76] |
| 故障转移序 | `primary` → 其余非本地（`proxy`）→ 声明的 `local` → 自动发现的 `extraLocal`（按 `provider/model` 去重） | [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-routing.ts:L85-L104] |
| 策略重排 | `deep` 将匹配 `opus/reasoner/o1/o3/o4/r1/gpt-5.4/pro/sonnet-4` 前置；`fast` 将 `mini/flash/haiku/lite/nano/fast/turbo` 前置；支持 `stageModelPrefs` 强插首位 | [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-routing.ts:L109-L160] |
| 可重试错误域 | 仅 `401/403/429/5xx` 及 `AUTH/RATE_LIMIT/QUOTA/TIMEOUT/TRANSPORT/EMPTY_RESPONSE` 等触发换路；不吞参数错与上下文溢出 | [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-routing.ts:L165-L182] |
| 冷却窗口 | `429/RATE_LIMIT/QUOTA/ACCOUNT_QUOTA` 冷却 `60_000ms`；其余故障冷却 `180_000ms`（纯内存 `Map`，重启清零） | [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-routing.ts:L193-L226] |
| 规则容量上限 | `MAX_ROUTING_RULES = 64`，`MAX_FALLBACKS = 3`；坏档返回 `unavailable` 而非静默空规则 | [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-routing.ts:L14-L16] · [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-routing.ts:L269-L290] |

###### Host 安全守卫与中继防线覆盖对比

| 防线模块 | 拦截点 | 已覆盖范围 | 未覆盖/盲区 | 失败语义 |
| --- | --- | --- | --- | --- |
| `sage-sandbox.ts` | `ctx.sandbox.confine` | `read-only` / `workspace-write` 命令、PTY、Hook | 依赖调用方路由到 `ctx.sandbox` | fail-closed（抛 `SageSandboxUnavailableError`） |
| `sage-fs.ts` | `ctx.fs` 实例猴子补丁 | `resolve`、`stat`、`readText`、`streamText`、`readBytes`、`listDir` | **未直接包写/删方法**；不覆盖 ripgrep | 抛 `FS_SANDBOX_DENIED` |
| `sage-subprocess.ts` | `ctx.subprocess.spawn` | 仅 `rg` / `ripgrep`（含 `.exe`） | **非 ripgrep 命令直通**；盲信 `sandbox-exec` 前缀 | 默认直通（fail-open） |
| `approval-relay.ts` | `approval/request` waterfall | `prepend: true` 抢占；封闭 `'allowed-once' | 'rejected'`；MCP 重挂父会话 | 仅注入当前激活会话视图 | 撤回/销毁 fail-closed 为 `'cancelled'` |
| `user-questions-relay.ts` | `user-questions/request` | 选项白名单、ID 唯一性、长度截断 | 需依赖前端 UI 消费 | 销毁时 reject `ASK_ABORTED` |
| `composition.ts` | `createShellProfileContext` | 禁用 8 个上游遥测/账号行；`skippedBundles` 改 fail-loud | 依赖 `bundle` 包名不漂移 | 启动阶段直接抛错 |

##### 1.2 帧化 FD-3/4/5 IPC 协议、启动凭证预注入与吞错隐患

- **通道安全与背压控制**：
  - `spawn` 显式配置 `stdio: ['ignore', 'pipe', 'pipe', 'pipe', 'pipe', 'ipc']` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L198-L202]。
  - `stderr` 截断在 64 KiB 滚动尾部防止 OOM [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L231-L237]；但 `child.stdout?.pipe(process.stdout)` 未做限流或脱敏 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L238-L238]。
  - 请求管道与响应管道均实现了 `desiredSize <= 0` 暂停/恢复背压机制 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L488-L493] · [Sanbao@d634ccfd | apps/sage-shell/src/host/index.ts:L625-L630]。
  - `bridgeCall` / `bridgeStream` 在主进程侧强校验 `Object.hasOwn(BRIDGE_ENDPOINTS, endpoint)`，且将 `bridge-frame` 按严格递增 `seq` 丢弃重复与乱序帧 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L569-L581] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L678-L684]。
- **B-02 启动期 `credentials/hydrate` 凭证预注入链路**：
  - 主进程 `stageBootCredentials()` 将 `safeStorage` 解密凭证暂存内存，在 `spawn` 后立即通过 FD-5 发送 `credentials/hydrate`，绝不落盘也不污染子进程 `env` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L176-L186] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L217-L230]。
  - Host 侧 `startHostProcess()` 在 `runShellHost()` 之前先挂载 `onEarlyMessage` 缓存早期到达的 `credentials/hydrate` 条目，启动完毕后立即清除内存拷贝并卸载监听 [Sanbao@d634ccfd | apps/sage-shell/src/host/index.ts:L448-L492]。
  - `runShellHost()` 在挂载加固 MCP 连接器之前通过 `await new Promise((resolve) => setImmediate(resolve))` 让出一个事件循环 tick 读取 `initialCredentials()` [Sanbao@d634ccfd | apps/sage-shell/src/host/index.ts:L255-L261]。若主进程高负载导致 `child.send` 晚于该 tick 抵达，首轮 MCP 挂载会在无凭证状态发生；虽运行期收到 `credentials/hydrate` 后会触发 `hardenedMcp.reconcile()` [Sanbao@d634ccfd | apps/sage-shell/src/host/bridge-endpoints.ts:L3025-L3033]，但冷启动首轮仍可能短暂显示未授权。
- **Host 侧 IPC 应答缺少 `.catch`（新发现）**：`host/index.ts` 执行 `void answer.then((outcome) => { send(...) })` **无 `.catch()`** [Sanbao@d634ccfd | apps/sage-shell/src/host/index.ts:L696-L700]。任何未被内部捕获的异常都会变成 Host 子进程 `unhandledRejection`，且主进程只能苦等超时返回 `bridge-result-unknown`。
- **生产态强开 `--expose_gc`（新发现）**：`host/index.ts` 就绪后调用 `setFlagsFromString('--expose_gc')` 与 `runInNewContext('gc')`，并在 `4_000ms` 后再次强制 GC [Sanbao@d634ccfd | apps/sage-shell/src/host/index.ts:L512-L521]。该做法引入 V8 全局标志副作用，若 `4s` 定时器命中首轮表格解析或对话响应可能诱发 stop-the-world 停顿。
- **冷启动凭证水合吞错**：`runGatedBootHydrationAndHostStart()` 正确串行化 `runRootGate() -> hydrateHostOnBoot() -> startHost()`，但第 103 行 `await input.hydrateHostOnBoot().catch(() => undefined)` **静默吞没全部异常**，不落诊断日志也不提示用户 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/boot-host-hydration.ts:L93-L112]。
- **环境清洗与 `SAGE_NODE_BINARY`**：`resolveHostRuntime()` 严谨剔除了 `NODE_OPTIONS`、`LUTE_SHELL_*`、`SAGE_*`、`DSH_HOME` 及 `npm|pnpm|corepack_*`，强制 `ELECTRON_RUN_AS_NODE=1` 与独立 `DSH_HOME` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime.ts:L53-L79]；第 80 行允许 `input.env.SAGE_NODE_BINARY ?? input.execPath` 覆盖执行器 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime.ts:L80-L80]，需确保打包态严格忽略该环境变量。
- **Host 组合与商业硬化**：`composition.ts` 通过 `COMMERCIAL_HOST_HARDENING_ROWS` 显式禁用 `session-telemetry-otel`、`desktop-product-telemetry`、`product-analytics`、`deepseek-account`、`llm-deepseek-account` 等 8 个上游行，并将上游 `skippedBundles` 从静默跳过恢复为 fail-loud 抛错 [Sanbao@d634ccfd | apps/sage-shell/src/host/composition.ts:L50-L82]。

##### 1.3 `sage-fs` / `sage-sandbox` / `sage-subprocess` 沙箱边界审查

- **`sage-sandbox.ts`（Seatbelt Provider）**：设计严谨且 fail-closed，仅接收 `'read-only' | 'workspace-write'`；非 macOS 或 `sandbox-exec` 探针失败均抛 `SageSandboxUnavailableError`，绝不静默退回无沙箱执行 [Sanbao@d634ccfd | apps/sage-shell/src/host/sage-sandbox.ts:L44-L81]。受保护根集在启动时通过 `realpathSync(input.sageRoot)` 固化 [Sanbao@d634ccfd | apps/sage-shell/src/host/index.ts:L175-L175]。
- **`sage-fs.ts`（`ctx.fs` 守卫缺口）**：仅包裹 `fs.resolve` 与 5 个读方法 `['stat', 'readText', 'streamText', 'readBytes', 'listDir']` [Sanbao@d634ccfd | apps/sage-shell/src/host/sage-fs.ts:L19-L19] · [Sanbao@d634ccfd | apps/sage-shell/src/host/sage-fs.ts:L54-L69]。**写/删方法**未直接包一层 `check(args[0])`，依赖上游严格走 `resolve`；若出现预解析句柄复用或伪造 `targetKey` 绕过路径，则缺乏二次防线。
- **`sage-subprocess.ts`（`ctx.subprocess` 盲区，新发现）**：仅正则拦截 `^(?:rg|ripgrep)(?:\.exe)?$`，并直接放行 `program === SANDBOX_EXEC` [Sanbao@d634ccfd | apps/sage-shell/src/host/sage-subprocess.ts:L26-L30] · [Sanbao@d634ccfd | apps/sage-shell/src/host/sage-subprocess.ts:L48-L56]。任何其他经 `ctx.subprocess.spawn` 启动且未先经 `ctx.sandbox.confine` 的二进制（`python3`、`node`、`sh`、`cat` 等）都会无约束访问 `$SAGE_ROOT`；传入 `sandbox-exec` 时也未校验 `-p` 规则是否真正包含 `readDenyRoots`。

##### 1.4 `runtime-capabilities-store.ts` 升级漏装与 Remint 裂脑

- **升级 Profile 永久漏装内置 MCP（`P0`，对应 `SANBAO-05`）**：`ensureRuntimeCapabilitiesPatchInitializedSync()` 只要发现 `capFile` **或** `patchFile` 任一存在即直接 `return false` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L273-L285]。与同仓优秀的 `organization-policy-reconcile.ts`（**add-only 增量补齐漂移、不覆盖用户已改维度**） [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/organization-policy-reconcile.ts:L9-L22] 形成鲜明反差。存量用户或曾写入自定义插件行的 Profile 将永久缺失 `sage-commerce-operators` 与 `sage-knowledge-recall`。
- **`applyRuntimeCapabilitiesSync()` 吞没 Generation Remint 失败（新发现，`P1`）**：写盘补丁与能力文件后执行 `void applyLocalPatchRemint({ paths, patchBytes, writePatch: () => true }).catch(() => undefined)` 并直接返回 `{ ok: true, config: next }` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L259-L264]，造成磁盘补丁与活动 generation 封印静默裂脑。对比同文件异步函数 `updateRuntimeCapabilities()` 则正确 `await remint` 并检查 `outcome.kind === 'refused'` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L333-L339]。
- **会话搜索索引不落盘**：`sessionSearchEnabled` 启用时硬编码 `path: ':memory:'` [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L146-L148]，每次重启需重建或丢失。

##### 1.5 BYOK 模型路由、HTTP 探测、中继与电源租约

- **`model-config.ts` N+1 串行桥接与纯内存测通态**：`action === 'list'` 对每条路由串行调用 `credentials/describe` 与 `modelConfig/models`（N 条路由耗时 `1 + 2N` 次 IPC） [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-config.ts:L198-L235]；测试记录 `results = new Map<string, TestRecord>()` 仅存于内存 [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-config.ts:L189-L190]，重启即丢失。
- **`model-http-probe.ts`**：8 秒超时、仅 header 传 Key、严格区分 `401/403 -> auth_failed` / 超时 `unknown` / 断网 `unreachable` [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-http-probe.ts:L83-L126]。但探测 URL 未接入 `ssrf-guard.ts`（建议允许 `127.0.0.1`/localhost 用于 Ollama/LM Studio，但明确拒绝 `169.254.169.254` 等云元数据地址）。
- **`model-routing.ts`**：实现 `cloud -> proxy -> local` 三层故障转移、`balanced/deep/fast` 策略重排、`primary/deepAnalysis/structuredData` 阶段覆盖与 `60s / 180s` 冷却 trackers，且不吞参数错/上下文溢出 [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-routing.ts:L61-L104] · [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-routing.ts:L165-L226]。
- **中继与基础设施组件健康度**：
  - `approval-relay.ts` 使用 `prepend: true` 抢占 waterfall，决策词表封闭为 `'allowed-once' | 'rejected'`，撤回/销毁均 fail-closed 为 `'cancelled'`，支持 `mcp__` 子会话重挂至 `parentSession` 与 `turnTainted` 污点标记 [Sanbao@d634ccfd | apps/sage-shell/src/host/approval-relay.ts:L120-L237]。
  - `user-questions-relay.ts` 严格校验答案 ID 唯一性与选项白名单 [Sanbao@d634ccfd | apps/sage-shell/src/host/user-questions-relay.ts:L161-L192]。
  - `power-blocker-runtime.ts` 实现按 key 引用计数、幂等 `release()` 与 `ttlMs` 自动释放 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/power-blocker-runtime.ts:L51-L96]。
  - `startup-orphan-recovery.ts` 在启动期重放 `bindings.json.journal` 并扫描跨启动未闭合账本动作 [Sanbao@d634ccfd | apps/sage-shell/src/main/session/startup-orphan-recovery.ts:L309-L330]。
  - `runtime-inventory-readiness.ts` 明确记录暖启动扫描耗时 `8.8s`、打包冷启动超过 `24s`，通过 single-flight 异步化避免阻塞渲染进程 5s 超时 [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-inventory-readiness.ts:L3-L57]。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **挂机稳定性与“崩溃永死”心智冲突**：跨境卖家在旺季（黑五、Prime Day）常连续挂机跑选品、竞品监控与巡检。单次 Node 子进程崩溃即导致 `ShellHostProcess` 进入不可逆 `terminal = true` 终态，在非技术卖家眼中等同于“软件彻底挂了只能强退”。引入带退避上限（如 3 次/5 分钟）的 Host Supervisor + 一键重连状态条，是桌面产品走向商业可靠的必经台阶。
2. **静默降级破坏排障信心**：当老用户升级后因 `ensureRuntimeCapabilitiesPatchInitializedSync` 早退缺失内置 MCP 算子、或启动期 `hydrateHostOnBoot` 吞错、或 `applyRuntimeCapabilitiesSync` 吞掉 remint 失败时，产品没有任何可行动的中文提示，卖家只会觉得“毛利算不了/知识库搜不到”。
3. **BYOK 模型路由的工程超前 vs 体验欠账**：`model-routing.ts` 支持三层容灾和阶段路由，能力远超普通竞品；但“测通结果重启清零”让普通卖家每次重启都要面对一片“未测试”空白状态，容易引发“是不是 Key 失效了”的焦虑。
4. **可维护性架构债**：`bridge-endpoints.ts` 已膨胀至 `3,717` 行单体，且缺少顶层异常兜底 `.catch`。应按域拆分为 `bridge-session.ts`、`bridge-credentials.ts`、`bridge-mcp.ts`、`bridge-files.ts`，并在主/子 IPC 边界统一封装 `{ ok: false, code }`。

#### 模块关联问题锚点索引

| 候选 ID | 对应 `SANBAO` | 方向 | 严重度 | area | runtime_tier | 问题摘要 | 证据锚点 | 单仓独立修复方向 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `CORE-C01` | `SANBAO-05` | `user_function` | `P0` | `main_host_runtime` | `main-host` | 升级 Profile 存在 `capFile` 或 `patchFile` 时永久跳过内置 MCP 算子/知识库自动初始化 | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L273-L285] | 仿照 `organization-policy-reconcile.ts` 改为 add-only 幂等补齐缺失的 `sage-commerce-operators` 与 `sage-knowledge-recall` |
| `CORE-C02` | `SANBAO-06` | `both` | `P1` | `main_host_runtime` | `main-host` | `ShellHostProcess` 单发终态无崩溃自动重启，且缺失 `ready` 启动超时与 `fetch()` 挂死看门狗 | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L141-L141] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L189-L272] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L631-L642] | 封装 Host Supervisor（区分主动 stop 与意外退出，退避重启）并补 `ready` 超时与 `fetch` 看门狗 |
| `CORE-C03` | 新增 | `user_function` | `P1` | `main_host_runtime` | `main-host` | `applyRuntimeCapabilitiesSync` 吞没 `applyLocalPatchRemint` 失败仍返回 `{ ok: true }`，导致补丁与 generation 封印裂脑 | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L259-L264] | 禁止 fire-and-forget 吞错；改为 await 态 `updateRuntimeCapabilities` 或失败时回滚并返回 `remint-failed` |
| `CORE-C04` | 新增 | `user_function` | `P1` | `main_host_runtime` | `main-host` | `sage-subprocess.ts` 仅拦截 `rg`/`ripgrep` 并盲信 `sandbox-exec` 前缀，其余 `ctx.subprocess.spawn` 可绕过 Seatbelt | [Sanbao@d634ccfd | apps/sage-shell/src/host/sage-subprocess.ts:L26-L57] | 盘点全部 `ctx.subprocess.spawn` 调用方，默认 fail-closed 套用 Seatbelt 或白名单免包 |
| `CORE-C05` | 新增 | `user_function` | `P1` | `main_host_runtime` | `main-host` | `host/index.ts` `void answer.then(...)` 缺 `.catch()`；`bridgeStream` 复用 10s 只读超时截断长流 | [Sanbao@d634ccfd | apps/sage-shell/src/host/index.ts:L696-L700] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L745-L750] | 给 IPC 应答链补 `.catch` 返回 `bridge-internal-error`；流式通道改用帧间 idle 心跳超时 |
| `CORE-C06` | 新增 | `user_function` | `P2` | `main_host_runtime` | `main-host` | `boot-host-hydration.ts` 吞没 `hydrateHostOnBoot()` 异常；`host/index.ts` 生产态强开 `--expose_gc`；`model-config.ts` N+1 串行桥接与纯内存测通态 | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/boot-host-hydration.ts:L103-L103] · [Sanbao@d634ccfd | apps/sage-shell/src/host/index.ts:L512-L521] · [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-config.ts:L189-L235] | 上报水合失败诊断码；评估移除 `--expose_gc`；并行化 `model-config` `list` 并持久化脱敏测通摘要 |
| `CORE-C07` | 新增 | `product_research` | `P2` | `main_host_runtime` | `main-host` | `bridge-endpoints.ts` 膨胀为 3,717 行单体；`sage-fs.ts` 仅包裹读方法未二次校验写句柄；`model-http-probe.ts` 未拒元数据 IP | [Sanbao@d634ccfd | apps/sage-shell/src/host/bridge-endpoints.ts:L1-L30] · [Sanbao@d634ccfd | apps/sage-shell/src/host/sage-fs.ts:L19-L69] · [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-http-probe.ts:L83-L126] | 按域拆分 `bridge-endpoints.ts`；在 `sage-fs.ts` 对写/删方法补 `check(args[0])`；探测 URL 拒绝云元数据地址 |

---

## `D-M10` 身份保险箱（OIDC / `safeStorage`）、端云商业同步、`AccessPlan` 五类挂载器与租户隔离模块

#### 模块定位、核心源码边界与成熟度评级

- **成熟度评级**：**`HALF-WIRED`**（密码学内核 `security/oidc/*` 与多店铺分区设计扎实，但存在 **4 处实锤 P0** 信任锚穿透、跨账号串漏、Keychain 误删与 SSRF 绕过缺陷）
- **核心职责**：管理 `safeStorage` 密封的 OIDC 会话与实例 API Key 保险箱、Authorization Code + PKCE S256 登录/刷新/吊销、断网离线主权降级、多计费主体账本与 Store 目录/需求登记持久化、`AccessPlan` 验签解包与全 6 类资产幂等挂载、`AccessReceipt` 离线退避队列、Electron 多店铺隔离分区、SSRF/路径越狱守卫及登出残余物理清理。
- **核心源码边界清单**：

| 子域 | 文件路径 | 行数 | 核心符号与职责 |
| --- | --- | --- | --- |
| 会话保险箱 | `apps/sage-shell/src/main/authority/token-vault-persistence.ts` | 380 | `createPersistentTokenVault`、`readAndHydrateIntoVault`、`createMainAuthorityVault` |
| 密钥保险箱 | `apps/sage-shell/src/main/authority/sealed-credential-store.ts` | 322 | `createSealedCredentialStore`、`migrateAndScrubHarnessCredentialsYaml` |
| OIDC 适配 | `apps/sage-shell/src/main/authority/oidc-adapter.ts` | 447 | `createOidcAdapter`（`signIn`、`refreshSession`、`revokeRefreshToken`） |
| 刷新状态机 | `apps/sage-shell/src/main/authority/identity-session-manager.ts` | 143 | `createIdentitySessionManager`（single-flight + CAS + 离线降级） |
| 离线主权 | `apps/sage-shell/src/main/authority/offline-sovereignty.ts` | 65 | `enterOfflineSovereignSession`（内存态 24h 只读/本地操作员会话） |
| 组织策略 | `apps/sage-shell/src/main/authority/organization-policy.ts` | 262 | `loadOrganizationPolicy`（只读实时校验） |
| 策略对账 | `apps/sage-shell/src/main/authority/organization-policy-reconcile.ts` | 258 | `expectedOrganizationPolicyGrants`（add-only 增量补齐） |
| 根归属锁 | `apps/sage-shell/src/main/authority/root-owner.ts` | 173 | `ROOT_OWNER_FILE` / `root-owner.json` 原子密封事务 |
| 试用模式 | `apps/sage-shell/src/main/authority/trial-mode.ts` | 529 | `decideTrialWorkspace`（构建态判定，防数据根重叠） |
| OIDC 内核 | `apps/sage-shell/src/security/oidc/{callback,id-token,index,jws,metadata,refresh-continuity}.ts` | 328 | `verifyCompactJws`、`verifyIdToken`、`verifyRefreshedIdToken`、`verifyAuthorizationCallback`、`verifyPkceS256` |
| 策略/能力核 | `apps/sage-shell/src/security/{identity-policy,capability-registry}.ts` | 1,369 | 身份策略裁决与 C2D 注册表快照内核 |
| 计划处理器 | `apps/sage-shell/src/main/commerce/access-plan-session-handlers.ts` | 796 | 远端拉取验签后构造 `knowledgeBases` / `extensionPackages` / `skills` / `workflows` / `experts` 规格 |
| 资产挂载器 | `apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts` | 980 | 全 6 类资产幂等复用检查与落盘挂载器 |
| 回执队列 | `apps/sage-shell/src/main/commerce/access-plan-receipt-queue.ts` | 558 | 基于 `idempotency_key` 的指数退避队列与 `failed_terminal` 状态机 |
| Store 客户端 | `apps/sage-shell/src/main/commerce/desktop-store-client.ts` | 1,102 | `/api/desktop/store/*` HTTPS 客户端 |
| 计划验签 | `apps/sage-shell/src/main/commerce/desktop-store-access-plan.ts` | 794 | `frozenPlanDigest` TOCTOU 校验与回执编解码 |
| 计费账本 | `apps/sage-shell/src/main/commerce/billing-account-store.ts` | 493 | `billing-account-state.v1.json` 持久化与个人兜底 |
| 目录与登记 | `apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts` | 457 | `store-workflows-cache.v1.json` 与 `store-signups.v1.json` 离线队列 |
| 治理客户端 | `apps/sage-shell/src/main/commerce/desktop-governance-client.ts` | 245 | `createDesktopGovernanceClient` |
| 店铺分区 | `apps/sage-shell/src/main/commerce/store-electron-partition.ts` | 72 | `createElectronPartitionDriver`（`persist:sage_store_*`） |
| 知识包验签 | `apps/sage-shell/src/main/knowledge/sagepack-bundle.ts` | 196 | `importSagepack`（Ed25519 验签） |
| 残余清理 | `apps/sage-shell/src/main/security/session-purge.ts` | 108 | `purgeSessionResidue`（**全仓零调用死代码**） |
| 审计账本 | `apps/sage-shell/src/main/security/c07-ledger.ts` | 198 | `createC07Ledger`（`0700/0600` 原子写、500 条上限） |
| 路径越狱 | `apps/sage-shell/src/main/security/path-jail.ts` | 109 | `assertSafePath`、`checkSafePath` |
| SSRF 守卫 | `apps/sage-shell/src/main/security/ssrf-guard.ts` | 161 | `isPrivateHost`、`checkSsrfUrl`、`resolveProxyForUrl`、`checkRedirectHop` |

```mermaid
flowchart TD
  Payload["远端下载 Bundle (untrusted verified.bundle)"] -->|"L443 / L465 直接透传 bundle.pinnedPublicKeyPem"| Mounter["access-plan-item-mounters.ts (L393-399 / L842-847)"]
  Mounter -->|"传入攻击者可控或 undefined 的 pinnedPublicKeyPem"| Import["sagepack-bundle.ts importSagepack (L160-172)"]
  Import -->|"undefined 时跳过钉扎 / 非空时与 bundle.publicKeyPem 自比对"| Accept["任意自签 Ed25519 .sagepack 落盘解包"]
```

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 2.1 `safeStorage` 保险箱毁档缺陷与断网误删登录态（`P0` + `P1`）

- **Keychain 瞬态拒绝永久销毁合法会话文件（`P0`，对应 `SANBAO-01`）**：
  - `readAndHydrateIntoVault()` 在 `input.cipher.decryptString(buf)` 抛出**任何异常**时（包括 macOS Keychain 弹窗点“拒绝 / Deny”、钥匙串锁定、系统瞬态不可用），无差别调用 `quarantineCorruptFile(input.filePath)` 将合法 `session-vault.sealed.v1` 移走并返 `{ state: 'corrupt' }` [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/token-vault-persistence.ts:L226-L234]。用户一次误点拒绝即永久丢失登录态，无法重试。
- **断网触发 `identity-refresh-unavailable` 仍物理删除密封会话（新发现，`P1`）**：
  - `identity-session-manager.ts` 在 `refresh()` 失败时（无论错误码是 `identity-refresh-rejected` 还是服务端**不可达** `identity-refresh-unavailable`），第 76 行**一律抢先调用 `deps.vault.clearIfCurrent(lease)`** [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/identity-session-manager.ts:L74-L86]。
  - `token-vault-persistence.ts` 中 `clearIfCurrent()` 直接执行 `clearSealedSessionFile(filePath)` 删除磁盘上的 `session-vault.sealed.v1` [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/token-vault-persistence.ts:L325-L331]。
  - 尽管紧接着第 80 行会降级进入内存态离线主权会话（按 `offline-sovereignty.ts` 设计绝不落盘） [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/offline-sovereignty.ts:L9-L14] · [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/offline-sovereignty.ts:L48-L65]，但一旦断网期间退出重开，即使网络恢复且 IdP 从未吊销 refresh_token，卖家仍被迫重新走完浏览器登录。
- **`sealed-credential-store.ts` 损坏静默清空诱发全量覆写（新发现，`P1`）**：
  - `readStoredEntries()` 在 `instance-secrets.vault.json` JSON 解析失败或 `schemaVersion` 不符时静默返回空对象 `{}`，既不隔离备份也不报错 [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/sealed-credential-store.ts:L96-L116]。
  - 随后用户只要新增任意一条 Key，`setSecret()` 会基于该空对象写回文件，**静默覆盖抹除其余全部已保存的 API Key** [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/sealed-credential-store.ts:L164-L169]。
- **开发态强制关闭 `safeStorage`**：`createMainAuthorityVault()` 写死 `cipher: input.isPackaged ? input.cipher : null` [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/token-vault-persistence.ts:L369-L374]，属于有意的开发态免弹窗取舍，但使 dev 与 packaged 在 Keychain 行为上存在分叉。

##### 2.2 `AccessPlan` 自带公钥信任锚穿透漏洞（实锤 `P0`）

- **三级漏洞链路完整验证**：
  1. `access-plan-session-handlers.ts` 在解包远端 `knowledge_base`（第 443 行）与 `extension_package`（第 465 行）时，直接从不可信下载载荷自身提取 `bundle.pinnedPublicKeyPem` 透传 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-session-handlers.ts:L437-L469]。
  2. `access-plan-item-mounters.ts` 在 `unpackAndMountHostExtensionPackage()`（第 394-397 行）与 `knowledge_base` 挂载分支（第 843-846 行）将该载荷提供的 `pinnedPublicKeyPem` 传给 `importSagepack()` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L393-L399] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L842-L847]。
  3. `sagepack-bundle.ts` 的 `importSagepack()` 第 170 行仅在 `options?.pinnedPublicKeyPem !== undefined` 时比对 `options.pinnedPublicKeyPem !== bundle.publicKeyPem` [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/sagepack-bundle.ts:L160-L172]。**攻击面双重成立**：要么把载荷内 `pinnedPublicKeyPem` 设为自己的公钥完成自证；要么干脆省略该字段使 `options?.pinnedPublicKeyPem === undefined`，跳过钉扎校验直接接受任意自签 Ed25519 `.sagepack` 落盘解包！
- **6 类挂载器覆盖核查与残留问题**：
  - `access-plan-item-mounters.ts` 完整实现 6 类 `asset_kind`：`skill`（L722）、`tool_service`（L754）、`extension_package`（L785）、`knowledge_base`（L829）、`workbench`（L888）及兜底 `workflow`（L946） [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L722-L980]。
  - `skill` 分支在无 `artifact_sha256` 且缺失 `skillSpec?.files` 时会合成占位 `SKILL.md`（`执行 ${item.slug} 只读受控规程。`） [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L724-L734]。
  - `tool_service` 生产分支中遗留测试后门 `if (connSpec?.simulateFailureCode !== undefined)` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L756-L758]。
  - `access-plan-receipt-queue.ts` 退避队列健全：采用 `writeAtomicJson0600Fsync` 先落盘后发网、上限 `64` 条 / `256 KiB`、`BACKOFF_SCHEDULE_MS = [2s, 4s, 8s, 16s, 32s, 64s, 128s, 300s]` 指数退避、确定性 `idempotency_key`（`aprcpt_` + 48 hex）、终态 `failed_terminal`，且**主动以 `accountIdSha256` 哈希防跨租户泄漏** [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-receipt-queue.ts:L1-L40] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-receipt-queue.ts:L157-L175] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-receipt-queue.ts:L414-L444]——与 `billing-account-store.ts` 及 `store-catalog-and-signups.ts` 缺乏属主字段形成鲜明反差（可作为本仓统一租户隔离改造范本）。

##### 2.3 跨账号串漏、`purgeSessionResidue` 死代码与 OIDC 细节审查

- **A→B 账号串漏风险（`P0`，对应 `SANBAO-02`）**：
  - `billing-account-state.v1.json` 持久化结构 `PersistedBillingAccountDocument` 无 `(issuer, subject)` 属主字段 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/billing-account-store.ts:L41-L50]。
  - `store-signups.v1.json` 持久化结构 `PersistedSignupsLedgerDocument` 同样无 `(issuer, subject)` 属主字段 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:L122-L126]。`flushPendingSignups()` 会将全部 `queued_local` 登记以新账号 B 的身份冒名上报 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:L431-L455]；`mergeItemsWithSignups()` 亦未按 `accountId` 过滤需求账本 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:L241-L250]。
  - **`purgeSessionResidue` 100% 死代码**：全仓 `grep purgeSessionResidue` 仅命中定义处 `session-purge.ts:65`，零生产调用方 [Sanbao@d634ccfd | apps/sage-shell/src/main/security/session-purge.ts:L65-L65]。
- **`oidc-adapter.ts` 初次登录误取 `id_token.exp`（`P1`，对应 `SANBAO-08`）**：
  - `signIn()` 直接将 `expiresAt` 写为 `new Date(claims.exp * 1000).toISOString()`（即 `id_token.exp`），忽略 `record.expires_in` 与 `access_token.exp` [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/oidc-adapter.ts:L292-L302]。
  - 同文件 `refreshSession()` 却正确校验 `record.expires_in` [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/oidc-adapter.ts:L363-L366]。
- **`security/oidc/*` 密码学内核质量极高（附 2 处微瑕疵）**：
  - `jws.ts` 严格校验 base64url 重编码一致、拒 `alg: none`、拒 `crit` 扩展、强制单 `kid` 命中及密钥类型匹配 [Sanbao@d634ccfd | apps/sage-shell/src/security/oidc/jws.ts:L13-L88]。微瑕疵：未在 JWK 携带 `use`/`alg` 时校验 `jwk.use === 'sig'`。
  - `id-token.ts` 与 `callback.ts` 使用 `timingSafeEqual` 防时序攻击 [Sanbao@d634ccfd | apps/sage-shell/src/security/oidc/id-token.ts:L6-L9] · [Sanbao@d634ccfd | apps/sage-shell/src/security/oidc/callback.ts:L5-L8]。
  - **微瑕疵（新发现）**：`refresh-continuity.ts` 的 `sameAudience(left, right)` 仅比较 `length` 与 `left.every(x => set.has(x))` [Sanbao@d634ccfd | apps/sage-shell/src/security/oidc/refresh-continuity.ts:L29-L33]，当 `left = ['a', 'a']`、`right = ['a', 'b']` 时误判为 `true`（未对 `left` 去重）。
- **`desktop-governance-client.ts` 硬锁定 `personal` 账号（`P1`，对应 `SANBAO-14`）**：`resolveAccount()` 硬过滤 `account.kind === 'personal'`，存在多个个人账号即拒绝 `store-account-selection-required`，阻塞企业/团队计费主体 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L205-L217]。
- **过时注释引用**：`desktop-store-client.ts` 顶部契约注释仍写 `Sage-2.0 cc86a07`，未随上游 `cc834664` 同步 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-store-client.ts:L5-L11]。

##### 2.4 `ssrf-guard.ts` IPv4-mapped IPv6 十六进制归一化绕过漏洞（实锤 `P0`）

- **实测可复现绕过**：`isPrivateIpv6()` 第 68-69 行使用正则 `/^::ffff:(\d+\.\d+\.\d+\.\d+)$/u` 检测 IPv4-mapped IPv6 [Sanbao@d634ccfd | apps/sage-shell/src/main/security/ssrf-guard.ts:L63-L71]，但 `checkSsrfUrl()` 先执行了 `parsed = new URL(trimmed)` [Sanbao@d634ccfd | apps/sage-shell/src/main/security/ssrf-guard.ts:L100-L124]。
  - Node.js 实测输出：`new URL('https://[::ffff:169.254.169.254]/').hostname` → **`"[::ffff:a9fe:a9fe]"`**、`new URL('https://[::ffff:127.0.0.1]/').hostname` → **`"[::ffff:7f00:1]"`**，正则返回 **`false`**，云元数据地址与回环地址直接绕过 `checkSsrfUrl()`！
  - 受影响调用方：`storefront-service-bridge.ts`、`store-proxy-killswitch.ts` 与 `connector-registry.ts`。
- **DNS Rebinding 边界**：`checkSsrfUrl()` 不执行 DNS 解析，若无连接层 IP pinning 仍存重绑定风险。
- **正面亮点**：
  - `store-electron-partition.ts` 对分区名强校验 `/^persist:sage_store_[a-z0-9_-]{1,48}$/u`，`setProxy` 后强制 `closeAllConnections()` 防止旧 socket 泄密，并强校验 `WebContents.session === ses` 与 `origin` 一致 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-electron-partition.ts:L14-L60]。
  - `path-jail.ts` 通过递归祖先 `realpathSync` 解决尚不存在目标与悬空符号链接逃逸 [Sanbao@d634ccfd | apps/sage-shell/src/main/security/path-jail.ts:L53-L96]。
  - `c07-ledger.ts` 采用 `0700/0600` 原子写、500 条滚动上限与坏档自动隔离备份 [Sanbao@d634ccfd | apps/sage-shell/src/main/security/c07-ledger.ts:L180-L198]。
  - `trial-mode.ts` 通过构建标记判定试用态，并经 `realpath` 双向检测防止 `SAGE_TRIAL_WORKSPACE` 与 `$SAGE_ROOT` 重叠（如 `/tmp` vs `/private/tmp`） [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/trial-mode.ts:L55-L94]。

###### `session-vault.sealed.v1` 与 `instance-secrets.vault.json` 异常路径破坏性矩阵

| 场景 | 触发模块与行号 | 当前代码行为 | 是否销毁合法文件 | 应有行为 |
| --- | --- | --- | --- | --- |
| Keychain 未就绪 (`isEncryptionAvailable() === false`) | `token-vault-persistence.ts:195-197` | 返回 `{ state: 'cipher-unavailable' }` | 否（正确保留） | 保持 |
| Keychain 弹窗点“拒绝 / Deny”抛异常 | `token-vault-persistence.ts:226-234` | `quarantineCorruptFile()` 隔离移走并返 `corrupt` | **是（P0 误杀）** | 保留原文件，返 `cipher-unavailable` 引导重试 |
| 密文 JSON 结构非法 / 符号链接 / 超限 | `token-vault-persistence.ts:191-225` | `quarantineCorruptFile()` 并返 `corrupt` | 是（合理） | 保持 |
| 刷新令牌时断网（`identity-refresh-unavailable`） | `identity-session-manager.ts:74-86` | **先 `clearIfCurrent` 删盘**，再降级内存离线会话 | **是（P1 误删）** | 保留密封文件，仅切换内存离线主权态 |
| 刷新令牌被 IdP 拒绝（`identity-refresh-rejected`） | `identity-session-manager.ts:76-89` | `clearIfCurrent` 删盘，不进入离线主权态 | 是（正确） | 保持 |
| `instance-secrets.vault.json` JSON 损坏 | `sealed-credential-store.ts:96-116` | 静默返回 `{}`，无隔离无告警 | 否（但**下次 `setSecret` 覆写全量清空！**） | 备份隔离并拒写，返 `vault-corrupt` |
| 显式登出（`signOut()`） | `token-vault-persistence.ts:310-313` | 仅 unlink `session-vault.sealed.v1` | —（**未清账本/缓存/登记**） | 联动按属主隔离 + 调用 `purgeSessionResidue` |

###### `AccessPlan` 6 类资源挂载器完整度与风险对照表

| `asset_kind` | 源码行号（`access-plan-item-mounters.ts`） | 落盘目标 | 安全校验与幂等性 | 已知问题 |
| --- | --- | --- | --- | --- |
| `skill` | `L722-L752` | `$DSH_HOME/skills/<slug>` + `extensions` `skills` 层 | `scanSkillContentSecurity` AST 扫描、非空正文校验 | 无 `artifact_sha256` 且缺 `files` 时合成占位 `SKILL.md` |
| `tool_service` | `L754-L783` | `connectorRegistry` + `extensions` `connectors` 层 | 复用检测、未授权落 `pending-auth-or-restart` | **生产分支残留测试后门 `simulateFailureCode`** |
| `extension_package` | `L785-L827` | `extensions/<slug>`（`unpackAndMountHostExtensionPackage`） | 路径穿越校验、复用检测、重启感知 | **透传载荷自带 `pinnedPublicKeyPem`（P0）** |
| `knowledge_base` | `L829-L886` | Layer 6 `sage_pack` 目录 + 知识库索引 | 6 层 `ownershipScope` 合法性、空卡拒挂 | **透传载荷自带 `pinnedPublicKeyPem`（P0）** |
| `workbench` | `L888-L944` | 53 席位绑定（`profile-current.json`）或自建专家目录 | 校验 `ACCESS_PLAN_SEAT_ID_RE`、绑定 KB | 上层回滚遗漏已挂载专家与 KB 绑定 |
| `workflow`（兜底） | `L946-L980` | `playbookStore.save`（`savedFrom: 'store_access_plan'`） | 复用检测、支持 `operatingScope` 注入 | `access-plan-coordinator.ts` `overallState` 存在不可达 `'unknown'` 死分支 |

###### `security/oidc/*` 密码学内核逐文件审计表

| 文件 | 行数 | 关键防线 | 实测微瑕疵 / 备注 |
| --- | --- | --- | --- |
| `security/oidc/jws.ts` | 89 | 仅收 `RS256/ES256/ES384`；strict base64url 重编码校验；拒 `alg: none` 与 `crit` 扩展；强制单 `kid` 命中及密钥类型匹配 | 若 JWK 携带 `use`/`alg` 未校验 `use === 'sig'` |
| `security/oidc/id-token.ts` | 51 | `timingSafeEqual` 恒定时间比对 `iss`/`nonce`；`aud`/`azp`/`exp`/`nbf`/`iat` 全量核验 | 第 36 行 `azp` 使用 `!==`（非秘密值，风格可统一） |
| `security/oidc/callback.ts` | 53 | 一次性 `state` 消费 + 恒定时间比对 + PKCE verifier 字符集与 43..128 长度校验 | 设计洁净，无明显漏洞 |
| `security/oidc/refresh-continuity.ts` | 88 | 严格核验 OIDC Core §12.2：`iss`/`sub`/`aud`/`azp`/`auth_time`/`nonce` 连续性 | **`sameAudience`（L29-L33）未对 `left` 去重，`['a','a']` 误匹配 `['a','b']`** |
| `security/oidc/metadata.ts` | 41 | 发现文档端点强绑定预期常量 | 防止元数据劫持篡改 `jwksUri` |

###### `ssrf-guard.ts` IPv4-mapped IPv6 绕过实测矩阵

| 输入 URL | Node `new URL().hostname` | `isIP(bare)` | `isPrivateIpv6` 返回 | `checkSsrfUrl` 判定 | 安全结论 |
| --- | --- | --- | --- | --- | --- |
| `https://169.254.169.254/` | `169.254.169.254` | `4` | N/A（走 `isPrivateIpv4`） | `ssrf-private-ip-refused` | 正确拦截 |
| `https://[::1]/` | `[::1]` | `6` | `true` | `ssrf-private-ip-refused` | 正确拦截 |
| `https://[::ffff:169.254.169.254]/` | **`[::ffff:a9fe:a9fe]`** | **`6`** | **`false`（正则失配）** | **`ok: true`** | **P0 绕过（云元数据）** |
| `https://[::ffff:127.0.0.1]/` | **`[::ffff:7f00:1]`** | **`6`** | **`false`（正则失配）** | **`ok: true`** | **P0 绕过（本地回环）** |
| `https://[::ffff:10.0.0.1]/` | **`[::ffff:a00:1]`** | **`6`** | **`false`（正则失配）** | **`ok: true`** | **P0 绕过（RFC1918 内网）** |
| `https://[::ffff:192.168.1.1]/` | **`[::ffff:c0a8:101]`** | **`6`** | **`false`（正则失配）** | **`ok: true`** | **P0 绕过（RFC1918 内网）** |

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **共用设备换号与弱网出差是跨境团队最真实的日常**
   - 跨境公司普遍存在运营轮班共用 Mac 以及仓储/展会 Wi-Fi 闪断场景。`SANBAO-01`（Keychain 点拒绝毁档）+ `CORE-C14`（断网删会话档）+ `SANBAO-02`（A/B 账本与需求串漏）叠加，把一次正常的操作失误或网络抖动放大成“永久登出 + 同事数据串号”的信任事故。
2. **个人版 MVP 遗留阻塞企业商业化**
   - `desktop-governance-client.ts` 硬锁 `personal` 账户会导致已购团队/企业套餐的客户在桌面治理链路中无法切至企业主体，直接卡住高客单价客户的桌面留存。
3. **离线诚实状态值得推广**
   - `store-catalog-and-signups.ts` 在断网下保留快照并标 `cacheState: 'stale'`、离线需求登记标 `queued_local` 并给予清晰中文回执 `'已记录需求（登录云端账号后自动同步）'` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:L35-L36]，是非常克制、尊重卖家心智的设计；只需补上 `(issuer, subject)` 归属隔离即可成为标杆模式。
4. **签名信任根的商业意义**：若市场 `.sagepack` 允许载荷自带公钥甚至省略钉扎，任何供应链劫持或中间人都能伪造官方知识包与扩展包。对宣称“零遥测、本地主权、可审计”的桌面 AgenticOS 而言，这是必须立刻修补的信任红线。

#### 模块关联问题锚点索引

| 候选 ID | 对应 `SANBAO` | 方向 | 严重度 | area | runtime_tier | 问题摘要 | 证据锚点 | 单仓独立修复方向 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `CORE-C08` | `SANBAO-01` | `both` | `P0` | `security_packaging_ux` | `main-host` | Keychain 瞬态拒绝/异常触发 `quarantineCorruptFile` 永久销毁合法 `session-vault.sealed.v1` | [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/token-vault-persistence.ts:L226-L234] | 仅在结构/magic 损坏时隔离；`decryptString` 抛错保留原文件并返 `cipher-unavailable` 引导重试 |
| `CORE-C09` | `SANBAO-02` | `both` | `P0` | `security_packaging_ux` | `main-host` | `billing-account-state.v1.json` 与 `store-signups.v1.json` 缺 `(issuer, subject)` 归属且 `purgeSessionResidue` 零调用，换号串漏及冒名 `flushPendingSignups` | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/billing-account-store.ts:L41-L50] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:L122-L126] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:L431-L455] · [Sanbao@d634ccfd | apps/sage-shell/src/main/security/session-purge.ts:L65-L65] | 两文件补 `ownerKey=(issuer, subject)` 隔离读写与 flush；在 `signOut` / 换号中接线 `purgeSessionResidue` |
| `CORE-C10` | 新增 | `both` | `P0` | `security_packaging_ux` | `main-host` | `access-plan-session-handlers.ts` 信任载荷自带 `bundle.pinnedPublicKeyPem`，且 `importSagepack` 允许缺省钉扎接受任意自签 Ed25519 公钥 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-session-handlers.ts:L437-L469] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L393-L399] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L842-L847] · [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/sagepack-bundle.ts:L160-L172] | 移除从载荷读取 `pinnedPublicKeyPem`；内置编译期官方公钥环并强制远程 `.sagepack` 必过钉扎 |
| `CORE-C11` | 新增 | `user_function` | `P0` | `security_packaging_ux` | `main-host` | `ssrf-guard.ts` `isPrivateIpv6` 仅匹配点分十进制，被 Node `URL` 十六进制归一化（`[::ffff:a9fe:a9fe]`）直接绕过 | [Sanbao@d634ccfd | apps/sage-shell/src/main/security/ssrf-guard.ts:L63-L71] · [Sanbao@d634ccfd | apps/sage-shell/src/main/security/ssrf-guard.ts:L100-L124] | 解析 `::ffff:xxxx:yyyy` 十六进制双段还原 IPv4 后复用 `isPrivateIpv4` 并补绕过单测 |
| `CORE-C12` | `SANBAO-08` | `user_function` | `P1` | `security_packaging_ux` | `main-host` | `oidc-adapter.ts` `signIn()` 误用 `id_token.exp` 作为会话 `expiresAt` | [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/oidc-adapter.ts:L292-L302] | 读取 `access_token` `exp` / `expires_in` 并取合理最小值，对齐同文件 `refreshSession` |
| `CORE-C13` | `SANBAO-14` | `both` | `P1` | `security_packaging_ux` | `main-host` | `desktop-governance-client.ts` 硬锁定 `account.kind === 'personal'`，阻塞企业/团队计费主体 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L205-L217] | 注入当前 `activeBillingAccountId`（与 `BillingAccountStore` 同源，默认回退 `personal`） |
| `CORE-C14` | 新增 | `both` | `P1` | `main_host_runtime` | `main-host` | `identity-session-manager.ts` 在 `identity-refresh-unavailable`（断网）下抢先调用 `clearIfCurrent` 删除磁盘 `session-vault.sealed.v1` | [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/identity-session-manager.ts:L74-L86] · [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/token-vault-persistence.ts:L325-L331] | 仅在 `identity-refresh-rejected` 时清盘；`unavailable` 保留密封文件仅切换内存态离线会话 |
| `CORE-C15` | 新增 | `user_function` | `P1` | `security_packaging_ux` | `main-host` | `sealed-credential-store.ts` 损坏时静默返回 `{}`，下次 `setSecret` 覆写擦除全部历史 API Key | [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/sealed-credential-store.ts:L96-L116] · [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/sealed-credential-store.ts:L164-L169] | 读取损坏时先备份隔离并拒绝静默覆写，返回显式 `vault-corrupt` |
| `CORE-C16` | 新增 | `user_function` | `P2` | `main_host_runtime` | `main-host` | `access-plan-item-mounters.ts` 生产路径保留测试后门 `simulateFailureCode` 且无摘要时生成占位 `SKILL.md` | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L724-L734] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L756-L758] | 测试后门移入注入 mock adapter；正式安装拒绝生成空壳占位 `SKILL.md` |
| `CORE-C24` | 新增 | `user_function` | `P2` | `security_packaging_ux` | `main-host` | `refresh-continuity.ts` `sameAudience` 未对 `left` 去重（`['a','a']` 误匹配 `['a','b']`）；`jws.ts` 未校验 JWK `use` | [Sanbao@d634ccfd | apps/sage-shell/src/security/oidc/refresh-continuity.ts:L29-L33] · [Sanbao@d634ccfd | apps/sage-shell/src/security/oidc/jws.ts:L72-L77] | `sameAudience` 改为双向集合相等；`jws.ts` 若存在 `jwk.use` 则强要求为 `'sig'` |

---

## `D-M11` 设置中心、卖家语言卫生（`D04-05`）、零遥测可观测性与本地诊断包模块

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - 设置导航与安全守卫：`apps/sage-shell/src/product/app/desktop/settings/settings-nav-schema.ts`（149 行）、`apps/sage-shell/src/main/settings/desktop-security-guards.ts`（202 行）、`settings.ts`（172 行）
  - 零遥测日志与诊断包：`apps/sage-shell/src/main/observability/main-logger.ts`（249 行）、`run-telemetry.ts`（239 行）、`apps/sage-shell/src/main/settings/diagnostics-bundle.ts`（159 行）
  - 卖家语言脱敏流水线：`apps/sage-shell/src/domain/seller-sanitization-pipeline.ts`（275 行）、`apps/sage-shell/src/main/domain/seller-output-guard.ts`（282 行）
- **成熟度评级**：**`REAL-E2E`**。零遥测落地非常彻底（纯本地 JSONL + `uploadToServer: false`）；主要缺口在 `scrubMachinePath` 正则覆盖不全和 `D04-05` 术语库漏项。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **真正零遥测可观测性**：
   - `main-boot-resilience.ts` 明确配置 `crashReporter.start({ uploadToServer: false })` [Sanbao@d634ccfd | apps/sage-shell/src/main/main-boot-resilience.ts:L39-L43]。
   - `run-telemetry.ts` 仅写入本地 `$SAGE_ROOT/telemetry/runs.jsonl`（`0700`/`0600`，`8 MiB` 滚动），全文无任何出站 HTTP/fetch 调用 [Sanbao@d634ccfd | apps/sage-shell/src/main/observability/run-telemetry.ts:L1-L30]。
   - `main-logger.ts` 具备上下文围栏剥离、密钥脱敏、邮箱掩码、Unix 家目录掩码（`~`）与 `O_NOFOLLOW` 防符号链接写入（`2 MiB` × `5` 文件滚动）[Sanbao@d634ccfd | apps/sage-shell/src/main/observability/main-logger.ts:L45-L59]、[Sanbao@d634ccfd | apps/sage-shell/src/main/observability/main-logger.ts:L116-L116]。
2. **诊断包 PII 脱敏缺口（`diagnostics-bundle.ts`）**：
   - `scrubMachinePath(path)` 使用行首锚点正则 `/^\/(?:Users|home)\/[^/]+/u` [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:L49-L51]：
     - 若路径不在字符串开头（或包含 Windows `C:\Users\<account>\...` 路径），**无法脱敏账户名**。
     - `formatInventoryDetail` 直接输出日志与崩溃转储文件名 `e.name` [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:L36-L41]，未经过邮箱/密钥/路径脱敏。
3. **`D04-05` 卖家语言卫生流水线漏项（`seller-sanitization-pipeline.ts`）**：
   - 完整实现 24 条契约规则（23 条 `hard_block` + 1 条 `ui_warning`）+ 3 条运行时规则 [Sanbao@d634ccfd | apps/sage-shell/src/domain/seller-sanitization-pipeline.ts:L71-L117]。
   - **已核实盲区**：
     - `RULE-INTERNAL-PROTOCOL-JARGON` 仅覆盖 `\b(?:MCP|JSON-RPC|Cordis)\b` [Sanbao@d634ccfd | apps/sage-shell/src/domain/seller-sanitization-pipeline.ts:L96-L96]，漏掉了实际在 UI 中被正则扫描命中的 **`LaunchAgent`/`LaunchAgents`、`Seatbelt`、`PKCE`、`HMAC`、`SKILL.md`、`frontmatter`** 以及 `SQLite`、`Ed25519`、`OOXML`、`OIDC`、`dsh-app` 等实现术语。
     - `sanitizeSellerText` 默认**不脱敏 `ui_warning`**（需显式传 `redactUiWarnings: true`）[Sanbao@d634ccfd | apps/sage-shell/src/domain/seller-sanitization-pipeline.ts:L195-L197]；`seller-output-guard.ts` 在流式输出时虽开启了该开关，但一般文本调用若漏传仍会放行 `MCP`/`JSON-RPC`/`Cordis`。
     - `scanSellerText` 对每条规则仅记录首个匹配（无 `g` 标志）[Sanbao@d634ccfd | apps/sage-shell/src/domain/seller-sanitization-pipeline.ts:L152-L167]，审计计数会低估重复泄漏次数。
4. **设置中心 IA 演进**：
   - `settings-nav-schema.ts` 将旧版 15 个 `SETTINGS_PANES` 收敛为 V2 的 **12 项可见导航**（`SETTINGS_V2_VISIBLE_NAV`），并把旧 `extensions` 重定向至 `tools`，将 4 项 `enterprise-*` 合并为单页多 Tab 的 `enterprise` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/settings-nav-schema.ts:L97-L120]。结构清爽、关键词检索完备。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **零遥测与本地诊断包是极佳的隐私差异化卖点**：在跨境卖家极度担忧选品数据与供应商报价泄露的行业背景下，“崩溃报告绝不自动上传 + 导出诊断包只含三态检查与脱敏路径”能显著提升品牌信任度。
2. **「工具目录」与「扩展」存在轻度双入口重叠**：V2 设置把 `extensions` 映射到 `tools`（工具目录），同时左侧主导航已有「扩展」。建议在设置「工具目录」顶部明确一句指引：“安装与管理外部连接器请前往左侧「扩展」，此处仅查看当前生效工具与授权状态”。
3. **卖家语言治理需前移到 JSX 静态 CI 门禁**：当前 `seller-sanitization-pipeline.ts` 主要拦截模型输出与 JSON 载荷，而静态 TSX 界面文案中仍存在 **14 处**（脚本扫描实测）包含 `LaunchAgents`、`Seatbelt`、`PKCE`、`HMAC`、`SKILL.md`、`MGT-001` 等术语的可见中文行（其中 `appearance-live-preview.tsx:L22-L24` 含 `MGT-001`/`MGT-002`/`AGT-002`），建议在 `pnpm test` 中加入 JSX 卖家术语告警门禁。

#### 模块关联问题锚点索引

| ID | module | direction | severity | area | runtime_tier | title | evidence | repo_only_fix |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UI-C29` | `D-M11` | `user_function` | `P2` | `security_packaging_ux` | `REAL-E2E` | `diagnostics-bundle.ts` `scrubMachinePath` 仅匹配行首 Unix 路径，且文件名清单未经脱敏 | `[Sanbao@d634ccfd \| apps/sage-shell/src/main/settings/diagnostics-bundle.ts:L36-L51]` | 去除 `^` 锚点并添加 `g` 标志与 Windows 路径规则，对 `e.name` 复用 `sanitizeMainLogLine` 脱敏。 |
| `UI-C30` | `D-M11` | `user_function` | `P2` | `security_packaging_ux` | `REAL-E2E` | `D04-05` `RULE-INTERNAL-PROTOCOL-JARGON` 漏掉 `Seatbelt`/`LaunchAgent`/`PKCE`/`HMAC`/`SKILL.md` 且默认不脱敏 `ui_warning` | `[Sanbao@d634ccfd \| apps/sage-shell/src/domain/seller-sanitization-pipeline.ts:L96-L96]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/domain/seller-sanitization-pipeline.ts:L195-L197]` | 扩充非契约运行时 `ui_warning` 告警词库（不破坏跨仓 24 条契约哈希），并修正 `scanSellerText` 全局计数逻辑。 |
| `UI-C31` | `D-M11` | `product_research` | `P2` | `security_packaging_ux` | `REAL-E2E` | 静态 TSX 界面仍残留 `Seatbelt`（会话栏）等技术术语（实测 14 行 CJK+术语命中） | `[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/session/session-action-dock-helpers.tsx:L87-L87]`、`[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/settings/appearance-live-preview.tsx:L22-L24]` | 将「受 Seatbelt 沙箱保护」改为「受本地隔离保护」，并对预览数据移除/隐藏 `MGT-001`/`AGT-002` 内部编码。 |
| `UI-C32` | `D-M11` | `product_research` | `P2` | `surface_e2e_wiring` | `REAL-E2E` | 设置页「工具目录」与左侧「扩展」职责重叠缺少显式分流引导 | `[Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/settings/settings-nav-schema.ts:L107-L117]` | 在「工具目录」页眉加入一句话跳转提示至左侧「扩展」页管理安装与密钥。 |

#### 补充证据表：全量静态 TSX 中文界面术语泄露扫描明细（脚本实测 14 处）

> 扫描范围：`apps/sage-shell/src/product/app/desktop/**/*.tsx`（排除注释、import、JSX 注释），匹配含中文且同时命中技术/内部标识符的源码行。

| 源码位置 | 命中术语 | 原文片段摘要 | 建议改写方向 |
| :--- | :--- | :--- | :--- |
| `automation/automation-form.tsx:L350` | `LaunchAgent` | `应用关闭时由系统后台定时唤醒执行（macOS LaunchAgents）` | `应用关闭时也在 macOS 后台按时唤醒运行` |
| `automation/deliverable-to-automation-modal.tsx:L496` | `LaunchAgent` | `应用关闭时由系统后台定时唤醒执行（macOS LaunchAgents）` | `应用关闭时也在 macOS 后台按时唤醒运行` |
| `desktop-sidebar-shell.tsx:L126` | `ADR-0438` | `Sidebar(...)` Props 行内 JSDoc（非渲染文本，无用户可见泄漏） | 移出参数列表行内注释保持整洁 |
| `extensions/extensions-page-sections.tsx:L36` | `SKILL.md` | `选择包含 SKILL.md 的技能文件夹，仅安装到本机。` | `选择标准技能包文件夹，仅安装到本机。` |
| `extensions/extensions-page-sections.tsx:L157` | `SKILL.md` | `安装技能需要文件夹——请选择包含 SKILL.md 的目录。` | `请选择完整的标准技能包文件夹。` |
| `extensions/mcp-form-v2.tsx:L488` | `PKCE` | `协议标准：OAuth 2.1 · PKCE S256 · RFC 8707` | 折叠至「开发者详情」区域 |
| `inbox/inbox-channels-section.tsx:L313` | `HMAC` | `HMAC 签名密钥（可选）` | `高级签名校验密钥（选填）` |
| `inbox/inbox-channels-section.tsx:L314` | `HMAC` | `placeholder="用于验证 x-wecom-signature-256（可选）"` | `placeholder="选填，用于强化回调校验"` |
| `inbox/inbox-channels-section.tsx:L328` | `HMAC` | `校验密钥必填，HMAC 签名密钥可选…` | 同步替换为非协议名文案 |
| `session/session-action-dock-helpers.tsx:L87` | `Seatbelt` | `受 Seatbelt 沙箱保护` | `受本地隔离保护` |
| `settings/appearance-live-preview.tsx:L22` | `MGT-001` | `{ id: 'MGT-001', display: '天 · 天时', alias: '天時', role: '首席执行官 CEO' }` | 确保仅作内部 `key`，不向 DOM 文本暴露 |
| `settings/appearance-live-preview.tsx:L23` | `MGT-002` | `{ id: 'MGT-002', display: '地 · 地利', alias: '地利', role: '首席增长官 CGO' }` | 确保仅作内部 `key`，不向 DOM 文本暴露 |
| `settings/appearance-live-preview.tsx:L24` | `AGT-002` | `{ id: 'AGT-002', display: '枢 · 枢衡', alias: '枢衡', role: '场景自主编排' }` | 确保仅作内部 `key`，不向 DOM 文本暴露 |
| `ui/page-secondary-views.tsx:L256` | `SKILL.md` | `请协助我创建一个新的本机技能包（包含标准 frontmatter 与触发条件说明的 SKILL.md）…` | 该项为发送给模型的引导草稿，可在预览区用友好标题包装 |

#### 补充代码核验：`settings.ts` 三态读盘典范与事件驱动安全锁

- **三态读盘保护（`settings.ts`）**：`createSettings` 显式区分 `'absent' | 'read' | 'unreadable'`，仅文件不存在时允许回落默认值；若密封解密失败/超过 `64 KiB`/schema 异常则拒绝后续 `save` 补丁覆盖 [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/settings.ts:L35-L41]、[Sanbao@d634ccfd | apps/sage-shell/src/main/settings/settings.ts:L65-L89]。
- **事件驱动空闲自动锁与 Touch ID 守卫（`desktop-security-guards.ts`）**：零渲染层 `setInterval` 轮询，仅监听 `powerMonitor` 的 `lock-screen` / `suspend` 与窗口聚焦评估；Touch ID 守卫在 `VITEST` / `CI` / `SAGE_DISABLE_GLOBAL_SHORTCUTS=1` 下自动降级为 `explicit-confirm` [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/desktop-security-guards.ts:L1-L16]、[Sanbao@d634ccfd | apps/sage-shell/src/main/settings/desktop-security-guards.ts:L50-L120]。
- **流式脱敏边界（`seller-output-guard.ts`）**：将 URL 视为结构性片段（切分后跳过脱敏）以防 `[REDACTED]` 破坏超链接，并对跨分块流式输出维护前缀缓冲队列 [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/seller-output-guard.ts:L16-L26]、[Sanbao@d634ccfd | apps/sage-shell/src/main/domain/seller-output-guard.ts:L60-L120]。

---

## `D-M12` macOS `arm64` 打包签名公证（`packaging-sage/`）、Squirrel 自动更新与 40+ 门禁套件模块

#### 模块定位、核心源码边界与成熟度评级

- **成熟度评级**：**`REAL-E2E`（Apple Developer ID 签名与双公证装订已真实跑通 `v0.3.0 GA`；自更新与门禁准确度局部 `HALF-WIRED`）**
- **核心职责**：负责 `Sage.app` 与 `Sage-0.3.0-arm64.dmg` 的确定性构建、mach-o 检查、Hardened Runtime 签名、Apple `notarytool` 公证装订、`Info.plist` `sage://` 注册、Squirrel.Mac 更新清单生成、桌面自更新器、`scripts/gates/` 下的 44 个 `.mjs` 门禁脚本（+2 份配置 JSON，共 46 个非测试文件；`gate.mjs` 共注册 `81` 项检查）、Stitch 2.7 视觉基线校核与 6,513 行 `web-harness` 离线预览壳。
- **核心源码边界清单**：

| 子域 | 文件路径 | 行数 / 规模 | 核心符号与作用 |
| --- | --- | --- | --- |
| 产品真源 | `packaging-sage/product.json` | 27 | `Sage` / `com.lute.sage` / `0.3.0` build `1` / `arm64` / `KUCMBTLGS8` |
| 权限清单 | `packaging-sage/entitlements.plist` | 12 | `allow-jit` / `allow-unsigned-executable-memory` / `disable-library-validation` |
| 更新清单 | `packaging-sage/scripts/write-update-manifest.mjs` | 98 | `buildUpdateManifest`（强约束 `release` + `notarized` + HTTPS） |
| 协议注册 | `packaging-sage/scripts/write-url-types.mjs` | 121 | `writePlistUrlTypes`、`verifyPlistUrlTypes`（仅外层注册 `sage://`） |
| 公证证据 | `docs/notes/implemented/packaging/evidence/current-release-manifest.json` | 129 | `v0.3.0` 晋级清单（绑定 `90dcf071`） |
| DMG 回执 | `.../dmg-notarization-receipt.json` | 14 | Apple `Accepted` 公证回执（`8600009c-cb3c-4a49-b938-37301538155b`） |
| 遗留回执 | `release/2.5.0.latest.json` | 12 | 历史 `DSH-Desktop-LUTE-2.5.0-mac-arm64.dmg` 清单 |
| 自更新器 | `apps/sage-shell/src/main/shell/auto-updater.ts` | 1,000 | `fetchManifestJson`、`streamDownloadArchiveToDisk`、`stageVerifiedArchive` |
| 门禁总线 | `scripts/gate.mjs` | 1,696 | 注册 `81` 项检查（`quick` / `full` / `strict`） |
| 术语门禁 | `scripts/gates/gate-ui-terminology.mjs` | 498 | `FORBIDDEN_TERMS`（20 词）+ `D04_05_FORBIDDEN_RULES`（24 条） |
| 零遥测门 | `scripts/gates/gate-zero-telemetry.mjs` | 168 | `TELEMETRY_HOST_PATTERNS` + `checkZeroTelemetry` + `checkObservedLifecycleRequests` |
| IPC 安全 | `scripts/gates/gate-ipc-security.mjs` | 143 | `isIpcBoundaryFile` + `checkIpcSecurity` |
| 视觉基线 | `scripts/gates/stitch-baseline-integrity.mjs` | 237 | 158 屏 HTML 完整性与指纹校核 |
| 视觉对比 | `scripts/gates/stitch-visual-parity.mjs` | 500 | 离线历史 PNG 摘要自洽校验 |
| 矩阵验收 | `scripts/acceptance/root-ownership-matrix.mjs` | 750+ | `--use-mock-keychain` 与 `passed: artifactValid` |
| 真机巡检 | `apps/sage-shell/test/support/desktop-live-check.mjs` | 800+ | `phaseWritePaths` 白名单与 V2 选择器校验 |
| 设计基线 | `assets/stitch-design-system/baseline/2.7/` | 158 HTML | 143×1440×900 + 7×800×900 + 3×1024×900 + 5×1440×1024 |
| 离线调试 | `apps/sage-shell/src/web-harness/*` | 6,513 | 离线组件预览与 Stitch V2 场景驱动 |

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

##### 3.1 `packaging-sage/` 签名公证链、Entitlements 与多源版本漂移

- **`v0.3.0 GA` 签名与双公证证据链完整闭环**：
  - `packaging-sage/product.json` 为唯一机器可读版本真源：`Sage` / `com.lute.sage` / `0.3.0` build `1` / `arm64` / `electron 43.3.0` / `Developer ID Application: Shenzhen Zhongmiao Zhimen Technology Co., Ltd. (KUCMBTLGS8)` / `hardenedRuntime: true` / `appSandbox: false` / `notarized: true` [Sanbao@d634ccfd | packaging-sage/product.json:L1-L27]。
  - `current-release-manifest.json` 记录 `Sage-0.3.0-arm64.dmg`（`445,186,776` B，SHA-256 `f00df9298fe3dc03383038cb6356771b53327a5f5a6a5d84f633888a754e9e98`）精准绑定干净构建提交 `90dcf07167e4d2ea9d2aec7b94df8fce7fdf46c0` [Sanbao@d634ccfd | docs/notes/implemented/packaging/evidence/current-release-manifest.json:L8-L41] · [Sanbao@d634ccfd | docs/adr/ADR-0707.md:L27-L31]。
  - `dmg-notarization-receipt.json` 记录 Apple 官方 `Accepted`（`submissionId: "8600009c-cb3c-4a49-b938-37301538155b"`，`stapledAt: "2026-12-23T11:38:01.015Z"`） [Sanbao@d634ccfd | docs/notes/implemented/packaging/evidence/f00df9298fe3dc03383038cb6356771b53327a5f5a6a5d84f633888a754e9e98-3e7bf5cc260affb8/dmg-notarization-receipt.json:L1-L14]。
  - `acceptance-result.json` 证实 `mountedTreeSha256 === installedTreeSha256`、`firstLaunch`/`restart`/`knowledge` 均通过且进程组与 CDP 端口已清理 [Sanbao@d634ccfd | docs/notes/implemented/packaging/evidence/f00df9298fe3dc03383038cb6356771b53327a5f5a6a5d84f633888a754e9e98-3e7bf5cc260affb8/acceptance-result.json:L1-L58]。
  - `write-update-manifest.mjs` 拒收非 `release`、未公证或非 `https://`（及含内嵌凭据）清单 [Sanbao@d634ccfd | packaging-sage/scripts/write-update-manifest.mjs:L12-L27] · [Sanbao@d634ccfd | packaging-sage/scripts/write-update-manifest.mjs:L83-L85]；`write-url-types.mjs` 保证仅外层 `Info.plist` 注册单个 `sage://` scheme [Sanbao@d634ccfd | packaging-sage/scripts/write-url-types.mjs:L1-L100]。
- **Entitlements 权限面宽泛**：`entitlements.plist` 同时开启 `allow-jit`、`allow-unsigned-executable-memory` 与 `disable-library-validation` [Sanbao@d634ccfd | packaging-sage/entitlements.plist:L5-L10]，叠加 `appSandbox: false`，缺少针对原生 `.node` 依赖项的最小权限说明与复审计划。
- **多源版本、项目号与回执漂移（`P2`，对应 `SANBAO-21`）**：
  - `README.md` 与 `product.json` 为 `0.3.0 / build 1` [Sanbao@d634ccfd | README.md:L7-L15]，但根 `package.json` 为 `"2.0.0"` [Sanbao@d634ccfd | package.json:L1-L5]、`apps/sage-shell/package.json` 为 `"0.1.11"` [Sanbao@d634ccfd | apps/sage-shell/package.json:L1-L5]。
  - 仓根 `release/` 遗留 `DSH-Desktop-LUTE-2.5.0-mac-arm64.dmg` 的旧版 `release/2.5.0.latest.json` 及 `2.2.0..2.5.0.sha256` [Sanbao@d634ccfd | release/2.5.0.latest.json:L1-L12]。
  - `2026-12-12-stitch-27-surface-contract.json` 头部 `online.projectId` 为 `"11167952065278097692"`（`60243` vs `57843` B），而同文件 `authority` 段仍写旧号 `9802098687329149060` [Sanbao@d634ccfd | docs/specs/2026-12-12-stitch-27-surface-contract.json:L13-L35]；`assets/stitch-design-system/metadata.json` 亦停留在旧号 `9802098687329149060` [Sanbao@d634ccfd | assets/stitch-design-system/metadata.json:L12-L24]。
  - `ADR-0687` D5 仍钉在旧基准 `ce84a87` / 18 份契约（实际 `contracts-pin.json` 为 Epoch `1.3` / `049ea001` / 36 份） [Sanbao@d634ccfd | docs/adr/ADR-0687.md:L61-L65] · [Sanbao@d634ccfd | contracts-pin.json:L1-L10]。
  - `WP-D01-06.md` YAML `status: proposed` 与正文第 2 节“已完成闭环”自相矛盾 [Sanbao@d634ccfd | docs/evidence/dev-00/WP-D01-06.md:L1-L31]。

##### 3.2 `auto-updater.ts` 三项缺陷（`P1`，对应 `SANBAO-09`）

1. **监听器泄漏**：`stageVerifiedArchive` 每次调用向 `nativeUpdater` 重复 `.on('update-downloaded', ...)` 与 `.on('error', ...)`，从不移除旧监听器 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L980-L994]。
2. **缺失 `update-not-available` 永久挂起**：Promise 只监听 `update-downloaded` 与 `error`，若 Squirrel 判定无更新触发 `update-not-available`，更新流程永远不 settle [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L980-L994]。
3. **拒绝 HTTP `301/302/307/308` 重定向**：`fetchManifestJson()`（L420）与 `streamDownloadArchiveToDisk()`（L473）硬要求 `res.statusCode === 200`，一旦发布托管使用 CDN 或对象存储重定向，更新即 100% 失败 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L420-L423] · [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L473-L476]。

###### 仓内版本、项目号、契约锁与文档多源漂移核验总表

| 位置 | 当前读数 | 预期权威真源读数 | 漂移类型 | 证据锚点 |
| --- | --- | --- | --- | --- |
| `packaging-sage/product.json` | `0.3.0` / build `1` | 权威真源 | — | [Sanbao@d634ccfd | packaging-sage/product.json:L1-L6] |
| `README.md` | `0.3.0` / build `1` | 一致 | — | [Sanbao@d634ccfd | README.md:L7-L15] |
| 根 `package.json` | **`2.0.0`** | `0.3.0` 或显式注释“非出货版本” | 版本号漂移 | [Sanbao@d634ccfd | package.json:L1-L5] |
| `apps/sage-shell/package.json` | **`0.1.11`** | `0.3.0` 或显式注释“非出货版本” | 版本号漂移 | [Sanbao@d634ccfd | apps/sage-shell/package.json:L1-L5] |
| `release/2.5.0.latest.json` | **`DSH-Desktop-LUTE-2.5.0-mac-arm64.dmg`** | 归档或标注 legacy `2.x` | 遗留发布清单 | [Sanbao@d634ccfd | release/2.5.0.latest.json:L1-L12] |
| `assets/stitch-design-system/metadata.json` | 项目号 **`9802098687329149060`** | `11167952065278097692` | Stitch 项目号分裂 | [Sanbao@d634ccfd | assets/stitch-design-system/metadata.json:L12-L24] |
| `docs/specs/2026-12-12-stitch-27-surface-contract.json` | 头部 `11167952065278097692` / `authority` 段 **`9802098687329149060`** | 同文件内部统一 | 同文件自相矛盾 | [Sanbao@d634ccfd | docs/specs/2026-12-12-stitch-27-surface-contract.json:L13-L35] |
| `docs/adr/ADR-0687.md` D5 | **`ce84a87`** / **18 份契约** | Epoch `1.3` / `049ea001` / 36 份契约 | 契约锁引用陈旧 | [Sanbao@d634ccfd | docs/adr/ADR-0687.md:L61-L65] · [Sanbao@d634ccfd | contracts-pin.json:L1-L10] |
| `docs/evidence/dev-00/WP-D01-06.md` | YAML `status: proposed` / 正文称“已完成闭环” | 统一状态 | 文档元数据冲突 | [Sanbao@d634ccfd | docs/evidence/dev-00/WP-D01-06.md:L1-L31] |
| `scripts/gates/stitch-baseline-integrity.mjs` | 注释 **`135 屏`** | `158 屏`（143+7+3+5） | 门禁注释过时 | [Sanbao@d634ccfd | scripts/gates/stitch-baseline-integrity.mjs:L6-L6] · [Sanbao@d634ccfd | docs/specs/stitch-27-viewport-manifest.json:L5-L25] |

###### `packaging-sage/` 正式发版流水线与证据链核验（`v0.3.0 GA`）

| 阶段 | 脚本 / 产物 | 实测读数（`v0.3.0`） | 关键防线 / 结论 |
| --- | --- | --- | --- |
| 1. 输入生成 | `produce-inputs.sh` | 绑定干净构建提交 `90dcf071` | `relevantTrackedWorktreeClean: true` |
| 2. 装配与校验 | `assemble.sh` + `verify-bundle.mjs` + `write-url-types.mjs` | `Sage.app` 外层单 `sage://` scheme | helper bundle 禁止继承 URL scheme |
| 3. 签名 | `Developer ID`（`KUCMBTLGS8`）+ `entitlements.plist` | `hardenedRuntime: true`, `appSandbox: false` | **三项宽权限需建立收敛台账** |
| 4. App 公证 | `notarize.sh --app` | `Accepted` + `stapled` | Gatekeeper 免拦截 |
| 5. 更新源生成 | `release-update-feed.sh` + `write-update-manifest.mjs` | 强制 `release` + `notarized` + HTTPS | 拒绝未公证或内嵌凭据 URL |
| 6. DMG 封装 | `dmg.sh` | `Sage-0.3.0-arm64.dmg`（`445,186,776` B） | SHA-256 `f00df929...e9e98` |
| 7. DMG 公证与晋级 | `notarize.sh --dmg` + `promote-evidence.mjs` | `8600009c-...-37301538155b` `Accepted` | `mountedTreeSha256 === installedTreeSha256` |

###### `scripts/gates/` 44 个门禁脚本分层置信度模型（建议重构披露口径）

| 门禁层 | 代表脚本 | 当前真实证明力 | 推荐改进 |
| --- | --- | --- | --- |
| **L1 构建与产物完整性** | `packaging-sage/scripts/verify-bundle.mjs`、`accept-dmg.mjs`、`write-update-manifest.mjs` | **高**（可复现 SHA-256 与 Apple 回执） | 保持；归档遗留 `release/2.x` |
| **L2 静态结构与正则守卫** | `gate-ui-terminology.mjs`、`gate-zero-telemetry.mjs`、`gate-ipc-security.mjs` | **中**（存在词表、国内域名、目录与数据流盲区） | 补齐扫描面与词表，诚实标明非数据流证明 |
| **L3 历史证据摘要核验** | `stitch-visual-parity.mjs` | **低-中**（仅校核历史 PNG 哈希，不跑实时渲染） | 在输出头显式打印 `HISTORICAL-DIGEST-ONLY` |
| **L4 真机运行时硬验收** | `root-ownership-matrix.mjs`、`desktop-live-check.mjs`、`sage-idle-render` | **中**（`6/22` 仍 `passed: true`、mock keychain、写白名单过宽、`quick` 跳过静置） | 拆分 `artifactValid` vs `releaseVerified`，收紧白名单 |

##### 3.3 `scripts/gates/` 44 个门禁 `.mjs` 与验收脚本盲区全景审计

###### 全部 44 个非测试门禁脚本域分类清单（另含 `exemptions.json`、`sage-service-consumption.json`）

| 门禁域 | 数量 | 具体脚本（均位于 `scripts/gates/`） |
| --- | --- | --- |
| 安全与隔离 | 6 | `gate-ipc-security.mjs`、`gate-skill-and-mcp-security.mjs`、`gate-zero-telemetry.mjs`、`sage-data-isolation.mjs`、`sage-appservice-import-firewall.mjs`、`sage-policy-grant-reconcile.mjs` |
| 架构与路由边界 | 10 | `sage-architecture-rules.mjs`、`sage-base-path-hygiene.mjs`、`sage-hook-order.mjs`、`sage-product-boundary.mjs`、`sage-profile-normalization.mjs`、`sage-progress-taxonomy.mjs`、`sage-route-authority.mjs`、`sage-sanbao-route-crosscheck.mjs`、`sage-sanbao-state-matrix.mjs`、`service-consumption.mjs` |
| 打包/发布/版本/证据 | 10 | `base-version-single-source.mjs`、`billing-desktop-reuse-admission.mjs`、`deps-reproducible.mjs`、`gate-bundle-footprint.mjs`、`sage-packaging-contracts.mjs`、`sage-release-evidence.mjs`、`sage-release-worktree-clean.mjs`、`sage-shell-pin.mjs`、`attestation-temp-janitor.mjs`、`node-interpreter.mjs` |
| 视觉/术语/工艺 | 6 | `gate-craft-27.mjs`、`gate-ui-terminology.mjs`、`sage-idle-render.mjs`、`stitch-baseline-integrity.mjs`、`stitch-surface-alignment.mjs`、`stitch-visual-parity.mjs` |
| 资产/目录/文档/CI | 8 | `adr-agent-records.mjs`、`ci-workflow.mjs`、`docs-links.mjs`、`expert-registry-bundles.mjs`、`pitfalls-playbook.mjs`、`plugin-market-registry.mjs`、`sage-manual-storage-claims.mjs`、`loop-command-paths.mjs` |
| 探针与基础设施 | 4 | `checks.mjs`、`gate-result.mjs`、`probe-observer-reachability.mjs`、`test-probe-scope.mjs` |

###### `web-harness` 离线调试壳体量分布（总计 `6,513` 行）

| Top 文件（`apps/sage-shell/src/web-harness/`） | 行数 | 用途 |
| --- | --- | --- |
| `harness-scenario-presets-h2.ts` | 691 | H2 历史场景预设 |
| `harness-fixtures.ts` | 615 | 通用离线夹具 |
| `harness-scenario-presets-m61.ts` | 416 | M6.1 场景预设 |
| `harness-scenario-presets.ts` | 386 | 场景总表 |
| `harness-snapshot-fixture.ts` | 329 | 快照夹具 |
| `harness-scenario-presets-m3.ts` | 325 | M3 场景预设 |
| `main.tsx` | 319 | 预览入口 |
| `harness-scenario-presets-m5.ts` | 316 | M5 场景预设 |
| `harness-m61-autodrive.ts` | 309 | 自动驱动脚本 |
| `url-state.ts` | 292 | URL 状态解析 |
| `harness-scenario-presets-m4.ts` | 266 | M4 场景预设 |

###### 关键门禁与验收脚本盲区核验

| 脚本 | 宣称防御 | 实测代码盲区 / 假绿风险 | 证据锚点 |
| --- | --- | --- | --- |
| `root-ownership-matrix.mjs` | 22 项根归属矩阵验收 | 支持 `--use-mock-keychain` 绕过真实 Keychain 弹窗；结果 `verified: 6 / partial: 16 / allCriteriaVerified: false` 却因 `passed: artifactValid` 仍返回 **`passed: true`** | [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L46-L47] · [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L189-L191] · [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L744-L745] · [Sanbao@d634ccfd | docs/evidence/2026-12-23-signed-0-3-0-root-ownership-matrix.json:L503-L523] |
| `desktop-live-check.mjs` | 只读阶段零意外写入 | `phaseWritePaths.baseline` 放宽至 5 条路径、`knowledge` 亦放行 `/.sage/settings` | [Sanbao@d634ccfd | apps/sage-shell/test/support/desktop-live-check.mjs:L57-L63] |
| `gate-ui-terminology.mjs` | 卖家可见工程术语清零 | `FORBIDDEN_TERMS` 漏收 `数据根`、`0600 已封印`、`幂等写入`、`7 维门禁`、`SHA-256`、`Magpie`、`WakerFlow`、`Ultra Review`、`Dreams`、`Bearer`、`PKCE`、`SKILL.md`、`slug`、`$SAGE_ROOT`；只扫 `product/app/desktop`，漏扫 `product/commerce/` | [Sanbao@d634ccfd | scripts/gates/gate-ui-terminology.mjs:L40-L93] |
| `gate-zero-telemetry.mjs` | 零遥测静动态双重门禁 | 仅含 14 个欧美域名（零国内遥测 SDK）；跳过 `packaging-sage/` 与 `vendor/`；`observedRequests.length === 0` 被判红，与真离线零出站冷启动相悖 | [Sanbao@d634ccfd | scripts/gates/gate-zero-telemetry.mjs:L32-L69] · [Sanbao@d634ccfd | scripts/gates/gate-zero-telemetry.mjs:L150-L156] |
| `gate-ipc-security.mjs` | 写/删 IPC 路由必经 `path-jail` | 只检查是否 `import` + 出现标识符，**不做数据流分析**；`WRITE_CALLS` 漏扫 `mkdirSync`、`symlinkSync`、`openSync`、`createWriteStream` 及 `fs/promises`；显式跳过 SSRF | [Sanbao@d634ccfd | scripts/gates/gate-ipc-security.mjs:L32-L55] · [Sanbao@d634ccfd | scripts/gates/gate-ipc-security.mjs:L115-L120] |
| `stitch-visual-parity.mjs` | 视觉一致性验证 | 明确“不现场渲染、不调 Chrome/Electron”，仅校核历史 PNG 摘要；`stitch-baseline-integrity.mjs` 注释仍写 `135 屏`（实际 `158` 屏） | [Sanbao@d634ccfd | scripts/gates/stitch-visual-parity.mjs:L1-L13] · [Sanbao@d634ccfd | scripts/gates/stitch-baseline-integrity.mjs:L6-L6] · [Sanbao@d634ccfd | docs/specs/stitch-27-viewport-manifest.json:L5-L25] |
| `scripts/gate.mjs` | 81 项门禁总线 | `sage-idle-render` 仅在 `modes: ['full']` 运行，`quick` 模式静默跳过 | [Sanbao@d634ccfd | scripts/gate.mjs:L178-L194] |

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **发版基础设施达 GA 水准，但需戒除“81/81 绿灯幻觉”**：macOS 卖家双击 DMG 即可通过 Gatekeeper 启动，`packaging-sage/` 的干净提交锚点与公证晋级链是全仓最稳健的工程资产。然而门禁与验收报告里的“结构绿”与“真机全绿”被混为一谈（`6/22` 仍显示 `passed: true`、历史 PNG 哈希校验被当作视觉验收、静态 import 扫描被当作数据流安全）。把门禁结果拆成 **「构建完整性」「静态正则/结构」「真机运行时」** 三层披露，能大幅提高发版决策可信度。
2. **更新器直接决定 445 MB 桌面产品的长期留存**：一旦分发源启用 CDN 302 跳转或遇到 `update-not-available`，现有 `auto-updater.ts` 的缺陷会把老版本用户锁死在旧版上，或让“检查更新”界面永久死转圈。
3. **调试壳与生产隔离**：`apps/sage-shell/src/web-harness/` 规模已达 `6,513` 行，建议在 `gate-bundle-footprint.mjs` 或打包校验中持续断言零 `web-harness` 代码混入生产 `desktop-bundle.js`。

#### 模块关联问题锚点索引

| 候选 ID | 对应 `SANBAO` | 方向 | 严重度 | area | runtime_tier | 问题摘要 | 证据锚点 | 单仓独立修复方向 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `CORE-C17` | `SANBAO-09` | `both` | `P1` | `main_host_runtime` | `main-host` | `auto-updater.ts` 监听器泄漏、缺 `update-not-available` 永久挂起、拒绝 HTTP 301/302/307/308 重定向 | [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L420-L423] · [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L473-L476] · [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L980-L994] | 改用 `once`/清理函数、补监听 `update-not-available`、支持最多 3 跳逐跳校验的安全重定向 |
| `CORE-C18` | `SANBAO-19` | `both` | `P2` | `security_packaging_ux` | `gate-tooling` | `root-ownership-matrix.mjs` 支持 `--use-mock-keychain` 且 `6/22` `allCriteriaVerified: false` 仍标 `passed: true` | [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L46-L47] · [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L189-L191] · [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L744-L745] · [Sanbao@d634ccfd | docs/evidence/2026-12-23-signed-0-3-0-root-ownership-matrix.json:L503-L523] | 拆分 `artifactValid` 与 `releaseVerified`，禁止 mock keychain 或未满项结果标记 `passed: true` |
| `CORE-C19` | `SANBAO-20` | `user_function` | `P2` | `security_packaging_ux` | `gate-tooling` | `desktop-live-check.mjs` 全局放宽 `baseline` / `knowledge` 写白名单 | [Sanbao@d634ccfd | apps/sage-shell/test/support/desktop-live-check.mjs:L57-L63] | 拆分引导段与只读巡检段写白名单，仅允许 S002 触发设置写入 |
| `CORE-C20` | `SANBAO-21` | `both` | `P2` | `security_packaging_ux` | `docs-packaging` | 多源版本/项目号/回执漂移：`package.json`、`apps/sage-shell/package.json`、`release/2.5.0.latest.json`、`metadata.json`、`stitch-27-surface-contract.json`、`ADR-0687`、`WP-D01-06.md` | [Sanbao@d634ccfd | package.json:L1-L5] · [Sanbao@d634ccfd | apps/sage-shell/package.json:L1-L5] · [Sanbao@d634ccfd | release/2.5.0.latest.json:L1-L12] · [Sanbao@d634ccfd | assets/stitch-design-system/metadata.json:L12-L24] · [Sanbao@d634ccfd | docs/specs/2026-12-12-stitch-27-surface-contract.json:L13-L35] · [Sanbao@d634ccfd | docs/adr/ADR-0687.md:L61-L65] · [Sanbao@d634ccfd | docs/evidence/dev-00/WP-D01-06.md:L1-L31] | 归档 `release/2.x`、统一 Stitch 项目号至 `11167952065278097692`、刷新 `ADR-0687`/WP 状态 |
| `CORE-C21` | `SANBAO-22` | `both` | `P2` | `security_packaging_ux` | `gate-tooling` | `stitch-visual-parity.mjs` 仅复核历史 PNG 摘要、`stitch-baseline-integrity.mjs` 注释停留在 `135 屏`、`sage-idle-render` 仅 `full` 模式运行 | [Sanbao@d634ccfd | scripts/gates/stitch-visual-parity.mjs:L1-L13] · [Sanbao@d634ccfd | scripts/gates/stitch-baseline-integrity.mjs:L6-L6] · [Sanbao@d634ccfd | scripts/gate.mjs:L178-L194] | 汇总显式区分“历史摘要校验”与“实时截图回归”；更新注释至 158 屏 |
| `CORE-C22` | 新增 | `user_function` | `P2` | `security_packaging_ux` | `gate-tooling` | `gate-zero-telemetry.mjs` 缺国内遥测域名、漏扫 `packaging-sage/`/`vendor/` 且拒绝零出站；`gate-ipc-security.mjs` 仅查 import 不查数据流且漏扫异步/mkdir/open 写原语 | [Sanbao@d634ccfd | scripts/gates/gate-zero-telemetry.mjs:L32-L69] · [Sanbao@d634ccfd | scripts/gates/gate-zero-telemetry.mjs:L150-L156] · [Sanbao@d634ccfd | scripts/gates/gate-ipc-security.mjs:L32-L55] | 扩充国内遥测正则与扫描面、改为探针活跃标记断言；扩充写 API 清单并标明静态边界 |
| `CORE-C23` | 新增 | `user_function` | `P2` | `security_packaging_ux` | `docs-packaging` | `entitlements.plist` 开启 `allow-unsigned-executable-memory` + `disable-library-validation` 且 `appSandbox: false` | [Sanbao@d634ccfd | packaging-sage/entitlements.plist:L5-L10] · [Sanbao@d634ccfd | packaging-sage/product.json:L16-L16] | 为原生模块建立最小权限白名单文档与复审机制，评估收敛 `disable-library-validation` |
| `CORE-C25` | 新增 | `user_function` | `P2` | `security_packaging_ux` | `gate-tooling` | `gate-ui-terminology.mjs` 漏扫 `src/product/commerce/` 且词表缺 `数据根` / `0600 已封印` / `Magpie` / `WakerFlow` / `Bearer` / `PKCE` 等词（与 `SANBAO-15` 协同） | [Sanbao@d634ccfd | scripts/gates/gate-ui-terminology.mjs:L40-L93] | 扩充扫描路径覆盖 `product/commerce/` 并将实测泄漏词纳入 `FORBIDDEN_TERMS` |

---

## 模块间结构化交叉对照：安全 / 容错 / 体验成熟度横向体检

| 横向维度 | 做得扎实的标杆实现 | 存在实质短板的模块 | 根因模式 |
| :--- | :--- | :--- | :--- |
| **持久化三态与防覆写** | `settings.ts`（`absent/read/unreadable`）、`review-store.ts`（畸形返 `unavailable`）、`business-matter-event-store.ts`（防硬链接/符号链接） | `excel-diff-lifecycle.ts`（异常返 `[]`）、`runtime-capabilities-store.ts`（损坏静默回退默认） | 新旧子系统混用不同存储封装，缺少统一强制校验规则 |
| **写入原子性与回滚** | `launch-agent.ts`（失败恢复备份 plist）、`formula-preserving-patcher.ts`（`wx+fsync+rename`） | `excel-diff-engine.ts`（先改目标 `.xlsx` 后写台账，失败不回滚）、`runtime-capabilities-store.ts`（吞掉 `remint` 异常） | 跨文件事务顺序颠倒或 fire-and-forget 异步调用 |
| **密码学与身份边界** | `caller-gate.ts`（单帧单次 nonce）、`remote-approval-ports.ts`（指纹+活卡片复核）、`store-deeplink-intake.ts`（fail-closed 参数校验） | `sagepack-bundle.ts` + `access-plan-item-mounters.ts`（`pinnedPublicKeyPem` 可选导致自签绕过）、`mobile-approval-bridge.ts`（无 OTP 限速、LAN 明文 `0.0.0.0`） | 可选安全参数在主调用链未强制传入；局部 LAN 便捷性压倒传输安全 |
| **单源化与契约一致性** | `builtin-skills-materializer.ts`（94 技能幂等清洁室物化）、`deterministic-calculators.ts`（`BigInt` 零浮点缺参诚实拒绝） | `expert-tool-policy-core.ts`（锁死 `20/71` 技能算子）、`commerce-session-bridge.ts`（旧算子静默填 5 项默认值）、`route-authority-matrix.json`（分母 `106` vs `119`） | 缺少构建期交叉断言（技能依赖 ⊆ 策略白名单、路由总数 == 矩阵分母） |
| **本地隐私与零遥测** | `main-logger.ts`（`O_NOFOLLOW` + 脱敏）、`run-telemetry.ts`（纯本地 `0600` JSONL）、`crashReporter(uploadToServer: false)` | `diagnostics-bundle.ts`（`scrubMachinePath` 仅行首匹配且文件名未脱敏） | 脱敏函数分散在两处未统一复用 |
| **卖家心智与语言卫生** | `desktop-sidebar-shell.tsx`（2 组 8 固定导航）、`knowledge-intersection-guard.ts`（无权依据诚实计数） | `automation-form.tsx`（`LaunchAgents`）、`mcp-form-v2.tsx`（`PKCE`/`RFC 8707`）、`inbox-channels-section.tsx`（`HMAC`）、`login-page.tsx`（条款不可点/BYOK 门槛高） | 静态 JSX 文案未纳入 `D04-05` CI 静态扫描门禁 |

---

## 附录 A：8 大固定导航面 + 壳层端到端数据流与重启持久化核验表

| 导航面 / 流程 | 渲染层触发组件 | `/.sage/*` 路由或协议入口 | 主进程 / Host 执行核心 | 持久化介质与权限 | 重启后是否保留 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **首次登录 / 试用** | `LoginPage` (`login-page.tsx`) | `GET /.sage/login[?mode=trial\|local-byok]` / `POST /.sage/logout` | `app-service.ts` + 权威会话 `vault` | 钥匙串密封凭据 / `root-owner.json` (`0600`) | 是（退出时撤回） |
| **首页 API Key 引导** | `CredentialGuideCard` (`desktop-home-content.tsx`) | `/.sage/credentials` / `/.sage/model-config` | `instance-credential` + `model-http-probe` | `safeStorage` 密封存储 | 是（输入框保存即清空） |
| **工作流目录** | `WorkflowsPane` (`workflows-pane.tsx`) | `personal-cloud` 2 条路由 | `cloud-commerce-session-service.ts` | 本地目录缓存 + 云端 Store | 缓存可保留，状态以云端为准 |
| **进行中事项与对话** | `MatterPartitionPage("in-progress")` / `DesktopSessionView` | `/.sage/session/send` / `/.sage/state` / `/.sage/context/select` | `app-service.ts` 四段准入 + Host Session | `business-matter-v1.sqlite3` + `ledger-v1.sqlite3` | 是（SQLite WAL + FULL） |
| **收件与 IM 渠道** | `MatterPartitionPage("action")` / `inbox-channels-section.tsx` | `/.sage/inbox/*`（读写渠道与消息） | `main-inbox-wiring.ts` / `inbox-provider-*.ts` | `inbox` 渠道与消息账本；**远程令牌仅内存** | 渠道/消息保留，远程审批令牌归零 |
| **移动审批配对桥** | 设置安全面板 / 移动桥 UI | 本机或 LAN HTTP `/pair` `/api/approvals*` | `mobile-approval-bridge.ts` | 仅内存（`pairingCode` / `sessionToken`） | 否（重启自动关闭） |
| **成果与 `.xlsx` 回写** | `MatterPartitionPage("acceptance")` / 隔离 Excel Diff 窗 | `/.sage/acceptance/decide` / Excel Diff 路由 | `excel-diff-wiring.ts` / `excel-diff-engine.ts` | 备份 `artifact-versions/*.xlsx` (`0600`) + JSON 台账 | 是（但 `appendLedger` 失败会失配） |
| **专家与技能** | `ExpertsPage` / `NewExpertWizardPage` | `/.sage/expert*` / `/.sage/extensions/install` | `builtin-skills-materializer.ts` / `commerce-session-bridge.ts` | `$SAGE_ROOT/harness/skills/` + `commerce-tool-results.json` | 是（启动幂等物化） |
| **知识中心与图谱** | `KnowledgePage` | `/.sage/knowledge/{bases,detail,wiki/generate}` | `knowledge-intersection-guard.ts` / `recall-index-sqlite.ts` | SQLite FTS5 + 知识库分片 + `c07-ledger` | 是（无权内容物理剥离） |
| **扩展与连接器** | `ExtensionsPage` | `/.sage/extensions/{,catalog,mcp,install}` | `runtime-capabilities-store.ts` / `mcp.ts` / `connector-secret-vault.ts` | `cordis.local.patch.yml` + `connectors/secrets.sealed` (`0600`) | 是（升级路径漏补内置 MCP） |
| **自动化与巡检** | `AutomationPage` | `/.sage/automation` / `/.sage/domain` | `launch-agent.ts` / `watch-source.ts` / `cybernetic-patrol-engine.ts` | `~/Library/LaunchAgents/*.plist` + `patrol` SQLite | 是（`watch-sources` 依赖重启提示） |
| **设置与诊断包** | `DesktopSettingsView` | `GET/POST /.sage/settings` / 诊断导出路由 | `settings.ts` / `diagnostics-bundle.ts` / `main-logger.ts` | `preferences/settings.v1` (`0600` 密封) + `main.log` + `runs.jsonl` | 是（零出站上传） |

---

## 附录 B：`D-M6` 六层知识归属三元交集与 `.sagepack` 验签链图解

```mermaid
flowchart TD
  Q["检索请求 (query + KnowledgeSelectionIntent)"] --> L1["层1: 组织授权 orgAuth (六层单选, 不向上冒泡)"]
  Q --> L2["层2: 专家/工作流声明 allowedBaseIds / bindings"]
  Q --> L3["层3: 本次显式选库边界 explicit_select"]
  L1 --> I["三元交集 effectiveBaseIds = L1 ∩ L2 ∩ L3"]
  L2 --> I
  L3 --> I
  I -->|"外部容器不可达/过期"| GAP["fail-closed coverageGap (绝不扩搜全工作区)"]
  I -->|"无权条目"| STRIP["物理剥离正文/标题 → 返回 '有 N 条你无权查看的依据'"]
  I -->|"有权限条目"| FTS["recall-index-sqlite.ts (SQLite FTS5 BM25 + 向量召回)"]
  FTS --> C07["写入 c07-ledger.ts 审计记录"]
```

- **六层归属默认回落与 `orgAuth` 边界核验**：`knowledge-intersection-guard.ts` 中 `resolveBaseLayerAndOwner` 在缺省时回落到 `'personal'`，对 `'sage_pack'` 固定返回 `ownerId: 'sage_pack'` [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/knowledge-intersection-guard.ts:L179-L193]；`isPartitionAuthorizedAcrossSixLayers` 在 `orgAuth === undefined` 时默认返回 `true`（适配单人离线场景，但在多租户/企业模式调用链中必须确保传入完整 `orgAuth` 对象，避免隐式放行）[Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/knowledge-intersection-guard.ts:L195-L203]。
- **`.sagepack` 信任根断裂路径**：

```text
desktop-store-access-plan.ts (pinnedPublicKeyPem 出现次数 = 0)
  -> access-plan-item-mounters.ts:L394-L397 / L843-L846 (透传 undefined)
    -> sagepack-bundle.ts:L160-L181 (options?.pinnedPublicKeyPem === undefined -> 跳过公钥比对)
      -> 直接使用包内自带 bundle.publicKeyPem 验签 bundle.signature (任意自签名 Ed25519 均可放行)
```

---

## 附录 C：`D-M8` 自动化与巡检状态机边界核验

- **无头执行工作区根路径校验（`headless-workflow-executor.ts`）**：`validateAutomationWorkspaceRoot` 在派发前强制拦截空路径、相对路径、`..` 穿越、反斜杠、系统保护目录（`/etc`, `/System`, `/Library`, `/var`, `/private/etc`, `/dev`, `/proc` 等）以及**位于 `$SAGE_ROOT` 内部的路径**，同时定义 `C7_MIN_VALID_REVIEWS = 30` 作为样本充分性底线 [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/headless-workflow-executor.ts:L30-L99]。
- **巡检持久化状态枚举（`patrol-sqlite-store.ts`）**：
  - 运行态 `PatrolRunState`：`RUNNING | RECONCILING | INTERRUPTED_RECOVERABLE | HEALTHY | APPROVAL_REQUIRED | UNVERIFIED | FAILED`（租约 `PATROL_LEASE_MS = 90_000`，对账宽限 `PATROL_RECONCILE_MS = 15_000`）[Sanbao@d634ccfd | apps/sage-shell/src/persistence/patrol-sqlite-store.ts:L3-L27]。
  - 复核任务 `PatrolRecheckTask.state`：`PENDING | VERIFIED | ROLLBACK_REQUIRED | UNVERIFIED`，按 `[4h, 24h, 72h]` 三档延迟调度 [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/cybernetic-patrol-engine.ts:L4-L4]、[Sanbao@d634ccfd | apps/sage-shell/src/persistence/patrol-sqlite-store.ts:L24-L24]。
- **恶化判定方向**：对 `roas | margin | revenue` 指标判定 `actual <= baseline * 0.8`（下跌 ≥ 20%），对 `cpa | cost` 指标判定 `actual >= baseline * 1.2`（上涨 ≥ 20%），触发后状态置为 `ROLLBACK_REQUIRED` 并仅通知人工审批（绝不自动回滚店铺操作）[Sanbao@d634ccfd | apps/sage-shell/src/main/domain/cybernetic-patrol-engine.ts:L82-L92]。

---

## 终章：本仓专属独立动作桶（Sanbao Only：`SANBAO-01..SANBAO-46`）

> **MECE 隔离铁律**：以下 **46 项** 全部为 **`Sanbao` 单仓可独立交付修复**，不依赖 `Sage-2.0` 云端 API 或 `Sage-Native-soul` 契约修改。已完整保留历史已验证编号 `SANBAO-01..SANBAO-22`，并将本轮双分片源码级深挖新发现去重编入 `SANBAO-23..SANBAO-46`。

### 统计核验表

| 严重级 | 精确数量 | ID 列表 |
| --- | ---: | --- |
| **`P0`** | **10** | `SANBAO-01`, `SANBAO-02`, `SANBAO-03`, `SANBAO-04`, `SANBAO-05`, `SANBAO-07`, `SANBAO-23`, `SANBAO-24`, `SANBAO-25`, `SANBAO-26` |
| **`P1`** | **18** | `SANBAO-06`, `SANBAO-08`, `SANBAO-09`, `SANBAO-10`, `SANBAO-11`, `SANBAO-12`, `SANBAO-13`, `SANBAO-14`, `SANBAO-27`, `SANBAO-28`, `SANBAO-29`, `SANBAO-30`, `SANBAO-31`, `SANBAO-32`, `SANBAO-33`, `SANBAO-34`, `SANBAO-35`, `SANBAO-36` |
| **`P2`** | **18** | `SANBAO-15`, `SANBAO-16`, `SANBAO-17`, `SANBAO-18`, `SANBAO-19`, `SANBAO-20`, `SANBAO-21`, `SANBAO-22`, `SANBAO-37`, `SANBAO-38`, `SANBAO-39`, `SANBAO-40`, `SANBAO-41`, `SANBAO-42`, `SANBAO-43`, `SANBAO-44`, `SANBAO-45`, `SANBAO-46` |
| **合计** | **46** | `SANBAO-01..SANBAO-46` |

### 统一动作表（`ID | module | direction | severity | area | runtime_tier | title | evidence | repo_only_fix`）

| ID | module | direction | severity | area | runtime_tier | title | evidence | repo_only_fix |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `SANBAO-01` | `D-M10` | `both` | `P0` | `security_packaging_ux` | `main-host` | Keychain 瞬态拒绝/异常误销毁合法 `session-vault.sealed.v1` | [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/token-vault-persistence.ts:L226-L234] | 仅在结构/magic 损坏时隔离；`decryptString` 抛错保留原文件并返 `cipher-unavailable` 引导重试授权 |
| `SANBAO-02` | `D-M10` | `both` | `P0` | `security_packaging_ux` | `main-host` | 账本与需求登记缺 `(issuer, subject)` 归属且 `purgeSessionResidue` 零调用引发 A→B 串漏 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/billing-account-store.ts:L41-L50] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:L122-L126] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/store-catalog-and-signups.ts:L431-L455] · [Sanbao@d634ccfd | apps/sage-shell/src/main/security/session-purge.ts:L65-L65] | 参照 `access-plan-receipt-queue.ts` 的 `accountIdSha256` 补齐 `ownerKey=(issuer, subject)` 隔离读写与 flush，并在 `signOut`/换号流接线 `purgeSessionResidue` |
| `SANBAO-03` | `D-M5` | `user_function` | `P0` | `main_host_runtime` | `main-host` | `expert-tool-policy-core.ts` 锁死 `AGT-006/007/009/044` 共 `20/71` 冷启动技能核算器 | [Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:L25-L62] · [Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:L85-L109] | 按依赖受控开放只读确定性核算器白名单（不放开 bash/写权限），补单测断言 71 项技能 `requiredCalculators ⊆ allowedCategories` |
| `SANBAO-04` | `D-M5` | `both` | `P0` | `main_host_runtime` | `main-host` | 旧 `commerce_margin_calc` 桥接静默填入 5 项硬编码财务默认值及 `999` 哨兵值 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-session-bridge.ts:L382-L404] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/commerce-operator-service.ts:L140-L160] | 切换至 `BigInt` 定点无默认值的 `deterministic-calculators.ts`，缺参返回 `INDETERMINATE_MISSING_INPUT` 与待补字段，移除 `999` 哨兵 |
| `SANBAO-05` | `D-M7/D-M9` | `user_function` | `P0` | `main_host_runtime` | `main-host` | `ensureRuntimeCapabilitiesPatchInitializedSync` 存量 Profile 提前返回漏装内置 MCP | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L273-L285] | 仿照 `organization-policy-reconcile.ts` 改为 add-only 幂等补齐缺失的 `sage-commerce-operators` 与 `sage-knowledge-recall`（尊重显式禁用） |
| `SANBAO-06` | `D-M9` | `both` | `P1` | `main_host_runtime` | `main-host` | `ShellHostProcess` 单发终态无崩溃重启且缺 `ready` 超时与 `fetch()` 看门狗 | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L141-L141] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L189-L272] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L631-L642] | 在主进程外包 Host Supervisor（退避重启、区分主动 stop）并补齐 `ready` 启动超时与 `fetch` 默认看门狗 |
| `SANBAO-07` | `D-M4` | `user_function` | `P0` | `main_host_runtime` | `main-host` | `excel-diff-engine.ts` `appendLedger` 失败未回滚原 `.xlsx` 仍返回 `state:'written'` | [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:L633-L669] | 改为先写预提交台账记录再原子替换目标表；替换后提交失败立刻用 `backupBytes` 原子回滚并返 `refused` |
| `SANBAO-08` | `D-M10` | `user_function` | `P1` | `security_packaging_ux` | `main-host` | `oidc-adapter.ts` `signIn()` 误用 `id_token.exp` 作为会话 `expiresAt` | [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/oidc-adapter.ts:L292-L302] | 改为读取 `access_token` `exp` 与 `expires_in` 并取合理最小值，对齐同文件 `refreshSession` |
| `SANBAO-09` | `D-M12` | `both` | `P1` | `main_host_runtime` | `main-host` | `auto-updater.ts` 监听泄漏、缺 `update-not-available` 挂起与拒收 301/302 重定向 | [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L420-L423] · [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L473-L476] · [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L980-L994] | 改用 `once`/清理函数、补监听 `update-not-available`、支持最多 3 跳且逐跳重跑 URL 校验与 SSRF 的安全重定向 |
| `SANBAO-10` | `D-M10` | `user_function` | `P1` | `main_host_runtime` | `main-host` | `access-plan-coordinator.ts` `retainSafe=false` 回滚遗漏 KB/专家/连接器且存死分支 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:L463-L482] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:L506-L535] | 回滚同步清理新建 KB、挂载专家与预注册连接器并阻断写入自动化规则；移除不可达 `'unknown'` 分支 |
| `SANBAO-11` | `D-M7` | `both` | `P1` | `surface_e2e_wiring` | `renderer` | `AccessPlanPairingDrawer` 假重试（`failed_terminal`）、硬编码 `v1.0.0` 与原始 `slug` | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:L346-L383] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/access-plan-pairing-drawer.tsx:L508-L518] | `failed_terminal` 时隐藏/禁用重试并给终态指引；读取真实自动化版本并将 `slug` 映射为中文名 |
| `SANBAO-12` | `D-M1` | `user_function` | `P1` | `surface_e2e_wiring` | `main-renderer` | 冷启动深链丢旧队列且 `useStoreAccessPlanDeepLink` 丢弃返回值 | [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:L279-L283] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/use-access-plan-deeplink.ts:L58-L94] | `bindRuntime()` 按 FIFO 逐条排空 `pendingQueue`；Hook 消费 `readPendingStoreAccessPlan()` 返回值兜底 |
| `SANBAO-13` | `D-M2` | `user_function` | `P1` | `surface_e2e_wiring` | `main-renderer` | `store-start/cancel/accept/appeal` 成功后未失效/重刷 Credits 缓存 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-session-service.ts:L718-L728] | 成功分支触发账号额度重拉或标记缓存脏状态，避免卖家看到旧余额 |
| `SANBAO-14` | `D-M10` | `both` | `P1` | `security_packaging_ux` | `main-host` | `desktop-governance-client.ts` 硬锁定 `account.kind === 'personal'` 阻塞企业账号 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L205-L217] | 注入当前激活 `activeBillingAccountId`（与 `BillingAccountStore` 同源，默认回退 `personal`） |
| `SANBAO-15` | `D-M11/D-M12` | `both` | `P2` | `security_packaging_ux` | `renderer+gate` | 卖家可见工程术语泄漏（`Seatbelt`/`LaunchAgents`/`PKCE`/`HMAC`/`SKILL.md`/`0600`等）及门禁漏扫 | [Sanbao@d634ccfd | scripts/gates/gate-ui-terminology.mjs:L40-L93] · [Sanbao@d634ccfd | apps/sage-shell/src/domain/seller-sanitization-pipeline.ts:L96-L96] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/inbox/inbox-channels-section.tsx:L313-L328] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/automation/automation-form.tsx:L350-L350] | 将工程术语改写为卖家白话或移入折叠详情；扩充非契约 `ui_warning` 词库（不改跨仓 24 条哈希）、修复 `scanSellerText` 计数并在 `gate-ui-terminology.mjs` 纳入 `product/commerce/` |
| `SANBAO-16` | `D-M2` | `user_function` | `P2` | `surface_e2e_wiring` | `renderer` | `workflow-detail-drawer.tsx` 遗留 `sage://workflows/<slug>` 旧协议拼接 | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflow-detail-drawer.tsx:L84-L84] | 缺失 `connectUri` 时诚实提示「暂未提供外部直连地址」，禁止拼装未登记旧协议 |
| `SANBAO-17` | `D-M11` | `user_function` | `P2` | `main_host_runtime` | `main-host` | 诊断包 3/10 检查恒 `unknown`、无日志尾段、`scrubMachinePath` 仅行首匹配且漏脱敏文件名 | [Sanbao@d634ccfd | apps/sage-shell/src/main/main-boot-resilience.ts:L65-L79] · [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:L36-L51] · [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/diagnostics-bundle.ts:L108-L126] | 注入真实 KB/连接器/自动化计数；附脱敏日志尾段；去 `^` 锚点并加 `g` 标志与 Windows 规则且对 `e.name` 脱敏 |
| `SANBAO-18` | `D-M1/D-M2` | `both` | `P2` | `surface_e2e_wiring` | `renderer` | `OnboardingPage` 第 2 步切其他模型会退出引导，且 `workflowOptions` 硬编码仅含单项 | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/onboarding-page.tsx:L238-L253] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L346-L351] | 引导同屏支持切换其他模型服务；`workflowOptions` 改为从目录筛选全部 `live` 工作流注入 |
| `SANBAO-19` | `D-M12` | `both` | `P2` | `security_packaging_ux` | `gate-tooling` | `root-ownership-matrix.mjs` `--use-mock-keychain` 且 `6/22` 仍标 `passed: true` | [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L46-L47] · [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L744-L745] · [Sanbao@d634ccfd | docs/evidence/2026-12-23-signed-0-3-0-root-ownership-matrix.json:L503-L523] | 拆分 `artifactValid` 与 `releaseVerified`，禁止将 mock keychain 或未满项结果标记为无条件 `passed: true` |
| `SANBAO-20` | `D-M12` | `user_function` | `P2` | `security_packaging_ux` | `gate-tooling` | `desktop-live-check.mjs` 全局放宽 `baseline` / `knowledge` 阶段写白名单 | [Sanbao@d634ccfd | apps/sage-shell/test/support/desktop-live-check.mjs:L57-L63] | 拆分引导段与只读巡检段写白名单，仅允许 S002 触发一次设置写入 |
| `SANBAO-21` | `D-M12` | `both` | `P2` | `security_packaging_ux` | `docs-packaging` | 多源版本/项目号/回执/ADR/WP 漂移（`2.0.0`/`0.1.11`/`release/2.5.0`/`9802098...`/`ADR-0687`/`WP-D01-06`） | [Sanbao@d634ccfd | package.json:L1-L5] · [Sanbao@d634ccfd | apps/sage-shell/package.json:L1-L5] · [Sanbao@d634ccfd | release/2.5.0.latest.json:L1-L12] · [Sanbao@d634ccfd | assets/stitch-design-system/metadata.json:L12-L24] · [Sanbao@d634ccfd | docs/specs/2026-12-12-stitch-27-surface-contract.json:L13-L35] · [Sanbao@d634ccfd | docs/adr/ADR-0687.md:L61-L65] · [Sanbao@d634ccfd | docs/evidence/dev-00/WP-D01-06.md:L1-L31] | 归档 `release/2.x`、统一 Stitch 项目号至 `11167952065278097692`、刷新 `ADR-0687`/WP 状态并注释非出货 `package.json` |
| `SANBAO-22` | `D-M12` | `both` | `P2` | `security_packaging_ux` | `gate-tooling` | `stitch-visual-parity.mjs` 仅复核历史 PNG 摘要、`135 屏`注释陈旧、`sage-idle-render` 仅 `full` 模式运行 | [Sanbao@d634ccfd | scripts/gates/stitch-visual-parity.mjs:L1-L13] · [Sanbao@d634ccfd | scripts/gates/stitch-baseline-integrity.mjs:L6-L6] · [Sanbao@d634ccfd | scripts/gate.mjs:L178-L194] | 汇总显式区分 `HISTORICAL-DIGEST-ONLY` 与实时截图回归；更新注释至 `158` 屏 |
| `SANBAO-23` | `D-M10/D-M6` | `both` | `P0` | `security_packaging_ux` | `main-host` | `.sagepack`/`AccessPlan` 信任载荷自带 `pinnedPublicKeyPem` 且缺省时允许任意自签 Ed25519 公钥 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-session-handlers.ts:L437-L469] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L393-L399] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L842-L847] · [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/sagepack-bundle.ts:L160-L172] | 移除从载荷读取 `pinnedPublicKeyPem`；内置编译期官方公钥环并强制远程 `.sagepack` 必过钉扎（支持轮换列表） |
| `SANBAO-24` | `D-M10` | `user_function` | `P0` | `security_packaging_ux` | `main-host` | `ssrf-guard.ts` `isPrivateIpv6` 被 Node `URL` 十六进制归一化 `[::ffff:a9fe:a9fe]` 直接绕过 | [Sanbao@d634ccfd | apps/sage-shell/src/main/security/ssrf-guard.ts:L63-L71] · [Sanbao@d634ccfd | apps/sage-shell/src/main/security/ssrf-guard.ts:L100-L124] | 解析 `::ffff:xxxx:yyyy` 十六进制双段还原 IPv4 后复用 `isPrivateIpv4`，补齐元数据与回环绕过单测 |
| `SANBAO-25` | `D-M3` | `user_function` | `P0` | `security_packaging_ux` | `main-host` | 移动审批桥 `/pair` 6 位 OTP 零限速零锁定，且 LAN 模式明文 HTTP 绑定 `0.0.0.0` | [Sanbao@d634ccfd | apps/sage-shell/src/main/session/mobile-approval-bridge.ts:L162-L174] · [Sanbao@d634ccfd | apps/sage-shell/src/main/session/mobile-approval-bridge.ts:L203-L227] | 增连续 5 次失败即焚毁配对码与每 IP 限速；LAN 仅绑具体私网 IPv4 并强提示明文风险（或启用 TLS） |
| `SANBAO-26` | `D-M4` | `user_function` | `P0` | `main_host_runtime` | `main-host` | `excel-diff-lifecycle.ts` `readLedgerRecords` 异常返 `[]`，下次 `appendLedger` 清空历史台账 | [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-lifecycle.ts:L49-L72] | 仿 `review-store.ts` 区分 `absent` 与 `unreadable/corrupt`；损坏时备份 `.corrupt` 并拒绝追加覆写 |
| `SANBAO-27` | `D-M4` | `user_function` | `P1` | `main_host_runtime` | `main-host` | `excel-diff-engine.ts` `confirm()` 校验 SHA 与原子替换间缺建议性文件锁及 `~$` 检测 | [Sanbao@d634ccfd | apps/sage-shell/src/main/files/excel-diff-engine.ts:L595-L635] | 检测同目录 `~$<basename>` 提示先关闭 Excel，并使用 lockfile 串行化并发回写 + 替换前复验 inode/mtime |
| `SANBAO-28` | `D-M9/D-M7` | `user_function` | `P1` | `main_host_runtime` | `main-host` | `applyRuntimeCapabilitiesSync` 吞没 `applyLocalPatchRemint` 失败引发补丁/世代裂脑 | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/runtime-capabilities-store.ts:L259-L264] | 禁止 fire-and-forget 吞错；统一迁移至 await 态 `updateRuntimeCapabilities` 或失败回滚并返回 `remint-failed` |
| `SANBAO-29` | `D-M9` | `user_function` | `P1` | `main_host_runtime` | `main-host` | `sage-subprocess.ts` 仅拦截 `rg`/`ripgrep` 并盲信 `sandbox-exec` 前缀 | [Sanbao@d634ccfd | apps/sage-shell/src/host/sage-subprocess.ts:L26-L57] | 审计全部 `ctx.subprocess.spawn` 调用方，默认 fail-closed 包裹 Seatbelt 或严格白名单免包 |
| `SANBAO-30` | `D-M9` | `user_function` | `P1` | `main_host_runtime` | `main-host` | `host/index.ts` `void answer.then(...)` 缺 `.catch()` 且 `bridgeStream` 误用 10s 只读超时 | [Sanbao@d634ccfd | apps/sage-shell/src/host/index.ts:L696-L700] · [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/host-process.ts:L745-L750] | IPC 应答链补 `.catch` 返回 `bridge-internal-error`；流式通道改用帧间 idle 心跳超时 |
| `SANBAO-31` | `D-M10` | `both` | `P1` | `main_host_runtime` | `main-host` | `identity-session-manager.ts` 在 `identity-refresh-unavailable`（断网）下抢先删盘 `session-vault.sealed.v1` | [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/identity-session-manager.ts:L74-L86] · [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/token-vault-persistence.ts:L325-L331] | 仅在 `identity-refresh-rejected` 时清盘；`unavailable` 保留密封文件仅切换内存态离线主权会话 |
| `SANBAO-32` | `D-M10` | `user_function` | `P1` | `security_packaging_ux` | `main-host` | `sealed-credential-store.ts` 损坏时静默返 `{}`，下次 `setSecret` 覆写抹除全部历史 API Key | [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/sealed-credential-store.ts:L96-L116] · [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/sealed-credential-store.ts:L164-L169] | 读取损坏时先备份隔离并拒写，返回显式 `vault-corrupt` 引导恢复 |
| `SANBAO-33` | `D-M3` | `user_function` | `P1` | `main_host_runtime` | `main-host` | 企微 Webhook 验签缺少 `timestamp` 时间窗校验且去重集合仅存内存 | [Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L91-L99] · [Sanbao@d634ccfd | apps/sage-shell/src/main/inbox/inbox-provider-wecom-webhook.ts:L245-L261] | 参照钉钉增加 `timestamp` 窗口校验，并将近期 `externalId` 持久化至 SQLite 去重表 |
| `SANBAO-34` | `D-M8` | `user_function` | `P1` | `main_host_runtime` | `main-host` | `cybernetic-patrol-engine.ts` 以 `1000ms`（1 Hz）高频轮询 SQLite 对账与复核任务 | [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/cybernetic-patrol-engine.ts:L157-L167] | 改为 30-60s 退避或按最近 `dueAtMs` 动态 `setTimeout` 调度 |
| `SANBAO-35` | `D-M1` | `product_research` | `P1` | `security_packaging_ux` | `renderer` | 首屏冷启动依赖自备粘贴 API Key 且锁/迁移弹窗偏工程口吻 | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/desktop-home-content.tsx:L280-L291] · [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/root-startup-gate.ts:L105-L120] | 将免 Key 试用/云端登录设为默认主路径；弹窗技术详情（PID/哈希/锁文件名）默认折叠 |
| `SANBAO-36` | `D-M2` | `product_research` | `P1` | `surface_e2e_wiring` | `renderer` | 工作流目录 10 项仅 2 项 `live`、8 项 `coming-soon`，缺立即可用默认筛选 | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/store-workflow-catalog.ts:L42-L90] | 默认将「可试跑」置顶展示，筹备中收入可订阅路线图折叠区 |
| `SANBAO-37` | `D-M12` | `user_function` | `P2` | `security_packaging_ux` | `gate-tooling` | `gate-zero-telemetry.mjs` 缺国内域名且拒零出站；`gate-ipc-security.mjs` 仅查 import 漏扫异步写原语 | [Sanbao@d634ccfd | scripts/gates/gate-zero-telemetry.mjs:L32-L69] · [Sanbao@d634ccfd | scripts/gates/gate-zero-telemetry.mjs:L150-L156] · [Sanbao@d634ccfd | scripts/gates/gate-ipc-security.mjs:L32-L55] | 扩充国内遥测正则与扫描面、改为探针活跃标记断言；扩充写 API 清单并标明静态边界 |
| `SANBAO-38` | `D-M12` | `user_function` | `P2` | `security_packaging_ux` | `docs-packaging` | `entitlements.plist` 开启 `allow-unsigned-executable-memory` + `disable-library-validation` 且 `appSandbox: false` | [Sanbao@d634ccfd | packaging-sage/entitlements.plist:L5-L10] · [Sanbao@d634ccfd | packaging-sage/product.json:L16-L16] | 建立原生 `.node` 模块最小权限白名单文档与复审周期，评估收敛 `disable-library-validation` |
| `SANBAO-39` | `D-M9` | `user_function` | `P2` | `main_host_runtime` | `main-host` | `boot-host-hydration.ts` 吞异常、`host/index.ts` 强开 `--expose_gc`、`model-config.ts` N+1 串行与纯内存测通态 | [Sanbao@d634ccfd | apps/sage-shell/src/main/runtime/boot-host-hydration.ts:L103-L103] · [Sanbao@d634ccfd | apps/sage-shell/src/host/index.ts:L512-L521] · [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-config.ts:L189-L235] | 记录水合失败诊断码；评估移除 `--expose_gc`；并行化 `model-config` `list` 并持久化脱敏测通摘要 |
| `SANBAO-40` | `D-M9` | `product_research` | `P2` | `main_host_runtime` | `main-host` | `bridge-endpoints.ts` 3,717 行上帝文件、`sage-fs.ts` 缺写方法二次守卫、`model-http-probe.ts` 未拒元数据 IP | [Sanbao@d634ccfd | apps/sage-shell/src/host/bridge-endpoints.ts:L1-L30] · [Sanbao@d634ccfd | apps/sage-shell/src/host/sage-fs.ts:L19-L69] · [Sanbao@d634ccfd | apps/sage-shell/src/main/settings/model-http-probe.ts:L83-L126] | 按业务域拆分 `bridge-endpoints.ts`；在 `sage-fs.ts` 补写/删 `check(args[0])`；探测 URL 拒绝云元数据地址 |
| `SANBAO-41` | `D-M10` | `user_function` | `P2` | `main_host_runtime` | `main-host` | `access-plan-item-mounters.ts` 生产分支遗留 `simulateFailureCode` 后门与占位 `SKILL.md` 生成 | [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L724-L734] · [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L756-L758] | 测试后门移入注入 mock adapter；正式安装拒绝生成空壳占位 `SKILL.md` |
| `SANBAO-42` | `D-M10` | `user_function` | `P2` | `security_packaging_ux` | `main-host` | `refresh-continuity.ts` `sameAudience` 未去重且 `jws.ts` 未校验 JWK `use === 'sig'` | [Sanbao@d634ccfd | apps/sage-shell/src/security/oidc/refresh-continuity.ts:L29-L33] · [Sanbao@d634ccfd | apps/sage-shell/src/security/oidc/jws.ts:L72-L77] | `sameAudience` 改双向集合相等；`jws.ts` 若携带 `jwk.use` 则强要求为 `'sig'` |
| `SANBAO-43` | `D-M1` | `both` | `P2` | `security_packaging_ux` | `main-renderer` | `window.ts` `will-navigate` 缺 `try/catch`、`protocol.handle` 身份失败返 HTTP `200`、登录页试用按钮/条款/吞错 | [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/window.ts:L99-L101] · [Sanbao@d634ccfd | apps/sage-shell/src/main/index.ts:L1272-L1281] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/login-page.tsx:L38-L47] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/login-page.tsx:L138-L146] | 安全包裹 URL 解析；身份拒绝返 HTTP `401`；补 `disabled={busy}`、条款链接与异常提示 |
| `SANBAO-44` | `D-M1/D-M2` | `user_function` | `P2` | `main_host_runtime` | `main-host+gate` | `route-authority-matrix.json` 分母停留在 `106`（实 `119`）；`evaluateRgReplayStream` 空事件流默认放行 | [Sanbao@d634ccfd | apps/sage-shell/src/appservice/route-authority-matrix.json:L1-L20] · [Sanbao@d634ccfd | apps/sage-shell/src/domain/matter-replay-gate.ts:L76-L173] | 同步更新矩阵分母并加 CI 断言；`evaluateRgReplayStream` 空流返回失败或强验必达事件 |
| `SANBAO-45` | `D-M4/D-M7/D-M8` | `both` | `P2` | `main_host_runtime` | `main-host+gate` | 公式重算固定 3 轮、Webhook 仅限 `github` 且需重启提示、`GATE-ADM-7D`/`CapabilityFactRecord` 缺位 | [Sanbao@d634ccfd | apps/sage-shell/src/main/files/formula-preserving-patcher.ts:L243-L254] · [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/webhook-source.ts:L89-L89] · [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/watch-source.ts:L26-L28] · [Sanbao@d634ccfd | apps/sage-shell/src/base/skill-ast-scanner.ts:L1-L190] | 公式改收敛检测（上限 16 轮）；接线 `watch-source.reload()`；扩展/技能准入流程落盘 `CapabilityFactRecord` |
| `SANBAO-46` | `D-M3/D-M5/D-M6/D-M11` | `product_research` | `P2` | `surface_e2e_wiring` | `renderer` | 体验整合包：收件聚合多事项待审批、53 席按经营范围置顶、单人精简 6 层 KB、设置与扩展分流引导 | [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L184-L208] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/ui/page-secondary-views.tsx:L308-L318] · [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/knowledge-intersection-guard.ts:L48-L83] · [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/settings/settings-nav-schema.ts:L107-L117] | 主进程聚合多事项待审批卡片；置顶推荐专家；单人模式折叠组织分层；工具目录加引导链接至「扩展」 |

---

## 跨仓接缝备注（供 `holistic-arch` 汇总，**非规范性备注，不编号为 `SANBAO-*`**）

1. **`GATE-ADM-7D`（`CapabilityFactRecord`）签认依赖**：`Sanbao` 侧 `WP-D08-10.md` 等待 `DEV-00` 人工签认后方可编码，需与 `Sage-Native-soul` 准入七维字段及 `Sage-2.0` Store 上架准入对齐。
2. **多计费主体 `X-Billing-Account` 权限语义**：`desktop-governance-client.ts`（`SANBAO-14`）放开非 `personal` 账户前，需与 `Sage-2.0` 确认团队/企业账号在各治理端点的返回与授权边界。
3. **`.sagepack` 官方公钥环发布与轮换机制**：`Sanbao` 侧改为内置编译期公钥环（`SANBAO-23`）后，需与 `Sage-2.0` Store 签发侧同步 `kid` 与密钥轮换窗口，避免轮换期间老客户端验签拒装。
4. **`i18n.english-pack` 多语言解封节奏**：当前桌面锁定 `zh`，若云端 Store 后续返回英文 `name_en` / 英文错误信息，需协同决定语言切换解封时间点。
5. **`desktop-store-client.ts` 契约注释与分支卫生**：顶部注释仍引用 `Sage-2.0 cc86a07`（上游已升至 `cc834664`）；历史分支 `origin/feat/store-workflows @ e9f9e686` 应确认不再误合入覆盖 `main` 上的 Wave F3–F8 契约。
6. **路由统计口径统一（`106` vs `119`）**：建议在 `Sage-Native-soul` 契约文档中显式区分「路径常量数（106）」与「方法×路径权限条目数（119）」。
