Beamforming, scaling to 256 antennas:

The current implementation, based on the Mexart Beamformer, makes use of the SharedMemory to cooperatively load the antenna data for 64 antennas, for 64 time steps. 

Mexart implementation requires the integration of time samples (integration of 32 time samples). In our case this is not required. The Turing architecture has a shared memory size of 64KB maximum, 48 KB of constant memory. 

What is which? 
We make use of the Shared Memory to store both the phase delays for each beam along with the calibration coefficients for each antenna. 

Calibration Coeffieicnts we have a total of  ANT (64 antennas, a total of  0.5 kb)
Antenna Data The threads cooperatively load the antenna data for 64 time samples, (64 beams, 64 time samples, results in 8Kb)
Phase Delays we have a total of ANT *  BEAMS, stored inside the constant memory (for 64 beams and 64 Antennas, we have a total of 16Kb, each delay requires 4 bytes )


Attempting to load 256 antenna data in shared memory would rtequire 128KB of shared memory, the limit is 64KB. 

To support 128 antennas, we would require a total amount of 32kb of constant memory
To support 256 antennas we would require a total amount of 64kb of constant memory (assuming that the beam count is held static for 64 beams)

The first attempt at scaling to 256 antennas, we will make use of a windowed approach, technically running the same kernel multiple times, while loading different elements to constant memory:


### Looping over the kernel 

Binary: **scaled_beamformer** 

Host-side loop calling the kernel multiple times
Constant memory is being updated on each iteration (shifting window of the elemnets)
Phase Delays windows are pre-allocated on the host side
Issues were noticed when the shared memory is accessed when constructing the actual beams
Writing to shared memory is efficient since the writing is occuring, time sample by time sample
However when reading data, each thread is taking care to construct an arbitrary beam over a specific timessamples, in which case the reads by different threads are not coalesced

Structuere of shared memory: Every row contains the antenna signal for a specific time sample

### Looping over the kernel with inverted writes to shared memory 

Binary: **scaled_beamformer_sm_opt**

Host-side loop calling the kernel multiple times
We are inverting the way we are writing the elements, therefore we are inverting the structure of the shared memory from Every row containg the values for a single time sample, to a shared memory containing the values of a specific antenna for all 64 time samples at every rows. 

In this case, we are shifting the problem, we will not have any issues in the reading process, but we should expect some contention in the writing process

### Looping over the kernel with tweaked writing process

Binary: **scaled_beamformer_shfl**

Host-side loop calling the kernel multiple times 
Instead of inverting the writing process we readjust the secondary for-loop.
Previous iterations we were reading from Shared Memory in an coalesced manner

We counter this by having all threads focus on a single time sample at a time. 
Each thread loads the phase delay for a single antenna

Once the antenna signal is multiplied by phase delay for the respective beam, we make use of the **__shfl_down_sync**.

Since we are executing with 64 threads per block, we have 2 warps per block. As such by the end of the shuffle down operations we will end up with two values for the beam, which we need to add together using **atomicAdd**

The process is repeated for the rest of the time samples. 

And the same windowing approach is used, where the kernel is called multiple times, with different phase delay in constant memory

### Loop inside the kernel

Binary: **scaled_beamformer_looped_kernel**

In the previous attempts the shifting window to handle 256 antennas was outside the kernel. 
Therefore for 64 antennas, we were updating the constant memory and calling the kernel 4 times (handling 64 antennas with every kernel exection)

Constantr memory is limited to 48Kb, For 256 antennas and 64 beams, we have 64Kb of phase delays. 

Moved the phase delays to global memory 
Introduced new for loop over all the kernel code, accept the initialisation elements 






