# 仓 1/3：`Sage-Native-soul`（宪法与契约真源仓）Stage 2 执行提示词

> 适用仓库：`https://github.com/zjgulai/Sage-Native-soul`（基线 `main @ 0eb423ddf95b8e820e508d2dc389cebda023f094`，当前契约锁 `Epoch 1.3 / 049ea001141b409ede03a11242c32ca57ab09bc6`）
> 审计真源：`/Users/ll/Documents/Sage/Sage三仓/soul-constitutional-audit-20261223.md` ｜ `/Users/ll/Documents/Sage/Sage三仓/soul-constitutional-findings-20261223.json`
> 跨仓顺序：建议**最先执行本仓**；若启用 Stage B（`Epoch 1.4`），完成时必须回传 `<NEW_SOUL_COMMIT_SHA>` 与 `<NEW_SOUL_PIN_SHA256>` 给 `Sage-2.0` 与 `Sanbao`。

---

## Step 0：启动即向我确认（未获回复前禁止修改争议项）

第一轮先只读核验 `zjgulai/Sage-Native-soul` `main` 是否越过 `0eb423d`，并检查 `docs/contracts/README.md` 是否列在 `docs/contracts/contracts-pin.json` 中；然后用精简列表向我逐项确认 **`S-Q1`～`S-Q6`**（支持我回复 **“全部按推荐”** 或 **“S-Q1=B, 其余推荐”**）：

1. **`S-Q1` · `AUDIT-001`（P0）· 候选 `D-88.1`（`OperatingScope` 六维元组）**
   - **A（推荐）**：双层解耦——保留 Soul 六维域模型，新增 `StoreExecutionScope` 映射契约。
   - **B**：单轨统一——以 Soul `sage-operating-scope-v1.schema.json` 为唯一标准通知 `Sage-2.0` 迁移。
   - 未确认默认（Fail-Closed）：不动 `sage-operating-scope-v1.schema.json`，仅登记待裁。
2. **`S-Q2` · `AUDIT-016`（P1）· 候选 `D-88.2`（`Tenant` 三表时机）**
   - **A（推荐）**：批复推迟至 `R-Wave-4` 控制面前建表，当前维持 `BillingAccount.pk` 投影。
   - **B**：要求 `Sage-2.0` 本轮执行 `0027` expand-only 迁移建表。
   - 未确认默认（Fail-Closed）：登记待裁。
3. **`S-Q3` · `AUDIT-022`（P2）· 候选 `D-88.3`（`D-69 phone_verified=True`）**
   - **A**：正式追认纳入 `D-86 #7` 与 `desktop-identity-provisioning-v1.md`。
   - **B（推荐）**：维持仅 `email_verified=True`，通知 `Sage-2.0` 收紧代码。
   - 未确认默认（Fail-Closed）：保持契约不动，登记待裁。
4. **`S-Q4` · `AUDIT-003`（P0）+ `AUDIT-021`（P1）**：
   - `AUDIT-003`（GA 表 ⑥/⑦）：有无 `0.2.11` 线上 `/releases/` `HTTP 206` 与公证回执？（**无则默认保持 `S4-CEREMONY` 不翻转**）
   - `AUDIT-021`（`raci-roster.yaml`）：请提供 `person:store-backend-lead` 实名自然人（须与李梁互异，满足 `D-87.4`）及 3 个互异 `is_staff`（`submitted_by / verified_by / decided_by`）开通状态；暂未开通答“暂缓”（**严禁伪造姓名**）。
5. **`S-Q5` · `Epoch 1.4` 发版开关**：
   - **A（推荐）**：先执行 **Stage A（零哈希改动，立刻拆掉 `2026-12-26` CI 炸弹）**，再按 `S-Q1..S-Q3` 执行 **Stage B（升锁 `Contract Epoch 1.4` 并输出新 `SOUL_COMMIT_SHA` 与 `SOUL_PIN_SHA256`）**。
   - **B**：本轮仅执行 Stage A，保持 `contracts-pin.json` 锁定 `Epoch 1.3 @ 049ea001`。
   - 未确认默认（Fail-Closed）：选 B。
