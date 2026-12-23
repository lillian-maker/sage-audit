# Sage 三仓全景接缝深度审计报告（R2 · 2026-12-23）

> **STRICT 4-BUCKET MECE 隔离声明**：本报告仅审计需要 **`>=2` 仓协同修改或对齐** 的跨仓契约锁、协议接缝、运行态联调链路与发版编排（`XREPO-01..XREPO-14`）。各单仓内部缺陷严格保留在三份 Stage 1 报告中（`01-repo-soul-audit.md` 的 `SOUL-01..SOUL-22`、`02-repo-sage-2.0-audit.md` 的 `STORE-01..STORE-24`、`03-repo-sanbao-audit.md` 的 `SANBAO-01..SANBAO-22`），本报告**绝不重复抄录单仓问题清单**。所有跨仓接缝均已直接回源核验三个只读快照仓库：
> - `Sage-Native-soul@2442814d`（完整 SHA `2442814d557ea779995cb78580d62234d71e4603`，Tag `v0.3.0`，Epoch `1.3`）
> - `Sage-2.0@cc834664`（完整 SHA `cc834664217a1213f321b779b1667f783db3b1b4`，Tag `v0.3.0`，pinned `049ea001141b409ede03a11242c32ca57ab09bc6`）
> - `Sanbao@d634ccfd`（完整 SHA `d634ccfde7cdfa5a132ea54b35274d8a20d7a91a`，Tag `v0.3.0`，pinned `049ea001141b409ede03a11242c32ca57ab09bc6`）

---

## 1. 三仓契约锁咬合度与「宪法宣称水位 vs 双产品真实水位」诚实度总对账

### 1.1 `contracts-pin.json` 36/36 SHA-256 咬合度与消费测试真实深度

经直接对三仓磁盘文件逐项重算 SHA-256：
- **摘要咬合度 100%**：`Sage-Native-soul` [Sage-Native-soul@2442814d | README.md:L100-L100]、`Sage-2.0` [Sage-2.0@cc834664 | contracts-pin.json:L1-L8]、`Sanbao` [Sanbao@d634ccfd | contracts-pin.json:L1-L10] 三者均为 `pin_format: sage-contracts-pin-v1.1`、`contract_epoch: "1.3"`、`soul_commit: 049ea001141b409ede03a11242c32ca57ab09bc6`、`soul_pin_sha256: 71f2bad97411e2b581f97076f45f273c3c78aa4d4b71697354975ad5d8a85567`、`36/36` 文件摘要完全一致（diff 为空，磁盘复算 `ok=36, bad=0, missing=0`）。`049ea001..2442814d` 未触动 `docs/contracts/`。
- **但消费测试存在明显「锁静态不锁运行态」落差**：
  - `Sanbao` 的 [Sanbao@d634ccfd | apps/sage-shell/test/contracts-pin-integrity.spec.ts:L112-L294] 与 [Sanbao@d634ccfd | apps/sage-shell/test/desktop-bearer-contract.spec.ts:L104-L119] 验证摘要与纯逻辑夹具，且在本地无兄弟仓时走 `describe.skipIf(!available)`（仅 CI 强制抛错）。
  - `Sage-2.0` 的 [Sage-2.0@cc834664 | backend/desktop_contract_tests.py:L311-L312] 与 [Sage-2.0@cc834664 | backend/desktop_contract_tests.py:L809-L817] 对 `matter-event-replay` 双层回放与 `sage-store-registration-access-v1`（80 例校验）直接标注 **`[schema-only]`**（全文件共 **31** 个 `test_*` 方法，2 处显式 `[schema-only]` 区块），未绑定实际运行端点或前后端字段对撞。
  - **盲区后果**：前端 `web-store` 仍大量出现 `ttl_days` vs `validity_days`（400）、`POST` vs `GET /device/account`（405）、`/deliverables/` vs `/downloads/`（404）等契约错配却全绿过检；`D-69` `phone_verified` vs `phone_number_verified` 亦绕过所有消费测试。

### 1.2 「`8 / 8 VERIFIED-GA`」宣称水位 vs 双产品真实水位诚实度总对账

