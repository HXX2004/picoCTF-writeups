### 題目:
We found a brand new type of encryption, can you break the secret code? (Wrap with academy{}) cbdabldadbplblcnpfpnpapapecpcn new_caesar.py
### 提示:
1.How does the cipher work if the alphabet isn't 26 letters?
2.Even though the letters are split up, the same paradigms still apply
### 解法:
### 分析題目程式
題目提供的 `new_caesar.py`：
```
import string

LOWERCASE_OFFSET = ord("a")
ALPHABET = string.ascii_lowercase[:16]

def b16_encode(plain):
	enc = ""
	for c in plain:
		binary = "{0:08b}".format(ord(c))
		enc += ALPHABET[int(binary[:4], 2)]
		enc += ALPHABET[int(binary[4:], 2)]
	return enc

def shift(c, k):
	t1 = ord(c) - LOWERCASE_OFFSET
	t2 = ord(k) - LOWERCASE_OFFSET
	return ALPHABET[(t1 + t2) % len(ALPHABET)]

flag = "redacted"
key = "redacted"
assert all([k in ALPHABET for k in key])
assert len(key) == 1

b16 = b16_encode(flag)
enc = ""
for i, c in enumerate(b16):
	enc += shift(c, key[i % len(key)])
print(enc)
```
閱讀程式後，發現加密分成兩個步驟：
1. `b16_encode()`：把每個字元轉成 8 位元二進位，拆成前 4 位與後 4 位，各自對應到 `a`～`p` 這 16 個字母。所以一個字元會變成兩個字母。
2. `shift()`：用一個字母當金鑰，對每個字母做位移，但這次是在 16 個字母裡循環（`% 16`），而不是 26 個。

另外 `assert len(key) == 1` 告訴我們金鑰只有一個字母，而且必須在 `a`～`p` 之中，所以只有 16 種可能，可以全部試一遍。
### 撰寫反向程式
想要解開，就需要把步驟反過來：先反向位移，再把每兩個字母還原成一個字元。
```
import string

LOWERCASE_OFFSET = ord("a")
ALPHABET = string.ascii_lowercase[:16]

# 將密文填入這裡
ciphertext = "cbdabldadbplblcnpfpnpapapecpcn"

def unshift(c, k):
    """反向位移，還原 B16 編碼字母"""
    c_index = ord(c) - LOWERCASE_OFFSET
    k_index = ord(k) - LOWERCASE_OFFSET
    return ALPHABET[(c_index - k_index) % len(ALPHABET)]

def b16_decode(encoded):
    """每兩個 a-p 字母還原成一個原始字元"""
    if len(encoded) % 2 != 0:
        raise ValueError("B16 編碼長度必須是偶數")
    decoded = ""
    for i in range(0, len(encoded), 2):
        high = ALPHABET.index(encoded[i])
        low = ALPHABET.index(encoded[i + 1])
        byte = (high << 4) | low
        decoded += chr(byte)
    return decoded

# key 僅有一個字母，逐一嘗試 a-p
for key in ALPHABET:
    shifted_back = ""
    for c in ciphertext:
        shifted_back += unshift(c, key)
    plaintext = b16_decode(shifted_back)
    print(f"Key = {key} | Plaintext = {plaintext!r}")
```
### 找出可讀的結果
在 16 個結果中，最接近可讀文字的是：
```
Key = m | Plaintext = 'et_tu?_a91448ca'
```
`et tu?` 出自凱薩被刺殺時說的「Et tu, Brute?」（還有你嗎，布魯圖？），符合題目的凱薩主題。依照題目要求，放入 `academy{}` 中提交。
### 解題流程
```
閱讀 new_caesar.py
              ↓
發現加密分成 b16_encode 與 shift 兩步
              ↓
金鑰只有一個字母，只有 16 種可能
              ↓
撰寫反向程式：先 unshift 再 b16_decode
              ↓
暴力嘗試 a～p 所有金鑰
              ↓
key = m 時得到 et_tu?_a91448ca
              ↓
放入 academy{} 中提交
```
### 旗子:
academy{et_tu?_a91448ca}
