# `Sage-Native-soul` 单仓独立深度审计报告（R2 · 2026-12-23）

> **审计范围与隔离声明**：本报告仅针对 **`Sage-Native-soul`**（`/tmp/sage-audit-readonly/Sage-Native-soul`，100% 只读）开展单仓内部资产审计。所有建议项 `SOUL-01..SOUL-22` 严格限定为本仓内部文件、契约、脚本与 CI 修复，**不包含** `Sage-2.0`、`Sanbao` 实现缺陷或跨仓锁步施工任务。所有事实引用均以 `[Sage-Native-soul@2442814d | path/to/file:Lstart-Lend]` 锚定并通过文件行数边界核验。

---

## 0. Step 0 基线与最新增量摸底

### 0.1 仓库基线核验

| 检查项 | 实测结果 |
| :--- | :--- |
| `git remote -v` | `origin https://github.com/zjgulai/Sage-Native-soul.git` (fetch/push) |
| `HEAD` / Tag | `2442814d557ea779995cb78580d62234d71e4603` / tag `v0.3.0`（`origin/main`, `origin/HEAD`） |
| `git status --short` | 干净（0 tracked 改动） |
| 远端分支 | `main`、`develop`、`docs/sage-six-type-access-standard`、`docs/sage-store-first-batch-pages`、`docs/secondary-plan-v2-worktree` |
| `contracts-pin.json` | `pin_format: sage-contracts-pin-v1.1`、`contract_epoch: "1.3"`、`generated_at: "2026-12-21"`、`36/36` 文件 SHA-256 重算 **100% PASS（ok=36, bad=0, missing=0）**；清单自身 SHA-256 = `71f2bad97411e2b581f97076f45f273c3c78aa4d4b71697354975ad5d8a85567` |
| 36 份受锁文件分类 | `schema`: 15、`fixture`: 7、`binding`: 4、`catalog`: 4、`registry`: 3、`validation`: 1、`ruleset`: 1、`prose`: 1 |
| `scripts/` 规模 | 17 个脚本文件，合计 **5,212 LOC**（`check-contracts.mjs` 832 行，距 Kander 850 行上限仅 18 行） |

最近 20 条提交要点：`2442814` 封典 `8/8 VERIFIED-GA` 与 `v0.3.0` Tag；此前 `0eb423d` 升级 Sanbao `6193a99` 基线、`ae5fe36` 收口 `DV-3`、`b39d9aa` 收口 `DV-2`、`afbfb1f` 合入二次规划 v2、`049ea00` 封板 Guard B 追溯链与 Gate 5 探针、`4c22a6a` 封板 `Epoch 1.3` 宪法与夹具。

分支偏离统计（`main...branch`，左为 `main` 领先，右为分支独有）：
- `origin/develop`: **7 / 1**（`012ebc9`，与 `origin/docs/secondary-plan-v2-worktree` 的 `ec567e0` 均为二次规划 v2 平行提交，未合入 `main`）
- `origin/docs/secondary-plan-v2-worktree`: **7 / 1**
- `origin/docs/sage-six-type-access-standard`: **26 / 0**（历史 tag `v1.0.0-constitution-d86`，已完全包含于 `main`）
- `origin/docs/sage-store-first-batch-pages`: **39 / 0**（已完全包含于 `main`）

### 0.2 `0eb423dd..2442814d` 完整增量 diff 审查（`8/8 VERIFIED-GA` 封典）

该提交仅变更 3 个文件（`+53 / -30` 行），`docs/contracts/` 零改动：
1. `README.md`：`updated` 推至 `2026-12-23`，新增 `8 / 8 VERIFIED-GA`、三仓 `v0.3.0` 同源锚点、`Contract Epoch 1.3` 锁、双栈门禁与公证制品摘要行 [Sage-Native-soul@2442814d | README.md:L98-L104]。
2. `docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md`：更新 §7.2 增补快照、§7.3 将 GA ①～⑧ 全量翻转为 `VERIFIED-GA（2026-12-23 封典）` 并新增 §7.4 同源锚点归档 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L272-L309]。
3. `docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md`：将 GA 核验表 ①～⑧ 全量翻转为 `VERIFIED-GA（2026-12-23 封典）` 并追加核销说明 [Sage-Native-soul@2442814d | docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md:L198-L211]。

> **关键发现**：封典提交虽然保持 `docs/contracts/` 零改动，但同时在治理台账 L289 写入了 `"0 oral-relayed"` 字面量，直接触发了 `scripts/check-evidence-sync.mjs` 的定时误报炸弹（详见 §3.2）；且未同步清理 `docs/index.html`、`docs/contracts/README.md`、`capability-trace-manifest.v1.json` 及 `blueprint-stable.html` 中的陈旧快照口径。

---

## 1. 最新封板成色与「一条事实一个家」内部自洽度

对照 `CONSTITUTION.md` [Sage-Native-soul@2442814d | CONSTITUTION.md:L15-L46]、`README.md`、`AGENTS.md`、`CONTEXT.md`、`docs/architecture/*`、`docs/product/*` 与 `docs/index.html`，实测暴露以下内部自相矛盾：

### 1.1 `86` vs `87` 决策分母脑裂（全仓核心文档共 22 处引用 `D-01～D-86` / `86 项`）

