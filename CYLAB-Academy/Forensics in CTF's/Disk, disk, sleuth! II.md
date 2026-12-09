### 題目:
All we know is the file with the flag is named `down-at-the-bottom.txt`... dds2-alpine.flag.img.gz
### 解法:
### 分析題目
題目提供一個磁碟映像檔 `dds2-alpine.flag.img.gz`，並說明旗子所在的檔案名稱為 `down-at-the-bottom.txt`。

因此，這題的目標不是直接搜尋旗子內容，而是利用 Sleuth Kit（TSK）分析磁碟映像檔，先找到指定檔案，再讀取其中的內容。
### 下載並解壓縮磁碟映像檔
先切換到 `/tmp` 目錄，再下載題目提供的檔案並解壓縮：
```
cd /tmp
wget <題目提供的下載連結>
gunzip dds2-alpine.flag.img.gz
ls -lh
```
解壓縮後得到 `dds2-alpine.flag.img`，這是接下來要分析的磁碟映像檔。
### 嘗試使用 ffind、ifind 和 fsstat
一開始嘗試執行：
```
ffind down-at-the-bottom.txt
fsstat dds2-alpine.flag.img
ifind down-at-the-bottom.txt
```
但這些指令沒有成功。原因是 `ffind` 需要磁碟映像檔及 inode 編號，`ifind` 也需要指定搜尋條件；此外，`fsstat` 無法直接辨識整個映像檔的檔案系統。
### 確認磁碟映像檔的分割區格式
`mmstat dds2-alpine.flag.img`

輸出結果為：
```
dos
```
這表示映像檔使用 DOS 分割區表格式。由於真正的檔案系統位於其中一個分割區，因此需要先確認分割區的起始位置：

`mmls /tmp/dds2-alpine.flag.img`

`mmls` 可以列出磁碟映像檔中的分割區資訊，包括起始 sector、結束 sector 與分割區長度。
### 搜尋指定檔案
確認 Linux 分割區的起始 sector 後，使用 `fls` 遞迴列出檔案，並搜尋題目指定的檔名。若分割區起始位置為 `2048`：

`fls -o 2048 -r -p /tmp/dds2-alpine.flag.img | grep "down-at-the-bottom.txt"`

參數用途：
- `-o 2048`：指定檔案系統在映像檔中的起始 sector，數值需依 `mmls` 的實際結果調整。
- `-r`：遞迴列出子目錄中的檔案。
- `-p`：顯示檔案的完整路徑。
- `grep "down-at-the-bottom.txt"`：篩選出符合題目指定檔名的結果。

這一步可以找到目標檔案及其 inode 編號。
### 讀取檔案並取得旗子
找到目標檔案的 inode 編號後，使用 `icat` 讀取檔案內容：

`icat -o 2048 /tmp/dds2-alpine.flag.img <inode編號>`

將 `<inode編號>` 替換成 `fls` 實際查到的數字，即可輸出檔案內容。檔案裡的旗子是用 ASCII art 畫出來的，每個字元都包在一個圓圈裡：
```
  _     _     _     _     _     _     _     _
 / \   / \   / \   / \   / \   / \   / \   / \
( a ) ( c ) ( a ) ( d ) ( e ) ( m ) ( y ) ( { ) ...
 \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/
```
所以這題用 `srch_strings | grep "academy{"` 是找不到的，一定要找到檔案把內容讀出來，再依序把圓圈裡的字元串起來，才是完整的旗子。
### 解題流程
```
下載 dds2-alpine.flag.img.gz 並解壓縮
              ↓
mmstat 確認分割區格式
              ↓
mmls 查看分割區，確認起始 sector
              ↓
fls -o <起始sector> -r -p 遞迴列出檔案
              ↓
grep 搜尋目標檔名，取得 inode 編號
              ↓
icat 讀取檔案內容
              ↓
取得旗子
```
### 旗子:
academy{f0r3ns1c4t0r_n0v1c3_82cef7b7}
