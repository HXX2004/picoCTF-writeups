### 題目:
The points would be inseparable in just the x-dimension, but each point now has a new y-value so the set becomes linearly separable in 2D. Watch the ASCII plot update in real time as you tweak the perceptron weights and bias. Separate the labeled points with a single line to earn the flag.
### 提示:
1.Start with the POINTS command to see how the old 1D x-values were lifted into 2D.
2.Use SET for big changes and ADJUST for fine-tuning the weights.
3.A perceptron learns a linear boundary; look for a line that keeps class 0 points on one side and class 1 points on the other.
### 解法:
### 查看要分類的資料
依照提示 1，先輸入 `POINTS`，查看原本一維的 `x` 值被「抬升」到二維後的座標。

這題的重點是：如果只看 `x`，class 0 和 class 1 的點互相交錯，沒辦法在數線上用一刀分開。但每個點多了一個 `y` 值之後，在平面上就能用一條直線分開了。這也是把資料映射到更高維度，讓原本無法線性分割的資料變得可以分割的概念。
### 設定權重與偏差
觀察 ASCII 圖後，用 `SET` 設定：
```
SET 1 2.5 0
```
也就是 `w1 = 1`、`w2 = 2.5`、`b = 0`，決策邊界為 `x + 2.5y = 0`。`y` 的權重比 `x` 大，代表這條線主要依靠新增的 `y` 值來分類。設定後所有點都被正確分開，取得旗子。
### 解題流程
```
POINTS 查看抬升到二維後的資料點
              ↓
發現只看 x 無法分開，但加上 y 後可以
              ↓
用 SET 設定 w1 = 1、w2 = 2.5、b = 0
              ↓
所有點分類正確，取得旗子
```
### 旗子:
academy{n4ught_bu7_53p4r4b13_c0e17ccc}
