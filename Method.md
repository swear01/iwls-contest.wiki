# 做法：從缺深度到補上深度

## 1. 計分決定策略

對題目 `b`，VBS 給一組目標深度 `L₁ < … < Lₙ`，每個深度給的分數是

```
A_b(L_i) = min{ ANDs(p) : p 是 b 的已驗證點，depth(p) ≤ L_i }
```

拿 `A_b(L_i)` 與 VBS 在同一深度的 `V_b(L_i)` 比，全部平均，對齊 VBS = 100 分。

**延伸 VBS（2026-12-15 起）**：如果我們有點比 VBS 的最深點更深，那些深度也列入計分，VBS 在那些深度的面積取它自己的最小值（VBS 前緣是一條階梯函數，超過最深點之後就是平的）。66 題有這種深度；圖上的標題會以 `+N` 標出超出 VBS 最深處的深度數。所以：

- **缺深度 = 0 分**，無論面積多好
- 前緣就是「每個深度的最小面積」，因此策略是**兩段不同的產生器**，不是一個萬用最佳化器
- 最佳化器只能把路徑變短，不能把結構變淺；低於 seed 自身 dmin 的深度，掃再密都拿不到

`~/aig-round6/iwls-sem/REPORT.md` 的實測：14 類裡有 10 類的損失主要來自深度 miss，不是面積。

## 2. Band assignment

每題按 VBS 深度分佈切成兩段，兩段用不同產生器：

- **淺段**（`L ≤ 約 1.3 ×` 語意結構的 dmin）：通用表層方法 — collapse、SOP/ISOP、BDD、`&if` 目標深度分解；家族裡的 `matrix`、`table`、`cofactor`、`interval` 屬這一類
- **深段**：語意結構（digit、restoring、prefix adder、矩陣乘積），面積小但深度天生較深
- **中段**：ABC 後處理（`&deepsyn`、`dg`/`g8`/`sopb`、`dc2`、`resub`）與跨題 cone stitching 收面積

前緣 = 兩段的聯集；冠軍隊伍（Ningbo 淺端、NUP 深端）也是這個形狀。

## 3. 家族與旋鈕（本輪實際使用的）

| 家族 | 適用 | 真正推動深度的旋鈕 |
|---|---|---|
| `fp8matrix` / `fp8parallel` / `fp8correct` / `fp8residue` / `fp8splice` | FP8 一元與二元 | 平行 normal/subnormal 路徑、`--sign-plane`、`--split-hidden`、`--pack fuse/stack`、逐輸出重映射 |
| `dotfma_matrix` / `product` / `split252` / `grid` / `hybrid` | 矩陣、乘積、加權門檻 | 葉節點 `--leaf dc`、`--sign late`、`--top/--beam` 混合候選、F4 切法 |
| `udiv_table` / `rect` / `patch` / `bucket` / `interval` / `digit` / `resub` | 無號除法 | comparator+exception 的 `guard/micro/coopt`、冪次商區間 + mul3 carry-save、radix 與迭代展開度 |
| `isqrt_cofactor` / `factored` / `interval` / `digit` / `nonrest` / `stitch` | 整數平方根 | 高位 cofactor 的 `highK-range/relax`、ISOP 共同項分解、`isqrt(X)>>j = isqrt(X>>2j)` 跨題接線 |
| `mulsq`、`ca_*`、`generic` | 乘法/平方、ring CA、其餘 | 壓縮器拓撲、前綴加法器稀疏度、每級輪數 K、`&if -K` 目標深度 |
| **GPU 階段** | 全部 | 固定深度上限的 `resyn2rs` + `polish` 面積最小化 |

每個骨架（一族 × 一整排旋鈕值）都要 `&cec` 對原始真值表驗證，不等價直接丟；只有 Pareto 前緣上、且 `&cec` 通過的候選才登記進 `ladder/<bench>/points.tsv`。

## 4. GPU 階段（本輪新增的部分）

`polish_compare.py` 對每個前緣種子，先在指定的深度上限下跑 GPU 掃描（`resyn2rs`），再做固定深度面積最小化（`polish`），並在寫點前自己再 `&cec` 一次。兩種 caps：

- `plus`：seed 深度 + {0, 2, 5, 10, 20} 與 dmin
- `vbs6`：dmin 之後在 VBS 深度上均勻取 5 個

在 athena（RTX 4090）上實測，78 個種子兩輪共 1,850 個候選、全部通過，成本 193 GPU 秒，換到 20 題 +66.12 分。**注意**：引擎路徑是 `AIG_BIN`，athena 的 PATH 上沒有 `aig`，不設就是 `[Errno 2] … PosixPath('aig')`，`jobs.tsv` 記成 `gpu_error`——不要推論成「這台沒有 GPU」。

## 5. 硬規則

- 每個計分的點都必須對原始真值表 `&cec` 通過；不等價不准計分
- 主 I/O 沒有 don't care，候選必須與完全指定的真值表全等價；don't care 只用在結構內部的不可達狀態
- 不要依賴 `&ttopt`（我們的 ABC build 會 assert）
- 新東西只寫在自己的目錄；不要動 `iwls-sem/`、`iwls-seed/` 既有資料

完整版：[`PLAYBOOK.md`](https://github.com/swear01/iwls-contest/blob/ladder-2026-12-14/ladder/PLAYBOOK.md)
