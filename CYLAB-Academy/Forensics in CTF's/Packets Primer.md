### 題目:
Download the packet capture file and use packet analysis software to find the flag.
### 提示:
1.Wireshark, if you can install and use it, is probably the most beginner friendly packet analysis software product.
### 解法:
### 分析題目
題目要求下載封包擷取檔，並使用封包分析軟體找出旗子。依照提示，我選擇使用 Wireshark 開啟題目提供的封包檔案，檢查其中的網路封包。
### 使用 Wireshark 檢查封包
開啟封包檔案後，我逐一檢查封包，並觀察封包詳細資訊中的十六進位與 ASCII 內容。

在檢查過程中，我發現其中一個封包的十六進位與 ASCII 轉儲內容，看起來像是包含旗子的字串，因此判斷這個封包可能與目標訊息有關。
### 追蹤 TCP 串流
找到可疑封包後，我在該封包上按右鍵，選擇：

**Follow → TCP Stream**

Wireshark 會將同一條 TCP 連線中的相關資料整理成串流，方便查看雙方傳輸的完整通訊內容，而不必只依賴單一封包。透過追蹤 TCP 串流，看到：
```
a c a d e m y { p 4 c k 3 7 _ 5 h 4 r k _ 7 f f 5 a 1 b 3 }
```
旗子的每個字元之間都有空格，這也是直接搜尋 `academy{` 找不到的原因。把空格拿掉，就是旗子。
### 解題流程
```
下載封包擷取檔
              ↓
使用 Wireshark 開啟檔案
              ↓
逐一檢查封包內容
              ↓
在 Hex / ASCII 轉儲中發現疑似旗子的資料
              ↓
右鍵選擇 Follow TCP Stream
              ↓
查看完整 TCP 通訊內容，取得旗子
```
### 旗子:
academy{p4ck37_5h4rk_7ff5a1b3}
