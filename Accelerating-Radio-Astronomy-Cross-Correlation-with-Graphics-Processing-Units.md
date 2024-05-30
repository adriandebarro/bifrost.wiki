XGPU, is built using the following paper:

Link:https://arxiv.org/pdf/1107.4264

A more technical summary, with implementation details can be accessed ![here](xGPU%20Implementation%20Details.md)
### Abstract
Present a highly parlallel implementation of the cross-correlation of time series data using GPUs Scalable to hundreds of independent inputs and suitable for the procesisng of signals from Large-N arays of many radio antennas. 

X-engine (the cross-correlator) is implemented efficiently on Fermi's arhcitecture.
Sustaining up to 79% of the peak single precision floating-point throughput

### Introduction

Application of GPUs for cross-correlation, is not new, several other works have investigated this problem
1. 7 - GPU accelerated radio astronomy signal convolution
2. 19 - A GPUbased Real-time Software Correlation System for the Murchison Widefield Array Prototype
3. 12 - Using many-core hardware to correlate radio astronomy signals

However, in al lcases only 10-30% of the GPU's peak performance was obtained, while the problem was described as being bandwidth bound. 

*this work presentjs an approach to cross-correlation that is catered by deep memory hierarchy of Nvidia's Fermi GPU*. 

Hardware and software amanged caches are compared

With software managed caches achieving up to 79% of peak performance. 

### Cross Correlation 

FX and XF engines (F stands for the Fourier Transform applied to the received signals from the Antennas, while the X stands for the cross-correlation process that needs to be computed between )

Raleigh criterion $\theta = \frac{\lambda}{d}$ states the angular resolution theta is achievable through direction observation form focussing optics of diameter d observing light of wavelength $\lambda$.

For radio frequencies, this would require optics of an improbable diameter. 

#### Rayleigh's criterion
Rayleigh's criterion is a key concept in the field of optics, particularly when discussing the resolution of optical systems like microscopes and telescopes. It provides a criterion for determining the minimum angular separation at which two point light sources can be resolved as distinct entities by an imaging system.

##### Definition of criterion
For a circlar apertuire the criterion can be expressed as follows: 

![[Images/Pasted image 20240515173133.png]]
![[Images/Pasted image 20240515173237.png]]

So, to see further away, we would need bigger and bigger diamters for our telescopes, that is why interferometry is so powerful. 

#### Interferometry 
For a 2D array of antennas, we can do synthesis imaging. by combining the received signal from all antennas into beams, by having them act as a single virutal telescope. The virtual diameter given by the length of the farthest distance between the antennas. 
![[Images/Pasted image 20240515173250.png]]

$A_k$ is the signal at station $k$ and $(A_i \star A_j)(\tau)$ is the cross-correlation. 

Let us disect a little bit what is happening in the above equation. For a frequency $\upsilon$ we can compute the power spectrum. We are integrating over all time delays between two signals. This equation  is the frequency-domain representatio nbetween two signals $A_i$ and $A_j$. Therefore in essence by computing the cross crrelation and computing the sinusoidal waves that make up a particular frequency we can see in fourier domain, how these two signals correlate. Below is a breakdown of the whole equation: 
![[Images/Pasted image 20240515173300.png]]

Of course this equaiton is assuming a continous signal, for a continously sampled signal. Whereas the vltage time-series from each antenna will be digitized and sampled at a given total bandiwdth B. 

When digitising the received signal, we will have an input that varies between 2 and 12 bits stored in two's complement. Input signal is divided into F frequency channels. While the channel count is is decided on the application domain. The width of each channel is dependant o nthe $Nyquist-shannon theoreom$. 

For Radio astronomy the processor that produces the power spectrum of an array of antennas os known as the correlator,. This would compute equation (1) directrly, therefore the cross correlation followed by the fourier transform. This approach is known as a lag correlator or XF (x signifies the correlation process and F signifies the fourier transfomr). For a correlator processing F frequency channels, from N stations this cales to $O(FN^2)$. Howwever cross correlation is analogous to the convolution theorem: 
![[Images/Pasted image 20240515173335.png]]
and as such the power spectrum can be written as:

![[Images/Pasted image 20240515173343.png]]

