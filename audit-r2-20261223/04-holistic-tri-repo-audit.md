# Sage 三仓全景接缝深度审计报告（R2 · Wave 2 终版 · 2026-12-23）

> **STRICT 4-BUCKET MECE 物理隔离声明**：本报告为 Wave 2 跨仓全景接缝审计终版，严格仅审计需要 **`>=2` 仓协同修改、裁决或锁步联调** 的跨仓契约锁、线协议接缝、安全信任链、商业闭环与发版编排（`XREPO-01..XREPO-18`）。各单仓内部缺陷严格保留在三份 Wave 1 报告中，本报告**绝不重复抄录单仓问题清单**：
> - **`Sage-Native-soul`** 单仓报告：[01-repo-soul-audit.md](./01-repo-soul-audit.md)（`S-M1..S-M8`，`SOUL-01..SOUL-30`：Track-1 × 19 + Track-2 × 11）
> - **`Sage-2.0`** 单仓报告：[02-repo-sage-2.0-audit.md](./02-repo-sage-2.0-audit.md)（`W-M1..W-M11`，`STORE-01..STORE-42`：P0 × 11 / P1 × 22 / P2 × 9）
> - **`Sanbao`** 单仓报告：[03-repo-sanbao-audit.md](./03-repo-sanbao-audit.md)（`D-M1..D-M12`，`SANBAO-01..SANBAO-46`：P0 × 10 / P1 × 18 / P2 × 18）
>
> **三仓只读快照与契约锁基线（100% 实盘核验）**：
> - **`Sage-Native-soul@2442814d`**（完整 SHA：`2442814d557ea779995cb78580d62234d71e4603`，远端 `https://github.com/zjgulai/Sage-Native-soul.git`，Tag `v0.3.0`，`Contract Epoch 1.3`）
> - **`Sage-2.0@cc834664`**（完整 SHA：`cc834664217a1213f321b779b1667f783db3b1b4`，远端 `https://github.com/zjgulai/Sage-2.0.git`，Tag `v0.3.0`，`pinned_soul = 049ea001141b409ede03a11242c32ca57ab09bc6`）
> - **`Sanbao@d634ccfd`**（完整 SHA：`d634ccfde7cdfa5a132ea54b35274d8a20d7a91a`，远端 `https://github.com/zjgulai/Sanbao.git`，Tag `v0.3.0`，`pinned_soul = 049ea001141b409ede03a11242c32ca57ab09bc6`）
> - **共同契约锁指纹**：`soul_pin_sha256 = 71f2bad97411e2b581f97076f45f273c3c78aa4d4b71697354975ad5d8a85567`（`36/36` 受锁文件逐字节重算 PASS：`ok=36, bad=0, missing=0`）

---

## 0. 执行摘要、六大跨仓接缝模块评级与全景拓扑

### 0.1 三仓全景接缝健康度速览（`H-S1` .. `H-S6`）

| 接缝模块 | 接缝名称 | 参与仓库 | 运行时真态评级 | 严重问题 (`C0/C1/C2`) | 核心阻断一句话裁定 |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`H-S1`** | 契约锁机制、消费测试深度与 `8/8 VERIFIED-GA` 宣称水位总校准 | 三仓 | `HALF-WIRED` | `C0×2, C2×1` | 静态 SHA-256 `36/36` 全绿，但 `[schema-only]` 与 `skipIf` 放过真实线协议错配；`VERIFIED-GA` 掩盖 `6/22` mock-keychain、`WP-D01-06` YAML 未签认与 `STATIC-MOCK` 页面。 |
| **`H-S2`** | 官网下载分发 `/releases/` ↔ `Sanbao` 安装信任链与自动更新闭环 | Store ↔ Sanbao | `HALF-WIRED` | `C1×1` | 官网误标 `AccessPlan` 为 `Ed25519`（实为 `hmac-sha256`）；`write-update-manifest.mjs` 漏写 `dmg_*` 致下载页在 `0.3.1` 自动隐藏校验和；Nginx `/releases` 302 缺 `no-cache` 且客户端拒收重定向。 |
| **`H-S3`** | 跨端 OIDC、`D-69` 建档/注销、`D-70` 租户切换、三轨鉴权 ↔ Nginx/egress | 三仓 | `HALF-WIRED` | `C0×2, C1×4` | `D-69` `phone_verified` 导致纯手机桌面用户必 403；注销 `_erase_account()` 漏吊销 JWT 叠加 `D-69` 静默建档会**复活幽灵新账号**；`OperatingScope` 三仓非同构；`store.sagegogo.com` 301 误跳 `/.well-known/*`。 |
| **`H-S4`** | Store 发现/试用 ↔ `sage://` 深链 ↔ `AccessPlan`/`.sagepack` ↔ 挂载 ↔ `AccessReceipt` | 三仓 | `HALF-WIRED` | `C0×2, C1×3, C2×1` | `.sagepack` 零官方公钥钉扎（直接采信响应体 `pinnedPublicKeyPem`）；`AccessPlanView` 伪签发 422 且离线信封去 `seat_id` 重签致哈希失配；`host_signature` 未验签；`403` vs `409`；14/27 错误码未映射。 |
| **`H-S5`** | `VOC → Shopify` 首链（`D-85`）、53 专家/94 技能/4 核算器与商业套餐开闸全链路 | 三仓 | `EXPLICIT-GATED` | `C0×1, C1×1` | 5 道物理关口阻断真实首链收款到草稿输出；`McpDeveloperDocsPanel` 展示的 **11/11 MCP 工具名全属虚构（与真实 `store_mcp.py` 0/11 重合）**，而 `Sanbao` 已消费真实工具名。 |
| **`H-S6`** | 反向架构校准：灵魂仓 `docs/contracts/` 漏锁的 8 项高危运行时协议与减负路线 | 三仓 | `SPEC-CONTRACT` | 统筹驱动 `Epoch 1.4` | 宪法仓对 `deeplink`、`update-feed`、`ingress`、`.sagepack` 公钥环、`egress`、MCP 工具集、注销吊销序、错误码卖家文案 **8 项高危运行态契约完全漏锁**。 |

### 0.2 `XREPO-01..XREPO-18` 数量统计矩阵

| 维度 | 分布明细 |
| :--- | :--- |
| **按严重度** | **`C0`（上线/安全阻断）= 7** · **`C1`（高危接缝错配）= 9** · **`C2`（对齐加固与治理）= 2** · **合计 = 18 项** |
| **按接缝域 (`seam`)** | `contract_pin` = 3 · `release_autoupdate` = 1 · `auth_nginx_egress` = 6 · `deeplink_accessplan` = 6 · `voc_shopify_billing` = 2 |
| **跨仓协同约束** | 18/18 项 `per_repo_work` 均包含 **`>=2` 个非空仓库**（零单仓伪装项） |
| **相对 R2 初版增量** | 完整保留并升级 `XREPO-01..XREPO-14`（14 项）+ 新增本轮 Wave 1 实证暴露的 4 项跨仓接缝 `XREPO-15..XREPO-18`（含 `C0` 幽灵账户复活漏洞与 `11/11` MCP 工具名虚构漂移） |

### 0.3 三仓跨端物理接缝全景架构图

```mermaid
flowchart LR
    subgraph Soul["Sage-Native-soul@2442814d (Epoch 1.3)"]
        S1["CONSTITUTION / 8-Gate / GA 8-Item"]
        S2["docs/contracts/ 36 SHA-256 Locks"]
        S3["Registries: 131 codes / purchase-2026-12 / 53 experts"]
        S4["H-S6 Gap: 8 Unlocked Runtime Contracts"]
    end

    subgraph Store["Sage-2.0@cc834664 (Django + web-store + Nginx)"]
        W1["/releases/ & download*.html (Ed25519 vs HMAC)"]
        W2["Nginx + store.sagegogo.com + egress_proxy"]
        W3["OIDC RP / desktop_auth / account._erase_account"]
        W4["store_v2_access / wave2_bundles / store_mcp"]
        W5["web-store (AccessPlanView / McpDocsPanel / auth.js)"]
        W6["commerce / settings.py / store_v2_supply_admission"]
    end

    subgraph Sanbao["Sanbao@d634ccfd (Sage.app macOS arm64)"]
        D1["auto-updater.ts & write-update-manifest.mjs"]
        D2["oidc-adapter / offline-sovereignty / governance-client"]
        D3["store-deeplink-intake / access-plan-coordinator"]
        D4["sagepack-bundle.ts / item-mounters.ts"]
        D5["headless-workflow-executor (MCP real tools)"]
        D6["storefront-service-bridge (Shopify Draft)"]
    end

    S2 -. "36/36 SHA-256 static pin" .-> W4
    S2 -. "36/36 SHA-256 static pin" .-> D3
    W1 <-- "H-S2: dmg_* missing / 302 no-cache" --> D1
    W2 <-- "H-S3: /.well-known 301 / CORS / log leak" --> D2
    W3 <-- "H-S3: phone_verified 403 / erase->reprovision" --> D2
    W5 <-- "H-S4: fake AP / 0 receipt poll / 403 vs 409" --> D3
    W4 <-- "H-S4: .sagepack unpinned key / seat_id re-sign" --> D4
    W4 <-- "H-S5: MCP 0/11 docs vs real tool names" --> D5
    W6 <-- "H-S5: VOC deliverable -> Shopify Draft gap" --> D6
    S4 -. "Epoch 1.4 lock lead" .-> W4
    S4 -. "Epoch 1.4 lock lead" .-> D3
```

---

## 1. `H-S1` 三仓契约锁机制、消费测试深度与 `8/8 VERIFIED-GA` 宣称水位总校准

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - `Sage-Native-soul`：[Sage-Native-soul@2442814d | README.md:L98-L104]、[Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L270-L296]、[Sage-Native-soul@2442814d | docs/contracts/contracts-pin.json:L1-L40]、[Sage-Native-soul@2442814d | scripts/check-evidence-sync.mjs:L65-L75]、[Sage-Native-soul@2442814d | scripts/check-draft-isolation.mjs:L120-L122]。
  - `Sage-2.0`：[Sage-2.0@cc834664 | contracts-pin.json:L1-L8]、[Sage-2.0@cc834664 | backend/desktop_contract_tests.py:L308-L320]、[Sage-2.0@cc834664 | backend/desktop_contract_tests.py:L807-L822]、[Sage-2.0@cc834664 | scripts/gate.sh:L35-L35]。
  - `Sanbao`：[Sanbao@d634ccfd | contracts-pin.json:L1-L15]、[Sanbao@d634ccfd | apps/sage-shell/test/contracts-pin-integrity.spec.ts:L112-L130]、[Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L46-L47]、[Sanbao@d634ccfd | scripts/acceptance/root-ownership-matrix.mjs:L744-L745]、[Sanbao@d634ccfd | docs/evidence/2026-12-23-signed-0-3-0-root-ownership-matrix.json:L503-L523]、[Sanbao@d634ccfd | docs/evidence/dev-00/WP-D01-06.md:L1-L31]。
- **成熟度评级**：**`HALF-WIRED`**。三仓的静态哈希锁工艺本身极其严谨（`36/36` 逐字节一致），但**消费端测试仅停留在静态夹具层**，且**顶层 GA 封典口径显著超前于双产品源码与证据实态**。

#### 方向一：面向用户功能（跨端物理链路、协议咬合与安全审查）

1. **`contracts-pin.json` 36/36 SHA-256 实盘咬合度（正向核验通过）**：
   - 经对三仓磁盘文件逐条比对 `contracts` 字典（`file -> sha256`）：`soul == store == sanbao` 全量为 **`True`**（`count = 36`）；`Sage-Native-soul` 盘面 36 个受锁文件重算结果为 **`ok=36, bad=0, missing=0`**；清单自身指纹 `soul_pin_sha256` 三仓均为 `71f2bad97411e2b581f97076f45f273c3c78aa4d4b71697354975ad5d8a85567`，`contract_epoch = "1.3"`，`soul_commit = 049ea001141b409ede03a11242c32ca57ab09bc6`。
   - `049ea001..2442814d` 期间未修改 `docs/contracts/` 任何字节，锁状态在物理层未发生漂移。
   - **但存在「顶层封装差异」陷阱**：`Soul` 的 `contracts-pin.json` 顶层字段为 `['pin_format', 'contract_epoch', 'compatibility_matrix_ref', 'generated_at', 'contracts']`（`pin_file_sha` = `71f2bad9...`），而 `Sage-2.0` 与 `Sanbao` 的消费侧 pin 文件增加了 `consumer` / `soul_repo` / `soul_commit` / `soul_pin_sha256` / `pin_state` / `updated_at`（文件自身 SHA 分别为 `b006fe32...`、`979bd1db...`），校验工具必须严格校对 `soul_pin_sha256` 与 `contracts[]` 子表而非误比整个 JSON 文件字节。
2. **消费端测试的「静态全绿 vs 运行态失明」断层**：
   - **`Sage-2.0` 侧 `[schema-only]` 盲区**：[Sage-2.0@cc834664 | backend/desktop_contract_tests.py:L311-L320] 对双层回放流与 `RG-01..07` 显式标注 `[schema-only]`（承认 Store 不承载 `BusinessMatter` 投影器）；[Sage-2.0@cc834664 | backend/desktop_contract_tests.py:L808-L822] 对 `sage-store-registration-access-v1`（80 例）同样标注 `[schema-only]`，仅验证 JSON 自身键值存在性而未击中任何真实 Django 视图或序列化器。
   - **`Sanbao` 侧 `skipIf` 静默跳过**：[Sanbao@d634ccfd | apps/sage-shell/test/contracts-pin-integrity.spec.ts:L112-L130] 仅对 `contracts-pin.json` 元数据与 36 条路径/正则格式做断言；涉及兄弟仓真源的跨仓对比在本地无兄弟仓路径时易跳过（仅 CI 强制）。
   - **直接后果**：全绿的契约单测完全没拦住 `web-store` 的 `ttl_days` vs `validity_days`（400）、`POST` vs `GET /api/store/device/account`（405）、`/deliverables/` vs `/downloads/`（404）、`AccessPlanView` 缺 `operating_scope` + 非法 `target_version`（422）、`D-69` `phone_verified` vs `phone_number_verified`（403）以及 `McpDeveloperDocsPanel` `11/11` 虚构工具名！
   - **锁步升版风险**：`Soul` Track-2 含 11 项修改契约哈希的任务（尤其 P0 `SOUL-16` `work-packages-138` 与 `D-62` 仅 9/18 重合），一旦合入即令 `049ea001` 锁失效，必须走 `Epoch 1.4` 三仓锁步重钉（`XREPO-01`）。
3. **「`8 / 8 VERIFIED-GA`」宣称水位 vs 双产品真实水位逐条对账表**：

| GA 宣称条目（`README.md:L98-L104` / 治理台账 §7.3） | 宪法宣称水位 | 双产品源码与证据实测真实水位 | 诚实度裁定 |
| :--- | :--- | :--- | :---: |
| ① 三仓 `36/36` 契约同锁 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L288-L288] | `VERIFIED-GA` | 静态 SHA-256 确实 `36/36` 一致；但 Soul `docs/contracts/` **漏锁 8 项高危运行时协议**（见 `H-S6`），且 `work-packages-138.v1.json` 与 `D-62` 仅 9/18 重合。 | **部分失真**（静态锁真，协议完备性假） |
| ② `0 oral-relayed` 且 DV 全闭环 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L270-L289] | `VERIFIED-GA` | 下游 [Sanbao@d634ccfd | docs/evidence/dev-00/WP-D01-06.md:L1-L31] YAML 头仍为 `status: proposed` 且缺 `signoff_mode: verified-written`；同时台账 L270/L289 的否定性 `"0 oral-relayed"` 引爆了 Soul 自身 `check-evidence-sync.mjs:L65-L75` 在 `2026-12-26` 的定时误报 `rc=1`。 | **形式未闭环**（且触发门禁自炸） |
| ③ `24/24 D04-05 v1.2` 与 clean-room 零泄漏 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L290-L290] | `VERIFIED-GA` | 仅针对静态正则子集；`Sage-2.0` 前端 `sanitization.ts` 仅 6/24 规则；`Sanbao` 卖家 UI 仍有 `Seatbelt`/`LaunchAgents`/`PKCE`/`HMAC`/`0600` 术语泄漏；Soul 自身前 17 规则缺 `severity`，且 `CTM` 滞留 `18/24` 快照。 | **名实不符** |
| ④/⑤ 双栈 SQLite/PG16 22/22 门禁 | `VERIFIED-GA` | `Sage-2.0` 日常 CI 仍仅跑 SQLite；PG16 行锁与触发器并发测试尚未纳入跨仓常规 CI 门禁（`XREPO-14`），且 `gate.sh` 仅纳入 `tests/` 46 脚本中的 13 个。 | **门禁偏窄** |
| ⑥ `KUCMBTLGS8` 双公证 + `root-ownership-matrix` [Sage-Native-soul@2442814d | README.md:L101-L102] | `passed=true` / `VERIFIED-GA` | 签名与 Apple 公证属实；**但矩阵 JSON 实测明确记录 `verified: 6 / partial: 16 / gap: 0`、`allCriteriaVerified: false`** [Sanbao@d634ccfd | docs/evidence/2026-12-23-signed-0-3-0-root-ownership-matrix.json:L503-L523]，脚本 L744-745 将 `passed` 绑定 `artifactValid` 且 L46-47 允许 `--use-mock-keychain` 跳过真实 Keychain 弹窗。 | **严重粉饰** |
| ⑦ `/releases/` 与官网下载页 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L294-L294] | `VERIFIED-GA` | `src/desktop-release.json:L7-L8` 误宣称 `AccessPlan Ed25519`；`write-update-manifest.mjs` 漏 `dmg_*`；`/releases` 302 缺 `no-cache`（见 `H-S2`）。 | **细节失实** |
| ⑧ 12 档 `purchase-2026-12` 与 Store V2 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L295-L295] | `VERIFIED-GA`（注记 `preparing`） | 虽诚实注记工作流 `preparing`，但**未披露** `web-store` 多核心页处于 `STATIC-MOCK`/`catch {}` 假成功态、`settings.py:L245` 硬编码 `False` 吞掉环境变量、`McpDeveloperDocsPanel` 11/11 工具名虚构（见 `H-S4`/`H-S5`）。 | **重大遗漏** |

4. **跨仓治理与门禁协同缺口（`PG16` / `GATE-ADM-7D` / `i18n` / `106 vs 119`）**：
   - `Sanbao` 的 [Sanbao@d634ccfd | apps/sage-shell/src/appservice/route-authority-matrix.json:L1-L20] 实有 `119` 条路由条目，但头部仍写 `106`；需在 Soul 契约中统一「路径常量数（106）vs 方法×路径权限条目数（119）」统计口径。
   - `GATE-ADM-7D`（`CapabilityFactRecord`）等待 `DEV-00` 签认后方可编码，`i18n.english-pack` 桌面锁定 `zh` 而官网存在 `index-en.html` 损坏（`STORE-08`），双语解封门槛尚未跨仓对齐（`XREPO-14`）。

#### 方向二：面向产品研究（跨产品体系用户体验、商业闭环与宪法校准审查）

1. **公信力最大风险在于「宪法级 GA 封典词」与「一线实测水位」脱节**：当外部投资人、企业安全合规官或内部工程师看到 README 写着 `8/8 VERIFIED-GA`、`passed=true`，点开代码却发现 `6/22` `mock-keychain`、前端伪造 `sk-sage-*` Key 和 `11/11` 虚构 MCP 工具名时，对整套高水平架构规范的信任度会被瞬间折价。
2. **「以真实 HTTP 集成契约测试替代 `[schema-only]`」是性价比最高的防回退投入**：建议在 Batch 3 中建立一个最小跨仓契约对撞套件（针对 `/api/desktop/*`、`/api/store/v1/access-plans`、`/mcp/v1`、`latest-mac.json`），将真实 Django 序列化输出喂给 `Sanbao` 的线协议解析器（`desktop-store-access-plan.ts`、`oidc-adapter.ts`）和 `web-store` 类型测试，直接根绝「两边单测全绿、合在一起必 400/403/405/422」。
3. **建立双层状态标签**：把所有对外/对内里程碑拆分为 **`artifact_verified`（二进制/公证/静态锁）** 与 **`e2e_verified`（无 mock 真机真钱端到端）** 两列，禁止用一个 `VERIFIED-GA` 混装两种完全不同级别的事实。

