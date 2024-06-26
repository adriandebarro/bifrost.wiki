Currently the HM Implementation's performance is better:
![[Pasted image 20240613122149.png]]

Best Performances were generated at a Register counts of 1,1. 

On the otherhand, for the software managed chaching we get the best performances as follows: 
![[Pasted image 20240613122455.png]]

Best performance is achieved via 19, a tile size of 8,8 and a Register size of 2,2. 

What is interesting is that we are nowhere near the performance achieved by the hardware managed caching. However, there are two bugs that need to be fixed for sure. 
That is: the limit of 4 accumulation slots per thread, that needs to cater for all the register sizes for sure.

- [x] **TODO** Fix the accumulation_array size 
- [x] Profile Performance of the SM 19:

![[Pasted image 20240613193237.png|1000]]

Notable improvements that we introduced are the following: 



Intorduced the Per Warp loading of the column and row and combined it with the FMA,

![[Pasted image 20240613193212.png|1000]]

Next is to combine the TEX Optimisation to the rest and see if we can reduce the non fused instructions speedup. (report 4_6)

![[Pasted image 20240613193144.png|1000]]

Performance seems to be on par. however, we have uncoalesced access to ther L2 Cache that we need to access, and could potentially tap into a 71% improvement! (profiler report 4_7)

![[Pasted image 20240613230444.png|1500]]