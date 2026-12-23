# 仓 2/3：`Sage-2.0`（官网 + Store V2 + Django 商业/治理后端）Stage 2 执行提示词

> 适用仓库：`https://github.com/zjgulai/Sage-2.0`（基线 `main @ 1766fbd55a5a3b9cb98475e3ff9a7d2ac2e63827`，当前 `contracts-pin`: `Epoch 1.3 / 049ea001141b409ede03a11242c32ca57ab09bc6`）
> 审计真源：`/Users/ll/Documents/Sage/Sage三仓/soul-constitutional-audit-20261223.md` ｜ `/Users/ll/Documents/Sage/Sage三仓/soul-constitutional-findings-20261223.json`
> 跨仓依赖：非契约修复（Stage A）可独立立即执行；**刷锁 `contracts-pin.json` 与 `D-88` 契约代码（Stage B）须等 `Sage-Native-soul` 输出 `D-88` 及新的 `<NEW_SOUL_COMMIT_SHA>` / `<NEW_SOUL_PIN_SHA256>`**。

---

## Step 0：启动即向我确认（未获回复前禁止修改争议项）

第一轮先只读检查 `zjgulai/Sage-2.0` `main` 是否越过 `1766fbd`，并拉取 `origin/fix/credits-min-30`（`da872d7d`）的只读差异摘要；然后向我逐项确认 **`ST-Q1`～`ST-Q6`**（支持我回复 **“全部按推荐”** 或 **“ST-Q1=B, 其余推荐”**）：

1. **`ST-Q1` · `AUDIT-001`（P0）+ `AUDIT-024`（P2）· `OperatingScope` 非同构**
   - 冲突：`backend/store_operating_scope.py:L16-L50` 与 `web-store/src/lib/scope-validator.ts:L1-L47` 为 `brand×market×channel×product×period×campaign`（9 渠道），而 Soul Schema 为 `market×channel×site×brand×category×sku_scope`（8 渠道含 `multi_channel`）。
   - **A（推荐）**：等 `D-88.1` 按双层解耦映射（保留现有执行域并加 `StoreExecutionScope` 映射层）；本轮先补齐 Python 与 TS 自身 4 项规则对等性（`ISO_3166_ALPHA2_MARKETS`、`MAX_DATE_SPAN_DAYS=732`、`_SENSITIVE_TOKEN_RE`、日历日期校验）并修 `00-MASTER-PLAN.md:L25` 旧路径。
   - **B**：迁移 Python + TS 校验器至 Soul 六维字段与枚举。
   - 未确认默认（Fail-Closed）：仅修 `00-MASTER-PLAN.md:L25` 旧路径，不改运行时元组语义。
2. **`ST-Q2` · `AUDIT-016`（P1）· `Tenant / TenantMembership / OrgUnit` 三表**
   - **A（推荐）**：维持 `backend/desktop_billing.py:L25-L61` 当前 `BillingAccount.pk` 投影，待 `D-88.2` 明确推迟至 `R-Wave-4`。
   - **B**：新增 `0027` expand-only 迁移创建三表与可空 `BillingAccount.tenant_id`。
   - 未确认默认（Fail-Closed）：不执行数据库迁移。
3. **`ST-Q3` · `AUDIT-022`（P2）· `D-69` `phone_verified=True`**
   - **A**：等待 `D-88.3` 追认纳入契约，保持 `backend/desktop_auth.py:L314-L360` 现状。
   - **B（推荐）**：收紧 `backend/desktop_auth.py:L314-L360` 仅允许 `email_verified=True`，其余回退 browser-first。
   - 未确认默认（Fail-Closed）：保持登录代码只读不动。
4. **`ST-Q4` · `AUDIT-003`（P0）· `pages/download.html` `0.2.11` 口径**
   - **A**：若已有线上 `/releases/latest-mac.json` & DMG 的 `HTTP 206` 与公证回执，保持 `download.html` 正式下载文案并把回执交给 Soul 与 `Sanbao`。
   - **B（推荐，若暂无 `HTTP 206` 回执）**：在 `pages/download.html` 加注“受控体验 / Wave S4 正式切流前”边界提示。
   - 未确认默认（Fail-Closed）：按 B 加注保守边界提示。
5. **`ST-Q5` · `AUDIT-007`（P1）· 活跃未合并分支 `origin/fix/credits-min-30 @ da872d7d`**
   - 仅输出差异审查报告 `[A-推荐]` / 变基合入 `[B]` / 归档关闭 `[C]`（默认 A）。
6. **`ST-Q6` · Git 推送模式 & Stage B 刷锁参数**
   - 干净克隆目录：`/Users/ll/Documents/Sage/Sage三仓/work/Sage-2.0`，切分支 `fix/stage2-audit-20261223`，允许 push 分支开 PR `[A-推荐]` / 仅本地 commit `[B-默认]`（**严禁直推 `main`**）。
   - 若要同步执行 Stage B 刷锁，请我同时提供 `Sage-Native-soul` 产出的 `<NEW_SOUL_COMMIT_SHA>` 与 `<NEW_SOUL_PIN_SHA256>`（未提供则跳过刷锁，保持 `049ea001`）。

---

