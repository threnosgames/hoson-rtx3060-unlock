<!-- hoson · Threnos Games -->
```
ᚺ ᛟ ᛊ ᛟ ᚾ   ░▒▓  h o s o n  ▓▒░   Threnos Games
ᚺᛟᛊᛟᚾ ░ ᚢ ░ ᚢᚡ ░ ⚡ ♨ ≋ ◴ ▓ ⟁ ↺ ⌬ ░ 1 0 1 1 ░ GA106 ░ 0 1 1 0
```

# ᚺᛟᛊᛟᚾ ░ hoson

**Threnos Games** · Tensor unlock, undervolt and evidence for RTX 3060 (GA106)

**ᛚ Language:** [Türkçe](README.md) · English (this page) · [简体中文](README.zh-CN.md) · [Русский](README.ru.md)

## ⌗ Motherboard differences · B360 / B760

The method in this repository has been tried on two motherboards. In the table both boards use the official nv-uefi-unlocker v2.2.1; the board settings and slot speed differ. The older sections below are unchanged; their first measurement (v2.1.11) came from a different setup, and the B360 record is the "both cards together (9 Dec 2026)" line.

|  | ASUS TUF B360-PRO GAMING | MSI PRO B760-P WIFI DDR4 (MS-7D98, BIOS 1.G0) |
|---|---|---|
| Secure Boot | already off | was on, turned off in BIOS |
| Slot | PCIe 3.0 x4 | PCIe 4.0 x4 |
| Boot menu | F8 → USB | F11 → USB |
| Confirmation | Space or Enter within 30 seconds | same |
| Result | unlocked (section below) | unlocked (25 Dec 2026) |

### B760 measurement (25 Dec 2026)

| Path | Role | Locked | Unlocked | Ratio |
|---|---|---:|---:|---:|
| fp16_fp32acc | primary | 26.17 | 48.28 | ×1.84 |
| bf16_fp32acc | primary | 26.05 | 49.38 | ×1.90 |
| tf32 | primary | 13.30 | 25.62 | ×1.93 |
| fp16_fp16acc | ⟁ control | 47.53 | 47.46 | ×1.00 |
| fp32 | ⟁ control | 8.18 | 8.17 | ×1.00 |

✓ `seikilos compare` verdict: **discriminative: YES**. Same card, driver (610.88), script and protocol: cuBLAS GEMM, 4096³, 10 warm-up + 100 measured iterations, median TFLOPS. The iteration count differs from the older B360 run, so do not compare the ratios of the two tables one to one.

- Turning Secure Boot off was not enough: after a normal boot both cards were still locked.
- With no key pressed for 30 seconds at the confirmation screen, the program went on to Windows without writing anything; the cards stayed locked.
- The RTX 3090 and the RTX 3060 were unlocked together in the same USB boot (2 attempted, 0 skipped).
- The undervolt profile has not been measured again on this board. Behaviour after sleep has not been tested either.
- Before turning Secure Boot off, check your BitLocker recovery key and any games that require Secure Boot.

⌬ Raw evidence: [`measurements/board-msi-b760/locked.json`](measurements/board-msi-b760/locked.json), [`measurements/board-msi-b760/unlocked.json`](measurements/board-msi-b760/unlocked.json)

## ᛊ Identity

| | |
|---|---|
| Card | MSI NVIDIA GeForce RTX 3060 (12 GB) |
| Chip | GA106 |
| Slot | PCIe 3.0 x4 |
| Name | ᚺᛟᛊᛟᚾ `hoson` |

## ᛟ Name meaning

All three repositories take their names from the **Seikilos epitaph**. This tombstone was found in Aydın, near ancient Tralles. It carries the oldest complete surviving song with its musical notation (c. 1st century AD). The first line of the song is **Ὅσον ζῇς, φαίνου** (*hoson zēs, phainou*): "while you live, shine".

