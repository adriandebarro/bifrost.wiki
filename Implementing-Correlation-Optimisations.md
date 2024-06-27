
The following Optimisations were implemented seperately and combined, a brief overview of the performance of each will be higlighted in a seperate document. 


The following optimisations were implemented:
1. Use of Fused Multiply-Add Operations
2. Use of a 3D Texture instead of a 1D array for input
3. Different Warps to load the column and row data 
4. Less Kernel


Imp: These optimisations have been implemented for the Software Managed Caching only.
For a brief overview of the software managed cache Tiling the following are the details:
1. Similar to the hardware managed caching technique, we tile the correlation matrix
	1. Important, you do not need to compute all the correlations, since the matrix is symmetric, however there are papers and implementations in which the whole thing is comptued given that the tiling strategy would be simpler
2. For a tile, two different dimensions are required 
	1. Register Dimensions
		1. Register Dimensions are in essence what each thread of a block will be computing, 1,1 would mean that each thread would vbe computing a single correlation, while in a 2,2 setting each thread will be computing 4 correlations, so on and so forth. 
	2. Tile Dimensions
		1. The tile dimensions dectate the thread block dimensions
	3. Combinig both the Register and the Tile dimensions, we can calculate the total amount of correlations that can be computed, it might be the case that the combination of the tile dimensions and register dimensions, can go over the total amount of antennas we are correlating 
3. Once we have the total amount of blocks required, say $x$, for a number of channels $y$. We can construct the 2D grid, $x$ blocks for each channel. 
4. For the Software managed, there is another added parameter V, V specified the amount of elements each thread will be loading when filling in information from the column and the row.
5. So the first $n$ threads of a block will take care of loading the column and the row data for each tile.
6. Once loaded the correlation process can be computed and the results are pushed to main memory


### Introduction of Fused Multiply Add 
```
#ifndef ENABLE_FUSED_MULTIPLY_SUM
float2 res = complexMultiply(ant_1_data, ant_2_data);
accumaltion_registers[temp_idx].x += res.x;
accumaltion_registers[temp_idx].y += res.y;
#else
accumaltion_registers[temp_idx].x = __fadd_rn(accumaltion_registers[temp_idx].x, __fmaf_rn(ant_1_data.x, ant_2_data.x, -__fmaf_rn(ant_1_data.y, ant_2_data.y, 0.0f)));

accumaltion_registers[temp_idx].y = __fadd_rn(accumaltion_registers[temp_idx].y, __fmaf_rn(ant_1_data.x, ant_2_data.y, +__fmaf_rn(ant_1_data.y, ant_2_data.x, 0.0f)));
#endif
```


### Introduction of Input data into a texture

For the correlation, we are currently integration over a number of time samples. The input is as per usualy, *Time Samples* $\rightarrow$ *Channels* $\rightarrow$ Antennas. We can construct a 3D texture from the received data, where the depth is respectively the time samples. Once we switch to a Texture instead of a 1D array, we can reduce the pointer arithmetic that we were performing in the base implementation. The following are the details for implementing the textures for out antenna data: 

#### Construction of the Texture

