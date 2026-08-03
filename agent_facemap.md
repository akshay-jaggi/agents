# FaceMap + Face Rhythm on mouse-face videos

## Project
- FaceMap repo: `/home/akj290/code/facemap`
- FaceMap O2 utilities: `/home/akj290/code/facemap_o2`
- Data (Musall videos): `/n/data2/hms/neurobio/harvey/akshay/data_rich/all_musall_videos__akshay_slack_20260204`

## Context
Apply the FaceMap algorithm to a folder of videos of mouse faces to extract the
motion SVD and some keypoints from each video. Later phases compare FaceMap
against Face Rhythm on runtime and memory. GPU slurm settings for these jobs are
standardized in the `o2-slurm` skill.

## Tasks

### Phase 1
1. Clone the FaceMap repo (https://github.com/MouseLand/facemap) to
   `/home/akj290/code`. Read the docs to understand how FaceMap works.
2. Create a conda env per the FaceMap README (headless version). Install the
   latest FaceMap via `pip install git+https://github.com/mouseland/facemap.git`.
   Also install pytorch and the CUDA toolkit; the only cuda version on the cluster
   is 12.8, so install the matching toolkit and pytorch build.
3. Create a simple `run_facemap.py` in `/home/akj290/code`. It takes a path to a
   folder of videos and a path to an output folder, plus any other important args
   from the docs.
4. Create a `run_facemap.slurm` GPU script that runs `run_facemap.py`, taking an
   input folder and output folder (plus any other relevant args). Use partition
   `gpu_quad,gpu`, qos `gpuquad_qos`, gres `gpu:1`, exclude
   `compute-g-16-[177,194]`, 10 hours, 32G RAM.
5. Iteratively debug `run_facemap.py` locally (without the bash script) until it
   runs error-free. Make a sample video by extracting 1000 frames from a video in
   the data folder.
6. Submit an sbatch request using `run_facemap.slurm` with the data folder as
   input.
7. Create `/n/data2/hms/neurobio/harvey/akshay/data_rich/musall_good` and move the
   videos containing 2709 and 2708 in their names from the data folder into it.
8. I have bounding-box coordinates for each video in `musall_good`:
     2708 20230524: 150 700 400 1300
     2708 20230623: 150 700 400 1300
     2709 20230426: 150 700 100 900
     2709 20230526: 150 700 400 1300
   Crop one frame of each of these videos using these boxes to confirm they are
   correct. Save the cropped frames as images in
   `/n/data2/hms/neurobio/harvey/akshay/data_rich/bboxes`.
9. Create `run_facemaps.sh` listing the `sbatch run_facemap.slurm` commands for
   each video in that list with its bounding box.
10. There are four remaining videos in the data folder. Make a new
    `run_facemaps.sh` for these videos with these bounding boxes:
      2673 20230630 150 700 400 1300
      2673 20230705 150 700 350 1250
      2674 20230630 150 700 400 1300
      2674 20230703 150 700 400 1300

### Phase 2
Compare time per session, maximum memory usage, and average memory usage of
FaceMap vs Face Rhythm. All data for this phase is in
`/n/data1/hms/neurobio/sabatini/tmp_for_akshay/tmp_musall_run_20250410`.
1. Set up Face Rhythm:
   a. Clone https://github.com/RichieHakim/face-rhythm/
   b. In the cloned folder, run `conda env create --file environment.yml` to
      create a `face_rhythm` env. Confirm it installs to the shared envs folder.
2. Test the Face Rhythm installation:
   a. Analyze the structure of the "source" folder above and its subdirectories.
      Each video has an associated Face Rhythm project folder with h5 analysis
      files, a params json, and other files.
   b. Save all test files to
      `/n/data2/hms/neurobio/harvey/akshay/data/face_rhythm` ("destination").
      Create a test project folder there. Cut a single 1000-frame test video from
      a source video that has an `ROIs.h5` in its Face Rhythm run folder. Copy the
      associated `ROIs.h5` and params file to the project folder.
   c. Update the params: remove the steps after point tracking; update the
      project, videos, and ROI paths.
   d. Use `run_pipeline_basic.py` in the Face Rhythm repo scripts folder to run a
      test with the params json you created. Ensure it runs error-free; debug as
      needed.
   e. For this test, check how long the session takes and how much memory it uses.
3. Once a test session runs with no bugs, build a python script for running Face
   Rhythm point tracking and FaceMap motion energy + keypoint tracking on
   sessions (reference `/home/akj290/code/facemap_o2`). It should:
   a. Find all sessions in source that have an `ROIs.h5` file.
   b. For each, create a Face Rhythm project in the destination folder and copy
      the `ROIs.h5` and `params.json` from source.
   c. Time both Face Rhythm (point tracking only) and FaceMap (motion energy +
      keypoint extraction), and track average and maximum memory usage.
4. Package this in a bash script for O2 (reference `facemap_o2`). Run all sessions
   in one compute request (not separate requests) so the exact same hardware is
   used for every run. Use Step 2 to estimate time/memory. Make two versions: one
   single-session and one all-sessions (for sessions with an `ROIs.h5`). Finish
   when both scripts are produced. I will run the single-session one first.

### Phase 3
Run Face Rhythm with different point densities, run point tracking, and profile
those runs using the same metrics (time, average memory, total memory). Re-use as
much code from `/home/akj290/code/facemap_o2` as possible. Update point densities
via the config `point_spacing` variable. Use a 1000-frame test video again to
confirm varying `point_spacing` across 12, 24, 36 produces no errors and Face
Rhythm runs successfully. Then create a slurm script that runs Face Rhythm point
tracking for those three values for all videos that have an `ROI.h5` file. This
script should request specifically an L40S GPU using gres.