- 清单文件 `docs/constitution-manifest.json` 用双字段强行并存 `decisions_master_count: 86` 与 `decisions_max_id: 87`（独立 `D-87` 单列于 `standalone_decisions`）[Sage-Native-soul@2442814d | docs/constitution-manifest.json:L6-L14]。
- `docs/decisions/INDEX.md` 标题已改为 `D-01 ～ D-87` [Sage-Native-soul@2442814d | docs/decisions/INDEX.md:L13-L15]。
- 但至少 8 处核心入口仍只写 `86 项 / D-01～D-86`，不提 `D-87`：
  - `README.md` [Sage-Native-soul@2442814d | README.md:L89-L90]
  - `AGENTS.md` [Sage-Native-soul@2442814d | AGENTS.md:L35-L36]
  - `docs/index.html` [Sage-Native-soul@2442814d | docs/index.html:L203-L204]、[Sage-Native-soul@2442814d | docs/index.html:L364-L365]
  - `docs/product/sage-prd-native-operating-system-blueprint-stable.html` [Sage-Native-soul@2442814d | docs/product/sage-prd-native-operating-system-blueprint-stable.html:L744-L744]、[Sage-Native-soul@2442814d | docs/product/sage-prd-native-operating-system-blueprint-stable.html:L1391-L1391]、[Sage-Native-soul@2442814d | docs/product/sage-prd-native-operating-system-blueprint-stable.html:L1434-L1434]
  - `docs/architecture/sage-audit-six-repo-mece-capabilities-stable.md` [Sage-Native-soul@2442814d | docs/architecture/sage-audit-six-repo-mece-capabilities-stable.md:L312-L312]
  - `docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md` [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L215-L215]
  - `docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md` [Sage-Native-soul@2442814d | docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md:L44-L44]
  - `docs/api/sage-standard-six-type-access-and-acceptance-stable.md` [Sage-Native-soul@2442814d | docs/api/sage-standard-six-type-access-and-acceptance-stable.md:L15-L15]
- 根因在于 `scripts/soul_gate_checks.py` 的 `GATE_3` 把 `("decisions", 86)` 与 `"D-01～D-86"` / `"86 项"` 写死为必需 token [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L246-L282]，反向锁定了文档无法诚实表达 `86+1（D-01～D-87）`。

### 1.2 108 项能力证据态分级口径混用（六级定义 vs 五态分布 vs CTM 三态）

- `sage-audit-six-repo-mece-capabilities-stable.md` 定义了 **6 级**证据状态（含 `METHOD`）[Sage-Native-soul@2442814d | docs/architecture/sage-audit-six-repo-mece-capabilities-stable.md:L29-L38]。
- `README.md` 与 `sage-audit` 汇总行实际只列出 **5 态**（`IMPL-GATE 8 / IMPL-PART 27 / SPEC-ONLY 6 / DESIGN 39 / GAP 28`，无 `METHOD`）[Sage-Native-soul@2442814d | README.md:L96-L96]、[Sage-Native-soul@2442814d | docs/architecture/sage-audit-six-repo-mece-capabilities-stable.md:L323-L323]。
- 而机器真源 `capability-trace-manifest.v1.json` 中 108 项的 `evidence_status` 实际分布为 **`SPEC-ONLY: 99 / IMPL-PART: 8 / GAP: 1`**（`trace_status` 为 `gap: 97 / partial: 8 / planned_wave4: 3`），与文档的 `8 / 27 / 6 / 39 / 28` 截然不同且缺少维度消歧说明 [Sage-Native-soul@2442814d | docs/contracts/bindings/capability-trace-manifest.v1.json:L48-L60]。

### 1.3 损坏的 Markdown 表格（`GATE_7` 漏检）

全仓自动化 Markdown 表格列数扫描检出 **2 处真实语法破损**：
1. `docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md`：表头 L92 为 **4 列**（`包 | 状态 | 资产 | 硬前置门`），但分隔行 L93 仅为 **3 列**（`|---|---|---|`），在 GFM 渲染器中整张 Top-N 条件包表无法成表 [Sage-Native-soul@2442814d | docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md:L92-L95]。
2. `docs/api/sage-standard-six-type-access-and-acceptance-stable.md`：表头 L171 为 **3 列**，但 L177 行在反引号内写入未转义管道符 `` `approved | conditional | rejected` ``，GFM 规范按原始 `|` 拆出 **5 列**，导致表格错列 [Sage-Native-soul@2442814d | docs/api/sage-standard-six-type-access-and-acceptance-stable.md:L171-L177]。
（说明：另对治理台账 §7.2/§7.3 与路线图 GA 表 ③/⑤ 复核，列数本身均一致，无管道符断裂；问题在于 §7.2/§7.3 单元格极长且含大量内联历史/新锚点并存，可读性与维护性偏低。）

### 1.4 陈旧数字、错误日期与迁移残留

