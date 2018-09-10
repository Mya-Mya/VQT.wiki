# Overall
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

1. Declare **Currently Situation Vector**

2. Look for the row that has Situation Vector similar to the **Currently Situation Vector**.
3. Return the Decided Action of the row.
4. If VQT does'nt have any rows, return null.

***

Client need to read returned Action Vector or decide action randomly where necessary so that the client can work.

## Study
Client need to make Reward, New Situation Vector and remember the Action Vector that the client actually did.

***

1. Declare **New Situation Vector**
2. Declare **Previous Situation Vector**
3. Declare **Reward**
4. Declare **Action Vector**

5. Look for the row that has Situation Vector similar to the **New Situation Vector**, and find the **Maxim Reward** from its Logs. <-What is called an Argmax.

6. With the probably of 99%, look for _the row_ that has Situation Vector similar to the **Previous Situation Vector**.
7.  With the probably of 90%, look for _the Log_ that has Action Vector similar to the **Action Vector** from the row's Logs.
8.  Update the Reward of _the Log_; Reward of the Log = the one + 0.5 * (**Reward** + _Maxim Reward_ - the one) <- What is called Q-Learning
10. Otherwise(7.) Create new Log in _the row_. Register the **Action Vector** and the reward using 8..
11. Otherwise(6.) Create new row in VQT. Register the **Previous Situation Vector**, Log(**Action Vector** and the reward using 8.).

## How is Decided Action decided