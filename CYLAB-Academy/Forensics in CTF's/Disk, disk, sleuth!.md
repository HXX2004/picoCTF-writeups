### 題目:
Use `srch_strings` from the sleuthkit and some terminal-fu to find a flag in this disk image. dds1-alpine.flag.img.gz
### 解法:
### 分析題目
題目要求使用 The Sleuth Kit（TSK）中的 `srch_strings`，從磁碟映像檔中找出旗子。

題目提供的檔案為 `dds1-alpine.flag.img.gz`，是一個經過 gzip 壓縮的磁碟映像檔。

可以判斷這題的重點是搜尋磁碟映像中的可讀文字，而不是分析磁碟分割區。因此，使用 `srch_strings` 搜尋字串，再搭配 `grep` 篩選旗子。
### 下載並解壓縮磁碟映像檔
使用 Webshell 時應將檔案下載並解壓縮至 `/tmp` 目錄，因此先切換目錄：

`cd /tmp`

接著使用 `wget` 下載題目提供的檔案：

`wget <題目提供的下載連結>`

下載完成後，使用 `gunzip` 解壓縮：

`gunzip dds1-alpine.flag.img.gz`

解壓縮後得到 `dds1-alpine.flag.img`，大小約 128 MB，接著就可以使用 `srch_strings` 分析磁碟映像檔。
### 使用 srch_strings 搜尋旗子
`srch_strings /tmp/dds1-alpine.flag.img | grep -i "academy{"`

指令分成兩個部分：
- `srch_strings /tmp/dds1-alpine.flag.img`：從磁碟映像檔中搜尋可讀字串。
- `| grep -i "academy{"`：將搜尋結果傳給 `grep`，只顯示包含 `academy{` 的文字；`-i` 表示忽略大小寫。

由於磁碟映像檔可能包含大量資料，直接輸出所有可讀字串不容易找到目標，因此使用 `grep` 篩選旗子的前綴，可以快速定位相關內容。執行後，成功找到旗子。
### 解題流程
```
閱讀題目，確認使用 srch_strings
              ↓
切換至 /tmp 目錄
              ↓
使用 wget 下載磁碟映像檔
              ↓
使用 gunzip 解壓縮，取得 dds1-alpine.flag.img
              ↓
使用 srch_strings 搜尋可讀字串
              ↓
搭配 grep 篩選 academy{
              ↓
成功找到旗子
```
### 旗子:
academy{f0r3ns1c4t0r_n30phyt3_85ec725c}
