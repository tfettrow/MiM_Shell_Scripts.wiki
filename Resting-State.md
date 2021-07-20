# Resting State Processing Steps ####
* Assuming you started with fMRI preprocessing and already have unpacked all Raw data and saved subject info... if not see 'Getting Started' and 'FMRI' steps.

## Preprocess Resting State
1) All processing steps should be submitted as SLURM jobs through batch_restingstate.batch. Edit the batch_restingstate.batch similar to "Preprocess fmri" in steps 2-4 above. Except running ./rsfmri_processing/preprocess_restingstate.sh..

2) After setting up batch_restingstate.batch described above (step 1) the following steps should be run: <br/>
      * slicetime_restingstate <br/>
      * create_fieldmap_restingstate <br/>
      * realign_unwarp_restingstate <br/>
      * art_restingstate <br/>
           * DO NOT RUN FURTHER STEP UNTIL YOU CHECK ART OUTPUT!! <br/>
           * decide whether to include outliers as covariates or "chop" the run <br/>
           * if chopping, populate the outlier_removal_settings.txt accordingly <br/>
           * run remove_outlier_volumes <br/>
      * copy_skullstripped_biascorrected_t1_4_ants <br/>
      * n4_bias_correct <br/>
      * ants_norm_restingstate <br/>
      * smooth_restingstate_ants <br/>
3) Repeat steps 1-2 until completed all preprocessing steps (you can run all steps at once or run one step at a time)

## Connectivity analysis for segregation scores
1) Need cerebellum normalized for this step ([CERES](https://github.com/tfettrow/MiM_Shell_Scripts/wiki/CERES)) <br/>
2) Run conn_setup_restingstate.m
* This currently has to be run including all subjects (have not figured out how to simply add a subject to existing project) <br/>
* Also, this currently has to be run either locally or in UFRC on Demand. HG is having issues passing some arguments to Matlab <br/>
* example: conn_setup_restingstate('project_name','conn_mim_all','TR',1.5,'rs_folder', '04_rsfMRI', 'subjects',{'1002', '1004', '2042', '2052', '3024', '3029'},'group_names',{'ya','hoa','loa'},'group_ids',[1 1 2 2 3 3], 'primary_smoothed', 'smoothed_warpedToMNI_unwarpedRealigned_slicetimed_RestingState.nii', 'primary_unsmoothed', 'warpedToMNI_unwarpedRealigned_slicetimed_RestingState.nii', 'secondary_smoothed', 'smoothed_warpedToSUIT_CBmasked_coregToT1_unwarpedRealigned_slicetimed_RestingState.nii', 'secondary_unsmoothed', 'warpedToSUIT_CBmasked_coregToT1_unwarpedRealigned_slicetimed_RestingState.nii', 'roi_settings_filename', 'ROI_settings_conn_wu120_all_wb_cb.txt', 'primary_dataset','whole_brain')
3) Then run subject_segregation.m
 * subject_segregation('conn_project_name','conn_mim_wb_20210324','roi_settings_filename','ROI_settings_conn_wu120_all_wb_cb.txt','seed_names',{'left_hand','medial_prefrontal_cortex_post_cingulate','right_mouth','left_aud_cortex','right_post_ips','left_insular','dACC','visual_cortex','left_dlpfc','right_dlpfc','left_acc','right_acc'},'separate_groups',1, 'plot_figures', 1, 'save_figures', 1,'no_labels',0, 'export_figures', 0, 'correlate_outcomes', 0, 'save_scores',1)


## Identify "nodes" on external dataset
##### steps for conn wb seed->voxel network creation
1) conn network seed to voxel analysis (conn_setup_restingstate.m) <br/>
2) identify peak coordinates (identify_seed_voxel_nodes.m)  <br/>
3) combine the networks into cohesive ROI_settings file (combine_conn_node_networks.sh) <br/>
4) create spheres for the nodes in ROI_settings (convert_voxel_rois_to_spheres.sh) <br/>
5) combine the sphere ROIs for each network in ROI_settings (add_rois_network.m) <br/>
6) run displayNetworks.py in MRIcroGL <br/>
7) run add_number_of_nodes_to_jpg.m to insert the # of nodes on image <br/>
8) label the coordinates of nodes (label_coordinates.sh) 

##### steps for inclusion of cb analysis
1) cb mask the wb spmT (conn_mask_wb_for_cb_analysis.m) <br/>
2) run steps 1-4 above on cb and wb seed->voxel results <br/>
3) combine wb and cb settings files (combine_wb_and_cb_settings_files.sh) <br/>
4) label the coordinates of nodes (label_coordinates.sh) <br/>
5) call 5 (above) on the combined ROI_settings_XX_wb_cb.txt <br/>
6) run displayNetworks.py in MRIcroGL <br/>
7) run add_number_of_nodes_to_jpg.m to insert the # of nodes on image