### 題目:
Can you figure out how this program works to get the flag? Connect to the program with netcat:
### 提示:
1.With Python, there are no binaries. With compiled languages like C, there is source code, and there are binaries. Binaries are created from source code, they are a conversion from the human-readable source code, to the highly efficient machine language, in this case: x86_64.
2.How can you find the address that win is at?
### 解法:
### 分析題目程式
題目提供了 C 原始碼與編譯後的二進位檔 `picker-IV`，先閱讀原始碼了解程式的行為：
```
int win() {
  FILE *fptr;
  char c;

  printf("You won!\n");
  // Open file
  fptr = fopen("flag.txt", "r");
  if (fptr == NULL)
  {
    printf("Cannot open file.\n");
    exit(0);
  }

  // Read contents from file
  c = fgetc(fptr);
  while (c != EOF)
  {
    printf ("%c", c);
    c = fgetc(fptr);
  }

  printf("\n");
  fclose(fptr);
}

int main() {
  signal(SIGSEGV, print_segf_message);
  setvbuf(stdout, NULL, _IONBF, 0); // _IONBF = Unbuffered

  unsigned int val;
  printf("Enter the address in hex to jump to, excluding '0x': ");
  scanf("%x", &val);
  printf("You input 0x%x\n", val);

  void (*foo)(void) = (void (*)())val;
  foo();
}
```
閱讀程式後，發現主要有兩個部分：
1. `win()`：開啟 `flag.txt` 並把旗子印出來，但 `main()` 中沒有任何地方呼叫它。
2. `main()`：用 `scanf("%x", &val)` 讀入一個十六進位數字，把它轉成函式指標 `foo`，接著直接呼叫 `foo()`。

也就是說，程式會「跳到我們輸入的位址」執行。因此解題方向是找出 `win()` 在二進位檔中的位址，再把這個位址輸入給程式。
### 使用 gdb 找出 win 的位址
提示 2 問的就是如何找到 `win` 的位址。由於二進位檔是由原始碼編譯而來，函式名稱會以符號（symbol）的形式保留在檔案中，因此可以用 gdb 列出所有函式與其位址。

`gdb picker-IV`

進入 gdb 後輸入：

`info functions`

```
Non-debugging symbols:
0x0000000000401000  _init
0x0000000000401190  _start
0x00000000004011c0  _dl_relocate_static_pie
0x00000000004011d0  deregister_tm_clones
0x0000000000401200  register_tm_clones
0x0000000000401240  __do_global_dtors_aux
0x0000000000401270  frame_dummy
0x0000000000401276  print_segf_message
0x00000000004012a1  win
0x0000000000401343  main
0x00000000004013e0  _fini
```
從結果可以看到 `win` 位於 `0x4012a1`。
### 回傳位址取得旗子
程式提示輸入時要「excluding '0x'」，而 `scanf("%x")` 本身就是以十六進位解析，所以只需要輸入 `4012a1`。

用 netcat 連線到題目給的伺服器後輸入：
```
Enter the address in hex to jump to, excluding '0x': 4012a1
You input 0x4012a1
You won!
```
程式跳到 `win()` 執行，印出旗子。
### 解題流程
```
閱讀題目提供的 C 原始碼
              ↓
發現 main() 會跳到使用者輸入的位址執行
              ↓
目標是找出 win() 的位址
              ↓
使用 gdb 的 info functions 列出函式位址
              ↓
找到 win 位於 0x4012a1
              ↓
以 netcat 連線並輸入 4012a1
              ↓
程式執行 win() 並印出旗子
```
### 旗子:
academy{n3v3r_jump_t0_u53r_5uppl13d_4ddr35535_cd521e4c}
