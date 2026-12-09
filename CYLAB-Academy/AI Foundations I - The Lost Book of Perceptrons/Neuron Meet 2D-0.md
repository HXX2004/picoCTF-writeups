### 題目:
Probe a 2D perceptron over the network. Send it pairs of numbers (x, y) and watch whether the neuron fires or not. Use those responses to figure out the decision boundary, then line up the last eight outputs to read the ASCII for `p` (`01110000`) and you'll earn the flag.
### 解法:
### 理解題目要求
和 Neuron Meet 0 一樣，只是這次感知器是二維的，每次要輸入一組 `(x, y)`。目標同樣是讓最後 8 次的輸出排成 `01110000`（字元 `p`）。
### 測試並排出 01110000
依序輸入不同的座標，觀察輸出（格式為「輸入 > 輸出」）：
```
1,2   > 0
2,3   > 1
3,4   > 1
4,5   > 1
0,-1  > 0
-1,-2 > 0
-2,-3 > 0
-3,-4 > 0
```
`(1, 2)` 不觸發，`(2, 3)` 之後開始觸發，往負的方向則都不觸發，決策邊界大約落在 `(1, 2)` 和 `(2, 3)` 之間。

這 8 次的輸出排起來：
```
0 1 1 1 0 0 0 0
```
剛好是 `01110000`，因此拿到旗子。
### 解題流程
```
連線到二維感知器
              ↓
輸入不同的 (x, y)，觀察是否觸發
              ↓
找出 (1,2) 不觸發、(2,3) 觸發
              ↓
安排最後 8 次輸入，讓輸出為 01110000
              ↓
取得旗子
```
### 旗子:
academy{2d_n3ur0n_m3t_8c453797}
