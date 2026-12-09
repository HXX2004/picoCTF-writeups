### 題目:
Probe a 2D perceptron over the network. Send it integer pairs (x, y) and watch whether the neuron fires or not. Use those responses to figure out the underlying integer weights and bias, then submit your guess with the `TEST` command to earn the flag.
### 解法:
### 理解感知器的規則
二維感知器的規則是：
```
w1 * x + w2 * y + b >= 0   → 輸出 1（觸發）
w1 * x + w2 * y + b <  0   → 輸出 0（不觸發）
```
這題要推出整數的 `w1`、`w2`、`b`，再用 `TEST` 提交。
### 測試輸入
| 輸入 (x, y) | 結果 | 代表的不等式 |
|---|---|---|
| `0 1` | stays quiet | `w2 + b < 0` |
| `1 0` | stays quiet | `w1 + b < 0` |
| `0 3` | stays quiet | `3 * w2 + b < 0` |
| `3 0` | fires | `3 * w1 + b >= 0` |
| `3 3` | fires | `3 * w1 + 3 * w2 + b >= 0` |
### 推導 w1、w2、b 的條件
1. 比較 `(1, 0)` 不觸發、`(3, 0)` 觸發：`x` 變大後從不觸發變成觸發，所以 `w1 > 0`。
2. 由 `w1 + b < 0` 和 `w1 > 0` 可知 `b < -w1 < 0`，所以 `b` 是負的。
3. `(0, 1)` 和 `(0, 3)` 都不觸發，代表只增加 `y` 不足以讓總和變成非負數，`w2` 比 `w1` 小得多，甚至可能是負的。

再多測試幾個 `y` 不同的點，把 `w2` 的範圍縮小。題目規定猜測只要「對範圍內每一個整數點的輸出都一致」就算正確，所以不一定要猜到跟題目完全一樣的數字。
### 找出答案
把所有觀察結果放在一起看：
- `(1, 0)` 不觸發、`(3, 0)` 觸發，邊界在 `x = 1` 和 `x = 3` 之間。
- 不管 `y` 怎麼變，只要 `x` 一樣，結果就一樣，代表 `y` 根本不影響輸出，`w2 = 0`。
- 再測 `(2, 0)`，就能確定邊界的位置。

最後得到 `w1 = 1`、`w2 = 0`、`b = -3`，也就是只要 `x >= 3` 就觸發。用 `TEST` 提交：
```
TEST 1 0 -3
Perfect match! Here is your flag:
```
### 解題流程
```
連線到二維感知器
              ↓
輸入多組 (x, y)，記錄觸發情況
              ↓
把每個結果寫成不等式
              ↓
推出 w1 > 0、b < 0
              ↓
發現 y 不影響輸出，w2 = 0
              ↓
確定邊界在 x = 3，得到 w1 = 1、b = -3
              ↓
TEST 1 0 -3，取得旗子
```
### 旗子:
academy{n3ur0n_expr_2d_5e3144d9}
