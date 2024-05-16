Shared Memory in CUDA is divided into multiple memory banks, where each bank can servie one address per clock cycle. Modern CUDA-capable GPUs have 32 banks. 

The address space is divided in a manner that 32-bit words are assigned to consecutive banks. As such:

Bank 0 handles address 0, 32, 64, 96
Bank 1 handles address 1, 33, 65, 97
and so on and so forth. 

Problems arise when multiple threads (in a warp) access different memory address that fall into the same memory bank, **Bank Conflict**. When this occurs, access to the banks needs to be serialised, resulting in reduced memory throughput and an increased latency. 

**TODO** continue here 