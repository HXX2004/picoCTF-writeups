### 題目:
Download this image and find the flag.
### 提示:
1.We know the end sequence of the message will be `$t3g0`.
### 解法:
### 分析題目
提示中的 `$t3g0` 是重要線索，讓我聯想到 Steganography（隱寫術）。因此，我推測旗子可能被隱藏在圖片資料中，而不是直接以一般文字呈現。
### 使用工具檢查圖片
一開始，我先嘗試使用以下工具尋找線索：
```
strings <圖片檔名>
exiftool <圖片檔名>
xxd <圖片檔名>
```
- `strings`：搜尋檔案中可讀取的字串。
- `exiftool`：檢查圖片的 metadata。
- `xxd`：以十六進位格式查看檔案內容。

這些指令都沒有找到有用的資訊，因此我推測，訊息可能不是直接儲存在可讀文字或 metadata 中，需要進一步使用圖片隱寫分析工具。
### 使用 zsteg 分析隱寫資訊
根據提示，我改用專門分析圖片隱寫資訊的 `zsteg`：

`zsteg -a <圖片檔名>`

`-a` 代表分析多種可能的隱寫方式。`zsteg` 會嘗試不同的像素通道、位元及資料排列方式，協助找出圖片中可能隱藏的訊息。執行後，成功找到以 `$t3g0` 結尾的旗子。
### 解題流程
```
下載題目圖片
              ↓
查看提示 $t3g0，推測與圖片隱寫術有關
              ↓
嘗試 strings、exiftool、xxd，未找到有用線索
              ↓
使用 zsteg -a 分析圖片
              ↓
找到隱藏訊息，取得旗子
```
### 旗子:
academy{7h3r3_15_n0_5p00n_7e497237}
