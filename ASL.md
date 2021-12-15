# ASL Processing Steps ####
* Assuming you started with fMRI preprocessing and already have unpacked all Raw data and saved subject info... if not see 'Getting Started' and 'FMRI' steps.

## Preprocess ASL
1) All processing steps should be submitted as SLURM jobs through batch_asl.batch. Edit the batch_asl.batch similar to "Preprocess fmri" in steps 2-4 above. Except running ./asl_processing/preprocess_asl.sh.

2) After setting up batch_asl.batch described above (step 1) the following steps should be run: <br/>
      * realign_asl
      * fsl_anat
      * check_fsl_anat_ran
      * basil_cbf  
      * check_fsl_basil_native_ran
      * check_fsl_basil_std_ran
      * asl_norm_ants
      * 3) Repeat steps 1-2 until completed all preprocessing steps (you can run all steps at once or run one step at a time)

## Extract ROI data and plot
1) Run export_dti_rois.sh 
2) Run plot_asl_meanresults.m (for avg of whole brain)
3) Run plot_asl_results.m (for rois) 