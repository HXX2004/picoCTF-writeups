### 題目:
Files can always be changed in a secret way. Can you find the flag?
### 解法:
### 分析題目
題目說檔案可能經過隱藏的方式修改，因此除了查看圖片本身，也要檢查圖片的中繼資料（Metadata）。

一開始直接查看圖片沒有發現異常，使用 `cat` 看到亂碼，使用 `xxd` 也沒有找到明顯線索，因此改從圖片中繼資料著手。
### 使用 exiftool 檢查中繼資料
`exiftool cat.jpg`

查看圖片的中繼資料後，發現 `Current IPTC Digest` 和 `License` 欄位都出現了看似亂碼的內容。

這些內容可能不是一般文字，而是經過編碼的資料，因此進一步嘗試使用 Base64 解碼。
### 使用 Base64 解碼
將 `Current IPTC Digest` 和 `License` 欄位的內容分別進行 Base64 解碼。

解碼後，發現 `License` 欄位的內容就是題目要求的旗子。

因此，這題不需要修改圖片或分析圖片像素，只要找到藏在中繼資料中的編碼內容，就能取得旗子。
### 解題流程
```
查看題目圖片
              ↓
直接查看圖片、使用 cat 和 xxd
              ↓
沒有找到明顯線索
              ↓
使用 exiftool 檢查 Metadata
              ↓
發現 Current IPTC Digest 和 License 有異常內容
              ↓
嘗試使用 Base64 解碼
              ↓
License 解碼後取得旗子
```
### 旗子:
academy{the_m3tadata_1s_modified}
