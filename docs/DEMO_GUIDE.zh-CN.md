# Uji Demo L5 vs G27B (berdampingan, satu akun demo)

# L5 与 G27B 模拟盘对照（同一模拟账户并行）

## Preset (di LAYLA\Presets)
| Preset | Isi | Magic |
|---|---|---|
| `DEMO_G27B.set` | salinan byte champion live preset (expiry 30) | 494004 |
| `DEMO_L5.set` | L5 (expiry 60), satu-satunya beda: magic | 494005 |

## 预设（位于 LAYLA\Presets）

| 预设 | 内容 | Magic |
|---|---|---|
| `DEMO_G27B.set` | 实盘优胜预设的逐字节副本，挂单有效 30 根 | 494004 |
| `DEMO_L5.set` | L5 预设，挂单有效 60 根，唯一差别为 Magic | 494005 |

## Binary EA untuk demo
**Champion root sudah diperbaiki GUI-nya** (2026-09-23, izin user): tombol RST title bar + bug tile
PROFIT raksasa + subtitle mode dinamis. EX5 aktif: 631.530 byte, SHA-256 `0e11641049c0...`
(sama di root, LAYLA, dan stage `YANSTD_AUDIT`). Perbedaan dari binary lama HANYA `StatsDashboard.mqh`
(display) — logika trade identik, semua file lain byte-identik.
Binary lama di-backup: `YANSTD.ex5.champion-backup` 631.362 byte `9176fa8f592b...` (root & LAYLA).
Preset champion tidak tersentuh: `85ff14c257f2...`.
Setelah menyalin EX5 baru, refresh Navigator MT5 (klik kanan -> Refresh) lalu pasang ulang EA di kedua chart.

## 模拟盘 EA 构建

**根目录优胜构建的界面已修复**（2026-09-23，获得用户许可），包括标题栏 RST 按钮、过大的利润卡片，以及动态模式副标题。当前 EX5 大小为 631,530 字节，SHA-256 为 `0e11641049c0...`，在根目录、LAYLA 和 YANSTD_AUDIT 暂存位置相同。与旧构建相比仅 `StatsDashboard.mqh` 的显示变更，交易逻辑相同，其他文件逐字节一致。

旧构建已备份为 `YANSTD.ex5.champion-backup`，大小 631,362 字节，哈希 `9176fa8f592b...`，位于根目录与 LAYLA。优胜预设哈希为 `85ff14c257f2...`。复制新的 EX5 后，在导航器右键选择刷新，再分别重新挂载到两个图表。

## Cara pasang
1. Akun demo yang sama, dua chart **XAUUSD.FXSPREAD M3**.
2. Chart 1: pasang EA, load `DEMO_G27B.set`. Chart 2: pasang EA, load `DEMO_L5.set`.
3. Algo Trading ON keduanya. Jangan ubah input apa pun dari preset.

## 挂载

1. 同一模拟账户打开两个 **XAUUSD.FXSPREAD M3** 图表。
2. 图表 1 挂 EA 并加载 `DEMO_G27B.set`。图表 2 挂 EA 并加载 `DEMO_L5.set`。
3. 两个图表都启用算法交易，使用预设原有输入。

## Aturan evaluasi (tetap sekarang, jangan digeser saat berjalan)
- Nilai setelah KEDUANYA >= 100 trade (kira-kira 2-3 bulan).
- L5 lulus jika: PF demo L5 tidak lebih rendah > 0,10 dari G27B, dan net/trade sepadan.
- L5 kalah jelas -> L5 dibuang, G27B tetap champion.
- L5 setara/menang -> L5 layak dicatat sebagai preset live baru (keputusan user).

## 评估规则（测试期间沿用）

- 两组都达到至少 100 笔交易后评估，原文估计约 2–3 个月。
- L5 的模拟 PF 比 G27B 低不超过 0.10，且净单笔收益相当，即视为通过。
- L5 明显落后时保留 G27B，弃用 L5。
- L5 相当或领先时，可由用户决定是否记为新的实盘预设。

## Ekspektasi
Angka demo pasti sedikit lebih jelek dari backtest (slippage, spread nyata).
Yang dinilai selisih ANTAR preset, bukan angka absolut.

## 预期

模拟盘指标会因滑点和实际点差略逊于回测。评估关注两份预设之间的差异。
