### 題目:
Play with the weight and bias of a 1D perceptron on a number line. Adjust the parameters until every labeled point is classified correctly and you will earn the flag.
### 提示:
1.Start with the POINTS command to see the labeled data you need to classify.
2.SET changes both weight and bias at once; ADJUST lets you nudge them.
3.A 1D perceptron splits the line at a threshold; move the boundary so class 0 points stay on one side and class 1 points on the other.
### 解法:
### 查看要分類的資料
依照提示 1，先輸入 `POINTS` 查看數線上有哪些點，以及每個點屬於 class 0 還是 class 1。
### 理解一維感知器
一維感知器會在 `w * x + b >= 0` 時輸出 1，否則輸出 0。它其實就是在數線上切一刀：
```
門檻 x = -b / w
```
`w > 0` 時，門檻右邊是 class 1，左邊是 class 0。所以目標是調整 `w` 和 `b`，讓門檻落在 class 0 和 class 1 的點之間。
### 設定權重與偏差
依照提示 2，用 `SET` 一次設定兩個參數：
```
SET 1 -1
```
也就是 `w = 1`、`b = -1`，門檻落在 `x = 1`。設定後所有點都被正確分類，取得旗子。
### 解題流程
```
POINTS 查看資料點
              ↓
理解一維感知器就是在數線上切一刀
              ↓
用 SET 設定 w = 1、b = -1
              ↓
所有點分類正確，取得旗子
```
### 旗子:
academy{0n3_d_thr35h0ld_f458f97b}
