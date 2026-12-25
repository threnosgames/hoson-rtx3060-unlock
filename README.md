<!-- hoson · Threnos Games -->
```
ᚺ ᛟ ᛊ ᛟ ᚾ   ░▒▓  h o s o n  ▓▒░   Threnos Games
ᚺᛟᛊᛟᚾ ░ ᚢ ░ ᚢᚡ ░ ⚡ ♨ ≋ ◴ ▓ ⟁ ↺ ⌬ ░ 1 0 1 1 ░ GA106 ░ 0 1 1 0
```

# ᚺᛟᛊᛟᚾ ░ hoson

**Threnos Games** · RTX 3060 (GA106) için Tensor kilidi açma, undervolt ve kanıtlar

**ᛚ Dil:** Türkçe (bu sayfa) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [Русский](README.ru.md)

## ⌗ Anakart farkı · B360 / B760

Bu depodaki yöntem iki anakartta denendi. Tabloda iki anakartta da resmî nv-uefi-unlocker v2.2.1 var; değişen anakart ayarı ve yuva hızı. Aşağıdaki eski bölümler değiştirilmedi; oradaki ilk ölçüm (v2.1.11) başka bir kurulumda yapıldı, B360 kaydı "iki kart birlikte (9 Ara 2026)" satırıdır.

|  | ASUS TUF B360-PRO GAMING | MSI PRO B760-P WIFI DDR4 (MS-7D98, BIOS 1.G0) |
|---|---|---|
| Secure Boot | zaten kapalıydı | açıktı, BIOS’tan kapatıldı |
| Yuva | PCIe 3.0 x4 | PCIe 4.0 x4 |
| Açılış menüsü | F8 → USB | F11 → USB |
| Onay | 30 saniye içinde Space ya da Enter | aynı |
| Sonuç | kilit açıldı (aşağıdaki bölüm) | kilit açıldı (25 Ara 2026) |

### B760 ölçümü (25 Ara 2026)

| Yol | Rol | Kilitli | Kilitsiz | Oran |
|---|---|---:|---:|---:|
| fp16_fp32acc | asıl | 26,17 | 48,28 | ×1,84 |
| bf16_fp32acc | asıl | 26,05 | 49,38 | ×1,90 |
| tf32 | asıl | 13,30 | 25,62 | ×1,93 |
| fp16_fp16acc | ⟁ kontrol | 47,53 | 47,46 | ×1,00 |
| fp32 | ⟁ kontrol | 8,18 | 8,17 | ×1,00 |

✓ `seikilos compare` hükmü: **ayırt edici: EVET**. Aynı kart, sürücü (610.88), betik ve protokol: cuBLAS GEMM, 4096³, 10 ısınma + 100 ölçüm turu, medyan TFLOPS. Bu tur sayısı eski B360 ölçümünden farklı; iki tablonun oranlarını birebir karşılaştırma.

- Yalnız Secure Boot’u kapatmak yetmedi: normal açılışta iki kart da kilitli kaldı.
- Onay ekranında 30 saniye tuşa basılmayınca program hiçbir şey yazmadan Windows’a geçti; kartlar kilitli kaldı.
- Aynı USB açılışında RTX 3090 ve RTX 3060 birlikte açıldı (2 kart denendi, 0 atlandı).
- Undervolt profili bu anakartta yeniden ölçülmedi. Uyku sonrası da denenmedi.
- Secure Boot’u kapatmadan önce BitLocker kurtarma anahtarını ve Secure Boot isteyen oyunları kontrol et.

⌬ Ham kanıt: [`measurements/board-msi-b760/locked.json`](measurements/board-msi-b760/locked.json), [`measurements/board-msi-b760/unlocked.json`](measurements/board-msi-b760/unlocked.json)

## ᛊ Kimlik

| | |
|---|---|
| Kart | MSI NVIDIA GeForce RTX 3060 (12 GB) |
| Yonga | GA106 |
| Yuva | PCIe 3.0 x4 |
| Ad | ᚺᛟᛊᛟᚾ `hoson` |

## ᛟ Adın anlamı · Name meaning

Üç depo da adını **Seikilos Yazıtı**'ndan alır. Bu mezar taşı Aydın'da, antik Tralleis yakınında bulundu. Üzerinde, notalarıyla birlikte günümüze tam olarak ulaşmış en eski şarkı yazılıdır (yaklaşık MS 1. yüzyıl). Şarkının ilk dizesi **Ὅσον ζῇς, φαίνου** (*hoson zēs, phainou*): "yaşadıkça parla".

