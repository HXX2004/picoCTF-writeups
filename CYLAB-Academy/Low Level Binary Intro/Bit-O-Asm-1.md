### 題目:
Can you figure out what is in the eax register? Put your answer in the academy flag format: academy{n} where n is the contents of the eax register in the decimal number base. If the answer was 0x11 your flag would be academy{17}.
### 提示:
1.As with most assembly, there is a lot of noise in the instruction dump. Find the one line that pertains to this question and don't second guess yourself!
### 解法:
### 找出與 eax 有關的指令
題目提供的檔案是一段反組譯後的組合語言，裡面有很多與題目無關的指令。依照提示，只要找出跟 `eax` 有關的那一行即可。

在檔案中找到：
```
mov eax,0x30
```
`mov` 會把右邊的值放進左邊的暫存器，因此執行完後 `eax` 的值就是 `0x30`。
### 轉換成十進位
題目要求以十進位作答：
```
0x30 = 3 × 16 = 48
```
### 解題流程
```
閱讀反組譯的組合語言
              ↓
找出與 eax 有關的指令 mov eax,0x30
              ↓
將 0x30 轉成十進位 48
              ↓
放入 academy{} 格式
```
### 旗子:
academy{48}
