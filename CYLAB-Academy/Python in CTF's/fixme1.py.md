### 題目:
Fix the syntax error in this Python script to print the flag.
### 解法:
### 分析題目程式
題目要求修正 Python 程式中的語法錯誤，讓程式成功印出旗子。

先將題目提供的檔案下載下來，再使用 `cat` 查看程式碼：

`cat fixme1.py`

觀察到程式中有一段：
```
flag_enc = chr(0x04) + chr(0x0d) + chr(0x0a) + chr(0x0d) + chr(0x01) + chr(0x18) + chr(0x1c) + chr(0x15) + chr(0x5a) + chr(0x07) + chr(0x00) + chr(0x46) + chr(0x0b) + chr(0x1a) + chr(0x5a) + chr(0x1d) + chr(0x1d) + chr(0x2a) + chr(0x06) + chr(0x1c) + chr(0x5a) + chr(0x5c) + chr(0x55) + chr(0x40) + chr(0x3a) + chr(0x08) + chr(0x5d) + chr(0x5a) + chr(0x53) + chr(0x40) + chr(0x52) + chr(0x0f) + chr(0x0f) + chr(0x14)

flag = str_xor(flag_enc, 'enkidu')
  print('That is correct! Here\'s your flag: ' + flag)
```
`print()` 前面多了空格，但它不在任何程式區塊裡，Python 會因為縮排錯誤而無法執行。
### 修正程式碼
使用 `nano` 編輯檔案：

`nano fixme1.py`

將 `print()` 前面多餘的空格刪除，改成：
```
flag = str_xor(flag_enc, 'enkidu')
print('That is correct! Here\'s your flag: ' + flag)
```
修改完成後：
1. 按 `Ctrl + O` 儲存。
2. 按 `Enter` 確認檔名。
3. 按 `Ctrl + X` 退出。
### 執行程式取得旗子
`python3 fixme1.py`

修正縮排後，程式就能正常執行，並印出旗子。
### 解題流程
```
下載 fixme1.py 並用 cat 查看
              ↓
發現 print() 前面多了空格
              ↓
用 nano 刪除多餘的縮排
              ↓
執行 python3 fixme1.py
              ↓
取得旗子
```
### 旗子:
academy{1nd3nt1ty_cr1515_f63757ad}
