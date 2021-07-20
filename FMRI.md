
# FMRI Processing Steps ####

## Preprocess fmri
1) All processing steps should be submitted as SLURM jobs through batch_fmri.batch. In the batch_fmri.batch change the "subject_array" variable to the subjects IDs you would like to process... subject_array=(1027 3024)

2) Within batch_fmri.batch, setup the slurm info at the top of the script similar to what is described on 'Getting Started' page.

3) setup the arguments within batch_fmri.batch for passing to the preprocess_fmri function (change according to your own path): <br/>
subject=${subject_array[$SLURM_ARRAY_TASK_ID]} <br/>
Subject_dir=/blue/rachaelseidler/share/FromExternal/Research_Projects_UF/CRUNCH/MiM_Data/${subject} <br/>
Shell_dir=/blue/rachaelseidler/tfettrow/Crunch_Code/Shell_Scripts <br/>
Matlab_dir=/blue/rachaelseidler/tfettrow/Crunch_Code/Matlab_Scripts <br/>
Template_dir=/blue/rachaelseidler/tfettrow/Crunch_Code/MR_Templates


4) Then within batch_fmri.batch: <br/>
cd $Shell_dir <br/>
./fmri_processing/preprocess_fmri.sh $Matlab_dir $Template_dir $Subject_dir slicetime_fmri 

Run the steps in this order (can append multiple steps together): <br/>
      * slicetime_fmri <br/>
      * create_fieldmap_fmri <br/>
      * coregister_fmri_to_MeanFM <br/>
      * realign_unwarp_fmri <br/>	
      * art_fmri <br/>
            * DO NOT RUN FURTHER STEP UNTIL YOU CHECK ART OUTPUT!! <br/>
            * decide whether to include outliers as covariates or "chop" the run <br/>
            * if chopping, populate the outlier_removal_settings.txt accordingly <br/>
            * run remove_outlier_volumes       <br/>
      * n4_bias_correction <br/>
      * skull_strip_t1_4_ants  <br/>
      * check_skullstrip <br/>
      * ants_norm_fmri <br/>
      * smooth_fmri_ants <br/>
      * level_one_stats_ants <br/>
           * Make sure the Condition_Onsets.csv are placed in the fMRI data folder 

5) Repeat the above steps until completed all preprocessing steps (you can run all steps at once or run one step at a time)

## Export Betas
1) Run export_fmri_rois_to_redcap.sh for each task to produce beta value .csvs for upload to redcap
2) Run identify_individual_discrete_crunch.m to obtain CRUNCH and max betas scores
3) Run average_individual_discrete_crunch.m to obtain group average CRUNCH scores

## Check Results
1) Open spm in Matlab by typing the following syntax into Matlab command line "spm fmri"
2) Click "Results" and navigate to the SPM.mat Results file of interest
3) Visually explore the analyzed contrasts