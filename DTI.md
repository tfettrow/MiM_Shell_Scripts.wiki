
# DTI Processing Steps ####
* Assuming you started with fMRI preprocessing and already have unpacked all Raw data and saved subject info... if not see 'Getting Started' and 'FMRI' steps.

## Preprocess Resting State
1) All processing steps should be submitted as SLURM jobs through batch_dwi.batch. Edit the batch_dwi.batch similar to "Preprocess fmri" in steps 2-4 above. Except running ./dwi_processing/preprocess_dwi.sh.

2) After setting up batch_dwi.batch described above (step 1) the following steps should be run: <br/>
      * drift_correction
      * fieldmap_dti
      * eddy_correction
      * eddy_correction_noFM (this is for subjects that do not have fieldmaps)
      * eddy_quad
      * cleanup_dti
      * freewater_correction
      * copy_fa_for_tbss (this step may require some manual finaggling especially if have already run a tbss analysis. TBSS functions require a certain 
        folder structure, so copy_fa step should be run (for every subject) every new TBSS analysis.
3) Repeat steps 1-2 until completed all preprocessing steps (you can run all steps at once or run one step at a time)

## TBSS
1) Run Run_TBSS.sh (only first 3 steps are necessary for obtaining the warps that are used in the next step.. step 4 is for tbss stats)
2) Run export_dti_rois.sh 