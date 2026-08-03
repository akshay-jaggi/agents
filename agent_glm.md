# NEMOS GLM fitting

Develop this end-to-end following the `o2-analysis-workflow` skill (setup ->
research -> prototype -> generalize -> test -> slurm), one subagent per subtask.

## Project
- Repo: `/home/akj290/code/glm`
- Data: `/n/data2/hms/neurobio/harvey/yasmine/data/imaging/`
- Output: `/n/data2/hms/neurobio/harvey/akshay/data/`
- Example: mouse `YRA084`, session `260228`
- Example data path: `.../yasmine/data/imaging/YRA084/260228/session_1/adata_maximin.h5ad`
- Do not modify the original h5ad; copy it to Output and modify the copy.

## Context
Apply the NEMOS GLM framework to two-photon calcium imaging from cranial-window
mice performing a virtual reality t-maze task. The data is preprocessed to
anndata and contains neural activity, behavior data, and trial structure. Goal:
fit a gamma GLM to each neuron with the predictors specified below.

## Tasks (use a subagent for each)
1. Set up the `glm` project (see the `new-o2-project` skill): `notebooks scripts
   tests agent_assets` folders, git repo tracking a remote, a `glm` conda env
   with numpy, pandas, tqdm, seaborn, matplotlib, and nemos. Verify the install.
2. Read `mouse_imaging` to understand the anndata structure and the NEMOS docs to
   understand how nemos is called. Save notes in `agent_assets`: the anndata var
   and obs variables (from `mouse_imaging`) and design-matrix creation, basis
   expansion, model fitting, and regularization (from NEMOS).
3. Create `glm_prototype.ipynb` in `notebooks`:
   a. Load: the anndata for YRA084 session 260228.
   b. Preprocess: group by trial. Bin each trial into 100 evenly spaced spatial
      bins for the y-dimension. Bin each ITI into 50 evenly spaced temporal bins
      for the ITI duration. Compute binned data for all vars and obs.
   c. Design matrix: treat obs behavioral variables as two categories.
      Trial-level = world, turn direction, and outcome for the current and
      previous trial. Continuous = pitch, roll, yaw, and their derivatives.
      Create two design matrices:
        i.  Simple: just the trial-level and continuous variables.
        ii. Complex: a 20-bump spatial cosine basis and a 15-bump temporal cosine
            basis (nemos bases) to expand the trial-level variables; a 7 DoF
            b-spline (nemos) for the continuous variables.
   d. Fit: a population gamma GLM both without regularization and with a
      group-lasso where each basis expansion of each original feature is a group.
   e. Analyze: cluster the neuron x feature weight matrix to find groups of
      neurons with similar tunings. Compute the PCA of the matrix. Plot the top
      two PCs (each point a neuron, colored by cluster). Plot a histogram of
      weight strength for the top 5 and bottom 5 features.
   f. Extend: the anndata has Fos High and Fos Low variables. Group the weight
      matrix into fos high, fos low, and neither, and ask which features differ
      most between fos high and fos low. Create a volcano plot for this difference.
4. Write a python script generalizing the notebook. It takes a mouse id, session
   id, and a run-specification JSON (which features, which basis expansions, which
   expansions apply to which features, and which regularization if any). It
   performs a single GLM run, reports fit info, and saves the feature x weight
   matrix.
5. Test the script on a subset of the example session; ensure no errors.
6. Create a GPU slurm script (see the `o2-slurm` skill) for launching this.

## Extension: Cross Validation and Regularization
1. Review all code and agent assets in `/home/akj290/code/glm`.
2. I have made minor but functional changes to the glm notebook. Propagate those
   changes to the associated python scripts.
3. On a new branch, implement the following CV + regularization scheme in a
   general python script using NEMOS (operating on any session):

   "We applied a group lasso penalty. Predictors of the same variables expanded
   with different basis functions were assigned to the same groups. All the trials
   within individual sessions were first split into 80% training trials and 20%
   test trials. On the 80% training data, we performed a 5-fold cross validation
   (split on trials) fitting procedure to select the optimal lambda value (a
   series of 11 logarithmically spaced values between 1e-5 to 1e-1) for each
   neuron. In each fold, separate models were fitted on data points in 80% of the
   training trials with different lambda values, and predictions were made on the
   20% held-out training trials. Mean deviance on the predicted data across 5 CV
   folds was calculated and compared across all lambda values to select the
   optimal one. All training data were then fitted with the optimal lambda value
   to obtain the model coefficients. Model performance was evaluated as the
   fraction of Poisson deviance explained on the 20% test data."

   Test on a sample of the example session; ensure no errors.
4. Create a CV + regularization-selection GPU slurm script for this python script.
   Test the whole bash script on a full session using a small number of lambda
   values (e.g. 2) so it runs quickly. Wait for the run to end, review outputs,
   and resubmit until error-free.
5. Once error-free, document all code with comments and review for clarity
   (re-test if clarity edits change behaviour). Finish with a pull request to the
   main branch describing what you have done in detail.
