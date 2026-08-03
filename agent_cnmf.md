# CaImAn CNMF source extraction

Develop this end-to-end following the `o2-analysis-workflow` skill (setup ->
research -> prototype -> generalize -> test -> slurm), one subagent per subtask.

## Project
- Repo: `/home/akj290/code/cnmf`
- Imaging data: `/n/scratch/users/a/akj290/Behavior_Imaging_Data/2P/`
- Output: `/n/data2/hms/neurobio/harvey/akshay/data/imaging/`
- Example: mouse `AJ074`, date `260409`, session `session_1`
- Example imaging path: `.../2P/AJ074/260409/session_1/Corrected`
- Example output path: `.../data/imaging/AJ074/260409/session_1`
- Do not modify the original h5ad; copy it to Output and modify the copy.

## Context
I am developing a new source extraction approach for Layer 1 calcium imaging.
The data is a single FOV of 2P calcium imaging from soma-targeted GCaMP and
axon-targeted GCaMP. In this FOV there are both axons and somas, and I want to
use CNMF to identify "sources" that are not necessarily spatially contiguous but
share temporal properties. I plan to apply CaImAn's CNMF source extraction
approach previously developed for dendrites, and to compare unseeded vs seeded
CNMF where the seeding comes from a manual segmentation of the axons.

## Tasks (one subagent each)
1. Setup: create the `cnmf` project (see the `new-o2-project` skill) with
   `notebooks scripts tests agent_assets`, git repo tracking a remote, and a
   `cnmf` conda env with numpy, pandas, tqdm, seaborn, matplotlib, and caiman.
   Also clone the CaImAn repo for reference
   (https://github.com/flatironinstitute/CaImAn). Verify the install.
2. Research: read the CaImAn demo notebooks for dendritic imaging and for seeded
   CNMF, and the notebook at
   `/home/akj290/code/engagement_imaging/notebooks_o2/AJ074/AJ074_260409_session_1.ipynb`.
   Save notes in `agent_assets` on how CNMF is set up, called, applied to imaging
   data, customized for dendrites, and customized for seeded runs, plus how the
   imaging data is typically read (relevant FOV is Slice 01, Channel 01). Return
   when notes are saved.
3. Prototype: read the research notes and prepare `cnmf_prototype.ipynb` in
   `notebooks`:
   a. Load: Slice 01 Channel 01 imaging data from the Imaging folder.
   b. Set parameters: Fr 6, decay_time 1, p 0, rf 40, stride 10, K 10, gSig 5,
      method init graph nmf, all else defaults.
   c. Run CNMF, refit, and run component evaluation (the human user will complete
      this part once the notebook is tested; it can be copied out for testing).
   d. Visualize a sample of the spatial footprints alongside a short segment of
      their temporal profile.
   e. Extract dF/F values.
   f. Create a movie using the movie creation code.
   g. Save the data.
   Return when the notebook runs without error.
4. Python scripting: read the notebook and create a python script generalizing
   it. It takes a mouse id, date id, session id, and a run-specification JSON of
   CNMF parameters, performs a single CNMF run, reports fit info, and saves the
   outputs. Test on a subset of the example session; return when it runs error-free.
5. Slurm scripting: create a GPU slurm script (see the `o2-slurm` skill), run a
   test, and ensure it runs without errors.
