# IWLS 2026 depth ladder

我們在 IWLS 2026 全部 100 題上，對「每個 VBS 深度上的最小面積」做到哪裡，以及這些數字是怎麼做出來的。

計分只認一件事：對每題 VBS 指定的每個深度 `L`，取**所有深度 ≤ L 的已驗證點中 AND 最小的那一個**。缺一個深度就是 0 分，打磨再漂亮也補不回來。

## 100 題的 5 × 20 前緣圖

![100 題前緣](images/fronts-grid.png)

每一格是一題：紅線是凍結 VBS 在該深度上的最小 AND，藍線是我們已登記、`&cec` 驗證過的點。標題是 `題號 新指標分數 [已覆蓋深度 / VBS 深度數 +超出 VBS 最深處的深度數]`——分數是 `min(2, VBS/我們)` 的平均（VBS = 1，上限 2），紅色字是低於 0.40 的題。藍線開始得比紅線晚＝我們沒有那麼淺的結構；藍線在紅線上面＝同深度面積還比較大。

## 現況

| 指標 | 值 |
|---|---:|
| 新指標平均（VBS = 1，上限 2） | **0.8277**（中位數 0.7752） |
| 官方口徑平均（截頂 100） | **74.13**（中位數 76.09） |
| 深度覆蓋 | **97.2%**（2,125 / 2,186） |
| 面積比中位數 / p90 | **1.35 / 3.71** |
| 達到或超過 VBS 的題 | 9 |

## 頁面

| 頁 | 內容 |
|---|---|
| [Method](Method) | 計分定義、band assignment、家族與旋鈕、GPU 階段、驗證規則 |
| [Analysis](Analysis) | 100 題按函數類型的普查：哪一類最貴、為什麼語意族沒進前緣 |
| [Results](Results) | 兩張比較圖、100 題完整表格、最好與最差 |
| [Reproduce](Reproduce) | 從 live tree 重跑全部數字的指令 |
| [History](History) | 每一輪做了什麼、量到什麼、哪些方向被否決 |

原始檔案在 repository 的 [`ladder/`](https://github.com/swear01/iwls-contest/tree/ladder-2026-12-14.4/ladder)（標記 `ladder-2026-12-14.4`）：

- [`FRONTS.md`](https://github.com/swear01/iwls-contest/blob/ladder-2026-12-14.4/ladder/FRONTS.md)：逐題逐深度的最小 AND 與貢獻者
- [`report/fronts.pdf`](https://github.com/swear01/iwls-contest/blob/ladder-2026-12-14.4/ladder/report/fronts.pdf)：LaTeX 編譯的比較報告
- [`PLAYBOOK.md`](https://github.com/swear01/iwls-contest/blob/ladder-2026-12-14.4/ladder/PLAYBOOK.md)：工作流程