For all baselines, we have a summation over time, if we are integrating due to SNR
![[Images/Pasted image 20240515173351.png]]

$S(\upsilon)$ is the correlation matricx and $X_t(\upsilon)$ is the vector of signals from N stations signal at time t. 

The cross correlation matrix, is hermitian, aka diagonally symmetric, as such we do not need to compute all of it but only the top or bottom parts of it. 
![[Images/Pasted image 20240515173355.png]]

#### Characterising the X-Engine


Arithmetic Intensity is the critical measure of perforamnce obtainable. More specifically, how many floating points operations need to performed per byte of information transferred. 

Each baseline, we muist compute the outer product of two distinct complex valued vectors of length two and sum the results to an accumulator. Assuming 32-bit floating point data, this requires 32 bytes of input, 32 flops (16 multiply-adds) and anotheer 64 bytes to the read and write e of the accumulator, resulting in an arithmetic intensity that is equal to 39/96.

** In our case we do not have polarisation ** therefore the input part is 16 bytes. Therefore the FLOPS count would drop. Proportionally the amount of input data would also drop and the output to the accumulator would also drop to half. Arithmetic Intensity is the ratio of FLOPS/BYTES(input+output). 


However, this ckan be improved futher:

1. Instead of considering a single basleine, we consider a tile of baelines of size $mxn$. Thereis a significant data reuse between the baselines and we need only load a columne of longth n and a row of lingth m to satidy all input memory requirements
2. Outputp memory traffic is suppressed by a factor of I if we do not store the accumulated result until we have completed calculations for all I samples. 
	1. Where I is the integration length accross time (in our base implementation is 64 time samples)
![[Images/Pasted image 20240515173405.png]]


This changes the arithmetic Intensity to the previously presented equation. Therefore, we only write once we have accumulated the resulting results. 

This is a similar approach to the one used in **GEMM** 
6. 


##### Hardware Correlators 
##### Graphics Processing Units 
Fermi provides up to 512 processing cores, arranged in units of 32, each of which is known as a streaming multiprocessor. 
Programming model is described as being SIMT - Single Instruction Multiple Threads

Each group of threads acting cooperatively is known as a thread-block,. 
Each thread block is assigned to an SM and depending on the resources available, multiple thread blocks can be asisgned t oeach SM. 

Each thread block is then subdivded into groups of 32 threads, a warp, which can be treeated as the SIMD. 

Branching is permissable, however, in case of branching, execution is usually serialised and should be avodied. 

Overhead for creating and destroying threadfs is extrenmly small,m with context switchingt being essentially free. 

Latency can be hidden by having many more threads active than there are cores, so that threeads that are stalled waiting for instruction to complete can be replaces with threads that are ready to execute.

Hierarchy of the Fermi memory architecture:
![[Images/Pasted image 20240515173414.png]]

![[Images/Pasted image 20240515173425.png]]

Above we have the memory architectures for the fermi, Pascal and Turing architectures. 

There is an L1 cache per sm and an L2 cache thaqt is shared between all cores. 

When a thread requests data, it first goes through the L1 cache then L2 cache and finally off chip to the device memory. there is a pool of 32768 32-bit registes available with a maximum of 63 registers per thread.

For sub-128 byte memory access patterns, it can be advantageous to disable the L1 cache, or to read 8 through the texture cache; here the L2 cache-line size of 32 bytes determines transaction granularity.

#### Previous Work

Up until this publication, there were three other publications of note.

7. Implemented the X-Engine only and compared directly to performance obtained was compared only to the CPU Implementation 
19. Used similar Strategoes to those presented in 7 to sustain arund 120 GGLOPS at an antenna count equal to 32. A full FX correlatr was implemented on a single GPU using the CUFFT library. Approach however suffers from poor scalability at large N since it cannot be spread simply across multiple GPUs because a corner turn is required between the F- and X- engines. 
12. An exhaustive comparison of X-Engine performance across various multi- and many-core processors and found that a fully integrated GPU x- engine soultion would be bound by PCIe bus transfers, which restricts the performance to 243 GFlops (for N = 64)
TODO 
Need to compute the current GFLOPS Count for the kernel 

