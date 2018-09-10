# Format
VQTは以下の3要素のセット(VQTRow) × 複数 から成り立っている
1. s 状況ベクトル
2. a_arg 行動と評価セット × 複数
3. a_dci 決定された行動

a_arg 行動と評価は以下の2要素のセットから成り立っている
1. a 行動
2. r 評価

sとaは要素数が定数により定められている実数の数列

# Pseudo Code
## Decide Action
A client need to make situation data into vector (Arrangement which has specified number of elements)

Declare Currently Situation Vector
Look for the Situation Vector in VQT closer to Currently Situation Vector
Return the Decided Action Vector of the Situation Vector
If VQT does'nt have any Situation Vectors or Action Vector, return null

A client need to read returned Action Vector or decide action randomly where necessary so that the client can work

## Study
A client need to make Reward, New Situation Vector and remember the Action that the client actually did

Declare New Situation Vector
Declare Previous Situation Vector
Declare Reward
Declare Action

With the probably of 99%, look for the Situation Vector closer to the Previous Situation Vector