# `Sage-Native-soul` 单仓模块化代码级深度审计报告（R2 · 2026-12-23）

> **审计范围与只读隔离声明**：本报告仅针对 **`Sage-Native-soul`**（`/tmp/sage-audit-readonly/Sage-Native-soul`，100% 只读）开展逐模块代码级与产品研究双维审计。所有整改项 `SOUL-01..SOUL-30` 严格遵循 **Soul-Only MECE 铁律**，限定于本仓内部文档、机器契约、校验脚本与 CI 工作流，**不包含** `Sage-2.0`、`Sanbao` 源码缺陷或跨仓锁步施工任务。所有证据引用均采用 `Sage-Native-soul@2442814d | path/to/file:Lstart-Lend` 锚定语法并经脚本逐条核验文件存在性与行号边界。
>
> **审计覆盖率**：全仓 **8 个 MECE 模块（`S-M1`～`S-M8`）**、**150 个追踪核心文件**（`docs/` 69 份 / 27,292 行 / 5.83 MB；`scripts/` 17 份 / 5,212 行 / 0.23 MB；`drafts/` 58 份 / 87,916 行 / 18.30 MB；`.kiro/` 4 份 / 336 行；`.github/` 2 份 / 171 行），以及 `36/36` SHA-256 受锁契约文件与 `scripts/` 只读 dry-run 实证。

---

## 0. 执行摘要与基线全量核验

### 0.1 仓库基线与资产规模快照

| 核验维度 | 实测结果 | 证据锚点 / 说明 |
| :--- | :--- | :--- |
| 远端与分支 | `origin https://github.com/zjgulai/Sage-Native-soul.git` | HEAD 位于 `main` / tag `v0.3.0` |
| 冻结提交 `HEAD` | `2442814d557ea779995cb78580d62234d71e4603`（短码 `2442814d`） | `git status --short` = 0 tracked 改动 |
| 契约锁基准提交 | `049ea001141b409ede03a11242c32ca57ab09bc6`（短码 `049ea001`） | `Contract Epoch 1.3`、`pin_format: sage-contracts-pin-v1.1` |
| `contracts-pin.json` SHA-256 | `71f2bad97411e2b581f97076f45f273c3c78aa4d4b71697354975ad5d8a85567` | **36/36 文件实算 PASS（ok=36, bad=0, missing=0）** |
| 36 份受锁文件分类 | `schema`: 15、`fixture`: 7、`binding`: 4、`catalog`: 4、`registry`: 3、`validation`: 1、`ruleset`: 1、`prose`: 1 | 6 份机读文件缺 `schema_ref`（见 `S-M7`） |
| 正式文档体量 (`docs/`) | **69 文件 / 27,292 行 / 5.83 MB** | 含 `3.82 MB` 单体离线 HTML 蓝图（3,059 行） |
| 校验脚本体量 (`scripts/`) | **17 文件 / 5,212 行 / 0.23 MB** | `check-contracts.mjs` 832 行（距 850 上限仅 18 行） |
| 隔离草稿体量 (`drafts/`) | **58 文件 / 87,916 行 / 18.30 MB** | 行数为正式 `docs/` 的 **3.2 倍**、体积 **3.1 倍** |
| 隐藏配置与 CI | `.kiro/` 4 文件（336 行）；`.github/` 2 文件（171 行） | `.kiro/plan/task_plan.md` 滞留于 D-61 |

### 0.2 最近提交演进与分支偏离

近 10 条主线提交呈现明显的「契约封板 → 偏差关闭 → GA 封典」推进节奏：`4c22a6a` 封板 `Epoch 1.3` 宪法与夹具；`049ea00` 补齐 Guard B 追溯链与 Gate 5 探针；`6bab275` 同步 `DEV-00` 签认；`afbfb1f` 合入二次规划 v2；`b39d9aa` 与 `ae5fe36` 依次关闭 `DV-2`/`DV-3`；`0eb423d` 升级下游 `Sanbao` 基线至 `6193a99`；`2442814` 完成 `8/8 VERIFIED-GA` 封典并打标 `v0.3.0`。

远端分支偏离审计（`main...branch`，左为 `main` 领先提交数，右为分支独有提交数）：
- `origin/develop`：**7 / 1**（平行提交，未合入 `main`）
- `origin/docs/secondary-plan-v2-worktree`：**7 / 1**（平行提交，未合入 `main`）
- `origin/docs/sage-six-type-access-standard`：**26 / 0**（已完全包含于 `main`）
- `origin/docs/sage-store-first-batch-pages`：**39 / 0**（已完全包含于 `main`）

### 0.3 全仓核心发现与评分总览

| 模块代码 | 模块名称 | 工程严谨度 | 产品价值比 | 关联 `SOUL-*` | 最核心缺陷摘要 |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **`S-M1`** | 顶层宪法与 Agent 导航底座 | B+ | A- | `SOUL-06/09/13` | `86 vs 87` 全仓 48 处命中分裂；`docs/index.html` 仍写 `130` 码 / `26` 锁；`.kiro` 滞留 D-61 |
| **`S-M2`** | 架构决策总册与治理签认台账 | B | B | `SOUL-10/13/23` | `D-86 #8` 笔误 `2026-03-31`；`raci-roster.yaml` 匿名占位符；`test-target-freeze.json` 滞后 `1.2/0.2.11`；`D-87.3` 开关名与注册表不符 |
| **`S-M3`** | 六仓 MECE 能力审计与锁步发版路线图 | B- | B+ | `SOUL-08/12/24` | 108 能力三套证据态口径打架；路线图滞留 `18 份/12 项/0.2.7`；`D-61` 草案横幅未除；`docs/ -> drafts/` 穿透 |
| **`S-M4`** | 产品 PRD 四件套、职责槽规格与离线 HTML 蓝图 | B | A- | `SOUL-04/07/26` | `sync_prd_blueprint_html.py` Python 3.9 直接运行 `SyntaxError` 且硬编码 `d8b04e2/0.2.7`；2 处损坏 MD 表格；详案 1,057 行超上限 |
| **`S-M5`** | 六类能力接入标准与跨仓工作流/平台底座 | B+ | B+ | `SOUL-07/25` | `Gate 5` 表格未转义管道符破列；`DEV-10` 16 节点全量「待实名」；`P-01a/b` 拆分未回写 `D-81` |
| **`S-M6`** | 跨端机器契约核心协议簇（Schemas & Fixtures） | A- | A | `SOUL-17/20/22/30` | `D04-05` 前 17 规则缺 `severity`；`sage-bindings-v1` 3 处 `additionalProperties: true`；`bearer` 6 处省略；夹具正例偏少 |
| **`S-M7`** | 跨端注册表、目录与机器追溯绑定簇 | C+ | B | `SOUL-16/18/19/21/27/28/29` | **`work-packages-138` 与 `D-62` 仅 9/18 重合（P0）**；`CTM` 滞留 `18` 规则；131 码缺卖家文案与 4 `ReasonCode`；6 制品缺 `schema_ref`；`taxonomy-117` 缺 117 任务 |
| **`S-M8`** | 宪法门禁套件、Pages 构建流水线与 `drafts/` 隔离 | C | B- | `SOUL-01/02/03/05/11/14/15` | **`check-evidence-sync.mjs` `2026-12-26` 误报炸弹（P0）**；**3 `.mjs` `/tmp` 软链静默 `rc=0`（P0）**；漏发 `docs/knowledge/`；CI 缺 `trace-chain` 与 `build_pages_site` |

> **关键洞察**：本仓最大风险不是「缺少规则或规范」，而是 **「重型治理门禁自身已演化出 Bug，且多份人工/半自动派生表面在每次封典时持续发生同步漂移」**。当前 `scripts/`（5,212 行）与 `drafts/`（87,916 行）的维护熵，已经显著高于单机 `v0.3.0` + 静态导出 Store V2（8 条工作流仍 `preparing`、外部写关闭）的实际产品阶段所需。

### 0.4 模块拓扑与单一真源依赖关系图

```mermaid
flowchart TD
    M1["S-M1 顶层宪法与导航底座<br/>CONSTITUTION / AGENTS / manifest"]
    M2["S-M2 决策总册与治理台账<br/>D-01..87 / UD / GAP / RACI"]
    M3["S-M3 六仓能力审计与路线图<br/>MECE-108 / Wave 1..4 / GA 核验"]
    M4["S-M4 PRD 四件套与蓝图派生<br/>Master / Modules / HTML / Parsers"]
    M5["S-M5 六类接入标准与 DEV-10<br/>E86..99 / Gate 1..5 / P-01..15"]
    M6["S-M6 核心协议簇<br/>Schemas & Fixtures & D04-05"]
    M7["S-M7 注册表/目录/追溯绑定<br/>Registries / Catalogs / CTM"]
    M8["S-M8 门禁套件/Pages/drafts<br/>8-Gate / CI / build_pages_site"]

    M1 --> M2
    M1 --> M3
    M2 --> M4
    M2 --> M5
    M2 --> M6
    M5 --> M6
    M6 --> M7
    M3 --> M7
    M4 --> M8
    M6 --> M8
    M7 --> M8
    M8 -. "反向锁死 / 误报 / 漏检" .-> M1
    M8 -. "Python 3.9 报错 / 硬编码锚点" .-> M4
```

### 0.5 `SOUL-*` 问题统计总表

| 轨道 | P0 | P1 | P2 | 小计 | 契约哈希影响 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`Soul-Track-1`** | 2 | 11 | 6 | **19** | `touches_contract_hash: false`（零 Epoch 变更） |
| **`Soul-Track-2`** | 1 | 6 | 4 | **11** | `touches_contract_hash: true`（须升 Epoch 并重签 `contracts-pin.json`） |
| **合计** | **3** | **17** | **10** | **30** | 100% 限定于 `Sage-Native-soul` 本仓内部 |

---

## 1. 专项核验：`0eb423dd..2442814d` 封典增量与「一条事实一个家」交叉审视

### 1.1 `0eb423dd..2442814d`（`8/8 VERIFIED-GA`）完整 diff 审计

`git diff --stat 0eb423dd..2442814d` 仅变更 **3 个文件（`+53 / -30` 行）**，`docs/contracts/` 保持 **0 字节改动**，锁哈希 `71f2bad9...` 原封未动：
1. `README.md`：`updated` 推至 `2026-12-23`，新增 `8 / 8 VERIFIED-GA`、三仓 `v0.3.0` 同源锚点、`Contract Epoch 1.3` 锁、双栈门禁（SQLite `22/22` 与 PG16 `22/22`）及 macOS 公证制品 SHA-256 摘要行 [Sage-Native-soul@2442814d | README.md:L98-L104]。
2. `docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md`：更新 §7.2 快照、将 §7.3 GA ①～⑧ 全部翻转为 `VERIFIED-GA（2026-12-23 封典）`，并新增 §7.4 同源锚点归档 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L272-L309]。
3. `docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md`：将 §四 GA 核验表 ①～⑧ 全部翻转为 `VERIFIED-GA（2026-12-23 封典）` 并追加核销注记 [Sage-Native-soul@2442814d | docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md:L198-L211]。

**封典提交引入的连锁副作用**：
- 在治理台账 L289 新写入了 `"② 0 oral-relayed"` 与 `"四包 0 oral-relayed"` 两个子串，连同 L270 原有的 `"YAML 0 oral-relayed 硬标准"`，使 `check-evidence-sync.mjs` 的无上下文全局正则命中数达到 **3**，直接引爆 **`2026-12-26` 定时误报阻断**（详见 `S-M8`）。
- 未联动刷新 `docs/index.html`、`docs/contracts/README.md`、`capability-trace-manifest.v1.json`、`test-target-freeze.json`、`sage-prd-native-operating-system-blueprint-stable.html` 与路线图 §3.1 兼容矩阵，导致同一仓库内出现 **2026-12-18 旧基线与 2026-12-23 GA 封典基线并存互搏**。

### 1.2 「一条事实一个家」内部矛盾速查矩阵

| 矛盾主题 | 真源 / 新口径 | 冲突 / 陈旧口径 | 实测影响 |
| :--- | :--- | :--- | :--- |
| 正式决策分母 | `decisions_max_id: 87`（86 历史主册 + `D-87` 独立文件） | 根目录、`docs/` 与 `.kiro/` 仍共 **48 处**正则命中 `D-01～D-86` / `86 项` | Agent 与读者误以为 `D-87` 尚未纳入正式体系 |
| 受锁契约与错误码计数 | `36` 份受锁契约、`131` 错误码、`24` 条 `D04-05` 规则 | `docs/index.html` 仍写 `130` 错误码 / `26` 锁；`docs/contracts/README.md` 仍写 `18 条` / `Epoch v1.2` / `14→18` | 门户首页直接输出错误机器基线 |
| `D-71` 过渡截止日 | `2027-03-21`（兼容矩阵与 Bearer Schema） | `D-86 #8`、来源记录、离线蓝图仍写 `2026-03-31` | 已过期 9 个月的历史笔误仍留在正式决策正文 |
| `108` 能力证据态 | 审计表头定义 6 级（含 `METHOD`） | 汇总行仅 5 态 `8/27/6/39/28`；`CTM` 为 `99/8/1` | 跨文档无法判断某能力真实完成度 |
| 商业开关命名 | `D-87.3` 写 `BILLING_SALES_ENABLED` 等 | 商业注册表写 `SAAS_SUBSCRIPTION_BILLING_ENABLED` | 下游实现易发生环境变量名歧义 |
| 首批 `18` 工作包集合 | `D-62`（W1=13 + W2=5） | `work-packages-138.v1.json` 仅 **9/18 重合**（W1=15 + W2=3） | 排期、依赖图与验收台账彻底错位 |

---

## 2. `S-M1` 顶层宪法与 Agent 导航底座模块

#### 模块定位、核心源码边界与成熟度评级

- **模块边界与核心文件**：
  - `CONSTITUTION.md`（46 行）：Layer 1 工程宪法总纲，定义 12 条架构不变量 `INV-01..INV-12` 与四层信息架构导航 [Sage-Native-soul@2442814d | CONSTITUTION.md:L19-L46]。
  - `docs/constitution-manifest.json`（33 行）：全仓唯一机读动态基线清单，承载 `contract_epoch`、`decisions_master_count`、`decisions_max_id`、`standalone_decisions`、`glossary_count`、`pinned_contracts_count`、`error_codes_count` 等核心计数器 [Sage-Native-soul@2442814d | docs/constitution-manifest.json:L1-L33]。
  - `AGENTS.md`（52 行）：面向 AI Agent 的导航入口与正式四件套索引 [Sage-Native-soul@2442814d | AGENTS.md:L17-L42]。
  - `README.md`（141 行）：仓库首页门面、核心统计表与 GA 封典锚点 [Sage-Native-soul@2442814d | README.md:L88-L106]。
  - `CONTEXT.md`（260 行）：106 项标准经营术语字典及双七维门禁消歧定义。
  - `docs/index.html`（407 行）：GitHub Pages 静态门户首页与指标卡片 [Sage-Native-soul@2442814d | docs/index.html:L195-L305]。
  - `.kiro/plan/task_plan.md`（31 行）、`.kiro/plan/findings.md`（140 行）、`.kiro/plan/progress.md`（150 行）、`.kiro/steering/planning-context.md`（15 行）：历史研究过程计划与 AI 引导上下文。
- **成熟度评级**：**工程严谨度 `B+` / 产品价值比 `A-`**。四层宪法分层清晰、`CONSTITUTION.md` 仅 46 行极其凝练、双七维门禁消歧精准；主要短板在于**门户静态副本（`docs/index.html`）未由 `constitution-manifest.json` 自动渲染**，且 `86 vs 87` 被门禁硬编码锁死。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **「单一事实源」清单结构矛盾（`86` vs `87`）**：
   - `docs/constitution-manifest.json` 同时写入 `decisions_master_count: 86` 与 `decisions_max_id: 87`，并将 `D-87` 单列于 `standalone_decisions`（状态仍停留在 `"adopted_wave0"`，且 `active_wave` 仍标为 `"R-Wave-2"`，未与 GA 封典同步说明）[Sage-Native-soul@2442814d | docs/constitution-manifest.json:L4-L14]。
   - 在根目录与 `docs/`、`.kiro/` 范围实测正则 `D-01[～~-]D-86|86\s*[项条个]` 共检出 **48 处命中**。典型正式入口仍只写 `86 项（D-01～D-86）` 而未并列标注 `D-87`：`README.md` [Sage-Native-soul@2442814d | README.md:L89-L90]、`AGENTS.md` [Sage-Native-soul@2442814d | AGENTS.md:L35-L36]、`docs/index.html` [Sage-Native-soul@2442814d | docs/index.html:L203-L204]。
   - **代码级根因**：`scripts/soul_gate_checks.py` 的 `GATE_3` 将 `("decisions", 86)` 与硬字符串 `"D-01～D-86"` / `"86 项"` 设为必需 token [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L246-L282]，反向阻塞了各入口诚实统一为 `D-01～D-87（86 历史主册 + 1 独立总裁决）`。
