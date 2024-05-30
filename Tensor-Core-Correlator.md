Recent GPUs are equipped with Tensor Cores that perform specific workloads (typically artificial inteligence) an order of magnitude more efficiently than regular GPU cores. The paper investigates the use and application of Tensor Cores for Crrelation Computation, Along with the paper, the authors also provide a library that hides the implementation complications from the User. 

How it works:

For each observed frequency channel, the correlator multiplies a matrix with filtered samples S by its own Hermition where S has size number of receives times the number of samples over which the correlation is integrated. 

For computational reduction only the one side of the diganoal is computed and stored. 
![[Images/Pasted image 20240515173751.png]]

Essentially each tensor core perfortmas the operation D = A * B + C

where A, B C and D are fixed size matricxes, (typically 16 x 16). A and B contain the limited precision values while C and D normally contain 32 Bit Values. For large matrices, these can be efficiently decomposed by mulipication into tensore core sized multilications. 

**For each observed frequency channel, the correlator multiplies a matrixc with filtered samples S by its own hermition where S has size number of receives times the number of samples opver which the correlations are integrated** -> Understand thoroughly

However, tensor core hardware and also WMMA programming interface only operate on rectangular data structures, which leads to several complicatiojs when adopting Tensor Cores for Cross Correlation 

# Complex Numbers Support 
Tensor cores can only operate on real-valued matrices and do not support complex-valued samples and visibilites natively. In particular, they can neither swizzle real and imaginary parts nor perform fused multiply-sub operations which ar ebot necessary for multiplying complex numbers. 

As such: 
1. GPU cores were utilised to prepare the data for this reason 
Left and Middle Matrices store the real and imaginary parts of a complex value in two consecutive memory locations,
Data in the right hand side matrix are reordered before being loaded into the tensor cores
Each row from the original input is copied into the right-hand side matrix twice. 
1. A literal copy
2. A copy with all real and imaginary parts swapped and all real parts negated 

This way, a real value in the left matrix becomes the dot product of the indicated row in the 
# Triangular Output Data 


1. Diffucilt to balance the work evenly over the GPUs compute resources 
	1. Coarsest level, the work is decomposed into rectangles of 64x32 receivers and triangles of 64x64 receivers, which are processed by different thread blocks. 
	2. Alternative block sizes are supported as well and perform better in specific use cases 
2. Matreix entites on the wrong side of the diagnoal are computed redundantly since dybnamic checks to avoid redundant computations are costlier. 
	1. Moreover, beyond the right edge if the numebr of receivers is not a muliple of 48 and 64, there is an impact on performance. 
3. The implementation bypasses the WMMA interface and writes directly from registers into the tirangular data structure reciding in GPU memory. 
# Fast Data Provision

Another problem is, how to provide the tensor cores with data fast enought


## Performance and energy efficiency

Performance and efficiency were compared to xGPU. 
![[Images/Pasted image 20240515173757.png]]
![[Images/Pasted image 20240515173810.png]]


Top three curves show the performanc erof the Tensor Core Correlator as a function of the number of receivers, for 4, 8 and 16-bit input. Saw-Tooth patterns are caused by the work-distribution imbalances and redundant computations for non-multiplies of 64 or 64 recievers. The remaining two curves present the same performance results for the xGPU. 

# Discussion 
Due to new hardware not necessarily following Moore's law when it comes to performance improvements. The results provided by xGPU fails for larger and larger workloads. the tensor cores are a disruptive tecvhnology and as it can be seen the performance introduced by tensor cores is astronomical compared to that achieved by xGPU...

```
Sidenote: if we had to make use of this approach, we would need to rearrange the data retreived for the beamforming, and make use of the following approach (of course it needs to be adapted in bare CUDA Kernels)
```

```
data = numpy.random.randn(1000, 32, 48)   # time, channel, input
data = data.astype(numpy.float32)         # beam, channel input
coeffs = numpy.ones((1, 32, 48))

for i in range(coeffs.shape[1]):
    coeffs[:,i] = i/32.0

coeffs = coeffs.astype(numpy.float32)
beam = numpy.matmul(coeffs.transpose(1,0,2), data.transpose(1,2,0))
beam = beam.transpose(2,0,1)               # time, channel, beam

print('numpy.matmul:', beam[0,10,0])
print('numpy manual:', (data[0,10,:]*coeffs[0,10,:]).sum())

data = bifrost.ndarray(data, space='cuda')
coeffs = bifrost.ndarray(coeffs, space='cuda')
beam = bifrost.ndarray(shape=(32,1,1000), dtype=numpy.float32, space='cuda')

l = bifrost.linalg.LinAlg()
beam = l.matmul(1.0, coeffs.transpose(1,0,2), data.transpose(1,2,0), 0.0, beam)
beam2 = beam.copy(space='system')
beam2 = beam2.transpose(2, 0, 1)
print('bifrost:', beam2[0,10,0])
```

The reshuffiling of data might be a problem, but there should be some support from CUDA for this...