#### 模块关联问题锚点索引

- **`XREPO-01`**（`C0`, `contract_pin`）：Soul Track-2 升 `Epoch 1.4` 重锁与消费端从 `[schema-only]`/`skipIf` 升级为真实线协议对撞测试。
- **`XREPO-02`**（`C0`, `contract_pin`）：校准 `8/8 VERIFIED-GA` 宣称水位，如实拆分 `artifactValid` 与 `releaseVerified` 并收口 `WP-D01-06.md` YAML。
- **`XREPO-14`**（`C2`, `contract_pin`）：协同 `PG16` 并发门禁、`GATE-ADM-7D` 准入接缝、`106 vs 119` 路由口径与 `i18n.english-pack` 解封门槛。

---

## 2. `H-S2` 官网下载分发 `/releases/` ↔ `Sanbao` 安装信任链与 Squirrel.Mac 自动更新闭环

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - `Sage-2.0`：[Sage-2.0@cc834664 | src/desktop-release.json:L1-L10]、[Sage-2.0@cc834664 | src/pages/download.html:L48-L66]、[Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L225-L233]、[Sage-2.0@cc834664 | backend/desktop_auth.py:L65-L66]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L91-L96]、[Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L126-L148]。
  - `Sanbao`：[Sanbao@d634ccfd | packaging-sage/scripts/write-update-manifest.mjs:L35-L59]、[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L980-L994]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-store-access-plan.ts:L1-L13]、[Sanbao@d634ccfd | packaging-sage/product.json:L1-L27]、[Sanbao@d634ccfd | packaging-sage/entitlements.plist:L5-L10]、[Sanbao@d634ccfd | README.md:L133-L136]、[Sanbao@d634ccfd | README.md:L178-L180]。
- **成熟度评级**：**`HALF-WIRED`**。`v0.3.0` 首装 DMG 分发链路已经公证上线且 `Sanbao/README.md` 已同步真实地址，但**一旦发布 `0.3.1` 增量更新，多处跨仓失配将同时爆发**（隐藏校验和、更新器拒收 302、CDN 缓存陈旧清单）。

#### 方向一：面向用户功能（跨端物理链路、协议咬合与安全审查）

1. **验签算法跨仓宣传失真（`Ed25519` vs `hmac-sha256`）**：
   - `Sage-2.0` [Sage-2.0@cc834664 | src/desktop-release.json:L7-L8] 明确宣称「Store AccessPlan Ed25519 验签挂载 / Ed25519-verified Store AccessPlan mounting」，该文案直接渲染进 `download.html` 与 `download-en.html`。
   - 实盘核验：`Sage-2.0` 对 `AccessPlan` 实际使用 **`salted_hmac(..., algorithm='sha256')`**（对称 HMAC-SHA256）[Sage-2.0@cc834664 | backend/store_v2_access.py:L91-L96]；`Sanbao` 端因**零硬编码对称密钥**，实际上**无法离线密码学验签 `AccessPlan` 签名**，仅校验 canonical JSON 的 `payload_sha256` 摘要一致性 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-store-access-plan.ts:L1-L13]。真正采用 Ed25519 非对称签名的是波 2 `.sagepack` 资产包 [Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L126-L148]。
2. **`write-update-manifest.mjs` 缺 `dmg_*` 双制品字段，触发 `download.html` 静默隐藏 SHA-256 校验行**：
   - `Sanbao` 侧清单生成器 [Sanbao@d634ccfd | packaging-sage/scripts/write-update-manifest.mjs:L37-L58] 仅输出 Squirrel.Mac `.zip` 的 `currentRelease`、`releases[].updateTo.{version,pub_date,notes,name,url,sha256}`、`url`、`name`、`version`、`notes`、`pub_date`、`sha256`，**完全没有输出 `dmg_url`、`dmg_sha256`、`dmg_size_mb`**。
   - 而 `Sage-2.0` 下载页脚本 [Sage-2.0@cc834664 | src/pages/download.html:L49-L64] 在检测到服务端 `latest-mac.json` 版本高于静态页时：
     - 第 50 行读取 `data.dmg_size_mb || data.dmgSizeMb || data.size_mb || (data.dmg && data.dmg.size_mb)`，缺失时直接从 DOM 删除体积文案；
     - 第 57–63 行校验 `data.dmg_sha256`，正则不通过时**直接执行 `item.hidden = true` 隐藏整个 SHA-256 校验行**！
   - **爆点时序**：`0.3.0` 静态页刚好与清单同版所以暂时未触发；**发布 `0.3.1` 当天，所有到官网下载新版的卖家都将丢失 DMG 校验和与文件体积**。
3. **Nginx `/releases` 重定向/缓存头 vs `auto-updater.ts` 状态码假设失配**：
   - `Sage-2.0` 主站 Nginx [Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L227-L232] 对 `location = /releases` 返回 `302 /releases/latest-mac.json`，且 **未设置 `Cache-Control: no-cache`**（亦未给 `location /releases/` 中的 `latest-mac.json` 单独加 `no-cache`），CDN/反代可能长时间缓存旧清单导致用户卡死在旧版本；同时 `location = /releases/` 直接返回 `404`。
   - 对应的 `Sanbao` 侧 `auto-updater.ts` [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/auto-updater.ts:L980-L994] 硬要求 `200` 响应且未跟随 `301/302/307/308`（单仓详情见 `SANBAO-09`），若更新源指向 `/releases` 根路径将直接中断自动更新。
4. **桌面最低兼容版本与安装信任链边界**：
   - `Sage-2.0` 后端仍保留 `MIN_DESKTOP_VERSION = (0, 2, 11)` 与 `MIN_CONTRACT_EPOCH = (1, 1)`（单仓见 `STORE-24`），而当前公证发布版本已跃升至 `0.3.0` + `Epoch 1.3`，在未明文确认前存在老客户端继续接入新契约后端的兼容面扩大风险。
   - **正向核验记录**：直接核验 [Sanbao@d634ccfd | README.md:L133-L136] 与 [Sanbao@d634ccfd | README.md:L178-L180]，`v0.3.0` 的 `Sanbao/README.md` **已更新**公开下载页（`https://sagegogo.com/pages/download.html`）与自动更新源（`https://sagegogo.com/releases/latest-mac.json`），且 macOS `KUCMBTLGS8` Developer ID 签名与 Apple 公证回执 `8600009c-cb3c-4a49-b938-37301538155b` 实盘存在。另提示：`Sanbao` `entitlements.plist` 开启了 `allow-unsigned-executable-memory` 与 `disable-library-validation`（`SANBAO-38`），长期需在双端信任链文档中明确披露安全边界。

#### 方向二：面向产品研究（跨产品体系用户体验、商业闭环与宪法校准审查）

1. **「双制品清单分裂」是发版流水线经典暗雷**：macOS 桌面端同时需要 `.zip`（供 Squirrel.Mac 静默更新）和 `.dmg`（供浏览器首装/重装），但两个仓库分别围绕各自制品假设字段，缺少 `Soul` 级的 `sage-desktop-update-feed-v1` 契约来一次性锁死双制品 schema。
2. **「静默隐藏校验和」违背安全透明度原则**：当 `latest-mac.json` 缺少 `dmg_sha256` 时，对安全敏感的跨境团队用户而言，正确 UX 是显式提示「校验和同步中，请稍后刷新或联系支持」并禁止静默消失；且必须把 `AccessPlan`（`HMAC-SHA256` 服务端防篡改 + 客户端摘要核验）与 `.sagepack`（`Ed25519` 非对称官方签名）宣传文案彻底分清。

#### 模块关联问题锚点索引

- **`XREPO-07`**（`C1`, `release_autoupdate`）：统一 `latest-mac.json` 双制品 `dmg_*` 字段、修正 `Ed25519`→`HMAC-SHA256` 算法表述、补 `Cache-Control: no-cache` 并让 `auto-updater.ts` 安全跟随重定向。
- **`XREPO-18`**（`C1`, `auth_nginx_egress`）：联动确认 `MIN_DESKTOP_VERSION` / `MIN_CONTRACT_EPOCH` 兼容窗口与 `auth.js` `/store/*` 回跳修复。

---

## 3. `H-S3` 跨端 OIDC 身份、`D-69` 静默建档、`D-70` 个人/企业租户切换、三轨鉴权 ↔ Nginx 剥头与 `egress` 出站沙箱

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - `Sage-Native-soul`：[Sage-Native-soul@2442814d | docs/contracts/schemas/sage-identity-provisioning-v1.schema.json:L23-L36]、[Sage-Native-soul@2442814d | docs/contracts/schemas/sage-operating-scope-v1.schema.json:L1-L25]、[Sage-Native-soul@2442814d | docs/contracts/registries/sage-compatibility-matrix-v1.json:L32-L32]、[Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L423-L423]、[Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2442-L2442]。
  - `Sage-2.0`：[Sage-2.0@cc834664 | backend/desktop_auth.py:L345-L385]、[Sage-2.0@cc834664 | backend/oidc_rp.py:L416-L430]、[Sage-2.0@cc834664 | backend/account.py:L428-L475]、[Sage-2.0@cc834664 | backend/store_operating_scope.py:L16-L41]、[Sage-2.0@cc834664 | backend/desktop_governance/api.py:L93-L93]、[Sage-2.0@cc834664 | src/pages/auth.js:L5-L13]、[Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L93-L93]、[Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L188-L219]、[Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L132-L173]、[Sage-2.0@cc834664 | drafts/restricted-deploy/store-nginx.conf:L64-L82]、[Sage-2.0@cc834664 | drafts/restricted-deploy/store.sagegogo.com.conf:L26-L36]。
  - `Sanbao`：[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L204-L220]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L663-L676]、[Sanbao@d634ccfd | apps/sage-shell/src/main/authority/offline-sovereignty.ts:L15-L45]。
- **成熟度评级**：**`HALF-WIRED`**。本模块是三仓**安全与身份语义冲突最密集的深水区**，直接命中 **2 个 `C0` 阻断级跨仓漏洞**（`D-69` 手机首登必 403 + 注销漏吊销 JWT 叠加 `D-69` 复活幽灵新账户）和 **4 个 `C1` 结构性错配**。

#### 方向一：面向用户功能（跨端物理链路、协议咬合与安全审查）

1. **【`C0`】`D-69` 手机单轨首登 `403` 错配（非标准契约污染运行时）**：
   - `Sage-Native-soul` 契约 [Sage-Native-soul@2442814d | docs/contracts/schemas/sage-identity-provisioning-v1.schema.json:L24-L35] 在 `$defs.IdpClaims` 中强制要求非标准 OIDC 字段 **`phone_verified`**（`additionalProperties: false`），从源头锁死了错误字段名。
   - `Sage-2.0` 桌面端鉴权 [Sage-2.0@cc834664 | backend/desktop_auth.py:L359-L362] 盲从该非标准名执行 `payload.get('phone_verified') is True`，且**未对手机号补齐 E.164 `'+'` 前缀**。
   - 同仓 Web OIDC 回调 [Sage-2.0@cc834664 | backend/oidc_rp.py:L420-L423] 却正确读取标准 OIDC Core 声明 **`claims.get('phone_number_verified') is True`** 并显式补全 `if not verified_phone.startswith('+'): verified_phone = '+' + verified_phone`。
   - **跨端物理后果**：任何经由 Logto 手机号注册登录且仅携带标准 `phone_number_verified: true` 的桌面端新用户，在 `Sanbao` 首登调用 `/api/desktop/*` 时必在 `desktop_auth.py:L362` 触发 **HTTP `403 desktop-account-not-linked`**，导致纯手机卖家无法进入桌面云端能力。
2. **【`C0` · 本轮新暴露】注销 `_erase_account()` + `D-69` 静默建档 = 幽灵账户复活漏洞**：
   - `Sage-2.0` 注销主函数 [Sage-2.0@cc834664 | backend/account.py:L428-L471] 删除了 `ExternalIdentity`（L443）、`LoginIdentity`（L444）和 Web `AccountSession`（L458-L460），将旧 `user.is_active` 置 `False`（L464），**却完全未调用 `revoke_all_user_desktop_tokens(user, reason='account_deleted')`**。
   - 当用户已在 `Sanbao` 桌面端缓存有未过期 Bearer JWT（受 `token-vault-persistence.ts` 保护，且 `identity-session-manager.ts` 仅在明确拒收时清盘），在 Web 端完成「彻底注销账号」后，**只要桌面端在 JWT 有效期内发出任意 `/api/desktop/*` 请求**：
     1. `desktop_auth.py:L352` `_check_token_revocation()` 放行（因为吊销表中无记录！）；
     2. `desktop_auth.py:L355-L357` 查询 `ExternalIdentity` 抛出 `DoesNotExist`（因为刚被注销删除！）；
     3. `desktop_auth.py:L359-L378` **误判为「新用户首次登录」，携带原有效 `email_verified`/`phone_number_verified` 声明静默调用 `identity_link.resolve_or_link()`，瞬间为已注销用户创建出一个全新的幽灵账户**！
   - 该漏洞同时穿透了 `Sage-2.0`（`account.py` + `desktop_auth.py`）、`Sanbao`（本地 token/离线主权态残留）与 `Sage-Native-soul`（`D-69` 静默建档与 `D-72` 吊销契约缺少「注销删除与重新建档隔离墓碑」约定），直接违反 GDPR/PIPL 被遗忘权语义（`XREPO-15`）。
3. **【`C1`】`OperatingScope` 六维元组三仓非同构（Schema 正面对撞）**：
   - **Soul 权威 Schema** [Sage-Native-soul@2442814d | docs/contracts/schemas/sage-operating-scope-v1.schema.json:L6-L24]：`required: ["market", "channel", "site", "brand", "category", "sku_scope"]`，全部标量字符串，`additionalProperties: false`，无 `schema_version`，`channel` 含 `multi_channel` 但不含 `instagram`/`reddit`。
   - **Sage-2.0 后端实现** [Sage-2.0@cc834664 | backend/store_operating_scope.py:L16-L41]：`required: ("schema_version", "brand", "market", "channel", "product", "period", "campaign")`，多为集合/区间结构，`channel` 含 `instagram`/`reddit` 但无 `multi_channel`（且前端 `scope-validator.ts` 还漏掉 4 项后端校验，见 `STORE-10`）。
   - **Sanbao 消费端** [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L663-L676]：仅以无类型 `Readonly<Record<string, unknown>>` 接收，L674 甚至读取在 Soul 和 Sage-2.0 中**均不存在的幽灵字段 `operatingScope?.account_label`**。
4. **【`C1`】`store.sagegogo.com` Nginx 双拓扑分裂、`OPTIONS` 预检缺失与未脱敏日志**：
   - 经全仓核查，`Sanbao` 发往 `sagegogo.com` 的受鉴权调用收敛于 `/api/desktop/*`、`/mcp/v1` 与 `/.well-known/*`。`Sage-2.0` 主站 [Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L93-L93] 虽在 server 级剥离 `Authorization ''`，但已在 [Sage-2.0@cc834664 | drafts/restricted-deploy/docker-nginx.conf:L188-L219] 显式恢复 `location ^~ /api/desktop/` 与 `location = /mcp/v1` 的 `Authorization` 透传——**主站 `/api/desktop/*` 无剥头阻断**。
   - **真正断层在 `store.sagegogo.com` 入口**：旧宿主机反代 [Sage-2.0@cc834664 | drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L133-L172] 仅放行 `= /mcp/v1` 与 `/(oauth/(device|token)|install/market\.md)$`，其余一律 `301 https://sagegogo.com$request_uri`——导致 **`/.well-known/*`（OIDC/MCP 发现）与带尾斜杠 `/mcp/v1/` 被误跳 301，且无 `OPTIONS` CORS 预检**；而独立容器版 [Sage-2.0@cc834664 | drafts/restricted-deploy/store-nginx.conf:L64-L82] 却全局透传 `Authorization` 并放行 `/(api/|oauth/|mcp/)`，外加宿主机 [Sage-2.0@cc834664 | drafts/restricted-deploy/store.sagegogo.com.conf:L31-L31] 直接输出完整未脱敏查询串日志（`access_log` 未使用 `sage_no_query`）。同时出站 `egress_proxy.py` 白名单缺少 Soul 级权威登记（见 `H-S6`）。
5. **【`C1`】`D-70` 缺 `Tenant` 模型 ↔ 客户端硬锁 `personal`；`D-71` 笔误与 `D-72` 24h 离线主权边界**：
   - `Sage-2.0` 后端至今无 `Tenant` / `TenantMembership` / `OrgUnit` 模型（仍靠 `BillingAccount` + `Membership` + `X-Billing-Account`）；`Sanbao` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L205-L217] `resolveAccount()` 硬编码过滤 `account.kind === 'personal'`，阻塞所有团队/企业多主体场景。
   - `D-71` 过渡期截止日在 Soul 散文 [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2442-L2442] 错写为 `2026-03-31`，而机器契约 [Sage-Native-soul@2442814d | docs/contracts/registries/sage-compatibility-matrix-v1.json:L32-L32]、[Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L423-L423] 与 `Sage-2.0` 运行代码 [Sage-2.0@cc834664 | backend/desktop_governance/api.py:L93-L93] 均锁定 **`2027-03-21`**。
   - `D-72` 服务端在每次请求实时校验吊销（`desktop_auth.py:L352`），但 `Sanbao` [Sanbao@d634ccfd | apps/sage-shell/src/main/authority/offline-sovereignty.ts:L18-L37] 在断网时允许长达 **24 小时** 的内存离线主权会话；当云端已撤权或注销后客户端重连，目前缺少「清理挂起队列 + 失效 Credits 缓存（叠加 `SANBAO-13`）」的跨仓状态收敛协议。
   - 此外，`Sage-2.0` [Sage-2.0@cc834664 | src/pages/auth.js:L5-L13] `safeReturn()` 白名单阻断全部 `/store/*` 登录回跳，直接割裂了官网认证中心与 Store V2 的登录态无缝往返体验（`XREPO-18`）。

#### 方向二：面向产品研究（跨产品体系用户体验、商业闭环与宪法校准审查）

1. **「静默建档 + 无吊销注销」是跨境合规红线**：很多跨境电商卖家同时使用个人手机号和企业邮箱注册；一旦发生员工离职或企业要求彻底注销某测试账号，如果旧桌面端挂着一张未过期 token 在次日打开软件又悄悄「自动新生」出一个同名账号，不仅触发合规审计事故，还会污染归属与计费主体数据。
2. **「一套范围概念、三种数据结构」会拖垮跨端分析归因**：`OperatingScope` 原本是贯通桌面本地分析、企业控制面审计和 Store 选品匹配的核心语言，但如今三仓各自长出不同的字段名（`site/category/sku_scope` vs `product/period/campaign` vs `account_label`）。`Epoch 1.4` 必须明确唯一权威结构体并把「SKU 范围」与「时间窗口」作为正交维度一次性钉死。

#### 模块关联问题锚点索引

- **`XREPO-03`**（`C0`, `auth_nginx_egress`）：修复 `D-69` 手机单轨首登 `phone_verified` → 标准 `phone_number_verified` 与 E.164 `'+'` 归一化。
- **`XREPO-15`**（`C0`, `auth_nginx_egress`）：封堵注销 `_erase_account()` 漏调 `revoke_all_user_desktop_tokens()` 叠加 `D-69` 静默建档复活幽灵新账户漏洞。
- **`XREPO-08`**（`C1`, `auth_nginx_egress`）：统一 `OperatingScope` 六维元组三仓同构 Schema，移除 `account_label` 幽灵字段。
- **`XREPO-09`**（`C1`, `auth_nginx_egress`）：统一 `store.sagegogo.com` 双 Nginx 拓扑（`/.well-known/*`、`/mcp/v1/`、`OPTIONS` CORS、脱敏日志）与 `egress` 白名单。
- **`XREPO-10`**（`C1`, `auth_nginx_egress`）：对齐 `D-70` `Tenant` 模型与解除 `personal` 硬锁、`D-71` `2027-03-21`、`D-72` 吊销 vs 24h 离线主权收敛协议。
- **`XREPO-18`**（`C1`, `auth_nginx_egress`）：联动对齐 `auth.js` `safeReturn()` `/store/*` 登录回跳、`MIN_DESKTOP_VERSION`/`MIN_CONTRACT_EPOCH` 兼容窗口与 `D-87.3`/Wave-4 开关命名。

