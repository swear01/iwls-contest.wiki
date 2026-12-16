# IWLS 2026 邏輯合成

**第十四輪 · 2026-12-16**　100 題全數覆蓋，固定分 **94.721356**。將我方電路和 12 支公開隊伍放在一起重算，賽後模擬 **95.018585**，排名第 1。我方未向主辦單位提交電路。

[首頁](Home) · [成績](Results) · [100 題](table) · [差距](Analysis) · [方法](Method) · [ex285–289](Butterfly) · [重跑](Reproduce) · [歷史](History)

## 先看你想解決的問題

- **想查某題為何輸**　[逐題名次與領先者](table)列出每題的兩種分數。[差距分析](Analysis)把最淺三層和其他深度分開。
- **想找下一個 seed**　[方法索引](Method)整理 17 組、100 題的合成方式、失敗經驗和程式入口。執行 `python3 scripts/seed_history.py ex258 --depth 17 --details` 可查每次改善的來源。
- **想知道 ex285–289 哪裡特殊**　[蝴蝶網路研究](Butterfly)用 126,976 組輸入核對五題。這種自控交換會讓不同輸入產生相同輸出。五題有四題由 Ningbo 領先。
- **想核對 95 分**　[成績與圖表](Results)解釋兩種基準。[重跑](Reproduce)區分只需 repo 的查詢和需要原始電路的實驗。

![第十四輪逐題模擬分數](images/figure-bench-scores.png)

[研究快照](https://github.com/swear01/iwls-contest/commit/d143af2cd8942d8a16f614f432d7e24d42ba5566) · [前緣來源](https://github.com/swear01/iwls-contest/blob/d143af2cd8942d8a16f614f432d7e24d42ba5566/ladder/FRONTS.tsv) · [第十四輪實驗紀錄](https://github.com/swear01/iwls-contest/blob/d143af2cd8942d8a16f614f432d7e24d42ba5566/ladder/seed14/README.md) · [完整報告](https://github.com/swear01/iwls-contest/blob/d143af2cd8942d8a16f614f432d7e24d42ba5566/ladder/report/fronts.pdf)