```
// in case we enabled the texture optimisation, we need to initialise the data
1::::
cudaExtent volumeSize = make_cudaExtent(antennaDetails._nant, antennaDetails._nchan, antennaDetails._nts);
cudaChannelFormatDesc channelDesc = cudaCreateChannelDesc<uchar2>();
CudaSafeCall(cudaMalloc3DArray(&correlationDetails.texRef, &channelDesc, volumeSize));
2::::
cudaPitchedPtr pitchedPtr;
pitchedPtr.ptr = input_data;
pitchedPtr.pitch = antennaDetails._nant * sizeof(uchar2);
pitchedPtr.xsize = antennaDetails._nant;
pitchedPtr.ysize = antennaDetails._nchan;
3::::
cudaMemcpy3DParms copyParams = {0};
copyParams.srcPtr = pitchedPtr;
copyParams.dstArray = correlationDetails.texRef;
copyParams.extent = volumeSize;
copyParams.kind = cudaMemcpyHostToDevice;
cudaMemcpy3D(&copyParams);
4::::
cudaTextureObject_t tex;
cudaResourceDesc resDesc;
memset(&resDesc, 0, sizeof(resDesc));
resDesc.resType = cudaResourceTypeArray;
resDesc.res.array.array = correlationDetails.texRef;
5::::
cudaTextureDesc texDesc;
memset(&texDesc, 0, sizeof(texDesc));
texDesc.addressMode[0] = cudaAddressModeClamp;
texDesc.addressMode[1] = cudaAddressModeClamp;
texDesc.addressMode[2] = cudaAddressModeClamp;
texDesc.filterMode = cudaFilterModePoint;
texDesc.readMode = cudaReadModeElementType;
texDesc.normalizedCoords = 0;
6::::
CudaSafeCall(cudaCreateTextureObject(&tex, &resDesc, &texDesc, nullptr));
CudaCheckError();
```


in the above segment we are preparing the texture that we will be passing to the kernel. Important to higlight that when creating the description of the texture we are specifying pixel has the type uchar2, which is inline with the data thajt we are epxecting. 

##### 1::::
Specifying the dimensions of the texture, channel description and allocating the respective texture

##### 2::::
The *cudaPitchedPtr* describes the width in bytes and dimensions of the texture. It ensures the 3D texture is aligned in memory 
##### 3::::
Copying of the input signals to the 3D Structure
##### 4::::
Specifying the resourcem description 

##### 5::::
specifying the cudaTextureDesc is the structure in CUDA that is used to describe the properties and behavior of a texture reference when it is bound to a CUDA array or linear memory. 

##### 6::::
creating the texture object

We then pass the tex variable, $cudaTextureObject\_t$  to the kernel.


### Loading data 
```
float fts_idx = static_cast<float>(ts_idx);
float fchan_idx = static_cast<float>(chan_idx);
float fx = static_cast<float>((int)((int)(global_starting_i + (block_thread_idx * 2 + x_idx))));
  
uchar2 val = tex3D<uchar2>(inputTex, fx, fchan_idx,fts_idx);
pRowData[block_thread_idx * 2 + x_idx].x = val.x;
pRowData[block_thread_idx * 2 + x_idx].y = val.y;
```

Similarly we do the same for the column:

```
float fts_idx = static_cast<float>(ts_idx);
float fchan_idx = static_cast<float>(chan_idx);
float fx = static_cast<float>((int)(global_starting_j + ((relative_block_idx * v) +  x_idx)));

uchar2 val = tex3D<uchar2>(inputTex, fx,  fchan_idx, fts_idx);
pColumnData[(relative_block_idx * v) + x_idx].x = val.x;
pColumnData[(relative_block_idx * v) + x_idx].y = val.y;
```


With this optimisation we do not have to go through all the pointer arithmetic that is usually involveikd when loading the data from a 1D array.

##### Multiple warps loading data 

Warp 0 Loads the row data, while warp one will load the column data, this method relies on thread synchronisation requiring to syncthreads to ensure that the data is loaded. The loaded data would reside in shared memory. A solution to the thread syncing is to have a double buffering mechanisim. This amount of threads loading into shared memory from each warp is dependent in on $V$. This can be pre-determined and passed to the function on the fly. An additional improvement introduced is to interleave the loading of data. Instead of threads loading contigous elements ,the interleaving should improve cache hits.

# Less Kernel

This approach is still based on the tiling method, however, the column data is only loaded on the fly by the first element of each row, requiring less shared memory access. ( we may be introducing still some warp divergence)

!()[./Images/Pasted image 20240625155503.png]

