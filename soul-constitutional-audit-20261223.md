# Sage 三仓宪法级只读对账审计报告（Stage 1 · Contract Epoch 1.3）

- **审计日期**：`2026-12-23`
- **契约纪元**：`Contract Epoch 1.3`（契约锁基线 `049ea001141b409ede03a11242c32ca57ab09bc6`，`contracts-pin.json` SHA-256 `71f2bad97411e2b581f97076f45f273c3c78aa4d4b71697354975ad5d8a85567`）
- **审计性质**：100% 只读全量对账（零追踪文件修改、零 git 变更、零推送）
- **权威规范克隆 vs 本地脏工作区声明**：
  - 本报告全部证据锚点均取自 `/tmp/sage-audit-readonly/` 下干净的权威远端克隆：`zjgulai/Sage-Native-soul@0eb423d`、`zjgulai/Sage-2.0@1766fbd`、`zjgulai/Sanbao@aa53fb8d`（三仓 `git status --short` 均为 `0` 行干净状态）。
  - 本地用户目录 `/Users/ll/Documents/Sage/{Sage-2.0,Sanbao}` 指向个人 fork（`lillian-maker/*`）且处于脏工作区（Store `177` 行未提交改动、Sanbao `5` 行未提交改动），审计全程未写入、未变基、未覆盖任何文件；`/Users/ll/Documents/Sage/Sage三仓` 保持为空。
  - **离线/代理环境说明**：本地环境无 `jsonschema`（macOS `/usr/bin/python3` 3.9.6，Node `v20.14.0`），`GATE_1` 本地报错仅因缺少该依赖；远端分支检查使用 `[blob:none]` 懒加载只读比对，无任何远端写操作。
- **结构化发现清单**：[soul-constitutional-findings-20261223.json](./soul-constitutional-findings-20261223.json)（与本文 `AUDIT-001`～`AUDIT-029` 1:1 对齐）。

---

## 执行摘要

### 严重度与维度分布矩阵

| 严重度 | 维度 A<br>拓扑与门禁 | 维度 B<br>灵魂仓台账 | 维度 C<br>产品与界面 | 维度 D<br>契约与实现 | 维度 E<br>资产与首链 | 维度 F<br>发布与商业 | 合计 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P0**（契约失锁 / 宪法破窗） | 0 | 1 | 0 | 1 | 0 | 1 | **3** |
| **P1**（跨仓状态机 / 分层 / 门禁漂移） | 4 | 5 | 3 | 3 | 0 | 3 | **18** |
| **P2**（文档计数 / 锚点 / 历史口径滞后） | 1 | 0 | 0 | 4 | 1 | 2 | **8** |
| **合计** | **5** | **6** | **3** | **8** | **1** | **6** | **29** |

> 治理分类汇总：29 项发现中，**26 项**可在既有 `D-01～D-87` 框架内闭环（勘误、派生重同步、契约重锁、CI 门禁补强），**3 项**（`AUDIT-001`、`AUDIT-016`、`AUDIT-022`）需新决策（候选 `D-88+`）拍板。

### Top 12 关键发现（P0 → P1 → P2）

| # | ID | 严重度 | 维度 | 核心问题摘要 | 目标仓 | 治理路径 |
| :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | `AUDIT-001` | **P0** | D | `OperatingScope` 六维元组严重非同构（Soul `market×channel×site×brand×category×sku_scope` vs Store `brand×market×channel×product×period×campaign`），渠道与 `market` 规则亦冲突 | 三仓 | **需新决策（D-88+）** |
| 2 | `AUDIT-002` | **P0** | B | `work-packages-138.v1.json` 首批 18 包与 `D-62` 撞号冲突（9 包改名/改义），`116+16+6` 矛盾 `D-86 #5`（`6+1=7`）与 `D-81`（15 基包） | Soul | 契约重锁（Epoch 1.4） |
| 3 | `AUDIT-003` | **P0** | F | `/releases/` 分发口径三仓冲突：`Sage-2.0` 对外宣称 `0.2.11 已公证` 并请求 `latest-mac.json`，`Sanbao/README.md` 仍称公开下载未确认，Soul 仍列 `S4-CEREMONY` | 三仓 | 原位勘误 / S4 收口 |
| 4 | `AUDIT-004` | **P1** | A | `check-evidence-sync.mjs` 正则误命中 `0 oral-relayed`，**`2026-12-26` 定时 CI 将触发假阳红灯阻断** | Soul | CI 门禁补强 |
| 5 | `AUDIT-005` | **P1** | A | 3 个 Node 校验脚本入口缺少 `fs.realpathSync`，macOS `/tmp` 下静默假绿退出 `0` | Soul | CI 门禁补强 |
| 6 | `AUDIT-006` | **P1** | A | `constitution-ci.yml` 漏跑 `check-trace-chain.mjs`；`build_pages_site.py` 漏发 `docs/knowledge/`；5 脚本滞留 `../Sage` | Soul | CI 门禁补强 |
| 7 | `AUDIT-008` | **P1** | B | `D-01～D-86`（86）vs `D-87`（87）脑裂（15 文件 63 处，含 2 脚本共 17 文件 75 处）且被 `GATE_3` 硬编码反向锁死 | Soul | 派生重同步 |
| 8 | `AUDIT-009` | **P1** | B | 治理台账 §7.2/§7.3 双表断裂；路线图 GA 表行 ③ 缺闭合 `|`、行 ⑤ 拆为 6 列 | Soul | 原位勘误 |
| 9 | `AUDIT-010` | **P1** | B | `docs/index.html`（`130` 码/`26` 锁）、`docs/contracts/README.md`（`12/13/87`/`18` 规则/`14→18`）与路线图大面积滞后，`GATE_3` 漏检 | Soul | 派生重同步 |
| 10 | `AUDIT-013` | **P1** | C | `Sage-2.0/web-store/src/lib/sanitization.ts` 仅含 6 条粗规则，未对齐 `D04-05 v1.2` 全量 24 条 | Store | 派生重同步 |
| 11 | `AUDIT-016` | **P1** | D | `D-70 / D-86 #6` 要求的 `Tenant` / `TenantMembership` / `OrgUnit` 表缺失，`tenant_id` 仅别名指向 `BillingAccount.pk` | Store / Soul | **需新决策（D-88+）** |
| 12 | `AUDIT-017` | **P1** | D | 双七维门禁缺半边：`GATE-RUN-7D` 已实装，`GATE-ADM-7D`（`CapabilityFactRecord`）零代码实现（`WP-D08-10` 仍 `proposed`） | Sanbao | CI 门禁补强 |

