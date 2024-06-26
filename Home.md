This is a wiki were I will store summaries of reports and papers I read. 

Each of the following reports contains the details of the introduced optimisations, along with any profiling 

1. Combined Correlation and Beamforming (pre xGPU Optmisations)
   1. Including Isolated correlation and beamforming along with the combined Performance Reports
2. Optimising the combined Kernel (xGPU inspired Changes, details [])

Notes:
1. [[IRA Technical Report]] (Early Summary)


### Correlation Optimisation Papers Summary:
1. [[Accelerating Radio Astronomy Cross-Correlation with Graphics Processing Units]]
	1. Technical details of this paper, [[xGPU Implementation Details]]
	2. Implementing Hardware Managed Caching Correlation []
2. [[Tensor Core Correlator]]


#### Implementation Details for xGPU
3. Implementing Optimisations, including the Less Kernel (Shuffle Based correlation matrix) [[Implementing Correlation Optimisations]]

### Reports
1. Isolated Kernels Results [[Isolated Kernels Results (Report 1)]]
2. Hardware Managed Correlation Performance [[HW-xGPU-Preliminary-Runs]]
3. Software Managed Correlation Performance [[Software Managed Correlator]]
	1. Excel Sheet can be found under *PerfResultsExcel/PreliminaryRes/correlation_sm_hm_perf.xlsx*
4. Optimising the Software Managed Correlation Code [[Optimising SM Implementation]]
	1. Excel sheet with results for 64 and 256 antennas can be found at:
		*PerfResultsExcel/PreliminaryRes/correlation_sm_hm_perf.xlsx*
	








