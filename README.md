Title: Default Mode Network brain data analysis

((Based on MRI evidence with a wide range of research, focused on following brain areas: Posterior Cingulate Cortex, medial Prefrontal Cortex, inferior Parietal areas))
by Nikolaos Papadopoulos
19/12/2026

This project shortly visualyzes and handles DMN activation maps (averaged across research, incl. FDR analyses, etc.*) using python (3.12.4 version).
-Procedure Includes: 
i) pulling the functional data and anatomical scan files, 
ii) visualizing activation given threshold and coordinates, 
iii) and plotting the distribution of positive z scores across voxels

-Libraries included :
nilearn (load imaging files)
nibabel (visualize-plot brain)
matplotlib (figure formats)

-Contents:
'Py_assignment-NP.ipynb' - Main Jupyter Notebook containing the MRI loading, visualization, and statistical analysis code
'anatomical.nii.gz' , 'dmn_uniformity-test_z_FDR_0.01.nii.gz' - anatomical and functional neuroimaging data files required to run the notebook
'Screenshot 2026-12-19 234502.png ' - screenshot confirming peer code review via a GitHub pull request

*more info on neurosynth: https://neurosynth.org/analyses/terms/dmn/

