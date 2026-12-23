# Sage Audit（三仓宪法级与运行时实战审计归档）

本仓库存放 `2026-12-23` 完成的 Sage 三仓三批只读审计产出（Round 1 宪法静态对账 + Round 2 `v0.3.0 GA` 全链路运行时红队 + 二阶四桶分治深度审计），以及面向各仓独立 AI 会话执行的 Stage 2 分仓修复提示词。

## 三仓最新审计基线（`v0.3.0 GA` · `2026-12-23`）

| 仓库 | 权威远端 | Round 1 基线 | Round 2 / 分治审计基线（`v0.3.0 GA`） | 当前 `contracts-pin.json` |
| :--- | :--- | :--- | :--- | :--- |
| `Sage-Native-soul` | https://github.com/zjgulai/Sage-Native-soul | `0eb423d` | `2442814d557ea779995cb78580d62234d71e4603` (`2442814d`) | `Epoch 1.3` / `049ea001141b409ede03a11242c32ca57ab09bc6` |
| `Sage-2.0` | https://github.com/zjgulai/Sage-2.0 | `1766fbd` | `cc834664217a1213f321b779b1667f783db3b1b4` (`cc834664`) | `Epoch 1.3` / `049ea001141b409ede03a11242c32ca57ab09bc6` |
| `Sanbao` | https://github.com/zjgulai/Sanbao | `aa53fb8d` | `d634ccfde7cdfa5a132ea54b35274d8a20d7a91a` (`d634ccfd`) | `Epoch 1.3` / `049ea001141b409ede03a11242c32ca57ab09bc6` |

## 1. 二阶四桶分治深度审计（推荐最新执行真源 · `audit-r2-20261223/`）

| 文件 | 范围与内容 |
| :--- | :--- |
| [`audit-r2-20261223/01-repo-soul-audit.md`](./audit-r2-20261223/01-repo-soul-audit.md) | 分仓 1：`Sage-Native-soul` 独立审计（`SOUL-01..22`：Track-1 15 / Track-2 7） |
| [`audit-r2-20261223/02-repo-sage-2.0-audit.md`](./audit-r2-20261223/02-repo-sage-2.0-audit.md) | 分仓 2：`Sage-2.0` 独立审计（`STORE-01..24`：P0 7 / P1 13 / P2 4） |
| [`audit-r2-20261223/03-repo-sanbao-audit.md`](./audit-r2-20261223/03-repo-sanbao-audit.md) | 分仓 3：`Sanbao` 独立审计（`SANBAO-01..22`：P0 5 / P1 9 / P2 8，含 8 导航面真态评级） |
| [`audit-r2-20261223/04-holistic-tri-repo-audit.md`](./audit-r2-20261223/04-holistic-tri-repo-audit.md) | 整体协同：三仓跨端接缝与锁步作战表（`XREPO-01..14`：C0 6 / C1 6 / C2 2，Batch 1→4） |
| [`audit-r2-20261223/05-segmented-findings-and-actions.json`](./audit-r2-20261223/05-segmented-findings-and-actions.json) | 严格四桶 MECE 机器可读动作清单（`SOUL/STORE/SANBAO/XREPO` 与 01–04 1:1 对齐） |

## 2. Round 2 全链路运行时红队审计（`v0.3.0 GA`）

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

## 推荐执行顺序（详见 `04-holistic-tri-repo-audit.md §7.2`）

1. **Batch 1（零耦合并行）**：三仓各自按 `01`（`SOUL-01..15`）、`02`（`STORE-01..24`）、`03`（`SANBAO-01..22`）独立修复（优先处理 `SOUL-01` 的 `2026-12-26` CI 误报炸弹）。
2. **Batch 2（Soul 先手升契约）**：`Sage-Native-soul` 落盘 `SOUL-16..22` 及 6 份新增运行时物理契约，签发 `Epoch 1.4`。
3. **Batch 3（双端刷锁联调）**：`Sage-2.0` 与 `Sanbao` 锁步重钉并闭合 `XREPO-01..14`。
4. **Batch 4（真机真钱人工演练）**：去 mock Keychain、PSP ±10s 时钟偏移、A→B 切号吊销、`store.sagegogo.com` MCP 握手、`sage://` 冷启动。
