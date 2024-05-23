In this note we will be combining the paper along with the nitty gritty impementation details, to clarify how specific aspects of the paper, tie in with the implementation. 

Source code for xGPU can be accessed from the following link: https://github.com/GPU-correlators/xGPU


Highlights of the paper:

Accelerating Cross Correlation from 10-30% achieved by previous authors, up to 79% of peak performance, equating to performance in excess of 1 TFLOPS on the GeForce GTX 480.

The authors make use of the two orthogonal polarisations for the input signal, however, in our case we do not need this. Assuming 32-bit floats, the authors would expect a total of 16 bytes per antenna signal. While the cross correlation process, would require a total of 32 bytes, since we have 4 complex numbers. This would result 16 FLOPS per baseline, more on this later on.

Arithmetic Intensity is the critical measure of performance that is obtainable, it is a ratio of FLOPS and read+write overheads. In their case, the authors are measuring the total weight of a single baseline calculation. 

Given the total input of 32 bytes, (16 bytes per antenna). The Complex Multiplication would result in a total of 16 multiply-adds (this also includes subtractions)

Each baseline is composed of two complex multiplications (polorisation). Including the addition to the Accumulator, we have 16FLOPS per baseline per orthagonal (**A single fused multiply-add is considered as 2FLOPS**). For a total of 16 mult-adds in total, reuslting in 32 FLOPS. 

Reading and writing to the accumulator will incur a total of 64 bytes. Therefore:

AI = $\frac{32}{96}$ Resulting in an arithmetic intensity of $\frac{1}{3}$. 

----------------------------------------

The authors propose two improvements on how to improve the performance. The improvements will take into account the following:
1. Rather than considering a single baseline, the authors consider a tile of baselines of size $m \times n$. This will result in a considerable data reuse between the baselines and each thread needs to load a column of length n and a row of length m to satisfy all input memory requirements. 
2. Output memory traffic can be supressed further by a factor of $I$ if the accumulated result is only stored after completing the calculation for all I samples. Therefore reducing the writes to DRAM. 
# Tiling Strategy

The tiling strategy's AI can be described using the following function:
![[./Images/Pasted image 20240516161450.png]]

where I represents the integration process (for our case the maximum is 64 time samples), m and n represent the column and row sizes. 

For our case the data provided above needs to be divided by 2, therefore the Arithmetic Intensity using the tiled approach should equate to: 
$Arithmeric \  Intensity = \frac{16mnI}{8(m+n)I+32mn}$ 

An important  note on multi-level tiling hierarchies is presented below: 
When large I are taken into consideration, for instance accumulation times 1 to 10 seconds, the output memory traffic will become negligible. The arithmetic intensity can be scaled to an arbitratily large numbers bu increasing the tile size. However, this increase is constrianed by resources (eg registers) requires, which will impose practical limits. The increase can be summarised using the following function: 

$8mn + 4(m+n)$ 

In our case:
$4mn + 2(m+n)$ 


The authors show in section 4, how this limitation can be overcome on architectures that feature a multi-level memory hierarchy, via multi-level tiling strategy, where only at the smallest tile size (register level) is the matrix filled in, the other levels are used to store the input vectors, thus only requiring 4(m+n) storage. Achieving high performance is thus a balancing act between maximizing arithmetic intensity and ensuring that sufficient resources are available.

## X-Engine Kernel Implementation

### Mapping the X-engine to the Fermi Memory hierarchy
![[./Images/Pasted image 20240516163129.png]]
Table above highlights the arithmetic intensity required to acieve peakfperforamnce when transfering data from each of the memory spaces available. 

```Side Note:
Level 0 -> Registers 
Square Tile of 1, means that we have 4 complex numbers due to polarisation
-> 8 * 8 = 64 bytes. 
-> Each register is 4 bytes wide, therefore we would need 16 registers
```

The authors posit the following: Accumulator operands are sources fro mregisters, while the multiply operands sourced from the respective memory space. 

The required intenisty is given by the ratio of the peak floating point throughput and the peak memory bandwidth achievable from a given memory space.  Moreover the authors assume that the computation and communcation can be overlapped.

The authors mention a 63 register limit per thread, which would leade to an achievable tile size of 2x2.....

