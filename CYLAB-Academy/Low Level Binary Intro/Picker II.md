### 題目:
Can you figure out how this program works to get the flag?
### 提示:
1.Can you do what win does with your input to the program?
### 解法:
### 分析題目程式
```
def win():
  # This line will not work locally unless you create your own 'flag.txt' in
  #   the same directory as this script
  flag = open('flag.txt', 'r').read()
  #flag = flag[:-1]
  flag = flag.strip()
  str_flag = ''
  for c in flag:
    str_flag += str(hex(ord(c))) + ' '
  print(str_flag)

def filter(user_input):
  if 'win' in user_input:
    return False
  return True

while(True):
  try:
    user_input = input('==> ')
    if( filter(user_input) ):
      eval(user_input + '()')
    else:
      print('Illegal input')
  except Exception as e:
    print(e)
    break
```
閱讀程式後，發現主要有兩個部分：
1. `win()`：讀取 `flag.txt`，把旗子轉成十六進位後印出。
2. `filter()`：只要輸入中含有 `win`，就會回傳 `False`，程式印出 `Illegal input`。

通過 `filter()` 的輸入會被接上 `()` 再交給 `eval()` 執行。
### 繞過 filter
這邊是關鍵。如果單純輸入 `win`，會被判定為 Illegal，拿不到旗子；但只要能繞過 `filter`，就能拿到旗子。

依照提示，不需要呼叫 `win()` 本身，只要「做 `win()` 做的事」就好。`eval()` 會執行任何 Python 運算式，所以直接讓程式打開 `flag.txt` 並輸出：
```
==> print(open('flag.txt','r').read())
```
輸入中沒有 `win`，可以通過 `filter()`。`eval()` 執行時會變成：
```
print(open('flag.txt','r').read())()
```
`print(...)` 會先執行並印出旗子，接著對它的回傳值 `None` 再加上 `()` 呼叫才會出錯，但旗子在那之前就已經印出來了。
### 解題流程
```
閱讀題目提供的 Python 原始碼
              ↓
發現輸入含有 win 就會被擋下
              ↓
發現 eval() 會執行任意輸入
              ↓
不呼叫 win()，改為直接讀取 flag.txt
              ↓
輸入 print(open('flag.txt','r').read())
              ↓
取得旗子
```
### 旗子:
academy{f1l73r5_f41l_c0d3_r3f4c70r_m1gh7_5ucc33d_c9aa7a3c}
