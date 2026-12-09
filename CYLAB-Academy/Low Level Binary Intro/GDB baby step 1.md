### 題目:
Can you figure out what is in the eax register at the end of the main function? Put your answer in the academy flag format: academy{n} where n is the contents of the eax register in the decimal number base. If the answer was 0x11 your flag would be academy{17}.
### 提示:
1.gdb is a very good debugger to use for this problem and many others!
2.main is actually a recognized symbol that can be used with gdb commands.
### 解法:
### 使用 gdb 開啟程式
這題是要練習使用 gdb，因此進到 Webshell 後，先替題目提供的 `debugger0_a` 加上執行權限，再用 gdb 開啟：

`chmod +x debugger0_a`

`gdb -q debugger0_a`

`-q` 代表安靜模式，不顯示 gdb 的版本資訊。
### 設定斷點並反組譯 main
依照提示 2，`main` 可以直接當作 gdb 指令的符號使用：
```
(gdb) break main
(gdb) r
(gdb) disas
```
1. `break main`：在 `main` 設定斷點。
2. `r`：執行程式，停在斷點。
3. `disas`：反組譯目前所在的函式。

在反組譯結果中看到：
```
mov $0x86342,%eax
```
這行把 `0x86342` 放進 `eax`，也是 `main` 結束前 `eax` 的值。
### 轉換成十進位
```
0x86342 = 549698
```
### 解題流程
```
替 debugger0_a 加上執行權限
              ↓
用 gdb 開啟程式
              ↓
break main 設定斷點並執行
              ↓
disas 反組譯 main
              ↓
找到 mov $0x86342,%eax
              ↓
將 0x86342 轉成十進位 549698
```
### 旗子:
academy{549698}