---

## 4. `H-S4` Store 发现/沙盒试用 ↔ `sage://` 深链唤起 ↔ `AccessPlan` 下发 / `.sagepack` 验签 ↔ 五类挂载器 ↔ `AccessReceipt` 回写闭环

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - `Sage-Native-soul`：[Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L638-L638]、[Sage-Native-soul@2442814d | docs/contracts/registries/sage-error-codes-v1.json:L50-L58]。
  - `Sage-2.0`：[Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L138-L157]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L70-L96]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L195-L212]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L282-L294]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L349-L365]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L700-L715]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L745-L758]、[Sage-2.0@cc834664 | backend/store_v2_access.py:L915-L950]、[Sage-2.0@cc834664 | backend/store_v2_wave2_admission_tests.py:L534-L534]、[Sage-2.0@cc834664 | backend/store_v2_wave2_admission_tests.py:L744-L744]、[Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L126-L148]、[Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L213-L236]、[Sage-2.0@cc834664 | docs/store-refactor/01-WAVE2-SUPPLY-ACTIVATION-AND-CLIENT-SYNC-SPEC.md:L209-L209]。
  - `Sanbao`：[Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:L80-L95]、[Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflow-detail-drawer.tsx:L78-L90]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/desktop-store-access-plan.ts:L1-L55]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:L463-L488]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-session-handlers.ts:L436-L470]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L394-L397]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L843-L846]、[Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/sagepack-bundle.ts:L158-L175]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L68-L68]。
- **成熟度评级**：**`HALF-WIRED`**。这套「云端签发 → 深链唤起 → 桌面零信任挂载 → 异步回执」架构蓝图极为先进，但当前两端之间同时存在 **2 个 `C0` 阻断漏洞**（`.sagepack` 无公钥钉扎供应链攻击面 + Web 伪签发零回执）和 **4 处协议/状态机/错误码失配**。

#### 方向一：面向用户功能（跨端物理链路、协议咬合与安全审查）

1. **【`C0`】`.sagepack` Ed25519 官方公钥钉扎彻底断裂（供应链验签绕过）**：
   - `Sage-2.0` 文档 [Sage-2.0@cc834664 | docs/store-refactor/01-WAVE2-SUPPLY-ACTIVATION-AND-CLIENT-SYNC-SPEC.md:L209-L209] 承诺将官方公钥钉扎在双端常量中；后端 [Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L126-L148] 生产未注入私钥即在请求期抛 `RuntimeError('SAGEPACK_SIGNING_KEY_UNCONFIGURED')`，开发/测试生成进程级临时密钥；同时验证辅助函数 [Sage-2.0@cc834664 | backend/store_v2_wave2_bundles.py:L213-L233] 将 `pinned_public_key_pem` 设为可选默认 `None`。
   - **实际 `Sanbao` 零内置钉扎**：[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-session-handlers.ts:L437-L469] 直接从**下载响应体本身**提取 `bundle.pinnedPublicKeyPem` 并传给挂载器 [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L394-L397]、[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L843-L846]；一旦缺失该字段，[Sanbao@d634ccfd | apps/sage-shell/src/main/knowledge/sagepack-bundle.ts:L160-L172] 便退化为直接采信包体自带的 `bundle.publicKeyPem`！**攻击者只要控制响应体或中间人篡改，即可自备密钥对完成「合法验签」并植入恶意 KB/扩展包**（`XREPO-04`）。更缺少跨仓 `kid` 与密钥轮换窗口协议。
2. **【`C0`】Web `AccessPlanView` 伪签发（422）、零回执轮询与 `_visit()` 跳过必选缺口**：
   - `Sage-2.0` [Sage-2.0@cc834664 | web-store/src/components/governance/AccessPlanView.tsx:L138-L157] 先在前端合成伪短码 `AP-20261218-XXXX`，再调用 `POST /api/store/v1/access-plans`（缺必填 `operating_scope` 且多传非法键 `target_version`，必返 422），丢弃响应错误后继续以伪造 URI 唤起桌面；且 `web-store/src/` **没有任何页面轮询 `AccessReceipt` 回执端点**。
   - 后端依赖展开函数 `_visit()` [Sage-2.0@cc834664 | backend/store_v2_access.py:L197-L208] 在 `static_supply_state == 'explicit_gap'` 且未发布时静默跳过必选依赖，可能导致向 `Sanbao` 下发缺少必选前置组件的残缺计划（`XREPO-05`）。
3. **【`C1` · 本轮新暴露】`AccessPlan` 离线信封去 `seat_id` 重签致 `payload_sha256` 分叉 & `host_signature` 未验签**：
   - `Sage-2.0` 桌面端拉取接口 [Sage-2.0@cc834664 | backend/store_v2_access.py:L700-L715] 保留完整 `locked.payload_json`（含 wire-only `seat_id`）及对应 `locked.payload_sha256`。
   - 同文件 `_seller_safe_offline_envelope()` [Sage-2.0@cc834664 | backend/store_v2_access.py:L349-L365] 却在剥离 `seat_id` 后**重新调用 `sign_access_plan_payload(raw_payload)`**，产出与桌面拉取端**完全不同的 `seller_sha`（`payload_sha256`）和 `seller_sig`**！一旦用户或测试将 Web 导出的离线信封送入桌面端比对 `expected_payload_sha256`，必触发 `PLAN_SNAPSHOT_MISMATCH`。
   - 同时回执入库处 [Sage-2.0@cc834664 | backend/store_v2_access.py:L942-L942] 仅执行 `host_signature=host_signature.strip()` 原样存库，**完全未进行密码学验签**，且三仓缺少宿主实例公钥注册与验证契约（`XREPO-16`）。
4. **【`C1`】`sage://` 深链协议分裂与 `OFFICIAL_REVIEW_PUBLISH_REQUIRED` `403` vs `409` 冲突**：
   - 权威深链白名单（`Sanbao` [Sanbao@d634ccfd | apps/sage-shell/src/main/shell/store-deeplink-intake.ts:L82-L95]）严格只收 `sage://store/access-plan?code=<plan_code>`（且禁 `&` 多参数）；但 [Sanbao@d634ccfd | apps/sage-shell/src/product/app/desktop/extensions/workflow-detail-drawer.tsx:L84-L84] 仍遗留回退拼接 ``sage://workflows/${item.slug}``，点击必被解析器拒收。
   - 拒绝码 `OFFICIAL_REVIEW_PUBLISH_REQUIRED` 在 Soul 权威契约 [Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L638-L638]、[Sage-Native-soul@2442814d | docs/contracts/registries/sage-error-codes-v1.json:L53-L53] 及 `Sanbao` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L68-L68] 均锁定为 **`409`**，但 `Sage-2.0` 运行代码 [Sage-2.0@cc834664 | backend/store_v2_access.py:L748-L753] 及两条准入测试 [Sage-2.0@cc834664 | backend/store_v2_wave2_admission_tests.py:L534-L534]、[Sage-2.0@cc834664 | backend/store_v2_wave2_admission_tests.py:L744-L744] 却硬编码返回 **`403`**（`XREPO-11`）。
5. **【`C1`】`AP/AR` 27 个错误码未映射率实测 & 注册表零卖家文案**：
   - 扫描 `Sage-Native-soul/docs/contracts/registries/sage-error-codes-v1.json` 实得全量 **131** 码，全部仅含 5 键 `['code', 'envelopes', 'http', 'sources', 'when']`（**零 `seller_copy_zh` / `seller_copy_en`**）。
   - 其中源自 `sage-access-plan-v1` / `sage-access-receipt-v1` 的 **27** 个错误码中：`Sanbao` 主进程 4 个核心文件（`desktop-store-access-plan.ts`、`access-plan-coordinator.ts`、`access-plan-session-handlers.ts`、`cloud-commerce-client.ts`）仅命中 **`13/27`**（缺失 **`14/27`**，含 `PLAN_DIGEST_MISMATCH`、`PLAN_ALREADY_FINALIZED`、`CLAIM_TICKET_EXPIRED`、`INVALID_CLAIM_TICKET`、`IDEMPOTENCY_CONFLICT`、`INCOMPLETE_RECEIPT_ITEMS`、`INVALID_RECEIPT_ITEM`、`PERMISSION_TIER_EXCEEDS_STORE_BOUNDARY`、`ACCOUNT_FORBIDDEN` 等）；UI 抽屉与深链 Hook 2 文件更是命中 **`0/27`**（全部依赖通用错误文案兜底！）（`XREPO-12`）。
6. **【`C2`】`overallState` 5 态 vs 3 态分叉与第 5 桶「自动化」非对称映射**：
   - `Sage-2.0` [Sage-2.0@cc834664 | backend/store_v2_access.py:L916-L928] 产出 5 态（`succeeded` / `partial_blocked` / `failed` / `pending` / `unknown`）；`Sanbao` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:L463-L482] 仅能产出 3 态（`else { overallState = 'unknown' }` 为不可达死分支，**永不产出 `pending`**，且 `retainSafe=false` 回滚漏清理 KB/专家/连接器，见 `SANBAO-10`）。
   - `_SANBAO_BUCKET_MAP` [Sage-2.0@cc834664 | backend/store_v2_access.py:L70-L77] 仅静态映射 4 桶（`工作流`、`专家`、`知识中心`、`扩展`），第 5 桶 **`自动化`** 靠 L286-L288 的 `automation_slot` 或 `mounted_slugs` 旁路拼接，跨端语义未写入 Schema（`XREPO-13`）。

#### 方向二：面向产品研究（跨产品体系用户体验、商业闭环与宪法校准审查）

1. **「离线信封脱敏重签」反映了安全边界与 UX 展示的职责混淆**：`seat_id`（`AGT-*`）属于内部调度键，不应暴露在卖家 UI 文案上，但也不应该通过「篡改已签名的载荷再重签」来掩盖——这会摧毁端云 `payload_sha256` 唯一可验证摘要。正确架构是把 `wire_payload_sha256`（桌面验真唯一真源）与 `seller_display_summary`（UI 展示投影）物理分层。
2. **错误码「三仓各写各的提示语」直接制造 `D04-05` 泄漏与客服黑洞**：当 `Sanbao` 收到那 14 个未映射的 `AP/AR` 错误码时，用户既不知道是不是自己网络问题，也不知道该重新发起还是找管理员。把 `seller_copy_zh` / `seller_copy_en` 收敛回 Soul 的 `sage-error-codes-v1.json` 单一真源，能同时解决体验一致性和脱敏合规两个痛点。

#### 模块关联问题锚点索引

- **`XREPO-04`**（`C0`, `deeplink_accessplan`）：`.sagepack` 生产私钥注入 + `Sanbao` 移除响应体 `pinnedPublicKeyPem` 改为编译期官方公钥环与 `kid` 轮换协议。
- **`XREPO-05`**（`C0`, `deeplink_accessplan`）：接通 `AccessPlanView` 真签发与 `AccessReceipt` 轮询、修复 `_visit()` 跳 `explicit_gap`、补齐 `Sanbao` `pending` 与全资源回滚。
- **`XREPO-11`**（`C1`, `deeplink_accessplan`）：锁定 `sage://` 深链白名单并消除 `workflow-detail-drawer.tsx:L84` 遗留拼接；统一 `OFFICIAL_REVIEW_PUBLISH_REQUIRED` 为 `409`。
- **`XREPO-12`**（`C1`, `deeplink_accessplan`）：为 `sage-error-codes-v1.json` 补齐卖家文案，在 `Sanbao` 主进程与 UI 补齐 14/27 缺失 `AP/AR` 错误码映射。
- **`XREPO-13`**（`C2`, `deeplink_accessplan`）：对齐 `overallState` 5 态机、`自动化` 桶映射与 `D04-05` 规则 #1–#17 `severity` 分级。
- **`XREPO-16`**（`C1`, `deeplink_accessplan`）：消除离线信封去 `seat_id` 重签导致的 `payload_sha256` 分叉，明确 `host_signature` 验签与密钥注册契约。

---

## 5. `H-S5` `VOC → Shopify` 首链（`D-85`）、53 专家/94 技能/4 核算器与 `purchase-2026-12` 商业套餐开闸全链路

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - `Sage-Native-soul`：[Sage-Native-soul@2442814d | docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.json:L22-L46]、[Sage-Native-soul@2442814d | docs/contracts/catalogs/experts-53.v1.json:L1-L61]。
  - `Sage-2.0`：[Sage-2.0@cc834664 | backend/settings.py:L195-L250]、[Sage-2.0@cc834664 | backend/settings.py:L304-L316]、[Sage-2.0@cc834664 | backend/store_v2_supply_admission.py:L38-L70]、[Sage-2.0@cc834664 | backend/store_v2_registry.py:L235-L691]、[Sage-2.0@cc834664 | backend/store_runs.py:L25-L36]、[Sage-2.0@cc834664 | backend/store_runs.py:L84-L98]、[Sage-2.0@cc834664 | backend/commerce/fixtures/billing_products_2026_12.json:L1-L40]、[Sage-2.0@cc834664 | backend/store_mcp.py:L156-L220]、[Sage-2.0@cc834664 | web-store/src/lib/runtime-console-data.ts:L453-L543]、[Sage-2.0@cc834664 | install/market.md:L1-L135]。
  - `Sanbao`：[Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/storefront-service-bridge.ts:L236-L260]、[Sanbao@d634ccfd | apps/sage-shell/src/main/domain/headless-workflow-executor.ts:L793-L848]、[Sanbao@d634ccfd | apps/sage-shell/src/base/expert-tool-policy-core.ts:L25-L62]。
- **成熟度评级**：**`EXPLICIT-GATED`**。商业定价目录（`purchase-2026-12`）与核心资产 ID（53 席专家）咬合度极高，**但从「卖家付钱 → 激活首链 → MCP 调用 → `VOC → Shopify` 未发布草稿」存在 5 道物理关口以及 1 处重大跨仓 MCP 文档造假漂移**。

#### 方向一：面向用户功能（跨端物理链路、协议咬合与安全审查）

1. **【`C1` · 本轮新暴露】`McpDeveloperDocsPanel` 11/11 工具名全属虚构（0/11 重合）vs 真实 `store_mcp.py` / `install/market.md` / `Sanbao` 消费端**：
   - 经逐字符跨仓比对：
     - **`Sage-2.0` 真实后端** [Sage-2.0@cc834664 | backend/store_mcp.py:L156-L220]（全文件 491 行）暴露的 11 个真实 MCP 工具为：`sage_search`、`sage_describe`、`sage_upload`、`sage_quote`、`sage_run`、`sage_get_run`、`sage_accept`、`sage_appeal`、`sage_balance`、`sage_ad_diagnosis`、`sage_provide_input`（其中 `sage_provide_input` 为空桩，见 `STORE-42`）。
     - **`Sage-2.0` `install/market.md`**（135 行）与 **`Sanbao` 消费端** [Sanbao@d634ccfd | apps/sage-shell/src/main/domain/headless-workflow-executor.ts:L793-L848] 均正确使用上述真实工具名（`Sanbao` 实调 `sage_quote`、`sage_run`、`sage_get_run`）。
     - **但 `Sage-2.0` Store V2 开发者文档面板** [Sage-2.0@cc834664 | web-store/src/lib/runtime-console-data.ts:L454-L543]（`MCP_TOOLS_CATALOG`）渲染的 **11 个 `toolName` 全部为虚构名称**（`sage_search_capabilities`、`sage_describe_capability`、`sage_preview_synthetic_trial`、`sage_check_funding_and_quota`、`sage_upload_input_file`、`sage_estimate_sentiment_units`、`sage_create_fixed_quote`、`sage_start_isolated_run`、`sage_get_run_and_deliverables`、`sage_stop_run`、`sage_submit_72h_appeal`）——与真实后端 **重合度 `0 / 11`**！任何按网页文档接入的第三方 Agent / Claude / Cursor / 开发者都会在第一次 `tools/call` 时直接撞上 `TOOL_NOT_FOUND`（`XREPO-17`）。
2. **【`C0`】`VOC → Shopify` 首链与 `purchase-2026-12` 商业开闸 5 道物理阻断关口**：

| 关口 | 实测状态 | 跨仓物理阻断证据 |
| :--- | :--- | :--- |
| ① 商业目录与开关解耦 | **数值一致，Schema 与开关名/默认值失配** | Soul [Sage-Native-soul@2442814d | docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.json:L25-L44] 设 `SAAS_SUBSCRIPTION_BILLING_ENABLED: true` 且含 `enterprise` 定制档与 `requires_active_business_plan` 布尔键；`Sage-2.0` [Sage-2.0@cc834664 | backend/commerce/fixtures/billing_products_2026_12.json:L1-L40] 为扁平 12 行（缺 `enterprise`）；[Sage-2.0@cc834664 | backend/settings.py:L197-L245]、[Sage-2.0@cc834664 | backend/settings.py:L304-L313] 默认硬关 `BILLING_SALES_ENABLED=False`、`BILLING_RENEWAL_CHARGING_ENABLED=False`、`BILLING_CREDITS_PURCHASE_ENABLED=False`、`BILLING_SEAT_PURCHASE_ENABLED=False` 且 **硬编码 `STORE_WORKFLOW_LIVE_CHARGE_ENABLED = False`（忽略 env）**，与 [Sage-2.0@cc834664 | backend/store_v2_supply_admission.py:L41-L65] 的 Wave-4 锁及 `D-87.3` 命名未完全对齐。 |
| ② 真实收款与 Webhook 入账 | **存在重放 500 与 0s 时钟偏移隐患** | 支付宝/微信实付回调存在微信 `paid_at` 微差 500 与零时钟偏移容忍风险（单仓见 `STORE-06/13/14/16`），开闸前需跨仓真钱演练（Batch 4）。 |
| ③ Store 工作流准入激活 | **8 条 DB 工作流默认 `preparing`** | [Sage-2.0@cc834664 | backend/store_v2_registry.py:L235-L691] 含 8 条 DB 工作流（默认 `'preparing'`）+ 1 条 `explicit_gap` + 16 项显式波 2 条目（实测 `explicit_gap=6`、`preparing=7`、`runnable=4`）；[Sage-2.0@cc834664 | backend/store_runs.py:L87-L94] 明确提示真实评论分析/图片审核服务尚未接通。 |
| ④ 跨端 `AccessPlan` 挂载 | **伪签发 + `.sagepack` 零公钥钉扎** | 详见 `H-S4`：Web `AccessPlanView` 必 422 且无回执轮询，`.sagepack` 缺生产私钥与客户端公钥钉扎，用户无法拿到可信的首链组件包。 |
| ⑤ `VOC → Shopify` 草稿输出 | **两端能力孤立，缺结构化接力契约** | `Sage-2.0` 仅通过 [Sage-2.0@cc834664 | backend/store_runs.py:L27-L32] 的 `user-sentiment-analysis` 等产出分析报告，无 Shopify 草稿写入接口（`L2-L4` 外写按宪法关闭）；`Sanbao` 虽已实现具备强安全门（`theme.role === 'unpublished'` + `humanApproved === true`）的 `publishStorefrontDraft` [Sanbao@d634ccfd | apps/sage-shell/src/main/commerce/storefront-service-bridge.ts:L236-L260]，但两者间缺少标准化的 `VOC brief → StorefrontDraft` 跨仓载荷契约。 |

