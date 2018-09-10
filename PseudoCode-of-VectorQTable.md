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

Declare __Currently Situation Vector__

Look for the row that has Situation Vector similar to the __Currently Situation Vector__.
Return the Decided Action of the row.
If VQT does'nt have any rows, return null.

***

Client need to read returned Action Vector or decide action randomly where necessary so that the client can work.

## Study
Client need to make Reward, New Situation Vector and remember the Action Vector that the client actually did.

***

Declare __New Situation Vector__
Declare __Previous Situation Vector__
Declare __Reward__
Declare __Action Vector__

Look for the row that has Situation Vector similar to the __New Situation Vector__, and find the **Maxim Reward** from its Logs. <-What is called an Argmax.

With the probably of 99%, look for the row that has Situation Vector similar to the __Previous Situation Vector__.
  With the probably of 90%, look for the Log that has Action Vector similar to the __Action Vector__ from the row's Logs.
  Update the Reward of the Log;
  Reward of the Log = the one + 0.5 * (__Reward__ + **Maxim Reward** - the one) <- 0.5 is what is called a Learning Rate or an Alpha.