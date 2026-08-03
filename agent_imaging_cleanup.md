# Notebook cleanup into reusable functions

## Project
- Repo: `/home/akj290/code/engagement_imaging`
- Data: `/n/data2/hms/neurobio/harvey/akshay/data/imaging/`
- Example: mouse `AJ067`, date `260116`, session `session_1`
- Session data path: `.../data/imaging/{mouse}/{date}/{session}`

## Context
I have generated several interrelated notebooks that analyze behavioral and
neural data from mouse experiments. I would like to clean up these notebooks.
Assess which goals can be done in parallel and use subagents accordingly (for
example, multiple functions can be tested in parallel by multiple agents).

## Tasks
1. Read all notebooks in
   `/home/akj290/code/engagement_imaging/notebooks_o2/scaled` and identify common
   patterns of code across them.
2. Create standardized, flexible, reusable functions and write them to a new
   `functions` folder in `/home/akj290/code/engagement_imaging/`. Organize them
   into `.py` files by shared functionality (e.g. binning, glm fitting).
3. Test these functions to ensure they run without error for a variety of inputs.
   Write a `tests` folder with simple test functions that guard their behaviour.
4. Write condensed versions of the original notebooks that use the new functions.
5. Ensure all new notebooks run end to end.