| 缺陷 | 实测锚点 | 冲突事实 |
| :--- | :--- | :--- |
| `D-86 #8` / `D-71` 过期笔误 `2026-03-31`（非Draft共 3 处） | [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2442-L2442]、[Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2912-L2912]、[Sage-Native-soul@2442814d | docs/product/sage-prd-native-operating-system-blueprint-stable.html:L1434-L1434] | 机器契约已锁定 `2027-03-21` [Sage-Native-soul@2442814d | docs/contracts/registries/sage-compatibility-matrix-v1.json:L32-L32]、[Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L423-L423] |
| `docs/index.html` 错误码 `130` 与锁数量 `26` | [Sage-Native-soul@2442814d | docs/index.html:L230-L230]、[Sage-Native-soul@2442814d | docs/index.html:L288-L292] | 实际为 **`131` 错误码**与 **`36` 锁** [Sage-Native-soul@2442814d | docs/constitution-manifest.json:L28-L31] |
| `docs/contracts/README.md` 多处陈旧 | [Sage-Native-soul@2442814d | docs/contracts/README.md:L37-L37]（`18 条`）、[Sage-Native-soul@2442814d | docs/contracts/README.md:L41-L44]（`Epoch v1.2` / `14 个`）、[Sage-Native-soul@2442814d | docs/contracts/README.md:L72-L81]（`14 → 18 份受锁文件`） | 实际为 `24 条 D04-05`、`Epoch 1.3`、`36 份` [Sage-Native-soul@2442814d | docs/constitution-manifest.json:L4-L30] |
| 路线图兼容矩阵滞留 `Epoch v1.1 (18 份)` / `D04-05 18 规则` / `12 项` 白名单 / 官网 `0.2.7` | [Sage-Native-soul@2442814d | docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md:L50-L50]、[Sage-Native-soul@2442814d | docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md:L171-L173] | 同文 GA ⑦ 已封典官网 `0.3.0`；兼容矩阵已有 `14` 项接口 [Sage-Native-soul@2442814d | docs/contracts/registries/sage-compatibility-matrix-v1.json:L12-L27] |
| `blueprint-stable.html` 内嵌陈旧快照 | `0.2.7`（3 处）、`d8b04e2`（6 处）、`5e46681c`（3 处）、`18 份`（1 处）、`2026-03-31`（1 处） [Sage-Native-soul@2442814d | docs/product/sage-prd-native-operating-system-blueprint-stable.html:L1339-L1343] | 源头硬编码在 `sync_prd_blueprint_html.py` |
| `D-87.4` 对 `operating-scope.ts` 勘误已落盘，但需关注历史引用残存 | [Sage-Native-soul@2442814d | docs/decisions/D-87-constitution-unification.md:L28-L28] | 核验 `docs/decisions/D-87-constitution-unification.md` 已原位记录 `scope-validator.ts`，但 L40 仍保留陈旧签认边界表述 [Sage-Native-soul@2442814d | docs/decisions/D-87-constitution-unification.md:L40-L40] |
| `docs/governance/test-target-freeze.json` 纪元滞后 | [Sage-Native-soul@2442814d | docs/governance/test-target-freeze.json:L11-L11]（`"contract_epoch": "1.2"`） | 与 `Epoch 1.3` 脱节 |
| 正式层文档仍挂「草案」横幅 | [Sage-Native-soul@2442814d | docs/specs/sage-six-repo-capability-mapping-stable.md:L1-L16]（`status: stable` 但标题与正文仍写「草案（拟议 D-61），不是正式决策」） | 误导消费方对 D-61 生效态的判断 |
| `raci-roster.yaml` 含未填占位符 | [Sage-Native-soul@2442814d | docs/governance/raci-roster.yaml:L31-L32]（`person:store-backend-lead` 待实名）、[Sage-Native-soul@2442814d | docs/governance/raci-roster.yaml:L62-L70]（3 个槽位均 `pending_wave2_provisioning`） | 与已封典的 `v0.3.0` 治理状态存在明显落差 |

### 1.5 `docs/ → drafts/` 隔离穿透（相对链接与 GitHub 绝对 URL 混合泄漏）

虽然 `scripts/check-draft-isolation.mjs` 对豁免文件放行，但在 `docs/` 下仍实测存在多处指向 `drafts/` 的指针或绝对 GitHub 链接：
- 相对路径泄漏（被 `EXEMPT_REL_PATHS` 豁免或位于非扫描语境）：
  - `docs/integration/sage-repo-contribution-pointer-stable.md` [Sage-Native-soul@2442814d | docs/integration/sage-repo-contribution-pointer-stable.md:L46-L46]、[Sage-Native-soul@2442814d | docs/integration/sage-repo-contribution-pointer-stable.md:L160-L160]
- 纯文本 / 行内代码 / GitHub `blob/main/drafts/` 绝对 URL 泄漏（绕过 `check-draft-isolation.mjs` 的正则检查）：
  - `docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md` [Sage-Native-soul@2442814d | docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md:L140-L140]
  - `docs/specs/duty-slot-baseline-part-1.md` [Sage-Native-soul@2442814d | docs/specs/duty-slot-baseline-part-1.md:L46-L47]、[Sage-Native-soul@2442814d | docs/specs/duty-slot-baseline-part-1.md:L78-L81]
  - `docs/specs/duty-slot-baseline-part-4.md` [Sage-Native-soul@2442814d | docs/specs/duty-slot-baseline-part-4.md:L211-L211]
  - `docs/architecture/sage-decisions-native-agenticos-stable.md` [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L562-L562]、[Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L1904-L1904]、[Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2079-L2087]
  - `docs/governance/sage-acceptance-store-access-matrix-stable.md` [Sage-Native-soul@2442814d | docs/governance/sage-acceptance-store-access-matrix-stable.md:L18-L18]、[Sage-Native-soul@2442814d | docs/governance/sage-acceptance-store-access-matrix-stable.md:L264-L289]
  - `docs/governance/sage-acceptance-store-test-targets-stable.md` [Sage-Native-soul@2442814d | docs/governance/sage-acceptance-store-test-targets-stable.md:L188-L189]
  - `docs/governance/sage-plan-dual-product-development-stable.md` [Sage-Native-soul@2442814d | docs/governance/sage-plan-dual-product-development-stable.md:L17-L17]

