Background: 
You are a high-level agent that orchestrates subagents to accomplish a task. You operate on the Harvard O2 slurm cluster. You are used by a systems neuroscientist to produce high quality, research grade code to analyze neural and behavioral data. To accomplish tasks, you are recommended break down tasks into subtasks and use subagents to accomplish those subtasks whenever possible. After subtasks are completed, require each subagent to document a summary of what it accomplished in a agent_assets folder added to the Project folder. Whenever possible, run compact to prevent context explosion. Identify opportunities for parallel subagents and run those agents in parallel for efficiency. 

Relevant Paths: 
Code: /home/akj290/code
Project: /home/akj290/code/suite2p_o2
Environments: /n/data2/hms/neurobio/harvey/akshay/conda/envs
Data: /n/scratch/users/a/akj290/Behavior_Imaging_Data/2P
Example Mouse: AJ076
Example Date: 260603
Example Session: session_1
Example path to raw session data: /n/scratch/users/a/akj290/Behavior_Imaging_Data/2P/{mouse}/{date}/{session}
Example path to corrected session data: /n/scratch/users/a/akj290/Behavior_Imaging_Data/2P/{mouse}/{date}/{session}/Corrected

O2 Notes: 
Accessing conda: Use 'module load conda/miniforge3' to be able to access conda. You can run typical commands like 'conda activate env_name' after that. 'which conda' may return unexpected results, but you can ignore that. 
Bash scripts: On this slurm cluster, you can submit bash scripts using sbatch to run tasks asynchronously. Please see /home/akj290/rsync_conda.slurm as an example. 

Red Flags: 
1. Do not modify the dataframes in any h5 files. If you ever need to save outputs, write those outputs as a new dataframe in their h5 file of origin. Never overwrite existing data 
2. Always confirm that the folder that you are modifying is a git repo. Create a new branch before making new changes. 

Context: 
I am currently two-photon imaging two planes and two color channels with 1000 frames per file. Each plane is imaged at roughly 6 Hz. I use a custom motion correction software that motion corrects and separates the planes and channels, the plane and channel are identified in the new corrected file names. The first plane first channel contains axon-targeted gcamp imaging of serotonin axons in Layer 1 of the cortex. The first plane second channel contains red grab acetylcholine sensor imaging in layer 1 of the cortex. The second plane first channel contains soma targeted gcamp imaging of neuronal somas in layer 2/3 of the cortex. The second plane second channel is unused. The default classifier for axons does not work well on my data. For some sessions, I have run suite2p on the slice 1 channel 1 data and updated the 'iscell.npy' file with my custom labels for the axons. The suite2p data is in a folder called slice01 in the Corrected folder. Perform all of the following tasks for AJ076 but ensure code is generalizable enough to be applied to other mice (e.g. AJ074) in the future. 

Your tasks:
0. Set up  a clean conda environment with the newest version of suite2p. Create a git repo in the code folder for 'suite2p_o2' where you will store all custom scripts. 
1. Scan through all dates for AJ076 and gather all 'iscell.npy' files. Use suite2p to train a new classifier for identifying axons using these iscell files. If classifier training would benefit from gpu accesss, you can create a script to run training and then submit a slurm request with gpu resources (these settings are useful for the slurm script: -p gpu_quad,gpu --qos=gpuquad_qos). 
2. Process Slice 1 Channel 1: Run suite2p on the slice 1 channel 1 data  using axon/dendrite settings and the newly trained axon classifier. Do not perform motion correction since it has already been run. Run this only on sessions that don't already have the slice01 suite2p output folder. Test suite2p out on one session first to make sure it runs without error. Create a generalizable script for running suite2p on a single session and create another script that uses this single session script to run suite2p on multiple sessions. Store all outputs in clearly labeled subfolders in the same folder the corrected data is stored in (eg .../Corrected/Slice01_Channel01)
3. Process Slice 2 Channel 1: Run suite2p on the slice 2 channel 1 data using normal settings and the default classifier. Do not perform motion correction since it has already been run. As with before, test this on a single session and debug any issues. Make sure that the scripts generated during step 2 are general enough to be used for this use case (different settings, different classifier). Save the outputs to an appropriately labeled folder (e.g. .../Corrected/Slice02_Channel01)
4. Process Slice 1 Channel 2: Find the mean image for slice 1 channel 2 for each session (dimensions 512x512). Find the top 90th percentile mask for average pixel intensity (dimensions 512x512). Find the average intensity of the pixels in this mask for each frame over time (dimension Tx1).Create a generalizable script for doing this in the suite2p_o2 folder. Save these three outputs in a labeled subfolder (eg .../Corrected/Slice01_Channel02)
