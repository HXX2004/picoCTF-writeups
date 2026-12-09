### 題目:
Play with the weights and bias of a 2D perceptron while watching an ASCII plot update in real time. Tune the parameters so that the decision boundary separates all of the labeled points and you will earn the flag.
### 提示:
1.Start with the POINTS command to see the labeled data you need to classify.
2.Use SET for big changes and ADJUST for fine-tuning the weights.
3.A perceptron learns a linear boundary; look for a line that keeps class 0 points on one side and class 1 points on the other.
### 解法:
### 查看要分類的資料
依照提示 1，先輸入 `POINTS`，查看平面上每個點的座標與類別。程式也會畫出 ASCII 圖，可以直接看到點的分布。
### 理解二維感知器
二維感知器會在下列條件成立時輸出 1：
```
w1 * x + w2 * y + b >= 0
```
它的決策邊界是一條直線：
```
w1 * x + w2 * y + b = 0
```
目標是讓 class 0 的點都在直線的一側，class 1 的點都在另一側。
### 設定權重與偏差
觀察 ASCII 圖中點的分布後，用 `SET` 設定：
```
SET 1 1 1
```
也就是 `w1 = 1`、`w2 = 1`、`b = 1`，決策邊界為 `x + y + 1 = 0`。設定後 ASCII 圖即時更新，所有點都被正確分開，取得旗子。
### 解題流程
```
POINTS 查看資料點與 ASCII 圖
              ↓
理解決策邊界是一條直線
              ↓
用 SET 設定 w1 = 1、w2 = 1、b = 1
              ↓
所有點分類正確，取得旗子
```
### 旗子:
academy{11n34r1y_53p4r4813_70c164db}