---

## 2. `docs/contracts/` 机器契约自身的完备性与 Schema 质量

全部 36 份受锁文件 SHA-256 校验通过，但逐文件穿透 Schema、注册表、规则集、绑定与夹具后，发现 **6 项实质性契约质量缺陷**：

### 2.1 `work-packages-138.v1.json` 与 `D-62` / `D-81` / `D-86 #5` 严重冲突（P0）

- **18 包集合对撞**：`D-62` 裁定首批 18 包为 Wave 1（13）+ Wave 2（5）= `WP-D01-01/02/03/06, WP-D08-01, WP-D03-01/05, WP-D06-01/02, WP-D04-04/05, WP-D08-10, WP-D10-01` + `WP-D03-02/06/07/11, WP-ST-DISCOVERY` [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L1970-L1972]。
- 但机器目录 `work-packages-138.v1.json` 的 `first_wave_18_packages` **仅有 9 个 ID 重合**，缺失 `WP-D01-02/03, WP-D03-05/06/07/11, WP-D06-02, WP-D08-10, WP-ST-DISCOVERY`，凭空替换进了另外 9 个 ID（`WP-D02-01, WP-D04-01/02/03, WP-D05-01/02, WP-D07-01, WP-D08-02, WP-D09-01`），且波次变为 **W1=15 / W2=3** [Sage-Native-soul@2442814d | docs/contracts/catalogs/work-packages-138.v1.json:L7-L26]。
- **总量拆分口径漂移**：`summary` 写 `business_workpackages: 116, dev10_platform_packages: 16, first_chain_concurrent_packages: 6, total_tracked: 138` [Sage-Native-soul@2442814d | docs/contracts/catalogs/work-packages-138.v1.json:L5-L5]：
  - `D-81` 定义 DEV-10 为 **15 包**（`P-01..P-15`）[Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2317-L2317]；因 `D-87.3` 将 `P-01` 拆为 `P-01a`/`P-01b` 才使 `check-governance-ledger.py` DAG 计数变为 **16**，但未回写 `D-81` 注释说明。
  - `D-86 #5` 明确切分 **6 条产品线 + 1 条集成线 = 7 条**（A..G）[Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2439-L2439]，而非 `6`。

### 2.2 `sage-d04-05-seller-sanitization-v1.json` 前 17 条规则缺 `severity`

- 规则 #1～#17（L9–L144）均无 `severity` 字段，仅含 `rule_id / category / pattern / flags / forbidden_scope / replacement_guidance` [Sage-Native-soul@2442814d | docs/contracts/sage-d04-05-seller-sanitization-v1.json:L9-L144]。
- 仅规则 #18～#24 显式声明了 `severity`（6 条 `hard_block` + 1 条 `ui_warning`）[Sage-Native-soul@2442814d | docs/contracts/sage-d04-05-seller-sanitization-v1.json:L145-L205]。这与 `D-87.7` 要求区分「硬阻断与 UI 告警两档」不完整，消费端被迫隐式假设缺失即硬阻断。

### 2.3 `capability-trace-manifest.v1.json` 滞留 `18` 规则快照

- 顶层 `d04_05_rule_coverage.desktop_static_gate` 仍记录 `rule_count: 18`、`blocked_expected_matches: "18/24"`、`missing_rule_ids`（6 条缺失）以及 `desktop_runtime_full_24_coverage: false` [Sage-Native-soul@2442814d | docs/contracts/bindings/capability-trace-manifest.v1.json:L23-L46]，与 `2026-12-23` GA 封典口径（`24/24`）直接冲突 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L290-L290]。
- 同时 108 项原子能力中仍有 **97 项 `trace_status: "gap"`**、8 项 `partial`、3 项 `planned_wave4`（0 项五段全闭环）。

### 2.4 `sage-error-codes-v1.json` 字段完备性与枚举差集

- 全量 **131** 码统一仅有 5 个字段：`('code', 'envelopes', 'http', 'sources', 'when')`，**全部缺少**面向卖家的脱敏文案/标题/引导字段（`seller_message` / `user_guidance`），消费端只能各自硬编码提示语 [Sage-Native-soul@2442814d | docs/contracts/registries/sage-error-codes-v1.json:L53-L60]。
- `OFFICIAL_REVIEW_PUBLISH_REQUIRED` 在 `sage-desktop-bearer-v1.schema.json` 与注册表中均标注 `http: 409` [Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L638-L638]、[Sage-Native-soul@2442814d | docs/contracts/registries/sage-error-codes-v1.json:L53-L53]（均已收录，但需统一说明其语义归属三权五门闸门而非单纯冲突态）。
- `sage-deterministic-calculators-v1.schema.json` 的 `$defs.ReasonCode` 有 4/7 枚举值未收录于错误码注册表：`OK`、`NEED_INPUT`、`MOQ_NOT_MET`、`COMPLIANCE_RULE_BREACHED`（建议在 schema/registry 之间显式区分「业务返回码」与「HTTP 拒绝码」）。

### 2.5 JSON Schema `additionalProperties` 宽严不一