| 宣称条目（Soul `README.md:98-102` / 治理台账 §7.3） | 宪法宣称水位 | 双产品源码与证据实测真实水位 | 诚实度裁定 |
| :--- | :--- | :--- | :---: |
| ① 三仓 36/36 契约同锁 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L288-L288] | `VERIFIED-GA` | 静态 SHA-256 确实 `36/36` 一致；但 Soul 自身 `docs/contracts/` 漏锁 5 项高危运行时协议（见 §6），且 `work-packages-138.v1.json` 等 7 项 Track-2 缺陷待升 `Epoch 1.4`。 | **部分失真**（静态锁真，协议完备性假） |
| ② `0 oral-relayed` 且 DV 全闭环 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L270-L289] | `VERIFIED-GA`（含脚注） | `Sanbao` 的 [Sanbao@d634ccfd | docs/evidence/dev-00/WP-D01-06.md:L1-L31] 正文 §7 声称已完成签认，但 YAML 头 L6 仍为 **`status: proposed`** 且缺 `signoff_mode: verified-written`；同时台账 L270/L289 的否定字面量 `"0 oral-relayed"` 触发了 Soul 自身 `check-evidence-sync.mjs` 的 `2026-12-26` 定时误红。 | **形式未闭环** |
| ③ `24/24 D04-05 v1.2` 与 clean-room 零泄漏 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L290-L290] | `VERIFIED-GA` | 仅覆盖正则命中集；`Sage-2.0` 前端 `sanitization.ts` 仅 6/24 规则且 UI 仍泄漏「波 2 / standalone」；`Sanbao` `src/product/**` 仍有 46+ 处工程术语（`0600 已封印`/`Magpie`/`Bearer`/`PKCE`）；Soul `D04-05` 前 17 条规则缺 `severity`，且 `capability-trace-manifest.v1.json` 仍停在 `18/24` 快照。 | **名实不符** |
| ⑥ `KUCMBTLGS8` 签名双公证 + `root-ownership-matrix` [Sage-Native-soul@2442814d | README.md:L101-L102] | `passed=true` / `VERIFIED-GA` | 双公证与 stapler 事实成立；**但 `root-ownership-matrix` 实测 JSON 明确为 `verified: 6 / partial: 16 / gap: 0`、`allCriteriaVerified: false`** [Sanbao@d634ccfd | docs/evidence/2026-12-23-signed-0-3-0-root-ownership-matrix.json:L503-L523]，且脚本允许传入 `--use-mock-keychain` 跳过真实 macOS Keychain 授权弹窗 [Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L46-L47]。 | **严重粉饰** |
| ⑦ `/releases/` 与官网下载页 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L294-L294] | `VERIFIED-GA` | 静态页已升至 `0.3.0`，但 `download*.html` 与 `src/desktop-release.json` 错误宣称 `AccessPlan Ed25519 验签`，`write-update-manifest.mjs` 漏写 `dmg_sha256`/`dmg_size_mb`，Nginx `/releases` 缺 `Cache-Control: no-cache`（见 §2）。 | **细节失实** |
| ⑧ 12 档 `purchase-2026-12` 与 Store V2 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L295-L295] | `VERIFIED-GA`（注记 `preparing`） | 诚实注明了 8 条工作流 `preparing`，但**未披露** `Sage-2.0` `web-store` 多个核心页（API Key/DeviceAuth/WebRunWizard/AccessPlanView/ExitImpactView）仍为 `STATIC-MOCK` + `catch {}` 假成功，且 `settings.py:245` 硬编码 `STORE_WORKFLOW_LIVE_CHARGE_ENABLED = False` 吞掉环境变量。 | **重大遗漏** |

---

## 2. 接缝一：官网下载分发 `/releases/` ↔ `Sanbao` 安装与 Squirrel.Mac 自动更新闭环

直接对比 `Sage-2.0` 分发页、Nginx 与 `Sanbao` 打包脚本，实测存在 **4 处跨仓失配**：

1. **验签算法跨仓宣传失真（`Ed25519` vs `hmac-sha256`）**：
   - `Sage-2.0` [Sage-2.0@cc834664 | src/desktop-release.json:L7-L8] 宣称「Store AccessPlan Ed25519 验签挂载 / Ed25519-verified Store AccessPlan mounting」，直接渲染至中英文下载页；
   - 实际 `Sage-2.0` 后端 [Sage-2.0@cc834664 | backend/store_v2_access.py:L91-L96] 与 `Sanbao` 端 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-store-access-plan.ts:L1-L13] 对 `AccessPlan` 均使用 **`hmac-sha256`**（且桌面端**零对称密钥**，仅校 canonical JSON 的 `payload_sha256`）；真正使用 Ed25519 的是波 2 `.sagepack` 组件包 [Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L127-L147]。
2. **`write-update-manifest.mjs` 缺 `dmg_*` 字段导致 `download.html` 自动隐藏校验和与体积**：
   - `Sanbao` 更新清单生成器 [Sanbao@d634ccfd | packaging-sage/scripts/write-update-manifest.mjs:L37-L58] 仅输出 `Sage-*.zip` 对应的 `currentRelease`、`releases[].updateTo.{version,pub_date,notes,name,url,sha256}`、`url`、`sha256`，**完全未输出 `dmg_sha256`、`dmg_size_mb`、`dmg_url`**。
   - `Sage-2.0` 下载页脚本 [Sage-2.0@cc834664 | src/pages/download.html:L49-L64] 在检测到新版 `latest > staticVersion` 时，读取 `data.dmg_size_mb`（缺失则从 DOM 删去体积文案）与 `data.dmg_sha256`（缺失则在 L60-63 **直接执行 `item.hidden = true` 隐藏整个 SHA-256 校验行**！）。一旦下发 `0.3.1` 而不改脚本，用户将丢失 DMG 校验值。
3. **Nginx `/releases` 重定向、缓存头 vs `auto-updater.ts` 状态码假设**：
   - `Sage-2.0` [Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L227-L232] 对 `location = /releases` 返回 `302 /releases/latest-mac.json`，且未设置 `Cache-Control: no-cache`（易导致 CDN/代理缓存旧清单）；`/releases/` alias 虽支持静态 `Range`（`206`），但与 `README.md` 的 `no-cache` 声明不一致。
   - 对应的 `Sanbao` 侧 `auto-updater.ts` 硬要求 `res.statusCode === 200`，未跟随 `301/302/307/308`（单仓详见 `SANBAO-09`），一旦客户端配置 `/releases` 根地址即更新失败。
4. **基线核正（`Sanbao/README.md`）**：直接核验 [Sanbao@d634ccfd | README.md:L133-L136] 与 [Sanbao@d634ccfd | README.md:L178-L180]，`v0.3.0` 的 `Sanbao/README.md` **已更新**公开下载页（`https://sagegogo.com/pages/download.html`）与自动更新源（`https://sagegogo.com/releases/latest-mac.json`），不再保留旧版免责声明（本报告按源码实态如实记录，不误报已修复项）。

