README for the Crunch Analysis Software

# General Workflow
Data is stored in files, either .ima and .xlsx for Raw data and .nii, .img, .txt or .mat for Processed data. Each script loads data from previous processing steps and saves output in new files. There is a certain order in which scripts should be called.

## File/folder naming convention
The code expects a certain file and folder structure and may fail if that is not met. 

### Folders
When transferring the raw data to the shared drive it is important to follow the folder structure shown below. Place all of the contents of the MR session in the MRI_files folder and export the nback results to .xlsx and place in Nback_files folder.
* CRUNCH
  * Subject001
    * Raw
      * MRI_files
      * Nback_files
        * nback_results.xlsx
  * Subject002
    * Raw
      * MRI_files
      * Nback_files
        * nback_results.xlsx
   
## Cloning Repositories for your use

* I suggest downloading sourcetree to help manage your local repositories [here](https://www.sourcetreeapp.com/)
* Clone this repository [Crunch_Shell_Scripts](https://github.com/tfettrow/Crunch_Shell_Scripts), [Crunch_Matlab](https://github.com/tfettrow/Crunch_Matlab), and [MR_Templates](https://github.com/tfettrow/MR_Templates) by following one of these [methods](https://confluence.atlassian.com/bitbucket/clone-a-repository-223217891.html)
* Easiest solution I have found so far is to clone these repositories to your personal folder in the shared drive

# FMRI Processing Steps ####

## Unpack Raw Data
1) In file_organize.sh change the variable "subjects" to include the name/s of the subject/s you would like to process
2) Run file_organize.sh from terminal command line
3) Visually check that the appropriate folder structures were created and files were moved and named appropriately.
If you rand file_organize.sh on Subject001 the new folder structure would resemble the folder structure shown below.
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


## Create fieldmaps 
1) In fsl_fieldmap_correction.sh change the variable "subjects" to include the name/s of the subject/s you would like to process
2) Run fsl_fieldmap_correction.sh from terminal command line


## Preprocess fmri (realign creates two types of files "realigned and unwarpedRealigned"(vdm corrected) and the following steps continue to process both sets of files)
1) In the preprocess_fmri.sh change the "subjects" variable to the name of the subject/s you would like to process
2) In the preprocess_fmri.sh change the "preprocessing_steps" to the preprocessing step you would like to complete in the following order:
* create_vdm
* realign_fmri	
* slicetime_fmri
* coregister_fmri
* segment_fmri
* $$$still working on normalization
* $$$still working on smooth
3) Run preprocess_fmri.sh from terminal command line
4) Repeat steps 2-3 until completed all preprocessing steps (you can run all steps at once or run one step at a time)

## Run ANTs or SPM Normalization
1) $$$still working on this

## Run ART
1) $$$still working on this

## Run 1st Level Analysis
1) $$$still working on this

## Check Results
1) Open spm in Matlab by typing the following syntax into Matlab command line "spm fmri"
2) Click "Results" and navigate to the SPM.mat Results file of interest
3) Visually explore the analyzed contrasts

# Analyze Nback Data
1) See [this_repo](https://github.com/tfettrow/analyze_nback_subject) for analyzing nback data
