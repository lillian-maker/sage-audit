# Sage Audit（三仓宪法级与运行时实战审计归档）

本仓库存放 `2026-12-23` 完成的 Sage 三仓三批只读审计产出（Round 1 宪法静态对账 + Round 2 `v0.3.0 GA` 全链路运行时红队 + **二阶 37 模块 × 双方向［面向用户功能 + 面向产品研究］四桶分治代码级深度重审**），以及面向各仓独立 AI 会话执行的 Stage 2 分仓修复提示词。

## 三仓最新审计基线（`v0.3.0 GA` · `2026-12-23`）

| 仓库 | 权威远端 | Round 1 基线 | 最新审计基线（`v0.3.0 GA`） | 当前 `contracts-pin.json` |
| :--- | :--- | :--- | :--- | :--- |
| `Sage-Native-soul` | https://github.com/zjgulai/Sage-Native-soul | `0eb423d` | `2442814d557ea779995cb78580d62234d71e4603` (`2442814d`) | `Epoch 1.3` / `049ea001141b409ede03a11242c32ca57ab09bc6` |
| `Sage-2.0` | https://github.com/zjgulai/Sage-2.0 | `1766fbd` | `cc834664217a1213f321b779b1667f783db3b1b4` (`cc834664`) | `Epoch 1.3` / `049ea001141b409ede03a11242c32ca57ab09bc6` |
| `Sanbao` | https://github.com/zjgulai/Sanbao | `aa53fb8d` | `d634ccfde7cdfa5a132ea54b35274d8a20d7a91a` (`d634ccfd`) | `Epoch 1.3` / `049ea001141b409ede03a11242c32ca57ab09bc6` |

> 契约锁总指纹：`soul_pin_sha256 = 71f2bad97411e2b581f97076f45f273c3c78aa4d4b71697354975ad5d8a85567`（36/36 SHA-256 校验通过）。

## 1. 37 模块 × 双方向代码级深度重审（最新权威真源 · `audit-r2-20261223/`）

已覆盖 **全部 37 个 MECE 模块**（每模块均包含 **① 面向用户功能**［调用链/状态机/容错/安全/真态评级］与 **② 面向产品研究**［跨境卖家 JTBD/心智负担/领域建模/演进取舍］双方向审查），共计 **6,754 行 / 781 KB / 1,744 条已核验源码行号锚点 / 136 项四桶隔离问题**（`0` 破损锚点、`0` 跨仓混放）。

| 文件 | 规模 | 模块范围 | 专属分桶与统计 |
| :--- | :--- | :--- | :--- |
| [`audit-r2-20261223/01-repo-soul-audit.md`](./audit-r2-20261223/01-repo-soul-audit.md) | 762 行 / 108 KB | `S-M1..S-M8`（8 模块） | **`SOUL-01..30`**（30 项：Track-1 × 19 / Track-2 × 11；`P0: 3, P1: 17, P2: 10`；`138` 锚点） |
| [`audit-r2-20261223/02-repo-sage-2.0-audit.md`](./audit-r2-20261223/02-repo-sage-2.0-audit.md) | 1,210 行 / 177 KB | `W-M1..W-M11`（11 模块） | **`STORE-01..42`**（42 项：`P0: 11, P1: 22, P2: 9`；前端 19 / 后端 17 / 部署网关 CI 6；`511` 锚点） |
| [`audit-r2-20261223/03-repo-sanbao-audit.md`](./audit-r2-20261223/03-repo-sanbao-audit.md) | 1,230 行 / 223 KB | `D-M1..D-M12`（12 模块） | **`SANBAO-01..46`**（46 项：`P0: 10, P1: 18, P2: 18`；核心运行时 21 / 安全打包 UX 18 / 页面接线 7；`539` 锚点） |
| [`audit-r2-20261223/04-holistic-tri-repo-audit.md`](./audit-r2-20261223/04-holistic-tri-repo-audit.md) | 871 行 / 136 KB | `H-S1..H-S6`（6 接缝） | **`XREPO-01..18`**（18 项：`C0: 7, C1: 9, C2: 2`；含 `Batch 1 → Batch 4`、4 张 Mermaid 时序图与 8 份新契约提案；`240` 锚点） |
| [`audit-r2-20261223/05-segmented-findings-and-actions.json`](./audit-r2-20261223/05-segmented-findings-and-actions.json) | 2,681 行 / 137 KB | `37/37` 模块摘要矩阵 | 严格四桶 MECE 机读清单（`136/136` `touches_contract_hash` 与 `related_action_ids` 1:1 对齐；`316` 锚点） |

## 2. Round 2 全链路运行时红队审计（`v0.3.0 GA` · 历史基线归档）

| 文件 | 说明 |
| :--- | :--- |
| [`sage-product-runtime-audit-20261223-r2.md`](./sage-product-runtime-audit-20261223-r2.md) | 五大穿透链实战红队报告（`RT-001..048`：S0 8 / S1 30 / S2 10，含 32 行真态评级矩阵与反向校准） |
| [`sage-product-runtime-findings-20261223-r2.json`](./sage-product-runtime-findings-20261223-r2.json) | 机器可读运行时问题清单与 `surface_maturity_matrix` |

## 3. Round 1 宪法级静态对账与 Stage 2 分仓提示词

| 文件 | 说明 |
| :--- | :--- |
| [`soul-constitutional-audit-20261223.md`](./soul-constitutional-audit-20261223.md) | Round 1 静态宪法级对账总报告（基线 `0eb423d / 1766fbd / aa53fb8d`） |
| [`soul-constitutional-findings-20261223.json`](./soul-constitutional-findings-20261223.json) | 机器可读问题清单（`AUDIT-001..029`：P0 3 / P1 18 / P2 8） |
| [`prompt-1-sage-native-soul-20261223.md`](./prompt-1-sage-native-soul-20261223.md) | 仓 1/3：`Sage-Native-soul` Stage 2 独立执行提示词（含交互式 `S-Q1`～`S-Q6`） |
| [`prompt-2-sage-2.0-20261223.md`](./prompt-2-sage-2.0-20261223.md) | 仓 2/3：`Sage-2.0` Stage 2 独立执行提示词（含交互式 `ST-Q1`～`ST-Q6`） |
| [`prompt-3-sanbao-20261223.md`](./prompt-3-sanbao-20261223.md) | 仓 3/3：`Sanbao` Stage 2 独立执行提示词（含交互式 `SB-Q1`～`SB-Q4`） |

## 推荐执行顺序（详见 `04-holistic-tri-repo-audit.md` Batch 总编排表）

1. **Batch 1（零耦合并行）**：三仓各自按 `01`（Track-1：`SOUL-01..15, SOUL-23..26`）、`02`（`STORE-01..42`）、`03`（`SANBAO-01..46`）独立修复（优先清零 `SOUL-01` `2026-12-26` CI 误报炸弹与三仓全部 24 项单仓 `P0`）。
2. **Batch 2（Soul 先手升契约）**：`Sage-Native-soul` 落盘 Track-2（`SOUL-16..22, SOUL-27..30`）及 8 份新增运行时物理契约，签发 `Epoch 1.4`。
3. **Batch 3（双端刷锁联调）**：`Sage-2.0` 与 `Sanbao` 锁步重钉并闭合 `XREPO-01..18`（7 `C0` / 9 `C1` / 2 `C2`）。
4. **Batch 4（真机真钱人工演练）**：去 mock Keychain、PSP ±10s 时钟偏移、账号注销/切号吊销、`store.sagegogo.com` MCP 握手、`sage://` 冷启动。
