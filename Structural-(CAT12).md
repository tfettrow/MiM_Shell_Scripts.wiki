# Structural (Cat12) Processing Steps ####
1) Run Cat12StructuralAnalysis.m
    * Ideally able to submit a SLURM job through batch_struct.batch while modifying the arguments appropriately for Cat12StructuralAnalysis.m (either open the .m or take a look at previous batch_struct.batch versions.
    * However, SLURM submission is not possible right now because TF is having issues passing arguments from HG to Matlab... so use On Demand or run locally.
    * Example: cat12StructuralAnalysis('subjects',{'1002', '1004', '2042', '2052', '3024', '3029'}, 't1_folder','02_T1','t1_filename','T1.nii','steps_to_run_vector',[1 0 1 0 1 1 1 1 1 1], 'template_dir','/blue/rachaelseidler/tfettrow/Crunch_Code/MR_Templates')"
         * It is possible to run different steps within Cat12StructuralAnalysis, but best to run all the steps together, on all subjects. The default argument for running all steps is 'steps_to_run_vector',[1 0 1 0 1 1 1 1 1 1].
    * If doing an ROI analysis, make sure the ROIs are modified to be compatible with CAT12 file dimensions (1.5mm voxels)
    * If doing ROI analysis on surface data, convert volumes to surface (convert_nii2gii.m)
         * after running nii2gii, make a new ROI_settings.txt to feed into surface data extraction scripts 
    * For GMV values run export_gmv_rois.sh (see the top of script for argument details)
    * Run plot_CAT12_results.m for GMV scores and figs (see top of script for arguments)
        * Run plot_dti_histogram.m for number of voxels spanning intensity values (see top of script for arguments)
    * Due to cortical metrics being in gifti (as opposed to nifti) spm syntax is used to extract roi values
        * Run extract_cortical_depth.m 
        * Run extract_cortical_gyrification.m
        * Run extract_cortical_fractaldimension.m
        * Run extract_cortical_thickness.m

example of extract surface script : extract_cortical_gyrification('roi_settings_filename', 'ROI_settings_CAT12surf_wfuMasked.txt', 'subjects', {'1002','1004','1007','1009','1010', '1011','1013','1020','1022','1027','1024','2021','2015','2002','2018','2017','2012','2025','2020','2026', '2023','2022','2007','2013','2008','2033','2034','2037', '2052','2042','3004','3006','3007','3008'},'group_names',{'YA' 'hOA' 'lOA'},'group_ids',[1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 3 3 3 3],'save_figures',1, 'no_labels', 0, 'save_scores', 1)