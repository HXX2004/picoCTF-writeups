### 題目:
There's something in the building. Can you retrieve the flag?
### 提示:
1.There is data encoded somewhere... there might be an online decoder.
### 解法:
### 分析題目
題目提供 `buildings.png` 圖片，提示指出圖片中可能有經過編碼的資料，並建議使用線上解碼工具。因此，我判斷這題可能需要透過圖片解碼或隱寫分析的方式取得旗子。
### 使用線上圖片解碼工具
在先前的 **extensions** 題目中，我曾使用線上工具 [Steganography Online](https://stylesuxx.github.io/steganography/) 分析圖片並成功取得旗子。

因此，這題我沿用之前的方法，將題目提供的 `buildings.png` 交由同一個線上工具處理，進行解碼，最後成功取得旗子。
### 解題流程
```
下載 buildings.png
              ↓
閱讀題目提示，推測圖片中藏有編碼資料
              ↓
使用 extensions 題目用過的 Steganography Online
              ↓
對圖片進行解碼
              ↓
取得旗子
```
### 旗子:
academy{h1d1ng_1n_th3_b1t5}
