I have collected two-photon imaging data of soma neural activity and axonal neuromodulation xwhile a mouse performed a virtual reality navigation task. For each session, I have stored the aligned data from this session using anndata. The anndata structure contains the extracted neural activity as the 'x' data array, aligned axonal neuromodulation in the 'obs' variables, the aligned behavioral data as 'obs' variables, and additional metadata as well. All preprocessed sessions are in /n/data2/hms/neurobio/harvey/akshay/data/imaging/ where the folders within are organized as mouse_id/data/session_number. Within session_number, the preprocessed data is saved in a variety of folders. 

Phase 1: 
0. As a background note, you are running on Harvard's O2 Slurm cluster. This is an active interactive node. There are a few quirks. Relevant to this project, to use conda, you'll need to call 'module load conda/miniforge3' and can then use conda normally e.g. conda activate env_name. Running 'which conda' may not return what you expect, but that's okay. 
1. Read through session.py in /home/akj290/code/mouse_imaging. This file contains the object used to create the session anndata dataframe and many support functions for loading and interfacing with the preprocessed data. 
2. Read through /home/akj290/code/engagement_imaging/notebooks/AJ058/AJ058_251218_session_1.ipynb for a similar set of analyses that I have performed using a prior version of this data (before I created anndata frames). 
3. Create a notebook called 'EFE' in /home/akj290/code/engagement_imaging/notebooks_o2. The goal of this notebook is to analyze imaging sessions that I have conducted in which mice transitioned from maze E to maze F and back to maze E. This notebook should: 
    a. Scan through all mice in /n/data2/hms/neurobio/harvey/akshay/data/imaging/ and identify mice with sessions whose virmen maze id contains EFE
    b. Load the anndata file from sessions that have been identified 
    c. For each session, group the data by trial number. For each trial, compute the time duration of the trial, the y distance traveled by the mouse during that trial, the sign of the final x position of the mouse during that trial before the iti began (aka turn direction), whether at least one reward was delivered during the iti after that trial (aka whether the trial was a hit), the world identity of that trial
    d. Additionally, for each session for each trial, bin the trial into 20 bins based on y position. Keep y position, y velocity, reward, and the axon obs variables while grouping by world and whether the trial was a hit. 
    e. Use seaborn to plot the avg and sem for the axon obs along with y velocity for each group together on the same plot. 
    f. Returning to the original anndata frame for each session, create some binary event obs variables for salient events. These should be zero except when the event happens. There should be one variable for each event type. 
        i. Iti onset 
        ii. Iti offset
        iii. Reward delivery 
        iv. Run starts (when the y position crosses a threshold at the beginning of a trial)
        v. When the mouse reaches 200 for the y position (this is the delay onset in maze F)
    g. Group all data by world and then find the psth for y position, y velocity, reward, and the axon obs variables for each different event variable. You should find the window of each variable for 30 indices before and after each event occurrence. 
    h. Use seaborn to plot the average and sem of each psth by world. 


Phase 2: 
Since Phase 1, I have created several additional 