## 环境与红线
- macOS 联网 `git` 前缀：`https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 GIT_TERMINAL_PROMPT=0 git -c credential.helper=`
- **严禁触碰**既有本地脏工作区 `/Users/ll/Documents/Sage/Sage-2.0`（`lillian-maker` fork，177 行未提交改动）与 `/tmp/sage-audit-readonly/`。
- 不得破坏已 PASS 底座：`36/36` 契约锁、`52/70/72` 公开路由、`32` 跳转桥、`/internal/store-official/` 三权隔离、`store.sagegogo.com` 4 条 MCP/OAuth 路由、后端 `24/24` `D04-05`、`AccessPlan` 4 态、`0002` 与 `0026` 迁移。
- 改前必读原文件确认行号；小步提交并标注 `AUDIT-XXX`。

---

## Stage A（可立即独立执行 · 不改 `contracts-pin.json`）

1. **`AUDIT-013`（P1 · 前端 `sanitization.ts` 仅 6 条粗规则）**
   - 文件：`web-store/src/lib/sanitization.ts`（`L41-L81`）、`backend/store_v2_serializers.py`（`L38-L72`）及 Gate 4 配置
   - 动作：同步升级 `web-store/src/lib/sanitization.ts` 对齐 Soul `sage-d04-05-seller-sanitization-v1.json` 全部 24 条规则（若定位确为客户端 PII 预检，须补显式禁用边界注释与单测防止误用为全量脱敏）；在 Gate 4 / `web-store` 单测增加前端规则集与 Soul JSON 对账测试。
2. **`AUDIT-024`（P2 · 路径勘误与 Py/TS 规则对等）**
   - 文件：`docs/store-refactor/00-MASTER-PLAN.md`（`L25`）、`web-store/src/lib/scope-validator.ts`（`L43-L101`）、`backend/store_operating_scope.py`
   - 动作：将 `00-MASTER-PLAN.md:L25` 的 `web-store/src/lib/operating-scope.ts` 修正为 `web-store/src/lib/scope-validator.ts`；若 `ST-Q1=A`，补齐 TS 侧缺失的 4 项规则与双端共享测试向量。
3. **`AUDIT-019`（P1 · 商业开关说明与夹具对齐）**
   - 文件：`backend/settings.py`（`L175-L221`）、`backend/commerce/fixtures/billing_products_2026_12.json`（`L1-L45`）
   - 动作：补充代码安全默认 `False` vs `/run/secrets/billing_sales.json` 运行时覆写的清晰说明文档；确认并记录 `credits_quantity` 字符串 vs 整数、点数包 `billing_cycle: ""` vs `"one_time"` 及缺失 `enterprise`（`custom_offline`）占位行的迁移方案（与 Soul 注册表同步变更）。
4. **`AUDIT-027`（P2 · Nginx 分叉与离线审核台 demo 回退）**
   - 文件：`drafts/restricted-deploy/store-nginx.conf`（`L1-L40`）、`drafts/restricted-deploy/prod-20261107/nginx-sagegogo.conf`（`L104-L173`）、`web-store/src-internal/components/OfficialReviewDesk.tsx`（`L25-L41`）
   - 动作：在 `store-nginx.conf` 头部明示弃用/仅本地联调定位并指向权威 `nginx-sagegogo.conf`；将 `DEMO_STAFF_ACTORS` 严格限制在显式开发模式 flag 下，禁止生产 API 失败时静默回退至演示角色。
5. **`AUDIT-023`（P2 · `D-71` 过渡时钟跟踪）**：在发布日历/部署文档显式追踪 `2027-03-21` 前切至 `DESKTOP_GOVERNANCE_WRITE_SCOPE_STRICT=True`（见 `backend/desktop_governance/api.py:L91-L125`）。
6. **`AUDIT-003`（P0 · 按 `ST-Q4`）**：按确认更新 `pages/download.html` 边界提示（或整理线上 `/releases/` `HTTP 206` 实测证据包给 Soul / `Sanbao`）。
7. **`AUDIT-007`（P1 · 按 `ST-Q5`）**：对 `origin/fix/credits-min-30`（`da872d7d`）产出差异审查报告或按授权处理。

---

## Stage B（须等 `Sage-Native-soul` 完成 `D-88` / `Epoch 1.4` 刷锁后执行）
1. 按 `D-88` 拍板结果落地：`AUDIT-001`（`OperatingScope` 映射层或迁移 + `backend/desktop_contract_tests.py` 消费测试）、`AUDIT-016`（如需则加 `0027` expand-only 迁移）、`AUDIT-022`（如需则收紧 `desktop_auth.py`）、`AUDIT-019`（夹具 Schema 对齐）。
2. 将 `contracts-pin.json` 同步升级至 `Epoch 1.4`（`<NEW_SOUL_COMMIT_SHA>` 与 `<NEW_SOUL_PIN_SHA256>`）。

---

## 复验与回执要求
1. 跑通：`verify-pin.mjs`、`scripts/gate.sh quick`（如环境支持跑 `full`）、`backend/desktop_contract_tests.py`、`web-store` 脱敏/路由测试（及文件型 SQLite 测试 DB 回归）。
2. 输出本仓涉及的 `AUDIT-*` 状态表、commit SHA、测试命令与通过结果、`git status --short` 及 `contracts-pin.json` 哈希。