---

## 维度 A：三仓拓扑、目录结构、隔离与 CI 门禁

### 1. 现状事实对账表

#### A.1 三仓 Git 指纹与工作区隔离

| 克隆 / 工作区 | 远端地址 | 当前分支 / HEAD（全称 & 短 SHA） | 工作区状态 | Tags |
| :--- | :--- | :--- | :--- | :--- |
| `SOUL_CANON` `/tmp/sage-audit-readonly/Sage-Native-soul` | `https://github.com/zjgulai/Sage-Native-soul.git` | `main` @ `0eb423ddf95b8e820e508d2dc389cebda023f094` (`0eb423d`) | 干净（0） | `v1.0.0-constitution-d86` (`cdfc4d3`) |
| `STORE_CANON` `/tmp/sage-audit-readonly/Sage-2.0` | `https://github.com/zjgulai/Sage-2.0.git` | `main` @ `1766fbd55a5a3b9cb98475e3ff9a7d2ac2e63827` (`1766fbd`) | 干净（0） | `website-launch-20261106` |
| `SANBAO_CANON` `/tmp/sage-audit-readonly/Sanbao` | `https://github.com/zjgulai/Sanbao.git` | `main` @ `aa53fb8d4d00021e872fd952a5c31e2180ac4119` (`aa53fb8d`) | 干净（0） | `v0.1.0`, `v0.2.11`, `v1.0.0`–`v1.2.2`, `v2.0.0`–`v2.4.1` |
| `STORE_LOCAL` `/Users/ll/Documents/Sage/Sage-2.0`（9 worktrees） | `origin`: `lillian-maker/Sage-2.0.git`; `zjgulai`: `zjgulai/Sage-2.0.git` | `feat/account-store-entries` @ `d070324` | **脏（177 行）** | `website-launch-20261106` |
| `SANBAO_LOCAL` `/Users/ll/Documents/Sage/Sanbao`（3 worktrees） | `origin`: `lillian-maker/Sanbao.git`; `upstream`: `zjgulai/Sanbao.git` | `feat/store-workflows` @ `e9f9e686` | **脏（5 行）** | `v0.1.0`, `v0.2.11`, `v1.0.0`–`v1.2.2` |

#### A.2 活跃未合并分支与关键历史分支核验

| 仓库 | 分支 / 引用 | 短 SHA | 是否为 `main` 祖先 | 处置判定 |
| :--- | :--- | :--- | :---: | :--- |
| Soul | `origin/develop` | `012ebc91` | 否 | 与 `main` `afbfb1f` **patch-id 相同**（`4fa71014...`），重复分支可删 |
| Soul | `origin/docs/secondary-plan-v2-worktree` | `ec567e0a` | 否 | 同上重复分支，可删 |
| Soul | `origin/docs/sage-six-type-access-standard` | `ce84a87d` | 是 | 已合入 `main`（标签 `v1.0.0-constitution-d86`） |
| Soul | `origin/docs/sage-store-first-batch-pages` | `ae7ec28a` | 是 | 已合入 `main` |
| Store | `origin/fix/credits-min-30` | `da872d7d` | **否** | **活跃未合并**（1 commit / 8 files，+95/-16：加购 Credits ≥30 元） |
| Store | `origin/archive/fork-main-20261205` / `origin/audit/health-check` | `54faeb2a` / `bb3a263e` | 否 | 无 merge base（历史归档分支，禁直接合并） |
| Store | `feat/contracts-matter-replay-tests` | `f8f5665b` | 是 | 已合入 `main`（经 `a7ae9c0 → 91874eb → b5670bf`） |
| Store | `feat/store-v2-modernization` / `feat/wave4-store-and-mcp` / `fix/store-p0` | `abc5ce6f` / `55031df6` / `9b3d34ef` | 是 | 均已合入 `main` |
| Sanbao | `origin/feat/store-workflows` | `e9f9e686` | **否** | **活跃未合并**（3 commits / 47 files，+4665/-49：D5.1–D5.6 Store UI） |
| Sanbao | `upstream/feat/contracts-d86-access-plan-tests` | `cde49343` | 是 | 已合入 `main`（经 `3f56a9ae → fc4f9f6e → ecf755f9`） |

#### A.3 Soul 目录树、`Source → Derived` 拓扑与 `.kiro/` / 工作流核查

