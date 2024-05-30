# Hardware Managed xGPU Implementation

Hardware Managed Caching implementation results. The results provided below are preliminary. Runs were executed on 2048 time samples, with 64 antennas and 512 channels. Benchmarking results will be taken post results at 65536 time samples test runs. 

For these test runs different tile and register sizes were utilised, in order to get a good glimpse at the performance. Benchmarks should give a good glimpse at the cache coherency and coaelscing of both reading anf writing. 

## Preliminary Results:

### Results for 64 antennas (Run on treachery on SM_70):
Tile: (2, 2)	Registers: (1, 1)	Execution Time: 54.8154ms
Tile: (2, 2)	Registers: (2, 2)	Execution Time: 49.2942ms
Tile: (2, 2)	Registers: (4, 4)	Execution Time: 66.3561ms
Tile: (2, 2)	Registers: (8, 8)	Execution Time: 87.0629ms
Tile: (2, 2)	Registers: (16, 16)	Execution Time: 176.326ms
Tile: (2, 2)	Registers: (32, 32)	Execution Time: 622.881ms
Tile: (3, 3)	Registers: (1, 1)	Execution Time: 23.3158ms
Tile: (3, 3)	Registers: (2, 2)	Execution Time: 23.5095ms
Tile: (3, 3)	Registers: (4, 4)	Execution Time: 29.2144ms
Tile: (3, 3)	Registers: (8, 8)	Execution Time: 42.5141ms
Tile: (3, 3)	Registers: (16, 16)	Execution Time: 156.834ms
Tile: (3, 3)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (4, 4)	Registers: (1, 1)	Execution Time: 14.3306ms
Tile: (4, 4)	Registers: (2, 2)	Execution Time: 16.7299ms
Tile: (4, 4)	Registers: (4, 4)	Execution Time: 20.1867ms
Tile: (4, 4)	Registers: (8, 8)	Execution Time: 44.3475ms
Tile: (4, 4)	Registers: (16, 16)	Execution Time: 157.907ms
Tile: (4, 4)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (8, 8)	Registers: (1, 1)	Execution Time: 5.58592ms
Tile: (8, 8)	Registers: (2, 2)	Execution Time: 6.34491ms
Tile: (8, 8)	Registers: (4, 4)	Execution Time: 12.3435ms
Tile: (8, 8)	Registers: (8, 8)	Execution Time: 45.7474ms
Tile: (8, 8)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (8, 8)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (16, 16)	Registers: (1, 1)	Execution Time: 5.72764ms
Tile: (16, 16)	Registers: (2, 2)	Execution Time: 8.32686ms
Tile: (16, 16)	Registers: (4, 4)	Execution Time: 12.5564ms
Tile: (16, 16)	Registers: (8, 8)	--Skipped out of bounds--
Tile: (16, 16)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (16, 16)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (1, 1)	Execution Time: 7.25596ms
Tile: (32, 32)	Registers: (2, 2)	Execution Time: 11.7343ms
Tile: (32, 32)	Registers: (4, 4)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (8, 8)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (32, 32)	--Skipped out of bounds--
### Results for 256 Antennas:
Tile: (2, 2)	Registers: (1, 1)	Execution Time: 761.679ms
Tile: (2, 2)	Registers: (2, 2)	Execution Time: 717.687ms
Tile: (2, 2)	Registers: (4, 4)	Execution Time: 871.485ms
Tile: (2, 2)	Registers: (8, 8)	Execution Time: 1641.17ms
Tile: (2, 2)	Registers: (16, 16)	Execution Time: 1913.25ms
Tile: (2, 2)	Registers: (32, 32)	Execution Time: 2491.44ms
Tile: (3, 3)	Registers: (1, 1)	Execution Time: 354.256ms
Tile: (3, 3)	Registers: (2, 2)	Execution Time: 322.013ms
Tile: (3, 3)	Registers: (4, 4)	Execution Time: 401.47ms
Tile: (3, 3)	Registers: (8, 8)	Execution Time: 706.073ms
Tile: (3, 3)	Registers: (16, 16)	Execution Time: 895.353ms
Tile: (3, 3)	Registers: (32, 32)	Execution Time: 1019.49ms
Tile: (4, 4)	Registers: (1, 1)	Execution Time: 208.207ms
Tile: (4, 4)	Registers: (2, 2)	Execution Time: 211.207ms
Tile: (4, 4)	Registers: (4, 4)	Execution Time: 342.103ms
Tile: (4, 4)	Registers: (8, 8)	Execution Time: 477.788ms
Tile: (4, 4)	Registers: (16, 16)	Execution Time: 543.317ms
Tile: (4, 4)	Registers: (32, 32)	Execution Time: 1289.32ms
Tile: (8, 8)	Registers: (1, 1)	Execution Time: 75.4754ms
Tile: (8, 8)	Registers: (2, 2)	Execution Time: 84.9637ms
Tile: (8, 8)	Registers: (4, 4)	Execution Time: 131.171ms
Tile: (8, 8)	Registers: (8, 8)	Execution Time: 205.285ms
Tile: (8, 8)	Registers: (16, 16)	Execution Time: 437.895ms
Tile: (8, 8)	Registers: (32, 32)	Execution Time: 1000.5ms
Tile: (16, 16)	Registers: (1, 1)	Execution Time: 76.8066ms
Tile: (16, 16)	Registers: (2, 2)	Execution Time: 82.3093ms
Tile: (16, 16)	Registers: (4, 4)	Execution Time: 96.5777ms
Tile: (16, 16)	Registers: (8, 8)	Execution Time: 195.021ms
Tile: (16, 16)	Registers: (16, 16)	Execution Time: 521.661ms
Tile: (16, 16)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (1, 1)	Execution Time: 81.5312ms
Tile: (32, 32)	Registers: (2, 2)	Execution Time: 91.3113ms
Tile: (32, 32)	Registers: (4, 4)	Execution Time: 116.893ms
Tile: (32, 32)	Registers: (8, 8)	Execution Time: 195.81ms
Tile: (32, 32)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (32, 32)	--Skipped out of bounds--
