### 題目:
Probe a 1D perceptron over the network. Send it integers and watch whether the neuron fires or not. Use those responses to figure out the underlying weight and bias, then submit your guess with the `TEST` command to earn the flag.
### 解法:
### 理解感知器的規則
一維感知器會在以下條件成立時觸發：
```
w * x + b >= 0
```
其中 `x` 是我們輸入的數字，`w` 是權重（weight），`b` 是偏差（bias）。這題要透過測試推出 `w` 和 `b`，再用 `TEST` 提交。
### 測試輸入
- 輸入 `1` ～ `-10` 時，輸出 `Perceptron stays quiet.`
- 輸入 `2` ～ `10` 時，輸出 `Perceptron fires!`

數字越大越容易觸發，代表 `w > 0`，而邊界就在 `1` 和 `2` 之間。
### 推導 w 和 b 的條件
當 `x = 1` 時不觸發：
```
w * 1 + b < 0   →   b < -w
```
當 `x = 2` 時觸發：
```
w * 2 + b >= 0  →   b >= -2w
```
合起來：
```
-2w ≦ b < -w
```
所以只要滿足 `w > 0` 且 `-2w ≦ b < -w`，任何一組 `(w, b)` 都符合觀察結果。例如 `w = 1`、`b = -2`：
- `x = 1`：`1 - 2 = -1 < 0`，不觸發。
- `x = 2`：`2 - 2 = 0 >= 0`，觸發。

用 `TEST` 提交符合條件的 `w` 和 `b`，即可取得旗子。
### 解題流程
```
連線到感知器
              ↓
輸入 -10 ～ 10，觀察觸發情況
              ↓
發現 1 不觸發、2 觸發
              ↓
由 w*x + b >= 0 推出 -2w ≦ b < -w
              ↓
選出符合條件的 w 和 b
              ↓
用 TEST 提交，取得旗子
```
### 旗子:
academy{n3ur0n_expr_7b1f1ea2}
