# Overall__
VQT is nearly normal Q Table, but differing in the following points.
1. VQT keeps Situation and Action data as a vector (arrangement with specified number of elements).
2. Initially, VQT does'nt have any rows. VQT acquire rows through studying.

## Vector Q Table Data Format
Each row has folowwing data;
1. Situation Vector
2. Logs (Action Vectors and Reward for each)
3. Decided Action Vector

## How VQT Works
When a Situation Vector is entered into VQT, VQT looks for row that has similar Situation Vector, and outputs Decided Action Vector of the row.

# Pseudo Code
## Decide Action
Client need to make situation data into vector.

***

1. Declare _Currently Situation Vector_

2. Look for the row that has Situation Vector similar to the _Currently Situation Vector_.
3. Return the Decided Action of the row.
4. If VQT does'nt have any rows, return null.

***

Client need to read returned Action Vector or decide action randomly where necessary so that the client can work.

## Study
Client need to make Reward, New Situation Vector and remember the Action Vector that the client actually did.

***

1. Declare _New Situation Vector_
2. Declare _Previous Situation Vector_
3. Declare _Reward_
4. Declare _Action Vector_

5. Look for the row that has Situation Vector similar to the _New Situation Vector_, and find the **Maxim Reward** from its Logs. <-What is called an Argmax.

6. With the probably of 99%, look for the row that has Situation Vector similar to the _Previous Situation Vector_.
7.  With the probably of 90%, look for the Log that has Action Vector similar to the _Action Vector_ from the row's Logs.
8.  Update the Reward of the Log;
9.  Reward of the Log = the one + 0.5 * (_Reward_ + **Maxim Reward** - the one) <- 0.5 is what is called a Learning Rate or an Alpha.
10. Otherwise(7.) ...