2. **`docs/index.html` 门户静态指标与真实机器清单脱节**：
   - `docs/index.html` L230 与 L288 两次硬编码 **`130 全域错误码`**，但 `docs/constitution-manifest.json` L31 与 `sage-error-codes-v1.json` 实测均为 **`131`** [Sage-Native-soul@2442814d | docs/index.html:L230-L230]、[Sage-Native-soul@2442814d | docs/index.html:L288-L288]、[Sage-Native-soul@2442814d | docs/constitution-manifest.json:L31-L31]。
   - `docs/index.html` L292 卡片链接文本写为 **`contracts-pin.json（26 锁）`**，与同一段落 L287 标题 `36 份 SHA-256 锁` 发生同屏自相矛盾 [Sage-Native-soul@2442814d | docs/index.html:L287-L292]。
   - L197 与 L203–L205 对 `D-87` 表述也不一致：L197 提及 `D-01～D-86 决策总册 ＋ D-87 统一裁决`，但 L203 指标卡仍只写 `86 项正式决策（D-01～D-86）`。
3. **双七维门禁与诚实证据边界落实核验（正向）**：
   - `CONSTITUTION.md` `INV-06` 严格切分 `GATE-ADM-7D`（供给准入七维门禁）与 `GATE-RUN-7D`（桌面运行就绪七维门禁），禁止坍缩为单一布尔位 [Sage-Native-soul@2442814d | CONSTITUTION.md:L28-L28]。
   - `CONSTITUTION.md` §二 明确规定「文档/契约 ≠ 运行证据」且准确区分 SaaS 套餐开售与 Store 8 条工作流维持 `preparing` / 外部写 `WR-L2..L4` 关闭 [Sage-Native-soul@2442814d | CONSTITUTION.md:L38-L41]，这一诚实口径在 `README.md` 与 `AGENTS.md` 均得到一致守卫 [Sage-Native-soul@2442814d | AGENTS.md:L52-L52]。
4. **`.kiro/` 历史计划文件陈旧且仍挂 `status: stable`**：
   - `.kiro/plan/task_plan.md` frontmatter 标记 `status: stable`、`updated: 2026-12-15`，内容仅覆盖至第 13 步（`D-61` 六仓方案）[Sage-Native-soul@2442814d | .kiro/plan/task_plan.md:L6-L29]，完全不包含 `D-62..D-87`、`Epoch 1.3` 与 `v0.3.0 GA`。若被 AI IDE 自动加载为当前规划上下文，会导致严重幻觉回退。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **卖家心智与系统边界清晰度高**：`AGENTS.md` 与 `CONSTITUTION.md` 开宗明义地界定 Sage 是「跨境品牌 Native AgenticOS」而非聊天式助手或单点插件，并将「经营事项（结果复核权威）」与「工单交付（验收通过 ≠ 经营达标）」物理分离（`INV-01/INV-02`），直击跨境卖家「AI 写了一堆文案但不知道转化率有没有涨」的核心痛点。
2. **「一条事实一个家」在人类可读入口层已出现破窗效应**：虽然 `constitution-manifest.json` 旨在消除多头维护，但 `README.md`、`AGENTS.md`、`docs/index.html` 仍各自手写一份「86 项 / 106 项 / 36 份 / 130 码 / 26 锁」徽章文本。对外部评审者或新入职 Agent 而言，首页一屏之内同时出现 `36 份` 与 `26 锁` 会显著削弱整座宪法库的公信力。
3. **演进取舍建议**：将 `docs/index.html` 指标卡改为构建期从 `docs/constitution-manifest.json` 注入模板变量，并把 `README.md` / `AGENTS.md` 的历史决策总数统一改为「`86` 历史归档 + `1` 现行总裁决 = `87`（`D-01～D-87`）」；将 `.kiro/plan/*` 明确降级为 `status: archived` 或移出 AI 默认 steering 路径。

#### 模块关联问题锚点索引

- **`SOUL-06`**（`P1`, Track-1）：消除 `86 vs 87` 决策分母脑裂与 `GATE_3` 硬编码反向锁定。
- **`SOUL-09`**（`P1`, Track-1）：修正 `docs/index.html` 中 `130 全域错误码`→`131` 与 `26 锁`→`36 锁`。
- **`SOUL-13`**（`P2`, Track-1）：归档陈旧的 `.kiro/plan/task_plan.md`（标为 `archived` 并标注截止 `D-61`）。

---

## 3. `S-M2` 架构决策总册与治理签认台账模块

#### 模块定位、核心源码边界与成熟度评级

- **模块边界与核心文件**：
  - `docs/architecture/sage-decisions-native-agenticos-stable.md`（3,212 行，约 505 KB）：冻结归档的历史决策总册（`D-01..D-86`，含 `E86..E99`、案例、原位勘误与来源索引）。
  - `docs/decisions/INDEX.md`（24 行）：轻量决策导航（`< 100` 行），覆盖 `D-01..D-87` [Sage-Native-soul@2442814d | docs/decisions/INDEX.md:L13-L24]。
  - `docs/decisions/D-87-constitution-unification.md`（40 行）：独立增量总裁决文件（`D-87.1..D-87.8`）[Sage-Native-soul@2442814d | docs/decisions/D-87-constitution-unification.md:L21-L40]。
  - `docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md`（311 行）：`UD-01..30`、`GAP-01..20`、`D-67` 补签、`SRC-015` 净室、`UD-29` 商业冻结与 GA 封典增补快照 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L200-L311]。
  - `docs/governance/raci-roster.yaml`（70 行）：三仓 RACI 与三权分离实名名册 [Sage-Native-soul@2442814d | docs/governance/raci-roster.yaml:L1-L70]。
  - `docs/governance/test-target-freeze.json`（50 行）：`D-76` 被测物与合成环境冻结清单 [Sage-Native-soul@2442814d | docs/governance/test-target-freeze.json:L1-L50]。
  - `docs/governance/dr-01-17-template.md`（35 行）、`sage-acceptance-store-access-matrix-stable.md`（310 行）、`sage-acceptance-store-test-targets-stable.md`（192 行）、`sage-plan-dual-product-development-stable.md`（421 行）。
- **成熟度评级**：**工程严谨度 `B` / 产品价值比 `B`**。`D-87`「一裁决一文件」架构转向非常正确，`UD-29` 商业参数与诚实边界极其扎实；但存在 **匿名占位符导致的伪三权分离校验**、**`D-86 #8` 过期日期笔误**、**`test-target-freeze.json` 跨版本滞后** 与 **开关命名失配**。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **`D-86 #8` 与 `D-71` 残留过期日期笔误 `2026-03-31`**：
   - `docs/architecture/sage-decisions-native-agenticos-stable.md` L2442（`D-86 #8` 桌面 scope 过渡）与 L2912（来源记录）均写入 **`2026-03-31`** [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2442-L2442]、[Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2912-L2912]。
   - 而机器契约已锁定为 **`2027-03-21`** [Sage-Native-soul@2442814d | docs/contracts/registries/sage-compatibility-matrix-v1.json:L32-L32]、[Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L423-L423]。该笔误还经派生链污染了离线蓝图 `prd-data`（L1434）。
2. **`raci-roster.yaml` 匿名占位符导致 `owners ∩ verifiers == ∅` 空洞通过**：
   - `repo_dris.sage_store.dri_id` 仍为占位符 **`person:store-backend-lead`**（`display_name`: `"Store 平台接口主责（待实名登记，严禁与独立验收人同人）"`）[Sage-Native-soul@2442814d | docs/governance/raci-roster.yaml:L31-L32]。
   - `repo_dris.soul.dri_id` 也是角色泛称 **`person:founder-soul-maintainer`** [Sage-Native-soul@2442814d | docs/governance/raci-roster.yaml:L21-L22]，导致 `check-governance-ledger.py` 输出的 `3 owners ∩ 1 verifiers = 0` 实际上是在用字符串比较「占位符 vs 真人 `li-liang`」，**无法从工程上防止同一自然人兼任两职**。
   - 同时 3 个 `/internal/store-official/` `is_staff` 槽位的 `prod_staff_account_status` 全部仍为 `"pending_wave2_provisioning"` [Sage-Native-soul@2442814d | docs/governance/raci-roster.yaml:L62-L70]。
3. **`test-target-freeze.json` 多字段停留在 `2026-12-21` 旧版本**：
   - `"contract_epoch": "1.2"`（现为 `1.3`）、`sanbao.product_version: "0.2.11"`（现已 `0.3.0`）、`sanbao.baseline_commit: "d0b2e40ab"`（现已 `d634ccfde`）、`sage_store.baseline_commit: "cc86a07"`（现已 `cc8346642`），且 `dr_01_17_filled: false`、`first_8_scenarios_executed: false` [Sage-Native-soul@2442814d | docs/governance/test-target-freeze.json:L11-L48]。
4. **`D-87.3` 与商业注册表的生产开关命名失配**：
   - `D-87.3` 正文定义生产商业开关名为 `BILLING_SALES_ENABLED` / `BILLING_CREDITS_PURCHASE_ENABLED` [Sage-Native-soul@2442814d | docs/decisions/D-87-constitution-unification.md:L27-L27]。
   - 但机器真源 `sage-commercial-catalog-purchase-2026-12.v1.json` 的 `decoupled_switches` 使用 **`SAAS_SUBSCRIPTION_BILLING_ENABLED`**、`STORE_SUPPLY_ACTIVATION_ENABLED`、`STORE_WORKFLOW_LIVE_CHARGE_ENABLED`、`EXTERNAL_PLATFORM_WRITE_L2_L4_ENABLED`、`SELF_SERVICE_REFUND_ENABLED`——既改了名，又合并了两个 SaaS 开关，易引发下游环境变量错配。
5. **`D-87.4` 勘误完成度与历史签认边界残留**：
   - `D-87.4` 已正确记录 `scope-validator.ts` 勘误以消除 `DV-1` 偏差 [Sage-Native-soul@2442814d | docs/decisions/D-87-constitution-unification.md:L28-L28]，但其 L40 仍保留「不代表 `D-67` 4 包已完成独立书面签认」表述 [Sage-Native-soul@2442814d | docs/decisions/D-87-constitution-unification.md:L40-L40]，需注明该句为 `2026-12-21` 裁决时点快照（以治理台账 §7.3 最新态为准）。
6. **治理台账 §7.1–§7.3 存在超长单元格与 `0 oral-relayed` 字符串副作用**：
   - `sage-governance-ud-gap-signoff-ledger-stable.md` L264 单行长达数千字符，混杂历史 `21/22`、本机 flaky 调查、ADR-005 射程差距等三层信息；L270 与 L289 的 `"0 oral-relayed"` 描述性字面量直接触发 `check-evidence-sync.mjs` 正则误报（共 3 处命中）[Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L264-L290]。
   - 另核实 L270 提及下游 `WP-D01-06.md` YAML 头缺 `signoff_mode: verified-written`，而 L289 GA ② 封典时仍引用「YAML 头边界按 §7.1 原注保留」——本仓自身应明确定义「正文签认」与「YAML 头机器签认」的接受边界，避免规则自相宽松。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **商业定价与退款边界建模成熟度高**：`UD-29 / purchase-2026-12`（`§6.1–§6.3`）把「内部汇率 `7.30`、可变成本红线 `<= ¥0.025/Credit`、本地确定性核算 `0 Credit`、不自动续费 `renewal: "none"`、次日零点顺延 `next-midnight-v1`、24h 零消耗全额退、首批前台自助退款 `False`」全部一次性讲透，且物理隔离「SaaS 套餐开售」与「未评审工作流维持 `preparing`」——这是极罕见的高诚信商业化设计。
2. **治理台账的「只追加快照」模式正在透支可读性**：`sage-decisions` 单体文件达 **3,212 行（505 KB）**，治理台账则在顶部、§五、§七.1、§七.2、§七.3、§七.4 连续叠加 4 个不同日期的「增补快照」，每次都写「不改历史采样行，最新见下」。对审计员和研发团队而言，判断「当前究竟哪个值是生效值」的认知负荷极高。
3. **演进取舍建议**：严格贯彻 `D-87` 开启的「一裁决一文件」模式，将历史 `D-01..D-86` 视为彻底只读冷归档（仅在原位勘误处加单行重定向），在治理台账顶部增加一张极简「当前生效态仪表盘表」，历史快照统一下沉至附录；并在 `raci-roster.yaml` 强制实名登记（禁止 `*-lead` / `*-maintainer` 泛称参与 disjoint 门禁运算）。

#### 模块关联问题锚点索引

- **`SOUL-10`**（`P1`, Track-1）：原位勘误 `D-86 #8`（L2442）与来源记录（L2912）`2026-03-31` → `2027-03-21`。
- **`SOUL-13`**（`P2`, Track-1）：刷新 `test-target-freeze.json` 至 `Epoch 1.3` / `v0.3.0`，收口 `raci-roster.yaml` 占位符说明与 `D-87.md:L40` 时点注解。
- **`SOUL-23`**（`P1`, Track-1）：统一 `D-87.3` 开关命名（`BILLING_SALES_ENABLED` 等）与商业注册表 `decoupled_switches`（`SAAS_SUBSCRIPTION_BILLING_ENABLED` 等）的权威映射。

---

## 4. `S-M3` 六仓 MECE 能力审计与锁步发版路线图模块

#### 模块定位、核心源码边界与成熟度评级

- **模块边界与核心文件**：
  - `docs/architecture/sage-audit-six-repo-mece-capabilities-stable.md`（383 行）：六仓 10 大域 / 36 子模块 / 108 项原子能力抽取、8 项跨仓冲突裁决与 `M0→M4` 净室晋级阶梯 [Sage-Native-soul@2442814d | docs/architecture/sage-audit-six-repo-mece-capabilities-stable.md:L29-L38]。
  - `docs/specs/sage-six-repo-capability-mapping-stable.md`（168 行）：`paper_to_skills`（`P`）108 项能力供给映射明细表 [Sage-Native-soul@2442814d | docs/specs/sage-six-repo-capability-mapping-stable.md:L1-L60]。
  - `docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md`（211 行）：Wave 1～4 路线图、三仓锁步发版列车 SOP、R1–R4 回滚矩阵、兼容矩阵与 GA 8 项核验表 [Sage-Native-soul@2442814d | docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md:L26-L211]。
  - `docs/integration/sage-repo-contribution-pointer-stable.md`（160 行）：114 卡外源候选池分层指针。
- **成熟度评级**：**工程严谨度 `B-` / 产品价值比 `B+`**。Wave 1–4 风险分层、R1–R4 回滚 RTO 目标与五项商业解封铁律设计出色；但**证据态口径严重分裂、路线图正文大量滞留 `Epoch v1.1` / `18 份` / `0.2.7`、且存在 `docs/ -> drafts/` 多路径隔离穿透**。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **108 项能力证据态出现「三套分类法互搏」**：
   - `sage-audit-six-repo-mece-capabilities-stable.md` §1.1 定义了 **6 级**证据状态（`IMPL-GATE / IMPL-PART / SPEC-ONLY / DESIGN / METHOD / GAP`）[Sage-Native-soul@2442814d | docs/architecture/sage-audit-six-repo-mece-capabilities-stable.md:L29-L38]。
   - 同文 L323 与 `README.md` L96 汇总实际只列出 **5 态**（`IMPL-GATE 8 / IMPL-PART 27 / SPEC-ONLY 6 / DESIGN 39 / GAP 28`，无 `METHOD` 项计数说明）[Sage-Native-soul@2442814d | docs/architecture/sage-audit-six-repo-mece-capabilities-stable.md:L323-L323]、[Sage-Native-soul@2442814d | README.md:L96-L96]。
   - 而机器真源 `capability-trace-manifest.v1.json`（`CTM`）里 108 项的 `evidence_status` 实测分布为 **`SPEC-ONLY: 99 / IMPL-PART: 8 / GAP: 1`**（`trace_status` 为 **`gap: 97 / partial: 8 / planned_wave4: 3`**）[Sage-Native-soul@2442814d | docs/contracts/bindings/capability-trace-manifest.v1.json:L48-L70]。两套统计在文档里毫无维度映射解释（一个是六仓历史供给盘点态，一个是双产品仓五段机器追溯态）。
