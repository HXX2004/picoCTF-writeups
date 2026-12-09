### 題目:
Smash the stack Can you overflow the buffer and modify the other local variable?
### 提示:
1.Do anything you can to change num.
2.When you change num, view the value as hexadecimal.
### 解法:
### 分析題目程式
題目提供的原始碼如下（節錄）：
```
int main(){
  FILE *fptr;
  char c;

  char input[16];
  int num = 64;

  printf("Enter a string: ");
  fflush(stdout);
  gets(input);
  printf("\n");

  printf("num is %d\n", num);
  fflush(stdout);

  if( num == 65 ){
    printf("You win!\n");
    fflush(stdout);
    // Open file
    fptr = fopen("flag.txt", "r");
    if (fptr == NULL)
    {
      printf("Cannot open file.\n");
      fflush(stdout);
      exit(0);
    }
    ...
```
閱讀程式後，可以整理出：
1. `num` 的初始值是 `64`，但必須等於 `65` 才會印出旗子。
2. 程式中沒有任何地方會修改 `num`。
3. 使用者的輸入是透過 `gets(input)` 讀進 `input[16]`。

`gets()` 不會檢查輸入長度，輸入超過 16 個字元時，多出來的資料會繼續往堆疊（stack）上寫，蓋到相鄰的區域變數。這就是題目說的 Smash the stack（緩衝區溢位，Buffer Overflow）。

因此解題方向是：利用溢位把 `num` 從 `64` 改成 `65`。
### 理解要寫入的數值
依照提示 2，用十六進位來看 `num`：
```
64 = 0x40
65 = 0x41
```
而 `0x41` 剛好就是字元 `A` 的 ASCII 碼。x86_64 是 little-endian，`num` 的最低位元組放在最前面，所以只要讓溢位的那個 `A` 剛好蓋到 `num` 的第一個位元組，`num` 就會從 `0x40` 變成 `0x41`，也就是 `65`。
### 找出需要的字元數
`input` 宣告為 16 個字元，但編譯器在堆疊上配置變數時會做對齊，`input` 和 `num` 之間不一定緊鄰。可以逐步增加輸入的 `A` 數量，觀察程式印出的 `num is ...`：
- 輸入不夠長時，`num` 維持 `64`。
- 前 24 個字元會填滿 `input` 與中間的空間。
- 第 25 個 `A` 就會寫進 `num` 的最低位元組。

所以輸入 25 個 `A`：

`python3 -c "print('A'*25)"`

```
Enter a string: AAAAAAAAAAAAAAAAAAAAAAAAA

num is 65
You win!
```
`num` 變成 `65`，程式就會開啟 `flag.txt` 並印出旗子。
### 解題流程
```
閱讀題目提供的 C 原始碼
              ↓
發現 num 必須從 64 變成 65
              ↓
找到 gets() 不檢查長度，可以造成緩衝區溢位
              ↓
將 65 轉成十六進位 0x41，對應字元 A
              ↓
逐步增加輸入長度，確認第 25 個字元會蓋到 num
              ↓
輸入 25 個 A，讓 num 變成 65
              ↓
取得旗子
```
### 旗子:
academy{l0c4l5_1n_5c0p3_7bea32a1}