| Repository | Word | Meaning | Contents |
|---|---|---|---|
| [seikilos-gpu-bench](https://github.com/threnosgames/seikilos-gpu-bench) | Seikilos | the man who had the stone inscribed | GPU measurement and evidence audit tools |
| [phainou-rtx3090-unlock](https://github.com/threnosgames/phainou-rtx3090-unlock) | φαίνου · phainou | "shine" | RTX 3090, the stronger card |
| **hoson-rtx3060-unlock** ← | ὅσον · hoson | "while, as long as" | RTX 3060 |

The names describe a record: measured, written down, kept.

## ᚢ Tensor unlock

| Path | Role | Stock | Unlocked | Ratio |
|---|---|---:|---:|---:|
| fp16_fp32acc | primary | 27.50–27.54 | 44.81 | ×1.63 |
| bf16_fp32acc | primary | 27.48–27.49 | 49.37 | ×1.80 |
| tf32 | primary | — | 25.08 | no matched stock |
| fp16_fp16acc | ⟁ control | 47.04–48.43 | 48.58 | ×1.00–1.03 |
| fp32 | ⟁ control | 7.82–7.83 | 8.00 | ×1.02 |

✓ Verdict: **discriminative: YES**, control paths flat. Tool: nv-uefi-unlocker v2.1.11. Date: 2026-10-28 (two stock runs) → 2026-11-13. Measurement: cuBLAS GEMM, 4096³, 5 warmup + 30 timed iterations on both sides, median TFLOPS.

⚠ The earlier TF32 ×2.05–2.10 ratio is withdrawn: its stock side used 300 iterations and the unlocked side 30. There is no TF32 stock run at the matched protocol. [Correction note](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/238#issuecomment-6890508481)

Both cards together (9 Dec 2026, v2.2.1): primary paths ×1.87–2.10, controls flat. The stock reference for these ratios was measured in October with another driver (621.01), so treat them as indicative only.

⌬ Evidence JSON files and the audit tool: [seikilos](https://github.com/threnosgames/seikilos-gpu-bench) (`fixtures/stock.json, fixtures/unlocked.json, fixtures/hoson-ikikart/`).

### How

1. ⌬ Read-only hardware report: seikilos `tools/measure/DONANIM_KONTROLU.cmd`.
2. ▓ Stock measurement: seikilos `tools/measure/benchmark_baseline.py`.
3. ᚢ Prepare the official nv-uefi-unlocker release on a USB stick as its own documentation describes; confirm from the USB stick at boot.
4. ▓ Measure again with the same script and protocol.
5. ✓ Compare with `python -m seikilos compare`. If the control paths are not flat, the result is rejected.

### ⚠ Know before you try

- ↺ **Not persistent.** Nothing is written to the VBIOS. Repeat on every cold boot. Booting without USB, or sleep (S3), returns to stock.
- ⚠ The gain appears only in **FP32-accumulate Tensor** work. Games gain **nothing**.
- ⚠ One attempt to automate boot without USB crashed with `VIDEO_TDR_FAILURE (0x116)`. Recommended: manual boot from USB.
- ⊘ This repository contains **no** NVIDIA firmware files, unlocker binaries or machine-specific boot backups.
- § Use at your own risk. Check your warranty terms.

## ᚢᚡ Undervolt profile

| Profile | ⟁ Curve | ⚡ Power | ≋ Fan |
|---|---|---|---|
| `hoson-uv-v1` | stock curve +100 MHz, 1800 MHz cap (~950 mV) | 88 % = 149.6 W | untouched (FanControl) |

`profiles/hoson-uv-v1.cfg` is an MSI Afterburner `[Profile4]` section (fan fields empty). `profiles/hoson-uv-v1_vf.csv` is the same curve in readable form. Apply and rollback scripts: seikilos `tools/tuning/`.

## ⌬ Measurements (14 Dec 2026)

| Setting | ▓ Load | ♨ max °C | ⚡ W | ◴ MHz | FurMark FPS |
|---|---|---:|---:|---:|---:|
| stock 170 W | FurMark | 67 | 170 | 1520 | — |
| v1 170 W | FurMark | 64 | 170 | 1594 | 117 |
| v1 160 W | FurMark | 61 | 160 | 1551 | — |
| **hoson-uv-v1** | FurMark | 57 | 150 | 1501 | 111 |

Values are averages of the last 60 s under load. Raw logs: `measurements/raw/`.

vs 170 W: −5 % FPS, −20 W, −7 °C.

⚠ Every card is different. Check stability and temperature on your own card first.

## ᛗ Related repositories

- [seikilos](https://github.com/threnosgames/seikilos-gpu-bench): GEMM evidence auditor and shared tools
- [ᚠᚨᛁᚾᛟᚢ phainou](https://github.com/threnosgames/phainou-rtx3090-unlock): RTX 3090 node

## § License

MIT, see [LICENSE](LICENSE). nv-uefi-unlocker is a separate project (GPL-2.0) and is not in this repository.

---
**Threnos Games** · ᚺᛟᛊᛟᚾ · github.com/threnosgames/hoson-rtx3060-unlock
