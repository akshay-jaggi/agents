# ABC atlas neuromodulator receptor expression

## Project
- Repo: `/home/akj290/code/genetics`
- Reference repo: `abc_atlas_access` (cloned to `/home/akj290/code`)
- Output: `/n/data2/hms/neurobio/harvey/akshay/genetics`

## Context
Build expression matrices of neuromodulator receptor genes across posterior
cortex cell types using the Allen ABC atlas. Phase 1 targets acetylcholine
(chr), norepinephrine (adr), and serotonin (5htr) receptor genes across VIS,
RSP, and PTL regions. Phase 2 identifies the most highly expressed GPCRs in
layer 2/3 pyramidal cells of the posterior cortex.

## Tasks

### Phase 1
Generate a matrix whose rows are neuronal cell types of the posterior cortex
(VIS, RSP, PTL regions) and whose columns are all receptor subtype gene names for
acetylcholine (chr), norepinephrine (adr), and serotonin (5htr).
1. Create a github repository called `genetics` in `/home/akj290/code`.
2. Clone the `abc_atlas_access` repository to `/home/akj290/code` as well.
3. Create a `genetics` conda env and install numpy, pandas, matplotlib, anndata,
   and seaborn. Also `pip install` the abc atlas access library via
   https://github.com/alleninstitute/abc_atlas_access.git. Activate the env.
4. Read through this repository as context. In particular,
   `10x_snRNASeq_tutorial_part_1.ipynb` contains all the commands needed for the
   rest of the task.
5. Create `download_abc.py` in the genetics repo. It downloads abc datasets when
   called and takes three arguments: a directory, a keyword, and a dtype. The
   directory must exactly match an abc dataset name (e.g. `WMB-10Xv2`); the
   keyword is searched in the list of matrix files for that directory (e.g.
   `Isocortex`); the dtype is `raw` or `log2`. Save all downloaded files to a
   folder in the Output path. Also create a slurm script to run this file on the
   `short` partition (see the `o2-slurm` skill) and submit it.
6. Create a notebook `neuromodulator_expression` in the genetics repo. From the
   downloaded data, extract expression levels for all chr, adr, and 5htr gene
   names from all neuronal cells. At this stage the output matrix has individual
   cells as rows and genes as columns; for each cell also track its annotated cell
   type and cortical region. Save this matrix as an h5 file in the Output folder.
   From it, extract only cells in posterior cortical regions (names containing
   VIS, RSP, or PTL). Summarize average gene expression by cell type (rows = cell
   types, columns = genes) and add this matrix to the h5 file. Also plot this
   matrix with seaborn to visualize expression of each gene by cell type.
7. Do not run the notebook. I will run it once the download completes.

### Phase 2
Identify the most highly expressed GPCRs in layer 2/3 pyramidal cells of the
posterior cortex. Continue using `/home/akj290/code/genetics` and the `genetics`
conda env; read the code in the genetics folder for reference.
1. Create `pull_gene_lists.py`. It performs UniProt REST API requests given a
   keyword, organism, and exclusion criteria and saves a CSV of the returned gene
   names. Requests should always specify `reviewed=true`. The UniProt REST URL is
   https://rest.uniprot.org/uniprotkb/search. Install any additional packages into
   the genetics env. Test with a few combinations of keywords, organisms, and
   exclusion criteria; ensure it runs without error and returns a non-empty CSV
   for at least one sensible combination of inputs.
2. Once debugged, run it for the GPCRs using keyword `KW-0297`, organism `10090`,
   excluding genes named `Olfr*` (the olfactory receptor GPCRs).
3. Create a new notebook based on `neuromodulator_expression.ipynb` called
   `gpcr_expression.ipynb`. Load the CSV of GPCR gene names and filter the genes
   for this list. Re-use the load-expression-for-genes function for this new list.
   Load the cell-by-gene matrix from isocortex-1 and isocortex-2 and merge.
   Combine with the same metadata as before. Filter for subclasses 005, 006, 007,
   022, 046, 049, 052, and 053. Find the average expression of each gene for each
   subclass. Save this data to the `neuromodulator_expression` h5 file. Filter for
   receptors with a maximum average of 2 in at least one subclass. Sort by
   expression in the 007 class. Cut to the top 30 most expressed genes in the 007
   class. Create a heatmap of the expression (rows = subclasses, columns = genes).
