# 這一系列學到了什麼
一、整體學習歷程
這個系列依序練習圖片、磁碟映像檔與網路封包三種常見的鑑識題型。Sleuthkit Intro 與 Sleuthkit Apprentice 的解法放在 Sleuthkit Series 資料夾。

1. 圖片的中繼資料與可讀字串（information、Glory of the Garden）
   圖片除了像素，也可能在 Metadata 中藏有 Base64 編碼的內容；當圖片本身和 Metadata 都沒有線索時，可以用 strings 搭配 grep 從原始資料中搜尋旗子。

2. SVG 隱藏文字（Enhance!）
   SVG 是 XML 格式的文字檔，文字可能被設定成極小字體或白色而看不到；旗子被拆散到多個 tspan 時，要先取出再重新組合。

3. 磁碟映像檔（Disk, disk, sleuth!、Disk, disk, sleuth! II）
   srch_strings 適合快速搜尋可讀文字；要找特定檔案時，先用 mmls 找分割區起始 sector，再用 fls 找 inode，最後用 icat 讀取內容。

4. 檔案格式與圖片隱寫（extensions、St3g0、What Lies Within）
   副檔名不等於實際格式，可以用 file 確認；strings、exiftool、xxd 找不到線索時，要改用 zsteg 或線上隱寫工具分析。

5. 網路封包（Packets Primer）
   用 Wireshark 觀察封包的 Hex 與 ASCII 內容，再用 Follow TCP Stream 查看完整通訊。
