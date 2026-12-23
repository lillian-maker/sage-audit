# Sage Audit（Contract Epoch 1.3 三仓宪法级只读对账审计）

本仓库存放 `2026-12-23` 完成的 Sage 三仓宪法级只读审计产出，以及面向各仓独立 AI 会话执行的 Stage 2 分仓修复提示词。

## 三仓审计基线（`2026-12-23`）

| 仓库 | 权威远端 | 审计基线 `main` HEAD | 当前 `contracts-pin.json` |
| :--- | :--- | :--- | :--- |
| `Sage-Native-soul` | https://github.com/zjgulai/Sage-Native-soul | `0eb423ddf95b8e820e508d2dc389cebda023f094` (`0eb423d`) | `Epoch 1.3` / `049ea001141b409ede03a11242c32ca57ab09bc6` |
| `Sage-2.0` | https://github.com/zjgulai/Sage-2.0 | `1766fbd55a5a3b9cb98475e3ff9a7d2ac2e63827` (`1766fbd`) | `Epoch 1.3` / `049ea001141b409ede03a11242c32ca57ab09bc6` |
| `Sanbao` | https://github.com/zjgulai/Sanbao | `aa53fb8d4d00021e872fd952a5c31e2180ac4119` (`aa53fb8d`) | `Epoch 1.3` / `049ea001141b409ede03a11242c32ca57ab09bc6` |

## 文件清单

| 文件 | 说明 |
| :--- | :--- |
| [`soul-constitutional-audit-20261223.md`](./soul-constitutional-audit-20261223.md) | Stage 1 三仓宪法级只读对账审计总报告（维度 A–F 对账表、锚点与治理裁决） |
| [`soul-constitutional-findings-20261223.json`](./soul-constitutional-findings-20261223.json) | 机器可读问题清单（`AUDIT-001`～`AUDIT-029`：`P0: 3 / P1: 18 / P2: 8`） |
| [`prompt-1-sage-native-soul-20261223.md`](./prompt-1-sage-native-soul-20261223.md) | 仓 1/3：`Sage-Native-soul` Stage 2 独立执行提示词（含交互式 `S-Q1`～`S-Q6`） |
| [`prompt-2-sage-2.0-20261223.md`](./prompt-2-sage-2.0-20261223.md) | 仓 2/3：`Sage-2.0` Stage 2 独立执行提示词（含交互式 `ST-Q1`～`ST-Q6`） |
| [`prompt-3-sanbao-20261223.md`](./prompt-3-sanbao-20261223.md) | 仓 3/3：`Sanbao` Stage 2 独立执行提示词（含交互式 `SB-Q1`～`SB-Q4`） |

## 推荐执行顺序

1. 三仓 **Stage A**（零契约哈希改动）可并行启动；`Sage-Native-soul` 的 `AUDIT-004`（定时 CI 假阳风险）建议在 `2026-12-25` 前优先合入。
2. 如确认升级 **Contract Epoch 1.4**，先完成 `Sage-Native-soul` **Stage B** 并取得新的 `<NEW_SOUL_COMMIT_SHA>` 与 `<NEW_SOUL_PIN_SHA256>`，再推进 `Sage-2.0` 与 `Sanbao` **Stage B** 刷锁。