| 检查项 | 核实结论 | 证据/备注 |
| :--- | :--- | :--- |
| **根目录与子目录（156 tracked files）** | 根：`CONSTITUTION.md`、`AGENTS.md`、`CONTEXT.md`(106)、`README.md`；`docs/` 含 `api/(1)`、`architecture/(4)`、`contracts/(38)`、`decisions/(2)`、`governance/(6)`、`integration/(1)`、`knowledge/(1)`、`product/(3)`、`specs/(8)`、`workflows/(3)` 及 `constitution-manifest.json`/`index.html`；`scripts/(17)`、`drafts/`（`analysis/31 + tri-repo-master-audit-20261221 [5.5MB]`、`contracts/` 1 残留副本、`docs/8`、`scripts/9`） | `README.md:L108-L116` 漏列 `decisions/`、`governance/`、`knowledge/`、`specs/` |
| **权威源 → 派生制品** | `sync_prd_blueprint_html.py` → `blueprint-stable.html`；`build_pages_site.py` → `_site/`（**遗漏 `docs/knowledge/`**）；`drafts/scripts/build-*.py` → `drafts/docs/*` 与 `drafts/analysis/*`；`run-skill-pilot-sk01-sk02-draft.py:L47` 硬编码 `Path.home()/project/paper_to_skills` | 派生制品仍含旧硬编码 `0.2.7`/`d8b04e2`/`5e46681c` |
| **`.kiro/` 隔离** | `steering/planning-context.md` 已正确归档（`status: archived`）；但 `.kiro/plan/task_plan.md:L6` 仍标 `status: stable`（2026-12-15 旧快照，103 术语/D-61） | 易误导 AI 与协作者 |
| **`pages.yml` (`W1-03`)** | 物理跳过 `drafts/` 与 `.kiro/`，`GATE_6` 强制检查 `_site/drafts` 不存在；**缺陷**：`DOCS_SUBDIRS` 漏 `knowledge`；标签仍写 `"7-Gate"`；未单独跑 `check-contracts/isolation/release-train/governance-ledger/evidence-sync/trace-chain` | 须补全 `knowledge` 与标签 |
| **`constitution-ci.yml`** | 跑 `check-contracts`、`check-draft-isolation`、`check-release-train`、`check-governance-ledger`、`gate_soul_constitution --self-test`、`check-evidence-sync --check-deadlines-only`；**缺陷**：漏跑 `check-trace-chain.mjs` 与 `build_pages_site.py`；`SOUL_CONTRACTS_DISPATCH_TOKEN` 缺失时静默跳过；步骤名仍写 `Epoch v1.2` | 见 `AUDIT-004/005/006/029` |
| **本地 8 门干跑结果** | `GATE_3/4/5/6/7/8` 全绿（6/8 门、10/11 探针 PASS）；`GATE_1` 因本地缺 `jsonschema` 报错（结构子检查全绿）；`GATE_2` + Probe 5 因 Python 3.9.6 缺 `# -*- coding: utf-8 -*-` 在 `sync_prd_blueprint_html.py:L107` 报 `SyntaxError`（CI Python 3.12 正常） | 3 个 Node 校验脚本在 `/tmp` 软链接下静默假绿 `rc=0` |

### 2. 精确文件行号证据锚点

- `[Sage-Native-soul@0eb423d | scripts/check-evidence-sync.mjs:L65-L78]` — 裸子串 `/oral-relayed/g` 匹配。
- `[Sage-Native-soul@0eb423d | .github/workflows/constitution-ci.yml:L8-L12]` — 每日定时 cron 触发点。
- `[Sage-Native-soul@0eb423d | scripts/check-draft-isolation.mjs:L118-L122]`、`[Sage-Native-soul@0eb423d | scripts/check-release-train.mjs:L167-L171]`、`[Sage-Native-soul@0eb423d | scripts/check-trace-chain.mjs:L653-L658]` — 缺少 `fs.realpathSync`。
- `[Sage-Native-soul@0eb423d | scripts/build_pages_site.py:L32-L42]` — `DOCS_SUBDIRS` 缺 `"knowledge"`。
- `[Sage-Native-soul@0eb423d | .github/workflows/pages.yml:L20-L46]` — 滞留 `"7-Gate"` 标签。
- `[Sage-Native-soul@0eb423d | .kiro/plan/task_plan.md:L1-L11]` — 历史快照误标 `status: stable`。
- `[Sage-Native-soul@0eb423d | scripts/soul_gate_checks.py:L37-L68]` — `GATE_7` 行数门禁盲区。
- `[Sage-Native-soul@0eb423d | scripts/sync_prd_blueprint_html.py:L1-L20]` — 缺 UTF-8 编码声明。
- `[Sage-Native-soul@0eb423d | README.md:L108-L116]` — 目录树漏 4 子目录。

### 3. 严重度分级与发现映射

- **P1**：`AUDIT-004`（cron 炸弹）、`AUDIT-005`（realpath 假绿）、`AUDIT-006`（CI/Pages 漏检与 `../Sage`）、`AUDIT-007`（活跃未合并分支与本地脏工作区）。
- **P2**：`AUDIT-029`（Python 3.9 编码错误、工作流标签、`.kiro/plan`、`GATE_7` 盲区、重复分支、5.5MB 审计附件、草稿残留副本、`README` 目录树）。

### 4. 修复建议与治理分类

- 全部属于 **`D-01～D-87` 框架内工程闭环**（`ci_gate_addition` / `in_place_errata`），无需新架构决策。优先在 **`2026-12-25` 前** 修复 `AUDIT-004` 以防次日定时 CI 全面红灯。

---

## 维度 B：灵魂仓宪法台账、计数一致性与跨仓锚点

### 1. 现状事实对账表

| 核查项 | 权威目标 / 声明 | `Sage-Native-soul@0eb423d` 实测值 | 状态 |
| :--- | :--- | :--- | :---: |
| **`D-01～D-87` 完整性** | 87 项决策 | 总册 `D-01..D-86` = `86/86` 无缺号 + 独立 `D-87`（`D-87.1..D-87.8`），`INDEX.md` 覆盖 `D-01..87`；但 **15 份非草稿文件含 63 处（含 2 份脚本共 17 文件 75 处）`D-01～D-86` / `86 项`** 且被 `GATE_3` 锁死 | **PARTIAL · P1** (`AUDIT-008`) |
| **`D-87.4` 勘误回填** | `scope-validator.ts` | `D-87.4` 与台账 `DV-1` 已勘正；但 `D-78:L2259`、`D-86 #15:L2449`、`README.md:L75`、蓝图 HTML 仍留 `operating-scope.ts` | **PARTIAL · P1** (`AUDIT-011`) |
| **`CONTEXT.md` 术语** | 106 项 | 精确 **106** 项（`103→106` 增量 = `专家模板` + `GATE-ADM-7D` + `GATE-RUN-7D`） | **PASS** |
| **25 实体 / 12 不变量 / 状态机** | PRD 总纲 | **12** 不变量、**25** 实体（`#23–25`: `DutySlot`/`CapabilityCandidate`/`CompetencyEvidence`）、3 主链、事项 9 态+`legacy_delivery_completed`、工单 8 阶段+`case_exception_state`、`29` 事件（15+5+9）、`RG-01..07`/`RT-01..05` | **PASS** |
| **5 段草稿追溯图** | 25/67/108/114/1102/337/116 | `drafts/docs/sage-design-dual-product-trace-draft-20261216.json#stats` 全量吻合（`25` 页、`67` 动作、`108` 能力、`114` 仓、`1102` 边、`337` 行、`116` 包，`adopted_sources=0`） | **PASS** |
| **108 能力双套分布表** | 禁止混用两套标尺 | **历史六仓 5 级基线**：`IMPL-GATE 8 / IMPL-PART 27 / SPEC-ONLY 6 / DESIGN 39 / GAP 28`（`=108`）；<br>**严格跨仓机读 4 级快照**（`capability-trace-manifest.v1.json` @ `049ea001`）：`IMPL-GATE 0 / IMPL-PART 8 / SPEC-ONLY 99 / GAP 1`（`=108`，`trace_status`: `gap:97/partial:8/planned_wave4:3`） | **PASS**（须显式带标尺名） |
| **`116→138` 工作包 & `DEV-10`** | `D-62` 18 包 / `D-86 #5` `6+1=7` / `D-81` 15 包 | `work-packages-138.v1.json` **撞号冲突**：9 个 ID 与 `D-62` 矛盾，`dev10:16 / first_chain:6` 与 `D-86 #5` 矛盾 | **FAIL · P0** (`AUDIT-002`) |
| **专家、职责槽与 MGT P0 规格** | 53 / 16 / 24 / 9 | `experts-53.v1.json` **53** 席（`MGT-001..003` + `AGT-001..050`，平面 `3/5/35/5/5`）；**16** 新职责槽；`duty-slots.v1.json` **24** 条（`first_chain:9/d59:6/mgt_p0:9`）；**9** 个 `SKILL-MGT-*` P0 证据规格 | **PASS** |
| **治理台账、`D-67` & `D-78`** | `UD-01..30` / `GAP-01..20` / `0 oral-relayed` / `SRC-015` | `30` UD / `20` GAP；`D-67` 3 包 + `D-78` `WP-D01-06` 已记 2026-12-22 书面签认（`WP-D03-02` 冻结排除），`SRC-015` 净室 0 命中；**缺陷**：§7.2/§7.3 表格断裂、`D-87:L40` 未更新 | **PARTIAL · P1** (`AUDIT-009/011`) |
| **错误码、Bearer 与规则计数** | `131` / `13+14+96` / `24` / `36` | 真源：`error-codes=131`、`bearer=13 read + 14 action + 96 refusal`、`D04-05=24`、`contracts-pin=36`；**失配**：`docs/index.html` 错写 `130`/`26 锁`；`docs/contracts/README.md` 错写 `12/13/87`/`18 条`/`14→18`/`v1.2` | **PARTIAL · P1** (`AUDIT-010`) |
| **`docs/ → drafts/` 隔离** | 零违规回链 | **20 条漏口**：3 条豁免相对路径（`sage-repo-contribution-pointer-stable.md`）+ 17 条正则未检的绝对 GitHub URL | **PARTIAL · P1** (`AUDIT-012`) |
| **跨仓 URL/SHA 规范化** | 无非法外链 | 非草稿文档中指向 `Sage-2.0`/`Sanbao` 的 GitHub URL 为 **0**；但多处正文中仍留 `d8b04e2/5e46681c/abc5ce6` 与 `0.2.7` 未标历史采样 | **PARTIAL · P1** (`AUDIT-020`) |

### 2. 精确文件行号证据锚点

- `[Sage-Native-soul@0eb423d | docs/contracts/catalogs/work-packages-138.v1.json:L1-L27]` — 首批 18 包与 `116+16+6`。
- `[Sage-Native-soul@0eb423d | docs/governance/sage-plan-dual-product-development-stable.md:L55-L62]` — `D-62` 原 ID 首批 18 包。
- `[Sage-Native-soul@0eb423d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2259-L2259]`、`L2317`、`L2439`、`L2449` — `D-78`、`D-81`、`D-86 #5`、`D-86 #15`。
- `[Sage-Native-soul@0eb423d | scripts/soul_gate_checks.py:L246-L298]` — 硬编码 `86` 与漏检旧计数正则。
- `[Sage-Native-soul@0eb423d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L272-L296]` — §7.2/§7.3 双表断裂。
- `[Sage-Native-soul@0eb423d | docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md:L200-L202]` — GA 表竖线错误。
- `[Sage-Native-soul@0eb423d | docs/index.html:L197-L292]`、`[Sage-Native-soul@0eb423d | docs/contracts/README.md:L26-L86]` — `130`/`26 锁`/`12/13/87`/`18 条`/`14→18`。
- `[Sage-Native-soul@0eb423d | docs/decisions/D-87-constitution-unification.md:L28-L40]` — `D-87.4` 勘误与滞后签认注记。
- `[Sage-Native-soul@0eb423d | docs/integration/sage-repo-contribution-pointer-stable.md:L46-L160]`、`[Sage-Native-soul@0eb423d | scripts/check-draft-isolation.mjs:L1-L60]` — 3+17 条 `drafts/` 链接漏口。

### 3. 严重度分级与发现映射

- **P0**：`AUDIT-002`。
- **P1**：`AUDIT-008`、`AUDIT-009`、`AUDIT-010`、`AUDIT-011`、`AUDIT-012`。

### 4. 修复建议与治理分类

- 均在既有 `D-01～D-87` 框架内完成：`AUDIT-002` 须随 **Epoch 1.4 契约重锁**（`contract_pin_bump`）；其余通过 `derived_resync`、`in_place_errata` 与 `ci_gate_addition` 闭环，并将 Markdown 表格列数一致性纳入 `GATE_7`。

---

## 维度 C：产品域、界面基线与双端脱敏射程

### 1. 现状事实对账表

