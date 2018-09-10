# Format
VQTは以下の3要素のセット(VQTRow) × 複数 から構成される
1. s 状況ベクトル
2. a_arg 行動とその評価記録セット × 複数
3. a_dci 決定された行動

a_arg 行動記録とその評価記録は以下の2要素のセットから構成される
1. a 行動
2. r 評価

sとaは要素数が定数により定められている実数の数列

# Pseudo Code
## Decide Action
Client need to make situation data into vector (Arrangement which has specified number of elements).

***

Declare __Currently Situation Vector__

Look for the Situation Vector in VQT closer to the __Currently Situation Vector__.
Return the Decided Action of the Situation Vector.
If VQT does'nt have any Situation Vectors or Action data, return null.

***

Client need to read returned Action data or decide action randomly where necessary so that the client can work.

## Study
Client need to make Reward, New Situation Vector and remember the Action that the client actually did.

***

Declare __New Situation Vector__
Declare __Previous Situation Vector__
Declare __Reward__
Declare __Action__

Look for the Situation Vector closer to the __New Situation Vector__, and find a maxim rewards from its Action and Reward Logs.

With the probably of 99%, look for the Situation Vector closer to the __Previous Situation Vector__.
  With the probably of 90%, look for the Action Data closer to the __Action__.