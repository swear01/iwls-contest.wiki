# IWLS 2026 合成方法索引

先選題目和深度上限，再問哪個結構曾經有效。[續跑摘要](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/ladder/HANDOFF.md)列下一輪候選，[第十四輪](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/ladder/seed14/README.md)列實驗與分數，[前緣快照](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/ladder/FRONTS.tsv)存每個保留點的來源。[第十五輪](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/experiments/2026-seed15/README.md)另存實驗前緣，加入不對稱子樹搜尋與蝴蝶網路的選擇性解碼。下方歷史工具涵蓋到第十四輪。

## 查一個點的來歷

```sh
python3 scripts/seed_history.py ex286
python3 scripts/seed_history.py ex258 --depth 17 --details
```

只需 repo 和 Python。第一條列每輪固定分及最大的面積改善。第二條可看到 ex258 的 17 層上限從 15,624 → 5,279 → 368 → 365 → 363。再少一層，卻仍要 2,174 個 AND。搜尋時先確認卡在哪一條路徑。

[查詢工具](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/scripts/seed_history.py)讀第六至十四輪的 `benchmarks.tsv`、`depths.tsv` 和 `ledger.tsv`。只有改善的凍結目標會寫入深度歷史。`--details` 列符合座標的全部候選，同座標可能有多種電路。看最佳解實際用了哪一份，請查 `FRONTS.tsv`。

## 怎麼選下一個實驗

| 現象 | 先試什麼 | 判斷依據 |
|---|---|---|
| 只差一兩層，面積突然變幾倍 | 按每個輸出的到達時間混用電路。先換最晚的輸出，重算共享後的總面積 | [平方器](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed6/sq.py)只讓過深的中間位取平坦電路。整顆換成平坦表很貴 |
| 很淺卻很大 | 從較深兩至四層的緊湊解往回壓，保留每一輪成功點 | [第五輪前綴](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed5/shallow.py)交替 `&if -g`、`&dch -f`。ex280 的 15 層從 330 降到 174 |
| 深處整段面積偏大 | 分離符號與尺度，依可達輸入擬合尾數、捨入界線，僅對剩下的例外修正 | [浮點擬合](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/fpfit.md)記錄精度和加法器取捨。ex220 有 3,527@69 和 3,002@137 兩種用途 |
| 新結構單獨落敗 | 各留少數結構差異大的候選，在同樣預算下精修，再試逐輸出共用 | [第六輪](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/ladder/seed6/README.md)對受支配種子做過 GPU 試驗。保留原始版和後處理版，避免把參數掃描算成新架構 |
| 覆蓋已滿，仍差幾個 AND | 以真值找可替代的內部訊號，允許兩個節點一起改。檢查實際可共用的子圖及深度 | [雙節點搜尋](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed12/pair.py)與[選解器](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed12/extract.py)。求解器的最優性只涵蓋給定候選池 |
| 同一招有時有效有時變差 | 用相同起點與亂數逐對比較，逐深度合併 | [第十四輪對照](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/ladder/seed14/control.tsv)開啟局部搜尋後，161 個起點有 44 個縮小、11 個增大、106 個持平，合計多省 72 個 AND |

單一結構的效果要看對照實驗。下表的數字也包含混合、ABC 或後續精修的結果，不能把整輪增益都歸給單一技巧。

## 100 題的結構入口

