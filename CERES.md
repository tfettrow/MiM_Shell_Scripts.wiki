
# CERES Extraction
1) Rename T1.nii to <subject_id>.nii.gz and place in MiM_Data\Ceres_Raw_T1 <br/>
2) Upload <subject_id>.nii.gz to https://www.volbrain.upv.es/members.php Ceres Extraction tool <br/>
3) Download native_1025.nii*.zip and place in MiM_Data\Ceres_Output_Native <br/>
4) Setup batch_ceres.batch similar to the batch scripts described in 'Getting Started'. However instead of assigning a full Subject_dir, just provide the subject id to the processing script (i.e. this_subject=${subject_array[$SLURM_ARRAY_TASK_ID]} ).<br/>
5) Run ./ceres_processing/ceres_processing.sh $Matlab_dir $Template_dir $this_subject <step1> <step2> <etc>: <br/>
      * ceres_unzip <br/>
      * coreg_func_to_ceresT1 <br/>
           * CANNOT run this step till at least have run unwarp realign for restingstate (or task based if doing that as well) <br/>
      * ceres_cb_mask_ants_norm <br/>
      * ceres_smooth_ants_norm <br/>
6) Check Normalization (i.e. run step: check_ceres_ants within ceres_processing.sh)