3. **53 席不可变专家、93/94 技能与 4 大确定性核算器三仓资产对账**：
   - **53 席专家 ID（正向核验通过）**：`Soul` `experts-53.v1.json` 定义 53 席（`MGT-001..003`, `AGT-001..050`）；`Sanbao` `apps/sage-shell/src` 精确命中 **`53/53`**（`extra=0, missing=0`）；`Sage-2.0` `backend/` 命中 **`32/53`**（其余 21 席未在后端 Python 直引；扫描检出的 4 个越界 ID `AGT-000/AGT-051/MGT-000/MGT-004` 经核实全部位于 `backend/desktop_contract_tests.py:441` 负例正则测试断言中，**零非法 ID 漂移**）。
   - **技能包（93 vs 94）**：磁盘扫描 `Sanbao` 非测试/`node_modules` 路径实得 **`93` 份 `SKILL.md`**（vs 文档宣称 94 份内置技能，差 1 份待单仓核对），且其中 **`20/71`** 冷启动技能被策略表锁死确定性核算器（`SANBAO-03`），直接制约首链专家交付率。
   - **4 大确定性核算器**：`Soul` `sage-deterministic-calculators-v1` 定义 7 个 `ReasonCode`，但 `sage-error-codes-v1.json` 缺 4 个纯业务码（`OK`/`NEED_INPUT`/`MOQ_NOT_MET`/`COMPLIANCE_RULE_BREACHED`，见 `SOUL-19`）；同时 `Sanbao` 旧桥接 `commerce_margin_calc` 仍填默认值（`SANBAO-04`），与 `BigInt/Decimal` 零默认值宪法背离。
   - **`D04-05` 24 规则三仓漂移**：`Soul` 规则 #1–#17 缺 `severity`（`SOUL-17`）↔ `Sage-2.0` `sanitization.ts` 仅 6/24 规则（`STORE-11`）↔ `Sanbao` 遗漏 `Seatbelt`/`PKCE`/`LaunchAgents`/`0600` 等实现术语（`SANBAO-15`）。

#### 方向二：面向产品研究（跨产品体系用户体验、商业闭环与宪法校准审查）

1. **首链 `VOC → Shopify` 必须「先通一条真闭环，再扩 8 条筹备中」**：当前三仓在商业开关（12 档）、53 席专家、Shopify 未发布草稿强保护、MCP 远程调用上均已具备扎实底座，唯一缺的是把 **Store `VOC` 真实运行输出 → 结构化 `StorefrontBrief` JSON → `Sanbao` 人工签认 → Shopify 未发布草稿主题** 这最后一公里彻底接通。
2. **MCP 工具文档造假是对开发者生态最致命的伤害**：一个连自己 `store_mcp.py` 工具名都写错 `11/11` 的开发者文档页，会直接劝退第一批 Cursor/Claude/OpenClaw 高价值种子用户。必须把 `store_mcp.py` 工具定义升格为 Soul 契约（`sage-mcp-tools-v1`）并驱动文档自动生成。

#### 模块关联问题锚点索引

- **`XREPO-06`**（`C0`, `voc_shopify_billing`）：打通 `purchase-2026-12` 开关对齐、三权五门激活首链工作流及 `VOC → StorefrontDraft → Shopify` 未发布草稿全链路。
- **`XREPO-17`**（`C1`, `voc_shopify_billing`）：消除 `McpDeveloperDocsPanel` `11/11` 虚构工具名与 `store_mcp.py` / `install/market.md` / `Sanbao` 消费端的 0/11 重合断裂，沉淀 `sage-mcp-tools-v1` 契约。
- **`XREPO-18`**（`C1`, `auth_nginx_egress`）：协同对齐 `D-87.3` 与 `store_v2_supply_admission.py` Wave-4 开关锁定语义。

---

## 6. `H-S6` 反向架构校准：灵魂仓 `docs/contracts/` 漏锁的高危运行时物理契约清单（8 项）与架构礼仪减负路线

#### 模块定位、核心源码边界与成熟度评级

- **核心源码边界**：
  - `Sage-Native-soul/docs/contracts/`（全目录关键词实测扫描：`deeplink`、`update-feed`、`latest-mac`、`ingress`、`nginx`、`artifact-bundle`、`mcp-tool`/`mcp_tool`、`account_deleted` 命中均为 **`0` 份文件**）。
  - 辅助佐证：`Sage-Native-soul` [Sage-Native-soul@2442814d | scripts/check-contracts.mjs:L1-L15]（832 行，距 850 行红线仅 18 行）；`drafts/`（58 文件 / 18.30 MB，其中 3 个历史静态产物占 15.40 MB = 84%）。
- **成熟度评级**：**`SPEC-CONTRACT`**。宪法仓目前呈现出明显的「**重静态排期表锁、轻动态运行时协议锁**」倒挂现象——把与线协议无关的 `work-packages-138.v1.json` 锁进了 SHA-256（还锁错了 9/18），却漏掉了真正每天在线上跑并引发 `C0`/`C1` 事故的 8 项物理协议。

#### 方向一：面向用户功能（跨端物理链路、协议咬合与安全审查）

以下 **8 项**经全目录扫描确认未被 `Sage-Native-soul/docs/contracts/` 完整锁定的高危运行时契约，建议在 **`Epoch 1.4`（Batch 2）** 由灵魂仓先手补齐：

| # | 拟新增 / 扩充契约名 | 建议路径（`Sage-Native-soul`） | 当前盘面命中 | 解决的跨仓失配与关联 `XREPO` |
| :---: | :--- | :--- | :---: | :--- |
| 1 | **`sage-deeplink-uri-v1`** | `docs/contracts/schemas/sage-deeplink-uri-v1.schema.json` | `0` 文件 | 锁定 `sage://store/access-plan?code=` 唯一白名单与参数正则，彻底淘汰 `sage://workflows/<slug>` 遗留拼接（`XREPO-11`）。 |
| 2 | **`sage-desktop-update-feed-v1`** | `docs/contracts/schemas/sage-desktop-update-feed-v1.schema.json` | `0` 文件 | 统一 `latest-mac.json` 的 `.zip` 与 `.dmg` 双制品必填字段（`dmg_url`/`dmg_sha256`/`dmg_size_mb`）与 `no-cache`/302 语义（`XREPO-07`）。 |
| 3 | **`sage-ingress-routing-contract-v1`** | `docs/contracts/schemas/sage-ingress-routing-contract-v1.schema.json` | `0` 文件 | 统一 `sagegogo.com` / `store.sagegogo.com` 对 `/api/desktop/*`、`/mcp/v1`（含尾斜杠）、`/.well-known/*`、`OPTIONS` CORS、`Authorization` 透传、`/releases` 缓存头与日志脱敏（`XREPO-09`）。 |
| 4 | **`sage-artifact-bundle-v1`** | `docs/contracts/schemas/sage-artifact-bundle-v1.schema.json` | `0` 文件（仅 3 文件散提） | 机器化 `sage.sagepack.v1` 结构、官方 Ed25519 公钥钉扎、`kid` 轮换窗口，并明确与 `AccessPlan` `HMAC-SHA256` 的双层签名分工（`XREPO-04`）。 |
| 5 | **`registries/sage-egress-allowlist-v1`** | `docs/contracts/registries/sage-egress-allowlist-v1.json` | `0` 文件（仅 2 文件散提） | 统一 `egress_proxy` 允许域名（`auth.sagegogo.com`、支付/短信/LLM 端点）与客户动态 `revocation_endpoint` 策略边界（`XREPO-09`）。 |
| 6 | **`sage-mcp-tools-v1`** | `docs/contracts/schemas/sage-mcp-tools-v1.schema.json` | `0` 文件 | 单源锁定 11 个真实 MCP 工具名（`sage_search`..`sage_provide_input`）、入参/出参 Schema 及启用态，终结 `McpDeveloperDocsPanel` 0/11 虚构文档（`XREPO-17`）。 |
| 7 | **`sage-account-erasure-revocation-v1`**（或扩充 `identity-provisioning`） | `docs/contracts/schemas/sage-identity-provisioning-v1.schema.json` + 新子节 | `0` 处 `account_deleted` / 1 处 `host_signature` | 固化注销删除必须先吊销全部桌面 Bearer token、防 `D-69` 幽灵重建的墓碑期约定、离线信封摘要分层及 `host_signature` 验签协议（`XREPO-15`/`XREPO-16`）。 |
| 8 | **`seller_copy_zh` / `seller_copy_en` + `ReasonCode` 分类** | 扩充 `docs/contracts/registries/sage-error-codes-v1.json` | `0/131` 含文案 | 为全部 131 错误码补齐卖家安全展示标题/引导语，并显式区分 HTTP 拒绝码与 4 个核算器纯业务 `ReasonCode`（`XREPO-12`）。 |

#### 方向二：面向产品研究（跨产品体系用户体验、商业闭环与宪法校准审查）

1. **「架构礼仪减负」四原则（从重文书治理转向强运行时契约）**：
   - **原则一（剥离排期锁）**：把 `work-packages-138.v1.json`、`CTM` 进度计数、`desktop-identity-provisioning-v1.md`（唯一散文锁）等非线协议管理资产迁出 `contracts-pin.json` 强哈希锁，避免「改个标点或调整排期就要三仓升 Epoch」。
   - **原则二（瘦身仓库资产）**：将 `drafts/` 中占 84% 体积（15.40 MB）的 3 个历史大图/HTML/JSON 迁至冷归档或 Release Assets；拆分 832 行的 `check-contracts.mjs`（避免触碰 850 行红线）。
   - **原则三（严守 `D-87` 单文件裁决）**：停止往 3,212 行的 `sage-decisions-native-agenticos-stable.md` 与治理台账顶部持续追加多重历史快照，改用顶部「唯一当前生效态仪表盘 + 附录归档」。
   - **原则四（测试重心右移）**：把省下来的治理工程带宽全部投入 Batch 3 的 **真实 HTTP 契约对撞测试** 与 **真机无 mock 验收脚本**。

#### 模块关联问题锚点索引

- **`XREPO-01`**（`C0`, `contract_pin`）：统筹 `Epoch 1.4` 补锁上述 8 项协议与三仓重钉。
- **`XREPO-04` / `XREPO-07` / `XREPO-09` / `XREPO-11` / `XREPO-12` / `XREPO-15` / `XREPO-16` / `XREPO-17`**：分别对应上述第 1～8 项新契约的下游锁步落地。

---

## 7. 跨仓协同与锁步联调作战表（`XREPO-01..XREPO-18`）

> **分级定义**：**`C0`** = 上线/安全/合规硬阻断，必须在公网开闸前清零；**`C1`** = 高危跨端协议/体验/文档错配，随 `Epoch 1.4` 锁步修复；**`C2`** = 跨仓治理对齐与加固。表内每项均严格要求 **`>=2` 仓协同分工**（单仓独立项见 `01`/`02`/`03` 报告）。