| 核查项 | 权威口径 / 设计基线 | 实测现状 | 状态 |
| :--- | :--- | :--- | :---: |
| **`M01..M13` / `SVC-01..08` ↔ `Sanbao` 8 导航** | 锁定 4 区侧栏、不新增插件 tab | `Sanbao` 锁定 `工作`(工作流/进行中/收件/成果) + `资源`(专家/知识中心/扩展/自动化) 共 8 导航 + 置顶搜索，`扩展` 4 tab 无“插件”；13 `sweepPages` 对齐控制面边界（`SVC-01..08` 属控制面权威服务，不与导航 1:1） | **PASS** |
| **27 界面契约 & Stitch V2 基线** | `158` HTML / `148` App 屏 | `baseline/2.7` 确有 **158** HTML（+ `screens/` 2 历史文件 = 160）；但 `2026-12-12-stitch-27-surface-contract.json` 含 **3 项内部漂移**（旧项目 ID `9802098687329149060`、分母 `133`、`designMd` SHA-256 `f8ed3554...` vs 线上 `a6462243...`） | **PARTIAL · P1** (`AUDIT-014`) |
| **知识分层：6 层归属 vs 4 层资产** | `D-87.5` `6×4` 正交轴 | `Sanbao` 实现互斥单选 6 层归属隔离轴；Soul `D-54` 定义 4 层受控资产成熟度轴；跨仓表述缺正式映射矩阵 | **PARTIAL · P1** (`AUDIT-015`) |
| **Store V2 路由与跳转桥** | 52 核心 / 70 路由 / 72 静态 / 32 桥 | `verify-m1-build.mjs` 验 **52** 双语核心路由；`verify-m2-build.mjs` 扩至 **70** 路由 HTML（+ error/404 = **72** 静态页）；**32** 份 `/pages/store*.html` 均保留 query+hash 跳转 | **PASS** |
| **内部隔离与 4 条 MCP/OAuth 路由** | `/internal/store-official/` 三权五门 | `build-internal.mjs` 独立导出 `out-internal/` 并防泄漏至 `out/`；`review-sod.ts` 锁死三角色互斥与 5 硬门；`nginx-sagegogo.conf` 仅放行 `/mcp/v1`、`/oauth/device`、`/oauth/token`、`/install/market.md` 4 路由，其余 301 回主站 | **PASS** |
| **`ST-01..06` & `D-66` 待裁 A–G** | `docs/store-refactor/` ADR-001..006 | A/B/G 已闭环，C 部分完成（`WP-D03-02` 冻结排除），D/E/F 条件通过；仅 `00-MASTER-PLAN.md:L25` 滞留旧路径 `operating-scope.ts` | **PASS** (`AUDIT-024`) |
| **`D04-05 v1.2` 24 规则双端拦截射程** | 24/24 全端一致性 | `Sanbao` 运行管道与术语门禁 **24/24**（+3 运行扩展 = 27）；`Sage-2.0` 后端与 Gate 4 **24/24**；**缺口**：`Sage-2.0/web-store/src/lib/sanitization.ts` 仅含 **6** 条粗规则 | **PARTIAL · P1** (`AUDIT-013`) |
| **`docs/ → drafts/` 链接隔离** | 见维度 B | 3 相对豁免 + 17 未防护绝对 URL = **20** 条（见 `AUDIT-012`） | **PARTIAL · P1** |

### 2. 精确文件行号证据锚点

- `[Sage-2.0@1766fbd | web-store/src/lib/sanitization.ts:L41-L81]`、`[Sage-2.0@1766fbd | backend/store_v2_serializers.py:L38-L72]` — 6 条 vs 24 条规则。
- `[Sanbao@aa53fb8d | docs/specs/2026-12-12-stitch-27-surface-contract.json:L15-L33]`、`L95-L105`、`[Sanbao@aa53fb8d | scripts/gates/stitch-baseline-integrity.mjs:L42-L55]` — 3 项内部漂移。
- `[Sanbao@aa53fb8d | apps/sage-shell/src/product/app/desktop/knowledge/knowledge-ownership-view.tsx:L1-L40]`、`[Sage-Native-soul@0eb423d | docs/decisions/D-87-constitution-unification.md:L29-L29]` — `6×4` 正交轴。
- `[Sage-2.0@1766fbd | drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf:L104-L173]` — 4 条 MCP/OAuth 路由。

### 3. 严重度分级与发现映射

- **P1**：`AUDIT-013`、`AUDIT-014`、`AUDIT-015`（另与维度 B 关联 `AUDIT-012`）。

### 4. 修复建议与治理分类

- 全部属于 **`D-01～D-87` 框架内收口**（`derived_resync` / `in_place_errata`），补强 Gate 4 对 `web-store/src/` 源码规则集的对账并补齐 `6×4` 正交对照矩阵。

---

## 维度 D：Contract Epoch 1.3 契约锁、鉴权、账本与消费测试深度

### 1. 现状事实对账表

