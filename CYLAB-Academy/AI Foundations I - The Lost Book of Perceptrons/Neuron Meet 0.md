### 題目:
Probe a 1D perceptron over the network. Send it numbers and watch whether the neuron fires or not. Use those responses to figure out the decision boundary, then line up the last eight outputs to read the ASCII for `p` (`01110000`) and you'll earn the flag.
### 解法:
### 理解題目要求
題目提供一個一維感知器（perceptron），輸入一個數字後，它會回答「觸發（1）」或「不觸發（0）」。

目標有兩個：
1. 透過測試找出決策邊界（從哪個數字開始會觸發）。
2. 讓「最後 8 次」的輸出依序排成 `01110000`，也就是字元 `p` 的 ASCII 二進位。
### 測試並找出決策邊界
依序輸入不同的數字，觀察輸出（格式為「輸入 > 輸出」）：
```
1  > 0
2  > 1
3  > 1
4  > 1
0  > 0
-1 > 0
-2 > 0
-3 > 0
```
可以看出 `1` 以下都不觸發，`2` 以上都會觸發，決策邊界就在 `1` 和 `2` 之間。
### 排出 01110000
這 8 次輸入剛好就是最後 8 次的輸出：
```
輸出：0 1 1 1 0 0 0 0
```
排起來就是 `01110000`，也就是 `p` 的 ASCII，因此拿到旗子。
### 解題流程
```
連線到感知器
              ↓
輸入不同數字，觀察是否觸發
              ↓
找出決策邊界：1 不觸發、2 觸發
              ↓
安排最後 8 次輸入：1、2、3、4、0、-1、-2、-3
              ↓
輸出排成 01110000（p）
              ↓
取得旗子
```
### 旗子:
academy{n3ur0n_m3t_227803d1}
