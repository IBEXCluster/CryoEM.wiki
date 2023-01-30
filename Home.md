# Relion software:

To reduce the complexity, the following latest or stable versions are maintained as a production software. Further, the upcoming new Relion version will be tested & added to Ibex software stack and the previous (and old) versions will be deprecated based on the recommendation from the CryoEM user group.
 
## 1. RELION version: 4.0.0

Please use `module load relion/4.0.0/openmpi4.0.3_cuda11.2.2` <br/>

This Relion version 4.0.0 includes (a) Open MPI v4.0.3 and (b) Cuda 11.2.2. 
The user many not require to add additional software stack. 

Example: 

`$ module load relion/4.0.0/openmpi4.0.3_cuda11.2.2`
<poem>
Loading module for CUDA 11.2.2
CUDA 11.2.2 is now loaded
Loading module for CUDA 11.2.2
CUDA 11.2.2 is now loaded
UCX 1.9.0 is now loaded
Open MPI 4.0.3 is now loaded
Loading module relion 4.0.0 
relion 4.0.0 module now loaded
</poem>

`$ module list 
Currently Loaded Modulefiles:
  1) cuda/11.2.2(default)                   3) openmpi/4.0.3-cuda11.2.2(default)
  2) ucx/1.9.0/cuda11.2.2(default)          4) relion/4.0.0/openmpi4.0.3_cuda11.2.2`

`$ relion --version 
RELION version: 4.0.0-commit-138b9c 
Precision: BASE=double`