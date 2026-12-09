### 題目:
keygenme-trial.py
### 解法:
### 執行程式，了解題目要做什麼
先執行 `keygenme.py`：

`python3 keygenme.py`

執行後看到：
```
Welcome to the Arcane Calculator, MILLER!

This is the trial version of Arcane Calculator.

___Arcane Calculator___

Menu:
(a) Estimate Astral Projection Mana Burn
(b) [LOCKED] Estimate Astral Slingshot Approach Vector
(c) Enter License Key
(d) Exit Arcane Calculator
```
程式提供幾個功能，其中 `(b)` 被鎖定，而 `(c)` 可以輸入 License Key。因此這題的主要目標是：找出正確的 License Key，解鎖完整版本。
### 分析 License Key 格式
使用 `cat` 查看程式碼，找到：
```
key_part_static1_trial = "academy{1n_7h3_kk3y_of_"
key_part_dynamic1_trial = "xxxxxxxx"
key_part_static2_trial = "}"

key_full_template_trial = key_part_static1_trial + key_part_dynamic1_trial + key_part_static2_trial
```
從這裡可以知道 License Key 的格式：
```
academy{1n_7h3_kk3y_of_XXXXXXXX}
```
- `academy{1n_7h3_kk3y_of_` 是固定的。
- `XXXXXXXX` 是需要找出的 8 個字元。
- `}` 是固定的。

一開始看到 `xxxxxxxx` 時，可能會以為只要直接搜尋這個字串就可以，但繼續往下看 `check_key()` 才發現，這 8 個字元其實是動態產生的。
### 分析 check_key() 如何驗證
首先程式會檢查輸入長度，以及固定的前半段是否完全正確：
```
if len(key) != len(key_full_template_trial):
    return False

i = 0
for c in key_part_static1_trial:
    if key[i] != c:
        return False
    i += 1
```
接著看到最重要的部分：
```
if key[i] != hashlib.sha256(username_trial).hexdigest()[4]:
    return False
```
後面還有 `hexdigest()[5]`、`[3]`、`[6]`、`[2]`、`[7]`、`[1]`、`[8]`。

這代表程式會：
1. 對 `username_trial` 做 SHA-256。
2. 把結果轉成十六進位字串。
3. 按照 `[4] [5] [3] [6] [2] [7] [1] [8]` 的位置取出字元，組成中間的 8 個字元。

要注意 Python 的 index 是從 `0` 開始，所以 `[4]` 是第 5 個字元。
### 找到 username_trial 並計算 SHA-256
從程式執行時的 `Welcome to the Arcane Calculator, MILLER!`，再對照程式碼，確認 `username_trial` 是 `MILLER`。

自己寫一小段 Python 計算：
```
import hashlib

username_trial = "MILLER".encode()
h = hashlib.sha256(username_trial).hexdigest()

print(h)
print(h[4] + h[5] + h[3] + h[6] + h[2] + h[7] + h[1] + h[8])
```
得到動態部分：
```
9edf443b
```
### 輸入 License Key
回到程式選擇 `(c) Enter License Key`，輸入組合好的 Key，成功通過驗證。
### 解題流程
```
執行 keygenme.py，發現需要 License Key
              ↓
閱讀程式碼，找到 Key 的固定部分與動態部分
              ↓
分析 check_key()，發現動態部分來自 SHA-256
              ↓
確認 username_trial 為 MILLER
              ↓
計算 SHA-256 並依 [4][5][3][6][2][7][1][8] 取出字元
              ↓
組合出完整的 License Key
```
### 旗子:
academy{1n_7h3_kk3y_of_9edf443b}