| 核查项 | 权威口径 | 实测现状 | 状态 |
| :--- | :--- | :--- | :---: |
| **36 份契约 SHA-256 同锁** | `Epoch 1.3` / `049ea001` | 三仓 `contracts-pin.json` **36/36 SHA-256 精确一致**，`soul_pin_sha256` = `71f2bad9...`，`049ea001..0eb423d` 对 `docs/contracts/` 与 `scripts/` **零字节差值**（8 类：`schema:15, fixture:7, binding:4, catalog:4, registry:3, validation:1, ruleset:1, prose:1`） | **PASS** |
| **`OperatingScope` 六维同构** | `sage-operating-scope-v1.schema.json` | **严重非同构**（字段集、渠道枚举、`market` 正则全冲突），且 `Sage-2.0` Python vs TS 校验器自身亦有 4 项规则漂移 | **FAIL · P0** (`AUDIT-001`) + **P2** (`AUDIT-024`) |
| **`desktop_governance` 账本与迁移** | Append-Only / SQLite / PG16 | 实际目录区分：`backend/desktop_governance/migrations/` 含 `0001_initial` + `0002_ud04_capability_ledger`（实体 23–25，PG `plpgsql` + SQLite `BEFORE UPDATE/DELETE` 只增触发器）；`backend/migrations/` 跑至 **`0026`**（含 `DesktopTokenRevocation`）；`commerce` 跑至 `0035`；S4 `36b4644` 已修文件型 SQLite 测试库 | **PASS** |
| **三条鉴权通路（`D-69/70/71/72`）** | 严格 fail-closed & 范围分离 | `D-71` 3-verb scope 齐备（过渡期至 `2027-03-21`，但 **`D-86 #8` 笔误写为 `2026-03-31`**）；`D-72` 撤销模型/端点/管理命令完备；`D-69` **额外接受 `phone_verified=True`**（超 `D-86 #7` 授权）；`D-70` **缺失 `Tenant`/`TenantMembership`/`OrgUnit` 模型**；`egress_proxy.py` 实装 `CONNECT :443` 白名单与公网 DNS 防护 | **PARTIAL · P1/P2** (`AUDIT-016/022/023`) |
| **`AccessPlan / Receipt`（`D-74/86`）** | 4 态、`partial_blocked` 硬锁 | 双端均严格实现 4 态 `{succeeded, failed, pending, unknown}`、HMAC-SHA256、Claim-Check 与必选组件未全绿强锁 `partial_blocked` | **PASS** |
| **四大跨境确定性核算器** | 4/4、7 币种、7 正 7 反 | `Sanbao` `4/4` 核算器、`7/7` 币种（ISO 4217 零辅币精度 `JPY/KRW/VND`）、`7/7` 正例 + `7/7` 反例位级通过 | **PASS** |
| **`WP-D08-10` 双七维门禁** | `GATE-ADM-7D` + `GATE-RUN-7D` | `GATE-RUN-7D` 已实装；**`GATE-ADM-7D`（`CapabilityFactRecord`）零代码实现**（`WP-D08-10` 仍 `proposed`） | **PARTIAL · P1** (`AUDIT-017`) |
| **`RG-01..07 / RT-01..05` 消费测试深度** | 真实账本重放 | `Sage-2.0` 为 `[schema-only]`；`Sanbao` `wave-f8` 用真实 `node:sqlite` 跑通 `7/7` 正反例与 digest 链（但用测试局部表 `rg_gate_streams` 非生产 `ledger-v1.sqlite3`，`RT-02..05` 缺独立 SQLite 重放） | **PARTIAL · P2** (`AUDIT-025`) |
| **`ADR-0687..0706` 回填 & 快照对齐** | 72h Backfeed（`D-87.8`） | **18/20 未回填**（仅 `ADR-0687` 已回填且内文滞后 `18/ce84a87d/18`，`ADR-0700` 仅草稿 1 处）；`capability-trace-manifest.v1.json` 仍锁桌面 `18` 规则快照 | **PARTIAL · P1** (`AUDIT-018`) |

### 2. 精确文件行号证据锚点

- `[Sage-Native-soul@0eb423d | docs/contracts/schemas/sage-operating-scope-v1.schema.json:L1-L25]`、`[Sage-2.0@1766fbd | backend/store_operating_scope.py:L16-L50]`、`[Sage-2.0@1766fbd | web-store/src/lib/scope-validator.ts:L1-L47]` — `OperatingScope` 非同构。
- `[Sage-2.0@1766fbd | backend/desktop_billing.py:L25-L61]`、`[Sage-Native-soul@0eb423d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2440-L2442]` — `D-70` 缺 `Tenant`、`D-69` `phone_verified`、`D-86 #8` 日期笔误。
- `[Sage-2.0@1766fbd | backend/desktop_auth.py:L314-L360]`、`[Sage-2.0@1766fbd | backend/desktop_governance/api.py:L91-L125]` — 鉴权实装。
- `[Sanbao@aa53fb8d | apps/sage-shell/src/security/capability-registry.ts:L708-L825]`、`[Sanbao@aa53fb8d | docs/evidence/dev-00/WP-D08-10.md:L1-L26]` — `GATE-ADM-7D` 缺口。
- `[Sanbao@aa53fb8d | docs/adr/ADR-0687.md:L58-L70]`、`[Sage-Native-soul@0eb423d | docs/contracts/bindings/capability-trace-manifest.v1.json:L7-L46]` — ADR 与快照漂移。
- `[Sanbao@aa53fb8d | apps/sage-shell/test/wave-f8-cleanmac-spawn-and-soul-rg07-replay.spec.ts:L653-L722]`、`[Sanbao@aa53fb8d | apps/sage-shell/src/domain/seller-sanitization-pipeline.ts:L72-L240]` — SQLite 重放表与 URL 豁免。

### 3. 严重度分级与发现映射

- **P0**：`AUDIT-001`（`OperatingScope` 非同构）。
- **P1**：`AUDIT-016`（缺 `Tenant`）、`AUDIT-017`（缺 `GATE-ADM-7D`）、`AUDIT-018`（ADR 回填与快照矛盾）。
- **P2**：`AUDIT-022`（`D-69 phone_verified`）、`AUDIT-023`（`D-86 #8` 日期笔误）、`AUDIT-024`（Py/TS 漂移与旧路径）、`AUDIT-025`（RG/RT 深度与脱敏旁路）。

### 4. 修复建议与治理分类

- `AUDIT-001` 与 `AUDIT-016`、`AUDIT-022` 需提请新裁决（候选 `D-88+`）；其余均可在 `D-01～D-87` 内通过 `derived_resync`、`in_place_errata` 与 `ci_gate_addition` 闭环。

---

## 维度 E：第六仓、技能与专家资产、MGT 边界与首链闭环

### 1. 现状事实对账表

