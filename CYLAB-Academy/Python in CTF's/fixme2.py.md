### 題目:
Fix the syntax error in the Python script to print the flag.
### 解法:
### 分析題目程式
題目要求修正 Python 程式中的語法錯誤，讓程式成功印出旗子。

先將題目提供的檔案下載下來，再使用 `cat` 查看程式碼：

`cat fixme2.py`

觀察程式碼後，發現前面定義了 `str_xor()` 函式，利用 XOR 運算解碼 `flag_enc`：
```
flag = str_xor(flag_enc, 'enkidu')
```
接著程式會檢查 `flag` 是否為空字串：
```
# Check that flag is not empty
if flag = "":
  print('String XOR encountered a problem, quitting.')
else:
  print('That is correct! Here\'s your flag: ' + flag)
```
問題出在：
```
if flag = "":
```
Python 的 `=` 是指定運算子，而不是用來比較兩個值是否相等的運算子。這裡的目的是判斷 `flag` 是否為空字串，因此應該使用 `==`。
### 使用 nano 修正語法錯誤
`nano fixme2.py`

將 `=` 改成 `==`：
```
# Check that flag is not empty
if flag == "":
  print('String XOR encountered a problem, quitting.')
else:
  print('That is correct! Here\'s your flag: ' + flag)
```
修改完成後按 `Ctrl + O` 儲存、`Enter` 確認檔名、`Ctrl + X` 退出。
### 執行程式取得旗子
`python3 fixme2.py`

程式會先透過 `str_xor()` 解碼 `flag_enc`，再檢查 `flag` 是否為空字串。由於解碼結果不是空字串，條件 `flag == ""` 為 `False`，程式進入 `else`，印出旗子。
### 解題流程
```
下載 fixme2.py 並用 cat 查看
              ↓
發現 if flag = "": 使用了指定運算子
              ↓
用 nano 將 = 改成 ==
              ↓
執行 python3 fixme2.py
              ↓
取得旗子
```
### 旗子:
academy{3qu4l1ty_n0t_4551gnm3nt_ad29eab9}
