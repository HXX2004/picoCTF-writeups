# 這一系列學到了什麼
一、整體學習歷程
這個系列從「觀察」感知器開始，接著「推導」它的參數，最後自己「調整」參數完成分類。

1. Neuron Meet 0、Neuron Meet 2D-0：觀察感知器
   輸入不同的數字或座標，觀察神經元是否觸發，找出決策邊界，並安排輸入讓最後 8 次輸出排成 p 的 ASCII（01110000）。

2. Neuron Express 0、Neuron Express 2D-0：推導權重與偏差
   感知器在 w*x + b >= 0 時觸發。把每次觀察寫成不等式，就能推出 w 和 b 的範圍，再用 TEST 提交。

3. Perceptron Play 1D Alpha、Perceptron Play Alpha：調整參數完成分類
   先用 POINTS 查看資料點，再用 SET 設定權重與偏差。一維感知器是在數線上切一刀，二維感知器則是在平面上畫一條直線。

4. Perceptron Play Naught：升到更高維度
   只看 x 無法分開的資料，加上新的 y 值後就能在平面上用一條直線分開，這是把資料映射到更高維度的概念。
