
The software managed correlator was implemented using the details in xGPU: 
Important this implementation has not been optimised yet, we require to profuile this implementation to find the bottlenecks, 

## Preliminary Results:

### Results for 64 antennas (Run on treachery on SM_70):
Tile: (2, 2)	Registers: (1, 1)	Execution Time: 174.576ms
Tile: (2, 2)	Registers: (2, 2)	Execution Time: 86.4175ms
Tile: (2, 2)	Registers: (4, 4)	Execution Time: 63.5275ms
Tile: (2, 2)	Registers: (8, 8)	Execution Time: 66.1482ms
Tile: (2, 2)	Registers: (16, 16)	Execution Time: 79.9475ms
Tile: (2, 2)	Registers: (32, 32)	Execution Time: 206.016ms
Tile: (3, 3)	Registers: (1, 1)	Execution Time: 79.022ms
Tile: (3, 3)	Registers: (2, 2)	Execution Time: 35.682ms
Tile: (3, 3)	Registers: (4, 4)	Execution Time: 27.8954ms
Tile: (3, 3)	Registers: (8, 8)	Execution Time: 20.8844ms
Tile: (3, 3)	Registers: (16, 16)	Execution Time: 53.0338ms
Tile: (3, 3)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (4, 4)	Registers: (1, 1)	Execution Time: 47.8079ms
Tile: (4, 4)	Registers: (2, 2)	Execution Time: 24.4887ms
Tile: (4, 4)	Registers: (4, 4)	Execution Time: 18.3002ms
Tile: (4, 4)	Registers: (8, 8)	Execution Time: 20.9307ms
Tile: (4, 4)	Registers: (16, 16)	Execution Time: 53.0264ms
Tile: (4, 4)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (8, 8)	Registers: (1, 1)	Execution Time: 23.5429ms
Tile: (8, 8)	Registers: (2, 2)	Execution Time: 13.8642ms
Tile: (8, 8)	Registers: (4, 4)	Execution Time: 15.7074ms
Tile: (8, 8)	Registers: (8, 8)	Execution Time: 20.8449ms
Tile: (8, 8)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (8, 8)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (16, 16)	Registers: (1, 1)	Execution Time: 28.9067ms
Tile: (16, 16)	Registers: (2, 2)	Execution Time: 16.7459ms
Tile: (16, 16)	Registers: (4, 4)	Execution Time: 19.8071ms
Tile: (16, 16)	Registers: (8, 8)	--Skipped out of bounds--
Tile: (16, 16)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (16, 16)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (1, 1)	Execution Time: 44.392ms
Tile: (32, 32)	Registers: (2, 2)	Execution Time: 25.916ms
Tile: (32, 32)	Registers: (4, 4)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (8, 8)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (32, 32)	--Skipped out of bounds--

### Results for 64 Antennas with FMA Optimisation
Tile: (2, 2)	Registers: (1, 1)	Execution Time: 174.791ms
Tile: (2, 2)	Registers: (2, 2)	Execution Time: 86.5473ms
Tile: (2, 2)	Registers: (4, 4)	Execution Time: 63.7201ms
Tile: (2, 2)	Registers: (8, 8)	Execution Time: 65.74ms
Tile: (2, 2)	Registers: (16, 16)	Execution Time: 80.9264ms
Tile: (2, 2)	Registers: (32, 32)	Execution Time: 209.314ms
Tile: (3, 3)	Registers: (1, 1)	Execution Time: 79.128ms
Tile: (3, 3)	Registers: (2, 2)	Execution Time: 35.7344ms
Tile: (3, 3)	Registers: (4, 4)	Execution Time: 27.9774ms
Tile: (3, 3)	Registers: (8, 8)	Execution Time: 21.0308ms
Tile: (3, 3)	Registers: (16, 16)	Execution Time: 53.9042ms
Tile: (3, 3)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (4, 4)	Registers: (1, 1)	Execution Time: 47.798ms
Tile: (4, 4)	Registers: (2, 2)	Execution Time: 24.515ms
Tile: (4, 4)	Registers: (4, 4)	Execution Time: 18.3758ms
Tile: (4, 4)	Registers: (8, 8)	Execution Time: 21.0465ms
Tile: (4, 4)	Registers: (16, 16)	Execution Time: 53.914ms
Tile: (4, 4)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (8, 8)	Registers: (1, 1)	Execution Time: 24.2274ms
Tile: (8, 8)	Registers: (2, 2)	Execution Time: 13.992ms
Tile: (8, 8)	Registers: (4, 4)	Execution Time: 16.0886ms
Tile: (8, 8)	Registers: (8, 8)	Execution Time: 21.183ms
Tile: (8, 8)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (8, 8)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (16, 16)	Registers: (1, 1)	Execution Time: 29.2135ms
Tile: (16, 16)	Registers: (2, 2)	Execution Time: 16.8922ms
Tile: (16, 16)	Registers: (4, 4)	Execution Time: 18.7568ms
Tile: (16, 16)	Registers: (8, 8)	--Skipped out of bounds--
Tile: (16, 16)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (16, 16)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (1, 1)	Execution Time: 44.5671ms
Tile: (32, 32)	Registers: (2, 2)	Execution Time: 26.0987ms
Tile: (32, 32)	Registers: (4, 4)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (8, 8)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (32, 32)	--Skipped out of bounds--