| ID | module | direction | severity | seam | symptom | evidence | `sage_native_soul` | `sage_2_0` | `sanbao` | execution_order | verification |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `XREPO-01` | `H-S1` | `both` | **`C0`** | `contract_pin` | Track-2 升版将使 `049ea001` 锁失效，且 `[schema-only]` 与 `skipIf` 无法拦截 HTTP 线协议错配。 | [Sage-2.0@cc834664 \| backend/desktop_contract_tests.py:L311-L320] · [Sanbao@d634ccfd \| apps/sage-shell/test/contracts-pin-integrity.spec.ts:L112-L130] | 合入 `SOUL-16..22/27..30` 及 `H-S6` 8 项新契约，剥离非线协议排期锁，签发 `Epoch 1.4` 新 `SOUL_COMMIT` 与 `soul_pin_sha256`。 | 更新 `contracts-pin.json`；将 `[schema-only]` 升级为覆盖真实 Django 序列化器输出的对撞测试。 | 更新 `contracts-pin.json` 与 `contracts-pin-integrity.spec.ts`；CI 禁 `skipIf` 静默跳过，纳入真实响应夹具校验。 | `Soul → (Store ‖ Sanbao)` | 三仓 `verify-pin` 同新 SHA-256 100% PASS 且线协议对撞测试全绿。 |
| `XREPO-02` | `H-S1` | `both` | **`C0`** | `contract_pin` | `8/8 VERIFIED-GA` 掩盖 `6/22` `mock-keychain`、`WP-D01-06` YAML `status: proposed` 与 `web-store` `STATIC-MOCK`。 | [Sage-Native-soul@2442814d \| README.md:L98-L104] · [Sanbao@d634ccfd \| docs/evidence/2026-12-23-signed-0-3-0-root-ownership-matrix.json:L503-L523] · [Sanbao@d634ccfd \| docs/evidence/dev-00/WP-D01-06.md:L1-L31] | 修订 `README.md`/治理台账/路线图，拆分 `artifact_verified` 与 `e2e_verified` 两列，停止无条件引用 `passed=true`。 | 如实标注 `web-store` 接线状态与 `STORE_WORKFLOW_LIVE_CHARGE_ENABLED` 实态，清零 `catch {}` 假成功后再翻绿。 | 补齐 `WP-D01-06.md` YAML `signoff_mode: verified-written`；拆分 `root-ownership-matrix.mjs` 的 `artifactValid` 与 `releaseVerified`。 | `(Sanbao ‖ Store) → Soul` | 治理台账声明水位与双端实测证据 JSON 100% 一致。 |
| `XREPO-03` | `H-S3` | `user_function` | **`C0`** | `auth_nginx_egress` | `D-69` 手机单轨首登错配：Soul/desktop_auth 读非标准 `phone_verified` 且缺 `+`，而 Logto 与 `oidc_rp.py` 用 `phone_number_verified` + `+`。 | [Sage-Native-soul@2442814d \| docs/contracts/schemas/sage-identity-provisioning-v1.schema.json:L24-L36] · [Sage-2.0@cc834664 \| backend/desktop_auth.py:L359-L362] · [Sage-2.0@cc834664 \| backend/oidc_rp.py:L420-L423] | 将 `sage-identity-provisioning-v1.schema.json` 改为标准 `phone_number_verified` 并固化 E.164 `+` 归一化约定。 | 修复 `desktop_auth.py:L360` 改读 `phone_number_verified` 并补 `isinstance(str)` 与 `+` 前缀归一化。 | 对齐 `oidc-adapter.ts` 与测试夹具，覆盖仅验证手机号（带/不带 `+`）的 Logto JWT。 | `Soul → Store → Sanbao` | 手机单轨（无 `+` / 有 `+`）桌面首登均返回 200 且零 403。 |
| `XREPO-04` | `H-S4` | `both` | **`C0`** | `deeplink_accessplan` | `.sagepack` 缺生产私钥与客户端官方公钥钉扎，响应体可自带攻击者 `pinnedPublicKeyPem` 或退化为自签。 | [Sage-2.0@cc834664 \| backend/store_v2_wave2_bundles.py:L126-L148] · [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/access-plan-session-handlers.ts:L436-L470] · [Sanbao@d634ccfd \| apps/sage-shell/src/main/knowledge/sagepack-bundle.ts:L160-L172] | 新增 `sage-artifact-bundle-v1` 锁定 `sage.sagepack.v1`、Ed25519 官方公钥钉扎、`kid` 轮换窗口及双层签名分工。 | 生产挂载 `SAGE_STORE_SAGEPACK_PRIVATE_KEY_FILE` 启动 fail-fast；`verify_sagepack_bundle` 默认强制要求 `pinned_public_key_pem`；发布官方公钥环。 | 移除从下载响应体读取 `bundle.pinnedPublicKeyPem`；内置编译期官方公钥环，支持 `kid` 轮换，缺失/不匹配一律拒装。 | `Soul → (Store ‖ Sanbao)` | 自签包、篡改响应体公钥及过期 `kid` 包被 `Sanbao` 100% 拦截。 |
| `XREPO-05` | `H-S4` | `user_function` | **`C0`** | `deeplink_accessplan` | `AccessPlanView` 伪签发（422）零回执轮询；`_visit()` 静默跳过 `explicit_gap` 必选依赖；`Sanbao` 缺 `pending` 与全资源回滚。 | [Sage-2.0@cc834664 \| web-store/src/components/governance/AccessPlanView.tsx:L138-L157] · [Sage-2.0@cc834664 \| backend/store_v2_access.py:L195-L212] · [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:L463-L488] | 在 `sage-access-plan-v1` / `sage-access-receipt-v1` 明确客户端零对称密钥摘要验真、必选缺口阻断语义与回执轮询 SLA。 | 接通真实 `POST /api/store/v1/access-plans`（补 `operating_scope` 去 `target_version`）并新增 `AccessReceipt` 轮询 UI；`_visit()` 遇未发布 `explicit_gap` 必选依赖返 422。 | 补齐 `pending` 回执态与 KB/专家/连接器全资源回滚；接线真实回执上报并向卖家展示终态。 | `Soul → (Store ‖ Sanbao)` | 端到端「真实签发→深链唤起→挂载→回执轮询刷新」全链路通过。 |
| `XREPO-06` | `H-S5` | `both` | **`C0`** | `voc_shopify_billing` | `VOC → Shopify` 首链与 `purchase-2026-12` 无法物理开闸闭环（硬编码 `False`、8 条工作流 `preparing`、两端能力未接线）。 | [Sage-Native-soul@2442814d \| docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.json:L25-L44] · [Sage-2.0@cc834664 \| backend/settings.py:L197-L245] · [Sage-2.0@cc834664 \| backend/store_runs.py:L87-L94] · [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/storefront-service-bridge.ts:L236-L260] | 明确 `enterprise` 线下档映射、校准 `decoupled_switches` 启用前置门，定义 `VOC brief → StorefrontDraft` 结构化交付物 Schema。 | `settings.py` 读取 env 并理顺 `store_v2_supply_admission.py` Wave-4 锁；打通首链 `VOC` 真实运行输出与结构化交付物下载；走三权五门激活。 | 将 `storefront-service-bridge.ts` 接入 Store `VOC` 真实交付物，保持 `theme.role === 'unpublished'` 与 `humanApproved === true` 硬门禁。 | `Soul → Store → Sanbao` | 沙箱支付→首链 VOC 实跑→导出 Brief→`Sanbao` 推 Shopify 未发布草稿主题全通。 |
| `XREPO-15` | `H-S3` | `both` | **`C0`** | `auth_nginx_egress` | 注销 `_erase_account()` 漏调 `revoke_all_user_desktop_tokens()`，叠加 `D-69` 静默建档导致旧桌面 JWT **复活幽灵新账号**（GDPR/PIPL 违例）。 | [Sage-2.0@cc834664 \| backend/account.py:L428-L471] · [Sage-2.0@cc834664 \| backend/desktop_auth.py:L352-L378] · [Sanbao@d634ccfd \| apps/sage-shell/src/main/authority/offline-sovereignty.ts:L18-L37] | 新增 `sage-account-erasure-revocation-v1`（或扩充 `identity-provisioning`），锁定注销→吊销原子序及防幽灵重建墓碑期规则。 | 在 `account.py:_erase_account()` 删除 `ExternalIdentity` 前强制调用 `revoke_all_user_desktop_tokens(user, reason='account_deleted')`，补回归单测。 | 收到 `401 desktop-token-revoked`（reason=`account_deleted`）时立即清理 `session-vault.sealed.v1` 与本地挂起队列，禁止退入离线主权继续伪装登录。 | `Soul → Store → Sanbao` | 实测 Web 注销后旧桌面 JWT 调 `/api/desktop/*` 必返 `401` 且零新账户生成。 |
| `XREPO-07` | `H-S2` | `both` | `C1` | `release_autoupdate` | `write-update-manifest.mjs` 漏 `dmg_*` 致 `download.html` 在新版隐藏 SHA-256，文案误标 `Ed25519`，`/releases` 302 缺 `no-cache` 且更新器拒重定向。 | [Sage-2.0@cc834664 \| src/desktop-release.json:L7-L8] · [Sage-2.0@cc834664 \| src/pages/download.html:L49-L64] · [Sage-2.0@cc834664 \| drafts/restricted-deploy/docker-nginx.conf:L227-L232] · [Sanbao@d634ccfd \| packaging-sage/scripts/write-update-manifest.mjs:L37-L58] | 新增 `sage-desktop-update-feed-v1` 统一 `.zip` 与 `.dmg` 双制品字段及缓存策略。 | `desktop-release.json` 更正 `Ed25519`→`HMAC-SHA256`（区分 `.sagepack`）；`download.html` 缺失校验和改为显式提示不隐藏；Nginx `/releases` 加 `Cache-Control: no-cache`。 | `write-update-manifest.mjs` 输出 `dmg_url`/`dmg_sha256`/`dmg_size_mb`；`auto-updater.ts` 支持最多 3 跳且重跑 SSRF 的安全重定向。 | `Soul → (Store ‖ Sanbao)` | 模拟 `0.3.1` 更新：官网保留 DMG SHA-256/体积且桌面端自动更新无阻。 |
| `XREPO-08` | `H-S3` | `user_function` | `C1` | `auth_nginx_egress` | `OperatingScope` 六维元组三仓非同构（`site/category/sku_scope` vs `product/period/campaign`），`Sanbao` 读幽灵字段 `account_label`。 | [Sage-Native-soul@2442814d \| docs/contracts/schemas/sage-operating-scope-v1.schema.json:L6-L24] · [Sage-2.0@cc834664 \| backend/store_operating_scope.py:L16-L41] · [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/access-plan-item-mounters.ts:L663-L676] | 裁决唯一六维权威 Schema，补 `schema_version`、通道全集（含 `instagram`/`reddit`/`multi_channel`）与日期区间定义。 | 同步修改 `store_operating_scope.py` 与前端 `scope-validator.ts`（含 ISO-3166 alpha-2 与公历校验）。 | 升级 `operating_scope` 为强类型 Schema 校验，移除不存在的 `account_label` 幽灵字段读取。 | `Soul → (Store ‖ Sanbao)` | 同一组六维正反测试向量在三仓校验结果 100% 一致。 |
| `XREPO-09` | `H-S3` | `user_function` | `C1` | `auth_nginx_egress` | `store.sagegogo.com` 旧 4 路径 `301` 误跳 `/.well-known/*` 与 `/mcp/v1/`，缺 `OPTIONS` CORS、日志未脱敏且无 `egress` 白名单契约。 | [Sage-2.0@cc834664 \| drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L133-L172] · [Sage-2.0@cc834664 \| drafts/restricted-deploy/store-nginx.conf:L64-L82] · [Sage-2.0@cc834664 \| drafts/restricted-deploy/store.sagegogo.com.conf:L31-L31] | 新增 `sage-ingress-routing-contract-v1` 与 `registries/sage-egress-allowlist-v1`。 | 统一双 Nginx 拓扑对 `/mcp/v1/`、`/.well-known/*`、`OPTIONS` CORS 与 `Authorization` 范围；`store.sagegogo.com.conf` 切用 `sage_no_query`；收敛 `egress_proxy.py`。 | 冻结并单测 `Sanbao` 全量出站 URL 清单（`/api/desktop/*`、`/mcp/v1`、`/.well-known/*`），对齐动态撤销端点策略。 | `Soul → Store → Sanbao` | `store.sagegogo.com` 下 MCP 握手、`/.well-known/*`、`OPTIONS` 预检均 200 且日志零查询串。 |
| `XREPO-10` | `H-S3` | `both` | `C1` | `auth_nginx_egress` | `D-70` 缺 `Tenant` 模型且客户端硬锁 `personal`；`D-71` 散文日期笔误；`D-72` 吊销 vs 24h 离线主权边界未收敛。 | [Sage-Native-soul@2442814d \| docs/architecture/sage-decisions-native-agenticos-stable.md:L2442-L2442] · [Sage-Native-soul@2442814d \| docs/contracts/registries/sage-compatibility-matrix-v1.json:L32-L32] · [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L205-L217] | 原位勘误 `D-71` `2026-03-31`→`2027-03-21`，固化 `D-70` 最小租户契约与 `D-72` 重连吊销收敛规则。 | 落地 `Tenant`/`TenantMembership`/`OrgUnit` 最小三表并明确企业主体在各治理端点的 `X-Billing-Account` 授权语义。 | 解除 `desktop-governance-client.ts` `personal` 硬锁；重连遇吊销清理挂起队列与 Credits 缓存。 | `Soul → Store → Sanbao` | 多账户/企业主体切换、重连吊销与余额刷新实测通过。 |
| `XREPO-11` | `H-S4` | `user_function` | `C1` | `deeplink_accessplan` | `workflow-detail-drawer.tsx` 遗留 `sage://workflows/<slug>` 拼接；`OFFICIAL_REVIEW_PUBLISH_REQUIRED` 在 Store 返 `403`（契约/`Sanbao` 为 `409`）。 | [Sage-Native-soul@2442814d \| docs/contracts/sage-desktop-bearer-v1.schema.json:L638-L638] · [Sage-2.0@cc834664 \| backend/store_v2_access.py:L748-L753] · [Sanbao@d634ccfd \| apps/sage-shell/src/product/app/desktop/extensions/workflow-detail-drawer.tsx:L84-L84] | 新增 `sage-deeplink-uri-v1` 锁定唯一深链；在 `error-codes` 标注 `OFFICIAL_REVIEW_PUBLISH_REQUIRED` 权威码为 `409` 及三权五门语义。 | 将 `store_v2_access.py:L751` 及 `store_v2_wave2_admission_tests.py:L534,L744` 的 `403` 统一改为 `409`。 | 删除 `workflow-detail-drawer.tsx:L84` 遗留协议回退拼接，同步修复冷启动深链 FIFO 排空。 | `Soul → (Store ‖ Sanbao)` | 深链白名单与 `409` 拒绝码在三仓测试中完全一致。 |
| `XREPO-12` | `H-S4` | `both` | `C1` | `deeplink_accessplan` | `AP/AR` 27 个错误码中 `Sanbao` 4 个主文件仅映射 `13/27`（UI 文件 `0/27`），且 Soul 注册表 `0/131` 含卖家文案。 | [Sage-Native-soul@2442814d \| docs/contracts/registries/sage-error-codes-v1.json:L50-L58] · [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L68-L68] | 在 `sage-error-codes-v1.json` 为全量 131 码补齐 `seller_copy_zh` / `seller_copy_en` 并区分 4 个核算器纯业务 `ReasonCode`。 | 在 `web-store` 与后端序列化层消费注册表卖家文案，停止散落硬编码错误文本。 | 在主进程与配对抽屉补齐全部 14/27 缺失 `AP/AR` 错误码映射，直接消费注册表安全文案。 | `Soul → (Store ‖ Sanbao)` | 27/27 `AP/AR` 错误码在桌面 UI 与 Web 均展示结构化卖家安全中文提示。 |
| `XREPO-16` | `H-S4` | `user_function` | `C1` | `deeplink_accessplan` | `AccessPlan` 离线信封剥离 `seat_id` 后重签致 `payload_sha256` 与桌面拉取端失配；`host_signature` 原样存库未验签。 | [Sage-2.0@cc834664 \| backend/store_v2_access.py:L349-L365] · [Sage-2.0@cc834664 \| backend/store_v2_access.py:L700-L715] · [Sage-2.0@cc834664 \| backend/store_v2_access.py:L942-L942] | 在 `sage-access-plan-v1` / `sage-access-receipt-v1` 明确 `wire_payload_sha256` 与展示投影分层，以及 `host_signature` 密钥注册/验证机制。 | 停止在 `_seller_safe_offline_envelope` 中篡改受签载荷再重签（改为独立展示摘要）；对 `host_signature` 实现真验签或显式标记 `unverified`。 | 对齐 `desktop-store-access-plan.ts` 摘要校验口径并按契约提交宿主签名公钥标识 `host_key_id`。 | `Soul → (Store ‖ Sanbao)` | Web 离线信封摘要与桌面 `frozenPlanDigest` 语义清晰无冲突，篡改 `host_signature` 被后端拒绝。 |
| `XREPO-17` | `H-S5` | `both` | `C1` | `voc_shopify_billing` | `McpDeveloperDocsPanel` 展示的 **11/11 MCP 工具名全属虚构（与 `store_mcp.py` 0/11 重合）**，而 `install/market.md` 与 `Sanbao` 消费真实工具名。 | [Sage-2.0@cc834664 \| web-store/src/lib/runtime-console-data.ts:L454-L543] · [Sage-2.0@cc834664 \| backend/store_mcp.py:L156-L220] · [Sanbao@d634ccfd \| apps/sage-shell/src/main/domain/headless-workflow-executor.ts:L793-L848] | 新增 `sage-mcp-tools-v1` 契约单源锁定 11 个真实工具名、入参/出参 Schema 与 `stub` 状态位。 | 由 `store_mcp.py` 与契约单源派生 `MCP_TOOLS_CATALOG` 与 `install/market.md`，隐藏或标注 `sage_provide_input` 空桩。 | 增加单测断言 `headless-workflow-executor.ts` 调用的 MCP 工具名集合 ⊆ `sage-mcp-tools-v1` 启用集。 | `Soul → (Store ‖ Sanbao)` | 开发者文档、后端、`market.md`、`Sanbao` 4 处工具名集合 `11/11` 一致且外部 Agent 实调通过。 |
| `XREPO-18` | `H-S3` | `both` | `C1` | `auth_nginx_egress` | `auth.js` `safeReturn()` 阻断 `/store/*` 登录回跳；`MIN_DESKTOP_VERSION` 滞留 `0.2.11`/`1.1`；`D-87.3` 与 `store_v2_supply_admission.py` 开关名未对齐。 | [Sage-2.0@cc834664 \| src/pages/auth.js:L5-L13] · [Sage-2.0@cc834664 \| backend/desktop_auth.py:L65-L66] · [Sage-2.0@cc834664 \| backend/store_v2_supply_admission.py:L41-L65] · [Sage-Native-soul@2442814d \| docs/decisions/D-87-constitution-unification.md:L27-L27] | 在 `D-87.3` 与兼容矩阵中明确开关映射表及 `v0.3.0` 最低兼容桌面版本政策（何时淘汰 `0.2.11`/`1.1`）。 | 放行 `/store/`、`/store/en/` 安全回跳；按政策更新 `MIN_DESKTOP_VERSION`/`MIN_CONTRACT_EPOCH`；对齐开关命名。 | 对齐桌面版本协商提示文案：若低于服务端最低版本则诚实引导触发 Squirrel.Mac 升级。 | `Soul → (Store ‖ Sanbao)` | Store V2 登录往返保参成功，低版本桌面端被精准引导升级。 |
| `XREPO-13` | `H-S4` | `user_function` | `C2` | `deeplink_accessplan` | `overallState` 5 态 vs 3 态分叉与第 5 桶 `自动化` 旁路映射；`D04-05` 规则 #1–#17 缺 `severity` 致三仓拦截强度不一。 | [Sage-2.0@cc834664 \| backend/store_v2_access.py:L70-L77] · [Sage-2.0@cc834664 \| backend/store_v2_access.py:L915-L928] · [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/access-plan-coordinator.ts:L463-L488] | 固化 `overallState` 5 态转移表与 `automation_slot` 显式 Schema；补齐 `D04-05` #1–#17 `severity`。 | 同步前端 `sanitization.ts` 至完整 24 规则；显式序列化 `自动化` 桶归属逻辑。 | 删除 `overallState` 不可达 `'unknown'` 分支，按 `severity` 执行硬阻断 vs UI 告警分级。 | `Soul → (Store ‖ Sanbao)` | 三仓 `D04-05` 24 规则分级与 `AccessReceipt` 5 态转换 100% 一致。 |
| `XREPO-14` | `H-S1` | `both` | `C2` | `contract_pin` | `PG16` 并发门禁、`GATE-ADM-7D` 准入接缝、`106 vs 119` 路由统计口径与 `i18n.english-pack` 解封门槛缺少跨仓协同。 | [Sanbao@d634ccfd \| apps/sage-shell/src/appservice/route-authority-matrix.json:L1-L20] · [Sage-2.0@cc834664 \| scripts/gate.sh:L35-L35] | 统一 `GATE-ADM-7D` 字段与「路径常量 106 vs 权限条目 119」口径；登记英文包解封条件。 | 将 PG16 `ERRCODE='55000'` 与行锁并发纳入常规/夜间发布门禁；修复 `index-en.html` 损坏后对接英文包策略。 | `DEV-00` 签认后推进 `GATE-ADM-7D` (`CapabilityFactRecord`)，更新矩阵分母至 `119` 并协同英文解封节奏。 | `Soul → (Store ‖ Sanbao)` | 双栈并发与双语准入口径在三仓 CI/文档达成书面一致。 |

---

## 8. 《三仓分批执行总编排表（Batch 1 → Batch 4）》

| 批次 | 并行与依赖策略 | 执行内容与权威引用（**不重复单仓细目**） | 准出闸门（Exit Gate） |
| :--- | :--- | :--- | :--- |
| **Batch 1**<br>三仓零耦合并行 | **三仓完全并行**，零跨仓等待，严禁触碰 `contracts-pin.json` 哈希 | • **`Sage-Native-soul` Track-1（19 项）**：见 [01-repo-soul-audit.md](./01-repo-soul-audit.md) §10.1（`SOUL-01..15`, `SOUL-23..26`，优先当天止血 P0 `SOUL-01` `2026-12-26` 定时误报炸弹与 `SOUL-02` `/tmp` 软链静默假绿）。<br>• **`Sage-2.0` 单仓（42 项）**：见 [02-repo-sage-2.0-audit.md](./02-repo-sage-2.0-audit.md) §12（`STORE-01..42`，优先清零 11 项 P0：假 API Key、设备码 405、写流假成功/`AccessPlanView` 422/`ExitImpactView` 短路、交付物 404、`settings.py` 硬编码、微信重放 500、明文密钥与私钥挂载、`index-en.html` JS 损坏、`auth.js` 阻断 `/store/*`、`desktop_auth.py` `phone_verified`、`account.py` 漏吊销）。<br>• **`Sanbao` 单仓（46 项）**：见 [03-repo-sanbao-audit.md](./03-repo-sanbao-audit.md) 终章（`SANBAO-01..46`，优先清零 10 项 P0：Keychain 误毁密文、A→B 串漏、20/71 技能锁死、`commerce_margin_calc` 默认值、存量 Profile 漏装内置 MCP、Excel 回写失步、`.sagepack` 自签绕过、`ssrf-guard` IPv6 绕过、LAN OTP 零限速、台账损坏覆写）。 | 三仓各自单仓门禁全绿，且 **`contracts-pin.json` SHA-256 零变动**（仍为 `71f2bad9...`）。 |
| **Batch 2**<br>灵魂仓先手升契约 | **仅 `Sage-Native-soul` 先手提交**，冻结新 Epoch | • 合入 **`SOUL-*` Track-2（11 项）**：`SOUL-16..22`, `SOUL-27..30`（优先解决 P0 `SOUL-16` `work-packages-138` 与 `D-62` 对撞，并剥离非线协议排期锁）。<br>• 补齐 **`H-S6` 全部 8 项高危运行时契约**：`sage-deeplink-uri-v1`、`sage-desktop-update-feed-v1`、`sage-ingress-routing-contract-v1`、`sage-artifact-bundle-v1`、`registries/sage-egress-allowlist-v1`、`sage-mcp-tools-v1`、`sage-account-erasure-revocation-v1`、`seller_copy_zh/en`。<br>• 正式签发 **`Epoch 1.4`** 新 `SOUL_COMMIT_SHA` 与 `SOUL_PIN_SHA256`。 | `check-contracts.mjs`、8-Gate 与 `check-trace-chain.mjs` 全量 PASS，产出唯一新 `Epoch 1.4` 锚点。 |
| **Batch 3**<br>双产品锁步重钉与联调 | `Sage-2.0` 与 `Sanbao` 并行重钉后开展跨仓联合回归 | • 锁步闭环 **`XREPO-01..XREPO-18`**：双仓重钉 `Epoch 1.4`、消除 `[schema-only]` 与 `skipIf`、上线跨仓真实 HTTP 契约对撞套件。<br>• 闭环关键业务与安全接缝：`phone_number_verified`、`account._erase_account()` 吊销联动、`.sagepack` 编译期官方公钥环 + `kid` 轮换、`AccessPlan` 真签发与 `AccessReceipt` 轮询、去 `seat_id` 重签解耦 + `host_signature` 验签、`409` 状态码、27/27 `AP/AR` 文案、`MCP_TOOLS_CATALOG` `11/11` 同源生成、`dmg_*` 双制品清单与 `VOC → StorefrontDraft → Shopify` 草稿接线。 | 跨端联合 E2E（真实 Django + PG16 + 真实 `Sage.app`）全绿，且 `artifact_verified` 与 `e2e_verified` 分列达标。 |
| **Batch 4**<br>上线前真钱真机人工演练 | 人工 + 真 Mac + 预发布/生产隔离环境（严禁 mock） | 1. **真实 Keychain 无 mock 演练**：禁用 `--use-mock-keychain`，实测首次授权与点击「拒绝」不误毁 `session-vault.sealed.v1`。<br>2. **真实 PSP Webhook 时钟偏移与重放演练**：支付宝/微信实付模拟 ±10s 时钟偏移与微差 `paid_at` 重复通知，核验零 500 零 `sandbox-*` 前缀。<br>3. **注销防幽灵复活演练**：`Sanbao` 登录并缓存有效 JWT → Web 端执行彻底注销 → 桌面端发请求核验必返 `401 account_deleted`、本地清盘且零新账户创建。<br>4. **多账户切换、企业主体与吊销演练**：同机 A→B 切换验证零 `store-signups` 串漏，验证企业主体 `X-Billing-Account` 与断网重连吊销后 Credits 缓存刷新。<br>5. **`store.sagegogo.com` Nginx MCP 与文档实调演练**：按官网 `McpDeveloperDocsPanel` 逐条实调 11 个 MCP 工具（含 `OPTIONS` 预检、`/.well-known/*`、`/mcp/v1/`），核验访问日志零查询串泄漏。<br>6. **真实 `sage://` 冷启动 + 篡改 `.sagepack` 演练**：退出 `Sage.app` 后点击 `sage://store/access-plan?code=`，验证冷启动直达抽屉、自签/伪造 `pinnedPublicKeyPem` 包被 100% 拦截、`AccessReceipt` 刷新 Web 页面。<br>7. **真机 `0.3.1` 升级演练 & `VOC → Shopify` 草稿推演**：验证 `download.html` 保留 DMG SHA-256/体积、Squirrel.Mac 跟随重定向升级成功、首链 VOC 产物经人工签认推入 Shopify `unpublished` 草稿主题。 | **7 项演练全部书面签认（`signoff_mode: verified-written`）** 后方可开启真实商业收款开关。 |

---

## 9. 附录：跨仓机器核验实证矩阵

### 附录 A：`McpDeveloperDocsPanel` 11/11 虚构工具名 vs 真实 `store_mcp.py` 逐项对账表（`XREPO-17`）

> 实测结论：`web-store/src/lib/runtime-console-data.ts:L454-L543` 与 `backend/store_mcp.py:L156-L346` **重合数 = `0 / 11`**；`install/market.md` 与 `Sanbao` 消费端均使用真实集合。

| # | `store_mcp.py` & `install/market.md` 真实工具名 | `Sanbao` 消费端引用 | `McpDeveloperDocsPanel` 虚构工具名（`runtime-console-data.ts`） | 重合判定 |
| :---: | :--- | :---: | :--- | :---: |
| 1 | `sage_search` | — | `sage_search_capabilities` | **失配** |
| 2 | `sage_describe` | — | `sage_describe_capability` | **失配** |
| 3 | `sage_upload` | — | `sage_upload_input_file` | **失配** |
| 4 | `sage_quote` | **实调** (`headless-workflow-executor.ts:L793`) | `sage_create_fixed_quote` | **失配** |
| 5 | `sage_run` | **实调** (`headless-workflow-executor.ts:L829`) | `sage_start_isolated_run` | **失配** |
| 6 | `sage_get_run` | **实调** (`headless-workflow-executor.ts:L848`) | `sage_get_run_and_deliverables` | **失配** |
| 7 | `sage_accept` | — | `sage_preview_synthetic_trial`（语义错位） | **失配** |
| 8 | `sage_appeal` | — | `sage_submit_72h_appeal` | **失配** |
| 9 | `sage_balance` | — | `sage_check_funding_and_quota` | **失配** |
| 10 | `sage_ad_diagnosis` | — | `sage_estimate_sentiment_units`（语义错位） | **失配** |
| 11 | `sage_provide_input`（空桩，`STORE-42`） | — | `sage_stop_run`（语义错位） | **失配** |