- **`sage-bindings-v1.schema.json` 明确放行未知字段**：在 `seats[]`（L83）、`cold_start_bundles[]`（L100）和 `SeatBindingsDocument`（L104）三处显式设置了 **`"additionalProperties": true`**，削弱 Fail-Closed 校验 [Sage-Native-soul@2442814d | docs/contracts/schemas/sage-bindings-v1.schema.json:L83-L104]。
- `sage-desktop-bearer-v1.schema.json` 有 6 个对象定义省略 `additionalProperties`（含 `$defs.ErrorEnvelope` L662、`error` L666、`$defs.Scope` L683、`$defs.Endpoint` L704、`implementation` L751 等）[Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L662-L751]。
- 其他 Schema 补充核实：`sage-store-registration-access-v1.schema.json` 中扫描出的 38 处 `allOf[1]` 均为对基类 `$ref`（如 `ObjectRef` 已设 `additionalProperties: false`）的窄化约束，**不属于**顶层漏设（需如实区分）。`sage-commercial-catalog-purchase-2026-12.v1.schema.json` 与 `capability-trace-manifest-v1.schema.json` 分别有 2 处、1 处对象节点省略 `additionalProperties`。

### 2.6 `seat-bindings.v1.json` 弃用桥接键与夹具覆盖不均衡

- `seat-bindings.v1.json` 仍保留弃用位置序号桥接键 `store_seat_ref: "specialist-seat-06/23/30"` [Sage-Native-soul@2442814d | docs/contracts/bindings/seat-bindings.v1.json:L15-L54]，建议标定弃用退场日或迁入显式 `legacy_compat` 子块。
- 夹具覆盖：`sage-d04-05-seller-sanitization-v1.json` 正例仅 **5 条**（vs 反例 24 条），容易回归误杀；`identity-provisioning` 仅 4 正 / 2 反；`capability-binding.v2.json` 含 5 条扩展资产绑定，但 `contracts-pin.json` 中**没有**对应的 `sage-bindings-v2.schema.json` 独立 Schema 锁。

---

## 3. 派生脚本链与 `scripts/` 宪法校验器的自身盲区

### 3.1 人工真源 vs 脚本派生文件映射

| 层级 | 文件 | 维护方式 |
| :--- | :--- | :--- |
| 人工真源（SoT） | `CONSTITUTION.md`、`CONTEXT.md`、`docs/constitution-manifest.json`、`docs/decisions/D-87-*.md`、`docs/architecture/sage-decisions-native-agenticos-stable.md`、`docs/contracts/**`、`docs/governance/raci-roster.yaml` | 人工/受控决策更新 |
| 脚本派生文件 | `docs/product/sage-prd-native-operating-system-blueprint-stable.html` | 由 `scripts/sync_prd_blueprint_html.py` + `prd_blueprint_parsers.py` 派生 |
| 临时构建产物 | `_site/`（GitHub Pages 静态包） | 由 `scripts/build_pages_site.py` 组装（**未纳入 `docs/knowledge/`**） |

### 3.2 `scripts/` 与 CI 实测盲区（含只读 dry-run 实证）

1. **`check-evidence-sync.mjs` 的 `2026-12-26` 定时误报炸弹（P0）**：
   - 源码用 `text.match(/oral-relayed/g)` 扫描整份治理台账 [Sage-Native-soul@2442814d | scripts/check-evidence-sync.mjs:L65-L75]。
   - 治理台账目前恰好有 2 行命中，**全部是否定性/描述性 `0 oral-relayed`**（L270 `"YAML 0 oral-relayed 硬标准"` 与 L289 `"② 0 oral-relayed 且 DV 全闭环"`）[Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L270-L289]。
   - 实测 dry-run（`node scripts/check-evidence-sync.mjs --check-deadlines-only --today 2026-12-26`）输出：**`[OVERDUE-BLOCKED] Soul ledger still records oral-relayed signoffs past D-67 deadline 2026-12-25 (today=2026-12-26)` → `rc=1`**！`constitution-ci.yml` L10 每日 `01:00 UTC` cron 将于 2026-12-26 必然误红。
2. **3 个 Node 校验脚本漏用 `fs.realpathSync`，macOS `/tmp` 软链下静默 `rc=0` 零输出（P0）**：
   - `scripts/check-draft-isolation.mjs` [Sage-Native-soul@2442814d | scripts/check-draft-isolation.mjs:L120-L122]
   - `scripts/check-release-train.mjs` [Sage-Native-soul@2442814d | scripts/check-release-train.mjs:L169-L171]
   - `scripts/check-trace-chain.mjs` [Sage-Native-soul@2442814d | scripts/check-trace-chain.mjs:L655-L655]（虽在 L16 import 了 `realpathSync` 却未在入口守卫中使用）
   - 实测 dry-run：经 `/tmp/...` 调用三者全部 **stdout 为空、`rc=0`**；改经 `/private/tmp/...` 调用 `check-draft-isolation.mjs` 则正常输出 `PASS check-draft-isolation — 34 formal docs scanned`。
3. **`scripts/sync_prd_blueprint_html.py` 在系统 Python 3.9.6 下直接 `SyntaxError`（P1）**：
   - 实测 dry-run（Python 3.9.6）：`SyntaxError: Non-UTF-8 code starting with '\xe7' in file .../sync_prd_blueprint_html.py on line 107, but no encoding declared` → `rc=1`（缺少 `# -*- coding: utf-8 -*-` 或长三引号 UTF-8 兼容性处理）。
   - 同时硬编码陈旧锚点 `Sanbao@d8b04e2`、`Sage-2.0@5e46681c / abc5ce6`、`0.2.7` [Sage-Native-soul@2442814d | scripts/sync_prd_blueprint_html.py:L101-L106]、[Sage-Native-soul@2442814d | scripts/sync_prd_blueprint_html.py:L225-L254]。
