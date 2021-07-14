README for the Crunch Analysis Software

# General Workflow
Data is stored in files, either .ima and .xlsx for Raw data and .nii, .img, .txt or .mat for Processed data. Each script loads data from previous processing steps and saves output in new files. There is a certain order in which scripts should be called.

## Cloning Repositories for your use
* Suggest downloading Sourcetree or Github Desktop to help manage your local repositories [here](https://www.sourcetreeapp.com/)
* Clone these repositories: [Crunch_Shell_Scripts](https://github.com/tfettrow/Crunch_Shell_Scripts), [Crunch_Matlab](https://github.com/tfettrow/Crunch_Matlab), and [MR_Templates](https://github.com/tfettrow/MR_Templates) by following one of these [methods](https://confluence.atlassian.com/bitbucket/clone-a-repository-223217891.html)
* Easiest solution I have found so far is to clone these repositories to your personal folder in the shared drive

# First Steps
1) Unpacking raw files, saving subject info, and skull stripping are the first steps (in that order). Use batch_start.batch to submit SLURM jobs through batch_start.batch. In the batch_start.batch change the "subject_array" variable to the subjects IDs you would like to process... subject_array=(1027 3024)

2) Within batch_start.batch, setup the slurm info at the top of the script. The #SBATCH --array=0 will submit a single job. Since in the example above I chose two subjects, in order to submit two subjects, #SBATCH --array=0-1.
  * #!/bin/bash
  * #SBATCH --job-name=batch_fmri
  * #SBATCH --mail-type=END,FAIL
  * #SBATCH --mail-user=<tfettrow@ufl.edu>
  * #SBATCH --ntasks=1
  * #SBATCH --mem=8000mb
  * #SBATCH --qos=rachaelseidler
  * #SBATCH --time=96:00:00
  * #output=batch_fmri.%A_%a.log
  * #SBATCH --array=0-1

3) setup the arguments within batch_start.batch for passing to the 3 scripts (change according to your own path): <br/>
subject=${subject_array[$SLURM_ARRAY_TASK_ID]} <br/>
Subject_dir=/blue/rachaelseidler/share/FromExternal/Research_Projects_UF/CRUNCH/MiM_Data/${subject} <br/>
Shell_dir=/blue/rachaelseidler/tfettrow/Crunch_Code/Shell_Scripts <br/>
Matlab_dir=/blue/rachaelseidler/tfettrow/Crunch_Code/Matlab_Scripts <br/>
Template_dir=/blue/rachaelseidler/tfettrow/Crunch_Code/MR_Templates

4) Then within batch_fmri.batch: <br/>
cd $Shell_dir <br/>
Run the steps in this order: <br/>
./file_organization/file_organize.sh $Subject_dir <br/>
./file_organization/save_subject_info.sh $Subject_dir $Matlab_dir <br/>
./misc/biascorrect_and_skullstrip.sh $Matlab_dir $Template_dir $Subject_dir n4_bias_correction skull_strip_t1_4_ants <br/>

### Folder Structure (Important!)
1) Before running batch_start.batch, edit the file_settings.txt and place in the subject folder.
2) After running, visually check that the appropriate folder structures were created and files were moved and named appropriately.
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

### File/folder naming convention
The code expects a certain file and folder structure and may fail if that is not met. 





# DWI Processing Steps ####
In progress..
# ASL Processing Steps ####
In progress..

# Analyze Nback Data
1) See [this_repo](https://github.com/tfettrow/analyze_nback_subject) for analyzing nback data
