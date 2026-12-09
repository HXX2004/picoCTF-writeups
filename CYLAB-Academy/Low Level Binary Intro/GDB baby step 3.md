### 題目:
Now for something a little different. 0x2262c96b is loaded into memory in the main function. Examine byte-wise the memory that the constant is loaded in by using the GDB command x/4xb addr. The flag is the four bytes as they are stored in memory. If you find the bytes 0x11 0x22 0x33 0x44 in the memory location, your flag would be: academy{0x11223344}.
### 提示:
1.You'll need to breakpoint the instruction after the memory load.
2.Use the gdb command x/4xb addr with the memory location as the address addr to examine. GDB manual page.
3.Any registers in addr should be prepended with $ like $rbp.
4.Don't use square brackets for addr
5.What is endianness?
### 解法:
### 反組譯 main
```
   0x0000000000401106 <+0>:  endbr64
   0x000000000040110a <+4>:  push   %rbp
   0x000000000040110b <+5>:  mov    %rsp,%rbp
=> 0x000000000040110e <+8>:  mov    %edi,-0x14(%rbp)
   0x0000000000401111 <+11>: mov    %rsi,-0x20(%rbp)
   0x0000000000401115 <+15>: movl   $0x2262c96b,-0x4(%rbp)
   0x000000000040111c <+22>: mov    -0x4(%rbp),%eax
   0x000000000040111f <+25>: pop    %rbp
   0x0000000000401120 <+26>: ret
```
`<+15>` 把 `0x2262c96b` 存進記憶體位置 `-0x4(%rbp)`，也就是 `rbp - 4`。
### 查看記憶體中的位元組
依照提示 1，要在存入記憶體的下一行設定斷點，接著用 `x/4xb` 逐位元組查看：
```
(gdb) break *main+22
(gdb) run
(gdb) x/4xb $rbp-4
```
得到的位元組順序是：
```
0x6b  0xc9  0x62  0x22
```
### 理解小端序（Little-endian）
你會注意到位元組順序是相反的。這叫做小端序，意思是對於任何給定的數字，最低有效位元組先寫入。大端序則相反，也比較符合人的習慣，最高有效位元組先寫入。小端序是 x86-64 組合語言的特性。
```
原本的數值：0x22 62 c9 6b
記憶體中：  0x6b c9 62 22
```
題目要求的是「在記憶體中儲存的順序」，所以旗子就是 `0x6bc96222`。
### 解題流程
```
反組譯 main
              ↓
找到 0x2262c96b 被存進 rbp-4
              ↓
在存入後的下一行設定斷點
              ↓
x/4xb $rbp-4 逐位元組查看記憶體
              ↓
理解小端序，位元組順序相反
              ↓
得到 0x6bc96222
```
### 旗子:
academy{0x6bc96222}