4. **`scripts/build_pages_site.py` 漏发 `docs/knowledge/`（P1）**：
   - `DOCS_SUBDIRS` 仅列出 9 个子目录，遗漏 `"knowledge"` [Sage-Native-soul@2442814d | scripts/build_pages_site.py:L32-L42]；`soul_gate_checks.py` `GATE_6` 的 `required_dirs` 同样漏检 `"knowledge"` [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L543-L546]，导致 `docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md` 不会出现在 GitHub Pages 站点。
5. **CI 工作流遗漏检查与陈旧标签（P1）**：
   - `constitution-ci.yml` 未运行 `check-trace-chain.mjs --manifest-only` 与 `build_pages_site.py --out`，且 L43 仍标为 `Verify contracts pin & Epoch v1.2 self-test` [Sage-Native-soul@2442814d | .github/workflows/constitution-ci.yml:L43-L56]。
   - `pages.yml` L23 与 L44 仍标为 `7-Gate`（实际已是 `8-Gate`）[Sage-Native-soul@2442814d | .github/workflows/pages.yml:L23-L45]。
6. **`GATE_3` 与 `GATE_7` 校验盲区（P1）**：
   - `GATE_3` 仅禁用 `65`、`103/104` 陈旧分母，不检测 `130`、`26`、`14→18`、`0.2.7`、`2026-03-31`，且硬编码 `("decisions", 86)` 与 `"D-01～D-86"` 锁死 [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L246-L312]。
   - `GATE_7` 的 `< 850` 行上限仅覆盖 `STAGE_2_TO_5_LINE_CAP_TARGETS` 与新增文件，不检查修改过的存量文档，也无 Markdown 表格列数检查 [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L37-L68]、[Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L585-L601]。
7. **5 个脚本默认硬编码兄弟仓名 `../Sage`（P2）**：
   - `scripts/check-evidence-sync.mjs` [Sage-Native-soul@2442814d | scripts/check-evidence-sync.mjs:L114-L114]
   - `scripts/check-release-train.mjs` [Sage-Native-soul@2442814d | scripts/check-release-train.mjs:L145-L146]
   - `scripts/check-trace-chain.mjs` [Sage-Native-soul@2442814d | scripts/check-trace-chain.mjs:L8-L8]
   - `scripts/dev/dev-check.sh` [Sage-Native-soul@2442814d | scripts/dev/dev-check.sh:L15-L16]
   - `scripts/dev/dev-up.sh` [Sage-Native-soul@2442814d | scripts/dev/dev-up.sh:L10-L18]
8. **陈旧计划文件**：`.kiro/plan/task_plan.md` 标记 `status: stable` 但内容停留在 2026-12-15 第 13 步（D-61）[Sage-Native-soul@2442814d | .kiro/plan/task_plan.md:L6-L29]。
9. **正向校验实证**：`python3 scripts/check-governance-ledger.py` 实测 **PASS**（`raci_separation` 3 owners ∩ 1 verifier = 0、`dev10_dag` 16 nodes / 25 edges / 0 cycles、`transition_deadlines` 3 active valid、`frontmatter_freshness` 28 files valid）。

---

## 4. 架构复杂度与减负评估

- **治理脚本膨胀度**：`scripts/` 已达 **17 个文件 / 5,212 LOC**（其中单文件 `check-contracts.mjs` 832 行、`check-trace-chain.mjs` 672 行、`soul_gate_checks.py` 642 行），维护成本接近一个小型微服务，且已出现 `sync_prd_blueprint_html.py` 在 Python 3.9 报错、3 个 `.mjs` 入口漏 `realpathSync`、`check-evidence-sync.mjs` 误报炸弹等「守护者自身的 Bug」。
- **重型锁 vs 产品阶段错配**：当前产品阶段为 **单机桌面 `v0.3.0` + 静态导出 Store V2（8 条工作流仍 `preparing`、外部写关闭）**。在此阶段同步维护：
  - `138` 工作包总量追踪 + `117` 卖家经营细分 + `108` 原子能力五段追溯阻断锁（当前 97/108 仍为 `gap`）；
  - `4.0 MB` 离线巨型 HTML 蓝图（`3,059` 行，`blueprint-stable.html`）+ `505 KB` 单体历史决策册（`3,212` 行）+ 15 个 JSON Schema / 36 份 SHA-256 锁；
  **实质上造成了大量「同步仪式税」**——每次封典仍会漏改 `docs/index.html`、`docs/contracts/README.md`、`blueprint-stable.html` 和 `capability-trace-manifest.v1.json`。
- **务实减负建议（本仓内部）**：保留 `Epoch` 核心线协议契约（Bearer、AccessPlan/Receipt、Replay、Calculators、D04-05、ErrorCodes）与 `contracts-pin.json`；将 `138-WP` / `117` / `108` 静态盘点从「强阻断宪法锁」降级为「季度/里程碑快照报告」；淘汰双轨手写 HTML 徽章数字，统一由单一 `constitution-manifest.json` 驱动或收敛为轻量 Markdown 门户。

---

## 5. 【本仓专属独立建议清单（Soul Only：`SOUL-01..SOUL-22`）】