2. **路线图内部自相矛盾（同文前后版本差两个 Epoch）**：
   - `sage-roadmap-release-train-and-compatibility-stable.md` 顶部链接写「`跨端机器契约与 SHA-256 锁（18 份）`」[Sage-Native-soul@2442814d | docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md:L18-L18]。
   - 正文 L44、L50、L62、L140 仍沿用 **`18 份`** 与「官网下载页仍为 **`0.2.7`**」；§3.1 兼容矩阵 L173 将 **`Epoch v1.1（18 份）`** 标为「现行权威基线」，并写 `D04-05 18 规则`、`87 拒绝码`、`12 项可挂载白名单` [Sage-Native-soul@2442814d | docs/architecture/sage-roadmap-release-train-and-compatibility-stable.md:L171-L173]。
   - 然而同文 §四 GA 核验表 ①/③/⑦（L198、L200、L204）已封典 **`Epoch 1.3 / 36 份 / 24 条规则 / 官网 0.3.0`**，兼容矩阵现有 **`14` 项接口** [Sage-Native-soul@2442814d | docs/contracts/registries/sage-compatibility-matrix-v1.json:L12-L27]，同一份纲领文档发生自我推翻。
3. **正式层文件仍挂「草案（不是正式决策）」横幅**：
   - `docs/specs/sage-six-repo-capability-mapping-stable.md` frontmatter 为 `status: stable`，但标题与正文 L13–L16 仍写「**草案（拟议 D-61），不是正式决策**」[Sage-Native-soul@2442814d | docs/specs/sage-six-repo-capability-mapping-stable.md:L1-L16]，直接误导外部评审与 AI Agent 对 `D-61` 法律效力的判断。
4. **`docs/ → drafts/` 物理隔离穿透（三类绕过方式实测）**：
   - `check-draft-isolation.mjs` 仅扫描相对 Markdown/HTML 链接并豁免 `sage-repo-contribution-pointer-stable.md`（L19–L21），实测仍存在三类泄漏：
     - **豁免文件相对路径泄漏**：`docs/integration/sage-repo-contribution-pointer-stable.md` L46 与 L160（脚本打印 3 处 legacy ref NOTE）[Sage-Native-soul@2442814d | docs/integration/sage-repo-contribution-pointer-stable.md:L46-L46]、[Sage-Native-soul@2442814d | docs/integration/sage-repo-contribution-pointer-stable.md:L160-L160]。
     - **GitHub 绝对 URL `blob/main/drafts/` 泄漏**（完全绕过 `DRAFT_LINK_RE`）：`docs/architecture/sage-decisions-native-agenticos-stable.md` L558–L562、L1904、L2079–L2087；`docs/governance/sage-acceptance-store-access-matrix-stable.md` L18、L264–L273 [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L558-L562]、[Sage-Native-soul@2442814d | docs/governance/sage-acceptance-store-access-matrix-stable.md:L18-L18]。
     - **反引号内纯文本路径泄漏**（被 `scanText.replace(/`[^`\n]+`/g, '')` 预先抹除）：`docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md` L140–L143、`docs/specs/duty-slot-baseline-part-4.md` L211、`docs/contracts/bindings/capability-binding.v2.json` L7、`docs/contracts/sage-desktop-bearer-v1.schema.json` L14 [Sage-Native-soul@2442814d | docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md:L140-L143]、[Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L14-L14]。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **锁步发版与兼容矩阵极具工程含金量**：`§2.1` 四步发版 SOP（宪法重锁 → 双仓 Pin → `DB Expand-Only → app → web` → 公证 DMG + `latest-mac.json` 原子切流）与 `§2.2` R1–R4 回滚矩阵（`<=5/10/15/30 min` RTO）是三仓协同的定海神针，尤其是明确禁止「旧版客户端打开高版本本地事件账本」，有效保护了卖家的历史经营数据资产。
2. **「108 项大而全矩阵」与当前首链交付重心的错配**：当前 `v0.3.0` 仍处 Wave 1→2 衔接期，Store 8 条工作流尚未点亮。把 `108` 项六仓历史盘点与 `97/108 gap` 的五段追溯同时塞进「宪法阻断语义」，既让人误以为系统进度只有 `8/108`，又制造了持续的口径对齐税。
3. **演进取舍建议**：将「六仓供给盘点态（6 级）」与「双产品仓实现追溯态（五段）」明确拆为两个正交列名（如 `legacy_supply_evidence` vs `tri_repo_trace_status`），并在路线图中把 `§1.1` / `§3.1` 刷新到真实 `Epoch 1.3 / v0.3.0` 基线。

#### 模块关联问题锚点索引

- **`SOUL-08`**（`P1`, Track-1）：刷新 `docs/contracts/README.md` 与 `sage-roadmap-release-train-and-compatibility-stable.md` 中的陈旧版本/计数（`18 份` / `18 规则` / `12 项` / `0.2.7`）。
- **`SOUL-12`**（`P2`, Track-1）：收敛 `docs/ -> drafts/` 相对、绝对 URL 与纯文本穿透引用。
- **`SOUL-13`**（`P2`, Track-1）：移除 `sage-six-repo-capability-mapping-stable.md` 的「草案 / 不是正式决策」横幅。
- **`SOUL-24`**（`P1`, Track-1）：为 108 项能力的「六级定义 / 五态汇总 / CTM 三态」建立正式维度消歧对照表。

---

## 5. `S-M4` 产品 PRD 四件套、职责槽规格与离线 HTML 蓝图派生模块

#### 模块定位、核心源码边界与成熟度评级

- **模块边界与核心文件**：
  - `docs/product/sage-prd-native-operating-system-master-stable.md`（291 行）：PRD 总纲（12 不变量、25 实体、9 态事项 + 8 阶段工单、7 大重放门禁）。
  - `docs/product/sage-prd-modules-and-nodes-spec-stable.md`（**1,057 行**）：`M01..M13`、`SVC-01..08`、53 席专家、16 职责槽、9 MGT P0 补证槽与 117 项 `W-*` 详案。
  - `docs/product/sage-prd-native-operating-system-blueprint-stable.html`（3,059 行 / **3.82 MB**）：自包含零外链离线交互蓝图。
  - `docs/specs/sage-duty-slot-baseline-stable.md`（20 行）＋ 4 个分卷 `docs/specs/duty-slot-baseline-part-{1..4}.md`（702 / 716 / 716 / 213 行，合计 **2,367 行**）。
  - `docs/specs/nfr-slo-compliance-v1.md`（75 行）：NFR / SLO / RPO / RTO / `6×4` 知识模型规范 [Sage-Native-soul@2442814d | docs/specs/nfr-slo-compliance-v1.md:L1-L30]。
  - `docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md`（153 行）：外源池 Top-N 条件包与净室打样顺序 [Sage-Native-soul@2442814d | docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md:L88-L153]。
  - `scripts/sync_prd_blueprint_html.py`（437 行）与 `scripts/prd_blueprint_parsers.py`（312 行）：蓝图 HTML 自动派生脚本。
- **成熟度评级**：**工程严谨度 `B` / 产品价值比 `A-`**。PRD 总纲与 `NFR/SLO` 规范质量极高，蓝图支持离线全局搜索；但**派生脚本在 macOS 系统 Python 3.9.6 下直接崩溃且硬编码 `d8b04e2 / 5e46681c / 0.2.7`**，且存在 **GFM 表格破损**与 **单文件超 850 行规范**。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **`scripts/sync_prd_blueprint_html.py` 在系统 Python 3.9.6 下直接运行 `SyntaxError`（实测 `rc=1`）**：
   - 脚本顶部缺失 PEP 263 `# -*- coding: utf-8 -*-` 编码声明；实测 `python3 scripts/sync_prd_blueprint_html.py --help`（macOS 系统 Python 3.9.6）直接抛出 **`SyntaxError: Non-UTF-8 code starting with '\xe7' in file .../sync_prd_blueprint_html.py on line 107, but no encoding declared`**（`rc=1`）。（注：作为模块 `import` 或 `py_compile` 可通过 `rc=0`，但作为 CLI 入口直接触发解析失败，暴露了脚本跨 Python 小版本的脆弱性。）
2. **蓝图派生脚本硬编码旧仓库锚点与旧版本号（污染源头）**：
   - `sync_prd_blueprint_html.py` L101–L106、L225–L230、L253 硬编码了 **`Sanbao@d8b04e2`**、**`Sage-2.0@5e46681c / abc5ce6`**、**`0.2.7`** [Sage-Native-soul@2442814d | scripts/sync_prd_blueprint_html.py:L101-L106]、[Sage-Native-soul@2442814d | scripts/sync_prd_blueprint_html.py:L225-L231]、[Sage-Native-soul@2442814d | scripts/sync_prd_blueprint_html.py:L253-L253]，且 L198 硬编码 `"v1.1-stable (D-01～D-86 · 106术语 · {c_count}契约锁)"` [Sage-Native-soul@2442814d | scripts/sync_prd_blueprint_html.py:L198-L198]。
   - 这直接导致生成的 `blueprint-stable.html`（3,059 行 / 3.82 MB）内实测残留：**`0.2.7` × 3 处**、**`d8b04e2` × 6 处**、**`5e46681c` × 3 处**、**`2026-03-31` × 1 处**、**`18 份` × 1 处**、**`D-01～D-86` × 12 处**。
3. **损坏的 Markdown 表格（`GATE_7` 未拦截）**：
   - `docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md` 表头 L92 为 **4 列**（`包 | 状态 | 资产 | 硬前置门`），但分隔行 L93 仅为 **3 列**（`|---|---|---|`），在标准 GFM 渲染器中**整张 Top-N 条件包表无法成表** [Sage-Native-soul@2442814d | docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md:L92-L95]。
4. **单文件行数上限豁免盲区**：
   - `docs/product/sage-prd-modules-and-nodes-spec-stable.md` 实际达 **`1,057` 行**，超出全仓 `< 850` 行 Kander 上限 **207 行**，但因未列入 `soul_gate_checks.py` 的 `STAGE_2_TO_5_LINE_CAP_TARGETS` 而长期免检 [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L37-L68]。
5. **非功能基线 `nfr-slo-compliance-v1.md` 指标清晰（正向）**：
   - 明确了桌面端主入口 `<= 1,460` 行、`desktop-bundle.js <= 3.60 MB`、30s 冷启动零遥测外连、本地核算器 P99 `<= 50 ms`、Bearer 秒级吊销 `<= 1 s`、日终对账误差 `0` 分 [Sage-Native-soul@2442814d | docs/specs/nfr-slo-compliance-v1.md:L19-L29]。唯一不足是「来源说明」和 `docs/knowledge/` 未在 Pages 中上线发布（见 `S-M8`）。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **领域建模深度极佳**：25 个核心实体（含 `D-60` 增补的 `DutySlot / CapabilityCandidate / CompetencyEvidence`）、13 壳层模块与 8 后台服务、`6×4` 正交知识模型与 `duty-slot-baseline` 4 分卷构成了一套完整可落地的企业级跨境操作系统蓝图。
2. **「3.82 MB 单体离线 HTML 蓝图」的投入产出比正在下降**：内嵌巨型 `<script id="prd-data">` JSON（单行 L1434）虽然实现了双击离线查看，但导致每次决策小改都产生巨量 git diff、手工维护 `sync_prd_blueprint_html.py` 内的散文常量极易腐烂（当前仍停留在 `0.2.7` 与 `2026-03-31`），且无法被 GitHub 代码审阅工具正常 review。
3. **演进取舍建议**：① 短期修复 PEP 263 与旧锚点硬编码，从 `constitution-manifest.json` 动态注入版本号与基线；② 长期将蓝图拆分为「轻量 HTML 外壳 + 同源 `prd-data.json` 外置数据文件」（仍保持零 CDN），并把 `sage-prd-modules-and-nodes-spec-stable.md` 按 `duty-slot-baseline` 模式分卷控制在 `< 850` 行。

#### 模块关联问题锚点索引

- **`SOUL-04`**（`P1`, Track-1）：修复 `sync_prd_blueprint_html.py` UTF-8 编码声明并消除 `d8b04e2` / `5e46681c` / `0.2.7` 硬编码后重生成蓝图。
- **`SOUL-07`**（`P1`, Track-1）：修复 `sage-ecosystem-secondary-plan-v2-stable.md:L93` 缺失第 4 列分隔符 `|---|`。
- **`SOUL-26`**（`P2`, Track-1）：评估拆分 `sage-prd-modules-and-nodes-spec-stable.md`（1,057 行）并纳入 `GATE_7` 行数检查范围。

---

## 6. `S-M5` 六类能力接入标准与跨仓工作流/平台底座模块

#### 模块定位、核心源码边界与成熟度评级

- **模块边界与核心文件**：
  - `docs/api/sage-standard-six-type-access-and-acceptance-stable.md`（215 行）：`D-12 E86..E99` 六类资产接入标准、`/internal/store-official/` 三权五门准入硬门、六动作不可合一退出矩阵与 `#WO-*` 依赖锁 [Sage-Native-soul@2442814d | docs/api/sage-standard-six-type-access-and-acceptance-stable.md:L166-L208]。
  - `docs/workflows/cross-repo-dev-stable.md`（77 行）：三仓跨仓联调规程。
  - `docs/workflows/sage-data-migration-backfill-standard-stable.md`（73 行）：Expand-Only 零停机迁移与回填规范。
  - `docs/workflows/sage-dev-10-platform-ledger-stable.md`（38 行）：`DEV-10` 平台运营与合规底座 `P-01a/b..P-15`（16 节点）台账 [Sage-Native-soul@2442814d | docs/workflows/sage-dev-10-platform-ledger-stable.md:L1-L38]。
- **成熟度评级**：**工程严谨度 `B+` / 产品价值比 `B+`**。规范内容扎实、边界锐利，几乎无废话；扣分项为 `Gate 5` 表格管道符破列、`DEV-10` 全员「待实名」及 `P-01a/b` 未反注 `D-81`。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **`Gate 5` 表格单元格未转义管道符导致 GFM 错列**：
   - `docs/api/sage-standard-six-type-access-and-acceptance-stable.md` 表头 L171 为 **3 列**（`硬门序号 | 硬门名称 | 强制拦截判据`），但 L177 行内代码写入 `` `approved | conditional | rejected` ``，按 GFM 规范被原始 `|` 拆分为 **5 列**，导致表格渲染错位 [Sage-Native-soul@2442814d | docs/api/sage-standard-six-type-access-and-acceptance-stable.md:L171-L177]。
2. **六动作退出矩阵与 `#WO-*` 跨工单保护锁设计严密（正向）**：
   - L184–L191 明确将 `disable_capability`、`unbind_assignment`、`revoke_authorization`、`uninstall_local_package`、`release_entitlement`、`archive_or_purge_data` 物理拆为 6 个独立动作，且强调「撤权即时生效（零宽限期）」、「卸载必须校验 `#WO-*` 引用计数锁」、「严禁默认级联删除事件账本」[Sage-Native-soul@2442814d | docs/api/sage-standard-six-type-access-and-acceptance-stable.md:L184-L191]。
