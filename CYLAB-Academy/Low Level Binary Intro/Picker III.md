### 題目:
Can you figure out how this program works to get the flag?
### 提示:
1.Is there any way to modify the function table?
### 解法:
### 分析題目程式
這題和 Picker II 一樣有 `win()` 函式，但程式不再讓我們直接輸入函式名稱，而是改用「函式表」（function table）：
- 程式裡有一個全域字串 `func_table`，依序存放 4 個函式名稱，每個名稱都用空白補到固定長度。
- 選單輸入數字 1～4 時，程式會從 `func_table` 取出對應位置的名稱，再用 `eval()` 呼叫它。
- 其中有一個 `write_variable` 功能，可以指定任意全域變數的名稱，並寫入新的值。

`win` 不在函式表裡，所以正常操作選單沒辦法呼叫它。
### 修改函式表
提示問的是「有沒有辦法修改函式表？」。既然 `write_variable` 可以修改任何全域變數，就可以直接改寫 `func_table`，把其中一個函式名稱換成 `win`。

原本的函式表是 4 個名稱，每個用空白補到 32 個字元，總長度 128：
```
print_table                     read_variable                   write_variable                  getRandomNumber                 
```
`check_table()` 只檢查總長度是不是 128，`write_variable` 的 `filter_value()` 只擋 `;`、`(`、`)`，所以可以直接寫入一個帶引號的字串。

操作步驟：
1. 選單輸入 `3`，執行第三個函式 `write_variable`。
2. 變數名稱輸入 `func_table`。
3. 新的值輸入把第一格換成 `win` 的字串（`win` 後面補 29 個空白，其餘三格維持原樣，前後加上雙引號）：
```
"win                             read_variable                   write_variable                  getRandomNumber                 "
```
4. 回到選單輸入 `1`，程式就會從函式表取出 `win` 並呼叫它。
### 將輸出轉回文字
`win()` 會把旗子的每個字元轉成十六進位後印出，例如：
```
0x61 0x63 0x61 0x64 0x65 0x6d 0x79 0x7b 0x37 0x68 0x31 0x35 0x5f ...
```
把這串數值放進 hex 轉 ASCII 的工具，就能還原出 `academy{...}` 格式的旗子。
### 解題流程
```
閱讀題目程式
              ↓
發現選單是透過 func_table 決定要呼叫的函式
              ↓
win 不在函式表中，無法直接呼叫
              ↓
利用 write_variable 改寫 func_table
              ↓
把第一格換成 win，並維持原本的長度
              ↓
選擇 1 呼叫 win()
              ↓
將十六進位輸出轉成 ASCII，取得旗子
```
### 旗子:
academy{7h15_15_wh47_w3_g37_w17h_u53r5_1n_ch4rg3_3e57e558}