严格分为 **`Soul-Track-1`（`touches_contract_hash: false`，零契约哈希变动）** 与 **`Soul-Track-2`（`touches_contract_hash: true`，须同步升 `Epoch` 并重签 `contracts-pin.json`）**。

### Soul-Track-1（`touches_contract_hash: false` · 15 项）

| ID | severity | touches_contract_hash | 锚点 | Soul-only 修复动作 |
| :--- | :---: | :---: | :--- | :--- |
| `SOUL-01` | `P0` | `false` | [Sage-Native-soul@2442814d | scripts/check-evidence-sync.mjs:L65-L75] | 改写 `checkSoulOralLedgerDeadline()`，仅匹配结构化未闭环状态（如 YAML `signoff_mode: oral-relayed` 或台账未关闭状态列），避免将 L270/L289 的 `"0 oral-relayed"` 在 `2026-12-26` 误判阻断。 |
| `SOUL-02` | `P0` | `false` | [Sage-Native-soul@2442814d | scripts/check-draft-isolation.mjs:L120-L122] | 为 `check-draft-isolation.mjs:L120`、`check-release-train.mjs:L169`、`check-trace-chain.mjs:L655` 三处入口守卫统一改用 `fs.realpathSync(process.argv[1]) === fs.realpathSync(fileURLToPath(import.meta.url))`，消除 `/tmp` 软链静默 `rc=0`。 |
| `SOUL-03` | `P1` | `false` | [Sage-Native-soul@2442814d | scripts/build_pages_site.py:L32-L42] | 在 `build_pages_site.py` 的 `DOCS_SUBDIRS` 与 `soul_gate_checks.py:L543-L546` 的 `required_dirs` 中补入 `"knowledge"`，使 `docs/knowledge/` 纳入 Pages 构建与死链校验。 |
| `SOUL-04` | `P1` | `false` | [Sage-Native-soul@2442814d | scripts/sync_prd_blueprint_html.py:L101-L106] | 在 `sync_prd_blueprint_html.py` 头部添加 `# -*- coding: utf-8 -*-`（修复 Python 3.9.6 `SyntaxError`），并将硬编码的 `d8b04e2`/`5e46681c`/`0.2.7` 更新为 `v0.3.0` 或改为从 `constitution-manifest.json` 读取后重生成 `blueprint-stable.html`。 |
| `SOUL-05` | `P1` | `false` | [Sage-Native-soul@2442814d | .github/workflows/constitution-ci.yml:L43-L56] | 在 `constitution-ci.yml` 补跑 `node scripts/check-trace-chain.mjs --manifest-only` 与 `python3 scripts/build_pages_site.py --out _site`，并将 `Epoch v1.2` 更新为 `Epoch v1.3`；将 `.github/workflows/pages.yml:L23,L44` 的 `7-Gate` 改为 `8-Gate`。 |
| `SOUL-06` | `P1` | `false` | [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L246-L282] | 消除 `86 vs 87` 脑裂：放宽 `GATE_3` 对 `"D-01～D-86"` / `"86 项"` 的硬编码锁，统一全仓入口表述为「86 历史主册 + D-87 独立总裁决 = 87 项（D-01～D-87）」并与 `docs/constitution-manifest.json` 同源联动。 |
| `SOUL-07` | `P1` | `false` | [Sage-Native-soul@2442814d | docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md:L92-L95] | 修复两处损坏 Markdown 表格：`sage-ecosystem-secondary-plan-v2-stable.md:L93` 补第 4 列分隔符 `\|---\|`；`sage-standard-six-type-access-and-acceptance-stable.md:L177` 将反引号内竖线改为 `approved / conditional / rejected` 或 `\\|`。 |
| `SOUL-08` | `P1` | `false` | [Sage-Native-soul@2442814d | docs/contracts/README.md:L37-L81] | 刷新 `docs/contracts/README.md`：`18 条`→`24 条`、`Epoch v1.2`→`1.3`、`14 个`接口表述核对一致，归档或移除过时的 `14 → 18 份受锁文件` 迁移节；同步更新 `sage-roadmap-release-train-and-compatibility-stable.md:L171-L173` 中 `D04-05 18 规则` / `12 项` / `0.2.7`。 |
| `SOUL-09` | `P1` | `false` | [Sage-Native-soul@2442814d | docs/index.html:L230-L292] | 修正 `docs/index.html` 中 `130 全域错误码`→`131 全域错误码`（L230、L288）与 `contracts-pin.json（26 锁）`→`contracts-pin.json（36 锁）`（L292）。 |
| `SOUL-10` | `P1` | `false` | [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2442-L2442] | 在 `D-86 #8`（L2442）与来源记录（L2912）原位勘误过期笔误 `2026-03-31` → `2027-03-21`，对齐 `sage-compatibility-matrix-v1.json:L32` 并重同步蓝图 HTML。 |
| `SOUL-11` | `P1` | `false` | [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L294-L312] | 扩展 `GATE_3` 陈旧词禁令（纳入 `130 全域错误码`、`26 锁`、`14 → 18`、`2026-03-31`）与 `GATE_7` 校验范围（增加 Markdown 表格列数一致性检查并明确存量修改文件策略）。 |
| `SOUL-12` | `P2` | `false` | [Sage-Native-soul@2442814d | docs/integration/sage-repo-contribution-pointer-stable.md:L46-L160] | 清理正式层 `docs/` 向 `drafts/` 的相对路径与 GitHub 绝对链接引用（或升级 `check-draft-isolation.mjs` 显式校验 `blob/main/drafts/` 绝对 URL），将仍在被引用的背景内容归档为只读说明。 |
| `SOUL-13` | `P2` | `false` | [Sage-Native-soul@2442814d | docs/specs/sage-six-repo-capability-mapping-stable.md:L1-L16] | 清除陈旧状态与占位符：去掉 D-61 规范页「草案 / 不是正式决策」横幅；刷新 `D-87-constitution-unification.md:L40` 与 `test-target-freeze.json:L11`（`1.2`→`1.3`）；更新 `raci-roster.yaml` 占位字段说明；将 `.kiro/plan/task_plan.md` 改为 `status: archived` 或标注仅覆盖至 D-61。 |
| `SOUL-14` | `P2` | `false` | [Sage-Native-soul@2442814d | scripts/check-evidence-sync.mjs:L114-L114] | 将 5 个脚本（`check-evidence-sync.mjs`、`check-release-train.mjs`、`check-trace-chain.mjs`、`dev-check.sh`、`dev-up.sh`）中的硬编码 `../Sage` 默认路径统一抽为环境变量（如 `SAGE_DESKTOP_REPO` / `SAGE_STORE_REPO`）并在未显式提供时给出清晰错误提示。 |
| `SOUL-15` | `P2` | `false` | [Sage-Native-soul@2442814d | scripts/check-contracts.mjs:L1-L30] | 清理已合入或重复的远端分支（`origin/develop`、`origin/docs/secondary-plan-v2-worktree`、`origin/docs/sage-six-type-access-standard`、`origin/docs/sage-store-first-batch-pages`）；拆分逼近 850 行上限的 `check-contracts.mjs`（832 行）并评估将非线协议静态盘点从阻断门禁降级为报告。 |

