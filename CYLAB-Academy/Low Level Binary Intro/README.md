# 這一系列學到了什麼
一、整體學習歷程
這個系列從「讀懂組合語言」開始，接著學會用 gdb 讓程式自己跑出答案，最後進入 Binary Exploitation，利用程式的漏洞改變執行流程。

1. Bit-O-Asm 1～4：閱讀組合語言
   從 mov 直接賦值、透過 PTR 讀寫記憶體，到 imul、add 的運算，以及 cmp 搭配 jle、jmp 的條件跳轉，學會逐行追蹤 eax 的值。

2. GDB baby step 1～4：使用 gdb 動態分析
   用 break、run、disas 找出 eax 的值；在計算完成後設定斷點，用 info registers 讓程式替我們計算；用 x/4xb 查看記憶體，理解小端序；用 disas func1 反組譯被呼叫的函式。

3. ASCII FTW：從組合語言還原字串
   程式用一連串 movb 把旗子的每個字元以十六進位 ASCII 寫進堆疊，依照位址順序轉回文字即可還原。

4. Picker II、Picker III：濫用 eval()
   Picker II 繞過只擋 win 字串的 filter，直接讀取 flag.txt；Picker III 利用 write_variable 改寫函式表，讓選單呼叫 win()。

5. Picker IV：跳到指定位址
   程式會跳到使用者輸入的位址執行，用 gdb 的 info functions 找出 win 的位址即可取得旗子。

6. buffer overflow 0：觸發 SIGSEGV
   strcpy() 不檢查長度，輸入超過 buf2[16] 造成 Segmentation Fault，觸發會印出旗子的訊號處理函式。

7. Local Target：覆蓋區域變數
   gets() 不檢查長度，溢位的第 25 個字元 A（0x41）剛好蓋到 num 的最低位元組，讓 num 從 64 變成 65。
