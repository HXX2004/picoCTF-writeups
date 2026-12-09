### 題目:
Decrypt this message.
### 提示:
1.Caesar cipher tutorial
### 解法:
### 分析題目
題目檔案直接給了一串看起來像旗子的內容：
```
academy{mbyccsxqdrobelsmyxwxeyvmah}
```
但直接提交是錯的，因為大括號裡的內容經過凱薩密碼（Caesar Cipher）加密。

凱薩密碼會把每個字母往後位移固定的距離，例如位移 3 時 `a → d`、`b → e`。因為英文字母只有 26 個，所以最多只有 25 種可能的位移量。
### 列出所有位移結果
用線上 Caesar cipher 工具把每一種位移的結果都列出來，逐一檢查哪一個看起來像可以閱讀的英文。

在位移 10 的結果中出現：
```
crossingtherubiconmnuolcqx
```
可以讀出 `crossing the rubicon`（渡過盧比孔河，也是凱薩的典故），後面接著一串隨機字元，拿這個放回 `academy{}` 中提交就對了。
### 解題流程
```
取得題目給的密文
              ↓
直接提交失敗，判斷內容經過凱薩密碼加密
              ↓
用線上工具列出所有位移結果
              ↓
找出可以閱讀的英文 crossingtherubicon...
              ↓
放回 academy{} 中提交
```
### 旗子:
academy{crossingtherubiconmnuolcqx}