### 附录 B：三仓关键契约与资产指纹实算对照表

| 核验维度 | `Sage-Native-soul@2442814d` | `Sage-2.0@cc834664` | `Sanbao@d634ccfd` | 咬合结论 |
| :--- | :--- | :--- | :--- | :---: |
| `contracts-pin.json` `contract_epoch` | `"1.3"` | `"1.3"` | `"1.3"` | **PASS** |
| `soul_pin_sha256` | `71f2bad97411e2b5...a85567` | `71f2bad97411e2b5...a85567` | `71f2bad97411e2b5...a85567` | **PASS** |
| `contracts[]` 36 文件摘要表对比 | 基准（磁盘重算 `36/36`） | 与 Soul 100% 相等 | 与 Soul 100% 相等 | **PASS** |
| 53 位不可变专家 ID（`MGT-001..003`, `AGT-001..050`） | `53` 席 | `32/53` 直引（`4` 负例测试 ID） | **`53/53`** 精确匹配（`extra=0`） | **PASS** |
| 内置技能 `SKILL.md`（非测试/`node_modules`） | 规划 `94` 项 | 引用子集 | 实盘 **`93`** 项（`20/71` 锁核算器） | **差 1 项待核** |
| `AccessPlan` 签名算法 | 双层未在 `artifact-bundle` 拆清 | `hmac-sha256`（文案误标 `Ed25519`） | 零对称密钥，仅校 `payload_sha256` | **文案失实** |
| `.sagepack` Ed25519 公钥钉扎 | 缺 `sage-artifact-bundle-v1` | 生产缺私钥，验证函数 Pin 可选 | 从响应体读 `pinnedPublicKeyPem` | **`C0` 断链** |
| `D-69` 手机验证声明 | `phone_verified`（非标准） | `desktop_auth`: `phone_verified` / `oidc_rp`: `phone_number_verified` | 遵循标准 Logto JWT | **`C0` 断链** |
| `D-71` 过渡期截止日 | 散文 `2026-03-31` / 契约 `2027-03-21` | `2027-03-21` | — | **散文笔误** |
| `OFFICIAL_REVIEW_PUBLISH_REQUIRED` | `409` | **`403`**（代码+测试） | `409` | **`C1` 冲突** |
| `AP/AR` 27 个错误码映射 | `0/131` 卖家文案字段 | 后端全发，前端散落硬编码 | 4 主文件 **`13/27`** / UI 文件 **`0/27`** | **漏 14/27 码** |
| `OperatingScope` 六维元组 | `site/category/sku_scope` | `product/period/campaign` | 无类型 `Record` + 幽灵 `account_label` | **`C1` 非同构** |

### 附录 C：`AP/AR` 27 个错误码中 `Sanbao` 主进程缺失的 14 码明细（`XREPO-12`）

在 `Sanbao` 4 个核心主进程文件（`desktop-store-access-plan.ts`、`access-plan-coordinator.ts`、`access-plan-session-handlers.ts`、`cloud-commerce-client.ts`）中未检出显式字面量映射的 **14** 个错误码：

`ACCESS_PLAN_NOT_FOUND`、`ACCOUNT_FORBIDDEN`、`ACCOUNT_REQUIRED`、`CLAIM_TICKET_EXPIRED`、`IDEMPOTENCY_CONFLICT`、`INCOMPLETE_RECEIPT_ITEMS`、`INVALID_CLAIM_TICKET`、`INVALID_RECEIPT_ITEM`、`INVALID_REQUEST`、`METHOD_NOT_ALLOWED`、`PERMISSION_TIER_EXCEEDS_STORE_BOUNDARY`、`PLAN_ALREADY_FINALIZED`、`PLAN_DIGEST_MISMATCH`、`access-plan-partial-blocked`。

---

## 10. 只读复现与联合验证命令清单

```bash
# 1. 三仓只读 HEAD 核验
for r in Sage-Native-soul Sage-2.0 Sanbao; do
  echo "=== $r ==="; git -C /tmp/sage-audit-readonly/$r rev-parse HEAD
done

# 2. 36/36 contracts-pin.json 跨仓字典 parity 核验
python3 -c '
import json
p = {k: {e["file"]: e["sha256"] for e in json.load(open(v))["contracts"]} for k, v in {
  "soul": "/tmp/sage-audit-readonly/Sage-Native-soul/docs/contracts/contracts-pin.json",
  "store": "/tmp/sage-audit-readonly/Sage-2.0/contracts-pin.json",
  "sanbao": "/tmp/sage-audit-readonly/Sanbao/contracts-pin.json",
}.items()}
assert p["soul"] == p["store"] == p["sanbao"] and len(p["soul"]) == 36
print("PASS 36/36 tri-repo pin parity")
'

# 3. MCP 0/11 工具名重合核验（XREPO-17）
python3 -c '
import re
real = set(re.findall(r"[\"'\''](sage_[a-z0-9_]+)[\"'\'']", open("/tmp/sage-audit-readonly/Sage-2.0/backend/store_mcp.py").read()))
docs = set(re.findall(r"toolName:\s*[\"'\''](sage_[a-z0-9_]+)[\"'\'']", open("/tmp/sage-audit-readonly/Sage-2.0/web-store/src/lib/runtime-console-data.ts").read()))
print("real:", len(real), "docs:", len(docs), "overlap:", len(real & docs))
'

# 4. 灵魂仓 2026-12-26 定时误报炸弹复现（SOUL-01）
node /tmp/sage-audit-readonly/Sage-Native-soul/scripts/check-evidence-sync.mjs --check-deadlines-only --today 2026-12-26

# 5. 注销漏调 revoke_all_user_desktop_tokens 快速核验（XREPO-15）
grep -n "revoke_all_user_desktop_tokens" /tmp/sage-audit-readonly/Sage-2.0/backend/account.py || echo "MISSING IN account.py"
```

---

## 11. 总结：三仓协同的核心判断

`Sage` 三仓体系在**顶层领域模型（经营事项与工单分离、双七维门禁、三权五门、确定性核算、零遥测与双公证）**上已经超越了绝大多数早期 AI 产品，但在 **v0.3.0 走向真实商业闭环与多端互连的最后一公里**，暴露出一个高度集中的结构性矛盾：**静态契约锁得严、规划文档写得厚，但真正跑在线上的 8 项物理接缝却没有锁死且缺乏端到端对撞测试**。

按照本报告的 **Batch 1 → Batch 4** 路线图，优先在 **Batch 1** 当天零耦合止血各仓 P0，**Batch 2** 由 `Sage-Native-soul` 减负并补锁 8 项运行时契约升 `Epoch 1.4`，**Batch 3** 锁步闭环 `XREPO-01..18`，最后用 **Batch 4** 的 7 项真机真钱演练取得 `verified-written` 签认，即可真正完成从「静态 `v0.3.0` 工程示范」到「可信商业级 Native AgenticOS」的跨越。

---

## 12. 深度时序取证：四大高危跨仓故障链 Mermaid 序列图

### 12.1 `H-S3` 注销漏吊销 JWT + `D-69` 静默建档 = 幽灵账户复活攻击链（`XREPO-15`）

```mermaid
sequenceDiagram
    participant U as 卖家（Web + 桌面）
    participant D as Sanbao (Sage.app)
    participant W as Sage-2.0 account.py
    participant A as Sage-2.0 desktop_auth.py
    participant DB as PostgreSQL / SQLite

    U->>D: 桌面端登录，缓存未过期 Bearer JWT（safeStorage）
    U->>W: Web 端确认彻底注销账号 (_erase_account)
    W->>DB: 删除 ExternalIdentity / LoginIdentity / AccountSession
    W->>DB: 旧 user.is_active = False（未调用 revoke_all_user_desktop_tokens!）
    W-->>U: 注销完成（GDPR/PIPL 预期彻底清除）
    Note over D,A: JWT 仍在有效期内，桌面端后台刷新或发起请求
    D->>A: GET /api/desktop/store/accounts (Authorization: Bearer <old JWT>)
    A->>DB: _check_token_revocation() -> 未命中（零吊销记录!）
    A->>DB: ExternalIdentity.get(iss, sub) -> DoesNotExist!
    A->>A: 误判为 D-69 首次登录，读取 email_verified / phone_number_verified
    A->>DB: identity_link.resolve_or_link() -> 静默新建全新幽灵 User!
    A-->>D: 200 OK（已注销账号在云端被合法复活）
```

### 12.2 `H-S4` `.sagepack` 零公钥钉扎绕过 + `AccessPlan` 离线信封哈希分叉链（`XREPO-04` / `XREPO-16`）

```mermaid
sequenceDiagram
    participant Web as Sage-2.0 web-store
    participant BE as Sage-2.0 store_v2_access / wave2_bundles
    participant MITM as 受控响应体 / 中间人风险
    participant App as Sanbao (Sage.app)

    Web->>BE: POST /api/store/v1/access-plans（当前漏 operating_scope + 传非法 target_version -> 422）
    Note over Web: AccessPlanView 吞错假造 AP-20261218-XXXX 并零轮询 AccessReceipt
    BE->>Web: _seller_safe_offline_envelope() 剥离 seat_id 后重签 -> seller_sha != locked.payload_sha256
    Web->>App: sage://store/access-plan?code=AP-...
    App->>BE: 拉取计划信封（保留 seat_id，payload_sha256 与 Web 导出包不一致!）
    App->>BE: 下载 .sagepack 资产包
    MITM-->>App: 返回 bundle = { sagepackBundle(自签), pinnedPublicKeyPem(攻击者公钥) }
    App->>App: access-plan-session-handlers.ts 从响应体读取 pinnedPublicKeyPem
    App->>App: importSagepack() 用攻击者公钥验证攻击者签名 -> PASS!
    App->>BE: 上报 AccessReceipt（含 host_signature）
    BE->>BE: store_v2_access.py:L942 仅 host_signature.strip() 存库（零密码学验签）
```

### 12.3 `H-S2` `v0.3.1` 发版升级断链时序（`XREPO-07`）

```mermaid
sequenceDiagram
    participant Rel as Sanbao write-update-manifest.mjs
    participant Ng as Sage-2.0 Nginx /releases
    participant Page as 官网 download.html
    participant Upd as Sanbao auto-updater.ts

    Rel->>Ng: 生成 latest-mac.json（仅含 .zip 字段，缺 dmg_url/dmg_sha256/dmg_size_mb）
    Page->>Ng: GET /releases/latest-mac.json（响应缺 Cache-Control: no-cache）
    Page->>Page: 检测到 0.3.1 > staticVersion(0.3.0)，读取 data.dmg_sha256 -> undefined
    Page-->>Page: 执行 item.hidden = true（静默隐藏整个 DMG SHA-256 校验行与体积!）
    Upd->>Ng: 请求 /releases（若配置根路径）
    Ng-->>Upd: 302 Location: /releases/latest-mac.json
    Upd-->>Upd: 非 200 状态码直接失败（未跟随 301/302 重定向）
```

### 12.4 `H-S5` `VOC → StorefrontDraft → Shopify` 目标闭环时序（`XREPO-06`）

```mermaid
sequenceDiagram
    participant Seller as 跨境卖家
    participant Store as Sage-2.0 (commerce + Store V2 + MCP)
    participant App as Sanbao (Sage.app)
    participant Shop as Shopify Storefront API

    Seller->>Store: 购买 purchase-2026-12 标准档（需开启 env 开关并过 PSP 重放演练）
    Store->>Store: 三权五门 /internal/store-official/ 激活首链 VOC（不再卡 preparing）
    Seller->>App: 点击 sage://store/access-plan?code=（经编译期 Ed25519 公钥环验签）
    App->>Store: MCP 调用真实工具 sage_quote / sage_run / sage_get_run
    Store-->>App: 输出结构化 VOC Brief 交付物（替代当前孤立文本报告）
    App->>Seller: 展示修改预览与风险提示，要求人工点击签认（humanApproved=true）
    App->>Shop: publishStorefrontDraft() 强验 theme.role === unpublished
    Shop-->>App: 写入未发布草稿主题（绝不触碰 main 在售主题）
```

---

## 13. 深度实证附录：36 份契约消费深度、27 错误码、六维范围、Nginx 与商业目录

### 附录 D：`contracts-pin.json` 36/36 受锁制品跨仓消费深度全量矩阵

> 实测揭示 **`Sage-2.0/backend/desktop_contract_tests.py` 未引用 `13/36` 份受锁契约**（含关键的 `sage-operating-scope-v1.schema.json`、`experts-53.v1.json` 与 `capability-binding.v2.json`）；**`Sanbao/apps/sage-shell/src/` 运行时代码仅直引 `2/36` 份受锁文件名**（其余仅停留在 `test/` 的静态 pin 元数据校验层）。

| # | 契约文件路径（`Sage-Native-soul`） | 类型 | SHA-256 前 10 位 | `schema_ref` 状态 | `Store` 测试引用 | `Sanbao` 测试引用 | `Sanbao` 运行时直引 |
| :---: | :--- | :---: | :---: | :--- | :---: | :---: | :---: |
| 1 | `docs/contracts/sage-store-registration-access-v1.schema.json` | `schema` | `30e86cf2f4` | —（Schema） | 是 | 是 | 否 |
| 2 | `docs/contracts/sage-store-registration-access-v1.examples.json` | `fixture` | `9fe848eb6e` | `sage-store-registration-access-v1.schema.json` | 是 | 是 | 否 |
| 3 | `docs/contracts/sage-store-registration-access-v1.validation.json` | `validation` | `4a173dda72` | **缺 `schema_ref`** | 是 | 是 | 否 |
| 4 | `docs/contracts/sage-desktop-bearer-v1.schema.json` | `schema` | `af122f4966` | —（Schema） | 是 | 是 | 否 |
| 5 | `docs/contracts/fixtures/desktop-bearer/contract.fixtures.json` | `fixture` | `1eb3d00c4f` | `sage-desktop-bearer-v1.schema.json` | 是 | 是 | 否 |
| 6 | `docs/contracts/sage-matter-event-replay-v1.schema.json` | `schema` | `038718499c` | —（Schema） | 是 | 是 | 否 |
| 7 | `docs/contracts/fixtures/matter-event-replay/contract.fixtures.json` | `fixture` | `57a751d920` | `sage-matter-event-replay-v1.schema.json` | 是 | 是 | 否 |
| 8 | `docs/contracts/sage-access-plan-v1.schema.json` | `schema` | `efe561581c` | —（Schema） | 是 | 是 | 否 |
| 9 | `docs/contracts/fixtures/access-plan/contract.fixtures.json` | `fixture` | `f2d545e4bc` | `sage-access-plan-v1.schema.json` | 是 | 是 | 否 |
| 10 | `docs/contracts/sage-access-receipt-v1.schema.json` | `schema` | `a604de10a5` | —（Schema） | 是 | 是 | 否 |
| 11 | `docs/contracts/fixtures/access-receipt/contract.fixtures.json` | `fixture` | `0b57779f44` | `sage-access-receipt-v1.schema.json` | 是 | 是 | 否 |
| 12 | `docs/contracts/sage-deterministic-calculators-v1.schema.json` | `schema` | `bbbb4ac747` | —（Schema） | 是 | 是 | 是 |
| 13 | `docs/contracts/fixtures/deterministic-calculators/contract.fixtures.json` | `fixture` | `c8a71b596a` | `sage-deterministic-calculators-v1.schema.json` | 是 | 是 | 否 |
| 14 | `docs/contracts/sage-d04-05-seller-sanitization-v1.schema.json` | `schema` | `45d77cfcdc` | —（Schema） | 是 | 是 | 否 |
| 15 | `docs/contracts/sage-d04-05-seller-sanitization-v1.json` | `ruleset` | `13e3b19404` | `sage-d04-05-seller-sanitization-v1.schema.json` | 是 | 是 | 是 |
| 16 | `docs/contracts/bindings/capability-binding.v1.json` | `binding` | `415f3f51b4` | `sage-bindings-v1.schema.json` | 是 | 是 | 否 |
| 17 | `docs/contracts/bindings/capability-binding.v2.json` | `binding` | `64b5e25374` | **缺 `schema_ref`** | **否** | 是 | 否 |
| 18 | `docs/contracts/bindings/capability-trace-manifest.v1.json` | `binding` | `af92d0f304` | `capability-trace-manifest-v1.schema.json` | **否** | 是 | 否 |
| 19 | `docs/contracts/bindings/seat-bindings.v1.json` | `binding` | `3d2a2df009` | `sage-bindings-v1.schema.json` | 是 | 是 | 否 |
| 20 | `docs/contracts/desktop-identity-provisioning-v1.md` | `prose` | `1b31668c64` | **缺 `schema_ref`** | **否** | 是 | 否 |
| 21 | `docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.schema.json` | `schema` | `79ce9a549d` | —（Schema） | **否** | 是 | 否 |
| 22 | `docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.json` | `registry` | `61b0a10b92` | `sage-commercial-catalog-purchase-2026-12.v1.schema.json` | 是 | 是 | 否 |
| 23 | `docs/contracts/registries/sage-compatibility-matrix-v1.schema.json` | `schema` | `edf0a789ec` | —（Schema） | **否** | 是 | 否 |
| 24 | `docs/contracts/registries/sage-compatibility-matrix-v1.json` | `registry` | `1f00f86ff4` | `sage-compatibility-matrix-v1.schema.json` | 是 | 是 | 否 |
| 25 | `docs/contracts/registries/sage-error-codes-v1.json` | `registry` | `e23631bcee` | **缺 `schema_ref`** | 是 | 是 | 否 |
| 26 | `docs/contracts/schemas/sage-identity-provisioning-v1.schema.json` | `schema` | `64ce9fc5cf` | —（Schema） | 是 | 是 | 否 |
| 27 | `docs/contracts/fixtures/identity-provisioning/contract.fixtures.json` | `fixture` | `a210c3e852` | `sage-identity-provisioning-v1.schema.json` | 是 | 是 | 否 |
| 28 | `docs/contracts/schemas/sage-bindings-v1.schema.json` | `schema` | `3a5d35dadc` | —（Schema） | 是 | 是 | 否 |
| 29 | `docs/contracts/schemas/capability-trace-manifest-v1.schema.json` | `schema` | `65db252311` | —（Schema） | **否** | 是 | 否 |
| 30 | `docs/contracts/schemas/sage-operating-scope-v1.schema.json` | `schema` | `9679657a11` | —（Schema） | **否** | 是 | 否 |
| 31 | `docs/contracts/schemas/sage-acceptance-ledger-v1.schema.json` | `schema` | `275e0e372b` | —（Schema） | **否** | 是 | 否 |
| 32 | `docs/contracts/schemas/sage-governance-signoff-v1.schema.json` | `schema` | `4dc751bf14` | —（Schema） | **否** | 是 | 否 |
| 33 | `docs/contracts/catalogs/experts-53.v1.json` | `catalog` | `7f343f2f96` | **缺 `schema_ref`** | **否** | 是 | 否 |
| 34 | `docs/contracts/catalogs/duty-slots.v1.json` | `catalog` | `aa2c7ae8c7` | **缺 `schema_ref`** | **否** | 是 | 否 |
| 35 | `docs/contracts/catalogs/seller-taxonomy-117.v1.json` | `catalog` | `54464d2a38` | **缺 `schema_ref`** | **否** | 是 | 否 |
| 36 | `docs/contracts/catalogs/work-packages-138.v1.json` | `catalog` | `bc932c010c` | **缺 `schema_ref`** | **否** | 是 | 否 |

> 统计摘要：`Store` 测试漏引 = **13 / 36**；`Sanbao` 运行时直引 = **2 / 36**。

### 附录 E：`AP/AR` 全量 27 个错误码三仓映射覆盖明细表（`XREPO-12`）

> 实测震撼读数：`Sage-2.0` 后端命中 **`24/27`**，但 **`Sage-2.0/web-store/src/` 命中 `0/27`**；`Sanbao` 4 个核心主进程文件命中 **`13/27`**，但 **`Sanbao` UI 抽屉与深链 Hook 命中 `0/27`**；`Soul` 注册表 `seller_copy_zh/en` 命中 **`0/131`**。