---

## 3. 接缝二：跨端身份、租户切换、三轨鉴权 ↔ Nginx 剥头与 `egress` 网关

1. **`D-69` 手机单轨首登 `403` 跨仓错配（标准 OIDC vs 非标准契约）**：
   - `Sage-Native-soul` 机器契约 [Sage-Native-soul@2442814d | docs/contracts/schemas/sage-identity-provisioning-v1.schema.json:L26-L33] 强制要求非标准字段名 **`phone_verified`**。
   - `Sage-2.0` 桌面鉴权端点 [Sage-2.0@cc834664 | backend/desktop_auth.py:L359-L362] 盲从该非标准名读取 `payload.get('phone_verified') is True`，且**未对手机号补 `+` 前缀**；而同仓 Web OIDC 回调 [Sage-2.0@cc834664 | backend/oidc_rp.py:L420-L423] 却正确读取标准 OIDC 声明 **`claims.get('phone_number_verified') is True`** 并主动执行 `if not verified_phone.startswith('+'): verified_phone = '+' + verified_phone`。
   - **物理后果**：Logto 签发的仅验证手机号的桌面用户令牌携带标准 `phone_number_verified: true`，在 `desktop_auth.py:360` 必被判空并返回 **HTTP `403 desktop-account-not-linked`**。
2. **`D-70` 缺 `Tenant` 模型 ↔ 桌面客户端硬锁 `personal`**：
   - `Sage-2.0` 后端源码检索 `class Tenant` / `TenantMember` 命中 **0 处**，尚未落地 `D-86 #6` 约定的 `Tenant`/`TenantMembership`/`OrgUnit` 最小三表（仍以 `BillingAccount` + `Membership` + `X-Billing-Account` 运转）。
   - `Sanbao` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L205-L217] 的 `resolveAccount()` 硬编码 `account.kind === 'personal'`，多个人账号即拒收且不支持切换企业主体。两者叠加导致企业多租户治理链路物理阻塞。
3. **`OperatingScope` 六维元组三仓非同构（Schema 对撞）**：
   - **Soul 契约** [Sage-Native-soul@2442814d | docs/contracts/schemas/sage-operating-scope-v1.schema.json:L6-L24]：`required: ["market", "channel", "site", "brand", "category", "sku_scope"]`，标量字符串、`additionalProperties: false`、无 `schema_version`，`channel` 含 `multi_channel` 但无 `instagram`/`reddit`。
   - **Sage-2.0 后端** [Sage-2.0@cc834664 | backend/store_operating_scope.py:L16-L41]：`required: ("schema_version", "brand", "market", "channel", "product", "period", "campaign")`，集合/区间对象、ISO-3166 alpha-2、`channel` 含 `instagram`/`reddit` 但无 `multi_channel`（且前端 `scope-validator.ts` 又漏掉 4 项后端校验）。
   - **Sanbao 消费端** [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L663-L676]：将 `operating_scope` 视作无类型 `Record<string, unknown>`，甚至读取在 Soul 与 Sage-2.0 中**均不存在的字段 `operatingScope?.account_label`**。
4. **全量 `Sanbao` 出站 HTTP 路径 vs Nginx `Authorization` 剥头核验**：
   - 经全仓扫描 `Sanbao/apps/sage-shell/src/{main,appservice,product}`：桌面端发往 `sagegogo.com` 的受鉴权调用全部收敛于 **`/api/desktop/*`**（含 `/api/desktop/store/*`、`/api/desktop/knowledge/*`、`/api/desktop/connectors/*`、`/api/desktop/operations/*`），其余仅含 OIDC 发现 `/.well-known/openid-configuration`、MCP 连接器 `/mcp/v1` 及发现 `/.well-known/mcp.json`。
   - `Sage-2.0` 主站 [Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L93-L93] 在 server 级剥离 `Authorization ''`，但已显式对 `location ^~ /api/desktop/` [Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L189-L201] 与 `location = /mcp/v1` [Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L205-L219] 恢复 `proxy_set_header Authorization $http_authorization;`。**`/api/desktop/*` 鉴权头透传本身无剥头阻断**。
   - **真正断层在 `store.sagegogo.com` 入口**：旧宿主机配置 [Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L133-L172] 仅放行 `= /mcp/v1`、`/oauth/(device|token)`、`/install/market.md`，其余一律 **`301 https://sagegogo.com$request_uri`**（误跳转 **`/.well-known/*`** 与带尾斜杠 **`/mcp/v1/`**，且未配置 `OPTIONS` CORS 预检）；而独立容器版 [Sage-2.0@cc834664 | drafts/restricted-deploy/store-nginx.conf:L66-L80] 全局透传 `Authorization` 且放行 `/(api/|oauth/|mcp/)`，叠加宿主机 [Sage-2.0@cc834664 | drafts/restricted-deploy/store.sagegogo.com.conf:L31-L31] 未脱敏日志（记录完整查询串），两套部署拓扑语义分裂。同时出站 `egress_proxy` 白名单缺 Soul 级权威登记（见 §6）。
