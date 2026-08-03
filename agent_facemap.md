I would like to apply the facemap algorithm to a folder of videos of mouse faces. Facemap will extract the motion svd and some keypoints from each video. 
Please follow the following steps to accomplish this task.

0. You are an agent deployed on the Harvard O2 Slurm cluster. Therefore, use 'module load conda/miniforge3' to be able to access conda. You can run typical commands like 'conda activate env_name' after that. 'which conda' may return unexpected results, but you can ignore that. Furthermore, on this slurm cluster, you can submit bash scripts using sbatch to run tasks asynchronously. Please see /home/akj290/rsync_conda.slurm as an example. 
1. Clone the facemap repo (https://github.com/MouseLand/facemap) to /home/akj290/code. Read through the docs in this repo to understand how facemap works. 
2. Create a conda environment according to the installation instructions in the facemap repo read-me. Just install the headless version. Install the latest version of facemap to this conda environment using pip install git+https://github.com/mouseland/facemap.git. Make sure to also install pytorch and the accompanying cuda toolkit. The only cuda version available on the cluster is 12.8, so install the necessary toolkit and appropriate version of pytorch. 
3. Create a simple run_facemap.py script in /home/akj290/code. This script should take a path to a folder of videos and a path to an output folder. Please add an other additional important args based on the docs. 
4. Create a run_facemap.slurm bash script that runs the run_facemap.py script. This should also takes an input folder of videos and an output folder as arguments (and any other additional args you think are relevant). For this slurm request, for the partition use gpu_quad,gpu, for qos use gpuquad_qos, for gres use gpu:1, and lastly exclude the gpus that are older models using compute-g-16-[177,194]. Request 10 hours for now and 32G of ram. 
5. Iteratively debug run_facemap.py by running it locally (without the bash script) until it runs without errors. You can make a sample video to feed into this testing by extracting 1000 frames from a video in this folder /n/data2/hms/neurobio/harvey/akshay/data_rich/all_musall_videos__akshay_slack_20260204. 
6.  Submit an sbatch request using the run_facemap.slurm bash script using this path /n/data2/hms/neurobio/harvey/akshay/data_rich/all_musall_videos__akshay_slack_20260204 as input 
7. Create /n/data2/hms/neurobio/harvey/akshay/data_rich/musall_good and move the videos containing 2709 and 2708 in their names from all_musall_videos__akshay_slack_20260204 to musall_good
8. I have bounding box coordinates for each of the videos in musall_good: 
    2708 20230524: 150 700 400 1300
    2708 20230623: 150 700 400 1300
    2709 20230426: 150 700 100 900
    2709 20230526: 150 700 400 1300
    Crop one frame of each of these videos using these bounding boxes to check to make sure these bounding boxes are correct. Save these cropped frames as images in n/data2/hms/neurobio/harvey/akshay/data_rich/bboxes 
9. Create run_facemaps.sh that lists the sbatch run_facemap.slurm commands for each video in that list along with its appropriate bounding box. 
10. There are four remaining videos in all_musall_videos__akshay_slack_20260204. Below have the bounding box coordinate sfor each of the videos. Could you make a new run_facemaps.sh file for these videos? 
    2673 20230630 150 700 400 1300
    2673 20230705 150 700 350 1250
    2674 20230630 150 700 400 1300
    2674 20230703 150 700 400 1300


Phase Two: 
For this phase of the project, your goal is to compare the time per session, maximum memory usage, and average memory usage of FaceMap with a comparison algorithm Face Rhythm. All of the data for this project is in /n/data1/hms/neurobio/sabatini/tmp_for_akshay/tmp_musall_run_20250410. The code for facemap is in /home/akj290/code/facemap and utilities functions for running facemap on this O2 server are in /home/akj290/code/facemap_o2. 
1. Set up face rhythm 
    a. Clone https://github.com/RichieHakim/face-rhythm/
    b. Enter the newly cloned folder and run conda env create --file environment.yml to create a face_rhythm conda environment. Confirm that the conda environment has been installed to /n/data2/hms/neurobio/harvey/akshay/conda/envs. 
2. Test the face rhythm installation
    a. Analyze the structure of this folder and read through its subdirectories /n/data1/hms/neurobio/sabatini/tmp_for_akshay/tmp_musall_run_20250410. I will refer to this folder as "source" from now on. Each video has an associated face rhythm project folder in this file tree. Those face rhythm project folders have h5 files for analysis data as well as a json of parameters and some other files. 
    b. All files for this test can be saved to /n/data2/hms/neurobio/harvey/akshay/data/face_rhythm. Create a test project folder there. I will call this "destination." Cut a single 1000 frame test video from one video in data_source that has an ROIs.h5 file in its associated face rhythm run folder. Copy the associated ROIs.h5 file to the project folder. Copy the associated params file as well. 
    c. Update the parameters for this run. First, remove the steps after point tracking. Update the project, videos, and ROI paths. 
    d. Use the run_pipeline_basic.py in the scripts folder in the face rhythm repo to run a test run of face rhythm. Use the params json you created for this run. Ensure it runs with no errors. Debug those errors if they arise. 
    d. For this test, check how long the session takes to run and how much memory it uses. 
3. Once you can run a test face rhythm session with no bugs, now you should build a python script for running face rhythm point tracking and facemap motion energy computation and keypoint tracking on sessions. You can reference /home/akj290/code/facemap_o2 for code for running facemap. This script should:
    a. Find all sessions in source that have an ROIS.h5 file. 
    b. For each of these sessions, create a face rhythm project in /n/data2/hms/neurobio/harvey/akshay/data/face_rhythm. Copy the ROIs.h5 file and params.json from source to the new project folder. 
    c. Set up code to time both face rhythm (with just point tracking) and facemap (with motion energy and keypoint extraction), track average memory usage, and maximum memory usage. 
4. Package this python script in a bash script that can be submitted on the O2 cluster. Use scripts in /home/akj290/code/facemap_o2 as a reference. In the case of this experiment, all sessions should be run on the same compute request (not separate requests) so we can guarantee that the exact same hardware is used for every run. You can use what you learned in Step 2 to estimate how long and how much memory will be needed for this request. Make two versions of this script: one that runs for a single session and one that runs for all sessions that have an ROIs.h5 file. Finish when you have produced these two scripts. I will run the single session one and, if that runs correctly on the cluster, I will run the longer one. 

Phase Three:
For this phase of the project, I would like to run face rhythm with different point densities, run point tracking, and profile those runs using the same metrics as before (time, average memory, total memory). Ideally you re-use as much code from /home/akj290/code/facemap_o2 as possible. You can update the point densities by modifying the config file 'point_spacing' variable. Use a 1000 frame test video again to make sure that you can successfully vary the point spacing between say three values of 12, 24, 36. Check to confirm that those values don't produce errors and face rhythm runs successfully. Then create a slurm script that runs face rhythm point tracking for those three values for all videos that have an ROI.h5 file. Also this script should request specifically a L40S gpu using gres. 