```
Side note: given the register limit of 63, the authors imply that we can sustain a 2x2 tile

Each register is 4 bytes wide,  a 2x2 tile would occupy the following: 
each complex number is 8 bytes, (in their case is 16 bytes, due to polarisation). 
Therefore they would require 64 bytes to hold in memory. Which leads to a total of 16 registers required by a thread. **What are we missing?**

Checking the register limit in on sm_70 arcitecture we see that each thread is allotted a total of 32 registers per thread, that means that we can occupy a total of 128 bytes in registers, that does not take into account any other elements present in registers, including for loop indices etc. That is why loop unrolling is good, since that would reduce stuff in register space. 

```

```
Sidenote 2: From Kepler onwards, the maximum assignable register count is equal to 255. 
```


For data ordering the authors require the corner turn has been applied in the following order:
```
time->freqeuency->signals
```
**Which is the same order that we are currently using in our implementation**

Each signal is stored as a float4, therefore:
```
Real,Imag,Real,Imag 
```

## Thread Block Mapping 
The authors propose an alternative for thread block mapping, in fact they spawn the least amount of required thread blocks to compute all baselines, which we have a total of $\frac{1}{2}N(N+1)$. which corresponds to either the top or the bottom diagonal on the Hermitian matric whcih we refer to as $S(v)$. 

```
Sidenote: The authors are only focussing on 
```

The global baseline index is computed on the fly, by mapping the x-dimension of the grid index to a 2-dimensional triangular thread-block index. 

Correlation matrix is tiled with squares of size: 
$R_xT_x \times R_yT_y$ 
where $\vec{T} = (T_x, T_y)$ is the 2-dimensional thread block size and $\vec{R} = (R_x, R_y)$ is the 2-dimensional register tiling size. 

What is the 2D register tiling size?

```
Sidenote: This should be the elements that are stored to register memory?
- **Register Tiling**: In CUDA programming, register tiling is a technique where each thread loads a portion of data into its registers. This data can then be reused multiple times for computation without needing to access slower global memory. 
- In essence I think this is the actual window size that is stored in L1 cache?
```

The grid dimensions are set to:
![[./Images/Pasted image 20240516190630.png]]

$\vec{G}$ is in essence the grid dimension of our 

```
Sidenote: R refers to the elements found in register, while T refers to the block dimensions. N is the total number of Antennas. therefore our Grid will have a total size of (Baseline Blocks, F channels). The interesting part is that the authors **Accumulate for a total of I**. In our case this would not make sense, but this is not mentioned in description, but can only improve performance. 

 ```
![[./Images/Pasted image 20240517224245.png]]
![[./Images/Pasted image 20240517121436.png]]
![[./Images/Pasted image 20240517224952.png]]
## Kernel Implementation Details

In this section we will go over the description of the kernels in question  

### Hardware Managed Cache Implementation

The authors present 7 different kernels, in which the cache is not handled by the programmer but left in the hands of the hardware. This approach is of course easier since it requires less tweaks. For this implementation each thread would iterates through the time dimension, accumulating the results for an $R_x \times R_y$ tile of baselines in the regsiters. Thread blocks tha toccur on the matrix diagonal, if the global thread idx is located in the super-diagonal the thread exits immediatley. 

Once accumulation is done the thread writes its results to device memory. 

**Imp** For optimum bandwidth for device-memory writes, the matrix elements are reordered into a **struct of float4 arrays**, in such a manner threads write 16 bytes to contiguous blocks of device memory, coalescing is achieved at the quarter warp level. 

To satisfy the input emmory requrements each thread must perform Rx and Ry loads for each row and column.

Size of the Row Read will eb equal to RxTx bytes, This will occupy macimum bandiwdth when 
1. The row size is a multiple of the L1 cache line size 
2. The memory transactions can be broken down into 128 byte requests at the full half or quarter warp level

All subsequent requests from this thread block for the same row will be fully cached assuming no evitions have taken place, and thus the L1 cache should automatically enable titling in the y dimension of size Ty 

Reading the columnd, each warp will request  $16 R_y(32/T_x)$ bytes where $32/T_x$ is the number of rows a given warp extends over.

**Remember the antenna data is the same for the row and column** As it is the same data. So Technically all this data should all be in Cache by the time we get to the reading of the  

![[./Images/Pasted image 20240518003341.png]]
The above results present the performance for the X-Engine kernel. For the following results simple optimisations were done, eg loop unrolling. 

Kernels 1,2 and 3 show a fixed kernel with differing sizes of tile sizes. We see negiligible increase in the performance, which the authors suggest that the bottle neck is not the device-memory bandwidth. For disabled cache, the performinace is essentially flat, showing that the imrpvement with increasing thread block size is due to increased data reuse. 

TODO: Implement this tiling procedure as a seperate kernel and compare the performance of these results with the current implementation of the correlation process. 

# Code








