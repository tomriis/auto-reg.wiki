## Objective
To automatically locate what region of the brain an implanted electrode is in, a common method is to coregister a postoperative CT scan to a preoperative MRI, localize the electrodes in the brain from the CT image, and then nonlinearly transform the brain to a standard atlas in order to label the areas in which the electrodes are located. Our goal is to compare and assess the accuracy of various methods that perform this task.

## Background
This repository focuses on the accuracy of registering a postoperative CT to a preoperative MRI. Various software platforms, including the ones in our study, have been thoroughly evaluated in MRI only registration. Most notably Klein. et al. Neuroimage (2009) evaluates 14 registration algorithms and provides robust metrics for judging the accuracy of each registration. For CT to MRI registration, finding metrics for assessing accuracy appears to be more difficult and less straightforward. Current methods used in other group's work are organized in Table 1.

#### Table 1: Methods for measuring accuracy of CT to MRI Fusion
![Registration Methods Table](https://github.com/tomriis/auto-reg/blob/master/figures/comparisonwide.png)

 
## Methods

Currently we are comparing the registration algorithms ANTs (SyN), FSL's FLIRT, Slicers's BSpline, and SPM's linear coregistration. The dataset included seven patients, six of which had been implanted with SEEGs and one implanted with an 8x8 Grid electrode. All data and analysis results are located at _D:\Tom\auto_reg_analysis_.

### Running the software
#### Basics
The software automates calling each registration software and organizes their respective parameters. Specifically ants, fsl, and spm all have eponymous folders containing the files *_functions.sh and *_params.yml. Each software's functions in the functions.sh file are called with the parameters in the param.yml file through **platforms.py**. 

**auto_reg.py** contains the main classes of the software. The code in this file handles iterating through all coregistrations, saving the transforms, applying transforms to electrode points, and applying metrics to the resultant data.  

#### Directory Structure
The software depends on setting up each patient's CT and MRI image in a directory structure of this form: 

    ├───PATIENT201804
    │   │
    │   ├───acpc
    │   │       T1.nii
    │   ├───CT
    │   │       CT.nii

With the CT nifti file renamed to CT.nii and the MRI nifti file renamed to T1.nii. All other folders will be generated through the software.

### Metrics 

We applied two separate methods to measure the accuracy of CT/MRI coregistration. Our first metric measured the pairwise variability in electrode placement between the four registration softwares. For our second metric, we calculated the Sorensen-Dice coefficient between binary masks of MRI skull and registered CT skull.

#### Pairwise Difference
To calculate pairwise difference we run all coregistrations, save the resulting transforms, apply those transforms to csv files of electrode coordinates, then finally run `metric_pairwise_difference` on the transformed electrode files. The step by step instructions are as follows.
1. Define a list of the paths to each subject i.e.

       subjects = ["Users/tomriis/subjects/"+subj_name for subj_name in ["CS201801","CS201802", ..., "CS201808"]]

2. Create an instance of Registration for each subject and call the method `coregister`

        for subject in subjects:
            r_subject = Registration(subject)
            r_subject.coregister()
   
   All the transforms for each software will be saved in the corresponding _coreg_ folder i.e. ants warps will be saved in the _coreg_ants_ folder.

3. Create the electrode coordinate files for each unregistered CT. These are csv or text files containing the coordinates of all electrodes found in the original unregistered CT. I manually labeled all electrode contacts using Slicer's fiducial marker tool. This created .fcsv files which is what the software looks for but can easily be changed. Once these are placed in the automatically generated elecs folder, run `apply_xfms2elecs`  

        for subject in subjects:
            r_subject = Registration(subject)
            r_subject.apply_xfms2elecs()

4. Lastly, compute the pairwise difference between these electrodes with the `Metrics` class.

        m_subjects = Metrics(subjects)
        pairwise_difference = m_subjects.metric_pairwise_difference()

   One .json file will be generated for each subject containing the difference between all electrodes in that subject between each software. The .json files keys are `ants_minus_bspline, flirt_minus_spm, etc.` A final .json file will be generated in the parent directory (or any chosen directory) containing all the differences in the patient .json files concatenated together. The function returns the contents of this file.

The results for the seven patients are shown below for both difference and distance between each electrode for each software platform. In total, 696 electrode contacts were labeled and compared across the seven subjects.

#### Table 2: Pairwise difference in electrode locations (mm). Columns minus rows.

<img src="https://github.com/tomriis/auto-reg/blob/master/figures/Table1diff.png" width=600 />

#### Table 3: Pairwise distance in electrode locations (mm). Columns minus rows.

<img src="https://github.com/tomriis/auto-reg/blob/master/figures/Table2dist.png" width=600 />




#### Sorensen-Dice
Sorensen-Dice metric counts the number of intersecting points between a mask of the MRI skull and registered CT skull. We first create a mask on the unregistered CT by applying a thresholding function that selects only those pixels with intensities corresponding to the skull. Then we apply the saved coregistrations for each software to the CT skull mask. Lastly, we use the built in Matlab function `dice` to calculate the overlapping pixels in the two images.

1. Create the mask of the unregistered CT. The software contains the python function `threshold_image` in **utils.py** to do this.

2. Apply the saved coregistrations to each unregistered CT. Steps 1. and 2. are contained in the `Metrics` class function `metric_dice_sorensen`.

        m_subjects = Metrics(subjects)
        m_subjects.metric_dice_sorensen(threshold = [500,1500])

**Note** there is no way to apply the saved SPM transform to the CT volume and currently applying the BSpline transform is not supported in the software. For the former, you must apply `threshold_image` directly to the spm registered CT image. For BSpline, applying the saved BSpline transform to the thresholded CT can be done through the Slicer GUI.

3. Apply the MATLAB function `RunDiceSorensen` to the subjects' registered CT mask and any MRI mask created and saved in the subjects `masks` directory

        coefs = RunDiceSorensen(subjects, "T1_skull_mask1.nii.gz")
        coefs_surface = RunDiceSorensen(subjects, "T1_skull_surf_skull.nii.gz")         


As noted in the example above, we created two types of MRI masks for each subject. One through Seg3D by thresholding values that corresponded to the MRI skull region. And one automatically through FSL's Brain Extraction Tool. For the latter, it is important to not that the automatically generated mask is only for the surface of the skull. The results are shown in the figure below.
        

![Sorensen-Dice](https://github.com/tomriis/auto-reg/blob/master/figures/SorensenDiceBoxplot.png)

### Future Tasks

Primarily, the Sorensen-Dice method could be improved by creating better MRI skull masks. The Seg3D mask contains a great deal of noise as bone has a low signal in MRI. In the image, the intensity of the skull closely matches that of empty space so very narrow thresholding regions must be applied. The BET skull surface mask does a great job of accurately outlining the surface of the skull but this mask is obviously limited by being two dimensional.  

Going forward, more subjects should be tested to add more significance to the results. Furthermore, adding a metric that uses a ground truth electrode localization (such as postoperative MRI or phantom electrode) could supplement the comparison between various automatic registration techniques.  


 