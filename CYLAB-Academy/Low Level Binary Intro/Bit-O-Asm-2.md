### 題目:
Can you figure out what is in the eax register? Put your answer in the academy flag format: academy{n} where n is the contents of the eax register in the decimal number base. If the answer was 0x11 your flag would be academy{17}.
### 提示:
1.PTR's or 'pointers', reference a location in memory where values can be stored.
### 解法:
### 找出與 eax 有關的指令
這次 `eax` 不是直接被設定成一個數值，而是從記憶體中讀取：
```
<+15>: mov DWORD PTR [rbp-0x4],0x9fe1a
<+22>: mov eax,DWORD PTR [rbp-0x4]
```
1. `<+15>`：把 `0x9fe1a` 存進記憶體位置 `[rbp-0x4]`。
2. `<+22>`：再把 `[rbp-0x4]` 裡的值讀進 `eax`。

依照提示，`DWORD PTR [rbp-0x4]` 就是指向記憶體中某個位置的指標，所以 `eax` 最後拿到的值就是先前存進去的 `0x9fe1a`。
### 轉換成十進位
```
0x9fe1a = 654874
```
### 解題流程
```
閱讀反組譯的組合語言
              ↓
發現 0x9fe1a 先存進 [rbp-0x4]
              ↓
eax 再從 [rbp-0x4] 讀出該值
              ↓
將 0x9fe1a 轉成十進位 654874
              ↓
放入 academy{} 格式
```
### 旗子:
academy{654874}