| 核查项 | 权威口径 | 实测现状 | 状态 |
| :--- | :--- | :--- | :---: |
| **第六仓 `P` (`paper_to_skills`)** | 90 引用 | `D-61` 六仓矩阵精确记录 `P` 引用 **90** 次；`candidate:13 / supporting:57 / context:20 / none:18` | **PASS** |
| **`Sanbao` 技能与 `202` 残留** | 94 `SKILL.md` / 0 正向 `202` | `assets/experts/pilot-skills` 精确 **94** 份 `SKILL.md`；文档/README/源码 **0** 正向 `202` 技能残留 | **PASS** |
| **53 不可变专家与 `specialist-seat-*`** | 3 MGT + 50 AGT | `experts-53.v1.json` 与 `Sanbao/assets/experts/expert-registry.json` 均为 **53** 席；`Sanbao` 中 6 处 `specialist-seat-*` **100% 为负向阻断/测试断言**（0 正向残留）；Soul `seat-bindings.v1.json` 保留 `deprecated_internal_bridge_only` 桥接字段 | **PASS**（设日落日期 `AUDIT-026`） |
| **`M0→M4` 净室晋级阶梯** | 独立晋级 | `Sanbao` 代码未直接引用 `paper_to_skills` `M0→M4`（仅在脱敏阻断词表与历史 ADR 中记录） | **PASS** |
| **`MGT` 不出货复核边界** | `NA-11` vs 9 P0 缺口 | `NA-11` 仅允许 `mgt-001..003` 交互式顾问会话并硬阻断无人值守派发；Soul 的 **9 个 `SKILL-MGT-*` P0 证据缺口**仍维持未关闭 | **PASS**（持续追踪） |
| **20 pilot tasks vs 36 例 9 槽 fixture** | `D-86 #1` 36 例 | `Sanbao/docs/eval/pilot-seat-tasks.v1.json` 为 **20** 条任务，不可与 `D-86 #1` 规定的 36 例 9 槽 fixture 混称 | **PARTIAL · P2** (`AUDIT-026`) |
| **`D-85` 首链（`VOC → Shopify`）** | 闭环验收 | `voc_dataset` 上传与 `shopify-draft-theme`（禁直推 `main`）组件已落位；模板独立定价、真实流量护栏签批与控制面迁移仍未闭环 | **PARTIAL · P2** (`AUDIT-026`) |
| **核算器文档计数** | 7 正 + 7 反 | `Sanbao` 测试实测 **7 正 + 7 反**，但 `W2-2a` 笔记正文仍写 `6 正 + 7 反` | **PARTIAL · P2** (`AUDIT-026`) |

### 2. 精确文件行号证据锚点

- `[Sanbao@aa53fb8d | docs/notes/implemented/architecture/2026-12-19-w2-deterministic-calculators-and-cold-start-skills.md:L18-L34]`、`[Sanbao@aa53fb8d | apps/sage-shell/test/deterministic-calculators-contract.spec.ts:L270-L308]` — `6+7` vs `7+7`。
- `[Sanbao@aa53fb8d | docs/eval/pilot-seat-tasks.v1.json:L1-L40]` — 20 任务非 36 例 fixture。
- `[Sage-Native-soul@0eb423d | docs/contracts/bindings/seat-bindings.v1.json:L10-L56]` — `deprecated_internal_bridge_only` 桥接字段。
- `[Sage-Native-soul@0eb423d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2410-L2429]` — `D-85` 闭环尾项。

### 3. 严重度分级与发现映射

- **P2**：`AUDIT-026`。

### 4. 修复建议与治理分类

- 属既有 **`D-01～D-87` 框架内文书与排期收口**（`in_place_errata`），无需新决策。

---

## 维度 F：发布分发、商业冻结、兼容矩阵与 CI 门禁补强清单

### 1. 现状事实对账表

| 核查项 | 权威口径 | 实测现状 | 状态 |
| :--- | :--- | :--- | :---: |
| **`/releases/` 分发源与 README 冲突** | 三仓一致发版真相 | `Sage-2.0` 宣称 `v0.2.11 · 已公证` 并请求 `/releases/latest-mac.json`；`Sanbao/README.md:L133,L177,L193` 声明公开下载与更新 feed 未确认（`L189` 另列云商务生产验收待完成）；Soul ⑥/⑦ 仍列 `S4-CEREMONY` | **FAIL · P0** (`AUDIT-003`) |
| **增量演进复核** | `8fc775b..1766fbd` / `6193a99..aa53fb8d` | `Sage-2.0` 仅 13 文件增量（env 透传、文件型 SQLite + 单源下载页 `0.2.11`、审计台账）；`Sanbao` 仅 2 提交（Wave S3 动态版本单源 + DMG 演练回执） | **PASS** |
| **Soul 旧发布锚点 `0.2.7`** | `0.2.11` | `sync_prd_blueprint_html.py`、蓝图 HTML 与路线图仍保留 `0.2.7` 与 `d8b04e2/5e46681c/abc5ce6` | **PARTIAL · P1** (`AUDIT-020`) |
| **`purchase-2026-12` 与开关语义** | `UD-29` 双层边界 / 12 档 | 12 档价格/点数/席位一致；**冲突**：三套开关名与默认值分裂（Soul `true` vs Store 默认全 `False` 需 secrets 覆写）；Store 夹具漏 `enterprise`、`credits_quantity` 字符串 vs 整数、`billing_cycle: ""` vs `"one_time"` | **PARTIAL · P1** (`AUDIT-019`) |
| **显式缺口供给** | `explicit_gap` | `store_v2_registry.py` 共 **6** 项 `explicit_gap`（1 工作流 `GAP-PRICE` + 5 非工作流 `WB-FIN/SKL-NPS/KB-EPR/EXT-CUSTOMS/SVC-TRACK`） | **PASS** |
| **RACI 与三权席位** | `D-87.4` 实名拆离 | `person:store-backend-lead` 仍“待实名登记”，3 个 `is_staff` 均为 `pending_wave2_provisioning` | **PARTIAL · P1** (`AUDIT-021`) |
| **Wave 4 五铁律与兼容矩阵** | `Epoch 1.3` / `0.2.11` | `desktop_min_version: 0.2.11`、14 活跃接口、3 条过渡时钟在位；外部 `L2-L4` 写、按次扣费、自助退款维持关闭 | **PASS** |
| **GA 核验表（5/8 + 3/8）** | Fail-Closed | ①②③④⑧ `VERIFIED-PRE-GA`、⑤⑥⑦ `S4-CEREMONY`；但条目 ② 与 `WP-D01-06.md` YAML 缺口表述自相矛盾 | **PARTIAL · P2** (`AUDIT-028`) |
| **Nginx 与离线审核回退** | 生产收敛 | `store-nginx.conf` 与 `nginx-sagegogo.conf` 语义分叉；`OfficialReviewDesk.tsx` 含 `DEMO_STAFF_ACTORS` 离线回退 | **PARTIAL · P2** (`AUDIT-027`) |