3. **`DEV-10` 台账 `16` 节点责任人仍全量「待实名」，且与 `D-81`「15 包」口径缺回注**：
   - `docs/workflows/sage-dev-10-platform-ledger-stable.md` 已按 `D-87.3` 将 `P-01` 拆解为 `P-01a` 与 `P-01b`（共 16 个 DAG 节点、25 条依赖边、0 环，`check-governance-ledger.py` 验证 PASS），但 `P-05/06/08/09/12` 等责任人仍为「主责（待实名）」，状态全部为 `planned` [Sage-Native-soul@2442814d | docs/workflows/sage-dev-10-platform-ledger-stable.md:L26-L36]。
   - 而 `D-81` 决策正文 L2317 仍写「15 个平台包（P-01～P-15）」且未附原位注释说明 `D-87.3` 拆分导致机器 DAG 为 16 节点 [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2317-L2317]。
4. **`sage-standard-six-type-access-and-acceptance-stable.md` 正文引用与现实进展存在小幅时间差**：
   - L15 顶部说明已对齐 `D-12 E86..E99`，但引用 `D-01～D-86` 未并列 `D-87` [Sage-Native-soul@2442814d | docs/api/sage-standard-six-type-access-and-acceptance-stable.md:L15-L15]；L174 描述 `D04-05` 正则扫描未指明 `v1.2` 的 24 条规则及 `hard_block / ui_warning` 分级。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **直接护航卖家最敏感的安全与数据资产焦虑**：将「退订 / 停用 / 解绑 / 撤权 / 卸载 / 删数据」拆为六个不可合一按钮，并绑定 `D-69` 账户发现 vs `X-Billing-Account` 显式上下文头，从产品设计层面根绝了跨境企业最怕的「离职员工解绑工具把公司历史数据一并清库」事故。
2. **「准入五门 + 6 组交接材料 + 四方签认」在早期供给冷启动期偏重**：目前 Store 8 条工作流仍维持 `preparing`，建议明确区分「官方团队内部首批试点的精简通道（保留净室 + 脱敏 + 确定性核算 3 门底线）」与「Wave 4 外部第三方开发者开放后的全量 5 门」，避免自己把自己锁死在 `preparing` 状态。

#### 模块关联问题锚点索引

- **`SOUL-07`**（`P1`, Track-1）：修复 `sage-standard-six-type-access-and-acceptance-stable.md:L177` 表格单元格未转义管道符。
- **`SOUL-25`**（`P2`, Track-1）：在 `D-81` 与 `DEV-10` 台账间补充 `P-01a/b`（15→16 节点）回注，并在排期推进前明确 `DEV-10` 责任人实名登记节点。

---

## 7. `S-M6` 跨端机器契约核心协议簇（Schemas & Fixtures）

#### 模块定位、核心源码边界与成熟度评级

- **模块边界与核心文件**：
  - `docs/contracts/contracts-pin.json`：36 份受锁制品清单（`Epoch 1.3`，清单自身 SHA-256 = `71f2bad97411e2b581f97076f45f273c3c78aa4d4b71697354975ad5d8a85567`）。
  - 线协议核心 Schema：`sage-desktop-bearer-v1.schema.json`（784 行）、`sage-access-plan-v1.schema.json`（332 行）、`sage-access-receipt-v1.schema.json`（190 行）、`sage-matter-event-replay-v1.schema.json`（527 行）、`sage-deterministic-calculators-v1.schema.json`（302 行）、`sage-store-registration-access-v1.{schema,examples,validation}.json`。
  - 规则集与附属 Schema：`sage-d04-05-seller-sanitization-v1.{json,schema.json}`（241 / 83 行）、`docs/contracts/schemas/{capability-trace-manifest,sage-acceptance-ledger,sage-bindings,sage-governance-signoff,sage-identity-provisioning,sage-operating-scope}-v1.schema.json`、`desktop-identity-provisioning-v1.md`（125 行，唯一 `kind: "prose"` 受锁文件）。
  - 夹具矩阵：`docs/contracts/fixtures/{access-plan,access-receipt,desktop-bearer,deterministic-calculators,identity-provisioning,matter-event-replay}/contract.fixtures.json`（6 份 + `registration-access.examples.json` 共 7 份 `fixture`）。
- **成熟度评级**：**工程严谨度 `A-` / 产品价值比 `A`**。这是全仓最具工程价值、最应该永久保留并强锁的核心资产层；`36/36` SHA-256 实算零误差、双层状态机/回放夹具/四大确定性核算器设计极佳。缺陷集中在 **`additionalProperties` 宽严不一**、**`D04-05` 前 17 规则缺 `severity`** 与 **正例夹具覆盖偏少**。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **`contracts-pin.json` 完整性实测（正向）**：
   - 脚本重算全部 36 个条目（`schema: 15, fixture: 7, validation: 1, ruleset: 1, binding: 4, prose: 1, registry: 3, catalog: 4`）：**`ok=36, bad=0, missing=0`**，无任何哈希漂移。
2. **`sage-d04-05-seller-sanitization-v1.json` 前 17 条规则缺失 `severity` 且 Schema 未强制必填**：
   - 规则 #1～#17（L9–L144）均无 `severity` 字段，仅规则 #18～#24（L145–L206）显式声明 `severity`（6 条 `"hard_block"` + 1 条 `"ui_warning"` `RULE-INTERNAL-PROTOCOL-JARGON`）[Sage-Native-soul@2442814d | docs/contracts/sage-d04-05-seller-sanitization-v1.json:L9-L144]、[Sage-Native-soul@2442814d | docs/contracts/sage-d04-05-seller-sanitization-v1.json:L145-L206]。
   - 对应 Schema `sage-d04-05-seller-sanitization-v1.schema.json` 的 `SanitizationRule.required` 仅为 `["rule_id", "category", "pattern", "flags", "forbidden_scope", "replacement_guidance"]`，**漏把 `"severity"` 列为必填**，导致与 `D-87.7`「区分硬阻断与 UI 告警两档」脱节，消费端被迫隐式假设「缺字段 = 硬阻断」。
   - 同时实测正负样本比严重失衡：`clean_samples` 仅 **5 条** vs `blocked_samples` **24 条** [Sage-Native-soul@2442814d | docs/contracts/sage-d04-05-seller-sanitization-v1.json:L208-L210]，难以防范回归误杀（如含普通产品型号 `B0` 开头的文本或正当业务术语）。
3. **全仓 JSON Schema `additionalProperties` 宽严不一（逐文件扫描实证）**：
   - **`sage-bindings-v1.schema.json`（严重放行）**：在 `$defs.SeatBindingsDocument`（L104）、`seats.items`（L83）与 `cold_start_bundles.items`（L100）**3 处显式设置 `"additionalProperties": true`**，彻底削弱 Fail-Closed 约束 [Sage-Native-soul@2442814d | docs/contracts/schemas/sage-bindings-v1.schema.json:L83-L104]。
   - **`sage-desktop-bearer-v1.schema.json`（6 处省略）**：`$defs.ErrorEnvelope`（L662）、`ErrorEnvelope.properties.error`（L666）、`$defs.Scope`（L683）、`$defs.Endpoint`（L704）、`Endpoint.properties.implementation`（L751）与 `$defs.RefusalCode` 均省略 `additionalProperties` [Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L662-L760]。
   - 其他 Schema 省略情况：`sage-commercial-catalog-purchase-2026-12.v1.schema.json` 2 处（`approved_channels` / `terms_documents`）、`sage-access-plan-v1.schema.json` 1 处（`operating_scope`）、`sage-matter-event-replay-v1.schema.json` 2 处（两处 `payload`）、`capability-trace-manifest-v1.schema.json` 1 处（`d04_05_rule_coverage`）。（注：`sage-store-registration-access-v1.schema.json` 的 46 处与 `sage-deterministic-calculators` / `sage-identity-provisioning` 的 `allOf[i].if/then/else` 属 Draft 2020-12 条件窄化子块，非顶层漏设，应如实区分。）
4. **夹具矩阵覆盖均衡度核验**：
   - `desktop-bearer`：`cases: 44, refusal_envelopes: 17, matter_ref_cases: 9, account_context_cases: 6`（覆盖充分）。
   - `matter-event-replay`：`valid_exports: 3, invalid_exports: 14, rg_gate_bundles: 7/7, rt_gate_bundles: 5`（双轨结构健康）。
   - `access-plan`：`valid_pulls: 3, invalid_pulls: 15`；`access-receipt`：`valid_requests: 3, valid_responses: 2, invalid_requests: 8, invalid_responses: 3`。
   - `deterministic-calculators`：`valid_invocations: 7, invalid_invocations: 7`（均衡）。
   - **`identity-provisioning` 偏薄**：仅 **`valid_cases: 4, invalid_cases: 2`**（缺少 IP 临界超限、设备并发竞态、时钟回拨等边界向量）。
5. **`OFFICIAL_REVIEW_PUBLISH_REQUIRED` 语义粒度偏粗**：
   - `sage-desktop-bearer-v1.schema.json` L638 将 `OFFICIAL_REVIEW_PUBLISH_REQUIRED` 仅标记为 `http: 409`（冲突态），未显式说明其语义归属「三权五门闸门未过」而非一般资源乐观锁冲突 [Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L638-L638]。
6. **`sage-desktop-bearer-v1.schema.json` 内嵌 `drafts/` 历史来源声明**：
   - L14 `source_of_truth` 仍引用 `"散文契约 drafts/restricted-deploy/desktop-bearer-contract.md"` [Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L14-L14]，应仅作迁移历史注记或移入 `README`。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **直接构筑「卖家信任护城河」的核心层**：四大确定性核算器禁止 LLM 心算、缺输入返回 `INDETERMINATE_MISSING_INPUT`、ISO 4217 零辅币（`JPY/KRW/VND` 乘数 `=1`）、`AccessReceipt` 必选未全绿锁 `partial_blocked`、`RG-01..07` 与 `RT-01..05` 双轨拆号——每一条契约都在真实跨境电商高亏损场景（如误算日元毛利、把未完成的上架当作成功、盲重试广告预算修改）上设置了硬护栏。
2. **契约演进与减负原则**：建议保持本模块（核心线协议 Schema 与夹具）的最高锁级别；但 `desktop-identity-provisioning-v1.md` 作为 36 份锁中唯一的 `prose` 文档，一旦修改标点也会触发 `Epoch` 哈希变动，长期应仅锁其结构化 Schema（`sage-identity-provisioning-v1.schema.json`），将散文移出 `contracts-pin.json`。

#### 模块关联问题锚点索引

- **`SOUL-17`**（`P1`, Track-2）：为 `D04-05` 规则 #1～#17 补齐 `severity` 并在 Schema 设为 `required`。
- **`SOUL-20`**（`P1`, Track-2）：收紧 `sage-bindings-v1.schema.json` 3 处 `additionalProperties: true` 及 `bearer` 等核心 Schema 的省略对象节点。
- **`SOUL-22`**（`P2`, Track-2）：扩充 `D04-05` 正例（5→15+）与 `identity-provisioning` 边界向量；为 `capability-binding.v2.json` 补齐 Draft 2020-12 Schema。
- **`SOUL-30`**（`P2`, Track-2）：补充 `OFFICIAL_REVIEW_PUBLISH_REQUIRED` 的三权五门语义分类说明。

---

## 8. `S-M7` 跨端注册表、目录与机器追溯绑定簇（Registries, Catalogs & Bindings）

#### 模块定位、核心源码边界与成熟度评级

- **模块边界与核心文件**：
  - 注册表（`docs/contracts/registries/`）：`sage-commercial-catalog-purchase-2026-12.v1.{json,schema.json}`（99 行）、`sage-compatibility-matrix-v1.{json,schema.json}`（54 行）、`sage-error-codes-v1.json`（131 码）。
  - 目录（`docs/contracts/catalogs/`）：`experts-53.v1.json`（61 行 / 53 席）、`duty-slots.v1.json`（33 行 / 24 槽）、`seller-taxonomy-117.v1.json`（276 行）、`work-packages-138.v1.json`（27 行）。
  - 绑定（`docs/contracts/bindings/`）：`capability-binding.v1.json`（169 行 / 8 条目）、`capability-binding.v2.json`（70 行 / 5 条目）、`capability-trace-manifest.v1.json`（158 行 / 108 条目）、`seat-bindings.v1.json`（97 行 / 3 首链席 + 3 冷启动包）。
- **成熟度评级**：**工程严谨度 `C+` / 产品价值比 `B`**。这是全仓**契约质量缺陷最密集的模块**——直接命中本仓唯一一个契约层 **P0 严重对撞（`work-packages-138.v1.json` vs `D-62`）**，且存在大量「名不副实、缺 Schema 锁、滞留旧快照、缺卖家文案字段」问题。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **【P0】`work-packages-138.v1.json` 与 `D-62` 首批 18 包集合严重对撞**：
   - `D-62` 权威裁定首批 18 包为 **W1=13 + W2=5**：`WP-D01-01/02/03/06, WP-D08-01, WP-D03-01/05, WP-D06-01/02, WP-D04-04/05, WP-D08-10, WP-D10-01` + `WP-D03-02/06/07/11, WP-ST-DISCOVERY` [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L1970-L1972]。
   - 实测机器目录 `work-packages-138.v1.json` 的 `first_wave_18_packages` 与 `D-62` **仅 9 个 ID 重合**（`WP-D01-01, WP-D01-06, WP-D03-01, WP-D03-02, WP-D04-04, WP-D04-05, WP-D06-01, WP-D08-01, WP-D10-01`）[Sage-Native-soul@2442814d | docs/contracts/catalogs/work-packages-138.v1.json:L7-L26]：
     - **缺失 9 个**：`WP-D01-02, WP-D01-03, WP-D03-05, WP-D03-06, WP-D03-07, WP-D03-11, WP-D06-02, WP-D08-10, WP-ST-DISCOVERY`
     - **凭空新增替换 9 个**：`WP-D02-01, WP-D04-01, WP-D04-02, WP-D04-03, WP-D05-01, WP-D05-02, WP-D07-01, WP-D08-02, WP-D09-01`
     - **波次切分漂移**：变为 **W1=15 / W2=3**（例如 `WP-D03-02` 在 `D-62` 与 GA ② 均属 Wave 2 冻结排除，但 JSON L12 标为 `"wave": "W1"`！）。
   - 同时 L5 `summary` 写 `business_workpackages: 116, dev10_platform_packages: 16, first_chain_concurrent_packages: 6, total_tracked: 138` [Sage-Native-soul@2442814d | docs/contracts/catalogs/work-packages-138.v1.json:L5-L5]：未注明 `16` 来自 `D-87.3` `P-01a/b` 拆分（vs `D-81` 15），且与 `D-86 #5` 明确的「6 条产品线 + 1 条集成线 = **7** 条」冲突 [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2439-L2439]。
2. **`capability-trace-manifest.v1.json` 滞留 `18` 规则历史快照**：
   - `d04_05_rule_coverage.desktop_static_gate` 仍记录 `rule_count: 18`、`blocked_expected_matches: "18/24"`、`missing_rule_ids`（6 条缺失）、`desktop_runtime_full_24_coverage: false` [Sage-Native-soul@2442814d | docs/contracts/bindings/capability-trace-manifest.v1.json:L23-L46]，与 `2026-12-23` GA ③ 封典声明（`24/24`）正面冲突 [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L290-L290]。
   - 全量 108 项中 **97 项 `trace_status: "gap"`**、8 项 `partial`、3 项 `planned_wave4`（**0 项五段全闭环**）。
3. **`sage-error-codes-v1.json` 缺卖家安全文案字段且缺 4 个核算器 `ReasonCode`**：
   - 全部 **131** 码严格只有 5 个键 `('code', 'envelopes', 'http', 'sources', 'when')`——**零条含 `seller_title` / `seller_guidance`**，迫使前后端各自硬编码面向卖家的报错提示（增大违背 `D04-05` 泄密风险）。
   - 与 `sage-deterministic-calculators-v1.schema.json` `$defs.ReasonCode`（7 枚举）交叉比对，**4 个业务返回码未收录于错误码注册表**：`OK`、`NEED_INPUT`、`MOQ_NOT_MET`、`COMPLIANCE_RULE_BREACHED`（需明确标注「HTTP 拒绝码」vs「纯函数业务返回码」边界）。