5. **`D-71` 过渡期日期笔误（`2026-03-31` vs `2027-03-21`）**：
   - `Sage-Native-soul` 散文决策与来源记录仍错写 `2026-03-31` [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2442-L2442]（详见 `SOUL-10`），而机器契约 [Sage-Native-soul@2442814d | docs/contracts/registries/sage-compatibility-matrix-v1.json:L32-L32]、[Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L423-L423] 与 `Sage-2.0` 运行代码 [Sage-2.0@cc834664 | backend/desktop_governance/api.py:L93-L93] 均锁定 **`2027-03-21`**。
6. **`D-72` 服务端同步吊销 vs 桌面 24h 离线主权态与 Credits 缓存滞后**：
   - `Sage-2.0` [Sage-2.0@cc834664 | backend/desktop_auth.py:L352-L352] 在每次请求实时校验 `DesktopTokenRevocation`（即时 `401 desktop-token-revoked`）。
   - `Sanbao` [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/offline-sovereignty.ts:L18-L65] 在网络不可达（`identity-refresh-unavailable`）时开启长达 **24 小时** 的内存离线主权会话（无 token、拒绝落盘），但缺乏「云端权限已撤销后重连时如何与本机挂起队列/Credits 缓存对齐」的跨端契约，叠加 `store-start/cancel/accept/appeal` 成功后不刷新 Credits 缓存（`SANBAO-13`），卖家可能长期看到陈旧余额与可用态。

---

## 4. 接缝三：Store 选品/深链唤起 ↔ `AccessPlan` 下发 ↔ `Sanbao` 五类挂载器 ↔ `AccessReceipt` 回传

1. **Web `AccessPlanView` 伪签发且零回执轮询**：
   - `Sage-2.0` [Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L138-L157] 先在前端合成伪短码 `AP-20261218-XXXX`，再发 `POST /api/store/v1/access-plans` 并丢弃响应与 `422` 错误，继续用伪造 `launchUri` 唤起桌面；且检索 `web-store/src/` 确认**没有任何页面轮询 `AccessReceipt` 真实宿主回执接口**。
2. **`sage://` 深链协议分裂**：
   - 权威协议（`Sage-2.0` [Sage-2.0@cc834664 | backend/store_v2_access.py:L386-L386] 与 `Sanbao` 入口 [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:L85-L89]）为 **`sage://store/access-plan?code=<plan_code>`**。
   - 但 `Sanbao` [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflow-detail-drawer.tsx:L84-L84] 仍遗留 **`sage://workflows/${item.slug}`** 回退拼接（该协议不在 `store-deeplink-intake.ts` 白名单内，点击必拒收），且 Soul 仓缺少 `sage-deeplink-uri-v1` 契约锁。
3. **`overallState` 状态机分叉 & `自动化` 桶非对称**：
   - `Sage-2.0` [Sage-2.0@cc834664 | backend/store_v2_access.py:L916-L928] 返回 5 态：`succeeded`、`partial_blocked`、`failed`、`pending`、`unknown`。
   - `Sanbao` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:L474-L482] 仅产出 `succeeded`、`partial_blocked`、`failed`（`else { overallState = 'unknown' }` 为死分支），**永不产生 `pending`**，且 `retainSafe=false` 回滚漏清理 KB/专家/连接器（`SANBAO-10`）。
   - `store_v2_access.py:L70-L77` `_SANBAO_BUCKET_MAP` 仅映射 4 桶（第 5 桶 `自动化` 靠 L287-288 的 `automation_slot` 或 `mounted_slugs` 旁路附加），需三仓显式对齐。
4. **`.sagepack` Ed25519 公钥钉扎断裂（严重跨仓安全漏洞）**：
   - `Sage-2.0` [Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L127-L147] 生产未注入签名私钥即运行时抛 `RuntimeError('SAGEPACK_SIGNING_KEY_UNCONFIGURED')`，开发/测试生成进程临时密钥；而 [Sage-2.0@cc834664 | docs/store-refactor/01-WAVE2-SUPPLY-ACTIVATION-AND-CLIENT-SYNC-SPEC.md:L209-L209] 明确承诺将官方公钥 `STORE_OFFICIAL_SAGEPACK_PUBLIC_KEY_PEM` 钉死在 `Sage-2.0` 与 `Sanbao` 常量中。
   - **实际 `Sanbao` 零钉扎**：[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-session-handlers.ts:L443-L465] 直接从**下载响应体本身**读取 `bundle.pinnedPublicKeyPem` 并传给 `importSagepack()` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L394-L397]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L843-L846]；若上游缺失该字段则退化为包内自签 `publicKeyPem` [Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/sagepack-bundle.ts:L160-L170]。**任何受控响应体均可自带攻击者公钥绕过验签。**
5. **`OFFICIAL_REVIEW_PUBLISH_REQUIRED` HTTP 状态码跨仓冲突（`403` vs `409`）**：
   - `Sage-Native-soul` [Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L638-L638]、[Sage-Native-soul@2442814d | docs/contracts/registries/sage-error-codes-v1.json:L53-L53] 与 `Sanbao` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L68-L68] 均约定 **`409`**。
   - `Sage-2.0` [Sage-2.0@cc834664 | backend/store_v2_access.py:L748-L753] 及测试 [Sage-2.0@cc834664 | backend/store_v2_wave2_admission_tests.py:L534-L534]、[Sage-2.0@cc834664 | backend/store_v2_wave2_admission_tests.py:L744-L744] 实际返回 **`403`**。