Profiling a base implementation (attached to commit: https://github.com/ledatelescope/bifrost/commit/8d148e35b175573e957f337dd1e5a04bec7939ea)

![[Images/Pasted image 20240625160503.png|1000]]

Current base implementation is making use of shared memory to load in step lock the current row element (loaded by thread 0 of the row) and each row element is repeatedly loading the row element data. We will attempt to introduce the use of shuffle to implement improved communication between elements in the same warp. Again, this shouldn't be an issue, because we can compensate via register dimensions to increase the computational throughput of the block.

### Optimising implementation using __shfl intrinsics

In an effort to reduce the use of shared memory in favour of registers, **__shfl intrinsics** were utilised. We know that elements will be processing elements in the same row, as such there is no need for all rows to load the same data, but one should suffice, whilst for the column data, similar to the base implementation we can make use of shuffle intrinsics to eliminate the use of the shared memory, since shuffle intrinsics operate directly on registers. The only problem with shuffle intrinsics is that they are only able to work at warp level. This limits drastically the tile sizes that we can operate with, since the biggest tile sizes will be what should amount to 32 threads. Otherwise we will end up with multiple warps and a clever how work is split within a block. 

for the propagation of column information the following code was introduced: 
```
input_t native_ant_2_data = column_window_values[y_idx];

int val = 0;

val |= native_ant_2_data.real << 8;
val |= native_ant_2_data.imag;

// we will be propagating the value of the column data to all threads in the x direction

val = __shfl_sync(0xFFFFFFFF,val, (int)blockDim.x * threadIdx.y, (int)blockDim.x);

native_ant_2_data.imag = val & 0xFF;
native_ant_2_data.real = (val >> 8) & 0xFF;
```

we are making use of the shuffle to propagate the value read by the every thread with threadIdx.x == 0 into the rest of the row. Shuffle intrinsics are only able to handle specific types, as such, the Complex8 type had to be encoded in an int before broadcasting. 

For the row elements propagation, we could not make use of the **__shfl_sync**, since we need to specify an offset not a range of elements that will be receiving the update. This was accomplished as follows: 

```
input_t native_ant_1_data = current_window_values[x_idx];

int val_1 = 0;

val_1 |= native_ant_1_data.real << 8;
val_1 |= native_ant_1_data.imag;

int up_val = 0;

for(int iter_idx = 0; iter_idx < blockDim.y; iter_idx++)
{
	int active_mask = __activemask();
	int temp_val = __shfl_up_sync(active_mask, val_1, blockDim.x);

	if(threadIdx.y == iter_idx)
	{
		up_val = temp_val;
	}
}

//printf("Thread %d final value = %d\n", threadIdx.x, up_val);

native_ant_1_data.imag = up_val & 0xFF;
native_ant_1_data.real = (up_val >> 8) & 0xFF;
```

Each thread with threadIdx.y == 0, pre loads the data for the current time sample and corresponding tile information and propagated at runtime. We make use of the **__shfl_up** to accomplish this. The offset is kept static, the distance between two elements found in the same column is equal to a side of the thread block. We are looping so all column elements receive the propagated initial value. Once that is done the encoded antenna values are extracted and processed accordingly.  

We can improve the performance by encoding multiple data elements in one swoop, if the register dimensions are bigger than 1. Given that there is support for float2, we could optimise broacasting method more.


#### Profiling 
As previously mentioned we are restricted by the tile size, we used a tile dimensions of 5,5, which equates to a threadblock with 25 threads and a register dimensions of 4,4. The resulting profiling summary can be accessed in **less_shfl_opt**. 

![[Images/Pasted image 20240626153631.png|1000]]

Theoretical Occupancy cannot be improved without employing further threads, which is not achievable given that we are only allowed a single warp (due to constraints imposed by intrinsices). Memory access can of course be improved, however, it is of no relevance, given the previously mentioned issue. While the block size has the same issue, we could improve the blocksize performance by using rectangular tiles, but I dont think its worth the effort. Talk to Alessio about going forward. 
