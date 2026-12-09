# picoCTF-writeups

My picoCTF challenge writeups and cybersecurity learning notes.

這裡是我在 [CyLab Security Academy](https://learn.cylabacademy.org/learning-paths)（原 picoCTF / play.picoctf.org）解題的筆記。題目依照平台上的**學習路徑（Learning Paths）**分類，每一題都記錄題目、提示、解題思路、使用的工具與指令，以及最後取得的旗子。

![Writeups](https://img.shields.io/badge/writeups-71-blue)
![Learning Paths](https://img.shields.io/badge/learning%20paths-11-green)
![Language](https://img.shields.io/badge/language-%E4%B8%AD%E6%96%87-orange)

## 📚 學習路徑目錄

| 學習路徑 | 主題 | 篇數 |
|---|---|:---:|
| [General Skills in CTF's](CYLAB-Academy/General-Skills-in-CTFs) | Linux 指令、netcat、Python 基礎 | 17 |
| [Low Level Binary Intro](CYLAB-Academy/Low%20Level%20Binary%20Intro) | 組合語言、gdb、Buffer Overflow | 14 |
| [Forensics in CTF's](CYLAB-Academy/Forensics%20in%20CTF's) | Metadata、隱寫術、磁碟映像、封包分析 | 9 |
| [Vault Door Series](CYLAB-Academy/Vault%20Door%20Series) | Java 逆向工程 | 8 |
| [AI Foundations I - The Lost Book of Perceptrons](CYLAB-Academy/AI%20Foundations%20I%20-%20The%20Lost%20Book%20of%20Perceptrons) | 感知器、決策邊界 | 7 |
| [Cryptography and Challenge Library Learning Intro](CYLAB-Academy/Cryptography%20and%20Challenge%20Library%20Learning%20Intro) | 凱薩密碼、Base64、RSA | 6 |
| [Substitution Series](CYLAB-Academy/Substitution%20Series) | 替換密碼、頻率分析 | 3 |
| [Sleuthkit Series](CYLAB-Academy/Sleuthkit%20Series) | The Sleuth Kit 磁碟鑑識 | 2 |
| [Safe Opener Series](CYLAB-Academy/Safe%20Opener%20Series) | Java 逆向工程 | 2 |
| [Python in CTF's](CYLAB-Academy/Python%20in%20CTF's) | Python 語法除錯 | 2 |
| [The Beginner's Guide to the Challenge Library](CYLAB-Academy/The%20Beginner's%20Guide%20to%20the%20Challenge%20Library) | 各類別入門題 | 1 |

> 有些題目同時出現在多條學習路徑中，這裡只會放在最相關的一個資料夾，並在該路徑的 README 中註明位置。

## 📝 Writeup 格式

每一篇 writeup 都依照相同的結構撰寫：

```
### 題目:      題目原文
### 提示:      題目提供的 Hint
### 解法:      分析過程、使用的工具與指令
### 解題流程   以流程圖整理整個解題步驟
### 旗子:      最後取得的 flag
```

每個學習路徑資料夾中的 `README.md` 則整理了**這一系列學到了什麼**，方便快速複習整個系列的重點。

## 🛠️ 常用工具

| 類別 | 工具 |
|---|---|
| 逆向 / Binary | `gdb`、Python |
| 鑑識 | `exiftool`、`strings`、`xxd`、`file`、`zsteg`、The Sleuth Kit（`mmls`、`fls`、`icat`） |
| 網路 | `nc`、Wireshark |
| 密碼學 | Python、OpenSSL、[dCode](https://www.dcode.fr/)、線上 RSA 工具 |

## ⚠️ 聲明

這些筆記僅供學習與交流使用。如果你正在挑戰這些題目，建議先自己嘗試，卡關時再參考解法。
