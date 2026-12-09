### 題目:
This file contains more than it seems. Get the flag from garden.jpg.
### 提示:
1.What is a hex editor?
### 解法:
### 分析題目
題目說這個檔案包含了超出表面所見的內容，暗示圖片中可能藏有肉眼看不到的文字或額外資料。

一開始使用 `cat` 查看圖片，只看到亂碼；接著使用 `exiftool` 檢查中繼資料，也沒有發現特別的資訊。

後來查看提示，得知可以使用 Hex Editor 檢查圖片的原始資料，因此轉向分析圖片的二進位內容。
### 使用 strings 提取可讀文字
`strings garden.jpg`

`strings` 可以從二進位檔案中提取可讀的字串，因此適合用來尋找隱藏在圖片資料中的文字。

接著直接搜尋 academy 的旗子前綴：

`strings garden.jpg | grep -i "academy{"`

指令中的 `|` 會將 `strings` 的輸出傳給 `grep`，而 `grep -i` 會忽略大小寫，搜尋包含 `academy{` 的文字。

執行後，成功找到旗子。
### 解題流程
```
下載 garden.jpg
              ↓
使用 cat 查看圖片，看到亂碼
              ↓
使用 exiftool 檢查 Metadata，沒有發現特別資訊
              ↓
根據提示改用 Hex Editor 的思路
              ↓
使用 strings 提取可讀文字
              ↓
使用 grep 搜尋 "academy{"
              ↓
成功找到旗子
```
### 旗子:
academy{more_than_m33ts_the_3y36ce6556e}