| # | 错误码 | HTTP | 来源契约 | `Store` 后端 | `Store` 前端 | `Sanbao` 主进程 | `Sanbao` UI | 触发语义（来自 Soul 注册表） |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | `ACCESS_PLAN_EXPIRED_OR_SUPERSEDED` | `410` | desktop-bearer, access-plan, access-receipt | 是 | **否** | 是 | **否** | 访问计划已过期或被替换。 |
| 2 | `ACCESS_PLAN_NOT_FOUND` | `404` | desktop-bearer, access-plan, access-receipt | 是 | **否** | **否** | **否** | 访问计划不存在。 |
| 3 | `ACCOUNT_CONTEXT_REQUIRED` | `400` | desktop-bearer, access-plan, access-receipt | 是 | **否** | 是 | **否** | D-70/D-86 #24 目标拒绝码：绑定计费/治理主体的请求缺失或未确认 X-Billing-Account，禁止静默回退个人 BillingAccount。 |
| 4 | `ACCOUNT_FORBIDDEN` | `403` | desktop-bearer, access-plan, access-receipt | 是 | **否** | **否** | **否** | governance：账户不是当前用户的 active Membership。 |
| 5 | `ACCOUNT_MISMATCH` | `403` | desktop-bearer, access-plan, access-receipt | 是 | **否** | 是 | **否** | 访问计划或请求资源与 X-Billing-Account 所选账户主体不匹配。 |
| 6 | `ACCOUNT_REQUIRED` | `400` | desktop-bearer, access-plan, access-receipt | 否 | **否** | **否** | **否** | 过渡期兼容码：X-Billing-Account 缺失或不是合法 UUID。 |
| 7 | `CLAIM_TICKET_EXPIRED` | `410` | desktop-bearer, access-plan | 是 | **否** | **否** | **否** | 领取 ticket 已过期。 |
| 8 | `EXPLICIT_GAP_NOT_MOUNTABLE` | `409` | desktop-bearer, access-plan | 是 | **否** | 是 | **否** | 显式缺口不可挂载。 |
| 9 | `IDEMPOTENCY_CONFLICT` | `409` | desktop-bearer, access-receipt | 是 | **否** | **否** | **否** | 回执幂等键已用于不同内容。 |
| 10 | `INCOMPLETE_RECEIPT_ITEMS` | `400` | desktop-bearer, access-receipt | 是 | **否** | **否** | **否** | 回执条目不完整。 |
| 11 | `INVALID_CLAIM_TICKET` | `403` | desktop-bearer, access-plan | 是 | **否** | **否** | **否** | 领取 ticket 无效。 |
| 12 | `INVALID_RECEIPT_ITEM` | `400` | desktop-bearer, access-receipt | 是 | **否** | **否** | **否** | 回执条目非法。 |
| 13 | `INVALID_REQUEST` | `422` | desktop-bearer, access-plan, access-receipt | 是 | **否** | **否** | **否** | Store 请求参数或 JSON body 非法；部分路径返回 400。 |
| 14 | `METHOD_NOT_ALLOWED` | `405` | desktop-bearer, access-plan, access-receipt | 是 | **否** | **否** | **否** | Store 或访问计划端点方法不允许。 |
| 15 | `PERMISSION_TIER_EXCEEDS_STORE_BOUNDARY` | `403` | desktop-bearer, access-plan | 是 | **否** | **否** | **否** | 权限层级超出 Store 边界。 |
| 16 | `PLAN_ALREADY_FINALIZED` | `409` | desktop-bearer, access-receipt | 是 | **否** | **否** | **否** | 访问计划已终结。 |
| 17 | `PLAN_DIGEST_MISMATCH` | `409` | desktop-bearer, access-receipt | 是 | **否** | **否** | **否** | 访问计划摘要不匹配。 |
| 18 | `PLAN_SNAPSHOT_MISMATCH` | `409` | desktop-bearer, access-plan, access-receipt | 否 | **否** | 是 | **否** | 桌面端本地确认前复验发现计划编码或 frozenPlanDigest 与预览快照不一致（防 TOCTOU）。 |
| 19 | `PROVISIONING_RATE_LIMITED` | `429` | desktop-bearer, access-plan, access-receipt | 是 | **否** | 是 | **否** | D-69/D-86 #7 桌面首登静默建档触发 IP（3/h、10/d）或设备指纹（2/d）防滥用阈值。 |
| 20 | `access-plan-partial-blocked` | `409` | desktop-bearer, access-plan, access-receipt | 否 | **否** | **否** | **否** | 必选（all）组件未全部 succeeded，整单锁定 partial_blocked 并阻断自动化与方案派发。 |
| 21 | `desktop-account-ambiguous` | `403` | desktop-bearer, access-plan, access-receipt | 是 | **否** | 是 | **否** | 同一 (iss, sub) 对应多条 ExternalIdentity。 |
| 22 | `desktop-account-disabled` | `403` | desktop-bearer, access-plan, access-receipt | 是 | **否** | 是 | **否** | 映射用户 is_active=False。 |
| 23 | `desktop-account-not-linked` | `403` | desktop-bearer, access-plan, access-receipt | 是 | **否** | 是 | **否** | (iss, sub) 没有 ExternalIdentity；当前不自动建档（D-69 待实现）。 |
| 24 | `desktop-auth-unconfigured` | `503` | desktop-bearer, access-plan, access-receipt | 是 | **否** | 是 | **否** | 服务端缺少 SAGE_DESKTOP_OIDC_ISSUER 或 SAGE_DESKTOP_OIDC_JWKS_URI。 |
| 25 | `desktop-bearer-required` | `401` | desktop-bearer, access-plan, access-receipt | 是 | **否** | 是 | **否** | 无 Authorization 头、不是 Bearer，或仅带 cookie/query token。 |
| 26 | `desktop-request-invalid` | `400` | desktop-bearer, access-plan, access-receipt | 是 | **否** | 是 | **否** | 查询参数、JSON body、Content-Length 或其他请求形状非法。 |
| 27 | `desktop-token-scope-denied` | `403` | desktop-bearer, access-plan, access-receipt | 是 | **否** | 是 | **否** | token scope 不包含该端点声明的 scope。 |

### 附录 F：`OperatingScope` 六维元组三仓字段级对撞矩阵（`XREPO-08`）

| 维度 / 属性 | `Sage-Native-soul` (`sage-operating-scope-v1`) | `Sage-2.0` 后端 (`store_operating_scope.py`) | `Sage-2.0` 前端 (`scope-validator.ts`) | `Sanbao` (`access-plan-item-mounters.ts`) | 裁决建议（`Epoch 1.4`） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `schema_version` | **无**（`additionalProperties: false` 禁传） | **必填** `"1.0"` | 校验弱化 | 未校验 | 统一为必填 `"1.0"` |
| `brand` | 必填标量 `string` (1..64) | 必填 | 必填 | 未强校验 | 统一支持单值或受控集合 |
| `market` | 必填枚举 `US/DE/UK/JP/FR/CA/AU/EU/GLOBAL` | 必填 ISO-3166 alpha-2 集合 | 漏 ISO-3166 集合校验 | 未强校验 | 统一 ISO-3166 alpha-2 + `GLOBAL` |
| `channel` | 枚举含 `multi_channel`（缺 `instagram`/`reddit`） | 枚举含 `instagram`/`reddit`（缺 `multi_channel`） | 部分校验 | 未强校验 | 取并集并定义通配语义 |
| `site` / `category` / `sku_scope` | **必填**（禁真实 `B0*` ASIN） | **不存在** | **不存在** | **不存在** | 裁决保留于 `product` 子对象或独立维 |
| `product` / `period` / `campaign` | **不存在**（禁传） | **必填**（区间/对象） | 漏公历解析 / `732` 天上限 | **不存在** | 正式纳入 `v2` 并在 Schema 锁定 |
| `account_label` | **不存在** | **不存在** | **不存在** | **读取幽灵字段** (`L674`) | 从 `Sanbao` 移除，改为账户上下文头 |

### 附录 G：双 Nginx 拓扑路由、`Authorization`、CORS 与日志脱敏对照表（`XREPO-09`）

