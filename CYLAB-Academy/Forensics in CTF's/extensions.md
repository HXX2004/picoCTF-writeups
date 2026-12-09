### 題目:
This is a really weird text file. Can you find the flag? Get the flag from TXT.
### 提示:
1.How do operating systems know what kind of file it is? (It's not just the ending!)
### 解法:
### 分析題目
提示表示，檔案類型不一定由副檔名決定，因此需要確認檔案的實際格式。
### 下載並檢查檔案
下載題目提供的 `flag.txt` 後，先使用 `cat` 查看內容：

`cat flag.txt`

終端機顯示大量亂碼，代表檔案內容不像一般文字。由於副檔名是 `.txt`，但內容無法正常閱讀，因此需要進一步確認實際檔案格式：

`file flag.txt`

工具辨識出檔案實際上是 PNG 圖片，而不是一般文字檔。這表示檔案只是使用 `.txt` 作為副檔名，實際內容仍然是圖片資料。
### 嘗試尋找圖片中的線索
確認檔案格式後，先嘗試從可讀字串及檔案資訊尋找旗子：
```
strings flag.txt | grep -i "academy{"
exiftool flag.txt
xxd flag.txt
```
這些指令沒有找到有用的線索，因此無法直接透過可讀文字或目前看到的檔案資訊取得旗子。
### 使用圖片隱寫工具進一步分析
在參考其他解法後，我了解到，圖片除了可以直接顯示影像，也可能利用隱寫術將訊息藏在圖片資料中。

因此，我將檔案重新命名為 PNG：

`mv flag.txt flag.png`

重新命名不會改變檔案內容，只是讓檔名符合實際圖片格式，方便後續使用圖片工具處理。

接著使用線上工具 [Steganography Online](https://stylesuxx.github.io/steganography/) 進一步分析圖片。上傳後工具會把圖片顯示出來，這時才發現旗子其實直接寫在圖片上，不需要真的做隱寫解碼。這題的重點就是「副檔名騙人」：只要用正確的格式打開檔案，答案就在眼前。
### 解題流程
```
下載 flag.txt
              ↓
使用 cat 查看內容，出現大量亂碼
              ↓
使用 file 確認實際格式，發現是 PNG
              ↓
使用 strings、exiftool、xxd，未找到有效線索
              ↓
參考解法，進一步嘗試圖片隱寫分析
              ↓
重新命名為 flag.png，用 Steganography Online 開啟
              ↓
圖片顯示出來，旗子直接寫在圖上
```
### 旗子:
academy{now_you_know_about_extensions}