4. **6 份已入锁机读文件缺失 `schema_ref`（结构验证盲区）**：
   - 逐条扫描 `contracts-pin.json`，以下 6 份非 Schema 机读制品**均无 `schema_ref`**：`docs/contracts/bindings/capability-binding.v2.json`、`docs/contracts/registries/sage-error-codes-v1.json`、`docs/contracts/catalogs/experts-53.v1.json`、`docs/contracts/catalogs/duty-slots.v1.json`、`docs/contracts/catalogs/seller-taxonomy-117.v1.json`、`docs/contracts/catalogs/work-packages-138.v1.json`。尤其是 `capability-binding.v2.json` 直接承接六类扩展资产，却无独立 Draft 2020-12 Schema 锁。
5. **`seller-taxonomy-117.v1.json` 名不副实与 `duty-slots.v1.json` 计数漏标**：
   - `seller-taxonomy-117.v1.json` 文件名与契约名均标 **`117`**，但实际顶层仅包含 `10 seller_categories`、`13 value_streams`、`3 cold_start_packs`——**不含 117 项 `W-*` 卖家工作任务明细**。
   - `duty-slots.v1.json` 顶层仅标 `first_chain_slot_count: 9`、`mgt_p0_slot_count: 9`（相加为 18），但 `slots` 数组实际有 **24** 条（隐含 6 条 `d59_confirmed` 槽位 `DUTY-AGT-004/005/048-*`，缺 `d59_confirmed_slot_count: 6` 字段）[Sage-Native-soul@2442814d | docs/contracts/catalogs/duty-slots.v1.json:L1-L33]。
6. **`sage-commercial-catalog-purchase-2026-12.v1.json` 「9 条目 vs 12 档」口径缺显式说明**：
   - 注册表含 `5 plans`（`pro / pro_plus / ultra / teams` 含月付+年付，`enterprise` 为 `null` 定制报价）+ `4 credit_packs` = **9 个对象** [Sage-Native-soul@2442814d | docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.json:L1-L99]。若按付费周期展开：`4×2 + 4 = 12` 个标准可售 CNY 档位（加 1 个定制 `enterprise`），但文档与 GA ⑧ 均直接写「12 档」，未解释与 `5 plans + 4 packs` 的映射公式。
7. **`seat-bindings.v1.json` 保留弃用位置序号桥接键**：
   - `seats[0..2]` 仍保留 `store_seat_ref: "specialist-seat-06/23/30"` [Sage-Native-soul@2442814d | docs/contracts/bindings/seat-bindings.v1.json:L15-L54]，虽标注 `deprecated_internal_bridge_only`，但无 `deprecated_sunset_date` 退场日，也未迁入独立的 `legacy_compat` 子块。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **为什么 `S-M7` 的问题最危险？** 因为它把「产品排期管理资产（`138 WP`、`117` 任务、`108` 五段追溯）」硬塞进了 **SHA-256 跨端机器契约锁**！当一份与线协议无关的 `work-packages-138.v1.json` 被锁进 `contracts-pin.json` 且竟然和权威决策 `D-62` 有一半对不上时，它不但没有提升严谨度，反而成了「经 SHA-256 公证的错误数据」。
2. **缺失 `seller_guidance` 是体验与合规双失分**：在 131 个错误码中全部不提供卖家安全文案，意味着桌面端和云端每次新增或触发拒绝码时都要靠工程师临时写文案，极易泄露内部术语（违反 `D04-05`）。
3. **演进取舍建议**：将 `catalogs/*.v1.json` 中纯粹用于排期盘点的 `work-packages-138` 与 `CTM` 的非线协议状态字段，同核心线协议锁拆层（或降级为报告级快照）；**只对真正驱动端云通信的注册表**（`error-codes` 补卖家文案、`commercial-catalog`、`compatibility-matrix`、`experts-53`、`duty-slots`、`seat-bindings`）保持强 Schema + SHA-256 锁。

#### 模块关联问题锚点索引

- **`SOUL-16`**（`P0`, Track-2）：彻底对齐 `work-packages-138.v1.json` 与 `D-62` 18 包集合及 `D-81`/`D-86 #5` 注释。
- **`SOUL-18`**（`P1`, Track-2）：刷新 `capability-trace-manifest.v1.json` 滞留的 `18` 规则快照并明确 `snapshot_date`。
- **`SOUL-19`**（`P1`, Track-2）：为 131 错误码补齐卖家安全文案字段，显式区分 4 个核算器 `ReasonCode`。
- **`SOUL-21`**（`P2`, Track-2）：为 `seat-bindings.v1.json` 弃用键 `store_seat_ref` 标定 `deprecated_sunset_date` 或隔离入 `legacy_compat`。
- **`SOUL-27`**（`P1`, Track-2）：为 `contracts-pin.json` 中 6 份无 `schema_ref` 制品补齐 Draft 2020-12 Schema 引用。
- **`SOUL-28`**（`P1`, Track-2）：补齐或重命名 `seller-taxonomy-117.v1.json`（补 117 项 `W-*` 或更名消歧），并给 `duty-slots.v1.json` 补 `d59_confirmed_slot_count: 6`。
- **`SOUL-29`**（`P2`, Track-2）：在 `sage-commercial-catalog-purchase-2026-12.v1.json` 中显式标注 `12` 个标准计费档位与 `5 plans + 4 credit_packs` 的展开映射。

---

## 9. `S-M8` 宪法门禁套件、Pages 构建流水线与 `drafts/` 隔离模块

#### 模块定位、核心源码边界与成熟度评级

- **模块边界与核心文件**：
  - Python 8-Gate 引擎：`scripts/gate_soul_constitution.py`（293 行）、`scripts/soul_gate_checks.py`（642 行）、`scripts/gates/gate8_semantic.py`（360 行）。
  - Node 契约与专项校验器：`scripts/check-contracts.mjs`（**832 行**）、`scripts/contracts/epoch12-checks.mjs`（322 行）、`scripts/check-trace-chain.mjs`（672 行）、`scripts/check-evidence-sync.mjs`（182 行）、`scripts/check-release-train.mjs`（171 行）、`scripts/check-draft-isolation.mjs`（122 行）、`scripts/generate-evidence-bundle.mjs`（148 行）。
  - Python 台账与 Pages 构建：`scripts/check-governance-ledger.py`（252 行）、`scripts/build_pages_site.py`（245 行）。
  - 联调脚本：`scripts/dev/verify-pin.mjs`（148 行）、`scripts/dev/dev-check.sh`（38 行）、`scripts/dev/dev-up.sh`（36 行）。
  - CI 工作流：`.github/workflows/constitution-ci.yml`（90 行）、`.github/workflows/pages.yml`（81 行）。
  - 草稿隔离区：`drafts/`（58 文件 / **87,916 行 / 18.30 MB**：`analysis/` 40 文件 7.33 MB、`docs/` 8 文件 10.58 MB、`scripts/` 9 文件 0.39 MB、`contracts/` 1 文件）。
- **成熟度评级**：**工程严谨度 `C` / 产品价值比 `B-`**。虽然拥有 8 道门禁和故障注入探针的豪华外壳，但实测暴露 **2 个 P0 级「守护者自身的 Bug」**（定时误报炸弹 + `/tmp` 软链静默 `rc=0`），以及 Pages 漏目录、CI 漏检查、832 行脚本逼近上限和 `drafts/` 体量倒挂。

#### 方向一：面向用户功能（代码级实现、数据流、状态机与容错安全审查）

1. **【P0】`scripts/check-evidence-sync.mjs` 的 `2026-12-26` 定时误报炸弹（实测 `rc=1`）**：
   - `checkSoulOralLedgerDeadline()` 使用无上下文全局正则 `text.match(/oral-relayed/g) ?? []` 扫描整份治理台账 [Sage-Native-soul@2442814d | scripts/check-evidence-sync.mjs:L65-L75]。
   - 当前治理台账共命中 **3 处**（L270 `1` 处：`"YAML 0 oral-relayed 硬标准"`；L289 `2` 处：`"② 0 oral-relayed 且 DV 全闭环"`、`"四包 0 oral-relayed"`），**全部是否定性/描述性零值声明** [Sage-Native-soul@2442814d | docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:L270-L289]。
   - **实测 dry-run 证据**：
     - `--check-deadlines-only --today 2026-12-23` → `PASS ... 3 oral-relayed refs tracked`（`rc=0`）
     - `--check-deadlines-only --today 2026-12-26` → **`[OVERDUE-BLOCKED] Soul ledger still records oral-relayed signoffs past D-67 deadline 2026-12-25 (today=2026-12-26)` → `rc=1`！**
   - `constitution-ci.yml` L10 每天 `01:00 UTC` 自动执行该检查 [Sage-Native-soul@2442814d | .github/workflows/constitution-ci.yml:L8-L11]，**将于 `2026-12-26` 必然假红**。
2. **【P0】3 个 Node 校验脚本漏用 `fs.realpathSync`，macOS `/tmp` 软链调用静默 `rc=0` 零输出**：
   - `scripts/check-draft-isolation.mjs` L120：`path.resolve(process.argv[1]) === fileURLToPath(import.meta.url)` [Sage-Native-soul@2442814d | scripts/check-draft-isolation.mjs:L120-L122]。
   - `scripts/check-release-train.mjs` L169：`path.resolve(process.argv[1]) === fileURLToPath(import.meta.url)` [Sage-Native-soul@2442814d | scripts/check-release-train.mjs:L169-L171]。
   - `scripts/check-trace-chain.mjs` L655：虽在 **L16 已 `import { realpathSync }`**，却在入口守卫处未使用 [Sage-Native-soul@2442814d | scripts/check-trace-chain.mjs:L16-L16]、[Sage-Native-soul@2442814d | scripts/check-trace-chain.mjs:L655-L655]。
   - **实测 dry-run 证据**：在 macOS 下经 `/tmp/sage-audit-readonly/Sage-Native-soul/scripts/*.mjs` 绝对路径调用时，三者全部 **stdout 为空、`rc=0`**（完全跳过 `main()`！）；改用 `/private/tmp/...` 调用 `check-draft-isolation.mjs` 则正常打印 `PASS check-draft-isolation — 34 formal docs scanned`。这是极其危险的「静默假绿」反模式。
3. **`scripts/build_pages_site.py` 与 `GATE_6` 共同遗漏 `"knowledge"` 子目录**：
   - `DOCS_SUBDIRS` 仅列出 9 个目录（`api/architecture/contracts/decisions/governance/integration/product/specs/workflows`），遗漏 **`"knowledge"`** [Sage-Native-soul@2442814d | scripts/build_pages_site.py:L32-L42]。
   - `soul_gate_checks.py` `GATE_6` 的 `required_dirs` 同样漏检 `"knowledge"` [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L543-L546]，导致 `docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md` 在 GitHub Pages 站点中被静默丢弃。
4. **CI 工作流遗漏关键校验且步骤标签陈旧**：
   - `.github/workflows/constitution-ci.yml` 未运行 `node scripts/check-trace-chain.mjs --manifest-only` 与 `python3 scripts/build_pages_site.py --out _site`，且 L43 仍标为 `Verify contracts pin & Epoch v1.2 self-test` [Sage-Native-soul@2442814d | .github/workflows/constitution-ci.yml:L43-L56]。
   - `.github/workflows/pages.yml` L23 与 L44 仍标为 `7-Gate`（实际已是 `8-Gate`）[Sage-Native-soul@2442814d | .github/workflows/pages.yml:L23-L45]。
5. **`GATE_3` / `GATE_7` 校验盲区与陈旧 docstring**：
   - `GATE_3` 陈旧词禁令仅查 `65`、`103/104` 与虚拟 `[治理]` 侧栏词，完全漏检 `130 全域错误码`、`26 锁`、`14 → 18`、`0.2.7`、`2026-03-31` [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L293-L312]。
   - `GATE_7` `< 850` 行上限仅扫 `STAGE_2_TO_5_LINE_CAP_TARGETS` 与新增文件，不检查存量修改文件（故漏掉 1,057 行的详案），且无 Markdown 表格列数一致性检查 [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L585-L601]。
   - 注释滞后：`soul_gate_checks.py` L2 仍写 `"7 constitutional hard gates"` [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L2-L5]；`gate8_semantic.py` L10 仍写 `"130+ closed error code registry"` [Sage-Native-soul@2442814d | scripts/gates/gate8_semantic.py:L10-L10]。
6. **5 个脚本硬编码兄弟仓默认路径 `../Sage`**：
   - `scripts/check-evidence-sync.mjs:L114`、`scripts/check-release-train.mjs:L145-L146`、`scripts/check-trace-chain.mjs:L8`、`scripts/dev/dev-check.sh:L15-L16`、`scripts/dev/dev-up.sh:L10-L18` [Sage-Native-soul@2442814d | scripts/dev/dev-check.sh:L15-L16]、[Sage-Native-soul@2442814d | scripts/dev/dev-up.sh:L10-L18]。在容器、Worktree 或改名克隆目录中会直接找不到消费仓。
7. **`check-contracts.mjs` 逼近 Kander 850 行红线**：
   - 当前 **832 行**，距 850 行硬上限仅余 **18 行**余量 [Sage-Native-soul@2442814d | scripts/check-contracts.mjs:L1-L15]；下一次新增任何契约校验都会触发 `GATE_7` 阻断。
8. **正向校验实证**：
   - `python3 scripts/check-governance-ledger.py` 实测 **`rc=0` PASS**（`raci_separation` 3 owners ∩ 1 verifiers = 0、`dev10_dag` 16 nodes / 25 edges / 0 cycles、`transition_deadlines` 3 active valid、`frontmatter_freshness` 28 files valid）。

#### 方向二：面向产品研究（卖家场景价值、用户心智、领域架构与演进取舍审查）

1. **「守护者体量膨胀」与真实产品阶段严重倒挂**：
   - `scripts/` 已达 **17 文件 / 5,212 LOC**（相当于一个中型后台服务），且出现多个「只有跑过特定边界条件才会炸」的校验器自身 Bug；
   - `drafts/` 更是膨胀到 **58 文件 / 87,916 行 / 18.30 MB**，其中仅 `sage-design-dual-product-atlas-draft-20261216.html`（5.31 MB）、`sage-tri-repo-war-room-sandbox-uhd.png`（5.06 MB）、`sage-design-dual-product-trace-draft-20261216.json`（5.03 MB）三个历史静态产物就占了 **15.40 MB（84%）**，把一个以 Markdown + JSON Schema 为核心的宪法仓拖成了重型二进制归档仓。
2. **演进取舍建议**：① 立即修复 `SOUL-01/02` 两个 P0 门禁 Bug（零契约影响，半小时可落地）；② 将 `drafts/` 中 >5 MB 的历史 PNG/HTML/JSON 迁往 Release Assets 或冷归档分支（保留 `drafts/analysis/` 的文本结论）；③ 将 `check-contracts.mjs` 按 Schema 域拆出子模块（参考 `epoch12-checks.mjs`），严控维护复杂度。

#### 模块关联问题锚点索引

- **`SOUL-01`**（`P0`, Track-1）：修复 `check-evidence-sync.mjs` `2026-12-26` 定时误报炸弹。
- **`SOUL-02`**（`P0`, Track-1）：修复 3 个 `.mjs` 脚本漏用 `fs.realpathSync` 导致的 `/tmp` 软链静默 `rc=0`。
- **`SOUL-03`**（`P1`, Track-1）：`build_pages_site.py` 与 `GATE_6` 补入 `"knowledge"` 目录。
- **`SOUL-05`**（`P1`, Track-1）：`constitution-ci.yml` 补跑 `check-trace-chain.mjs --manifest-only` 与 `build_pages_site.py --out`，刷新 `Epoch v1.3` / `8-Gate` 标签。
- **`SOUL-11`**（`P1`, Track-1）：扩展 `GATE_3` 陈旧词禁令与 `GATE_7` Markdown 表格列数检查；同步刷新 `soul_gate_checks.py` / `gate8_semantic.py` 陈旧 docstring。
- **`SOUL-14`**（`P2`, Track-1）：5 个脚本的硬编码 `../Sage` 路径改为环境变量配置。
- **`SOUL-15`**（`P2`, Track-1）：清理 4 个冗余远端分支、拆分 `check-contracts.mjs`（832 行）、评估 `drafts/` 大体积冷产物瘦身。

---

## 10. 本仓专属独立行动清单（Soul Only：`SOUL-01` ～ `SOUL-30`）

