### 題目:
In RSA, a small e value can be problematic, but what about N? Can you decrypt this?
### 提示:
1.Bits are expensive, I used only a little bit over 100 to save money
### 解法:
### 分析題目檔案
```
Decrypt my super sick RSA:
c: 717608817902276639011922897702552744324264244069272484013719744328086856277690292
n: 1368992139315019955067447961537607041364451719382349005056752379702694554965203011
e: 65537
```
RSA 的安全性建立在「很難把 `n` 分解成兩個質數 `p × q`」上。一旦知道 `p` 和 `q`，就能算出私鑰 `d`，進而解密：
```
φ(n) = (p - 1)(q - 1)
d = e⁻¹ mod φ(n)
m = cᵈ mod n
```
提示說作者為了省錢只用了一百多個位元，這樣的 `n` 太小，可以被直接分解。
### 使用線上 RSA 工具解密
把 `c`、`n`、`e` 放進線上 RSA 解密工具。工具會先分解 `n` 找出 `p`、`q`，再算出私鑰並解密，得到：
```
}2517ca3a_do0g_0n_N_11ams{ymedaca
```
看起來是旗子，但順序是反的。
### 手動翻轉
把字串反過來，得到旗子：
```
academy{sma11_N_n0_g0od_a3ac7152}
```
### 解題流程
```
取得 c、n、e
              ↓
提示表示 n 只有一百多個位元
              ↓
n 太小可以被分解成 p × q
              ↓
用線上 RSA 工具分解並解密
              ↓
得到反轉的字串
              ↓
手動翻轉，取得旗子
```
### 旗子:
academy{sma11_N_n0_g0od_a3ac7152}
