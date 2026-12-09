### 題目:
Download this image file and find the flag.
### 解法:
### 分析題目檔案
下載題目提供的 SVG 圖片後，直接打開圖片並沒有看到旗子。

因此使用 `cat` 查看 SVG 的檔案內容，發現裡面有大量的 `<tspan>` 標籤，而且每個 `<tspan>` 裡面都藏著一個或幾個字元：
```
<tspan ...>a </tspan>
<tspan ...>c </tspan>
<tspan ...>a </tspan>
...
<tspan ...>y { 3 n h 4 n </tspan>
<tspan ...>c 3 d _ 0 0 1 f 8 0 5 9 }</tspan>
```
可以發現旗子的內容其實被拆散在不同的 `<tspan>` 中。
### 分析 SVG 中隱藏文字的方式
繼續查看 SVG 的 `style`，發現其中有：
```
font-size:0.00352781px
fill:#ffffff
```
這代表 SVG 中的文字被設定成非常小的字體，而且顏色是白色。雖然文字實際存在於 SVG 裡，但直接查看圖片時幾乎看不到。

由此可以判斷，這題不是要從圖片畫面中直接尋找旗子，而是要從 SVG 的 XML 結構中找出被隱藏的文字。
### 分析旗子被拆散的問題
原本想直接使用：

`grep "academy{" drawing.flag.svg`

尋找完整旗子，但沒有辦法直接找到。原因是旗子被拆散到不同的 `<tspan>` 標籤裡，而且每個字元之間還有空白。

因此我的想法是：先把所有 `<tspan>` 標籤中的文字取出，再把其中的空白和換行刪掉，最後重新組合成完整旗子。
### 取得隱藏文字
`grep -ozP '<tspan[^>]*>\K.*?(?=</tspan>)' drawing.flag.svg | tr -d ' \n'`

這個指令主要分成兩個部分：
1. `grep -ozP '<tspan[^>]*>\K.*?(?=</tspan>)'`：從 SVG 中找出所有 `<tspan>` 標籤裡的文字。
   - `<tspan[^>]*>`：找到 `<tspan>` 的開始標籤。
   - `\K.*?(?=</tspan>)`：取得開始標籤與 `</tspan>` 結束標籤之間的內容。
2. `tr -d ' \n'`：將文字中的空白與換行刪除。

這樣原本被拆散在不同 `<tspan>` 中的字元就會重新組合在一起，得到以 `academy{` 開頭的完整旗子。
### 解題流程
```
下載 SVG 檔案
              ↓
直接開啟圖片看不到旗子
              ↓
使用 cat 查看 SVG 原始內容
              ↓
發現大量 <tspan> 標籤，文字被設定成極小字體與白色
              ↓
發現旗子被拆散在不同 <tspan>，不能直接 grep "academy{"
              ↓
使用 grep 取出所有 <tspan> 內容
              ↓
使用 tr 刪除空白與換行
              ↓
重新組合文字，取得旗子
```
### 旗子:
academy{3nh4nc3d_001f8059}
