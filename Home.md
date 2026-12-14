# IWLS 2026 depth ladder — 我們的深度前緣

這份 wiki 記錄 2026-12-14 為止，我們在 IWLS 2026 全部 100 題上，對「每個 VBS 深度上的最小面積」做到哪裡，以及這些數字是怎麼做出來的。

計分只認一件事：對每題 VBS 指定的每個深度 `L`，取**所有深度 ≤ L 的已驗證點中 AND 最小的那一個**。缺一個深度就是 0 分，打磨再漂亮也補不回來。

## 一眼看完：100 題的 5 × 20 前緣圖

![100 題前緣](images/fronts-grid.png)

每一格是一題：紅線是凍結 VBS 在該深度上的最小 AND，藍線是我們已登記、`&cec` 驗證過的點。標題是 `題號 分數 [已覆蓋深度/ VBS 深度數]`。藍線右端開始得比紅線晚，就是「我們沒有那麼淺的結構」；藍線在紅線上面，就是「同深度面積還比較大」。

## 現況

| 指標 | 值 |
|---|---:|
| 題數 | 100 |
| VBS 深度點 | 2,186 |
| 已覆蓋深度點 | 2,095（**95.8%**） |
| 缺的深度點 | 91 |
| 平均 / 中位數題分 | 105.92 / 63.27 |
| 達到或超過 VBS 的題 | 9 |
| 面積比 中位數 / p90 | 1.58 / 4.21 |
| 已登記並驗證過的點 | 2,186（＋ iwls-sem 既有語意點） |

分數分佈非常偏：中位數 63.27，但平均 105.92，因為少數控制類題（ex290–ex294、ex299、ex251）遠超 VBS，而算術類題集中在 30–70 之間，卡在 VBS 有、我們沒有的結構深度。

## 頁面

| 頁 | 內容 |
|---|---|
| [Method](Method) | 計分定義、band assignment、家族與旋鈕、GPU 階段、驗證規則 |
| [Results](Results) | 兩張比較圖、100 題完整表格、最好與最差 |
| [Reproduce](Reproduce) | 從 live tree 重跑全部數字的指令 |
| [History](History) | 2026-12-14 GPU 補跑與紀錄修正 |

原始檔案在 repository 的 [`ladder/`](https://github.com/swear01/iwls-contest/tree/ladder-2026-12-14/ladder)，標記 `ladder-2026-12-14`：

- [`FRONTS.md`](https://github.com/swear01/iwls-contest/blob/ladder-2026-12-14/ladder/FRONTS.md)：逐題逐深度的最小 AND 與貢獻者
- [`report/fronts.pdf`](https://github.com/swear01/iwls-contest/blob/ladder-2026-12-14/ladder/report/fronts.pdf)：LaTeX 編譯的比較報告
- [`PLAYBOOK.md`](https://github.com/swear01/iwls-contest/blob/ladder-2026-12-14/ladder/PLAYBOOK.md)：工作流程