6. **AP/AR 27 个错误码未映射率实测 & 注册表缺卖家文案**：
   - 直接扫描 `Sage-Native-soul/docs/contracts/registries/sage-error-codes-v1.json` 含 `sage-access-plan-v1` / `sage-access-receipt-v1` 来源的 **27** 个错误码：全量 131 码均仅含 `('code', 'envelopes', 'http', 'sources', 'when')`，**零 `seller_copy_zh`/`seller_copy_en`**。
   - 核验 `Sanbao` 4 个主进程核心文件（排除注释）与 `product/` UI：均各仅命中 **13/27**（各有 **14/27 未映射**；主进程缺 `PLAN_DIGEST_MISMATCH`、`PLAN_ALREADY_FINALIZED`、`CLAIM_TICKET_EXPIRED`、`INVALID_CLAIM_TICKET`、`IDEMPOTENCY_CONFLICT`、`INCOMPLETE_RECEIPT_ITEMS`、`INVALID_RECEIPT_ITEM`、`PERMISSION_TIER_EXCEEDS_STORE_BOUNDARY`、`ACCOUNT_FORBIDDEN` 等，易退化为原始英文码或通用未知错误）。
7. **`_visit()` 跳过 `explicit_gap` 必选依赖**：
   - `Sage-2.0` [Sage-2.0@cc834664 | backend/store_v2_access.py:L197-L208] 在 `static_supply_state == 'explicit_gap'` 且未发布时静默跳过必选依赖，可能向 `Sanbao` 下发缺少必需依赖的 `AccessPlan`；而 `Sanbao` 若收到 `gap-*` 接口版本会以 `EXPLICIT_GAP_NOT_MOUNTABLE` 拒绝。
8. **53 位不可变专家 ID 对账（正向核验通过）**：
   - `Sage-Native-soul` `experts-53.v1.json` 定义 53 席（`MGT-001..003`, `AGT-001..050`）；`Sanbao` `apps/sage-shell/src` 引用 **53/53 完全一致（extra=0, missing=0）**；`Sage-2.0` `backend/` 引用 29 席（extra=0，其余 24 席未在后端 Python 直引，无非法 ID 漂移）。

---

## 5. 接缝四：`VOC → Shopify` 首链（`D-85`）与商业套餐 `purchase-2026-12` 开闸全链路推演

沿真实用户路径推演：**付费购买 `purchase-2026-12` → 激活 Store 工作流 → `Sanbao` 导入/运行 VOC → 输出 Shopify 草稿主题**，实测发现 **5 道物理阻断关口**：

| 环节 | 实测状态 | 跨仓物理阻断 |
| :--- | :--- | :--- |
| ① 商业目录与开关对齐 | **12 档价格/Credits 数值 100% 一致，但 Schema 与开关默认失配** | Soul [Sage-Native-soul@2442814d | docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.json:L25-L44] 的 `decoupled_switches` 设 `SAAS_SUBSCRIPTION_BILLING_ENABLED: true`（且含第 5 档 `enterprise` 线下定制与 `requires_active_business_plan` 布尔键）；`Sage-2.0` [Sage-2.0@cc834664 | backend/commerce/fixtures/billing_products_2026_12.json:L1-L40] 为扁平 12 行（缺 `enterprise` 与显式布尔键，`credits_quantity` 为字符串），且 [Sage-2.0@cc834664 | backend/settings.py:L197-L245]、[Sage-2.0@cc834664 | backend/settings.py:L313-L313] 默认 `BILLING_SALES_ENABLED=False`、`BILLING_RENEWAL_CHARGING_ENABLED=False`、`STORE_WORKFLOW_LIVE_CHARGE_ENABLED=False`（硬编码忽略 compose env!）、`BILLING_SEAT_PURCHASE_ENABLED=False`。 |
| ② 真实收款与 Webhook 入账 | **微信重放/0s 时钟偏移隐患** | 见 `STORE-06`、`STORE-13`、`STORE-14`；叠加 `origin/fix/credits-min-30` 未合入（`STORE-16`）。 |
| ③ Store 工作流准入激活 | **全部 8 条工作流仍停在 `preparing` / 实扣关闭** | `Sage-2.0` [Sage-2.0@cc834664 | backend/store_v2_registry.py:L244-L329] 统计 `static_supply_state`: `explicit_gap=6`、`preparing=7`、`runnable=4`；[Sage-2.0@cc834664 | backend/store_runs.py:L87-L94] 明确提示真实评论分析/图片审核服务未接通，且内部评审台 `OfficialReviewDesk.tsx` 存在 `catch {}` 伪成功（`STORE-03`）。 |
| ④ 跨端 `AccessPlan` 挂载与回执 | **假签发 + `.sagepack` 缺私钥与公钥钉扎** | 见 §4 第 1、4、5、7 条：用户无法从 Store 真实拿到经过三权五门 + 钉扎 Ed25519 签名的首链包体。 |
| ⑤ `VOC → Shopify` 草稿输出 | **两端能力各自孤立，缺运行交付物直通接线** | `Sage-2.0` 仅通过 [Sage-2.0@cc834664 | backend/store_runs.py:L27-L32] 的 `user-sentiment-analysis` 等提供分析输出（无 Shopify 草稿写入接口，且 `L2-L4` 外写按宪法关闭）；`Sanbao` 虽已实现 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/storefront-service-bridge.ts:L236-L284] 的 `publishStorefrontDraft`（强保护 `theme.role === 'unpublished'` 与人工签认），但尚缺与 Store `VOC` 真实运行交付物之间的跨仓结构化输入契约与自动化接力。 |

---

## 6. 反向补锁清单：灵魂仓 `docs/contracts/` 漏锁的高危运行时协议