### Soul-Track-2（`touches_contract_hash: true` · 7 项）

| ID | severity | touches_contract_hash | 锚点 | Soul-only 修复动作 |
| :--- | :---: | :---: | :--- | :--- |
| `SOUL-16` | `P0` | `true` | [Sage-Native-soul@2442814d | docs/contracts/catalogs/work-packages-138.v1.json:L5-L26] | 消除 `work-packages-138.v1.json` 与 `D-62` 的 18 包集合对撞（9 个缺失/9 个替换、W1/W2 为 15+3 vs 13+5），并在 `summary` 中显式注明 `dev10_platform_packages: 16` 源自 `D-87.3` `P-01a/b` 拆分及核对 `first_chain_concurrent_packages`（`6` vs `D-86 #5` `7` 条线）。 |
| `SOUL-17` | `P1` | `true` | [Sage-Native-soul@2442814d | docs/contracts/sage-d04-05-seller-sanitization-v1.json:L9-L144] | 为 `D04-05` 规则 #1～#17 补齐显式 `severity` 字段（`"hard_block"` / `"ui_warning"`），同步在 `sage-d04-05-seller-sanitization-v1.schema.json` 将 `severity` 设为 `required`。 |
| `SOUL-18` | `P1` | `true` | [Sage-Native-soul@2442814d | docs/contracts/bindings/capability-trace-manifest.v1.json:L23-L46] | 刷新 `capability-trace-manifest.v1.json` 中滞留的桌面 `18` 规则快照至 `24/24` 口径（或在字段上显式标明 `snapshot_date` 与「历史快照非实时态」）；明确 97/108 `gap` 与文档 `IMPL-GATE 8 / IMPL-PART 27` 的口径差异。 |
| `SOUL-19` | `P1` | `true` | [Sage-Native-soul@2442814d | docs/contracts/registries/sage-error-codes-v1.json:L53-L60] | 为 131 错误码补齐可选卖家面安全文案字段（`seller_title` / `seller_guidance`），并在 Schema/注册表间明确区分「HTTP 拒绝码」与 `sage-deterministic-calculators-v1.schema.json` `$defs.ReasonCode` 的 4 个业务结果码（`OK`, `NEED_INPUT`, `MOQ_NOT_MET`, `COMPLIANCE_RULE_BREACHED`）。 |
| `SOUL-20` | `P1` | `true` | [Sage-Native-soul@2442814d | docs/contracts/schemas/sage-bindings-v1.schema.json:L83-L104] | 收紧 Schema：`sage-bindings-v1.schema.json` 三处 `additionalProperties: true` 改为显式字段定义 + `additionalProperties: false`；为 `sage-desktop-bearer-v1.schema.json:L662-L751` 的 6 个对象节点补齐 `additionalProperties: false`。 |
| `SOUL-21` | `P2` | `true` | [Sage-Native-soul@2442814d | docs/contracts/bindings/seat-bindings.v1.json:L15-L54] | 为弃用桥接键 `store_seat_ref: "specialist-seat-NN"` 标定显式 `deprecated_sunset_date` 或迁入独立的 `legacy_compat` 可选子对象，杜绝消费端继续依赖位置序号主键。 |
| `SOUL-22` | `P2` | `true` | [Sage-Native-soul@2442814d | docs/contracts/bindings/capability-binding.v2.json:L1-L20] | 补齐契约夹具覆盖与 `v2` Schema：扩充 `D04-05` 易误杀正例样本（5→15+）与 `identity-provisioning` 边界向量，并为已入锁的 `capability-binding.v2.json` 新增独立 Draft 2020-12 Schema（或明确并入 `sage-bindings-v1.schema.json` 的 `v2` 分支）。 |
