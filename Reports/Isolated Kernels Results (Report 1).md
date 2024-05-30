
# Combined Kernels Flow

## Beamforming 

The beamforming operations have remained unchanged, apart from changing the shared memory for the antenna data from float2, back to sub_input_t (which in our case we are passing elements of type Complex8), which is equal to uint_8_t. This eliviates bank conflicts. 

## Correlation

For the correlation process, we introduced the baseline pairs to the constant memory. The correlation functionality makes use of the shared memory as well. Before the correlation process, the antenna data for 64 time samples is loaded to the shared memory, and we utilise this data for the cross-correlation process. In total, for 64 antennas we require 2048 baselines. 

First implementation, devided the baseline computation into 64 contigous baselines per thread. However, interleaving of baselines was introduced to improve coherency of memory access. The baselines are integrated over the size of the block. 

# Isolating the Kernels
Definitions were introduced in the combined kernel to selective discrimitate components of the kernel while maintaining the kernel as is. Future iterations of the kernel should keep these flags for ease of seperation. 

Two new binaries were created in release form:
1. isolated_beamformer
2. isolated_correlator

Both isolated drivers compute are executing the same kernel, therefore each driver is allocating the input data necessary for both components. Important thing to highlight is that the isolated kernel for the beamforming is failing in the verification process. The combined kernel functions perfectly fine and even the isolated correlation works fine.  

The two drivers were run for a total of 10 runs each and the resulting time taken and average time (both in ms) were computed.

The results were computed for 64 antennas, 64 beams, 2048 time samples and 512 channels.
Results were conducted on the 2080TI through WSL

1. The isolated beamformer took a total of 793.406ms, averaging at **79.3406** ms per run
2. The isolated correlator took a total of 3056.27, averaging a **305.627** ms per run. 
3. The baseline combined beamformer took a total of  **3649.49** ms, averaging **364.949** ms per run.

The timing results that were measured on Gluttony are as follows:
1. The isolated beamformer took a total of 457.167 ms, averaging at **45.7167** ms per run
2. The isolated correlator took a total of 3449.24ms, averaging at **344.924ms** per run
3. The baseline combined beamformer took a total of 3553.69ms, averaging at **355.369** ms each run

For each of these runs we will be computing the a report to further analyse gpu occupancy amongst other metrics.




### Update 1: 
There was an error in the correlator, since we combined them we were replicating the correlation process for the 64 beams, each z idx essentially increasing the amount of writes to global memory. 

The revised Performance results on WSL for 10 iterations are:
1. Same performance achieved for the isolated beamformer
2. Isolated correlator took a total of 353.073 ms for an average kernel performance of **35.3072** ms per iteration
3. Combined beamformer took a total of 812.241 ms, each iteration taking an average of **81.224** ms 


xGPU Performance Hardware Managed Cache:








