### 題目:
This program has constructed the flag using hex ascii values. Identify the flag text by disassembling the program.
### 提示:
1.The flag starts with 61
2.The combined range of hex-ascii for English alphabets and numerical digits is from 30 to 7A.
3.Online hex-ascii converters can be helpful.
### 解法:
### 反組譯 main
用 gdb 反組譯程式後，可以看到 `main` 裡有一長串 `movb` 指令，每一行都把一個位元組寫進堆疊上的相鄰位置：
```
<main+27>  movb $0x61,-0x30(%rbp)
<main+31>  movb $0x63,-0x2f(%rbp)
<main+35>  movb $0x61,-0x2e(%rbp)
<main+39>  movb $0x64,-0x2d(%rbp)
<main+43>  movb $0x65,-0x2c(%rbp)
<main+47>  movb $0x6d,-0x2b(%rbp)
<main+51>  movb $0x79,-0x2a(%rbp)
<main+55>  movb $0x7b,-0x29(%rbp)
<main+59>  movb $0x41,-0x28(%rbp)
<main+63>  movb $0x53,-0x27(%rbp)
<main+67>  movb $0x43,-0x26(%rbp)
<main+71>  movb $0x49,-0x25(%rbp)
<main+75>  movb $0x49,-0x24(%rbp)
<main+79>  movb $0x5f,-0x23(%rbp)
<main+83>  movb $0x49,-0x22(%rbp)
<main+87>  movb $0x53,-0x21(%rbp)
<main+91>  movb $0x5f,-0x20(%rbp)
<main+95>  movb $0x45,-0x1f(%rbp)
<main+99>  movb $0x41,-0x1e(%rbp)
<main+103> movb $0x53,-0x1d(%rbp)
<main+107> movb $0x59,-0x1c(%rbp)
<main+111> movb $0x5f,-0x1b(%rbp)
<main+115> movb $0x36,-0x1a(%rbp)
<main+119> movb $0x41,-0x19(%rbp)
<main+123> movb $0x37,-0x18(%rbp)
<main+127> movb $0x33,-0x17(%rbp)
<main+131> movb $0x46,-0x16(%rbp)
<main+135> movb $0x43,-0x15(%rbp)
<main+139> movb $0x35,-0x14(%rbp)
<main+143> movb $0x38,-0x13(%rbp)
<main+147> movb $0x7d,-0x12(%rbp)
```
提示說旗子以 `61` 開頭，而 `0x61` 就是字元 `a`，對應 `academy{` 的第一個字母。所以這一串數值就是用十六進位 ASCII 一個字一個字拼出旗子。
### 將十六進位轉成 ASCII
依照寫入的位址順序（`-0x30` 到 `-0x12`），把每個 `movb` 的數值放進 ASCII 轉換器：
```
61 63 61 64 65 6d 79 7b → academy{
41 53 43 49 49 5f       → ASCII_
49 53 5f                → IS_
45 41 53 59 5f          → EASY_
36 41 37 33 46 43 35 38 → 6A73FC58
7d                      → }
```
所有數值都落在提示說的 `30` 到 `7A` 範圍內（`7b`、`7d` 是大括號），組合起來就是完整的旗子。
### 解題流程
```
用 gdb 反組譯程式
              ↓
發現一連串 movb 寫入單一位元組
              ↓
0x61 = a，對應 academy 的開頭
              ↓
依照位址順序取出所有數值
              ↓
用 ASCII 轉換器轉成文字
              ↓
取得旗子
```
### 旗子:
academy{ASCII_IS_EASY_6A73FC58}