| 題號 ex | 優先保留的拆法與踩過的坑 | 程式 |
|---|---|---|
| 200–202、220–222 | 指數函數按可達輸入求單一捨入門檻。淺層按指數和正負分表，深層共用定點乘法和殘差 | [擬合](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/fpexp_fit.py) · [分表](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed6/exp.py) · [後續](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed12/exp.py) |
| 203–205、223–225 | 對數先預測輸出指數，交集求可接受的捨入範圍。接近 1 的消去要分開處理，兩張全寬直表成本高 | [分段](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed8/logs.py) · [log2](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed8/logtwo.py) |
| 206–207、226–227 | 三角函數先縮減角度、摺疊象限。把指數修正併入插值加法，試並行正規化。ex207 有 7,227@102 和 6,818@147 | [擬合](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/fptrig_fit.py) · [融合](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed6/trig.py) · [波形](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed10/waves.py) |
| 208–210、228–230 | 雙曲與 sigmoid 利用奇對稱或互補，按區間預測殘差。先算修正表和加法成本，近零三次項也可能更大 | [sinh](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed8/sinh.py) · [sigmoid](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed8/sig.py) |
| 211–215、231–235 | 倒數、平方與根號按指數奇偶拆尾數。ex232 分四輸入小表，尾數欄 424 就要向指數進位 | [淺層](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed13/shallowfp.py) · [平方](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed14/square.py) |
| 216–219、236–239 | 三次方與根按指數除以三的餘數分路，再跨輸出共用。ex236 的 31 層由 769 降到 729 | [三次根](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed13/croot.py) · [重組](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/replay_mix.py) |
| 240、245 | FP8 加法分開對齊與消去路徑，交換輸入找共用訊號。整張差值修正表曾大於既有前緣 | [加法](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed14/add.py) · [對稱](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed14/mirror.py) |
| 241–243、246–248 | 乘除依指數選修正，次正規數另走短路。餘數利用除數 5、7 的週期，縮減指數差 | [乘除](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed14/fpmd.py) · [餘數](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed8/fmod.py) |
| 244、249 | hypot 只保留影響捨入的尺度差，利用輸入可交換性 | [hypot](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed11/hypot.py) |
| 250–254 | dot 與 FMA 用精確部分積、分視窗預先捨入。用兩組編碼查一張聯合表，表面積容易失控 | [dot](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed9/dp.py) · [FMA](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed8/fma.py) |
| 255–264 | 乘法按關鍵輸出群選壓縮樹和最終加法器。ex258 的 16 層仍是 2,174 對 535 | [乘法](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed13/mul.py) · [關鍵輸出](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed13/critical.py) |
| 265–269 | 整數除法用商門檻加小例外。按每個除數全展開或先乘倒數的對照成本高 | [門檻](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed11/div.py) · [對照](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed6/div.py) |
| 270–274 | 平方摺疊對稱部分積，依輸出混用深淺兩套邏輯，之後只重做最慢進位 | [混用](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed6/sq.py) · [平方](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed10/sq.py) |
| 275–279 | 整數根號從平方區間的共同前綴與門檻重用切入。保留餘數法負例，避免只換參數重跑 | [根號](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed12/sqrt.py) · [餘數](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed13/residue.py) |
| 280–284 | 前綴鏡像消去 XOR，二次項化成置位數的次低位。兩候選資料相同時可放寬控制 | [前綴](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed11/prefix.py) |
| 285–289 | 蝴蝶網路首層是相鄰排序。原始 key 全程固定，層內讀同一快照，缺搭檔就直通 | [研究](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/experiments/2026-butterfly/README.md) · [產生器](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/butterfly_study.py) |
| 290–294 | 旋轉與 chi 比較八路和分段選擇，滿 16 位時可移動最後半圈旋轉 | [旋轉](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed9/rotate.py) |
| 295–299 | 環狀 CA 把每對更新寫成兩個 MAJ。偶數環可利用旋轉，奇數尾端要另處理 | [MAJ](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed6/ca.py) · [旋轉](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed10/orbit.py) · [奇數](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed11/odd.py) |

## 重建與驗收

下列指令從 repo 根目錄跑，輸出目錄要新建。`SRC` 指向 ex280 的既有 AIG。`RUN` 是原始實驗目錄，需保留 TSV 指向的 AIG 和相鄰輪次。ABC 驗證另需 `data/truth`。

```sh
mkdir -p run
RUN="$HOME/aig-round6/iwls-ladder/run/seed14"
python3 gen/seed5/shallow.py ex280 "$SRC" --out run/g3
python3 gen/replay_mix.py closing --run-dir "$RUN" --bench ex236 --out run/closing
python3 gen/replay_mix.py fusion --run-dir "$RUN" --bench ex255 --out run/fusion
g++ -std=c++17 -O3 gen/seed12/resynth.cpp -o run/resynth
python3 gen/replay_mix.py neighbor --engine run/resynth --run-dir "$RUN" --bench ex255 --out run/neighbor
for kind in g3 closing fusion neighbor; do
  python3 scripts/seed_batch.py "run/$kind/manifest.tsv" --out "run/$kind-check"
done
```

