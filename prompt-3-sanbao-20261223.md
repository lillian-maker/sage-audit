# 仓 3/3：`Sanbao`（`Sage.app` macOS 桌面经营主场仓）Stage 2 执行提示词

> 适用仓库：`https://github.com/zjgulai/Sanbao`（**防混淆铁律**：远端必为 `zjgulai/Sanbao`，严禁误认历史旧 `Sage` 仓；基线 `main @ aa53fb8d4d00021e872fd952a5c31e2180ac4119`，当前 `contracts-pin`: `Epoch 1.3 / 049ea001141b409ede03a11242c32ca57ab09bc6`）
> 审计真源：`/Users/ll/Documents/Sage/Sage三仓/soul-constitutional-audit-20261223.md` ｜ `/Users/ll/Documents/Sage/Sage三仓/soul-constitutional-findings-20261223.json`
> 跨仓依赖：除 `AUDIT-003` 依赖 GA 实测回执、Stage B 刷锁依赖 `Sage-Native-soul` 外，其余修复（Stage A）均可立即独立执行。

---

## Step 0：启动即向我确认（未获回复前禁止修改争议项）

第一轮先只读核验 `zjgulai/Sanbao` `main` 是否越过 `aa53fb8d`，并拉取 `origin/feat/store-workflows`（`e9f9e686`）差异摘要；然后向我逐项确认 **`SB-Q1`～`SB-Q4`**（支持我回复 **“全部按推荐”** 或 **“SB-Q1=A, 其余推荐”**）：

1. **`SB-Q1` · `AUDIT-003`（P0）· `README.md` 公开发布与更新 feed 声明**
   - 冲突：`README.md:L133,L177,L193` 声明“公开下载入口、自动更新分发渠道尚未确认”（`L189` 另列云商务生产验收待完成），而 `Sage-2.0` 下载页已展示 `0.2.11` 并请求 `/releases/latest-mac.json`。
   - **A**：已收到 `Sage-2.0` `/releases/` 线上 `HTTP 206` 与公证装订回执 → 更新 `README.md` 与 `wave-s3-dynamic-version-and-readme-guard.spec.ts`。
   - **B（推荐，若暂无正式回执）**：保持 `README.md` 保守声明不动，等待 Wave S4 典礼闭环后再改。
   - 未确认默认（Fail-Closed）：选 B。
2. **`SB-Q2` · `AUDIT-017`（P1）· `GATE-ADM-7D` 实施粒度**
   - **A（推荐）**：本轮按 `docs/evidence/dev-00/WP-D08-10.md` 实装最小可测试的 `CapabilityFactRecord` 静态供给准入七维台账与官方源 pin 校验器 + 负向测试（保持独立签认前不擅自把 `status` 改为已签认）。
   - **B**：仅补充设计契约桩与测试脚手架，留待后续 Sprint 实现。
   - 未确认默认（Fail-Closed）：选 A。
3. **`SB-Q3` · `AUDIT-007`（P1）· 活跃未合并分支 `origin/feat/store-workflows @ e9f9e686`**
   - 3 commits / 47 files（+4665/-49：D5.1–D5.6 Store UI）：仅输出差异审查报告 `[A-推荐]` / 变基合入 `[B]` / 归档关闭 `[C]`（默认 A）。
4. **`SB-Q4` · Git 推送模式 & Stage B 刷锁参数**
   - 干净克隆目录：`/Users/ll/Documents/Sage/Sage三仓/work/Sanbao`，切分支 `fix/stage2-audit-20261223`，允许 push 分支开 PR `[A-推荐]` / 仅本地 commit `[B-默认]`（**严禁直推 `main`**）。
   - 若要同步执行 Stage B 刷锁，请我同时提供 `Sage-Native-soul` 产出的 `<NEW_SOUL_COMMIT_SHA>` 与 `<NEW_SOUL_PIN_SHA256>`（未提供则保持 `049ea001`）。

---

## 环境与红线
- macOS 联网 `git` 前缀：`https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 GIT_TERMINAL_PROMPT=0 git -c credential.helper=`
- **严禁触碰**既有本地脏工作区 `/Users/ll/Documents/Sage/Sanbao`（`lillian-maker` fork，5 行改动）与 `/tmp/sage-audit-readonly/`。
- 不得破坏已 PASS 底座：`36/36` 契约锁、`94` 份 `SKILL.md`（0 正向 `202`）、`53` 不可变专家（0 正向 `specialist-seat-*`）、`GATE-RUN-7D`、`24/24` `D04-05` 运行管道、四大核算器（`4/4`、`7` 币种、`7 正 + 7 反`）、`AccessPlan` 4 态与 `NA-11` MGT 交互顾问边界。
- 改前必读原文件确认行号；小步提交并标注 `AUDIT-XXX`。

---

## Stage A（可立即独立执行 · 不改 `contracts-pin.json`）

