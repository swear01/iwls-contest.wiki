# 大事記

## 2026-12-14

- 四個家族 session 收工：FP8（ex240–249）、dot/矩陣/FMA（ex250–254）、udiv（ex265–269）、isqrt（ex275–279）
- 發現「athena 沒有 GPU」是誤判：athena 是 RTX 4090（driver 620.70.10、CUDA 13.5），CUDA 建置在 `$HOME/AIG/build/aig`，只是不在 PATH；`polish_compare.py` 吃 `$AIG_BIN`，不設就會 `gpu_error`。舊的 `iwls-sem` 那份副本另有主機白名單，會真的擋 athena
- udiv 補跑 GPU：平均 72.21 → **73.50**，登記 320 點，全部獨立 `&cec` 通過
- fp8 / dot-FMA / isqrt 補跑 GPU（20 題、78 種子、兩輪 1,850 候選全過）：fp8 60.95 → **64.71**、dot-FMA 74.37 → **79.59**、isqrt 77.05 → **77.52**，合計 **+66.12**
- 新增 `front_report.py`（前緣記錄）、`front_compare.py`、`front_grid.py`、`report_tex.py`；修正 `import_gpu.py` 把 `src` 硬寫成 `gpu-mulsq/` 的問題
- 全庫現況：2,095 / 2,186 深度（95.8%），平均題分 105.92，面積中位數 1.58x
- 快照進 repository：commit `fc8f072`，tag `ladder-2026-12-14`

## 下一輪

1. 全 100 題前緣再跑一輪 GPU（估 20–30 分鐘 GPU）
2. 91 個缺的深度：靠結構，不靠打磨；優先 ex285（缺 3/4）、ex221（缺 6）

## 2026-12-14 夜間：全 100 題 GPU 平滑輪

起因：對照 VBS 後發現我們的階梯太粗——前緣平均 13.0 階 vs VBS 21.9 階，最大面積斷崖 6.3x vs 2.6x。於是對 100 題各取 10 個不同深度的已登記點當種子，3 個最淺的跑 `--caps vbs`（每個 VBS 深度都切一次），其餘 7 個跑 `--caps plus`，在 athena 與 valkyrie 各跑一半。

| run | 種子 | 候選 | 全部 `&cec` |
|---|---:|---:|---|
| athena-vbs | 150 | 5,490 | ✓ |
| athena-plus | 350 | 4,200 | ✓ |
| valkyrie-vbs | 150 | 6,462 | ✓ |
| valkyrie-plus | 350 | 4,200 | ✓ |
| 收點（獨立再驗） | — | 20,352 | ✓ |

結果：

| 指標 | 前 | 後 |
|---|---:|---:|
| 官方口徑（截頂 100） | 63.14 | **64.48** |
| 未截頂平均 | 105.92 | 107.55 |
| 前緣階數 | 11.1 | 13.0 |
| 深度覆蓋 | 95.8% | 96.2% |
| 面積比中位數 | 1.58 | 1.54 |
| 有進步的題 | — | 93 / 100 |

最大單題增益：ex285 +21.0（補到缺的 2 個淺深度）、ex299 +6.9、ex251 +6.3、ex268 +4.4、ex215 +4.1。

同一晚還修掉一個記錄完整性問題：`ladder/ex275/points.tsv` 有 25 個點指向 `/tmp/isq/…`（isqrt session 的暫存，其他機器不存在），已搬進 `ladder/fam/ex275/aig/isq/` 並改寫路徑。

## 2026-12-14 深夜：ex206 的語意資料通路（range reduction + Horner）

背景：bf16/fp16 超越函數我們只有表解（31,198@29），VBS 是 7,892@358，量到的輸出錐共享度 9.4x vs 我們的 1.4x，證明它是算術電路。

- `gen/fptrig_proto.py`：定點模型，**0/65,536** 逐位元對 `ref/ex206.py`。關鍵：常數要 34 位小數（26 位錯 60 個）、級數要**四項**（三項錯 6 個）、**不需要 leading-zero 正規化**
- `gen/fptrig_aig.py`：長成 AIG，`&cec` 對 `data/truth/ex206.truth` 全部 equivalent
  - 第一輪 17,721@288 → 第二輪 **14,895@237**（16,131@221、14,029@446）
  - ex206 分數 33.30 → 43.03 → **52.68**
- 兩個「看起來很大」的方向被量測否決：quarter-quadrant octant（要 (cos±sin)/√2，淨值 ≈0）、Booth radix-4（執行期補數使每個 pp cell 多一個 XOR，淨值 ≈ −1.4k 但多一級 recode）
- 這個 class 的實測地板約 **14k AND**：逐位元正確逼出 K=26/Q=23，一個 partial product ≈ 8 AND
- 還沒解決：中段（深度 31→221）是空的，所以階數掉到 9；要補需要不同加法器拓撲的變體或 carry-save 鏈