#### X-Engine Kernel Implementation

 Authros made use of the following compiler fllags:

```
-X abi=no -m32
```

Disabling printf support in CUDA kernels and also using 32-bit pointers respectively. This reduces the requirejd registeur counts and improving the performance through higher occupancy.

![[Images/Pasted image 20240515173440.png]]


In the table above the arithmetic intensity required to achieve peak performance when transferring data from each of the memory spaces is presented. There is the following assumption,.

Since the authors are making use of the Fermi architecture, each thread is allotted a total of 63 registers which equates to a maximum tile of 2x2. thus a multi-level tiling strategy is required. 


Lets breakdown the multilevel tiling specified in the text: 
If all memory traffic were to be sourced from device memory, an 8×8 register tile size would be required if a simple one-level tiling strategy is used. However, with a 63 register-per-thread limit, the maximum tile size achievable is 2 × 2. Thus a multi-level tiling strategy is vital. In the second and third columns of Table 1 we consider the required square tile size at level i given that the memory traffic originates from level i + 1, and the resulting resources required to achieve this. At the registers, all data is sourced from the shared memory / L1 cache requiring a minimum thread granularity of one thread per baseline, or a register tiling of 1 × 1. Since a specific thread block’s assignment is not exposed to the CUDA programmer, in moving data to shared memory / L1 cache we ignore the L2 cache, and consider next the device memory. The resulting 8 × 8 tile size requires 256 bytes of storage, and so is easily achievable with high occupancy since we have a 48 KiB pool of shared memory to draw upon. Could you explain more thoroughly whatis happening here?

##### Explanation
The text you're referring to discusses a multi-level tiling strategy for optimizing CUDA kernel performance. Let's break down the explanation step by step to better understand the optimization process and how it relates to CUDA architecture, particularly in the context of memory and register usage.

### Multi-Level Tiling Strategy

**Tiling** is a common optimization technique used in high-performance computing to improve data locality and reduce memory traffic. The idea is to break down large matrices or arrays into smaller "tiles" or "blocks" so that they fit into faster memory levels (like registers or shared memory) when performing operations on them.

1. **Device Memory to Shared Memory Tiling:**
    
    - **Large Tile Size in Device Memory:** Initially, the text mentions that if memory operations were sourced directly from device memory without tiling, an 8x8 tile would be required for optimal performance. This means each thread would ideally work on a subsection of the larger data structure that is 8 elements by 8 elements, leading to a tile size of 64 elements.
    - **Storage Requirement:** Each element (assuming single-precision floating-point) is 4 bytes, so a tile size of 8x8 would require 8×8×4=2568×8×4=256 bytes of storage.
2. **Registers and Threads:**
    
    - **Register Limitation:** It mentions a limit of 63 registers per thread. This places a hard constraint on how much data a single thread can process using its registers. If we use a naive one-level tiling where all data comes from device memory into registers, the maximum tile size per thread would be limited by the number of registers. However, because of the register limit, the text says the maximum tile size achievable with registers directly is 2x2.
    - **Why Multi-Level Tiling is Needed:** Due to the register limit, using a larger tile like 8x8 directly in registers isn't feasible. Hence, a multi-level tiling approach is required, where data is moved in stages from slower to faster memory.
3. **Shared Memory Utilization:**
    
    - **Data Movement to Shared Memory:** To overcome the register limit, data is first moved to shared memory, which acts as a cache (or explicitly managed cache in CUDA).
    - **Occupancy and Shared Memory:** The text then notes that a tile of 8x8 requiring 256 bytes is manageable within the shared memory constraints because each SM (Streaming Multiprocessor) has 48 KiB of shared memory. This size supports high occupancy (many threads running simultaneously) because the shared memory can hold several such tiles at once.
4. **From Shared Memory to Registers:**
    
    - **Register Tiling at Finest Level:** Finally, it discusses that when data is in shared memory, each thread can work with smaller pieces of data, with minimal granularity being 1x1 from shared memory to registers, which optimizes the usage of registers and allows efficient data processing.

### Detailed Walkthrough

Here’s a more thorough step-by-step explanation:

