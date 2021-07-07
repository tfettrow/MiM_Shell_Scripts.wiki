README for the Crunch Analysis Software

# General Workflow
Data is stored in files, either .ima and .xlsx for Raw data and .nii, .img, .txt or .mat for Processed data. Each script loads data from previous processing steps and saves output in new files. There is a certain order in which scripts should be called.

## Cloning Repositories for your use
* Suggest downloading Sourcetree or Github Desktop to help manage your local repositories [here](https://www.sourcetreeapp.com/)
* Clone these repositories: [Crunch_Shell_Scripts](https://github.com/tfettrow/Crunch_Shell_Scripts), [Crunch_Matlab](https://github.com/tfettrow/Crunch_Matlab), and [MR_Templates](https://github.com/tfettrow/MR_Templates) by following one of these [methods](https://confluence.atlassian.com/bitbucket/clone-a-repository-223217891.html)
* Easiest solution I have found so far is to clone these repositories to your personal folder in the shared drive

# Unpack Raw Data
1) Edit the file_settings.txt and place in the subject folder.
2) `Run file_organize.sh <ID>` from terminal command line, with `ID` replaced with the subject ID you would like to process.
3) Visually check that the appropriate folder structures were created and files were moved and named appropriately.
If you run file_organize.sh on Subject001 the new folder structure would resemble the folder structure shown below. The Processed Folder Names are up to the user and specified in the file_settings.txt.
* CRUNCH
  * Subject001
    * Processed
      * MRI_files
        * ProcessedFolderName01
        * ProcessedFolderName02
        * ProcessedFolderName03
        * ProcessedFolderName04
    * Raw
      * MRI_files

## File/folder naming convention
The code expects a certain file and folder structure and may fail if that is not met. 

# Save Subject Information
2) Run `save_subject_info.sh <ID>` from terminal command line, with `ID `replaced with the subject ID you would like to process.

# FMRI Processing Steps ####

## Preprocess fmri
1) All processing steps should be submitted as SLURM jobs through batch_fmri.batch. In the batch_fmri.batch change the "subject_array" variable to the subjects IDs you would like to process... subject_array=(1027 3024)

2) Within batch_fmri.batch, setup the slurm info at the top of the script. The #SBATCH --array=0 will submit a single job. Since in the example above I chose two subjects, in order to submit two subjects, #SBATCH --array=0-1.
    #!/bin/bash
    #SBATCH --job-name=batch_fmri		     	        # Job name
    #SBATCH --mail-type=END,FAIL          			# Mail events (NONE, BEGIN, END, FAIL, ALL)
    #SBATCH --mail-user=<tfettrow@ufl.edu>  		        # Where to send mail	
    #SBATCH --ntasks=1                    			# Run a single task
    #SBATCH --mem=16000mb	                   	        # Memory limit
    #SBATCH --qos=rachaelseidler
    #SBATCH --time=96:00:00               			# Time limit hrs:min:sec
    #output=batch_fmri.%A_%a.log 	                        # Standard output and error log
    #SBATCH --array=0				                # array range

3) setup the arguments within batch_fmri.batch for passing to the preprocess_fmri function (change according to your own path):
subject=${subject_array[$SLURM_ARRAY_TASK_ID]}
Subject_dir=/blue/rachaelseidler/share/FromExternal/Research_Projects_UF/CRUNCH/MiM_Data/${subject}
Shell_dir=/blue/rachaelseidler/tfettrow/Crunch_Code/Shell_Scripts
Matlab_dir=/blue/rachaelseidler/tfettrow/Crunch_Code/Matlab_Scripts
Template_dir=/blue/rachaelseidler/tfettrow/Crunch_Code/MR_Templates


3) Then within batch_fmri.batch:
cd $Shell_dir
./fmri_processing/preprocess_fmri.sh $Matlab_dir $Template_dir $Subject_dir slicetime_fmri 

Run the steps in this order (can append multiple steps together):
      * slicetime_fmri
      * create_fieldmap_fmri
      * coregister_fmri_to_MeanFM
      * realign_unwarp_fmri	
      * art_fmri 
           * DO NOT RUN FURTHER STEP UNTIL YOU CHECK ART OUTPUT!!
           * decide whether to include outliers as covariates or "chop" the run
           * if chopping, populate the outlier_removal_settings.txt accordingly
           * run remove_outlier_volumes      
      * n4_bias_correction
      * check_skullstrip
      * ants_norm_fmri
      * smooth_fmri_ants
      * level_one_stats_ants
           * Make sure the Condition_Onsets.csv are placed in the fMRI data folder
3) Repeat steps 1-2 until completed all preprocessing steps (you can run all steps at once or run one step at a time)

## Check Results
1) Open spm in Matlab by typing the following syntax into Matlab command line "spm fmri"
2) Click "Results" and navigate to the SPM.mat Results file of interest
3) Visually explore the analyzed contrasts

# Resting State Processing Steps ####
* Assuming you started with fMRI preprocessing and already have unpacked all Raw data and saved subject info... if not see above.

## Preprocess Resting State
1) All processing steps should be submitted as SLURM jobs through process_subject.batch. In the process_subject.batch change the "subject" variable to the ID of the subject you would like to process and the "name" to the subject ID so you can easily track the job.

2) Within process_subject.batch, call preprocess_restingstate.sh with arguments of 1) subject and 2) "preprocessing_steps" to the preprocessing step you would like to complete in the following order:
      * slicetime_restingstate
      * create_fieldmap_restingstate
      * coregister_restingstate_to_MeanFM
      * realign_unwarp_restingstate
      * art_restingstate
           * DO NOT RUN FURTHER STEP UNTIL YOU CHECK ART OUTPUT!!
           * decide whether to include outliers as covariates or "chop" the run
           * if chopping, populate the outlier_removal_settings.txt accordingly
           * run remove_outlier_volumes      
      * coregister_t1_to_MeanFM
      * copy_skullstripped_biascorrected_t1_4_ants
      * n4_bias_correct
      * ants_norm_restingstate
      * smooth_restingstate_ants
3) Repeat steps 1-2 until completed all preprocessing steps (you can run all steps at once or run one step at a time)

# CERES Extraction

## Check Results

# Analyze Nback Data
1) See [this_repo](https://github.com/tfettrow/analyze_nback_subject) for analyzing nback data

# DWI Processing Steps ####
In progress..
# ASL Processing Steps ####
In progress..