经全目录检索 `Sage-Native-soul/docs/contracts/`，以下 **6 项**已投入生产运行或跨仓强耦合的协议**完全未被契约锁覆盖**（命中均为 `[]` 或缺字段），建议在 `Epoch 1.4` 补锁：

| 拟新增契约 / 字段 | 归属路径（建议） | 解决的跨仓失配 |
| :--- | :--- | :--- |
| **`sage-deeplink-uri-v1`** | `docs/contracts/schemas/sage-deeplink-uri-v1.schema.json` | 锁定 `sage://store/access-plan?code=` 白名单与查询参数正则，淘汰遗留 `sage://workflows/<slug>`（§4.2）。 |
| **`sage-desktop-update-feed-v1`** | `docs/contracts/schemas/sage-desktop-update-feed-v1.schema.json` | 统一 `latest-mac.json` 的 `.zip` 与 `.dmg` 双制品字段（`dmg_url`/`dmg_sha256`/`dmg_size_mb`），避免 `download.html` 隐藏校验和（§2.2）。 |
| **`sage-ingress-routing-contract-v1`** | `docs/contracts/schemas/sage-ingress-routing-contract-v1.schema.json` | 统一 `sagegogo.com` / `store.sagegogo.com` 对 `/api/desktop/*`、`/mcp/v1`（含尾斜杠）、`/.well-known/*`、`OPTIONS` CORS、`Authorization` 透传、`/releases` 缓存头与日志脱敏语义（§3.4）。 |
| **`sage-artifact-bundle-v1`** | `docs/contracts/schemas/sage-artifact-bundle-v1.schema.json` | 机器化 `sage.sagepack.v1` 结构、Ed25519 官方公钥钉扎与密钥轮换机制，并明确与 `AccessPlan` `hmac-sha256` 的双层分工（§2.1、§4.4）。 |
| **`registries/sage-egress-allowlist-v1`** | `docs/contracts/registries/sage-egress-allowlist-v1.json` | 统一出站允许域名（`auth.sagegogo.com`、支付/短信/LLM 端点）与客户动态 `revocation_endpoint` 策略边界（§3.4）。 |
| **`seller_copy_zh` / `seller_copy_en`** | 扩充 `docs/contracts/registries/sage-error-codes-v1.json` | 为全量 131 码补齐卖家安全展示标题/引导语，结束 `Sage-2.0` 与 `Sanbao` 各写硬编码提示语与 14/27 AP/AR 漏映射现状（§4.6）。 |

---

## 7. 跨仓协同与锁步联调作战表（`XREPO-01..XREPO-14`）与分批总编排表

### 7.1 `XREPO-01..XREPO-14`（分级 `C0` 阻断 / `C1` 高危接缝 / `C2` 对齐加固）