- **Step 1: Compute with Large Tiles in Device Memory**
    
    - Without tiling, you would load 8x8 tiles directly from device memory to registers, which isn't feasible due to the 63 registers per thread limit.
- **Step 2: Move Data from Device Memory to Shared Memory**
    
    - Use shared memory as an intermediate storage to reduce the number of times you need to access the slower device memory.
    - An 8x8 tile (64 elements, requiring 256 bytes) is manageable within the shared memory constraints (48 KiB per SM), allowing for efficient use of shared memory and high occupancy.
- **Step 3: Process Data from Shared Memory to Registers**
    
    - With data now in shared memory, threads can access this data with much lower latency compared to device memory.
    - The limitation of registers per thread means that the direct computation from shared memory will typically use smaller tiles or even individual elements (1x1 tiling from shared memory to registers) to maximize the use of registers without spilling over.
- **Step 4: Optimizing Performance**
    
    - The strategy ensures that each thread can work as efficiently as possible with the data it needs without excessive register spilling or wasted memory bandwidth.
    - By first tiling into shared memory and then moving small portions into registers, the kernels can achieve higher computational throughput.

### Conclusion

This approach is a sophisticated way to manage and optimize memory usage in CUDA programs. By carefully designing data movement through various memory hierarchies (device memory -> shared memory -> registers), you can significantly improve the performance of your CUDA kernels, especially for operations on large data structures where memory bandwidth and latency have a substantial impact on performance. This multi-level tiling helps maintain high occupancy and efficient use of the GPU's computational resources.

To overcome the PCIe express bottleneck, the device memory tile size of 210 suggests that it will be impossible to feed the X-engine at a sustained rate for N < 210. However, note that for considering the full matrix, the required row is the conjugate of the column, halving the memory traffic. We delay further discussion of PCIe transfers until §5.

The structure of data inputted to the X-Engine aligns with the current data we currently have, therefore Time/Frequency/Antenna data 

###### Thread Block Mapping 
Every station needs to be correlated with every other and there are $\frac{1}{2}N(N+1)$ baselines (including autocorrelations)

Corresponding to the upper or lower triangular sub-matrix $\textbf{S}(\upsilon)$ making the abselines coomputation a little bit more complicated. 

Previous work uploaded the whole matrix of baselines, in case the baseline correspons to the upper triangular matrix, then it exits immediately. While the another work, stores the baselines to the constant cache. The authos deem the first approach as inelegant, while the second apprach is restricted by the constant memory. 

The alternatively deployeid strategy:

The authros deploy the minimum required number of thread blocks, i.e., those which lie iwhtin the lower traingular part of the matric, and calulate the global baseline index on the fly by mapping the x-dimension of the grid index to a 2-dimensional triangular-thread block index. 


Correlatio nmatrixc is tiled with squares of size $(R_xT_x \times R_yT_y)$ where $\vec{T} = (T_x T_y)$ is the 2 dimensional thread block size and $\vec{R} = (R_xR_y)$  is the 2 dimensional register tiling size. 

Grid dimensions are set as follows:![[Images/Pasted image 20240515173457.png]]

where $G_x$ is the number of required thread blocks per frequency channel and $G_y$ is trivially mapped to the frequency dimension

The mapping from grid index $g_x \ \epsilon [0, G_x)$ to the 2-dimensional triangular block index $\vec{b} = (b_x, b_y)$   is given by:![[Images/Pasted image 20240515173507.png]]![[Images/Pasted image 20240515173511.png]]
![[Images/Pasted image 20240515173552.png]]
##### Hardware-Managed Cache Implementation

We wil lskip this section for the time being. 

##### Software Managed Cache Implementation:


all memory load requests are undertaken cooperatively by all threads in the thread block, where some threads will load the required row, and others will load the required column. These numbers are then communicated through the shared memory before computation proceeds as before.

For a thread block of size $T_x \times T_y$ and register tiling of size $R_x \times R_y$ we require $4(R_xT_x + R_yT_y)$ real numbers. 

All $T_xT_y$ threads should partake in memory transations to maximise latency hiding 

To Satisfy this constraint: 

![[Images/Pasted image 20240515173606.png]]
wherje V is the number of floats loaded per thread