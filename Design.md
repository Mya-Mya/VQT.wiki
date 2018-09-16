# Vector Q Table データ形式
各行は以下の要素を持つ;
1. 状態ベクトルs
2. 行動記録(行動a,報酬rの組が複数)
3. 決定行動a

# Pseudo Code
## 状態を入力し行動を出力する
実行側は観測した状態をどうにかしてベクトル化する必要がある。

***

1. 今の状態*St*を受け取る
2. **St** に近い状態ベクトルを持つ行を探す
3. その行が持つ決定行動を返す
4. VQTが行を一つも持っていない場合はnullを返す。

***

Client need to read returned Action Vector or decide action randomly where necessary so that the client can work.

## Study
Client need to make Reward, New Situation Vector and remember the Action Vector that the client actually did.

***

1. Declare **New Situation Vector**
2. Declare **Previous Situation Vector**
3. Declare **Reward**
4. Declare **Action Vector**

5. Look for the row that has Situation Vector similar to the **New Situation Vector**, and find the _Maxim Reward_ from its Logs. <-What is called an Argmax.

6. With the probably of 99%, look for _the row_ that has Situation Vector similar to the **Previous Situation Vector**.
7.  With the probably of 90%, look for _the Log_ that has Action Vector similar to the **Action Vector** from the row's Logs.
8.  Update the Reward of _the Log_; Reward of the Log = the one + 0.5 * (**Reward** + _Maxim Reward_ - the one) <- What is called Q-Learning
10. Otherwise(7.) Create new Log in _the row_. Register the **Action Vector** and the reward using 8..
11. Otherwise(6.) Create new row in VQT. Register the **Previous Situation Vector**, Log(**Action Vector** and the reward using 8.).

## How is Decided Action decided
1. For each row
2. Look for the Log that has maxim reward. The Action Vector is to be the Decided Action Vector. 