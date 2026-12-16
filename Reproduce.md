# 重跑第十五輪專項

使用 [第十五輪的資料與指令](Seed15) 重算固定與模擬分。重新產生首頁圖與各題放大圖只需 Python 和 Matplotlib。

```sh
python3 scripts/wiki_fronts.py experiments/2026-seed15 --out run/wiki15
```

## 第十四輪基準


以 [這份程式快照](https://github.com/swear01/iwls-contest/commit/d143af2cd8942d8a16f614f432d7e24d42ba5566) 為準。以下都從 `iwls-contest` 的 repo 根目錄執行。

## 只查歷史與分數

Python 3 即可，不需要 GPU 或 AIG 檔案。

```sh
python3 scripts/seed_history.py ex286
python3 scripts/seed_history.py ex258 --depth 17 --details
python3 - <<'CHECK'
import csv, statistics
for name, key in [('benchmarks', 'after'), ('joined', 'ours')]:
    with open(f'ladder/seed14/{name}.tsv') as f:
        rows = list(csv.DictReader(f, delimiter='\t'))
    assert len(rows) == 100
    print(name, '%.6f' % statistics.mean(float(r[key]) for r in rows))
CHECK
```

預期輸出為 `benchmarks 94.721356` 和 `joined 95.018585`。這只檢查已存的逐題分數。

## 更新 100 題圖表

使用同一輪的 `ladder/FRONTS.tsv`、`ladder/report` 和逐題分數。下列指令需要 Matplotlib，無需原始 AIG。

```sh
python3 scripts/wiki_fronts.py ladder/seed14 --out run/wiki
```

[繪圖程式](https://github.com/swear01/iwls-contest/blob/aa6546e8b70b6314168c2a54e5743ea157c118a6/scripts/wiki_fronts.py)會逐點核對面積、覆蓋數與固定分，產生 `images/fronts-index.png`、100 張放大圖及 10 頁 `Fronts-*.md`。發布前同步檢查首頁成績摘要、排名表和說明文字。首頁按題號排列，排名與跨隊散點圖保留在 [Results](Results)。

## 重建共同前緣

需要 ABC、主辦方發布的賽事資料和排除清單。保留 `ladder/FRONTS.tsv` 相對路徑，重跑後比對輸出。公開隊伍的功能排除沿用主辦方判定，電路座標由 ABC 量測。

```sh
mkdir -p run
git show c38fb05:ladder/FRONTS.tsv > run/before.tsv
python3 ladder/seed14/verify.py run/before.tsv
python3 scripts/score_ladder.py run/before.tsv ladder/FRONTS.tsv
python3 scripts/score_joined.py --tsv run/joined.tsv ladder/FRONTS.tsv
cmp run/joined.tsv ladder/seed14/joined.tsv
```

[評分程式](https://github.com/swear01/iwls-contest/blob/d143af2cd8942d8a16f614f432d7e24d42ba5566/scripts/score_joined.py) · [階段與對照驗證](https://github.com/swear01/iwls-contest/blob/d143af2cd8942d8a16f614f432d7e24d42ba5566/ladder/seed14/README.md)

## 重新合成與驗證

[蝴蝶網路專頁](Butterfly)列出真值核對、30 個結構重建與等價驗證的指令。只做這些實驗需要原始真值資料及 ABC。輸入對稱搜尋另需原始前緣 AIG。[方法索引](Method)列出第五輪 remap 與第十四輪重組的實驗目錄、輸入需求和指令。Git 快照沒有包含全部 AIG。


<details>
<summary>展開截至第四輪的原始紀錄（數字、路徑與計分口徑均為當時版本）</summary>

### 重跑

所有數字都由 `~/aig-round6/iwls-ladder` 這棵 live tree 產生（檔案太大，沒有進 repository）。`ladder/` 裡的快照只是記錄。

#### 現況與前緣

```sh
cd ~/aig-round6/iwls-ladder
python3 scripts/fam_gap.py ex200 ex201 ex202      # 逐題分數與每個 VBS 深度的 ours/VBS
python3 scripts/front_report.py                  # -> FRONTS.md / FRONTS.tsv（全部 100 題）
python3 scripts/front_report.py ex265 ex276      # 只印某幾題
```

#### 兩張比較圖與本文件

```sh
python3 scripts/front_compare.py                 # -> report/{bench_scores,point_ratio,ratio_cdf}.dat + summary.txt
python3 scripts/front_grid.py                    # -> report/fronts_grid.png（5 × 20 前緣圖）
python3 scripts/report_tex.py                    # -> report/fronts.tex
cd report && pdflatex fronts.tex && pdflatex fronts.tex   # -> fronts.pdf
```

#### 種子與 GPU 階段

```sh
cd ~/aig-round6/iwls-ladder
python3 scripts/build_seeds.py run/smooth/seeds-a-vbs.tsv --host a --part head --take 3
python3 scripts/build_seeds.py run/smooth/seeds-a-plus.tsv --host a --part tail
# --host b 給另一台機器；tag 是深度，必須唯一，否則 polish_compare 直接拒收
```


```sh
cd ~/iwls-contest
AIG_BIN=$HOME/AIG/build/aig python3 scripts/polish_compare.py \
  ~/aig-round6/iwls-ladder/run/fam_gpu_seeds.tsv \
  ~/aig-round6/iwls-ladder/run/gpu-fam/out-plus --caps plus
AIG_BIN=$HOME/AIG/build/aig python3 scripts/polish_compare.py \
  ~/aig-round6/iwls-ladder/run/fam_gpu_seeds.tsv \
  ~/aig-round6/iwls-ladder/run/gpu-fam/out-vbs6 --caps vbs6

cd ~/aig-round6/iwls-ladder
python3 scripts/import_gpu.py run/gpu-fam/out-plus --prefix gpu-fam-plus   # 收點，會自己再 &cec
python3 scripts/import_gpu.py run/gpu-fam/out-vbs6 --prefix gpu-fam-vbs6
```

種子檔格式是 `arm / bench / file / tag`；`front_report.py`、`fam_gap.py` 只讀 `ladder/<bench>/points.tsv`，不會寫入。

#### 版本

`ladder-2026-12-14` 這個 tag 是這份 wiki 的數字快照；之後 live tree 再改，就要重跑上面的指令並更新 wiki。

</details>
