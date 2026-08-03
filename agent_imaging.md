# EFE maze anndata analysis

## Project
- Repo: `/home/akj290/code/engagement_imaging`
- Data: `/n/data2/hms/neurobio/harvey/akshay/data/imaging/` organized as
  `mouse_id/date/session_number`
- Imaging main repo: `/home/akj290/code/mouse_imaging` (`session.py`)

## Context
I have collected two-photon imaging data of soma neural activity and axonal
neuromodulation while a mouse performed a virtual reality navigation task. For
each session, the aligned data is stored using anndata. The anndata contains
extracted neural activity as the `X` array, aligned axonal neuromodulation in the
`obs` variables, aligned behavioral data as `obs` variables, and additional
metadata. Within each session folder, preprocessed data is saved in a variety of
subfolders.

## Tasks

### Phase 1
1. Read `session.py` in `/home/akj290/code/mouse_imaging`. This file contains the
   object used to create the session anndata and many support functions for
   loading and interfacing with the preprocessed data.
2. Read `/home/akj290/code/engagement_imaging/notebooks/AJ058/AJ058_251218_session_1.ipynb`
   for a similar set of analyses performed on a prior version of this data (before
   anndata frames).
3. Create a notebook called `EFE` in
   `/home/akj290/code/engagement_imaging/notebooks_o2`. The goal is to analyze
   sessions in which mice transitioned from maze E to maze F and back to maze E.
   This notebook should:
   a. Scan all mice in the data folder and identify mice with sessions whose
      virmen maze id contains EFE.
   b. Load the anndata file from the identified sessions.
   c. For each session, group data by trial number. For each trial, compute: the
      trial duration, the y distance traveled during that trial, the sign of the
      final x position before the ITI began (turn direction), whether at least one
      reward was delivered during the ITI after that trial (hit), and the world
      identity of that trial.
   d. For each session and trial, bin the trial into 20 bins based on y position.
      Keep y position, y velocity, reward, and the axon obs variables while
      grouping by world and whether the trial was a hit.
   e. Use seaborn to plot the avg and sem for the axon obs along with y velocity
      for each group together on the same plot.
   f. Returning to the original anndata for each session, create binary event obs
      variables for salient events (zero except when the event happens, one
      variable per event type):
        i.   ITI onset
        ii.  ITI offset
        iii. Reward delivery
        iv.  Run starts (y position crosses a threshold at the start of a trial)
        v.   When the mouse reaches y position 200 (delay onset in maze F)
   g. Group all data by world and find the psth for y position, y velocity,
      reward, and the axon obs variables for each event variable. Use a window of
      30 indices before and after each event occurrence.
   h. Use seaborn to plot the average and sem of each psth by world.

### Phase 2
Since Phase 1, I have created several additional
