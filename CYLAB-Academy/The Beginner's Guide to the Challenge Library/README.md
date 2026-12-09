# 這一系列學到的重點
這個學習路徑涵蓋各種類別的入門題，大多數題目放在各自主題的資料夾：General-Skills-in-CTFs、PW Crack Series（之後補上）、Forensics in CTF's（Enhance!）、Vault Door Series（vault-door-training）、Low Level Binary Intro（buffer overflow 0）。這裡放的是只出現在這個路徑的題目。

1. **不要只看變數名稱，要看驗證函式：** keygenme-py 的 `xxxxxxxx` 只是佔位，真正的答案藏在 `check_key()` 裡。遇到 Keygen / License 類型的題目，可以優先尋找 check、verify、validate 這類函式。
2. **SHA-256 不一定是拿來直接比對：** 這題是從 Hash 的特定位置取出字元，所以看到 Hash 時，要繼續看程式「怎麼使用 Hash」。
3. **Python 的字串索引從 0 開始：** `h[4]` 代表第 5 個字元。
4. **固定部分 + 動態部分：** 看到 static、dynamic、template 這類變數時，可以先把 Key 拆開分析。
