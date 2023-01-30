# Relion software:

To reduce the complexity, the following latest or stable versions are maintained at Ibex cluster as a production software. Further, the upcoming new Relion version will be tested & added to the Ibex software stack and the previous (and old) versions will be deprecated based on the recommendation from the CryoEM user group.
 
## 1. RELION 4.0.0

Please use `module load relion/4.0.0/openmpi4.0.3_cuda11.2.2` <br/>

This Relion version 4.0.0 includes (a) Open MPI v4.0.3 and (b) Cuda 11.2.2. <br> 
The user many not require to add any additional dependency software. 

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

# Relion workflow and third-party software 

Some third-party software for (a) Particle picking (b) Ab initio model building, 3D Classification/Refinement and (c) Post processing are included in Ibex cluster.    

![](https://www.hpc.kaust.edu.sa/sites/default/files/files/public/IBEX/Ibex_101/Relion_workflow.png)

Reference: https://doi.org/10.3390/life12081267 

# Third-party Software

## 0. PDF viewer 
&nbsp; &nbsp; **Linux binary:**  evince <br> 
&nbsp; &nbsp; **For Relion integration variable:**  &nbsp; &nbsp;  `export RELION_PDFVIEWER_EXECUTABLE=evince` <br> 
&nbsp; &nbsp; **Example:** <br> 
&nbsp; &nbsp; `$RELION_PDFVIEWER_EXECUTABLE histogram_nrparts.eps ` <br> 
&nbsp; &nbsp; `$RELION_PDFVIEWER_EXECUTABLE myfile.pdf` <br> 
&nbsp; &nbsp; **Dependency:** none <br> 
&nbsp; &nbsp; **Cuda/GPU support:** N/A <br> 


## 1. Motioncor2
&nbsp; &nbsp; **Source code:** &nbsp; &nbsp; https://emcore.ucsf.edu/ucsf-software <br> 
&nbsp; &nbsp; **Module name:** &nbsp; &nbsp; `module load motioncor2/1.5.0` <br> 
&nbsp; &nbsp; **Dependency:** &nbsp; &nbsp; `cuda/11.2.2`  <br> &nbsp; &nbsp; (Addressed internally, user may not require to add or look for any additional software) <br> 
&nbsp; &nbsp; **For Relion integration variable:**  &nbsp; &nbsp;
 `export RELION_MOTIONCOR2_EXECUTABLE=/ibex/sw/csg/motioncor2/1.5.0/linux_binary/MotionCor2_1.5.0/MotionCor2` <br> 
&nbsp; &nbsp; **Cuda/GPU support:** Yes <br> 


## 2. Ctfind-4.1
&nbsp; &nbsp; **Source code:**  https://grigoriefflab.umassmed.edu/ctffind4 <br> 
&nbsp; &nbsp;**Module name:** `module load ctffind/4.1.14`  <br> 
&nbsp; &nbsp; **Dependency:** <br> `gnuplot`  &nbsp; &nbsp; (Addressed as a sub-module gnuplot/5.0.0 and user may not require to add or look for additional software). <br> 
&nbsp; &nbsp; **For Relion integration variable:** <br>
 &nbsp; &nbsp; export RELION_CTFFIND_EXECUTABLE=/ibex/sw/csg/ctffind/4.1.14/linux_binary/bin/ctffind <br>
&nbsp; &nbsp; **Cuda/GPU support:** Yes <br>

## 3. Gctf
&nbsp; &nbsp; **Source code:** https://www.mrc-lmb.cam.ac.uk/kzhang/ <br>
&nbsp; &nbsp; **Status:**  Deprecated (as per the developer advise)  <br>


## 4. TOPAZ
&nbsp; &nbsp; **Source code:** &nbsp; &nbsp;  https://cb.csail.mit.edu/cb/topaz/ <br>
&nbsp; &nbsp; **Module name:** &nbsp; &nbsp; `module load topaz/0.2.5` <br>
&nbsp; &nbsp; **Dependency:** none <br>
&nbsp; &nbsp; **For Relion integration variable:** &nbsp; &nbsp; `Export RELION_TOPAZ_EXECUTABLE=/ibex/sw/csg/topaz/0.2.5/el7.9_conda/miniconda3/envs/topaz/bin/topaz` <br>
&nbsp; &nbsp; **Cuda/GPU support:** Yes <br>

## 5. crYOLO 
&nbsp; &nbsp; **Source code:**  &nbsp; &nbsp; https://cryolo.readthedocs.io/en/stable/ <br>
&nbsp; &nbsp; **Module name:** &nbsp; &nbsp; module load cryolo/1.8.4 <br>
&nbsp; &nbsp; **Dependency:** &nbsp; &nbsp; cudatoolkit=10.0.130 <br> &nbsp; &nbsp; (Addressed internally with Miniconda3 environment and user may not require to add or look for any additional software). <br>
&nbsp; &nbsp; **Cuda/GPU support:** Yes <br> 


## 6. Unblur & summovie 
&nbsp; &nbsp; Source code: https://grigoriefflab.umassmed.edu/unblur_summovie <br>
<br>
<br>
&nbsp; &nbsp; **Module name:** &nbsp; &nbsp; module load unblur/1.0.2 <br>
&nbsp; &nbsp; **Dependency:**  &nbsp; &nbsp; gnuplot <br> &nbsp; &nbsp; Addressed as a sub-module gnuplot/5.0.0 and the user may not require to add any additional software or modules. <br>
&nbsp; &nbsp; **Dependency:** GNU plot <br>
&nbsp; &nbsp; **Cuda/GPU support:** Yes <br>

<br> <br> 
&nbsp; &nbsp; **Module name:** <br> &nbsp; &nbsp; `module load summovie/1.0.2` <br>
&nbsp; &nbsp; **Dependency:** None  <br>
&nbsp; &nbsp; **Cuda/GPU support:** No <br>

## 7. Resmap
&nbsp; &nbsp; **Source code:** &nbsp; &nbsp; http://resmap.sourceforge.net/ <br>
&nbsp; &nbsp; **Module name:** &nbsp; &nbsp; module load resmap/1.1.4  <br>
&nbsp; &nbsp; **Dependency:** Python, Numpy, GNU plot <br>
Added as a conda env. and no additional modules or software required.  <br>
&nbsp; &nbsp; **For Relion integration variable:**  &nbsp; &nbsp; Export RELION_RESMAP_EXECUTABLE= /ibex/sw/csg/resmap/1.1.4/linux_binary/ResMap <br>
&nbsp; &nbsp;	**Cuda/GPU support:** No <br>



## 8. cisTEM
&nbsp; &nbsp; **Source code:** &nbsp; &nbsp; https://cistem.org/  
&nbsp; &nbsp; **Module name:**  &nbsp; &nbsp; `module load cistem/1.0.0` <br>
&nbsp; &nbsp; **Dependency:** none  <br>
&nbsp; &nbsp; **Cuda/GPU support:** No <br>


## 9. CryoDRGN 
&nbsp; &nbsp; **Source code:** &nbsp; &nbsp; https://github.com/zhonge/cryodrgn <br>
&nbsp; &nbsp; **Module name:** &nbsp; &nbsp; `module load cryodrgn/1.1.2` <br>
&nbsp; &nbsp; **Dependency:**  `pytorch`, `pandas`, `jupyterlab`  <br>
&nbsp; &nbsp; Added as a conda env. and no additional modules or software required  <br>
&nbsp; &nbsp; **Cuda/GPU support:** Yes (e.g., for training the dataset)  <br>

## 10. DeepEMhancer
&nbsp; &nbsp; **Source code:**   &nbsp; &nbsp;  https://github.com/rsanchezgarc/deepEMhancer <br>
&nbsp; &nbsp; **Module name:** &nbsp; &nbsp; `module load deepemhancer/0.15` <br>
&nbsp; &nbsp; **Dependency:** &nbsp; &nbsp; `Cuda 11.8`, `tensorflow-gpu 2.10` <br>
&nbsp; &nbsp; Added as a conda env. for cuda and TensorFlow and no additional modules are required <br>
&nbsp; &nbsp; **Cuda/GPU support:** Yes (e.g., for deepLearning and multi-GPUs) <br>