| 请求路径 / 行为 | `Sanbao` / 外部 Agent 需求 | 主站 `docker-nginx.conf` | 旧宿主机 `prod-20261107/nginx-sagegogo.conf` | 独立容器 `store-nginx.conf` | 风险诊断 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/api/desktop/*` | Bearer JWT 必透传 | `L189-L201` **恢复透传** | 转主站（非 Store 域名主入口） | `L80` 匹配 `/api/` 且全局透传 | 主站正常；需统一双拓扑 |
| `= /mcp/v1` | `sk-sage-*` Bearer 透传 + 29m 上传 | `L205-L219` **恢复透传** | `L133-L150` 透传回源 `9444` | `L80` 匹配 `/mcp/` | 正常 |
| `/mcp/v1/`（尾斜杠） | 部分客户端自动补斜杠 | 落入 server 剥头 / 404 | **`L170` 301 跳主站** | 匹配 `/mcp/` | **断链** |
| `/.well-known/*` | OIDC / MCP 发现元数据 | 正常静态/应用处理 | **`L170` 301 跳主站** | `L73` `location ~ /\.` **返 404!** | **严重冲突** |
| `OPTIONS` CORS 预检 | 浏览器 MCP 客户端与 Web 跨域 | 未显式配置 | 未显式配置 | 未显式配置 | 跨域调用阻断 |
| `/releases` & `/releases/latest-mac.json` | 200/跟随 302 + `no-cache` | `L227-L232` 302 且**缺 `no-cache`** | 不适用 | 不适用 | CDN 缓存陈旧清单 |
| `access_log` 查询串脱敏 | 禁记录 OAuth `code`/`state` | 需核查 `sage_no_query` | 需核查 | **`store.sagegogo.com.conf:L31` 未脱敏** | 令牌/code 落盘泄漏 |

### 附录 H：`purchase-2026-12` 12 档标准 SKU + `enterprise` 跨仓对账表（`XREPO-06`）

| SKU / 档位 | 类别与账户类型 | Soul 标价 (CNY) | Soul Credits | 关键属性 (`Soul`) | `Sage-2.0` `billing_products_2026_12.json` | 对齐状态 |
| :--- | :--- | :---: | :---: | :--- | :--- | :---: |
| `pro` (月付) | plan (`personal`) | `¥199` | `2000` | `fixed_term` | 存在（`credits` 为 `str`） | 数值一致 |
| `pro` (年付) | plan (`personal`) | `¥1990` | `2000/月` | `fixed_term` | 存在（`credits` 为 `str`） | 数值一致 |
| `pro_plus` (月付) | plan (`personal`) | `¥499` | `6000` | `fixed_term` | 存在（`credits` 为 `str`） | 数值一致 |
| `pro_plus` (年付) | plan (`personal`) | `¥4990` | `6000/月` | `fixed_term` | 存在（`credits` 为 `str`） | 数值一致 |
| `ultra` (月付) | plan (`personal`) | `¥1990` | `26000` | `fixed_term` | 存在（`credits` 为 `str`） | 数值一致 |
| `ultra` (年付) | plan (`personal`) | `¥19900` | `26000/月` | `fixed_term` | 存在（`credits` 为 `str`） | 数值一致 |
| `teams` (月付) | plan (`business`) | `¥699` | `8000` | `fixed_term` | 存在（`credits` 为 `str`） | 数值一致 |
| `teams` (年付) | plan (`business`) | `¥6990` | `8000/月` | `fixed_term` | 存在（`credits` 为 `str`） | 数值一致 |
| `enterprise` | plan (`business`) | 线下定制 | 线下定制 | `min_seats=10` | **缺失**（仅 12 行标准档） | 需对齐线下指引 |
| `credits_pack_1k` | pack (`personal`) | `¥119` | `1000` | `requires_active_business_plan=`False`` | 存在（缺显式布尔键） | 需补约束字段 |
| `credits_pack_5k` | pack (`personal`) | `¥549` | `5000` | `requires_active_business_plan=`False`` | 存在（缺显式布尔键） | 需补约束字段 |
| `credits_pack_10k_biz` | pack (`business`) | `¥990` | `10000` | `requires_active_business_plan=`True`` | 存在（缺显式布尔键） | 需补约束字段 |
| `credits_pack_50k_biz` | pack (`business`) | `¥4690` | `50000` | `requires_active_business_plan=`True`` | 存在（缺显式布尔键） | 需补约束字段 |

> **开关矩阵对照**：`Soul` 登记 `SAAS_SUBSCRIPTION_BILLING_ENABLED: true`、`STORE_SUPPLY_ACTIVATION_ENABLED: false`、`STORE_WORKFLOW_LIVE_CHARGE_ENABLED: false`、`EXTERNAL_PLATFORM_WRITE_L2_L4_ENABLED: false`、`SELF_SERVICE_REFUND_ENABLED: false`；`Sage-2.0/backend/settings.py` 默认全 `False` 且第 245 行硬编码忽略 env；`D-87.3` 使用 `BILLING_SALES_ENABLED` / `BILLING_CREDITS_PURCHASE_ENABLED` 不同命名（`SOUL-23` / `XREPO-18`）。

### 附录 I：Batch 1 → Batch 4 执行依赖 DAG（Mermaid）

```mermaid
flowchart TD
    subgraph B1["Batch 1：三仓零耦合并行（严禁改 contracts-pin 哈希）"]
        B1S["Sage-Native-soul Track-1<br/>SOUL-01..15, 23..26 (19 项)"]
        B1W["Sage-2.0 单仓<br/>STORE-01..42 (42 项, 11 P0)"]
        B1D["Sanbao 单仓<br/>SANBAO-01..46 (46 项, 10 P0)"]
    end
    subgraph B2["Batch 2：灵魂仓先手升契约（Epoch 1.4）"]
        B2S["SOUL Track-2 (11 项) + H-S6 8 项新契约<br/>重算 contracts-pin.json"]
    end
    subgraph B3["Batch 3：双产品重钉与跨仓联调"]
        B3W["Sage-2.0 重钉 Epoch 1.4<br/>+ 真实 HTTP 契约对撞"]
        B3D["Sanbao 重钉 Epoch 1.4<br/>+ 官方公钥环 / 错误文案"]
        B3E["XREPO-01..18 跨仓联合 E2E<br/>(Django + PG16 + Sage.app)"]
    end
    subgraph B4["Batch 4：上线前真机真钱演练（无 mock）"]
        B4G["7 项演练全部 verified-written 签认<br/>方可开启真实商业收款开关"]
    end
    B1S --> B2S
    B1W --> B3W
    B1D --> B3D
    B2S --> B3W
    B2S --> B3D
    B3W --> B3E
    B3D --> B3E
    B3E --> B4G
```

### 附录 J：全生态 37 模块健康度总索引（联动 `05-segmented-findings-and-actions.json`）

> 本索引汇总全部 **37 个 MECE 模块**（`S-M1..S-M8` × 8 + `W-M1..W-M11` × 11 + `D-M1..D-M12` × 12 + `H-S1..H-S6` × 6 = **37**），完整机读评价与关联行动 ID 见 [05-segmented-findings-and-actions.json](./05-segmented-findings-and-actions.json)。

| 域 | 模块区间 | 数量 | 关联详报告 | 核心问题桶 |
| :--- | :--- | :---: | :--- | :--- |
| `Sage-Native-soul` | `S-M1 .. S-M8` | **8** | [01-repo-soul-audit.md](./01-repo-soul-audit.md) | `SOUL-01..SOUL-30`（30 项） |
| `Sage-2.0` | `W-M1 .. W-M11` | **11** | [02-repo-sage-2.0-audit.md](./02-repo-sage-2.0-audit.md) | `STORE-01..STORE-42`（42 项） |
| `Sanbao` | `D-M1 .. D-M12` | **12** | [03-repo-sanbao-audit.md](./03-repo-sanbao-audit.md) | `SANBAO-01..SANBAO-46`（46 项） |
| `Tri-Repo` 跨仓接缝 | `H-S1 .. H-S6` | **6** | 本报告（`04-holistic-tri-repo-audit.md`） | `XREPO-01..XREPO-18`（18 项） |
| **全生态合计** | **37 模块** | **37** | **4 份报告严格 4-Bucket MECE 隔离** | **118 单仓 + 18 跨仓 = 136 项** |

### 附录 K：Batch 4 上线前 7 项人工演练签收标准卡（Exit Checklist）

| 演练编号 | 演练名称 | 前置条件 | 关键通过判据（严禁 mock） | 回滚触发条件 |
| :---: | :--- | :--- | :--- | :--- |
| `DRILL-01` | 真实 macOS Keychain 授权/拒绝 | 关闭 `--use-mock-keychain`、签名公证包 | 首次弹窗正常；点击「拒绝」后 `session-vault.sealed.v1` 文件 SHA-256 保持不变且 UI 友好提示重试 | 文件被删或覆盖为空 |
| `DRILL-02` | PSP Webhook ±10s 偏移与重放 | 真实沙箱/小额实付回调 | 重复通知微差 `paid_at` 返 `200` 幂等；`+10s` 偏移不拒单；生产零 `sandbox-*` 前缀 | 出现任何 `500` 或双倍入账 |
| `DRILL-03` | 注销防幽灵账户复活 | 桌面已登录并缓存有效 JWT | Web 端彻底注销后，桌面端立即发起 `/api/desktop/*` 必返 `401`，本地保险箱清空且 DB 零新 User 生成 | 产生新 User 或返 `200` |
| `DRILL-04` | 多账户/企业主体与吊销刷新 | 同机准备 A/B 两账户 + 企业主体 | A→B 切换零 `store-signups` 串漏；企业 `X-Billing-Account` 可读取/操作；撤权后重连立即失效旧 Credits 缓存 | 串户或继续显示旧余额 |
| `DRILL-05` | `store.sagegogo.com` MCP 全 11 工具 | 部署统一 Nginx + `sage_no_query` 日志 | `OPTIONS` 预检、`/.well-known/*`、`/mcp/v1/` 均正常；按官网文档逐一调通 11 工具（含空桩诚实标注）；日志零 `?code=`/`?state=` | 出现 301/404 或日志明文查询串 |
| `DRILL-06` | `sage://` 冷启动 + `.sagepack` 篡改拦截 | 退出 `Sage.app` + 准备自签/篡改公钥包 | 点击深链冷启动直达配对抽屉；自签包与篡改 `pinnedPublicKeyPem` 包 100% 拒装；合法包回执实时刷新 Web 状态 | 任何篡改包通过验签 |
| `DRILL-07` | `0.3.1` 更新演练 + `VOC → Shopify` 草稿 | 测试版 `0.3.1` 清单 + 测试 Shopify 店铺 | 官网保留 DMG SHA-256 与体积；更新器安全跟随 302 升级；首链 VOC 经人工签认仅写入 `unpublished` 草稿主题 | 校验和隐藏或写入 `main` 主题 |

### 附录 L：`Sanbao` 全量 23 条出站 HTTP 路径 ↔ 双 Nginx 策略逐条对账表（`XREPO-09`）

> 全仓扫描 `Sanbao/apps/sage-shell/src/` 共识别 **`23`** 条去重出站路径字面量。最关键发现：`/.well-known/mcp.json`（MCP 连接器发现）在旧宿主机 Nginx 被 `301` 误跳、在独立容器 `store-nginx.conf:L73` 被 `location ~ /\.` **直接拦截返 `404`**。

| # | 出站路径前缀 | 代表锚点（命中次数） | 鉴权要求 | 主站 `docker-nginx.conf` | 旧 `prod-20261107` Nginx | `store-nginx.conf` |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: |
| 1 | `/.well-known/mcp.json` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/extensions/connector-registry.ts:L7-L7] (1) | 允许无鉴权发现 | 需核查 | **301 误跳** (`L170`) | **404 拦截** (`L73` `~ /\.`) |
| 2 | `/.well-known/openid-configuration` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/authority/oidc-config.ts:L121-L121] (1) | IdP 发现 (auth 域) | 外域/OIDC | 301 误跳 (`L170`) | **404 拦截** (`L73`) |
| 3 | `/api/desktop` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L2-L2] (2) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 4 | `/api/desktop/account` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L15-L15] (2) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 5 | `/api/desktop/billing` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L808-L808] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 6 | `/api/desktop/connectors/impact` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L221-L221] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 7 | `/api/desktop/knowledge/query-preview` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L235-L235] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 8 | `/api/desktop/knowledge/resource-tree` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L224-L224] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 9 | `/api/desktop/knowledge/validate-range` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L226-L226] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 10 | `/api/desktop/operations` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-governance-client.ts:L238-L238] (2) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 11 | `/api/desktop/orders` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L817-L817] (2) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 12 | `/api/desktop/store/access-plans` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-store-client.ts:L938-L938] (4) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 13 | `/api/desktop/store/accounts` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-store-client.ts:L236-L236] (5) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 14 | `/api/desktop/store/drafts` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-store-client.ts:L1101-L1101] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 15 | `/api/desktop/store/files` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-store-client.ts:L914-L914] (3) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 16 | `/api/desktop/store/quotes` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-store-client.ts:L1068-L1068] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 17 | `/api/desktop/store/runs` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-store-client.ts:L869-L869] (10) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 18 | `/api/desktop/store/sentiment/estimate` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-store-client.ts:L1064-L1064] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 19 | `/api/desktop/store/signups` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-store-client.ts:L866-L866] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 20 | `/api/desktop/store/workflows` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/desktop-store-client.ts:L862-L862] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 21 | `/api/desktop/subscriptions` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L809-L809] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 22 | `/api/desktop/usage` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/commerce/cloud-commerce-client.ts:L814-L814] (1) | 桌面 Bearer JWT 透传 | 透传 (`L189-L201`) | 转主站 (`L170`) | 透传 (`L80`) |
| 23 | `/mcp/v1` | [Sanbao@d634ccfd \| apps/sage-shell/src/main/domain/automation-store.ts:L72-L72] (2) | `sk-sage-*` Bearer 透传 | 透传 (`L205-L219`) | 透传 (`L133-L150`) | 透传 (`L80`) |

### 附录 M：`H-S6` 建议新增 / 扩充 8 份运行时契约的最小字段草案（供 `Epoch 1.4` Batch 2 直接启动）

| 契约文件 | 建议顶层必填字段（Draft 2020-12，`additionalProperties: false`） | 关键安全不变量 | 消费方 |
| :--- | :--- | :--- | :--- |
| `sage-deeplink-uri-v1.schema.json` | `scheme: "sage"`, `host: "store"`, `path: "/access-plan"`, `query_keys: ["code"]`, `code_pattern` | 仅允许单一 `code` 参数，禁 `&`、路径穿越与旧 `sage://workflows/*` | `Store` 生成 / `Sanbao` 解析 |
| `sage-desktop-update-feed-v1.schema.json` | `currentRelease`, `releases[].updateTo.{version,pub_date,url,sha256}`, `dmg_url`, `dmg_sha256`, `dmg_size_mb`, `cache_control` | 双制品 SHA-256 必须 64 位小写 hex；响应必须携带 `Cache-Control: no-cache` | `Sanbao` 生成与更新 / `Store` 下载页 |
| `sage-ingress-routing-contract-v1.schema.json` | `hosts[]`, `routes[].{path,methods,auth_header_passthrough,cors_preflight,log_format}` | `/.well-known/mcp.json` 豁免 dotfiles 404；`/mcp/v1` 与 `/mcp/v1/` 语义一致；日志禁用 query string | `Store` 双 Nginx 拓扑 / 运维 |
| `sage-artifact-bundle-v1.schema.json` | `schema: "sage.sagepack.v1"`, `kid`, `public_key_pin_ring[]`, `signature_alg: "ed25519"`, `manifest.files[]` | 严禁从下载响应体读取 `pinnedPublicKeyPem`；与 `AccessPlan` `hmac-sha256` 双层物理分离 | `Store` 签发 / `Sanbao` 验签挂载 |
| `registries/sage-egress-allowlist-v1.json` | `domains[].{host,purpose,owner_service,allow_redirects,tls_pin_policy}`, `dynamic_revocation_policy` | 禁止隐式通配 `*`；动态 `revocation_endpoint` 必过 SSRF 私有 IPv4/IPv6 校验 | `Store` `egress_proxy` / `Sanbao` |
| `sage-mcp-tools-v1.schema.json` | `tools[].{name,action_tier,status,input_schema,output_schema,billing_rule_zh,billing_rule_en}` | `status: "enabled" / "stub" / "deprecated"`；文档与 `install/market.md` 强制由此派生 | `Store` 后端+文档 / `Sanbao` MCP 调用 |
| `sage-account-erasure-revocation-v1.schema.json` | `erasure_sequence[]`, `revocation_reason: "account_deleted"`, `tombstone_ttl_days`, `host_signature_alg` | 强制 `revoke_all_user_desktop_tokens` 先于删 `ExternalIdentity`；阻断 `D-69` 幽灵重建 | `Soul` / `Store` / `Sanbao` |
| `registries/sage-error-codes-v1.json`（扩充） | 为全量 131 码增 `seller_copy_zh`, `seller_copy_en`, `seller_action_hint`, `code_class` | 文案本身必须通过 `D04-05` 24 规则净室扫描；区分 HTTP 拒绝码与核算器纯业务 `ReasonCode` | `Store` / `Sanbao` UI 与主进程 |

### 附录 N：全生态 37 个 MECE 模块健康度与运行真态总览表（与 `05` JSON 严格 1:1 对齐）

| 模块 ID | 归属仓库 | 模块名称 | 运行真态 | 关键关联问题 |
| :---: | :--- | :--- | :---: | :--- |
| `S-M1` | `Sage-Native-soul` | 顶层宪法与 Agent 导航底座 | `SPEC-CONTRACT` | `SOUL-06`, `SOUL-09`, `SOUL-13` |
| `S-M2` | `Sage-Native-soul` | 架构决策总册与治理签认台账 | `SPEC-CONTRACT` | `SOUL-10`, `SOUL-13`, `SOUL-23` |
| `S-M3` | `Sage-Native-soul` | 六仓 MECE 能力审计与锁步发版路线图 | `SPEC-CONTRACT` | `SOUL-08`, `SOUL-12`, `SOUL-13`, `SOUL-24` |
| `S-M4` | `Sage-Native-soul` | 产品 PRD 四件套、职责槽规格与离线 HTML 蓝图 | `SPEC-CONTRACT` | `SOUL-04`, `SOUL-07`, `SOUL-26` |
| `S-M5` | `Sage-Native-soul` | 六类能力接入标准与跨仓工作流/平台底座 | `SPEC-CONTRACT` | `SOUL-07`, `SOUL-25` |
| `S-M6` | `Sage-Native-soul` | 跨端机器契约核心协议簇（Schemas & Fixtures） | `SPEC-CONTRACT` | `SOUL-17`, `SOUL-20`, `SOUL-22`, `SOUL-30` |
| `S-M7` | `Sage-Native-soul` | 跨端注册表、目录与机器追溯绑定簇 | `SPEC-CONTRACT` | `SOUL-16`, `SOUL-18`, `SOUL-19`, `SOUL-21`, `SOUL-27`, `SOUL-28`, `SOUL-29` |
| `S-M8` | `Sage-Native-soul` | 宪法门禁套件、Pages 构建流水线与 `drafts/` 隔离 | `SPEC-CONTRACT` | `SOUL-01`, `SOUL-02`, `SOUL-03`, `SOUL-05`, `SOUL-11`, `SOUL-14`, `SOUL-15` |
| `W-M1` | `Sage-2.0` | 静态官网与双语构建编译管线 | `HALF-WIRED` | `STORE-08`, `STORE-09`, `STORE-21`, `STORE-38` |
| `W-M2` | `Sage-2.0` | 官网账户中心、认证前端、收银台与 32 条桥接页 | `HALF-WIRED` | `STORE-25`, `STORE-39` |
| `W-M3` | `Sage-2.0` | Store V2 壳层、发现目录、六维漏斗与对比台 | `HALF-WIRED` | `STORE-10`, `STORE-11`, `STORE-12`, `STORE-22`, `STORE-28`, `STORE-40` |
| `W-M4` | `Sage-2.0` | Store V2 在线沙盒试用、Web 执行向导与远程派发 | `HALF-WIRED` | `STORE-03`, `STORE-29` |
| `W-M5` | `Sage-2.0` | Store V2 运行控制台、额度账单、交付物与密钥/设备码 | `STATIC-MOCK` | `STORE-01`, `STORE-02`, `STORE-04`, `STORE-12`, `STORE-30` |
| `W-M6` | `Sage-2.0` | Store V2 治理五子页、缺口反馈与内部三权评审台 | `STATIC-MOCK` | `STORE-03`, `STORE-12`, `STORE-20`, `STORE-31`, `STORE-40` |
| `W-M7` | `Sage-2.0` | Django 身份认证、OIDC RP、三轨鉴权与账户生命周期 | `HALF-WIRED` | `STORE-24`, `STORE-26`, `STORE-27`, `STORE-32`, `STORE-41` |
| `W-M8` | `Sage-2.0` | Django `commerce` 套餐、支付、Credits、席位与退款 | `HALF-WIRED` | `STORE-05`, `STORE-06`, `STORE-13`, `STORE-14`, `STORE-16`, `STORE-23` |
| `W-M9` | `Sage-2.0` | Django Store V1.3/V2、MCP、设备流、`AccessPlan` 与 `.sagepack` | `HALF-WIRED` | `STORE-05`, `STORE-07`, `STORE-15`, `STORE-33`, `STORE-34`, `STORE-42` |
| `W-M10` | `Sage-2.0` | Django `desktop_governance` 端云治理账本与只追加审计 | `REAL-E2E` | `STORE-19`, `STORE-35`, `STORE-36`, `STORE-42` |
| `W-M11` | `Sage-2.0` | Docker、Nginx 剥头/路由、`egress` 沙箱与 `gate.sh` | `HALF-WIRED` | `STORE-07`, `STORE-17`, `STORE-18`, `STORE-19`, `STORE-20`, `STORE-22`, `STORE-37`, `STORE-42` |
| `D-M1` | `Sanbao` | 壳层启动编排、`dsh-app://` 协议、8 导航骨架与上手 | `REAL-E2E` | `SANBAO-12`, `SANBAO-18`, `SANBAO-35`, `SANBAO-43`, `SANBAO-44` |
| `D-M2` | `Sanbao` | 导航面 1 & 2 — 工作流与进行中（Matter 引擎） | `HALF-WIRED` | `SANBAO-13`, `SANBAO-16`, `SANBAO-18`, `SANBAO-36`, `SANBAO-44` |
| `D-M3` | `Sanbao` | 导航面 3 — 收件（Inbox、IM 通道与远程 HMAC 审批） | `HALF-WIRED` | `SANBAO-25`, `SANBAO-33`, `SANBAO-46` |
| `D-M4` | `Sanbao` | 导航面 4 — 成果（交付物、台账与 `.xlsx` 原子回写） | `HALF-WIRED` | `SANBAO-07`, `SANBAO-26`, `SANBAO-27`, `SANBAO-45` |
| `D-M5` | `Sanbao` | 导航面 5 — 专家（53 席、94/93 技能与 4 核算器） | `HALF-WIRED` | `SANBAO-03`, `SANBAO-04`, `SANBAO-46` |
| `D-M6` | `Sanbao` | 导航面 6 — 知识中心（六层归属、RAG 与 `.sagepack`） | `HALF-WIRED` | `SANBAO-23`, `SANBAO-46` |
| `D-M7` | `Sanbao` | 导航面 7 — 扩展（MCP 沙箱、连接器、AST 扫描与市场） | `HALF-WIRED` | `SANBAO-05`, `SANBAO-11`, `SANBAO-28`, `SANBAO-45` |
| `D-M8` | `Sanbao` | 导航面 8 — 自动化（Cron/Watch/Webhook 与巡检引擎） | `HALF-WIRED` | `SANBAO-34`, `SANBAO-45` |
| `D-M9` | `Sanbao` | Host 子进程运行时、进程守护、沙箱与模型路由底座 | `HALF-WIRED` | `SANBAO-05`, `SANBAO-06`, `SANBAO-28`, `SANBAO-29`, `SANBAO-30`, `SANBAO-39`, `SANBAO-40` |
| `D-M10` | `Sanbao` | 身份保险箱、端云商业同步、`AccessPlan` 与租户隔离 | `HALF-WIRED` | `SANBAO-01`, `SANBAO-02`, `SANBAO-08`, `SANBAO-10`, `SANBAO-14`, `SANBAO-23`, `SANBAO-24`, `SANBAO-31`, `SANBAO-32`, `SANBAO-41`, `SANBAO-42` |
| `D-M11` | `Sanbao` | 设置中心、卖家语言卫生（`D04-05`）、零遥测与诊断包 | `REAL-E2E` | `SANBAO-15`, `SANBAO-17`, `SANBAO-46` |
| `D-M12` | `Sanbao` | macOS `arm64` 打包公证、自动更新与 40+ 门禁套件 | `HALF-WIRED` | `SANBAO-09`, `SANBAO-15`, `SANBAO-19`, `SANBAO-20`, `SANBAO-21`, `SANBAO-22`, `SANBAO-37`, `SANBAO-38` |
| `H-S1` | `Tri-Repo` | 三仓契约锁、消费测试深度与 `8/8 VERIFIED-GA` 总校准 | `HALF-WIRED` | `XREPO-01`, `XREPO-02`, `XREPO-14` |
| `H-S2` | `Tri-Repo` | 官网下载分发 `/releases/` ↔ `Sanbao` 更新信任链 | `HALF-WIRED` | `XREPO-07`, `XREPO-18` |
| `H-S3` | `Tri-Repo` | 跨端 OIDC、`D-69` 建档/注销、`D-70` 租户与 Nginx/egress | `HALF-WIRED` | `XREPO-03`, `XREPO-08`, `XREPO-09`, `XREPO-10`, `XREPO-15`, `XREPO-18` |
| `H-S4` | `Tri-Repo` | Store 发现/深链/`AccessPlan`/`.sagepack`/`AccessReceipt` 闭环 | `HALF-WIRED` | `XREPO-04`, `XREPO-05`, `XREPO-11`, `XREPO-12`, `XREPO-13`, `XREPO-16` |
| `H-S5` | `Tri-Repo` | `VOC → Shopify` 首链、53/93/4 资产与商业套餐开闸 | `EXPLICIT-GATED` | `XREPO-06`, `XREPO-17`, `XREPO-18` |
| `H-S6` | `Tri-Repo` | 反向架构校准：漏锁的 8 项高危运行时协议与减负路线 | `SPEC-CONTRACT` | `XREPO-01`, `XREPO-04`, `XREPO-07`, `XREPO-09`, `XREPO-11`, `XREPO-12`, `XREPO-15`, `XREPO-16`, `XREPO-17` |

> **全量校验签注**：本报告所有跨仓源码引用均经脚本逐条核对只读克隆盘面文件存在性与行号边界（`Sage-Native-soul@2442814d`、`Sage-2.0@cc834664`、`Sanbao@d634ccfd`），无任何单仓项重复抄录进 `XREPO-01..XREPO-18`。

### 附录 O：全生态 136 项行动优先级 × 执行批次汇总表（无单仓重复抄录）

> 本表仅汇总统计量与批次归属，具体单仓整改细目与源码修复方案请直接查阅 `01` / `02` / `03` 报告，跨仓细目见本报告 §7。

| 行动桶 | 归属报告 | 总数 | `P0` / `C0` | `P1` / `C1` | `P2` / `C2` | 执行批次 | 是否改 `contracts-pin` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `SOUL-*` Track-1 | `01-repo-soul-audit.md` §10.1 | **19** | 2 | 11 | 6 | Batch 1 | 否（`Epoch 1.3` 不变） |
| `SOUL-*` Track-2 | `01-repo-soul-audit.md` §10.2 | **11** | 1 | 6 | 4 | Batch 2 | **是（升 `Epoch 1.4`）** |
| `STORE-*` 单仓 | `02-repo-sage-2.0-audit.md` §12 | **42** | 11 | 22 | 9 | Batch 1 | 否 |
| `SANBAO-*` 单仓 | `03-repo-sanbao-audit.md` 终章 | **46** | 10 | 18 | 18 | Batch 1 | 否 |
| `XREPO-*` 跨仓协同 | 本报告（`04`）§7 | **18** | 7 | 9 | 2 | Batch 2→3→4 | **是（随 `Epoch 1.4` 重钉）** |
| **全生态合计** | **4 份严格隔离报告** | **136** | **31** | **66** | **39** | **Batch 1→4** | — |

### 附录 P：跨仓发版列车 `Epoch 1.3 → 1.4` 锁步切换与回滚熔断判据

| 阶段 | 切换动作 | 强制前置门 | 异常回滚触发器 | 回滚动作与 RTO 目标 |
| :---: | :--- | :--- | :--- | :--- |
| **Step 0** | 完成 Batch 1 三仓零耦合并行修复 | `contracts-pin.json` 指纹保持 `71f2bad9...` | 单仓 CI 任意门禁红灯 | 仅回滚对应单仓 PR（`<= 5 min`） |
| **Step 1** | `Sage-Native-soul` 合入 Track-2 + `H-S6` 8 新契约并签发 `Epoch 1.4` | 8-Gate + `check-contracts.mjs` + `trace-chain` 全绿 | 任一新 Schema 与现有夹具互斥 | 撤回 tag，保持 `Epoch 1.3` 冻结 |
| **Step 2** | `Sage-2.0` 先行重钉 `Epoch 1.4` + DB Expand-Only 迁移 + 部署兼容层 | 支持 `phone_number_verified`、`409`、保留 `seat_id` 摘要语义 | 迁移锁表或 `desktop_auth` 401/403 突增 | 仅回滚应用镜像（迁移只增不删，`<= 10 min`） |
| **Step 3** | `Sanbao` 重钉 `Epoch 1.4` + 内置 Ed25519 公钥环 + 发布公证 `0.3.1` | 通过 `DRILL-01..07` 全部真机真钱演练 | 合法 `.sagepack` 验签失败或更新器 302 失败 | 立即切换 `/releases/latest-mac.json` 回退至 `0.3.0`（`<= 5 min`，前提已加 `no-cache`!） |
| **Step 4** | 开启 `purchase-2026-12` 生产售卖开关（保持 `L2-L4` 外写关闭） | `DRILL-02`（PSP）+ `DRILL-03`（防幽灵复活）书面签认 | 微信/支付宝回调 500 > 0 或出现幽灵账号 | 立即置 `BILLING_SALES_ENABLED=False`（`<= 2 min`） |

### 附录 Q：关键术语与跨仓裁决速查（防歧义索引）

| 易混概念 | 权威口径（`Epoch 1.4` 推荐唯一表述） | 禁用或已淘汰口径 |
| :--- | :--- | :--- |
| `AccessPlan` 签名 vs `.sagepack` 签名 | `AccessPlan` = 服务端 `HMAC-SHA256` + 客户端摘要核验；`.sagepack` = 服务端 `Ed25519` + 客户端编译期公钥环 | 禁止统称「AccessPlan Ed25519 验签」 |
| `artifact_verified` vs `e2e_verified` | 前者仅代表二进制签名/公证/静态哈希锁；后者代表无 mock 真机真钱端到端闭环 | 禁止将 `6/22 mock-keychain` 标为 `VERIFIED-GA` |
| `phone_verified` vs `phone_number_verified` | 遵循 OIDC Core 标准声明 `phone_number_verified` + E.164 `+` 前缀 | 淘汰非标准 `phone_verified` |
| `OFFICIAL_REVIEW_PUBLISH_REQUIRED` | HTTP `409`（三权五门治理闸门阻断） | 淘汰 `Store` 实返 `403` |
| `106` vs `119` 桌面路由计数 | 106 = 路径常量数；119 = `方法×路径` 权限矩阵条目数 | 禁止混写同一分母不加说明 |
| `D-71` scope 过渡截止日 | **`2027-03-21`**（与兼容矩阵、Bearer Schema 及后端代码一致） | 淘汰散文笔误 `2026-03-31` |