| ID | 级别 | 接缝域 | 问题现象 | `Sage-Native-soul` 分工 | `Sage-2.0` 分工 | `Sanbao` 分工 | 执行顺序 | 联合验收判据 |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `XREPO-01` | `C0` | `contract_pin` | Track-2 升版将使 `049ea001` 锁失效，且 `[schema-only]` 无法拦截线协议错配 | 合入 `SOUL-16..22` 及 §6 新契约，升 `Epoch 1.4` 重签 `contracts-pin.json` | 更新 `contracts-pin.json` 与 `desktop_contract_tests.py` 新锚点，补充真实 HTTP 字段对撞测试 | 更新 `contracts-pin.json` 与 `contracts-pin-integrity.spec.ts` 新锚点，CI 禁 `skipIf` 静默跳过 | `Soul → (Store ‖ Sanbao)` | 三仓 `verify-pin` 同新 SHA-256 100% PASS |
| `XREPO-02` | `C0` | `contract_pin` | `8/8 VERIFIED-GA` 掩盖 `6/22` mock-keychain、`WP-D01-06` YAML 与 `STATIC-MOCK` | 修订 `README.md`/治理台账/路线图诚实标注实测水位（不再无条件引用 `passed=true`） | 如实记录 `web-store` 接线状态与 `STORE_WORKFLOW_LIVE_CHARGE_ENABLED` 实态，清零伪成功 | 补齐 `WP-D01-06.md` YAML `signoff_mode: verified-written` 并拆分 `artifactValid` 与 `releaseVerified` | `Sanbao ‖ Store → Soul` | 治理台账与双端实测证据 100% 一致 |
| `XREPO-03` | `C0` | `auth_nginx_egress` | `D-69` 手机单轨首登 `desktop_auth.py` 读 `phone_verified` 且缺 `+`，导致 Logto 手机用户 403 | 将 `sage-identity-provisioning-v1.schema.json` 改为标准 `phone_number_verified` 与 E.164 `+` 约定 | 修复 `desktop_auth.py:360` 读 `phone_number_verified` 并对齐 `oidc_rp.py:422-423` 自动补 `+` | 对齐 `oidc-adapter.ts` 与夹具校验，覆盖仅验证手机号的 Logto token | `Soul → Store → Sanbao` | 手机单轨（无 `+` / 有 `+`）首登均返回 200 |
| `XREPO-04` | `C0` | `deeplink_accessplan` | `.sagepack` 缺生产私钥与客户端公钥钉扎，响应体可自带攻击者 `pinnedPublicKeyPem` | 新增 `sage-artifact-bundle-v1` 锁定 Ed25519 公钥钉扎与双层签名分工 | 生产注入 `SAGE_STORE_SAGEPACK_PRIVATE_KEY_FILE` 并发布固定官方公钥与轮换说明 | 移除从响应体读取 `bundle.pinnedPublicKeyPem`，改为内置受控钉扎公钥，缺失/不匹配一律拒装 | `Soul → (Store ‖ Sanbao)` | 篡改公钥/自签包被 `Sanbao` 100% 拦截 |
| `XREPO-05` | `C0` | `deeplink_accessplan` | `AccessPlanView` 伪签发零轮询、`_visit()` 跳必选缺口、`Sanbao` 缺 `pending`/全回滚 | 在 `sage-access-plan-v1`/`sage-access-receipt-v1` 固化无对称密钥客户端验真与错误语义 | 接通真实 `POST /access-plans`、新增 `AccessReceipt` 状态轮询，修复 `_visit()` 跳过 `explicit_gap` | 补齐 `pending` 状态回传与全资源回滚，真实调用回执上报接口并向用户展示终态 | `Soul → (Store ‖ Sanbao)` | 端到端签发→唤起→挂载→回执轮询全绿 |
| `XREPO-06` | `C0` | `voc_shopify_billing` | `VOC → Shopify` 首链与 `purchase-2026-12` 无法物理闭环开售 | 明确 `enterprise` 线下档与 Store 12 档映射、校准 `decoupled_switches` 启用前置门 | 打通 `STORE_WORKFLOW_LIVE_CHARGE_ENABLED` env 读取，走三权五门激活首链工作流，开放 `VOC` 结构化输出 | 将 `storefront-service-bridge.ts` 接入 Store `VOC` 真实交付物，保持草稿主题 + 人工签认门禁 | `Soul → Store → Sanbao` | 沙箱支付→首链 VOC→Shopify 未发布草稿全通 |
| `XREPO-07` | `C1` | `release_autoupdate` | `write-update-manifest.mjs` 漏 `dmg_*` 致下载页隐藏校验和，算法文案失实，`/releases` 缺 `no-cache` | 新增 `sage-desktop-update-feed-v1` 统一 `.zip` 与 `.dmg` 双制品字段 | 更正 `desktop-release.json` `Ed25519`→`HMAC-SHA256`，Nginx `/releases` 显式加 `Cache-Control: no-cache` | `write-update-manifest.mjs` 输出 `dmg_sha256`/`dmg_size_mb`/`dmg_url`；`auto-updater.ts` 支持 301/302 | `Soul → (Store ‖ Sanbao)` | 模拟 `0.3.1` 升级：下载页保留校验和且自更新通 |
| `XREPO-08` | `C1` | `auth_nginx_egress` | `OperatingScope` 六维元组三仓非同构，消费端读不存在的 `account_label` | 裁决唯一六维定义并补 `schema_version` 与通道全集 | 对齐 `store_operating_scope.py` 与 `scope-validator.ts` | 将 `Record<string, unknown>` 升级为强类型校验，移除 `account_label` 幽灵字段 | `Soul → (Store ‖ Sanbao)` | 同一六维载荷在三仓校验结果 100% 一致 |
| `XREPO-09` | `C1` | `auth_nginx_egress` | `store.sagegogo.com` 4 路径 `301` 误跳 `/.well-known/*`、缺 CORS `OPTIONS` 与 egress 白名单契约 | 新增 `sage-ingress-routing-contract-v1` 与 `registries/sage-egress-allowlist-v1` | 统一双 Nginx 拓扑对 `/mcp/v1/`、`/.well-known/*`、`OPTIONS`、日志脱敏与 egress 策略 | 冻结并测试全量出站 URL 清单（`/api/desktop/*`、`/mcp/v1`、`/.well-known/*`） | `Soul → Store → Sanbao` | `store.sagegogo.com` MCP 握手与预检 200 |
| `XREPO-10` | `C1` | `auth_nginx_egress` | `D-70` 缺 `Tenant` 模型与 `personal` 硬锁；`D-72` 吊销 vs 24h 离线主权边界未收敛 | 固化 `D-71` 截止 `2027-03-21` 及服务端吊销 vs 离线主权边界契约 | 落地 `Tenant`/`TenantMembership`/`OrgUnit` 最小三表并明确企业治理权限语义 | 解除 `desktop-governance-client.ts` `personal` 硬锁；重连吊销后清理挂起队列与 Credits 缓存 | `Soul → Store → Sanbao` | 多账户/企业主体切换与吊销即断实测通过 |
| `XREPO-11` | `C1` | `deeplink_accessplan` | `sage://workflows/<slug>` 遗留拼接；`OFFICIAL_REVIEW_PUBLISH_REQUIRED` `403` vs `409` | 新增 `sage-deeplink-uri-v1`；明确 `OFFICIAL_REVIEW_PUBLISH_REQUIRED` 权威码为 `409` | 将 `store_v2_access.py:751` 及 admission 单测的 `403` 统一改为 `409` | 删除 `workflow-detail-drawer.tsx:84` 旧协议回退拼接，修复冷启动深链 FIFO 排空 | `Soul → (Store ‖ Sanbao)` | 深链与 409 拒绝码在三仓完全对齐 |
| `XREPO-12` | `C1` | `deeplink_accessplan` | `AP/AR` 27 错误码中 `Sanbao` 代码与 UI 各漏 14 码；注册表缺卖家文案 | 在 `sage-error-codes-v1.json` 补齐 `seller_copy_zh` / `seller_copy_en` / `user_guidance` | 在 `web-store` 与序列化层消费注册表文案 | 补齐 14/27 缺失 AP/AR 错误码映射，消费注册表安全文案 | `Soul → (Store ‖ Sanbao)` | 27/27 AP/AR 错误码均有结构化卖家中文提示 |
| `XREPO-13` | `C2` | `deeplink_accessplan` | `overallState` 状态机与 `自动化` 桶非对称；`D04-05` 前 17 规则缺 `severity` | 固化 5 态转移表，补齐 `D04-05` #1–#17 `severity` 字段 | 同步前端 `sanitization.ts` 24 规则与 `automation_slot` 显式语义 | 删除 `overallState` 死分支，按 `severity` 执行硬阻断 vs UI 告警分级 | `Soul → (Store ‖ Sanbao)` | 三仓 `D04-05` 分级与回执 5 态 100% 一致 |
| `XREPO-14` | `C2` | `contract_pin` | PG16 门禁、`GATE-ADM-7D` 准入接缝与 `i18n.english-pack` 解封策略未协同 | 统一 `GATE-ADM-7D` 字段与 `106` vs `119` 路由统计口径 | 将 PG16 并发测试纳入发布门禁并修复 `index-en.html` 英文损坏 | `DEV-00` 签认后推进 `GATE-ADM-7D`，协同定义英文包解封门槛 | `Soul → (Store ‖ Sanbao)` | 双栈并发与双语准入标准达成共识 |

