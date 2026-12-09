### 題目:
Can you figure out what is in the eax register? Put your answer in the academy flag format: academy{n} where n is the contents of the eax register in the decimal number base. If the answer was 0x11 your flag would be academy{17}.
### 提示:
1.Don't tell anyone I told you this, but you can solve this problem without understanding the compare/jump relationship.
2.Of course, if you're really good, you'll only need one attempt to solve this problem.
### 解法:
### 閱讀反組譯內容
```
<+0>:  endbr64
<+4>:  push   rbp
<+5>:  mov    rbp,rsp
<+8>:  mov    DWORD PTR [rbp-0x14],edi
<+11>: mov    QWORD PTR [rbp-0x20],rsi
<+15>: mov    DWORD PTR [rbp-0x4],0x9fe1a
<+22>: cmp    DWORD PTR [rbp-0x4],0x2710
<+29>: jle    0x55555555514e <main+37>
<+31>: sub    DWORD PTR [rbp-0x4],0x65
<+35>: jmp    0x555555555152 <main+41>
<+37>: add    DWORD PTR [rbp-0x4],0x65
<+41>: mov    eax,DWORD PTR [rbp-0x4]
<+44>: pop    rbp
<+45>: ret
```
### 理解 cmp 與跳轉
- `cmp`：比較兩個值，結果會影響接下來的條件跳轉。
- `jle`：如果「小於或等於」就跳轉。
- `jmp`：無條件跳轉，一定會跳到目標位置。

跳轉的目標可以從位址右邊尖括號內的函式名稱與偏移量判斷，例如 `<main+37>` 就是跳到 `<+37>` 那一行。
### 追蹤程式流程
```
DWORD PTR [rbp-0x4] = 0x9fe1a = 654874
cmp DWORD PTR [rbp-0x4],0x2710   → 比較 654874 和 10000
```
因為 `654874 > 10000`，`jle` 的條件不成立，所以不會跳到 `<+37>`，而是繼續執行 `<+31>`：
```
sub DWORD PTR [rbp-0x4],0x65
654874 - 101 = 654773
```
接著 `<+35>` 的 `jmp` 直接跳到 `<+41>`，跳過了 `add` 那一行：
```
mov eax,DWORD PTR [rbp-0x4]
eax = 654773
```
### 解題流程
```
閱讀反組譯的組合語言
              ↓
將 0x9fe1a 與 0x2710 轉成十進位比較
              ↓
654874 > 10000，jle 不跳轉
              ↓
執行 sub，654874 - 101 = 654773
              ↓
jmp 跳過 add，直接把值放進 eax
              ↓
放入 academy{} 格式
```
### 旗子:
academy{654773}
