<!-- hoson · Threnos Games -->
```
ᚺ ᛟ ᛊ ᛟ ᚾ   ░▒▓  h o s o n  ▓▒░   Threnos Games
ᚺᛟᛊᛟᚾ ░ ᚢ ░ ᚢᚡ ░ ⚡ ♨ ≋ ◴ ▓ ⟁ ↺ ⌬ ░ 1 0 1 1 ░ GA106 ░ 0 1 1 0
```

# ᚺᛟᛊᛟᚾ ░ hoson

**Threnos Games** · RTX 3060（GA106）的 Tensor 解锁、降压与证据

**ᛚ 语言:** [Türkçe](README.md) · [English](README.en.md) · 简体中文（本页） · [Русский](README.ru.md)

## ⌗ 主板差异 · B360 / B760

本仓库的方法已在两块主板上试过。表中两块主板都使用官方 nv-uefi-unlocker v2.2.1；不同的是主板设置和插槽速度。下方较早的章节未作改动；其中第一次测量（v2.1.11）来自另一套平台，B360 的记录是“双卡同时解锁（2026 年 12 月 9 日）”那一行。

|  | ASUS TUF B360-PRO GAMING | MSI PRO B760-P WIFI DDR4（MS-7D98，BIOS 1.G0） |
|---|---|---|
| Secure Boot | 原本已关闭 | 原本开启，已在 BIOS 中关闭 |
| 插槽 | PCIe 3.0 x4 | PCIe 4.0 x4 |
| 启动菜单 | F8 → U 盘 | F11 → U 盘 |
| 确认 | 30 秒内按 Space 或 Enter | 相同 |
| 结果 | 已解锁（见下方章节） | 已解锁（2026 年 12 月 25 日） |

### B760 测量（2026 年 12 月 25 日）

| 路径 | 角色 | 锁定 | 解锁 | 比值 |
|---|---|---:|---:|---:|
| fp16_fp32acc | 主要 | 26.17 | 48.28 | ×1.84 |
| bf16_fp32acc | 主要 | 26.05 | 49.38 | ×1.90 |
| tf32 | 主要 | 13.30 | 25.62 | ×1.93 |
| fp16_fp16acc | ⟁ 对照 | 47.53 | 47.46 | ×1.00 |
| fp32 | ⟁ 对照 | 8.18 | 8.17 | ×1.00 |

✓ `seikilos compare` 结论：**能有效区分：是**。显卡、驱动（610.88）、脚本和协议均相同：cuBLAS GEMM，4096³，10 次预热 + 100 次测量，TFLOPS 中位数。迭代次数与较早的 B360 测量不同，请勿将两张表的比值直接一一对比。

- 仅关闭 Secure Boot 并不够：正常启动后两张卡仍处于锁定状态。
- 在确认界面 30 秒内没有按键时，程序未写入任何内容便进入 Windows，显卡保持锁定。
- RTX 3090 和 RTX 3060 在同一次 U 盘启动中一起解锁（尝试 2 张，跳过 0 张）。
- 降压配置尚未在这块主板上重新测量，睡眠后的情况也未测试。
- 关闭 Secure Boot 之前，请确认 BitLocker 恢复密钥，以及是否有游戏要求开启 Secure Boot。

⌬ 原始证据: [`measurements/board-msi-b760/locked.json`](measurements/board-msi-b760/locked.json), [`measurements/board-msi-b760/unlocked.json`](measurements/board-msi-b760/unlocked.json)

## ᛊ 基本信息

| | |
|---|---|
| 显卡 | MSI NVIDIA GeForce RTX 3060 (12 GB) |
| 芯片 | GA106 |
| 插槽 | PCIe 3.0 x4 |
| 名称 | ᚺᛟᛊᛟᚾ `hoson` |

## ᛟ 名称含义

三个仓库的名称都来自**塞基洛斯墓志铭**。这块墓碑发现于土耳其艾登（古城特拉勒斯附近），上面刻有现存最古老的完整歌曲及其乐谱（约公元 1 世纪）。歌曲第一句是 **Ὅσον ζῇς, φαίνου**（*hoson zēs, phainou*）："活着的时候，就要闪耀"。

