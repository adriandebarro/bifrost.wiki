Coalescing is the process of optimsing memory accesses so that multiplememory requests by threads in a warp are combined into as few transactions as possible. This is curcial tfor achieving high memory bandwidth and overall perfroamnce. Coalescing can occur both when reading from and writing to device memory. 

# Coalesced Memory Writes 

For writes to be coalesced, the memory addresses accessed by threads in a warp must follow a specific pattern. If threads in a warp access consecutive memory addresses that are aligned correctly, the memory controller can combine these individual write operations into a fewer larger transactions.

### Requirements of Coalesced Writes 

1. Contigous Access
	Threads in a warp should write to contigous memory addresses
2. Proper alignemnt
	 The starting address of the memory access must be aligned to the size of the memory transaction. For example, for 4-byte, that starting address should be a multiple of 128 bytes (32 threads * 4 bytes)
 3. Stride-1 Pattern
	 Each thread in the warp shouldwrite to a memory address that is a fixed stride away from the previous thread. The simplest and most common patternm is a strie-1 pattern, where thread i writes to address: 
	```
	base_address + i * element_size
    ```


## Partial Coalescing 
Managing coalesce writes at quarter or half waprs refers to achieving coalesced memory accesspatterns for segments of a warp, rather than the entire warp. A warp in CUDA conssits or 32 threads, but in some scenarios, it's challenging to achieve for the entire wapr. 