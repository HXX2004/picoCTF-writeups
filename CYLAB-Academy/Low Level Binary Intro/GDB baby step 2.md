### 題目:
Can you figure out what is in the eax register at the end of the main function? Put your answer in the academy flag format: academy{n} where n is the contents of the eax register in the decimal number base. If the answer was 0x11 your flag would be academy{17}.
### 提示:
1.You could calculate eax yourself, or you could set a breakpoint for after the calculcation and inspect eax to let the program do the heavy-lifting for you.
### 解法:
### 反組譯 main
```
0x0000000000401106 <+0>:  endbr64
0x000000000040110a <+4>:  push   rbp
0x000000000040110b <+5>:  mov    rbp,rsp
0x000000000040110e <+8>:  mov    DWORD PTR [rbp-0x14],edi
0x0000000000401111 <+11>: mov    QWORD PTR [rbp-0x20],rsi
0x0000000000401115 <+15>: mov    DWORD PTR [rbp-0x4],0x1e0da
0x000000000040111c <+22>: mov    DWORD PTR [rbp-0xc],0x25f
0x0000000000401123 <+29>: mov    DWORD PTR [rbp-0x8],0x0
0x000000000040112a <+36>: jmp    0x401136 <main+48>
0x000000000040112c <+38>: mov    eax,DWORD PTR [rbp-0x8]
0x000000000040112f <+41>: add    DWORD PTR [rbp-0x4],eax
0x0000000000401132 <+44>: add    DWORD PTR [rbp-0x8],0x1
0x0000000000401136 <+48>: mov    eax,DWORD PTR [rbp-0x8]
0x0000000000401139 <+51>: cmp    eax,DWORD PTR [rbp-0xc]
0x000000000040113c <+54>: jl     0x40112c <main+38>
0x000000000040113e <+56>: mov    eax,DWORD PTR [rbp-0x4]
0x0000000000401141 <+59>: pop    rbp
0x0000000000401142 <+60>: ret
```
這段程式中有一個迴圈（`<+38>` 到 `<+54>`），會重複把計數器的值加到 `[rbp-0x4]`，自己手算比較麻煩。依照提示，可以讓程式自己算完，再直接查看 `eax`。
### 在計算完成後設定斷點
`<+56>` 會把最終結果放進 `eax`，因此在它的下一行 `<+59>` 設定斷點，確保 `<+56>` 已經執行：
```
(gdb) break *main+59
(gdb) run
(gdb) info registers eax
```
1. `break *main+59`：在目標指令之後的下一條指令設定斷點。
2. `run`：執行程式，直到停在斷點。
3. `info registers eax`：以十六進位和十進位兩種形式顯示 `eax` 的值。

得到 `eax` 的值為 `307019`。
### 驗證
也可以自己算一次：迴圈從 0 加到 `0x25f - 1 = 606`。
```
0x1e0da + (0 + 1 + ... + 606)
= 123098 + 183921
= 307019
```
和 gdb 的結果一致。
### 解題流程
```
反組譯 main
              ↓
發現 eax 由迴圈計算而來
              ↓
在 main+59 設定斷點
              ↓
run 執行到斷點
              ↓
info registers eax 查看結果
              ↓
得到 307019
```
### 旗子:
academy{307019}