1. **`AUDIT-017`（P1 · 补齐 `GATE-ADM-7D` 半边缺口）**
   - 文件：`apps/sage-shell/src/security/capability-registry.ts`（`L708-L825`）、`apps/sage-shell/src/domain/access-plan-contracts.ts`（`L259-L268`）、`docs/evidence/dev-00/WP-D08-10.md`（`L1-L26`）
   - 动作：按 `SB-Q2` 实现 `CapabilityFactRecord` 静态供给准入七维台账与官方源 pin 校验器（与 `GATE-RUN-7D` 运行态七维显式分离，拒绝单布尔混同），补齐正负向单元测试，并在未完成独立书面签认前保持 `WP-D08-10.md` 真实状态。
2. **`AUDIT-014`（P1 · 修复 Stitch 27 界面契约 3 项内部漂移）**
   - 文件：`docs/specs/2026-12-12-stitch-27-surface-contract.json`（`L15-L33,L95-L105`）、`scripts/gates/stitch-baseline-integrity.mjs`（`L42-L55`）
   - 动作：① `authority[1]` 从旧项目 `9802098687329149060` 同步至 `11167952065278097692`（`SageOS_APP_V2.0`）；② `sidebar.stitchHitsNote` 分母从 `133` 更新至 `158`（`148` App 屏，并注明 `baseline/2.7` `158` + `screens/` `2` 历史文件 = `160`）；③ 核对对齐本地 `apps/sage-shell/DESIGN.md` 与线上 `designMdSha256`（`a6462243...`）。
3. **`AUDIT-015`（P1 · 知识中心 `6×4` 正交矩阵说明）**：在 `README.md` 与知识中心文档中明示 `Sanbao` 互斥单选 6 层归属隔离轴（`knowledge-ownership-view.tsx:L1-L40`）与 Soul `D-54` 4 层资产成熟度轴正交互补（`D-87.5`）。
4. **`AUDIT-018`（P1 · `ADR-0687` 替代注记）**：为 `docs/adr/ADR-0687.md`（`L58-L70`）D5 增补替代注记（说明原 `18 项契约 / ce84a87d / 18 条禁词` 已被现行 `36 项 @ 049ea001 / 24 条规则` 替代）。
5. **`AUDIT-025`（P2 · 重放深度与脱敏负测补强）**
   - 文件：`apps/sage-shell/test/wave-f8-cleanmac-spawn-and-soul-rg07-replay.spec.ts`（`L653-L722`）、`apps/sage-shell/test/matter-event-replay-contract.spec.ts`（`L200-L306`）、`apps/sage-shell/src/domain/seller-sanitization-pipeline.ts`（`L72-L240`）
   - 动作：新增基于生产 `ledger-v1.sqlite3` Schema 的 `RG-01..07` 与 `RT-02..05` 运行时重放用例；补齐 URL 内嵌内部 token 与文件导出/窗口标题脱敏负向用例（核查 `INLINE_URL_RE` 与 `isStructuralSellerPayloadKey` 豁免边界）。
6. **`AUDIT-026`（P2 · 核算器笔记与试点任务口径纠偏）**
   - 将 `docs/notes/implemented/architecture/2026-12-19-w2-deterministic-calculators-and-cold-start-skills.md`（`L18-L34`）中的 `6 正 + 7 反` 更正为 `7 正 + 7 反`（含 `calc-margin-jpy-zero-exponent`）；
   - 显式标注 `docs/eval/pilot-seat-tasks.v1.json` 为 `20` 条试点任务，不可混称为 `D-86 #1` 规定的 `36` 例（`9 槽 × 4 例`）fixture。
7. **`AUDIT-028`（P2 下游依赖）**：检查 `docs/evidence/dev-00/WP-D01-06.md`（`L1-L11`）YAML 头；若缺失 `signoff_mode: verified-written` 且确已完成独立书面复验，按实补齐并回传 Soul 刷新 GA 表 ②。
8. **`AUDIT-003`（P0 · 按 `SB-Q1`）**：仅在确认 `SB-Q1=A` 且收到真实 `HTTP 206` 与公证回执时修改 `README.md`（`L133,L177,L189,L193`）与 `wave-s3-dynamic-version-and-readme-guard.spec.ts`。
9. **`AUDIT-007`（P1 · 按 `SB-Q3`）**：对 `origin/feat/store-workflows`（`e9f9e686`）产出差异审查报告或按授权处理。

---

## Stage B（须等 `Sage-Native-soul` 发布 `Epoch 1.4` 后执行）
1. 将 `contracts-pin.json` 同步升级至 `<NEW_SOUL_COMMIT_SHA>` 与 `<NEW_SOUL_PIN_SHA256>`（`contract_epoch: "1.4"`）。
2. 如 `D04-05` 规则集补齐了前 17 条 `"severity": "hard_block"`，同步复跑脱敏规则对账测试。

---

## 复验与回执要求
1. 跑通：`verify-pin.mjs`、`stitch-baseline-integrity.mjs`、`deterministic-calculators-contract.spec.ts`、24 规则脱敏测试、`WP-D08-10` 门禁测试、`RG-01..07 / RT-01..05` 重放测试及 `wave-s3-dynamic-version-and-readme-guard.spec.ts`（如有改 README）。
2. 输出本仓涉及的 `AUDIT-*` 状态表、commit SHA、测试命令与通过结果、`git status --short` 及 `contracts-pin.json` 哈希。