| Depo | Sözcük | Anlamı | İçerik |
|---|---|---|---|
| [seikilos-gpu-bench](https://github.com/threnosgames/seikilos-gpu-bench) | Seikilos | taşı yazdıran kişinin adı | GPU ölçüm ve kanıt denetimi araçları |
| [phainou-rtx3090-unlock](https://github.com/threnosgames/phainou-rtx3090-unlock) | φαίνου · phainou | "parla" | RTX 3090, güçlü kart |
| **hoson-rtx3060-unlock** ← | ὅσον · hoson | "yaşadıkça, süresince" | RTX 3060 |

Ad bir kayıt düzenini anlatır: ölçülen, yazıya geçen ve kalan.

## ᚢ Tensor kilidi

| Yol | Rol | Stok | Kilitsiz | Oran |
|---|---|---:|---:|---:|
| fp16_fp32acc | asıl | 27,50–27,54 | 44,81 | ×1,63 |
| bf16_fp32acc | asıl | 27,48–27,49 | 49,37 | ×1,80 |
| tf32 | asıl | — | 25,08 | eşleşen stok yok |
| fp16_fp16acc | ⟁ kontrol | 47,04–48,43 | 48,58 | ×1,00–1,03 |
| fp32 | ⟁ kontrol | 7,82–7,83 | 8,00 | ×1,02 |

✓ Hüküm: **ayırt edici: EVET**, kontrol yolları düz. Araç: nv-uefi-unlocker v2.1.11. Tarih: 2026-10-28 (iki stok koşusu) → 2026-11-13. Ölçüm: cuBLAS GEMM, 4096³, iki tarafta da 5 ısınma + 30 ölçüm turu, medyan TFLOPS.

⚠ Daha önce yayımlanan TF32 ×2,05–2,10 oranı geri çekildi: stok tarafı 300 tur, kilitsiz taraf 30 turla ölçülmüştü. Aynı protokolde TF32 stok ölçümü yok. [Düzeltme notu](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/238#issuecomment-6890508481)

İki kart birlikte (9 Ara 2026, v2.2.1): asıl yollar ×1,87–2,10, kontroller düz. Bu oranın stok referansı Ekim'de başka sürücüyle (621.01) ölçüldü, bu yüzden yalnız gösterge değeridir.

⌬ Kanıt JSON dosyaları ve denetim aracı: [seikilos](https://github.com/threnosgames/seikilos-gpu-bench) (`fixtures/stock.json, fixtures/unlocked.json, fixtures/hoson-ikikart/`).

### Nasıl

1. ⌬ Salt-okunur donanım raporu: seikilos `tools/measure/DONANIM_KONTROLU.cmd`.
2. ▓ Stok ölçüm: seikilos `tools/measure/benchmark_baseline.py`.
3. ᚢ Resmî nv-uefi-unlocker sürümünü kendi belgesine göre USB belleğe hazırla, açılışta USB'den onayla.
4. ▓ Aynı betik, aynı protokol ile yeniden ölç.
5. ✓ `python -m seikilos compare` ile karşılaştır. Kontrol yolları düz değilse sonuç geçersiz.

### ⚠ Bilinmesi gerekenler

- ↺ **Kalıcı değildir.** VBIOS'a yazılmaz. Her soğuk açılışta yeniden yapılır. USB'siz açılış ya da uyku (S3) stoka döndürür.
- ⚠ Kazanç yalnız **FP32 biriktirmeli Tensor** işlerinde. Oyunlarda kazanç **yoktur**.
- ⚠ USB'siz otomatik açılış denemesi bir kez `VIDEO_TDR_FAILURE (0x116)` çökmesi verdi. Önerilen yol elle, USB'den açılış.
- ⊘ Bu depoda NVIDIA firmware dosyaları, unlocker ikili dosyaları ve makineye özel açılış yedekleri **yoktur**.
- § Kendi riskinle uygula. Garanti koşullarını kontrol et.

## ᚢᚡ Undervolt profili

| Profil | ⟁ Eğri | ⚡ Güç | ≋ Fan |
|---|---|---|---|
| `hoson-uv-v1` | stok eğri +100 MHz, 1800 MHz tavan (~950 mV) | %88 = 149,6 W | dokunulmaz (FanControl) |

`profiles/hoson-uv-v1.cfg` MSI Afterburner `[Profile4]` bölümüdür (fan alanları boş). `profiles/hoson-uv-v1_vf.csv` aynı eğrinin okunur hâlidir. Uygulama ve geri alma betikleri: seikilos `tools/tuning/`.

## ⌬ Ölçümler (14 Ara 2026)

| Ayar | ▓ Yük | ♨ max °C | ⚡ W | ◴ MHz | FurMark FPS |
|---|---|---:|---:|---:|---:|
| stock 170 W | FurMark | 67 | 170 | 1520 | — |
| v1 170 W | FurMark | 64 | 170 | 1594 | 117 |
| v1 160 W | FurMark | 61 | 160 | 1551 | — |
| **hoson-uv-v1** | FurMark | 57 | 150 | 1501 | 111 |

Değerler yük altındaki son 60 saniyenin ortalamasıdır. Ham kayıtlar: `measurements/raw/`.

170 W'a göre −%5 FPS, −20 W, −7 °C.

⚠ Her kart farklıdır. Önce kendi kartında kararlılığı ve sıcaklığı kontrol et.

## ᛗ İlgili depolar

- [seikilos](https://github.com/threnosgames/seikilos-gpu-bench): GEMM kanıt denetçisi ve ortak araçlar
- [ᚠᚨᛁᚾᛟᚢ phainou](https://github.com/threnosgames/phainou-rtx3090-unlock): RTX 3090 düğümü

## § Lisans

MIT, bkz. [LICENSE](LICENSE). nv-uefi-unlocker ayrı bir projedir (GPL-2.0), bu depoda yoktur.

---
**Threnos Games** · ᚺᛟᛊᛟᚾ · github.com/threnosgames/hoson-rtx3060-unlock
