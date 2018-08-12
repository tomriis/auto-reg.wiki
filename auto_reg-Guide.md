## Objective
To automatically locate what region of the brain an implanted electrode is in, a common method is to coregister a postoperative CT scan to a preoperative MRI, localize the electrodes from the CT image in the brain, and then warp the brain to a standard atlas to label the areas in which the electrodes are located. Our goal is to compare and assess the accuracy of various methods that perform this task.


This repository focuses on the accuracy of registering a postoperative CT to a preoperative MRI. Various software platforms, including the ones in our study, have been thoroughly evaluated in MRI only registration. Most notably Klein. et al. Neuroimage (2009) evaluates 14 registration algorithms and provides robust metrics for judging the accuracy of each registration. For CT to MRI registration, metrics for assessing accuracy of coregistration is more difficult however previously used methods are shown in the table below.

#### Table 1: Methods for measuring accuracy of CT to MRI Fusion
![Registration Methods Table](https://github.com/tomriis/auto-reg/blob/master/figures/comparisonwide.png)

  