- [重組入口](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/replay_mix.py)保留候選加入順序。`closing` 以 `checknow.tsv` 起跑，`fusion` 和 `neighbor` 以 `broad.tsv` 起跑。實測重建 ex236 的 20 份和 ex255 的 3 份，與原檔逐位元相同，ABC 量測與等價檢查通過。這是抽驗。
- 早期 `finalmix` 使用 [share.py](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/gen/seed12/share.py)，從 `stage5` 開始，依序讀 `stage4、stage3、early、before`。第十二輪再加當時已有的 `*raw.tsv`（排序），面積／節點／cut 上限為 7200／120000／95。第十三輪再加前一輪 `stage5、before`，上限為 8500／140000／105。兩輪都用 `joint` 和 `area depth`。
- [批次驗證](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/scripts/seed_batch.py)檢查原始真值表等價性及 ABC 座標。合併前比較同深度或更淺的最小 AND，保留未被支配的點，包括超過最深固定上限的小電路。最後用[兩種口徑](https://github.com/swear01/iwls-contest/blob/1ebfa5f35acf33dbe0e786a65c9227e387a572d1/ladder/seed14/README.md)分開重算。
- 版本庫保存方法、量測和來源。早期一次性原型、ABC 快取、全部中間 AIG 沒有完整封存。限時搜尋也可能因執行環境不同而變動。


<details>
<summary>展開截至第四輪的原始紀錄（數字、路徑與計分口徑均為當時版本）</summary>

### 做法：從缺深度到補上深度

#### 1. 計分決定策略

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

#### 2. Band assignment

每題按 VBS 深度分佈切成兩段，兩段用不同產生器：

- **淺段**（`L ≤ 約 1.3 ×` 語意結構的 dmin）：通用表層方法 — collapse、SOP/ISOP、BDD、`&if` 目標深度分解；家族裡的 `matrix`、`table`、`cofactor`、`interval` 屬這一類
- **深段**：語意結構（digit、restoring、prefix adder、矩陣乘積），面積小但深度天生較深
- **中段**：ABC 後處理（`&deepsyn`、`dg`/`g8`/`sopb`、`dc2`、`resub`）與跨題 cone stitching 收面積

前緣 = 兩段的聯集；冠軍隊伍（Ningbo 淺端、NUP 深端）也是這個形狀。

#### 3. 家族與旋鈕（本輪實際使用的）

| 家族 | 適用 | 真正推動深度的旋鈕 |
|---|---|---|
| `fp8matrix` / `fp8parallel` / `fp8correct` / `fp8residue` / `fp8splice` | FP8 一元與二元 | 平行 normal/subnormal 路徑、`--sign-plane`、`--split-hidden`、`--pack fuse/stack`、逐輸出重映射 |
| `dotfma_matrix` / `product` / `split252` / `grid` / `hybrid` | 矩陣、乘積、加權門檻 | 葉節點 `--leaf dc`、`--sign late`、`--top/--beam` 混合候選、F4 切法 |
| `udiv_table` / `rect` / `patch` / `bucket` / `interval` / `digit` / `resub` | 無號除法 | comparator+exception 的 `guard/micro/coopt`、冪次商區間 + mul3 carry-save、radix 與迭代展開度 |
| `isqrt_cofactor` / `factored` / `interval` / `digit` / `nonrest` / `stitch` | 整數平方根 | 高位 cofactor 的 `highK-range/relax`、ISOP 共同項分解、`isqrt(X)>>j = isqrt(X>>2j)` 跨題接線 |
| `mulsq`、`ca_*`、`generic` | 乘法/平方、ring CA、其餘 | 壓縮器拓撲、前綴加法器稀疏度、每級輪數 K、`&if -K` 目標深度 |
| **GPU 階段** | 全部 | 固定深度上限的 `resyn2rs` + `polish` 面積最小化 |

每個骨架（一族 × 一整排旋鈕值）都要 `&cec` 對原始真值表驗證，不等價直接丟；只有 Pareto 前緣上、且 `&cec` 通過的候選才登記進 `ladder/<bench>/points.tsv`。

#### 4. GPU 階段（本輪新增的部分）

`polish_compare.py` 對每個前緣種子，先在指定的深度上限下跑 GPU 掃描（`resyn2rs`），再做固定深度面積最小化（`polish`），並在寫點前自己再 `&cec` 一次。兩種 caps：

- `plus`：seed 深度 + {0, 2, 5, 10, 20} 與 dmin
- `vbs6`：dmin 之後在 VBS 深度上均勻取 5 個

在 athena（RTX 4090）上實測，78 個種子兩輪共 1,850 個候選、全部通過，成本 193 GPU 秒，換到 20 題 +66.12 分。**注意**：引擎路徑是 `AIG_BIN`，athena 的 PATH 上沒有 `aig`，不設就是 `[Errno 2] … PosixPath('aig')`，`jobs.tsv` 記成 `gpu_error`——不要推論成「這台沒有 GPU」。

#### 5. 硬規則

- 每個計分的點都必須對原始真值表 `&cec` 通過；不等價不准計分
- 主 I/O 沒有 don't care，候選必須與完全指定的真值表全等價；don't care 只用在結構內部的不可達狀態
- 不要依賴 `&ttopt`（我們的 ABC build 會 assert）
- 新東西只寫在自己的目錄；不要動 `iwls-sem/`、`iwls-seed/` 既有資料

完整版：[`PLAYBOOK.md`](https://github.com/swear01/iwls-contest/blob/ladder-2026-12-14/ladder/PLAYBOOK.md)

</details>
