Each process needs a minimum number of frames to run or at least start. The maximum number of frames a process can use is the total number of frames in the system.

There are two major allocation schemes:
- fixed allocation
- priority allocation
# Fixed Allocation
>[! TODO] ❤️

In **equal allocation**, the number of frames is equally allocated to all existing processes. Some frames may be kept free in a free frame buffer pool.

In **proportional allocation**, the number of frames is allocated according to the size of the process and also dependent of the number of processes loaded into memory.

$$
\begin{align}
a_i &= \frac{s_i}{S}*m \\
s_i &= \text{size of process } p_i \\
S &= \Sigma{s_i} \\
m &= \text{total number of frames}
\end{align}
$$
# Priority Allocation

In priority allocation, frames are also allocated proportionally to processes. However, it takes into consideration the priorities of processes rather than the size of them.

If process $P_i$ generates a page fault, select one of its frames for replacement or select a frame from a process with lower priority.



