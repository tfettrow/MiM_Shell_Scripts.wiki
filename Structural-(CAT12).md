# Structural (Cat12) Processing Steps ####
1) Run Cat12StructuralAnalysis.m
    * Submit a SLURM job through batch_struct.batch while modifying the arguments appropriately for Cat12StructuralAnalysis.m (either open the .m or take a look at previous batch_struct.batch versions.
         * It is possible to run different steps within Cat12StructuralAnalysis, but best to run all the steps together, on all subjects. The default argument for running all steps is 'steps_to_run_vector',[1 0 1 0 1 1 1 1 1 1].
    * If doing an ROI analysis, make sure the ROIs are modified to be compatible with CAT12 file dimensions (1.5mm voxels)
    * If doing ROI analysis on surface data, convert volumes to surface (convert_nii2gii.m)
         * after running nii2gii, make a new ROI_settings.txt to feed into surface data extraction scripts (extract_cortical_depth, extract_cortical_gyrification, extract_cortical_fractaldimension, extract_cortical_thickness)