> **MECE 铁律声明**：本表 30 项整改全部限定于 **`Sage-Native-soul`** 单仓内部，零跨仓施工项。严格拆分为 **`Soul-Track-1`（`touches_contract_hash: false`，19 项，零 Epoch 变更）** 与 **`Soul-Track-2`（`touches_contract_hash: true`，11 项，须同步升 Epoch 并重签 `contracts-pin.json`）**。编号 `SOUL-01..22` 与 R2 基线保持稳定映射，新增代码级深度发现编为 `SOUL-23..30`。

### 10.1 `Soul-Track-1`（`touches_contract_hash: false` · 19 项 · P0×2 / P1×11 / P2×6）

| ID | module | direction | severity | touches_contract_hash | title | evidence | repo_only_fix |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| `SOUL-01` | `S-M8` | `user_function` | `P0` | `false` | `check-evidence-sync.mjs` `2026-12-26` 定时误报炸弹 | [Sage-Native-soul@2442814d | scripts/check-evidence-sync.mjs:L65-L75] | 改写 `checkSoulOralLedgerDeadline()`，仅匹配结构化未闭环状态（如 `signoff_mode: oral-relayed` 或台账未闭环状态列），消除 L270/L289 的 3 处否定性 `"0 oral-relayed"` 在 `2026-12-26` 触发 `rc=1`。 |
| `SOUL-02` | `S-M8` | `user_function` | `P0` | `false` | 3 个 `.mjs` 脚本漏 `fs.realpathSync` 致 `/tmp` 软链静默 `rc=0` | [Sage-Native-soul@2442814d | scripts/check-draft-isolation.mjs:L120-L122] | 在 `check-draft-isolation.mjs:L120`、`check-release-train.mjs:L169`、`check-trace-chain.mjs:L655` 统一改用 `realpathSync(process.argv[1]) === realpathSync(fileURLToPath(import.meta.url))`，并补 `/tmp` 软链自测。 |
| `SOUL-03` | `S-M8` | `user_function` | `P1` | `false` | Pages 构建与 `GATE_6` 共同遗漏 `docs/knowledge/` | [Sage-Native-soul@2442814d | scripts/build_pages_site.py:L32-L42] | 在 `build_pages_site.py` 的 `DOCS_SUBDIRS` 与 `soul_gate_checks.py:L543-L546` 的 `required_dirs` 中补入 `"knowledge"`，纳入 Pages 发布与零死链校验。 |
| `SOUL-04` | `S-M4` | `user_function` | `P1` | `false` | `sync_prd_blueprint_html.py` Python 3.9 `SyntaxError` 与旧锚点硬编码 | [Sage-Native-soul@2442814d | scripts/sync_prd_blueprint_html.py:L101-L106] | 顶部添加 `# -*- coding: utf-8 -*-`；将 L101–L106、L225–L231、L253 硬编码的 `d8b04e2` / `5e46681c` / `0.2.7` 改为从 `constitution-manifest.json` 读取或升级至 `v0.3.0`，重生成 `blueprint-stable.html`。 |
| `SOUL-05` | `S-M8` | `user_function` | `P1` | `false` | CI 工作流漏跑 `trace-chain` / `build_pages_site` 且标签陈旧 | [Sage-Native-soul@2442814d | .github/workflows/constitution-ci.yml:L43-L56] | 在 `constitution-ci.yml` 补跑 `node scripts/check-trace-chain.mjs --manifest-only` 与 `python3 scripts/build_pages_site.py --out _site`，更新 `Epoch v1.2`→`v1.3`；更新 `pages.yml:L23,L44` `7-Gate`→`8-Gate`。 |
| `SOUL-06` | `S-M1` | `both` | `P1` | `false` | `86 vs 87` 决策分母全仓分裂（48 处正则命中） | [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L246-L282] | 放宽 `GATE_3` 对 `"D-01～D-86"` / `"86 项"` 的硬编码锁，统一全仓核心入口表述为「86 历史主册 + D-87 独立总裁决 = 87 项（D-01～D-87）」并与 `docs/constitution-manifest.json` 同源联动。 |
| `SOUL-07` | `S-M4` | `user_function` | `P1` | `false` | 两处损坏的 Markdown 表格（GFM 渲染失真） | [Sage-Native-soul@2442814d | docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md:L92-L95] | 修复 `sage-ecosystem-secondary-plan-v2-stable.md:L93` 补齐第 4 列分隔符 `\|---\|`；修复 `sage-standard-six-type-access-and-acceptance-stable.md:L177` 转义或替换反引号内竖线为 `approved / conditional / rejected`。 |
| `SOUL-08` | `S-M3` | `both` | `P1` | `false` | 契约 README 与路线图大面积陈旧数字 | [Sage-Native-soul@2442814d | docs/contracts/README.md:L37-L81] | 刷新 `docs/contracts/README.md`（`18 条`→`24 条`、`Epoch v1.2`→`1.3`、归档 `14 → 18` 迁移节）；同步更新 `sage-roadmap-release-train-and-compatibility-stable.md:L18,L44,L50,L171-L173` 中 `18 份/18 规则/12 项/0.2.7`。 |
| `SOUL-09` | `S-M1` | `user_function` | `P1` | `false` | `docs/index.html` 指标卡错标 `130` 错误码与 `26` 锁 | [Sage-Native-soul@2442814d | docs/index.html:L230-L292] | 修正 `docs/index.html` L230/L288 `130 全域错误码`→`131 全域错误码` 与 L292 `26 锁`→`36 锁`；长期评估改为构建期由 `constitution-manifest.json` 注入。 |
| `SOUL-10` | `S-M2` | `user_function` | `P1` | `false` | `D-86 #8` 与 `D-71` 残留过期日期笔误 `2026-03-31` | [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L2442-L2442] | 在 L2442 与 L2912 原位勘误 `2026-03-31` → `2027-03-21`，对齐兼容矩阵与 Bearer Schema 并重生成蓝图 HTML。 |
| `SOUL-11` | `S-M8` | `user_function` | `P1` | `false` | `GATE_3` 漏禁陈旧词 & `GATE_7` 漏检表格列数 | [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L293-L312] | 扩展 `GATE_3` 陈旧词禁令（纳入 `130 全域错误码`、`26 锁`、`14 → 18`、`2026-03-31`）；在 `GATE_7` 新增 Markdown 表格列数一致性检查；顺手更新 `soul_gate_checks.py:L2` 与 `gate8_semantic.py:L10` 陈旧注释。 |
| `SOUL-12` | `S-M3` | `both` | `P2` | `false` | `docs/ → drafts/` 多路径隔离穿透 | [Sage-Native-soul@2442814d | docs/integration/sage-repo-contribution-pointer-stable.md:L46-L160] | 清理正式层指向 `drafts/` 的相对豁免链接与 `blob/main/drafts/` GitHub 绝对 URL，或升级 `check-draft-isolation.mjs` 扫描绝对 URL 与反引号引用，建立明确的历史迁移说明例外白名单。 |
| `SOUL-13` | `S-M2` | `both` | `P2` | `false` | 陈旧状态横幅、`test-target-freeze` 滞后与匿名 RACI 占位符 | [Sage-Native-soul@2442814d | docs/governance/test-target-freeze.json:L11-L48] | 移除 `sage-six-repo-capability-mapping-stable.md`「草案/不是正式决策」横幅；刷新 `test-target-freeze.json` 至 `1.3 / v0.3.0`；标明 `raci-roster.yaml` 泛称待实名；更新 `D-87.md:L40` 时点注记；`.kiro/plan/task_plan.md` 改为 `status: archived`。 |
| `SOUL-14` | `S-M8` | `user_function` | `P2` | `false` | 5 个脚本硬编码兄弟仓路径 `../Sage` | [Sage-Native-soul@2442814d | scripts/check-evidence-sync.mjs:L114-L114] | 将 `check-evidence-sync.mjs`、`check-release-train.mjs`、`check-trace-chain.mjs`、`dev-check.sh`、`dev-up.sh` 中的硬编码 `../Sage` 抽为环境变量（如 `SAGE_DESKTOP_REPO`）并在缺失时清晰报错。 |
| `SOUL-15` | `S-M8` | `product_research` | `P2` | `false` | 分支冗余、`check-contracts.mjs` 逼近 850 行与 `drafts/` 膨胀 | [Sage-Native-soul@2442814d | scripts/check-contracts.mjs:L1-L15] | 清理已合入/平行远端分支；按域拆分 832 行的 `check-contracts.mjs`（仅余 18 行余量）；评估将 `drafts/` 下 3 个合计 15.40 MB 的历史静态大文件迁出主分支至冷归档。 |
| `SOUL-23` | `S-M2` | `both` | `P1` | `false` | `D-87.3` 开关命名与商业注册表 `decoupled_switches` 失配 | [Sage-Native-soul@2442814d | docs/decisions/D-87-constitution-unification.md:L27-L27] | 在 `D-87.3` 原位补充与 `sage-commercial-catalog-purchase-2026-12.v1.json` 键名（`SAAS_SUBSCRIPTION_BILLING_ENABLED` 等）的权威对照映射，消除下游环境变量错配。 |
| `SOUL-24` | `S-M3` | `both` | `P1` | `false` | 108 项能力三套证据态口径混用缺维度消歧 | [Sage-Native-soul@2442814d | docs/architecture/sage-audit-six-repo-mece-capabilities-stable.md:L29-L38] | 在审计报告、`README.md` 与 `docs/contracts/README.md` 补充显式消歧说明：区分「六仓供给盘点态（6 级定义 / 5 态实计数 `8/27/6/39/28`）」与「双仓五段机器追溯态（`CTM` `99/8/1`）」。 |
| `SOUL-25` | `S-M5` | `product_research` | `P2` | `false` | `DEV-10` 16 节点全量「待实名」且 `P-01a/b` 未回注 `D-81` | [Sage-Native-soul@2442814d | docs/workflows/sage-dev-10-platform-ledger-stable.md:L26-L36] | 在 `D-81` 正文（L2317）追加 `D-87.3` `P-01a/b` 拆分为 16 节点的原位说明；在 `DEV-10` 台账标注各阶段实名认领硬节点。 |
| `SOUL-26` | `S-M4` | `product_research` | `P2` | `false` | 模块详案 `1,057` 行超 `< 850` 上限且免检 | [Sage-Native-soul@2442814d | scripts/soul_gate_checks.py:L37-L68] | 参考 `duty-slot-baseline` 模式将 `sage-prd-modules-and-nodes-spec-stable.md`（1,057 行）拆分为主索引 + 分卷并纳入 `STAGE_2_TO_5_LINE_CAP_TARGETS`。 |

### 10.2 `Soul-Track-2`（`touches_contract_hash: true` · 11 项 · P0×1 / P1×6 / P2×4）

> 注意：以下任一修改均会改变 `docs/contracts/contracts-pin.json` 中受锁文件或清单本身的 SHA-256，须按三仓发版列车 SOP 先在本仓升 `Epoch` 并重算签发 `contracts-pin.json`。

| ID | module | direction | severity | touches_contract_hash | title | evidence | repo_only_fix |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| `SOUL-16` | `S-M7` | `both` | `P0` | `true` | `work-packages-138.v1.json` 与 `D-62` 仅 9/18 重合 | [Sage-Native-soul@2442814d | docs/contracts/catalogs/work-packages-138.v1.json:L5-L26] | 消除与 `D-62`（W1=13/W2=5）的 9 缺 / 9 换冲突（尤其纠正 `WP-D03-02` 波次归属）；在 `summary` 显式注明 `dev10_platform_packages: 16` 源自 `D-87.3` `P-01a/b` 拆分及核对 `first_chain_concurrent_packages`（`6` vs `D-86 #5` `7` 条线）。 |
| `SOUL-17` | `S-M6` | `user_function` | `P1` | `true` | `D04-05` 规则 #1～#17 缺 `severity` 且 Schema 未必填 | [Sage-Native-soul@2442814d | docs/contracts/sage-d04-05-seller-sanitization-v1.json:L9-L144] | 为规则 #1～#17 显式补齐 `"severity"`（`"hard_block"` / `"ui_warning"`），同步在 `sage-d04-05-seller-sanitization-v1.schema.json` 将 `"severity"` 加入 `SanitizationRule.required`。 |
| `SOUL-18` | `S-M7` | `both` | `P1` | `true` | `CTM` 滞留 `18` 规则快照与 `97/108 gap` | [Sage-Native-soul@2442814d | docs/contracts/bindings/capability-trace-manifest.v1.json:L23-L46] | 刷新 `d04_05_rule_coverage.desktop_static_gate` 的陈旧 `18` 规则快照至 `24/24`（或显式添加 `snapshot_date` 与「历史快照非实时态」标志），避免与 GA ③ 封典口径冲突。 |
| `SOUL-19` | `S-M7` | `both` | `P1` | `true` | 131 错误码缺卖家安全文案 & 缺 4 核算器 `ReasonCode` | [Sage-Native-soul@2442814d | docs/contracts/registries/sage-error-codes-v1.json:L53-L60] | 为 131 码补齐可选卖家安全文案字段（`seller_title` / `seller_guidance`），并在注册表与 `sage-deterministic-calculators-v1.schema.json` 间显式区分 HTTP 拒绝码与 4 个业务结果码（`OK` / `NEED_INPUT` / `MOQ_NOT_MET` / `COMPLIANCE_RULE_BREACHED`）。 |
| `SOUL-20` | `S-M6` | `user_function` | `P1` | `true` | JSON Schema `additionalProperties` 宽严不一 | [Sage-Native-soul@2442814d | docs/contracts/schemas/sage-bindings-v1.schema.json:L83-L104] | 将 `sage-bindings-v1.schema.json` 3 处 `additionalProperties: true` 改为显式属性定义 + `false`；补齐 `sage-desktop-bearer-v1.schema.json:L662-L760` 6 处及 `commercial-catalog`、`access-plan`、`matter-event-replay`、`capability-trace-manifest` 省略节点的 `additionalProperties: false`。 |
| `SOUL-21` | `S-M7` | `user_function` | `P2` | `true` | `seat-bindings.v1.json` 保留弃用位置序号桥接键 | [Sage-Native-soul@2442814d | docs/contracts/bindings/seat-bindings.v1.json:L15-L54] | 为 `store_seat_ref: "specialist-seat-NN"` 标定显式 `deprecated_sunset_date` 或迁入 `legacy_compat` 可选子对象，杜绝继续依赖位置序号主键。 |
| `SOUL-22` | `S-M6` | `user_function` | `P2` | `true` | 正例夹具覆盖不足且 `binding.v2` 缺 Schema | [Sage-Native-soul@2442814d | docs/contracts/bindings/capability-binding.v2.json:L1-L20] | 扩充 `D04-05` 易误杀正例（5→15+）与 `identity-provisioning` 边界向量（4正/2反→全边界），并清理 `bearer` Schema L14 对 `drafts/` 的来源引用；同步移除 `desktop-identity-provisioning-v1.md` 非机读 `prose` 锁评估。 |
| `SOUL-27` | `S-M7` | `user_function` | `P1` | `true` | `contracts-pin.json` 中 6 份机读制品缺 `schema_ref` | [Sage-Native-soul@2442814d | docs/contracts/contracts-pin.json:L1-L40] | 为 `capability-binding.v2.json`、`sage-error-codes-v1.json` 与全部 4 份 `catalogs/*.v1.json` 补建或挂载 Draft 2020-12 Schema 并写入 `schema_ref`，实现 100% 机读契约结构闭环验证。 |
| `SOUL-28` | `S-M7` | `product_research` | `P1` | `true` | `seller-taxonomy-117.v1.json` 名不副实与 `duty-slots` 缺汇总字段 | [Sage-Native-soul@2442814d | docs/contracts/catalogs/duty-slots.v1.json:L1-L33] | 在 `seller-taxonomy-117.v1.json` 中补齐全部 117 项 `W-*` 卖家任务数组（或更名为 `seller-taxonomy-10-13-3.v1.json`）；在 `duty-slots.v1.json` 顶层补齐 `d59_confirmed_slot_count: 6` 与 `total_slots: 24`。 |
| `SOUL-29` | `S-M7` | `product_research` | `P2` | `true` | 商业目录 `5 plans + 4 packs` 与「12 档」口径缺展开公式 | [Sage-Native-soul@2442814d | docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.json:L1-L99] | 增加显式 `sellable_sku_count`（如 `12` 个标准 CNY 计费档 + `1` 个线下定制 `enterprise`）注释或展开视图，消除审计与财务对账歧义。 |
| `SOUL-30` | `S-M6` | `product_research` | `P2` | `true` | `OFFICIAL_REVIEW_PUBLISH_REQUIRED` 仅标 `http: 409` 语义粗放 | [Sage-Native-soul@2442814d | docs/contracts/sage-desktop-bearer-v1.schema.json:L638-L638] | 在 `sage-desktop-bearer-v1.schema.json` 与 `sage-error-codes-v1.json` 为该码补充语义分类字段（归属「三权五门治理闸门阻断」而非一般资源冲突态）。 |

