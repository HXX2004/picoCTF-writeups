### 題目:
Can you figure out what is in the eax register? Put your answer in the academy flag format: academy{n} where n is the contents of the eax register in the decimal number base. If the answer was 0x11 your flag would be academy{17}.
### 提示:
1.Not everything in this disassembly listing is optimal.
### 解法:
### 閱讀反組譯內容
```
<+0>:  endbr64
<+4>:  push   rbp
<+5>:  mov    rbp,rsp
<+8>:  mov    DWORD PTR [rbp-0x14],edi
<+11>: mov    QWORD PTR [rbp-0x20],rsi
<+15>: mov    DWORD PTR [rbp-0xc],0x9fe1a
<+22>: mov    DWORD PTR [rbp-0x8],0x4
<+29>: mov    eax,DWORD PTR [rbp-0xc]
<+32>: imul   eax,DWORD PTR [rbp-0x8]
<+36>: add    eax,0x1f5
<+41>: mov    DWORD PTR [rbp-0x4],eax
<+44>: mov    eax,DWORD PTR [rbp-0x4]
<+47>: pop    rbp
<+48>: ret
```
### 逐行追蹤 eax
先整理記憶體中的值：
```
DWORD PTR [rbp-0xc] = 0x9fe1a
DWORD PTR [rbp-0x8] = 0x4
```
接著追蹤 `eax` 的變化：
| 位置 | 指令 | eax |
|---|---|---|
| `<+29>` | `mov eax,DWORD PTR [rbp-0xc]` | `0x9fe1a` |
| `<+32>` | `imul eax,DWORD PTR [rbp-0x8]` | `0x9fe1a × 0x4` |
| `<+36>` | `add eax,0x1f5` | `(0x9fe1a × 0x4) + 0x1f5` |

`<+41>` 和 `<+44>` 只是把 `eax` 存進記憶體再讀回來，值沒有改變，這就是提示說的「不是每一行都是最佳化的」。
### 計算結果
```
eax = (0x9fe1a × 0x4) + 0x1f5
    = (654874 × 4) + 501
    = 2619496 + 501
    = 2619997
```
### 解題流程
```
閱讀反組譯的組合語言
              ↓
整理記憶體中的值 0x9fe1a 與 0x4
              ↓
追蹤 mov、imul、add 對 eax 的影響
              ↓
忽略存回又讀出的多餘指令
              ↓
計算 (654874 × 4) + 501 = 2619997
              ↓
放入 academy{} 格式
```
### 旗子:
academy{2619997}
