# Format
VQTは以下の3要素のセット(VQTRow) × 複数 から成り立っている
1. s 状況ベクトル
2. a_arg 行動と評価セット × 複数
3. a_dci 決定された行動

a_arg 行動と評価は以下の2要素のセットから成り立っている
1. a 行動
2. r 評価

# Pseudo Code
## Decide Action
A client need to make situation data into vector (Arrangement which has specified number of elements)

Declare Currently Situation Vector
Search Situation Vector in VQT closer to Currently Situation Vector
Return the Decided Action Vector of the Situation Vector

A client need to read returned Action Vector so that the client can work.