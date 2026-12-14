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
