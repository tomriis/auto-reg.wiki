## Objective
To automatically locate what region of the brain an implanted electrode is in, a common method is to coregister a postoperative CT scan to a preoperative MRI, localize the electrodes from the CT image in the brain, and then warp the brain to a standard atlas to label the areas in which the electrodes are located. Our goal is to compare and assess the accuracy of various methods that perform this task.

## Background
This repository focuses on the accuracy of registering a postoperative CT to a preoperative MRI. Various software platforms, including the ones in our study, have been thoroughly evaluated in MRI only registration. Most notably Klein. et al. Neuroimage (2009) evaluates 14 registration algorithms and provides robust metrics for judging the accuracy of each registration. For CT to MRI registration, metrics for assessing accuracy of coregistration is more difficult however methods found in other group's work is organized in the Table 1.

#### Table 1: Methods for measuring accuracy of CT to MRI Fusion
![Registration Methods Table](https://github.com/tomriis/auto-reg/blob/master/figures/comparisonwide.png)

 
## Methods

We ended up comparing ANTs (SyN), FSL's FLIRT, Slicers's BSpline, and SPM's linear coregistration. The dataset included seven patients, six of which had been implanted with SEEGs and one implanted with a 8x8 Grid electrode. All data and analysis results are located at _D:\Tom\auto_reg_analysis_.

### Running the software
#### Basics
The software automates calling each registration software and organizes their respective parameters. Specifically ants, fsl, and spm all have epinonymous folders containing the files *_functions.sh and *_params.yml. Each software's functions in the functions.sh file are called with the parameters in the param.yml file through **platforms.py**. 

**auto_reg.py** contains the main classes of the software. The code in this file handles iterating through all coregistrations, saving the transforms, applying transforms to electrode points, and applying metrics to the resultant data.  

#### Directory Structure
The software depends on setting up each patients CT and MRI image in a directory structure of this form: 

    ├───PATIENT201804
    │   │
    │   ├───acpc
    │   │       T1.nii
    │   ├───CT
    │   │       CT.nii

With the CT file renamed to CT.nii and the MRI file renamed to T1.nii. All other files will be generated.

### Metrics 

We applied two separate methods to measure the accuracy of CT/MRI coregistration. Our first metric measured the pairwise variability in electrode placement between the four registration software's. For our second metric, we calculated the Sorensen-Dice coefficent between masks of MRI skull and registered CT skull.

#### Pairwise Difference

#### Table 2: Pairwise difference

<img src="https://github.com/tomriis/auto-reg/blob/master/figures/Table1diff.png" width=600 />

#### Table 3: Pairwise distance

<img src="https://github.com/tomriis/auto-reg/blob/master/figures/Table2dist.png" width=600 />

#### Sorensen-Dice
![Sorensen-Dice](https://github.com/tomriis/auto-reg/blob/master/figures/SorensenDiceBoxplot.png)
#### Improvements

The Sorensen-Dice method could be improved by creating a better MRI skull mask. 


 