### 2. 精确文件行号证据锚点

- `[Sage-2.0@1766fbd | src/desktop-release.json:L1-L10]`、`[Sage-2.0@1766fbd | pages/download.html:L21-L24]`、`L85-L89`、`[Sanbao@aa53fb8d | README.md:L133-L133]`、`L174-L194` — 跨仓分发冲突。
- `[Sage-Native-soul@0eb423d | docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.json:L25-L58]`、`[Sage-2.0@1766fbd | backend/settings.py:L175-L221]`、`[Sage-2.0@1766fbd | backend/commerce/fixtures/billing_products_2026_12.json:L1-L45]` — 商业开关与夹具差异。
- `[Sage-Native-soul@0eb423d | docs/governance/raci-roster.yaml:L28-L33]`、`L58-L70` — RACI 占位。
- `[Sage-Native-soul@0eb423d | scripts/sync_prd_blueprint_html.py:L101-L106]`、`[Sage-Native-soul@0eb423d | docs/product/sage-prd-native-operating-system-blueprint-stable.html:L1339-L1434]` — 旧 `0.2.7` 与 commit 锚点。
- `[Sage-2.0@1766fbd | drafts/restricted-deploy/store-nginx.conf:L1-L40]`、`[Sage-2.0@1766fbd | web-store/src-internal/components/OfficialReviewDesk.tsx:L25-L41]` — Nginx 分叉与 demo 回退。
- `[Sage-Native-soul@0eb423d | docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md:L199-L207]`、`[Sage-Native-soul@0eb423d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L270-L270]` — GA ② 矛盾。

### 3. 严重度分级与发现映射

- **P0**：`AUDIT-003`。
- **P1**：`AUDIT-019`、`AUDIT-020`、`AUDIT-021`。
- **P2**：`AUDIT-027`、`AUDIT-028`。

### 4. 必须补强的自动化 CI 门禁清单

1. **Soul `check-evidence-sync.mjs`**：结构化解析 YAML/表格 `signoff_mode`（拦截 `2026-12-26` 假阳炸弹，`AUDIT-004`）。
2. **Soul Node 校验脚本**：统一采用 `fs.realpathSync` 做入口守卫（消灭 `/tmp` 假绿，`AUDIT-005`）。
3. **Soul `constitution-ci.yml` & `pages.yml`**：接入 `check-trace-chain.mjs`、`build_pages_site.py`（补 `"knowledge"`），修正 `"7-Gate"` / `"Epoch v1.2"` 标签（`AUDIT-006`/`029`）。
4. **Soul `GATE_3` & `GATE_7`**：扩写陈旧计数正则（拦 `18 份/18锁/26 锁/130 码/87 码/0.2.7/Epoch v1.1-1.2`），增加 Markdown 表格列数一致性静态检查，扩展行上限覆及新脚本与存量 `drafts/scripts/`（`AUDIT-009`/`010`/`029`）。
5. **Soul `check-draft-isolation.mjs`**：拦截 `github.com/.../blob/.../drafts/` 绝对 URL（`AUDIT-012`）。
6. **Store CI Gate 4 & `desktop_contract_tests.py`**：新增 `OperatingScope` Schema 消费测试（待 `AUDIT-001` 裁决后启用）、`web-store/src/lib/sanitization.ts` 24 规则对账、商业夹具 Schema 对账（`AUDIT-001`/`013`/`019`）。
7. **Sanbao CI**：`GATE-ADM-7D`（`CapabilityFactRecord`）静态准入验证、`RG-01..07` 生产 `ledger-v1.sqlite3` Schema 重放、`RT-02..05` 运行时重放及 `URL`/导出标题脱敏负测（`AUDIT-017`/`025`）。

---

## 架构治理裁决建议（`D-01～D-87` 框架内闭环 vs `D-88+` 候选）

| 分类 | 适用发现 ID | 裁决说明与建议动作 |
| :--- | :--- | :--- |
| **保持 `D-01～D-87` 闭环（零改动）** | 36/36 SHA-256 契约锁、106 术语、25 实体、53 专家、94 技能、`D04-05` 后端/桌面 24 规则、四大核算器、`AccessPlan` 4 态、`Store` 52/70/72/32 路由与 4 条 MCP/OAuth 路由、Append-Only `0002` 与 `0026` 迁移 | 宪法底座扎实，无须重开已封闭决策。 |
| **`D-01～D-87` 内工程收口（26 项）** | `AUDIT-002`～`015`、`AUDIT-017`～`021`、`AUDIT-023`～`029` | 分别以 `in_place_errata`、`derived_resync`、`contract_pin_bump`（`Epoch 1.4` 修复 `work-packages-138` 与 `capability-trace-manifest`）与 `ci_gate_addition` 收口；优先在 **`2026-12-25` 前** 修复 `AUDIT-004`。 |
| **真正需要新架构决策 `D-88+`（3 项）** | 1. **`AUDIT-001`**（P0，`OperatingScope` 六维元组非同构）<br>2. **`AUDIT-016`**（P1，`D-70/D-86 #6` 独立 `Tenant` 三表缺失）<br>3. **`AUDIT-022`**（P2，`D-69` 静默建档接受 `phone_verified=True`） | 无法靠文档勘误消解，涉及契约语义与安全/账户边界变更：建议由架构委员会打包为 **`D-88`** 一次性拍板（① `OperatingScope` 规范元组或双层映射契约；② `Tenant` 立即 expand-only 建表或正式推迟 `R-Wave-4`；③ `phone_verified` 授权或回收）。 |
