### 題目:
Let's start off simple, can you overflow the correct buffer? The program is available here. You can view source here.
### 解法:
### 分析題目程式
首先下載題目提供的 `vuln` 和 `vuln.c`。其中 `vuln` 是編譯後的執行檔，用 `cat` 查看會看到類似亂碼的內容，因此主要閱讀 `vuln.c` 原始碼。

在 `main()` 中可以看到程式先建立一個大小為 100 的 `buf1`：
```
char buf1[100];
gets(buf1);
vuln(buf1);
```
程式會使用 `gets()` 讀取使用者輸入，再將輸入傳入 `vuln()`。
### 找到 Buffer Overflow 的位置
接著查看 `vuln()`：
```
void vuln(char *input){
  char buf2[16];
  strcpy(buf2, input);
}
```
這裡可以發現 `buf2` 只有 **16 bytes**，但程式使用 `strcpy()` 將 `input` 的內容全部複製進去。

`strcpy()` 不會檢查目的地 Buffer 的大小，因此如果輸入超過 16 個字元，就可能超出 `buf2` 的範圍，造成 **Buffer Overflow**。

所以這題真正需要 Overflow 的 Buffer 是 `buf2[16]`。
### 分析 Flag 如何被觸發
接著往前查看程式，發現有一個 `SIGSEGV` 的處理函式：
```
void sigsegv_handler(int sig) {
  printf("%s\n", flag);
  fflush(stdout);
  exit(1);
}
```
而在 `main()` 中有：
```
signal(SIGSEGV, sigsegv_handler);
```
代表如果程式因為 Buffer Overflow 導致 **Segmentation Fault（SIGSEGV）**，就會執行 `sigsegv_handler()`，直接把旗子印出來。

因此這題的目標不是直接找出旗子，而是想辦法讓程式發生 SIGSEGV，觸發旗子輸出。
### 實際測試
使用題目提供的連線方式：

`nc xebec.cylabacademy.net 29789`

接著輸入超過 `buf2` 大小的字串，例如超過 16 個 `a`。`strcpy()` 會將資料寫到 `buf2` 之外，造成 Buffer Overflow，成功觸發程式的錯誤處理機制，並取得旗子。
### 解題流程
```
下載 vuln 和 vuln.c
              ↓
閱讀 vuln.c，找到 buf2[16]
              ↓
發現 strcpy() 沒有檢查輸入長度
              ↓
發現 SIGSEGV 的處理函式會直接 printf(flag)
              ↓
使用 nc 連線
              ↓
輸入超過 16 個 a，造成 Buffer Overflow
              ↓
觸發 SIGSEGV，sigsegv_handler() 印出旗子
```
### 旗子:
academy{ov3rfl0ws_ar3nt_that_bad_763db901}
