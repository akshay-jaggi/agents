# suite2p axon/soma source extraction

## Project
- Repo: `/home/akj290/code/suite2p_o2`
- Data (raw): `/n/scratch/users/a/akj290/Behavior_Imaging_Data/2P/{mouse}/{date}/{session}`
- Data (corrected): `.../{mouse}/{date}/{session}/Corrected`
- Example: mouse `AJ076`, date `260603`, session `session_1`

## Context
I am two-photon imaging two planes and two color channels with 1000 frames per
file. Each plane is imaged at roughly 6 Hz. A custom motion correction software
motion corrects and separates the planes and channels; the plane and channel are
identified in the corrected file names.
- Plane 1 / Channel 1: axon-targeted GCaMP imaging of serotonin axons in Layer 1.
- Plane 1 / Channel 2: red GRAB acetylcholine sensor imaging in Layer 1.
- Plane 2 / Channel 1: soma-targeted GCaMP of neuronal somas in Layer 2/3.
- Plane 2 / Channel 2: unused.

The default classifier for axons does not work well on my data. For some
sessions I have run suite2p on the slice 1 channel 1 data and updated the
`iscell.npy` file with my custom axon labels. That suite2p data lives in a
`slice01` folder inside `Corrected`.

Perform all tasks for AJ076 but keep code generalizable to other mice (e.g.
AJ074) in the future.

## Tasks
0. Set up a clean conda environment with the newest version of suite2p. Create a
   git repo `suite2p_o2` in the code folder for all custom scripts.
1. Scan all dates for AJ076 and gather every `iscell.npy` file. Use suite2p to
   train a new axon classifier from these files. If training benefits from GPU,
   create a script and submit a GPU slurm job (see the `o2-slurm` skill).
2. Process Slice 1 Channel 1: run suite2p on the slice 1 channel 1 data using
   axon/dendrite settings and the newly trained axon classifier. Do not perform
   motion correction (already done). Only run on sessions lacking the `slice01`
   suite2p output folder. Test on one session first. Create a generalizable
   single-session script and a batch script that calls it across sessions. Store
   outputs in clearly labeled subfolders in the corrected data folder (e.g.
   `.../Corrected/Slice01_Channel01`).
3. Process Slice 2 Channel 1: run suite2p using normal settings and the default
   classifier. No motion correction. Test on a single session and debug. Ensure
   the step-2 scripts are general enough for this case (different settings,
   different classifier). Save to `.../Corrected/Slice02_Channel01`.
4. Process Slice 1 Channel 2: find the mean image for slice 1 channel 2 for each
   session (512x512). Find the top 90th percentile mask for average pixel
   intensity (512x512). Find the average intensity of the pixels in this mask for
   each frame over time (Tx1). Create a generalizable script for this in
   `suite2p_o2`. Save these three outputs in a labeled subfolder (e.g.
   `.../Corrected/Slice01_Channel02`).