### Results for 256 Antenna 
Tile: (2, 2)	Registers: (1, 1)	Execution Time: 2755.41ms
Tile: (2, 2)	Registers: (2, 2)	Execution Time: 1308.42ms
Tile: (2, 2)	Registers: (4, 4)	Execution Time: 891.851ms
Tile: (2, 2)	Registers: (8, 8)	Execution Time: 854.42ms
Tile: (2, 2)	Registers: (16, 16)	Execution Time: 903.53ms
Tile: (2, 2)	Registers: (32, 32)	Execution Time: 1005.41ms
Tile: (3, 3)	Registers: (1, 1)	Execution Time: 1234.45ms
Tile: (3, 3)	Registers: (2, 2)	Execution Time: 573.092ms
Tile: (3, 3)	Registers: (4, 4)	Execution Time: 404.753ms
Tile: (3, 3)	Registers: (8, 8)	Execution Time: 351.188ms
Tile: (3, 3)	Registers: (16, 16)	Execution Time: 393.901ms
Tile: (3, 3)	Registers: (32, 32)	Execution Time: 316.807ms
Tile: (4, 4)	Registers: (1, 1)	Execution Time: 705.958ms
Tile: (4, 4)	Registers: (2, 2)	Execution Time: 336.125ms
Tile: (4, 4)	Registers: (4, 4)	Execution Time: 239.709ms
Tile: (4, 4)	Registers: (8, 8)	Execution Time: 233.369ms
Tile: (4, 4)	Registers: (16, 16)	Execution Time: 254.489ms
Tile: (4, 4)	Registers: (32, 32)	Execution Time: 315.658ms
Tile: (8, 8)	Registers: (1, 1)	Execution Time: 335.32ms
Tile: (8, 8)	Registers: (2, 2)	Execution Time: 172.208ms
Tile: (8, 8)	Registers: (4, 4)	Execution Time: 144.055ms
Tile: (8, 8)	Registers: (8, 8)	Execution Time: 156.902ms
Tile: (8, 8)	Registers: (16, 16)	Execution Time: 218.77ms
Tile: (8, 8)	Registers: (32, 32)	Execution Time: 300.557ms
Tile: (16, 16)	Registers: (1, 1)	Execution Time: 387.265ms
Tile: (16, 16)	Registers: (2, 2)	Execution Time: 189.902ms
Tile: (16, 16)	Registers: (4, 4)	Execution Time: 159.587ms
Tile: (16, 16)	Registers: (8, 8)	Execution Time: 184.314ms
Tile: (16, 16)	Registers: (16, 16)	Execution Time: 293.642ms
Tile: (16, 16)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (1, 1)	Execution Time: 511.765ms
Tile: (32, 32)	Registers: (2, 2)	Execution Time: 238.11ms
Tile: (32, 32)	Registers: (4, 4)	Execution Time: 194.476ms
Tile: (32, 32)	Registers: (8, 8)	Execution Time: 232.613ms
Tile: (32, 32)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (32, 32)	--Skipped out of bounds--


### Results for 256 Antennas with FMA

Tile: (2, 2)	Registers: (1, 1)	Execution Time: 2753.86ms
Tile: (2, 2)	Registers: (2, 2)	Execution Time: 1310.29ms
Tile: (2, 2)	Registers: (4, 4)	Execution Time: 894.428ms
Tile: (2, 2)	Registers: (8, 8)	Execution Time: 858.604ms
Tile: (2, 2)	Registers: (16, 16)	Execution Time: 909.72ms
Tile: (2, 2)	Registers: (32, 32)	Execution Time: 1012.38ms
Tile: (3, 3)	Registers: (1, 1)	Execution Time: 1234.12ms
Tile: (3, 3)	Registers: (2, 2)	Execution Time: 573.895ms
Tile: (3, 3)	Registers: (4, 4)	Execution Time: 406.133ms
Tile: (3, 3)	Registers: (8, 8)	Execution Time: 352.917ms
Tile: (3, 3)	Registers: (16, 16)	Execution Time: 394.919ms
Tile: (3, 3)	Registers: (32, 32)	Execution Time: 316.294ms
Tile: (4, 4)	Registers: (1, 1)	Execution Time: 705.751ms
Tile: (4, 4)	Registers: (2, 2)	Execution Time: 336.645ms
Tile: (4, 4)	Registers: (4, 4)	Execution Time: 240.249ms
Tile: (4, 4)	Registers: (8, 8)	Execution Time: 234.419ms
Tile: (4, 4)	Registers: (16, 16)	Execution Time: 257.194ms
Tile: (4, 4)	Registers: (32, 32)	Execution Time: 316.244ms
Tile: (8, 8)	Registers: (1, 1)	Execution Time: 332.785ms
Tile: (8, 8)	Registers: (2, 2)	Execution Time: 173.753ms
Tile: (8, 8)	Registers: (4, 4)	Execution Time: 145.018ms
Tile: (8, 8)	Registers: (8, 8)	Execution Time: 158.662ms
Tile: (8, 8)	Registers: (16, 16)	Execution Time: 219.756ms
Tile: (8, 8)	Registers: (32, 32)	Execution Time: 306.744ms
Tile: (16, 16)	Registers: (1, 1)	Execution Time: 390.174ms
Tile: (16, 16)	Registers: (2, 2)	Execution Time: 191.233ms
Tile: (16, 16)	Registers: (4, 4)	Execution Time: 158.391ms
Tile: (16, 16)	Registers: (8, 8)	Execution Time: 183.832ms
Tile: (16, 16)	Registers: (16, 16)	Execution Time: 294.282ms
Tile: (16, 16)	Registers: (32, 32)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (1, 1)	Execution Time: 514.999ms
Tile: (32, 32)	Registers: (2, 2)	Execution Time: 239.169ms
Tile: (32, 32)	Registers: (4, 4)	Execution Time: 193.88ms
Tile: (32, 32)	Registers: (8, 8)	Execution Time: 234.17ms
Tile: (32, 32)	Registers: (16, 16)	--Skipped out of bounds--
Tile: (32, 32)	Registers: (32, 32)	--Skipped out of bounds--


An interesting highlight utilisation of the FMA, did not seem to improve the performance