---

## 11. 附录：全量机器核验台账（只读实算 · `2442814d`）

> 本附录收录本次只读审计由 Python / Node 脚本在 `Sage-Native-soul@2442814d` 上实时重算生成的完整核验清单，供研发修复与复验直接逐行勾选。所有行号与指纹均经脚本验证有效。

### 附录 A：`docs/contracts/contracts-pin.json` 36 份受锁制品全量校验表

> 锁文件自身 SHA-256：`71f2bad97411e2b581f97076f45f273c3c78aa4d4b71697354975ad5d8a85567`；重算结果：**`36 / 36 PASS`（`ok=36, bad=0, missing=0`）**。表中 `无 schema_ref` 仅对非 Schema 机读制品（标记 `⚠ 缺校验`）构成缺口。

| # | 受锁文件路径 | 类型 (`kind`) | 版本 | 行数 | SHA-256 前 12 位 | `schema_ref` 绑定状态 |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | `docs/contracts/sage-store-registration-access-v1.schema.json` | `schema` | `1.0` | 1693 | `30e86cf2f486` | —（Schema 本体） |
| 2 | `docs/contracts/sage-store-registration-access-v1.examples.json` | `fixture` | `1.0` | 3997 | `9fe848eb6e71` | `sage-store-registration-access-v1.schema.json` |
| 3 | `docs/contracts/sage-store-registration-access-v1.validation.json` | `validation` | `1.0` | 634 | `4a173dda72d7` | —（80 例校验报告） |
| 4 | `docs/contracts/sage-desktop-bearer-v1.schema.json` | `schema` | `1.2` | 784 | `af122f49668e` | —（Schema 本体） |
| 5 | `docs/contracts/fixtures/desktop-bearer/contract.fixtures.json` | `fixture` | `1.2` | 769 | `1eb3d00c4f47` | `sage-desktop-bearer-v1.schema.json` |
| 6 | `docs/contracts/sage-matter-event-replay-v1.schema.json` | `schema` | `1.2` | 527 | `038718499cf8` | —（Schema 本体） |
| 7 | `docs/contracts/fixtures/matter-event-replay/contract.fixtures.json` | `fixture` | `1.2` | 416 | `57a751d920bc` | `sage-matter-event-replay-v1.schema.json` |
| 8 | `docs/contracts/sage-access-plan-v1.schema.json` | `schema` | `1.0` | 332 | `efe561581cca` | —（Schema 本体） |
| 9 | `docs/contracts/fixtures/access-plan/contract.fixtures.json` | `fixture` | `1.0` | 535 | `f2d545e4bc66` | `sage-access-plan-v1.schema.json` |
| 10 | `docs/contracts/sage-access-receipt-v1.schema.json` | `schema` | `1.0` | 190 | `a604de10a58b` | —（Schema 本体） |
| 11 | `docs/contracts/fixtures/access-receipt/contract.fixtures.json` | `fixture` | `1.0` | 352 | `0b57779f4407` | `sage-access-receipt-v1.schema.json` |
| 12 | `docs/contracts/sage-deterministic-calculators-v1.schema.json` | `schema` | `1.2` | 302 | `bbbb4ac74756` | —（Schema 本体） |
| 13 | `docs/contracts/fixtures/deterministic-calculators/contract.fixtures.json` | `fixture` | `1.2` | 273 | `c8a71b596a4f` | `sage-deterministic-calculators-v1.schema.json` |
| 14 | `docs/contracts/sage-d04-05-seller-sanitization-v1.schema.json` | `schema` | `1.2` | 83 | `45d77cfcdcce` | —（Schema 本体） |
| 15 | `docs/contracts/sage-d04-05-seller-sanitization-v1.json` | `ruleset` | `1.2` | 241 | `13e3b19404a2` | `sage-d04-05-seller-sanitization-v1.schema.json` |
| 16 | `docs/contracts/bindings/capability-binding.v1.json` | `binding` | `1.2` | 169 | `415f3f51b4c0` | `schemas/sage-bindings-v1.schema.json` |
| 17 | `docs/contracts/bindings/capability-binding.v2.json` | `binding` | `2.0` | 70 | `64b5e25374fc` | **⚠ 缺校验（`SOUL-22/27`）** |
| 18 | `docs/contracts/bindings/capability-trace-manifest.v1.json` | `binding` | `1.3` | 158 | `af92d0f30420` | `schemas/capability-trace-manifest-v1.schema.json` |
| 19 | `docs/contracts/bindings/seat-bindings.v1.json` | `binding` | `1.0` | 97 | `3d2a2df00966` | `schemas/sage-bindings-v1.schema.json` |
| 20 | `docs/contracts/desktop-identity-provisioning-v1.md` | `prose` | `1.0` | 125 | `1b31668c64ed` | —（唯一散文锁，`SOUL-22` 评估拆离） |
| 21 | `docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.schema.json` | `schema` | `1.2` | 133 | `79ce9a549db0` | —（Schema 本体） |
| 22 | `docs/contracts/registries/sage-commercial-catalog-purchase-2026-12.v1.json` | `registry` | `1.2` | 99 | `61b0a10b9241` | `registries/sage-commercial-catalog-purchase-2026-12.v1.schema.json` |
| 23 | `docs/contracts/registries/sage-compatibility-matrix-v1.schema.json` | `schema` | `1.3` | 72 | `edf0a789ec46` | —（Schema 本体） |
| 24 | `docs/contracts/registries/sage-compatibility-matrix-v1.json` | `registry` | `1.3` | 54 | `1f00f86ff44e` | `registries/sage-compatibility-matrix-v1.schema.json` |
| 25 | `docs/contracts/registries/sage-error-codes-v1.json` | `registry` | `1.3` | 140 | `e23631bceee7` | **⚠ 缺校验（`SOUL-27`）** |
| 26 | `docs/contracts/schemas/sage-identity-provisioning-v1.schema.json` | `schema` | `1.2` | 101 | `64ce9fc5cf86` | —（Schema 本体） |
| 27 | `docs/contracts/fixtures/identity-provisioning/contract.fixtures.json` | `fixture` | `1.2` | 145 | `a210c3e8528f` | `schemas/sage-identity-provisioning-v1.schema.json` |
| 28 | `docs/contracts/schemas/sage-bindings-v1.schema.json` | `schema` | `1.2` | 111 | `3a5d35dadc65` | —（Schema 本体，`SOUL-20`） |
| 29 | `docs/contracts/schemas/capability-trace-manifest-v1.schema.json` | `schema` | `1.3` | 287 | `65db252311cb` | —（Schema 本体） |
| 30 | `docs/contracts/schemas/sage-operating-scope-v1.schema.json` | `schema` | `1.3` | 25 | `9679657a1136` | —（Schema 本体） |
| 31 | `docs/contracts/schemas/sage-acceptance-ledger-v1.schema.json` | `schema` | `1.3` | 81 | `275e0e372bfd` | —（Schema 本体） |
| 32 | `docs/contracts/schemas/sage-governance-signoff-v1.schema.json` | `schema` | `1.3` | 98 | `4dc751bf14fa` | —（Schema 本体） |
| 33 | `docs/contracts/catalogs/experts-53.v1.json` | `catalog` | `1.3` | 61 | `7f343f2f96b5` | **⚠ 缺校验（`SOUL-27`）** |
| 34 | `docs/contracts/catalogs/duty-slots.v1.json` | `catalog` | `1.3` | 33 | `aa2c7ae8c7b1` | **⚠ 缺校验（`SOUL-27/28`）** |
| 35 | `docs/contracts/catalogs/seller-taxonomy-117.v1.json` | `catalog` | `1.3` | 276 | `54464d2a3875` | **⚠ 缺校验（`SOUL-27/28`）** |
| 36 | `docs/contracts/catalogs/work-packages-138.v1.json` | `catalog` | `1.3` | 27 | `bc932c010c22` | **⚠ 缺校验（`SOUL-16/27`）** |

### 附录 B：`D04-05` 24 条规则 `severity` 完备性逐条审计表

> 真源：[Sage-Native-soul@2442814d | docs/contracts/sage-d04-05-seller-sanitization-v1.json:L9-L206]。实测统计：**缺失 `severity` = 17 条**、`hard_block` = **6 条**、`ui_warning` = **1 条**。

| # | `rule_id` | 类别 (`category`) | `severity` 实态 | 正则 flags | 整改建议（`SOUL-17`） |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 1 | `RULE-STORE-ROUTE-CODE` | `internal_route_and_domain` | **缺失** | `""` | 补 `"hard_block"` |
| 2 | `RULE-DOMAIN-CODE` | `internal_route_and_domain` | **缺失** | `""` | 补 `"hard_block"` |
| 3 | `RULE-SCENARIO-CODE` | `internal_route_and_domain` | **缺失** | `""` | 补 `"hard_block"` |
| 4 | `RULE-BVS-CODE` | `internal_route_and_domain` | **缺失** | `""` | 补 `"hard_block"` |
| 5 | `RULE-CVS-CODE` | `internal_route_and_domain` | **缺失** | `""` | 补 `"hard_block"` |
| 6 | `RULE-KNOWLEDGE-TIER` | `internal_route_and_domain` | **缺失** | `""` | 补 `"hard_block"` |
| 7 | `RULE-WORK-PACKAGE` | `governance_and_work_package` | **缺失** | `""` | 补 `"hard_block"` |
| 8 | `RULE-OPERATING-SCOPE-IDENT` | `internal_route_and_domain` | **缺失** | `""` | 补 `"hard_block"` |
| 9 | `RULE-SPECIALIST-SEAT-ID` | `expert_and_duty_code` | **缺失** | `""` | 补 `"hard_block"` |
| 10 | `RULE-MANAGEMENT-SEAT-ID` | `expert_and_duty_code` | **缺失** | `""` | 补 `"hard_block"` |
| 11 | `RULE-DUTY-SLOT-ID` | `expert_and_duty_code` | **缺失** | `""` | 补 `"hard_block"` |
| 12 | `RULE-PLATFORM-PKG-ID` | `governance_and_work_package` | **缺失** | `""` | 补 `"hard_block"` |
| 13 | `RULE-UNIFIED-DECISION-ID` | `governance_and_work_package` | **缺失** | `""` | 补 `"hard_block"` |
| 14 | `RULE-ARCHITECTURE-GAP-ID` | `governance_and_work_package` | **缺失** | `""` | 补 `"hard_block"` |
| 15 | `RULE-LEGACY-AGENT-BRAND` | `legacy_agent_and_source_repo` | **缺失** | `""` | 补 `"hard_block"` |
| 16 | `RULE-INTERNAL-SOURCE-REPO` | `legacy_agent_and_source_repo` | **缺失** | `"i"` | 补 `"hard_block"` |
| 17 | `RULE-CLEANROOM-RED-SOURCE` | `clean_room_and_customer_asin` | **缺失** | `""` | 补 `"hard_block"` |
| 18 | `RULE-REAL-ASIN-LITERAL` | `clean_room_and_customer_asin` | `hard_block` | `""` | 保留 |
| 19 | `RULE-OFFICIAL-REVIEW-ID` | `governance_and_work_package` | `hard_block` | `""` | 保留 |
| 20 | `RULE-INTERNAL-FLOW-ID` | `internal_route_and_domain` | `hard_block` | `""` | 保留 |
| 21 | `RULE-MGT-SKILL-SLOT-ID` | `expert_and_duty_code` | `hard_block` | `""` | 保留 |
| 22 | `RULE-SOURCE-CATALOG-ID` | `legacy_agent_and_source_repo` | `hard_block` | `""` | 保留 |
| 23 | `RULE-INTERNAL-COST-MICROS` | `internal_protocol_and_billing_metric` | `hard_block` | `""` | 保留 |
| 24 | `RULE-INTERNAL-PROTOCOL-JARGON` | `internal_protocol_and_billing_metric` | `ui_warning` | `""` | 保留 |

### 附录 C：`work-packages-138.v1.json` vs `D-62` 首批 18 包逐条对账表（`SOUL-16`）

> 对比真源：[Sage-Native-soul@2442814d | docs/contracts/catalogs/work-packages-138.v1.json:L7-L26] vs [Sage-Native-soul@2442814d | docs/architecture/sage-decisions-native-agenticos-stable.md:L1970-L1972]。重合 **9 项**（其中 `WP-D03-02` 波次漂移），`JSON` 多出 **9 项**，缺失 `D-62` **9 项**。

| `wp_id` | `JSON` 波次 | `owner_repo` | 对账状态 | 标题（来自 JSON） |
| :--- | :---: | :---: | :---: | :--- |
| `WP-D01-01` | `W1` | `Sanbao` | `MATCH-W1` | 企业租户治理单元与主体上下文 |
| `WP-D01-06` | `W1` | `Sanbao` | `MATCH-W1` | 多渠道经营状态只读聚合（Clean-Room 替代） |
| `WP-D02-01` | `W1` | `Sage-2.0` | **`EXTRA-NOT-IN-D62`** | 六类能力目录与显式缺口治理 |
| `WP-D03-01` | `W1` | `Sanbao` | `MATCH-W1` | 经营事项事件存储与重放内核 |
| `WP-D03-02` | `W1` | `Sanbao` | **`WAVE-DRIFT`（D-62 为 W2）** | 工单交付验收与事项结果复核分离 |
| `WP-D04-01` | `W1` | `Sage-2.0` | **`EXTRA-NOT-IN-D62`** | 工业级图文内容合规审核工作流 |
| `WP-D04-02` | `W1` | `Sage-2.0` | **`EXTRA-NOT-IN-D62`** | 公开评论情绪与 VOC 机会洞察工作流 |
| `WP-D04-03` | `W1` | `Sage-2.0` | **`EXTRA-NOT-IN-D62`** | 跨平台公开市场数据采集工作流 |
| `WP-D04-04` | `W1` | `Sage-2.0` | `MATCH-W1` | 广告归因异动只读诊断工作流 |
| `WP-D04-05` | `W1` | `tri-repo` | `MATCH-W1` | D04-05 卖家面 24 规则零泄漏脱敏门禁 |
| `WP-D05-01` | `W1` | `Sanbao` | **`EXTRA-NOT-IN-D62`** | 3+50 不可变席位 ID 与职责槽映射 |
| `WP-D05-02` | `W2` | `Sanbao` | **`EXTRA-NOT-IN-D62`** | 冷启动三套 [5,5,6] 专家技能包 |
| `WP-D06-01` | `W1` | `Sanbao` | `MATCH-W1` | K0-K8 知识中心与 sage_pack 只读挂载 |
| `WP-D07-01` | `W2` | `Sage-2.0` | **`EXTRA-NOT-IN-D62`** | voc_dataset 受控上传与脱敏校验 |
| `WP-D08-01` | `W1` | `tri-repo` | `MATCH-W1` | AccessPlan / AccessReceipt 协议防火墙与签名挂载 |
| `WP-D08-02` | `W2` | `Sage-2.0` | **`EXTRA-NOT-IN-D62`** | 三权五门 /internal/store-official/ 供给激活闸门 |
| `WP-D09-01` | `W1` | `Sanbao` | **`EXTRA-NOT-IN-D62`** | 四大跨境确定性 BigInt/Decimal 核算器 |
| `WP-D10-01` | `W1` | `tri-repo` | `MATCH-W1` | 端云 Bearer v1.2 / D-69/71/72 鉴权与版本协商 |

