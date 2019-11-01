README for the Crunch Analysis Software

# General Workflow
Data is stored in files, either .ima and .xlsx for Raw data and .nii, .img, .txt or .mat for Processed data. Each script loads data from previous processing steps and saves output in new files. There is a certain order in which scripts should be called.

## Cloning Repositories for your use
* Suggest downloading sourcetree or Github Desktop to help manage your local repositories [here](https://www.sourcetreeapp.com/)
* Clone this repository [Crunch_Shell_Scripts](https://github.com/tfettrow/Crunch_Shell_Scripts), [Crunch_Matlab](https://github.com/tfettrow/Crunch_Matlab), and [MR_Templates](https://github.com/tfettrow/MR_Templates) by following one of these [methods](https://confluence.atlassian.com/bitbucket/clone-a-repository-223217891.html)
* Easiest solution I have found so far is to clone these repositories to your personal folder in the shared drive

# Create File Settings Document
* Copy and edit (with respect to your data files) the the text below into a .txt file, named files_settings.txt, and place in subject level folder
* The `#` is treated as a comment, so any line that contains `#` will not be read
* This file will be read for every function called throughout the processing steps 

`# Raw_Data_Folder_Name,Processed_Data_Folder_Name,Processed_Data_File_Name`

`# some things to be careful of:`

`# 1) no spaces after commas`

`# 2) If there are multiple functional runs and fieldmaps, order the fieldmaps so that they correspond to the appropriate functional run`

`# 3) Place a # in the row that you would like to exclude from processing`
`#################################################################################`
`T1_MPRAGE_SAG_ISO_8MM_0006,02_T1,T1,t1`

`FMRI-DISTMAP_AP_0013,03_Fieldmaps/Fieldmap_imagery,DistMap_AP,fmri_fieldmap`

`FMRI-DISTMAP_PA_0011,03_Fieldmaps/Fieldmap_imagery,DistMap_PA,fmri_fieldmap`

`FMRI-DISTMAP_AP_0021,03_Fieldmaps/Fieldmap_nback,DistMap_AP,fmri_fieldmap`

`FMRI-DISTMAP_PA_0019,03_Fieldmaps/Fieldmap_nback,DistMap_PA,fmri_fieldmap`

`EP2D_DIFF_5B0_DISTMAP_AP_0035,03_Fieldmaps/Fieldmap_dti,DistMap_AP,dti_fieldmap`

`EP2D_DIFF_5B0_DISTMAP_PA_0036,03_Fieldmaps/Fieldmap_dti,DistMap_PA,dti_fieldmap`

`RESTSTATE-FMRI_8MIN_0009,04_rsfMRI,RestingState,restingstate`

`FMRI01_RUN1_0015,05_MotorImagery,fMRI_Run1,functional_run`

`FMRI01_RUN2_0017,05_MotorImagery,fMRI_Run2,functional_run`

`FMRI02_RUN1_0023,06_Nback,fMRI_Run1,functional_run`

`FMRI02_RUN2_0025,06_Nback,fMRI_Run2,functional_run`

`FMRI02_RUN3_0027,06_Nback,fMRI_Run3,functional_run`

`FMRI02_RUN4_0029,06_Nback,fMRI_Run4,functional_run`

`#ASL_2D_TRA_FULLBRAIN_0031,07_ASL,ASL_Run1,asl`

`EP2D_DIFF_5B0_DTI_64DIR_0037,08_DWI,DWI,dwi `

# Unpack Raw Data
1) In file_organize.sh change the variable "subjects" to include the name/s of the subject/s you would like to process
2) Run file_organize.sh from terminal command line
3) Visually check that the appropriate folder structures were created and files were moved and named appropriately.
If you run file_organize.sh on Subject001 the new folder structure would resemble the folder structure shown below.
* CRUNCH
  * Subject001
    * Figures
    * Processed
      * MRI_files
        * 01_Localizer
        * 02_T1
        * 03_Fieldmaps
        * 04_rsfMRI
        * 05_MotorImagery
        * 06_Nback
        * 07_ASL
        * 08_DWI
        * 09_Perfusion
      * Nback_files
    * Raw
      * MRI_files
      * Nback_files
        * nback_results.xlsx

## File/folder naming convention
The code expects a certain file and folder structure and may fail if that is not met. 




# FMRI Processing Steps ####

## Preprocess fmri
1) In the preprocess_fmri.sh change the "subjects" variable to the name of the subject/s you would like to process
2) In the preprocess_fmri.sh change the "preprocessing_steps" to the preprocessing step you would like to complete in the following order:
      * slicetime_fmri
      * merge_distmap
      * create_fieldmap_fmri
      * create_vdm_fmri
      * coregister_fmri_to_MeanFM
      * realign_unwarp_fmri	
      * art_fmri 
           * DO NOT RUN FURTHER STEP UNTIL YOU CHECK ART OUTPUT!!
           *  decide whether to include outliers as covariates or "chop" the run
           * run remove_outlier_volumes      
      * if chopping, populate the outlier_removal_settings.txt accordingly
      * coregister_t1_to_MeanFM
      * segment_t1
      * spm_norm_fmri
      * spm_norm_t1
      * level_one_stats
######################################
      * skull_strip_t1_4_ants
      * n4_bias_correction
      * ants_registration_Func_2_T1
      * ants_apply_transform_Func_2_T1
      * ants_apply_transform_Func_2_MNI
      * smooth_fmri_ants
      * level_one_stats_ants
3) Run preprocess_fmri.sh from terminal command line
4) Repeat steps 2-3 until completed all preprocessing steps (you can run all steps at once or run one step at a time)


`#################################################################################`

`# Processed_Data_Folder_Name,run number (actual number),desired start volume (actual number), desired final volume (actual number)`

`# some things to be careful of:`

`# 1) no spaces after commas`

`# 2) place NA in the volume section if unchanged from original`

`#################################################################################`

`05_MotorImagery,1,10,NA`


## Check Results
1) Open spm in Matlab by typing the following syntax into Matlab command line "spm fmri"
2) Click "Results" and navigate to the SPM.mat Results file of interest
3) Visually explore the analyzed contrasts
4) ...

# Analyze Nback Data
1) See [this_repo](https://github.com/tfettrow/analyze_nback_subject) for analyzing nback data


# DWI Processing Steps ####