| 仓库 | 词语 | 含义 | 内容 |
|---|---|---|---|
| [seikilos-gpu-bench](https://github.com/threnosgames/seikilos-gpu-bench) | Seikilos | 立碑刻歌之人的名字 | GPU 测量与证据审计工具 |
| [phainou-rtx3090-unlock](https://github.com/threnosgames/phainou-rtx3090-unlock) | φαίνου · phainou | "闪耀" | RTX 3090，性能更强的显卡 |
| **hoson-rtx3060-unlock** ← | ὅσον · hoson | "只要……的时候；在……期间" | RTX 3060 |

这些名称代表一种记录：测量、写下、留存。

## ᚢ Tensor 解锁

| 路径 | 角色 | 原厂 | 解锁后 | 倍数 |
|---|---|---:|---:|---:|
| fp16_fp32acc | 主要 | 27.50–27.54 | 44.81 | ×1.63 |
| bf16_fp32acc | 主要 | 27.48–27.49 | 49.37 | ×1.80 |
| tf32 | 主要 | — | 25.08 | 无同协议原厂数据 |
| fp16_fp16acc | ⟁ 对照 | 47.04–48.43 | 48.58 | ×1.00–1.03 |
| fp32 | ⟁ 对照 | 7.82–7.83 | 8.00 | ×1.02 |

✓ 结论：**能有效区分：是**，对照路径持平。工具：nv-uefi-unlocker v2.1.11。日期：2026-10-28（两次原厂测量）→ 2026-11-13。测量：cuBLAS GEMM，4096³，双方均为 5 次预热 + 30 次计时迭代，TFLOPS 中位数。

⚠ 此前发布的 TF32 ×2.05–2.10 倍数已撤回：原厂一侧为 300 次迭代，解锁一侧为 30 次。目前没有同协议的 TF32 原厂测量。[更正说明](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/238#issuecomment-6890508481)

双卡同时解锁（2026 年 12 月 9 日，v2.2.1）：主要路径 ×1.87–2.10，对照路径持平。这些倍数的原厂基准是在 10 月用另一版驱动（621.01）测得的，因此仅供参考。

⌬ 证据 JSON 文件与审核工具：[seikilos](https://github.com/threnosgames/seikilos-gpu-bench)（`fixtures/stock.json, fixtures/unlocked.json, fixtures/hoson-ikikart/`）。

### 实施步骤

1. ⌬ 只读硬件报告：seikilos `tools/measure/DONANIM_KONTROLU.cmd`。
2. ▓ 原厂状态测量：seikilos `tools/measure/benchmark_baseline.py`。
3. ᚢ 按官方文档将 nv-uefi-unlocker 官方发布版写入 U 盘，开机时从 U 盘确认解锁。
4. ▓ 用同一脚本、同一协议再测一次。
5. ✓ 用 `python -m seikilos compare` 对比。如果对照路径没有持平，结果作废。

### ⚠ 使用前须知

- ↺ **解锁不是永久性的。** 不写入 VBIOS，每次冷启动都要重新执行。不插 U 盘启动或进入睡眠（S3）会恢复原厂状态。
- ⚠ 性能提升只出现在**以 FP32 累加的 Tensor** 运算中。游戏性能**没有**提升。
- ⚠ 有一次尝试不用 U 盘自动启动时出现了 `VIDEO_TDR_FAILURE (0x116)` 崩溃。推荐手动从 U 盘启动。
- ⊘ 本仓库**不包含** NVIDIA 固件文件、解锁程序二进制文件或特定机器的启动备份。
- § 风险自负。请先查看保修条款。

## ᚢᚡ 降压配置

| 配置 | ⟁ 曲线 | ⚡ 功耗 | ≋ 风扇 |
|---|---|---|---|
| `hoson-uv-v1` | 原厂曲线 +100 MHz，上限 1800 MHz（约 950 mV） | 88 % = 149.6 W | 不改动（FanControl） |

`profiles/hoson-uv-v1.cfg` 是 MSI Afterburner 的 `[Profile4]` 配置段（风扇字段为空）。`profiles/hoson-uv-v1_vf.csv` 是同一曲线的可读版本。应用与回滚脚本：seikilos `tools/tuning/`。

## ⌬ 测量数据（2026 年 12 月 14 日）

| 设置 | ▓ 负载 | ♨ max °C | ⚡ W | ◴ MHz | FurMark FPS |
|---|---|---:|---:|---:|---:|
| stock 170 W | FurMark | 67 | 170 | 1520 | — |
| v1 170 W | FurMark | 64 | 170 | 1594 | 117 |
| v1 160 W | FurMark | 61 | 160 | 1551 | — |
| **hoson-uv-v1** | FurMark | 57 | 150 | 1501 | 111 |

数值为负载下最后 60 秒的平均值。原始日志：`measurements/raw/`。

与 170 W 相比：FPS −5 %，功耗 −20 W，温度 −7 °C。

⚠ 每块显卡都不同，请先在自己的显卡上检查稳定性和温度。

## ᛗ 相关仓库

- [seikilos](https://github.com/threnosgames/seikilos-gpu-bench)：GEMM 证据审核工具与共用工具
- [ᚠᚨᛁᚾᛟᚢ phainou](https://github.com/threnosgames/phainou-rtx3090-unlock)：RTX 3090 节点

## § 许可证

MIT，见 [LICENSE](LICENSE)。nv-uefi-unlocker 是独立项目（GPL-2.0），不在本仓库中。

---
**Threnos Games** · ᚺᛟᛊᛟᚾ · github.com/threnosgames/hoson-rtx3060-unlock