**JSON 中缺失的 9 个 `D-62` 权威工作包**：
- **W1 缺失（5 个）**：`WP-D01-02`、`WP-D01-03`、`WP-D03-05`、`WP-D06-02`、`WP-D08-10`
- **W2 缺失（4 个）**：`WP-D03-06`、`WP-D03-07`、`WP-D03-11`、`WP-ST-DISCOVERY`

### 附录 D：`scripts/` 全部 17 个脚本工程健康度矩阵（5,212 LOC）

| 脚本路径 | 行数 | 距 850 行余量 | `constitution-ci` | `pages.yml` | 硬编码 `../Sage` | 引用 `realpathSync` | 核心实测问题 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `scripts/build_pages_site.py` | 245 | 605 | 否 | 是 | 否 | 否 | 漏 `"knowledge"` 子目录（`SOUL-03`） |
| `scripts/check-contracts.mjs` | **832** | **18** | 是 | 否 | 否 | 否 | 逼近 Kander 850 红线（`SOUL-15`） |
| `scripts/check-draft-isolation.mjs` | 122 | 728 | 是 | 否 | 否 | **否** | `/tmp` 软链静默 `rc=0`（`SOUL-02`） |
| `scripts/check-evidence-sync.mjs` | 182 | 668 | 是 | 否 | **是** | 否 | `2026-12-26` 误报炸弹 + 硬编码路径（`SOUL-01/14`） |
| `scripts/check-governance-ledger.py` | 252 | 598 | 是 | 否 | 否 | 否 | 实测 PASS（但 RACI 接受占位符） |
| `scripts/check-release-train.mjs` | 171 | 679 | 是 | 否 | **是** | **否** | `/tmp` 软链静默 `rc=0` + 硬编码路径（`SOUL-02/14`） |
| `scripts/check-trace-chain.mjs` | 672 | 178 | **否** | 否 | **是** | 是（**未用**） | 未入 CI + L655 漏用 + 硬编码路径（`SOUL-02/05/14`） |
| `scripts/contracts/epoch12-checks.mjs` | 322 | 528 | 间接 | 否 | 否 | 否 | 由 `check-contracts.mjs` 调用 |
| `scripts/dev/dev-check.sh` | 38 | 812 | 否 | 否 | **是** | 否 | 硬编码兄弟仓目录名（`SOUL-14`） |
| `scripts/dev/dev-up.sh` | 36 | 814 | 否 | 否 | **是** | 否 | 硬编码兄弟仓目录名（`SOUL-14`） |
| `scripts/dev/verify-pin.mjs` | 148 | 702 | 否 | 否 | 否 | 否 | 供下游消费仓复用 |
| `scripts/gate_soul_constitution.py` | 293 | 557 | 是 | 是 | 否 | 否 | 8-Gate 主入口 |
| `scripts/gates/gate8_semantic.py` | 360 | 490 | 间接 | 间接 | 否 | 否 | L10 docstring 滞留 `130+`（`SOUL-11`） |
| `scripts/generate-evidence-bundle.mjs` | 148 | 702 | 否 | 否 | 否 | 否 | 证据包辅助生成 |
| `scripts/prd_blueprint_parsers.py` | 312 | 538 | 否 | 否 | 否 | 否 | 蓝图解析器 |
| `scripts/soul_gate_checks.py` | 642 | 208 | 间接 | 间接 | 否 | 否 | 锁死 `86` / 漏 `"knowledge"` / 漏表格检查（`SOUL-03/06/11`） |
| `scripts/sync_prd_blueprint_html.py` | 437 | 413 | 否 | 否 | 否 | 否 | Python 3.9 `SyntaxError` + 旧锚点硬编码（`SOUL-04`） |

### 附录 E：`drafts/` 体量结构与 Top-8 大体积文件（总计 58 文件 / 87,916 行 / 18.30 MB）

| 目录 / 代表性大文件 | 文件数 | 总行数 | 占用体积 | 治理建议（`SOUL-15`） |
| :--- | :---: | :---: | :---: | :--- |
| `drafts/analysis/` | 40 | 79,250 | 7.33 MB | 保留文本结论，归档超期中间 JSON |
| `drafts/docs/` | 8 | 2,708 | **10.58 MB** | 被超大 HTML/JSON 撑爆，建议瘦身 |
| `drafts/scripts/` | 9 | 5,927 | 0.39 MB | 与 `scripts/` 职责清晰分离，保留只读 |
| `drafts/contracts/` | 1 | 31 | 0.00 MB | `capability-binding.v2.json` 已转正，可清理 |
| *Top 1* `drafts/docs/sage-design-dual-product-atlas-draft-20261216.html` | 1 | — | **5.31 MB** | 迁往冷归档或 Release Assets |
| *Top 2* `drafts/analysis/tri-repo-master-audit-20261221/sage-tri-repo-war-room-sandbox-uhd.png` | 1 | — | **5.06 MB** | 二进制大图迁出 Git 主分支 |
| *Top 3* `drafts/docs/sage-design-dual-product-trace-draft-20261216.json` | 1 | — | **5.03 MB** | 迁往冷归档或 Release Assets |
| *Top 4–8* 职责槽与能力矩阵草稿及构建脚本 | 5 | — | 1.69 MB | 历史参照保留 |

---

## 12. 复现与只读验证命令清单

本次审计全部实证结论均可在本仓根目录以 **100% 只读** 方式直接复现：

```bash
# 1. 基线与工作区干净度
git rev-parse HEAD && git status --short

# 2. P0-1：复现 check-evidence-sync.mjs 在 2026-12-26 的误报炸弹（预期 rc=1）
node scripts/check-evidence-sync.mjs --check-deadlines-only --today 2026-12-23
node scripts/check-evidence-sync.mjs --check-deadlines-only --today 2026-12-26

# 3. P0-2：复现 3 个 .mjs 在 macOS /tmp 软链下的静默 rc=0 零输出
node /tmp/sage-audit-readonly/Sage-Native-soul/scripts/check-draft-isolation.mjs
node /tmp/sage-audit-readonly/Sage-Native-soul/scripts/check-release-train.mjs
node /tmp/sage-audit-readonly/Sage-Native-soul/scripts/check-trace-chain.mjs --manifest-only
# 对照组：使用物理路径 /private/tmp/... 将正常输出 PASS
node /private/tmp/sage-audit-readonly/Sage-Native-soul/scripts/check-draft-isolation.mjs

# 4. P1：复现 sync_prd_blueprint_html.py 在系统 Python 3.9.6 下的 PEP 263 SyntaxError
python3 --version && python3 scripts/sync_prd_blueprint_html.py --help

# 5. 正向基线：治理台账检查（预期 rc=0 PASS）
python3 scripts/check-governance-ledger.py
```

---

## 13. 审计结语

`Sage-Native-soul v0.3.0` 的**领域模型与核心线协议契约层（`S-M4` PRD 总纲、`S-M5` 六类准入与退出锁、`S-M6` 协议簇）已具备极高的工程水准**，36 份受锁制品 SHA-256 `100%` 严丝合缝，双七维门禁、三权分离、`RG-01..07 / RT-01..05` 双轨拆号、确定性核算与诚实商业边界均堪称标杆。

当前最紧迫的整改优先级非常清晰：
1. **当天止血（`Track-1 P0`）**：修复 `SOUL-01`（`2026-12-26` 定时误报炸弹）与 `SOUL-02`（3 个 `.mjs` 漏用 `realpathSync` 静默假绿）。
2. **下个小版本对齐（`Track-1 P1` + `Track-2 P0`）**：解决 **`SOUL-16`**（`work-packages-138.v1.json` 与 `D-62` 仅 9/18 重合），随后推进 `SOUL-03..11`、`SOUL-17..20`、`SOUL-23/24/27/28` 完成全仓口径一致与 Schema 补严。
3. **长期减负瘦身（`Track-1/2 P2`）**：停止把排期追踪表塞进强阻断契约锁，拆分逼近 850 行的 `check-contracts.mjs` 与 1,057 行的模块详案，将 `drafts/` 中占 84% 体积的 3 个历史静态大文件迁出主分支，让宪法仓回归 **轻盈、唯一、可信** 的单一真源定位。

### 附录 F：正式层 `docs/ → drafts/` 全量命中行级核验台账（37 条 · `SOUL-12`）

> 过滤口径：排除合法 API 路径 `/api/desktop/store/drafts/` 与 `edit-drafts/` 后，`docs/` 下（不含 `blueprint-stable.html` 内嵌快照）共检出 **37 行**含 `drafts/`。其中 **`GITHUB_URL` = 14 行**、**`REL_LINK` = 6 行**（含 `check-draft-isolation.mjs` 豁免文件及跨行/行内混写）、**`TEXT_OR_CODE` = 17 行**（含 3 行 `docs/index.html` 正向隔离声明与若干晋升来源说明，修复时须逐行区分「真实穿透引用」与「合法历史/隔离说明」）。

| 文件与行号 | 命中类型 | 摘录（截断至 72 字符） |
| :--- | :---: | :--- |
| `docs/architecture/sage-decisions-native-agenticos-stable.md:558` | `GITHUB_URL` | `**2026-12-16 生态评审稿整体结构确认（本会话 E75）**：... [《Sage Store 完整规划评审稿》]` |
| `docs/architecture/sage-decisions-native-agenticos-stable.md:560` | `GITHUB_URL` | `**2026-12-16 登记接入契约结构确认（本会话 E76）**：... [《登记与接入契约规格草案》]` |
| `docs/architecture/sage-decisions-native-agenticos-stable.md:562` | `GITHUB_URL` | `**2026-12-16 登记接入字段校验规格确认（本会话 E77）**：... [《登记与接入契约规格草案》]` |
| `docs/architecture/sage-decisions-native-agenticos-stable.md:564` | `GITHUB_URL` | `**2026-12-16 Schema 表达与合成样例认可（本会话 E78）**：... 认可当前[JSON Schema]` |
| `docs/architecture/sage-decisions-native-agenticos-stable.md:1904` | `GITHUB_URL` | `**案例**：以 [2026-12-15《53 席专家能力矩阵草稿》](.../blob/main/drafts/...)` |
| `docs/architecture/sage-decisions-native-agenticos-stable.md:2079` | `TEXT_OR_CODE` | `**决定**：采用建议 A：① 灵魂仓新设稳定区 docs/contracts/ ... 沿用 drafts/docs/...` |
| `docs/architecture/sage-decisions-native-agenticos-stable.md:2081` | `TEXT_OR_CODE` | `**案例**：现行跨产品接口只靠两份散文契约（... drafts/restricted-deploy/...）` |
| `docs/architecture/sage-decisions-native-agenticos-stable.md:2087` | `TEXT_OR_CODE` | `**待确认**：... 首批契约由 drafts/ 迁入 docs/contracts/ 的发布步骤` |
| `docs/architecture/sage-governance-ud-gap-signoff-ledger-stable.md:53` | `GITHUB_URL` | `UD-21 | 来源口径 | P1 | 来源与许可统计分母统一 ...` |
| `docs/contracts/bindings/capability-binding.v2.json:7` | `TEXT_OR_CODE` | `"notes": "W2-01 正式转正自 drafts/contracts/bindings/capability-binding.v2.json"` |
| `docs/contracts/desktop-identity-provisioning-v1.md:15` | `REL_LINK` | `依据 [D-69]...（含 drafts/ 绝对/相对引用上下文）` |
| `docs/contracts/sage-desktop-bearer-v1.schema.json:14` | `TEXT_OR_CODE` | `"source_of_truth": "本文件；散文契约 drafts/restricted-deploy/desktop-bearer-contract.md"` |
| `docs/governance/sage-acceptance-store-access-matrix-stable.md:18` | `GITHUB_URL` | `> **真源**：[D-12 生态决策]...、[登记与接入契约规格](.../blob/main/drafts/...)` |
| `docs/governance/sage-acceptance-store-access-matrix-stable.md:264` | `GITHUB_URL` | `2026-12-18 用户确认首轮三项共用标准 ... [接入规范](.../blob/main/drafts/...)` |
| `docs/governance/sage-acceptance-store-access-matrix-stable.md:273` | `GITHUB_URL` | `2026-12-18 第二轮 Q4～Q9 ... [规范第15章](.../blob/main/drafts/...)` |
| `docs/governance/sage-acceptance-store-access-matrix-stable.md:284` | `GITHUB_URL` | `每类还须覆盖适用 C/H/L 场景 ... 链接至 blob/main/drafts/...` |
| `docs/governance/sage-acceptance-store-access-matrix-stable.md:289` | `GITHUB_URL` | `> 2026-12-18 第三轮 Q10～Q13 ... 链接至 blob/main/drafts/...` |
| `docs/governance/sage-acceptance-store-test-targets-stable.md:188` | `GITHUB_URL` | `- [契约规格第11章](https://github.com/zjgulai/Sage-Native-soul/blob/main/drafts/...)` |
| `docs/governance/sage-acceptance-store-test-targets-stable.md:189` | `GITHUB_URL` | `- [整体规划](https://github.com/zjgulai/Sage-Native-soul/blob/main/drafts/...)` |
| `docs/governance/sage-plan-dual-product-development-stable.md:17` | `GITHUB_URL` | `> **依据**：[设计总章](https://github.com/zjgulai/Sage-Native-soul/blob/main/drafts/...)` |
| `docs/index.html:197` | `TEXT_OR_CODE` | `公开站点与 drafts/ 物理隔离`（正向声明，非泄漏） |
| `docs/index.html:376` | `TEXT_OR_CODE` | `已从 drafts/ 晋升的 Layer 3 正式基线`（正向说明，非泄漏） |
| `docs/index.html:403` | `TEXT_OR_CODE` | `drafts/ 物理隔离 · 宪法门禁守护`（页脚声明，非泄漏） |
| `docs/integration/sage-repo-contribution-pointer-stable.md:46` | `REL_LINK` | `底稿：[sage-design-dual-product-trace-draft-20261216.json](../../drafts/...)` |
| `docs/integration/sage-repo-contribution-pointer-stable.md:62` | `REL_LINK` | `voc-workbench` 条目内含 `drafts/` 历史路径引用 |
| `docs/integration/sage-repo-contribution-pointer-stable.md:160` | `REL_LINK` | `> **发布归一化**：...（原豁免指针文件第 3 处 ref）` |
| `docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md:140` | `TEXT_OR_CODE` | `- 批次 B 六新仓：Sage-Native-soul/drafts/analysis/analysis-batch-b-...` |
| `docs/specs/README.md:15` | `REL_LINK` | `从 drafts/ 晋升的核心正式基线`（晋升说明，非泄漏） |
| `docs/specs/duty-slot-baseline-part-1.md:17` | `REL_LINK` | `> **状态**：已按 [D-60] 正式升格为 Layer 3 ...（含 drafts/ 溯源）` |
| `docs/specs/duty-slot-baseline-part-1.md:46` | `TEXT_OR_CODE` | `matrix_json | drafts/analysis/analysis-expert-capability-matrix-draft-20261215.json` |
| `docs/specs/duty-slot-baseline-part-1.md:47` | `TEXT_OR_CODE` | `matrix_md | drafts/analysis/analysis-expert-capability-matrix-draft-20261215.md` |
| `docs/specs/duty-slot-baseline-part-1.md:78` | `TEXT_OR_CODE` | `- 已将 tmp/expert-capability-matrix-draft.json 复制晋升为 drafts/analysis/...` |
| `docs/specs/duty-slot-baseline-part-1.md:79` | `TEXT_OR_CODE` | `- 已将矩阵生成/校验脚本复制晋升到 drafts/scripts/...` |
| `docs/specs/duty-slot-baseline-part-1.md:80` | `TEXT_OR_CODE` | `- 下一阶段脚本位于 drafts/scripts/ ...` |
| `docs/specs/duty-slot-baseline-part-1.md:81` | `TEXT_OR_CODE` | `- 矩阵草稿的机器可读路径指针已从 tmp/ 更新为 drafts/analysis/` |
| `docs/specs/duty-slot-baseline-part-4.md:211` | `TEXT_OR_CODE` | `- 本草案由 python3 drafts/scripts/build-duty-slot-baseline-draft.py 生成` |
| `docs/specs/sage-duty-slot-baseline-stable.md:15` | `TEXT_OR_CODE` | `从 drafts/analysis/ 正式晋升为 Layer 3 稳定规范`（晋升说明，非泄漏） |