### 7.2 《三仓分批执行总编排表（Batch 1 → Batch 4）》

| 批次 | 并行策略 | 执行内容与引用 ID | 准出闸门 |
| :--- | :--- | :--- | :--- |
| **Batch 1**<br>三仓零耦合并行 | 三仓完全并行，零跨仓等待 | • **`Sage-Native-soul` Track-1**：`SOUL-01..SOUL-15`（修复 `2026-12-26` 误报炸弹、`realpathSync`、Pages 漏 `knowledge`、`86/87`、破损表、`2026-03-31` 笔误）<br>• **`Sage-2.0` 单仓**：`STORE-01..STORE-24`（清零 `STATIC-MOCK`、修 `ttl_days`/`POST`/404、修 `settings.py` 硬编码与微信 500、移除明文密钥、修 `index-en.html`、`download.html` 算法文案、Nginx 日志脱敏与 `no-cache`）<br>• **`Sanbao` 单仓**：`SANBAO-01..SANBAO-22`（保 Keychain 密文、补 `(issuer, subject)` 归属、解 20/71 技能策略自锁、修 `oidc-adapter` `exp`、`auto-updater` 3 项缺陷、深链 FIFO、清 46+ 工程术语） | 三仓各自单仓门禁全绿，且 `contracts-pin.json` 哈希零变动 |
| **Batch 2**<br>灵魂仓先手升契约 | 仅 `Sage-Native-soul` 先手提交 | • 执行 `SOUL-16..SOUL-22` 及 §6 新增 6 份协议契约（`sage-deeplink-uri-v1`、`sage-desktop-update-feed-v1`、`sage-ingress-routing-contract-v1`、`sage-artifact-bundle-v1`、`sage-egress-allowlist-v1`、`seller_copy_zh/en`），裁决 `XREPO-03/08/11/13` 唯一权威 Schema，**正式签发 `Epoch 1.4` 新 `SOUL_COMMIT_SHA` 与 `SOUL_PIN_SHA256`** | `check-contracts.mjs` 与 `contracts-pin.json` 全量 PASS，产出新锚点 |
| **Batch 3**<br>双产品锁步重钉与联调 | `Sage-2.0` 与 `Sanbao` 并行重钉后联合回归 | • 锁步推进 `XREPO-01..XREPO-14`：双仓重钉 `Epoch 1.4`、对齐 `phone_number_verified`、`OperatingScope`、`.sagepack` 官方公钥钉扎、`AccessPlan`/`AccessReceipt` 真回执、`409` 状态码、27/27 AP/AR 错误文案、`Tenant` 最小模型、`dmg_*` 清单字段与 `VOC → Shopify` 首链接线 | 跨端联合 E2E（真实 Django + PG16 + 真实 `Sage.app`）全绿 |
| **Batch 4**<br>上线前真钱真机人工演练 | 人工 + 真 Mac + 生产预发布环境 | 1. **真实 Keychain 无 mock 演练**：关闭 `--use-mock-keychain` 实测首次授权、点击「拒绝」不误毁 `session-vault.sealed.v1`。<br>2. **真实 PSP Webhook 时钟偏移与重放演练**：支付宝/微信实付回调模拟 ±10s 偏移与微差 `paid_at` 重复通知，核验零 500 零 `sandbox-*` 前缀。<br>3. **真实多账号切换与吊销演练**：同机 A→B 切换验证无 `store-signups` 串漏、云端吊销令牌后验证即时 `401` 与离线主权提示及 Credits 缓存失效。<br>4. **真实 `store.sagegogo.com` Nginx MCP 握手演练**：实测 `OPTIONS` 预检、`/.well-known/*`、`/mcp/v1` 及 `/mcp/v1/`、`Authorization` 透传与访问日志脱敏。<br>5. **真实 `sage://` 冷启动唤起演练**：退出 `Sage.app` 后点击 `sage://store/access-plan?code=`，验证冷启动直达配对抽屉、Ed25519 钉扎验签与 `AccessReceipt` 回传刷新。 | 5 项演练全部书面签认（`verified-written`）后方可开闸 |