6. **`S-Q6` · `AUDIT-029`（重复分支）与 Git 推送模式**：
   - 两条与 `main afbfb1f` patch-id 相同的重复分支：`origin/develop @ 012ebc91`、`origin/docs/secondary-plan-v2-worktree @ ec567e0a` → 删除 `[A]` / 保留 `[B-默认]`。
   - 推送模式：在 `/Users/ll/Documents/Sage/Sage三仓/work/Sage-Native-soul` 干净克隆并切分支 `fix/stage2-audit-20261223`，允许 push 分支开 PR `[A-推荐]` / 仅本地 commit `[B-默认]`（**严禁直推 `main`**）。

---

## 环境与红线
- macOS 联网 `git` 前缀：`https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 GIT_TERMINAL_PROMPT=0 git -c credential.helper=`
- 严禁触碰 `/tmp/sage-audit-readonly/` 及 `/Users/ll/Documents/Sage/{Sage-2.0,Sanbao}`。
- 不得破坏已 PASS 底座：`106` 术语、`25` 实体、`53` 专家、`94` 技能口径、`36/36` SHA-256（Stage A 期间）。
- 改前必读原文件确认最新行号；小步提交并在 commit message 标注 `AUDIT-XXX`。

---

## Stage A（零契约哈希变动 · 最高优先级必须在 `2026-12-25` 前合入）

### A1. CI 止血与工具链修复
1. **`AUDIT-004`（P1 · `2026-12-26` 定时 CI 假阳炸弹）**：`scripts/check-evidence-sync.mjs`（`L65-L78`）、`.github/workflows/constitution-ci.yml`（`L8-L12`）——将裸正则 `/oral-relayed/g` 改为结构化解析 YAML frontmatter 或 Markdown 表格 `signoff_mode`（忽略 `"0 oral-relayed"`），补否定表述回归自测。
2. **`AUDIT-005`（P1 · macOS `/tmp` 软链接静默假绿）**：`scripts/check-draft-isolation.mjs`（`L118-L122`）、`scripts/check-release-train.mjs`（`L167-L171`）、`scripts/check-trace-chain.mjs`（`L653-L658`）——入口守卫统一改为 `fs.realpathSync(process.argv[1]) === fs.realpathSync(fileURLToPath(import.meta.url))` 并验证软链接调用真实输出校验日志。
3. **`AUDIT-006`（P1 · CI 漏检、Pages 漏发与旧仓名 `../Sage`）**：
   - `.github/workflows/constitution-ci.yml`（`L35-L75`）接入 `check-trace-chain.mjs --manifest-only` / `--self-test` 及 `build_pages_site.py` 构建验证；
   - `scripts/build_pages_site.py`（`L32-L42`）`DOCS_SUBDIRS` 补入 `"knowledge"`（确保 `docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md` 上线 Pages）；
   - 将 5 个脚本（`check-trace-chain.mjs:L1-L15`、`check-evidence-sync.mjs:L114`、`check-release-train.mjs:L145`、`scripts/dev/dev-check.sh:L15`、`scripts/dev/dev-up.sh:L10`）默认兄弟仓名由 `../Sage` 改为 `../Sanbao`（保留参数覆写）。
