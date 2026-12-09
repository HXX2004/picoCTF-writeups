### 題目:
main calls a function that multiplies eax by a constant. The flag for this challenge is that constant in decimal base. If the constant you find is 0x1000, the flag will be academy{4096}.
### 提示:
1.A function can be referenced by either its name or its starting address in gdb.
### 解法:
### 反組譯 main
```
   0x000000000040111c <+0>:  endbr64
   0x0000000000401120 <+4>:  push   %rbp
   0x0000000000401121 <+5>:  mov    %rsp,%rbp
=> 0x0000000000401124 <+8>:  sub    $0x20,%rsp
   0x0000000000401128 <+12>: mov    %edi,-0x14(%rbp)
   0x000000000040112b <+15>: mov    %rsi,-0x20(%rbp)
   0x000000000040112f <+19>: movl   $0x28e,-0x4(%rbp)
   0x0000000000401136 <+26>: movl   $0x0,-0x8(%rbp)
   0x000000000040113d <+33>: mov    -0x4(%rbp),%eax
   0x0000000000401140 <+36>: mov    %eax,%edi
   0x0000000000401142 <+38>: call   0x401106 <func1>
   0x0000000000401147 <+43>: mov    %eax,-0x8(%rbp)
   0x000000000040114a <+46>: mov    -0x4(%rbp),%eax
   0x000000000040114d <+49>: leave
   0x000000000040114e <+50>: ret
```
`<+38>` 呼叫了 `func1`，題目說的「把 eax 乘上常數的函式」就是它。
### 反組譯 func1
依照提示，函式可以用名稱或起始位址來指定，所以直接：
```
(gdb) disas func1
```
```
Dump of assembler code for function func1:
   0x0000000000401106 <+0>:  endbr64
   0x000000000040110a <+4>:  push   %rbp
   0x000000000040110b <+5>:  mov    %rsp,%rbp
=> 0x000000000040110e <+8>:  mov    %edi,-0x4(%rbp)
   0x0000000000401111 <+11>: mov    -0x4(%rbp),%eax
   0x0000000000401114 <+14>: imul   $0x3269,%eax,%eax
   0x000000000040111a <+20>: pop    %rbp
   0x000000000040111b <+21>: ret
```
注意這行：
```
imul $0x3269,%eax,%eax
```
將 `0x3269` 和 `eax` 相乘，結果存回 `eax`，所以常數就是 `0x3269`。
### 轉換成十進位
```
0x3269 = 12905
```
### 解題流程
```
反組譯 main
              ↓
發現 main 呼叫 func1
              ↓
disas func1 反組譯函式
              ↓
找到 imul $0x3269,%eax,%eax
              ↓
將 0x3269 轉成十進位 12905
```
### 旗子:
academy{12905}
