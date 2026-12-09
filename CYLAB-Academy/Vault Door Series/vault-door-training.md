### 題目:
Your mission is to enter Dr. Evil's laboratory and retrieve the blueprints for his Doomsday Project. The laboratory is protected by a series of locked vault doors. Each door is controlled by a computer and requires a password to open. Unfortunately, our undercover agents have not been able to obtain the secret passwords for the vault doors, but one of our junior agents obtained the source code for each vault's computer! You will need to read the source code for each level to figure out what the password is for that vault door. As a warmup, we have created a replica vault in our training facility. The source code for the training vault is here: VaultDoorTraining.java
### 解法:
### 分析題目程式
首先按照題目提供的方式下載檔案，接著閱讀 Java 程式碼。

在 `main()` 中可以看到程式會先讓使用者輸入密碼：
```
System.out.print("Enter vault password: ");
String userInput = scanner.next();
```
接著程式會對使用者輸入的內容進行處理：
```
String input = userInput.substring("academy{".length(),userInput.length()-1);
```
程式會將輸入的 `academy{` 和最後的 `}` 去掉，只留下中間的內容，再將這部分傳入 `checkPassword()`：
```
if (vaultDoor.checkPassword(input)) {
```
因此可以判斷，真正需要找的是 `academy{}` 中間的密碼。
### 分析 checkPassword()
接著往下閱讀程式碼，找到：
```
public boolean checkPassword(String password) {
    return password.equals("w4rm1ng_Up_w1tH_jAv4_c02db1ca2a4");
}
```
這裡就是這題最重要的地方。程式使用 `password.equals(...)` 將我們輸入的密碼與程式中寫死的字串進行比對。

也就是說，這題不需要進行暴力破解或其他解密，只需要閱讀原始碼就可以找到密碼：
```
w4rm1ng_Up_w1tH_jAv4_c02db1ca2a4
```
### 組合旗子
因為程式會先把最前面的 `academy{` 和最後面的 `}` 去掉，再將中間的內容拿去比對，所以完整旗子要把密碼放回 `academy{}` 中。
### 解題流程
```
下載題目提供的 Java 檔案
              ↓
閱讀 main() 的輸入處理
              ↓
發現程式會去掉 academy{ }
              ↓
查看 checkPassword()
              ↓
發現密碼直接寫在 password.equals() 中
              ↓
加上 academy{ } 格式，得到旗子
```
### 旗子:
academy{w4rm1ng_Up_w1tH_jAv4_c02db1ca2a4}