4. **`AUDIT-029`（P2 · 工具链与仓内卫生）**：
   - `scripts/sync_prd_blueprint_html.py`（`L1-L20`）补 `# -*- coding: utf-8 -*-` 与 Python 版本校验；
   - `.github/workflows/pages.yml`（`L20-L46`）`"7-Gate"` → `"8-Gate"`，`constitution-ci.yml`（`L43`）`"Epoch v1.2"` → `"Epoch v1.3"`，补全 `scripts/contracts/epoch12-checks.mjs` 注释说明；
   - `.kiro/plan/*.md`（含 `task_plan.md:L1-L11`）改为 `status: archived`；
   - `docs/specs/sage-six-repo-capability-mapping-stable.md`（`L1-L15`）去除“草案，供用户确认/归档；不是正式决策”字样；
   - `README.md`（`L108-L116`）目录树补全 `decisions/`、`governance/`、`knowledge/`、`specs/`；
   - `scripts/soul_gate_checks.py`（`L37-L68`）扩充 `GATE_7` 行数目标覆盖新脚本（并评估存量大脚本上限）；
   - `drafts/scripts/run-skill-pilot-sk01-sk02-draft.py`（`L47`）家目录依赖加环境变量保护；清理确认无引用的 `drafts/contracts/bindings/capability-binding.v2.json` 并记录 `drafts/analysis/tri-repo-master-audit-20261221/`（5.5MB）归档建议。

### A2. 核心台账、派生同步与门禁补强
5. **`AUDIT-009`（P1 · 损坏表格 + 门禁）**：修复 `docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md`（`L272-L296`，把 `L292-L295` 移回 `L274` 下方 `### 7.3` 之前）与 `docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md`（`L200-L202`，补闭合 `|` 并删除多余 `|`）；在 `GATE_7` 增加全仓 Markdown 表格列数一致性静态检查。
6. **`AUDIT-008`（P1 · 统一 `87 项决策` + 解耦 `GATE_3`）**：`scripts/soul_gate_checks.py`（`L246-L282`）改为从 `docs/constitution-manifest.json` 动态读取 `decisions_master_count`（`86`）与 `decisions_max_id`（`87`）；批量统一 15 份非草稿文件（63 处）与 `docs/index.html`（`L197-L205,L363-L367`）为“87 项决策（总册 `D-01～D-86` ＋ 独立增量 `D-87`）”。
7. **`AUDIT-010`（P1 · 陈旧计数与 `GATE_3` 扩词）**：
   - 更新 `docs/index.html`（`L230-L292`：`130`→`131` 错误码、`26 锁`→`36 锁`）、路线图、开发计划、`drafts/scripts/build-dual-product-atlas-draft.py`、`drafts/scripts/dual_product_atlas_sections.py`；
   - **哈希安全守卫**：仅当 `docs/contracts/README.md` **不在** `contracts-pin.json` 锁定列表内时才在 Stage A 修改它（`12/13/87`→`13/14/96`、`18 条`→`24 条`、`Epoch v1.2`→`1.3`、`14→18`→`36`）；若已被锁定，则移至 **Stage B**；
   - 扩展 `GATE_3`（`soul_gate_checks.py:L292-L298`）正则拦住 `18 份/18锁/26 锁/130 码/87 拒绝码/0.2.7/Epoch v1.1-v1.2`。
