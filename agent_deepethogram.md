# DeepEthogram accuracy / F1 benchmark

## Project
- Repo: `/home/akj290/code/deepethogram`
- Data: `/n/data2/hms/neurobio/harvey/former_lab_members/jim/deepethogram_revisions`

## Context
Our lab previously produced a paper called DeepEthogram. We received a request
from another lab:

"""
Dear Prof. Harvey,
I'm Jacopo Razzauti, a PhD student in the Vosshall lab at Rockefeller and a
co-developer of FERAL (getferal.ai; preprint:
https://www.biorxiv.org/content/10.1101/2025.11.16.688666v1). We're currently in
revision and have been asked to benchmark FERAL head-to-head against similar
methods, and we decided to benchmark it against DeepEthogram among other tools.
We've trained and evaluated FERAL on all six datasets from your 2021 eLife paper
(Mouse-Social, Mouse-Homecage, Mouse-Openfield, Mouse-Ventral1, Mouse-Ventral2,
and Fly), preserving the original train/test splits. To make the comparison as
fair as possible, we'd love to use your reported numbers rather than visual reads
from Figure 3 of the eLife paper. Specifically, the per-dataset values for
DeepEthogram's overall accuracy / "Overall F1" and the per-class macro F1
(no-background)... anything you have (CSV, spreadsheet, or even raw plot values)
would be enormously helpful.
We are happy to share our results once we have them!
In case you need any additional information or would like to discuss this further
I am happy to discuss this over zoom. I take this occasion to also thank you for
DeepEthogram as a tool and sharing the datasets with the various annotators, they
have been super helpful for us.
Thank you in advance!
Best,
Jacopo Razzauti
PhD Candidate, Laboratory of Neurogenetics and Behavior
The Rockefeller University
"""

I have been tasked with finding and computing these per-dataset accuracy / F1
values. I believe the model predictions are in the Data folder above.

## Tasks
1. Assess what data is in the Data folder and determine whether it can be used to
   compute accuracy and F1 values.
2. If so, write reproducible and well-documented python code that computes these
   values, and save the final values to a CSV.
3. Delegate these steps as subtasks as necessary, document all findings in
   `agent_assets`, and commit the final code with a documented commit message.
