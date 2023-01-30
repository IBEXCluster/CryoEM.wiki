# Relion software:

To reduce the complexity, the following latest or stable versions are maintained as a production software. Further, the upcoming new Relion version will be tested & added to Ibex software stack and the previous (and old) versions will be deprecated based on the recommendation from the CryoEM user group.
 
## 1. RELION 4.0.0

Please use `module load relion/4.0.0/openmpi4.0.3_cuda11.2.2` <br/>

This Relion version 4.0.0 includes (a) Open MPI v4.0.3 and (b) Cuda 11.2.2. 
The user many not require to add additional software stack. 

Example: <br> 
**1. Add Relion 4.0.0 version:** 

`$ module load relion/4.0.0/openmpi4.0.3_cuda11.2.2`

   &nbsp; &nbsp; &nbsp; Loading module for CUDA 11.2.2 <br> 
&nbsp; &nbsp; &nbsp; CUDA 11.2.2 is now loaded <br> 
&nbsp; &nbsp; &nbsp; Loading module for CUDA 11.2.2 <br> 
&nbsp; &nbsp; &nbsp; CUDA 11.2.2 is now loaded <br> 
&nbsp; &nbsp; &nbsp; UCX 1.9.0 is now loaded <br> 
&nbsp; &nbsp; &nbsp; Open MPI 4.0.3 is now loaded <br> 
&nbsp; &nbsp; &nbsp; Loading module relion 4.0.0 <br> 
&nbsp; &nbsp; &nbsp; relion 4.0.0 module now loaded <br> 

**2. To know the list of modules (in your current BASH environment):**

`$ module list` <br> 
&nbsp; &nbsp; &nbsp; Currently Loaded Modulefiles: <br> 
&nbsp; &nbsp; &nbsp;   1) cuda/11.2.2(default)  &nbsp; &nbsp; &nbsp;                  3) openmpi/4.0.3-cuda11.2.2(default) <br> 
 &nbsp; &nbsp; &nbsp;  2) ucx/1.9.0/cuda11.2.2(default)       &nbsp; &nbsp; &nbsp;    4) relion/4.0.0/openmpi4.0.3_cuda11.2.2`

**3. To know the Relion version:**

`$ relion --version` <br> 
  &nbsp; &nbsp; &nbsp; RELION version: 4.0.0-commit-138b9c 
 &nbsp; &nbsp; &nbsp; Precision: BASE=double`

## 2. Relion 3.1.0 

Please use `module load relion/3.1.0/cuda11.0` <br/>

This Relion version 3.1.0 includes (a) Open MPI v4.0.3, (b) Cuda 11.0 and (c) GNU compiler 6.4.0. 
The user many not require to add additional software stack. 

<br> 

# Relion workflow 

Some third-party software for (a) Particle picking (b) Ab initio model building, 3D Classification/Refinement and (c) Post processing are included in Ibex cluster.    

![](https://www.hpc.kaust.edu.sa/sites/default/files/files/public/IBEX/Ibex_101/Relion_workflow.png)

Reference: https://doi.org/10.3390/life12081267 