8. **`AUDIT-011`（P1 · `D-87.4` 路径勘误与签认注记）**：在 `docs/architecture/sage-decisions-native-agenticos-stable.md`（`L2259,L2449`）与 `README.md`（`L74-L76`）标注 `operating-scope.ts` → `web-store/src/lib/scope-validator.ts`；在 `docs/decisions/D-87-constitution-unification.md`（`L28-L40`）补充 `2026-12-22` 签认进展与 `WP-D01-06.md` YAML 缺口。
9. **`AUDIT-012`（P1 · `docs/ → drafts/` 绝对 URL 隔离）**：`scripts/check-draft-isolation.mjs`（`L1-L60`）扩正则拦截 `https://github.com/zjgulai/Sage-Native-soul/blob/.*/drafts/`；逐条处理 3 条豁免相对路径（`docs/integration/sage-repo-contribution-pointer-stable.md:L46,L62,L160`）与 17 条绝对 URL（`sage-decisions:558/560/562/564/1904`、`governance-ledger:53`、`access-matrix:18(×2)/264/273/284/289`、`test-targets:188/189`、`sage-plan:17(×3)`）。
10. **`AUDIT-020`（P1 · 消除 `0.2.7` 与旧 commit 硬编码）**：重构 `scripts/sync_prd_blueprint_html.py`（`L101-L106,L226-L230,L253`）从单一真源读下游基准与版本，把 `d8b04e2/5e46681c/abc5ce6/0.2.7` 标注为 `2026-12-18` 历史采样，重跑生成 `docs/product/sage-prd-native-operating-system-blueprint-stable.html`（`L1339-L1434`）并更新路线图（`L172-L173`）。
11. **其余 Soul 非契约项**：
    - `AUDIT-015`（P1）：在 `CONTEXT.md` 补齐 `6×4` 知识正交矩阵表；
    - `AUDIT-018`（P1）：回填 `Sanbao` `ADR-0688..0706`（尤以 `ADR-0704/0705/0706` 为先）架构事实至治理/架构台账；
    - `AUDIT-021`（P1）：按 `S-Q4` 更新 `docs/governance/raci-roster.yaml`（未提供则保持占位加阻断注记）；
    - `AUDIT-023`（P2）：勘误 `D-86 #8`（`sage-decisions-native-agenticos-stable.md:L2442`）`2026-03-31` → `2027-03-21`；
    - `AUDIT-026`（P2）：追踪 `D-85`（`VOC→Shopify`）未闭环尾项，标注 `seat-bindings.v1.json` 弃用桥接字段的日落计划（若在锁内则移 Stage B 改文件，Stage A 仅在文档旁注）；
    - `AUDIT-028`（P2）：将路线图 GA 条目 ② 标注细化为 `VERIFIED-PRE-GA（YAML 头待下游补齐）`；
    - `AUDIT-003`（P0）：仅在收到真实 `HTTP 206` 与公证回执时翻转 GA 核验表 ⑥/⑦。

---

## Stage B（仅当 `S-Q5=A`）：升级 `Contract Epoch 1.4` 并重算 `contracts-pin.json`
1. 落地 **`D-88`** 正式决策文档（涵盖 `S-Q1` `AUDIT-001`、`S-Q2` `AUDIT-016`、`S-Q3` `AUDIT-022`）并更新 `docs/decisions/INDEX.md`。
2. **`AUDIT-002`（P0）**：重发 `docs/contracts/catalogs/work-packages-138.v1.json`，严格对齐 `D-62` 首批 18 包原 ID 与语义，新增包另配无碰撞 ID，显式拆列 `dev10` 基础 `15` 包 / `P-01a+P-01b` 拆分 `16` 项与首链 `6+1=7` 项。
3. **`AUDIT-018`（P1）**：按实证刷新 `docs/contracts/bindings/capability-trace-manifest.v1.json` 桌面 `24/24` 快照。
4. **`AUDIT-019`（P1）**：在 `docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.json` 补齐规范开关映射表（明示代码默认 `False` vs 生产 secrets `true`）并统一 `credits_quantity`、`billing_cycle: "one_time"`、`enterprise`（`custom_offline`）占位策略。
5. **`AUDIT-025`（P2）**：为 `docs/contracts/sage-d04-05-seller-sanitization-v1.json` 前 17 条规则显式补齐 `"severity": "hard_block"`。
6. （若 Stage A 跳过）刷新 `docs/contracts/README.md` 与 `seat-bindings.v1.json` 日落注记；重算 `docs/contracts/contracts-pin.json`（`contract_epoch: "1.4"`）。

---

## 复验与回执要求
1. 使用 Python ≥3.12（及 `jsonschema`）跑通：`gate_soul_constitution.py --self-test`、全部 `check-*.mjs`（含 `/tmp` 软链接路径调用测试）、`check-governance-ledger.py`、`build_pages_site.py`（断言 `_site/knowledge/` 存在且 `_site/drafts/` 不存在）。
2. Stage A 结束时确认 `git diff 049ea001..HEAD -- docs/contracts/` 为空（若进 Stage B 则输出新的 **`SOUL_COMMIT_SHA`** 与 **`SOUL_PIN_SHA256`** 供下游两仓刷锁）。
3. 输出本仓涉及的 `AUDIT-*` 逐项状态表、commit SHA、测试结果与 `git status --short`。
