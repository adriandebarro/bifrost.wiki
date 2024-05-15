**![](https://lh7-eu.googleusercontent.com/a6gXDoGW8JNyXkx-HVrsL17irK-CxylKhLI9sWXxeO9B54jIjg67_Y3b4SPz2oHT2SgYPiZYhPfn9NbqwO3QFKT-PpWsRPiKbIln1IU51FfvCispq7g1BJO-deFhzchTgQreb4hDBUMxmxw-r96RrA)**


Northern Cross is a T-Shaprd radio interferometer operating at 408MHz
Two perpendiculat branches:
1. Frist arm is precisely aligned along the East-West direction
	1. E-W branch is 564 m long and 35 m wide 
	2. Has 1536 half wavelength diploles 
	3. Transform incident radio waves to measurable voltages 
2. Second arm along the North-South direciton 
	1. Composed of 64 parallel cylindrcal-parabolic shaped antennas 


### Space Debris Program requirements 
Following applicatioins:
1. Survey mode, detect as many objects as possibnle
2. Fragmentation mode, detect as most fragments cloud objects as possible
3. Coarse tracking mode , observe a specific target, whose prediction is not accurate enough to electronically track it 
4. Fine tracking mode, observe a specific target, whose predicition is accurate enough to electronically track it 

#### Design of the Backend architecture 

Backend is made of 4 main components 
1. Digital Backend 
2. Beamforment and crrelator 
3. Online FRB system
4. BIRALES system 

##### Digital backend 
TPM 1.6-based figibanl system with TPM handling 32 receivers
- Digitizes Signals 
- Downconverts signals 
- Chanelizes Dignals 
- Packetizes signals using SPEAD
- Transmists packets to the beamformer/correlator through the 40GbE fabric

1.  convertes analog signals into digital form at a rate of 350 MSPS
	- Meaning that the anaolg signal is sampled at a 350 Mega Sampled per seconds
2. Downconverts to a band of 21875 MHz, only 16 MHZ of the band are required 
3. Divides the 16MHz band into 4096 frequency channels, each of which is 5.341 kHz 
	1. use of PFB([[PFB vs FFT]]) algorithm that takes care of the channeling
	2. Potential use of an oversampling PFB
4. Channels are transmissted in groups, group size is dictated by the packet format (SPEAD is used for that)
	1. Different destination IPs for channel groups to allow for parallelization of beamforming and correlation across frequency channels 
	2. Potential use of m,ultiple servers for bot beamforming and correlation operatios 
	3. SPEAD (Singhle packed event driven architecture) protocol (https://github.com/ska-sa/PySPEAD)
5. Output format is 16+16 bits complex 
	1. Transietn buffer cna be implemented on the TPM (1 tpm per 32 antennas)
	2. A trigger will freeze the buffer and downloaded to server for offline processing 

#### Beamformer and correlator

1. Beamforming
	1. Combines all the input from all the 
2. Correlator
	1. Correlation is a fundamnetal concept in interferometry, where signals from miltiple antennas are combiend to simiulate a single, larger virtual antenna. This enables the sutdy of astronomical objects with higher resolution that what a single antenna could achieve
	2. The correlator could appoly time delays to one of the signals in each baseline to ocmpensate for the physical seperatio nbetween antennas., Delayed signals are then multiplied and summed to compute the cross-correlation 
3. Combined beamformer and correlator 

1. **Beamformer:**
    
    - Assumed number of beams: 352 beams (To Be Confirmed, TBC).
    - Assumed minimum integration time: 0.1s (TBC).
    - Input data rate: 360 Gb/s.
    - Compute: 32 TFLOPS.
    - Output data rate: 360 Gb/s.
2. **Correlator:**
    
    - Operational modes: Continuous correlation (for BIRALES) and full-band correlation (for calibration).
    - Input data rate: 360 Gb/s.
    - Compute: 4 TFLOPS for calibration mode.
    - Output data rate: 120 Gb/s for calibration mode, 12 Gb/s for continuous correlation.
3. **Combined Beamformer and Correlator:**
    
    - Input data rate: 360 Gb/s.
    - Compute: 38 TFLOPS (32 beamformer + 4 correlator).
    - Output data rate: 360 Gb/s (beamformer).

### Scaling and Hardware Requirements:

1. **Scaling by Compute:**
    
    - GTX L40 (or 6000 Ada) GPU with a peak theoretical performance of 90 TFLOPs.
    - One GPU can handle the beamformer, but data transfer limitations make it necessary to use 3 GPUs.
2. **Scaling by Data Movement:**
    
    - PCIe4 x16 has a maximum data rate of 32 GB/s (256 Gb/s duplex).
    - Minimum 3 GPUs required to utilize PCIe data rate effectively.
3. **Scaling by Memory:**
    
    - GTX L40 has 48 GB of RAM, and 3 to 4 GPUs are required based on memory usage assumptions.
4. **Server Options:**
    
    - Smaller servers with 1 or 2 GPUs may be more cost-effective and manageable than larger servers.
    - Suggested options: Dual-CPU servers with 2x dual-100Gb interfaces or single-CPU servers with 1 dual-100Gb interface.
5. **Processing Resources:**
    
    - Suggested "rule": 1 hardware thread per 10 Gb/s.
    - Options: Dual-CPU servers (2 servers with 2x dual-100Gb interfaces each) or single-CPU servers (4 servers with 1 dual-100Gb interface each).
6. **Data Transfer Protocol:**
    
    - SPEADv2 can be used to transfer data to the BIRALES and/or FRB instruments.

###### Notes:

- Consideration of hardware and processing resources is crucial to meet the demanding data rates and computational requirements.
- The use of smaller servers is favored for cost-effectiveness, manageability, and potential mitigation of bandwidth loss in case of server failure.
- A balance between compute power, data movement, and memory is essential for efficient system design.

The provided details offer a comprehensive perspective on the required resources and considerations for implementing the beamformer/correlator system. Further optimization and fine-tuning may be required during the implementation phase.



