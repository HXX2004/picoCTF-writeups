### 題目:
Can you abuse the oracle?
An attacker was able to intercept communications between a bank and a fintech company. They managed to get the message (ciphertext) and the password that was used to encrypt the message.
### 提示:
1.Crytography Threat models: chosen plaintext attack.
2.OpenSSL can be used to decrypt the message. e.g openssl enc -aes-256-cbc -d ...
3.The key to getting the flag is by sending a custom message to the server by taking advantage of the RSA encryption algorithm.
4.Minimum requirements for a useful cryptosystem is CPA security.
### 解法:
### 分析題目檔案
這次給了 2 個檔案：
1. `secret.enc`：開頭是 `Salted__`，代表是用 OpenSSL 的 AES 加密過的檔案，也就是真正的訊息。
2. `password.enc`：一串很大的數字，是 AES 密碼經過 RSA 加密後的密文 `c`。

所以解題順序是：先想辦法拿到 AES 的密碼，再用 OpenSSL 解開 `secret.enc`。
### 理解 Oracle
題目伺服器是一個「Oracle」，可以幫我們：
- **加密（E）**：輸入任意明文，回傳 RSA 加密後的結果。
- **解密（D）**：輸入任意密文，回傳解密後的結果，但如果直接送 `password.enc` 的密文，伺服器會拒絕。

所以不能直接請伺服器解密，必須換個方式。
### 利用 RSA 的乘法性質
RSA 加密是 `c = mᵉ mod n`，它有一個特性：兩個密文相乘，等於兩個明文相乘後再加密。
```
E(a) × E(b) = aᵉ × bᵉ = (a × b)ᵉ = E(a × b)
```
利用這個性質：
1. 選 `E` 請 Oracle 加密 `2`。要注意 Oracle 會把輸入當成文字，所以實際加密的是字元 `2` 的編碼 `0x32`（十進位 50）：
```
encoded cleartext as Hex m: 32

ciphertext (m ^ e mod n) 4707619883686427763240856106433203231481313994680729548861877810439954027216515481620077982254465432294427487895036699854948548980054737181231034760249505
```
2. 計算 `c' = c × E(0x32)`，也就是 `E(0x32 × m)`。
3. 選 `D` 把 `c'` 送去解密。因為 `c'` 不等於原本的 `c`，Oracle 會正常解密，回傳 `0x32 × m`：
```
decrypted ciphertext as hex (c ^ d mod n): afb02fb9bc4
```
4. 再除以 `0x32`，就得到原本的明文 `m`。

```
0xafb02fb9bc4 ÷ 0x32 = 0x3838613132
```
把 `m` 從十六進位轉成文字，就是 AES 的密碼 `88a12`。這就是提示說的選擇明文攻擊（Chosen Plaintext Attack）：只要能自訂要加密的訊息，「教科書式」的 RSA 就不安全。
### 使用 OpenSSL 解密訊息
拿到密碼後，依照提示 2，用 OpenSSL 解開 `secret.enc`：

`openssl enc -aes-256-cbc -d -in secret.enc -k 88a12`

得到旗子。
### 解題流程
```
取得 secret.enc 與 password.enc
              ↓
理解 password.enc 是 AES 密碼的 RSA 密文
              ↓
Oracle 拒絕直接解密 password.enc
              ↓
請 Oracle 加密 2，得到 E(0x32)
              ↓
送出 c × E(0x32) 給 Oracle 解密，得到 0x32 × m
              ↓
除以 0x32 並轉成文字，取得 AES 密碼 88a12
              ↓
用 openssl 解密 secret.enc，取得旗子
```
### 旗子:
academy{su((3ss_(r@ck1ng_r3@_88a127f1}
