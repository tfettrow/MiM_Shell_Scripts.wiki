# Structural (Cat12) Processing Steps ####
1) Run Cat12StructuralAnalysis.m
    * Ideally able to submit a SLURM job through batch_struct.batch while modifying the arguments appropriately for Cat12StructuralAnalysis.m (either open the .m or take a look at previous batch_struct.batch versions.
    * However, SLURM submission is not possible right now because TF is having issues passing arguments from HG to Matlab... so use On Demand or run locally.
    * Example: cat12StructuralAnalysis('subjects',{'1002', '1004', '2042', '2052', '3024', '3029'}, 't1_folder','02_T1','t1_filename','T1.nii','steps_to_run_vector',[1 0 1 0 1 1 1 1 1 1], 'template_dir','/blue/rachaelseidler/tfettrow/Crunch_Code/MR_Templates')"
         * It is possible to run different steps within Cat12StructuralAnalysis, but best to run all the steps together, on all subjects. The default argument for running all steps is 'steps_to_run_vector',[1 0 1 0 1 1 1 1 1 1].
    * If doing an ROI analysis, make sure the ROIs are modified to be compatible with CAT12 file dimensions (1.5mm voxels)
    * If doing ROI analysis on surface data, convert volumes to surface (convert_nii2gii.m)
         * after running nii2gii, make a new ROI_settings.txt to feed into surface data extraction scripts 
    * For GMV values run export_gmv_rois.sh (see the top of script for argument details) and then plot_Cat12_
    * Run plot_CAT12_results.m for GMV scores and figs (see top of script for arguments)
    * Run extract_cortical_depth 
    * Run extract_cortical_gyrification
    * Run extract_cortical_fractaldimension
    * Run extract_cortical_thickness