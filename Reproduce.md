# 重跑

所有數字都由 `~/aig-round6/iwls-ladder` 這棵 live tree 產生（檔案太大，沒有進 repository）。`ladder/` 裡的快照只是記錄。

## 現況與前緣

```sh
cd ~/aig-round6/iwls-ladder
python3 scripts/fam_gap.py ex200 ex201 ex202      # 逐題分數與每個 VBS 深度的 ours/VBS
python3 scripts/front_report.py                  # -> FRONTS.md / FRONTS.tsv（全部 100 題）
python3 scripts/front_report.py ex265 ex276      # 只印某幾題
```

## 兩張比較圖與本文件

```sh
python3 scripts/front_compare.py                 # -> report/{bench_scores,point_ratio,ratio_cdf}.dat + summary.txt
python3 scripts/front_grid.py                    # -> report/fronts_grid.png（5 × 20 前緣圖）
python3 scripts/report_tex.py                    # -> report/fronts.tex
cd report && pdflatex fronts.tex && pdflatex fronts.tex   # -> fronts.pdf
```

## 種子與 GPU 階段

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

## 版本

`ladder-2026-12-14` 這個 tag 是這份 wiki 的數字快照；之後 live tree 再改，就要重跑上面的指令並更新 wiki。
